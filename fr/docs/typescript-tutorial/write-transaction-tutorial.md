# Utilisation de l’opération d’écriture pour envoyer une transaction

> Un tutoriel sur la manière d’exécuter une opération d’écriture à l’aide du SuiClient afin d’envoyer des jetons Sui.

Utilisez ce tutoriel pour votre première modification de données sur le réseau Sui.

Vous avez besoin d’un portefeuille Sui `devnet` financé et d’une installation de base de Node.js.

Rédigez un script pour transférer des jetons Sui ; découvrez également comment le “gaz” (gas) et les signatures soutiennent le processus de transaction.

---

## Introduction

Vous pouvez utiliser `SuiClient` pour interroger les données. Cette action de lecture ne coûte rien.

Effectuez maintenant une **opération d'écriture** pour transférer des jetons Sui. Cette modification mettant à jour l'état de la chaîne, vous devez respecter deux conditions :

1. **Importez les dépendances et configurez le client**
2. **Construire la transaction**

## Étape 1 : Configurer le projet

Pour exécuter ce tutoriel, vous avez besoin de :
- Utilisez un portefeuille financé. Votre portefeuille doit disposer d’une phrase de récupération de 12 mots ainsi que des jetons Sui `devnet`. Demandez des jetons gratuits via la [fontaine à jetons Sui](https://faucet.sui.io), la [fontaine à jetons Sui sur Discord](https://discord.gg/sui) ou un portefeuille compatible.
- **Le paquet de clés Ed25519 :** `@mysten/sui` pour signer la transaction.

Installez le paquet nécessaire si nécessaire :

```bash title="Terminal - point de terminaison"
npm install @mysten/sui
```

:::warning
Ne conservez pas les clés de configuration dans le code de l’application ; utilisez plutôt des variables d’environnement, comme `.env`.

La démo stocke une phrase en mémoire. Ne sauvegardez jamais cette phrase sur GitHub.
:::

## Importer les dépendances et configurer le client

Créez un fichier nommé `transfer.js`. Importez `SuiClient` pour la communication en réseau et `Ed25519Keypair` pour signer la transaction.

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
Avant d’envoyer une transaction, votre adresse d’expéditeur doit disposer de jetons de test pour payer les frais de traitement (« gas fees »). Copiez le texte affiché sur votre terminal (`Sender Address`) et demandez des jetons Devnet depuis le [Sui Faucet](https://faucet.sui.io). Vous pouvez également rejoindre la communauté Sui sur [Discord](https://discord.gg/sui) et demander des jetons dans le canal approprié (`#devnet-faucet`).
:::

## Construire la transaction

Dans Sui, vous construisez une **transaction** plutôt que d’envoyer des commandes brutes. Une transaction regroupe les actions que le réseau doit exécuter.

Utilisez la commande `tx.splitCoins` pour débourser une somme spécifique de votre monnaie électronique utilisée pour les transactions.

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

## 3. Signez et soumettez la transaction

Cette étape calcule et paie les frais de transaction (« gas ») avant d’exécuter l’opération sur la chaîne de blocs.

**Diagram - diagramme**

```mermaid
flowchart LR
    Build["1. Construire la transaction<br/>(splitCoins, transfer)"] --> Sign["2. Signer avec le jeu de clés<br/>(preuve cryptographique)"]
    Sign --> Submit["3. Soumettre via SuiClient<br/>(diffusion sur Devnet)"]
```

**ASCII**

```text
  ┌─────────────────────────┐      ┌───────────────────────┐      ┌──────────────────────────┐
  │  1. Build Transaction   │ ───► │  2. Sign with Keypair │ ───► │  3. Submit via SuiClient │
  │  splitCoins, transfer   │      │  Cryptographic proof  │      │  Broadcast to Devnet     │
  └─────────────────────────┘      └───────────────────────┘      └──────────────────────────┘
  ```

Lorsque vous appelez `signAndExecuteTransaction`, le `SuiClient` :
1. La méthode estime les frais de transaction en calculant la complexité computationnelle requise et en définissant le budget nécessaire.
2. La méthode signe la transaction ; votre compte `keypair` approuve ensuite le changement d’état.
3. La méthode soumet la transaction via une appel de procédure à distance (Remote Procedure Call – RPC) au réseau.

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

## Compréhension des frais de transaction

Il n’est pas nécessaire de calculer manuellement ces frais.

- Le SDK estime automatiquement les frais de transaction et détermine un budget suffisant pour couvrir les dépenses.
- Le SDK sélectionne une pièce Sui dans votre portefeuille ; conservez quelques pièces Sui dans votre portefeuille pour couvrir ces frais.

## Résultat attendu

En cas de succès, le script affiche un **Résumé de la transaction** (Transaction Digest). Utilisez ce résumé pour suivre l’avancement de la transaction :

```text title="Terminal output - sortie du terminal"
📦 Sender Address: 0x123...
📝 Signing and submitting transaction...
✅ Transaction Submitted!
Digest (Tracking ID): 5T7x...9B2a
```

Copiez ce résumé et recherchez-le sur [Suiscan](https://suiscan.xyz/devnet/home).

L’explorateur affiche les détails de la transaction : utilisation des frais de transaction, statut de confirmation, ainsi que les effets de l’opération.

---

## Prochaines étapes

Maintenant que vous avez effectué votre première transaction sur la chaîne de blocs :

- Lisez la documentation [Comment récupérer des données d’objet](https://pvega62.github.io/software/fr/docs/typescript-tutorial/sui-data-fetcher.md) pour examiner l’objet reçu par le destinataire.
- Consultez la documentation [Architecture de SuiClient](https://pvega62.github.io/software/fr/docs/typescript-tutorial/sui-client-concept.md) pour comprendre le modèle conceptuel des nœuds et des services associés à Sui.
- Explorez la référence API [`getObject`](https://pvega62.github.io/software/fr/docs/typescript-tutorial/api-reference/api-get-object.md) pour obtenir des informations détaillées sur les effets de la transaction et les schémas des objets concernés.
