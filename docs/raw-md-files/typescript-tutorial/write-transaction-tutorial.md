---
id: write-transaction-tutorial
slug: write-transaction-tutorial
title: Using write operation to send a transaction
sidebar_label: Using write operation to send a transaction
sidebar_position: 3
description: A tutorial on how to perform a write operation using the SuiClient to send a transaction that transfers Sui tokens.
---
import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

Use this tutorial for your first Sui data change.

You need a funded Sui `devnet` wallet and basic Node.js setup.

Write a script to transfer Sui tokens. Also learn how gas and signatures support the transaction.

---

## Introduction

You can use `SuiClient` to query data. This read action charges no fee.

Now, perform a **write operation** to transfer Sui tokens. Because this change updates on-chain state, you must meet two requirements:

1. **Sign the request.** Your signature proves that you own the funds.
2. **Pay gas.** A small Sui fee compensates the network for processing the transaction.

## Prerequisites

To run this tutorial, you need:
- Use a funded wallet. Your wallet needs a 12-word recovery phrase and Sui `devnet` tokens. Request free tokens through the [Sui faucet](https://faucet.sui.io), the [Sui Discord faucet](https://discord.gg/sui), or a compatible wallet.
- **The Ed25519 keypair package:** `@mysten/sui` to sign the transaction.

Install the required package if needed:

```bash title="Terminal"
npm install @mysten/sui
```

:::warning
Keep keys out of app code. Use environment variables, such as `.env`.

The demo stores a phrase in memory. Never save that phrase to GitHub.
:::

## 1. Import dependencies and configure the client

Create a file named `transfer.js`. Import `SuiClient` for network communication and `Ed25519Keypair` to sign the transaction.

```javascript title="transfer.js"
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';
import { Transaction } from '@mysten/sui/transactions';

// 1. Connect to Devnet
const client = new SuiClient({ url: getFullnodeUrl('devnet') });

// 2. Load your Wallet (The Sender)
// REPLACE THIS with your actual 12-word mnemonic phrase
const MNEMONIC = "word1 word2 word3 ... word12"; 
const keypair = Ed25519Keypair.deriveKeypair(MNEMONIC);
const senderAddress = keypair.getPublicKey().toSuiAddress();

console.log(`📦 Sender Address: ${senderAddress}`);
```

:::tip 
Before sending a transaction, your sender address needs test tokens to pay for gas. Copy the printed `Sender Address` from your terminal and request Devnet tokens from the [Sui faucet](https://faucet.sui.io). Or join the [Sui Discord](https://discord.gg/sui) and request tokens in the `#devnet-faucet` channel.
:::

## 2. Construct the transaction

In Sui, you construct a **Transaction** rather than send raw commands. A transaction combines the actions the network should perform.

Use the `tx.splitCoins` command to split a specific amount from your primary gas coin:

```javascript title="transfer.js"
// 3. Define the Recipient
const RECIPIENT = '0x9999...'; // Replace with a friend's address or a burn address

// 4. Create the Transaction Container
const tx = new Transaction();

// Split 1000 MIST (The smallest unit of SUI) from the gas coin
const [coinToSend] = tx.splitCoins(tx.gas, [1000]);

// Transfer the split coin to the recipient
tx.transferObjects([coinToSend], RECIPIENT);
```

## 3. Sign and submit the transaction

This step calculates and pays gas before executing the transaction on-chain.

<Tabs>
<TabItem value="diagram" label="Diagram" default>

```mermaid
flowchart LR
    Build["1. Build Transaction<br/>(splitCoins, transfer)"] --> Sign["2. Sign with Keypair<br/>(Cryptographic proof)"]
    Sign --> Submit["3. Submit via SuiClient<br/>(Broadcast to Devnet)"]
```

</TabItem>
<TabItem value="ascii" label="ASCII">

```text
  ┌─────────────────────────┐      ┌───────────────────────┐      ┌──────────────────────────┐
  │  1. Build Transaction   │ ───► │  2. Sign with Keypair │ ───► │  3. Submit via SuiClient │
  │  splitCoins, transfer   │      │  Cryptographic proof  │      │  Broadcast to Devnet     │
  └─────────────────────────┘      └───────────────────────┘      └──────────────────────────┘
  ```

</TabItem>
</Tabs>

When you call `signAndExecuteTransaction`, the `SuiClient`:
1. The method estimates gas. It calculates computational complexity and sets the required gas budget.
2. The method signs the transaction. Your `keypair` approves the state change.
3. The method submits it through the Remote Procedure Call (RPC) full node to the network.

```javascript title="transfer.js"
async function sendTransaction() {
    try {
        console.log("📝 Signing and submitting transaction...");

        const result = await client.signAndExecuteTransaction({
            signer: keypair,
            transaction: tx,
        });

        console.log("✅ Transaction Submitted!");
        console.log(`Digest (Tracking ID): ${result.digest}`);
        
    } catch (error) {
        console.error("❌ Transaction Failed:", error);
    }
}

sendTransaction();
```

## Understanding gas in this transaction

You don't need to calculate gas costs manually.

- The SDK estimates gas automatically. It sets enough budget to pay for the transaction.
- The SDK selects a Sui coin from your wallet. Keep some Sui in the wallet to cover gas.

## Expected output

After success, the script prints a **Transaction Digest**. Use the digest to track the transaction:

```text title="Terminal output"
📦 Sender Address: 0x123...
📝 Signing and submitting transaction...
✅ Transaction Submitted!
Digest (Tracking ID): 5T7x...9B2a
```

Copy the digest. Search for it on [Suiscan](https://suiscan.xyz/devnet/home).

The explorer shows the permanent record. It lists gas use and confirmation status. It also lists transaction effects.

---

## Next steps

Now that you completed your first on-chain write transaction:

- Read [How to fetch object data](./tutorial-fetch-data.md) to inspect the recipient's newly received object.
- Review [The SuiClient architecture](./concept-suiguide.md) for the conceptual model of Sui nodes and clerks.
- Explore the [`getObject` API reference](./api-reference/api-get-object.md) to query detailed transaction effects and object schemas.