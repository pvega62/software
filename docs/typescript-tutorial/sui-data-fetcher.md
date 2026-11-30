# How to fetch object data

> A tutorial on how to fetch object data from the Sui `devnet`.

Developers who build their first Sui read operation can follow this tutorial.
Use Node.js to write a script that retrieves and inspects raw object data from the Sui `devnet`.

---

## Overview

In this tutorial, you use `SuiClient` to perform a **read operation**. You query the **Sui `devnet`** for an on-chain **non-fungible token** object. Then you inspect its attributes.

The tutorial builds a lightweight Node.js script. The script connects to the network. It prints JSON for the object you request.

## Prerequisites

- **Node.js:** v18.0.0 or later.
- **Package Manager:** `npm` or `yarn`.
- Access a terminal and use basic command-line skills.

---

## 1. Set up the project

1.  Create a new directory and open it:
    ```bash title="Terminal"
    mkdir sui-data-fetcher && cd sui-data-fetcher
    ```

2.  Initialize a Node project and configure it for ES Modules:
    ```bash title="Terminal"
    npm init -y
    npm pkg set type="module"
    ```

3.  Install the Sui TypeScript SDK:
    ```bash title="Terminal"
    npm install @mysten/sui
    ```

## 2. Initialize the client

Create a file named `index.js`. Start by importing the client and connecting it to the `devnet`.

```javascript title="index.js"
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';

// Configuration
const NETWORK = 'devnet';

// 1. Initialize the client
// getFullnodeUrl automatically resolves the correct RPC endpoint for 'devnet'
const client = new SuiClient({
	url: getFullnodeUrl(NETWORK),
});

console.log(`✅ Connected to Sui ${NETWORK}`);
```

## 3. Write the query logic

Query a known "`devnet` non-fungible token" object.
:::note
Network wipes frequently delete objects on `devnet`. If the ID below fails, you may need to find a fresh Object ID from the [Sui Explorer](https://suiscan.xyz/devnet/home).
:::
append the following code to `index.js`:

```javascript title="index.js"
// A known Object ID on devnet (Example NFT)
const TARGET_OBJECT_ID = '0x7d6539b7a423b035109b823e20c641c73defd23b8f3107b38d1d368688c2797c';

async function fetchObjectData() {
	try {
		console.log(`🔍 Querying object: ${TARGET_OBJECT_ID}...`);

		// 2. Execute the fetch
		const response = await client.getObject({
			id: TARGET_OBJECT_ID,
			// "options" determines how much data the node returns.
			// We strictly request the content (fields) to keep the payload small.
			options: {
				showContent: true,
				showType: true
			}
		});

		// 3. Handle the response
		if (response.error) {
			throw new Error(`Object not found: ${response.error.code}`);
		}

		console.log('--- Object Data ---');
		console.dir(response.data, { depth: null, colors: true });

	} catch (err) {
		console.error('❌ Query failed:', err.message);
	}
}

fetchObjectData();
```

## 4. Run and verify

Run the script in your terminal:

```bash title="Terminal"
node index.js
```

### Understanding the output

You should see a JSON structure like this:

```json title="Output"
{
  "objectId": "0x7d...",
  "version": "120",
  "digest": "AuF...",
  "type": "0x2::devnet_nft::DevNetNFT",
  "content": {
    "dataType": "moveObject",
    "fields": {
      "name": "Sui DevNet NFT",
      "description": "An NFT created by the Sui DevNet",
      "url": "ipfs://..."
    }
  }
}
```

- **`digest`**: a hash verifying the object's version.
- **`type`**: the specific Move language type definition, such as `Package::Module::Type`.
- **`content.fields`**: the data stored on-chain, such as the name, description, and image web address of the non-fungible token.

---

## Next steps

Raw object data appeared in the output. The `options` parameter controls the data that the query returns. Continue with these resources:

- Consult the [`getObject` API reference](https://pvega62.github.io/software/docs/typescript-tutorial/api-reference/api-get-object.md) for all available response options and filters.
- Review [How to fetch a batch of objects](https://pvega62.github.io/software/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) and [How to fetch owned objects](https://pvega62.github.io/software/docs/typescript-tutorial/api-reference/api-get-owned-objects.md) for batch queries.
- Proceed to the next tutorial, [Using write operation to send a transaction](https://pvega62.github.io/software/docs/typescript-tutorial/write-transaction-tutorial.md), to construct and submit on-chain state changes.
