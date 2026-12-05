# Comment récupérer des données d’objet

> Un tutoriel sur la manière de récupérer des données d’objet depuis Sui `devnet`.

Les développeurs qui créent leur première opération de lecture avec Sui peuvent suivre ce tutoriel.
Utilisez Node.js pour écrire un script qui récupère et inspecte les données brutes d’un objet depuis Sui `devnet`.

---

## Aperçu

Dans ce tutoriel, vous utilisez `SuiClient` pour effectuer une **opération de lecture**. Vous interrogez **Sui `devnet`** à la recherche d’un objet de **token non fungible** sur la chaîne. Ensuite, vous examinez ses attributs.

Prérequis

## Étape 1 : Configurer le projet

- **Étape 2 :** Initialiser le client
- **Gestionnaire de paquets :** `npm` ou `yarn`.
- Étape 4 : Exécuter et vérifier

---

## 1. Configurer le projet

1.  Créez un nouveau dossier et ouvrez-le.
    ```bash title="Terminal"
    mkdir sui-data-fetcher && cd sui-data-fetcher
    ```

2.  Initialisez un projet Node.js et configurez-le pour utiliser les modules ES (ES Modules).
    ```bash title="Terminal"
    npm init -y
    npm pkg set type="module"
    ```

3. Installez le Sui TypeScript SDK :
    ```bash title="Terminal"
    npm install @mysten/sui
    ```

## Initialiser le client

Créez un fichier nommé `index.js`. Commencez par importer le client et le connecter à `devnet`.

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

## 3. Rédigez la logique de la requête

Interroger un objet de type « `devnet` jeton non fungible » connu.
:::note
Les nettoyages de réseau effacent fréquemment les objets sur `devnet`. Si l’ID indiqué ci-dessous ne fonctionne pas, vous devrez peut-être trouver un nouvel ID d’objet dans l’[Explorateur Sui](https://suiscan.xyz/devnet/home).
:::
Ajoutez le code suivant à `index.js` :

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

## 4. Exécuter et vérifier

Exécutez le script dans votre terminal :

```bash title="Terminal"
node index.js
```

### Comprendre le résultat

Vous devriez voir une structure de type JSON comme celle-ci :

```json title="Sortie"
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

- **`digest`** : Un hash qui vérifie la version de l’objet.
- **`type`** : La définition spécifique du type de langage Move, tout comme pour **`Package::Module::Type`**.
- **`content.fields`** : Les données stockées sur la chaîne, telles que le nom, la description et l’adresse Web de l’image du jeton non fungible.

---

## Prochaines étapes

Des données brutes d’objets sont apparues dans le résultat. Le paramètre `options` contrôle les données retournées par la requête. Continuez à utiliser ces ressources :

- Consultez la référence de l’API [`getObject`](https://pvega62.github.io/software/fr/docs/typescript-tutorial/api-reference/api-get-object.md) pour toutes les options de réponse et filtres disponibles.
- Consultez les documents [« Comment récupérer un lot d’objets »](https://pvega62.github.io/software/fr/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) et [« Comment récupérer les objets appartenant à l’utilisateur »](https://pvega62.github.io/software/fr/docs/typescript-tutorial/api-reference/api-get-owned-objects.md) pour effectuer des requêtes en lots.
- Passer au prochain tutoriel, [Utiliser l’opération d’écriture pour envoyer une transaction](https://pvega62.github.io/software/fr/docs/typescript-tutorial/write-transaction-tutorial.md), afin de construire et soumettre des modifications d’état sur la chaîne.
