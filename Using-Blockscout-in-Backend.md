// services/blockscout.service.js
import 'dotenv/config';
const ROOT = process.env.BLOCKSCOUT_ROOT || 'https://eth-sepolia.blockscout.com/'; // Default: Sepolia network

// Safe JSON parsing with fallback
async function safeJson(res) {
  const ct = res.headers.get('content-type') || '';
  const txt = await res.text();
  try { 
    return ct.includes('json') ? JSON.parse(txt) : { nonjson: true, text: txt }; 
  } catch { 
    return { nonjson: true, text: txt }; 
  }
}

// Transaction info lookup (try v2 first, then fallback to v1)
export async function getTx(txHash) {
  const urlV2 = `${ROOT}/api/v2/transactions/${txHash}`;
  let res = await fetch(urlV2);
  let json = await safeJson(res);
  if (!json.__nonjson && json.hash) return { json, url: urlV2, api: 'v2' };

  const urlV1 = `${ROOT}/api?module=proxy&action=eth_getTransactionByHash&txhash=${txHash}`;
  res = await fetch(urlV1);
  json = await safeJson(res);
  return { json, url: urlV1, api: 'v1' };
}

// Latest block info lookup
export async function getLatestBlockNumber() {
  const url = `${ROOT}/api/v2/blocks/latest`;
  const res = await fetch(url);
  const json = await safeJson(res);
  const num = json.number ?? json.block_number ?? null;
  return { num, url, raw: json };
}


/**
 * Transaction validation for Sepolia using Blockscout API
 */
async function validateTransactionBlockscout(txHash) {
  const BASE_URL = "https://eth-sepolia.blockscout.com/api";

  // Step 1. Fetch transaction info
  const tx = await fetch(`${BASE_URL}?module=proxy&action=eth_getTransactionByHash&txhash=${txHash}`)
    .then(r => r.json());
  if (!tx.result) return { valid: false, reason: "Transaction not found." };

  // Step 2. Check if transaction has been included in a block
  if (!tx.result.blockNumber)
    return { valid: false, reason: "Transaction is still pending. Please try again later." };

  // Step 3. Verify if transaction succeeded
  const receipt = await fetch(`${BASE_URL}?module=proxy&action=eth_getTransactionReceipt&txhash=${txHash}`)
    .then(r => r.json());
  if (!receipt.result) return { valid: false, reason: "Transaction receipt not found." };
  if (receipt.result.status !== '0x1') return { valid: false, reason: "Transaction failed." };

  // Step 4. Return validation result
  return { valid: true, blockNumber: parseInt(receipt.result.blockNumber, 16) };
}
