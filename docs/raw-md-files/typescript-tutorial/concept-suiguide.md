---
id: sui-client-concept
title: "SuiClient, your app's post office clerk"
sidebar_label: "SuiClient, your app's post office clerk"
sidebar_position: 1
slug: sui-client-concept
description: How the SuiClient handles communication between your app and the Sui blockchain network.
---
import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

- **Audience.** Developers new to the Sui blockchain.
- **Prerequisites.** Basic understanding of blockchain concepts, wallets, and transactions.
- **Goal.** Understand the role of the `SuiClient` in the app architecture.

---

## Introduction

Your app can't connect directly to the Sui blockchain. The Sui TypeScript SDK provides a client for network requests.

The **`SuiClient`** is the primary interface in the Sui TypeScript SDK for this purpose.

### Post office analogy

The Sui architecture follows the same request flow as a post office:
- **Your app** plays the customer.
- **`SuiClient`** plays the clerk.
- **The Remote Procedure Call (RPC) endpoint** connects the clerk to the correct post office.

The app gives requests to the clerk. The clerk sends requests to the network and returns the response to the app.

<Tabs>
<TabItem value="diagram" label="Diagram" default>

```mermaid
sequenceDiagram
    participant A as Your App (Customer)
    participant B as SuiClient (Clerk)
    participant C as Sui Network Node (Postal System)
    A->>B: Requests Service
    B->>C: Processes Request
    C-->>B: Delivers Result
    B-->>A: Hands Over Item
```

</TabItem>
<TabItem value="ascii" label="ASCII">

```text
  ┌──────────────┐ Requests Service  ┌──────────────┐ Processes Request ┌──────────────────┐
  │   Your App   │─────────────────► │  SuiClient   │─────────────────► │ Sui Network Node │
  │  (Customer)  │◄───────────────── │   (Clerk)    │◄───────────────── │ (Postal System)  │
  └──────────────┘  Hands Over Item  └──────────────┘  Delivers Result  └──────────────────┘
  ```

</TabItem>
</Tabs>

## Connecting to the network

A clerk works at one branch. The client targets one network through an RPC endpoint.

Pick a network when you create the client:

| Network | Description | Use Case |
| :--- | :--- | :--- |
| **Mainnet** | The live production network. Assets have monetary value. | Production apps. |
| **Testnet** | Public test network. Mirrors `Mainnet` versioning. | Staging and integration testing. |
| **Devnet** | An experimental network that developers wipe frequently. | Rapid prototyping and public testing. |
| **Localnet** | Local test network running on your machine. | Offline development and testing. |

## Core capabilities

`SuiClient` supports read operations and write operations. Each type serves a different purpose in app design.

### 1. Read operations (queries)

These are requests to look up existing data on the ledger.

- **Cost.** No gas fees.
- **Security.** You don't need a wallet signature.
- **Mechanism.** The client queries the node's local database and returns the result.
- **Examples:**
    - `getObject()`: fetch non-fungible token (NFT) metadata.
    - `getBalance()`: check a wallet's funds.

### 2. Write operations (transactions)

These are requests to **change** the state of the ledger.

- **Cost.** Gas fees require Sui tokens. MIST is the smallest unit of Sui.
- **Security.** The operation requires a cryptographic signature from the user's wallet.
- **Mechanism.** The client submits the signed transaction through an RPC full node. The full node relays the transaction to validators for processing and consensus.
- **Examples:**
    - Transferring coins.
    - Creating NFTs.
    - Modifying on-chain game data.

---

## Next steps

Now that you understand the architecture, the next step is to perform a **Read Operation**. The next guide, [How to fetch object data](./tutorial-fetch-data.md), provides a script to query live data from the Sui `devnet`.
