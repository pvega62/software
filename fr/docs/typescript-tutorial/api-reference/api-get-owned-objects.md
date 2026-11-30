# getOwnedObjects

> Référence API détaillée de la méthode SuiClient `getOwnedObjects` du SDK TypeScript de Sui. Découvrez les schémas de paramètres, la pagination par curseur, les filtres de structure Move et des exemples de code pour interroger les objets détenus.

## `getOwnedObjects`

Fonctionnement de la pagination :

Utilisez cette méthode pour remplir les tableaux de bord des portefeuilles et gérer les inventaires des utilisateurs. Un compte peut contenir des milliers d’objets. L’API Sui retourne les objets possédés sur des pages distinctes, avec une pagination basée sur un curseur. La méthode JSON (RPC en JavaScript – Remote Procedure Call) envoie cette demande à un nœud complet (fullnode) de Sui. La méthode `getOwnedObjects` lit l’état du nœud complet et s’exécute immédiatement, sans nécessiter de transaction ni de frais supplémentaires (« gas »). Les appelants n’ont pas besoin de la signature du portefeuille.

- **Classe :** `SuiClient`
- **Paket:** `@mysten/sui/client`
- **Type d’opération :** Opération de lecture
- **Transaction :** Non obligatoire
- **Carburant :** non consommé
- **Signature du portefeuille (Wallet signature):** non obligatoire

---

## Comment fonctionne la pagination

L’appel à `getOwnedObjects` interroge l’index de FullNode pour les objets assignés à l’adresse cible. Le type de propriété est `AddressOwner`.

Fullnodes effectue la pagination des résultats afin d’éviter de longues latences et des temps d’attente réseau. Ils ne retournent pas l’ensemble de l’inventaire dans une seule réponse.

### Visualisation du boucle de pagination

**Diagram**

```mermaid
flowchart TD
    Start([Démarrer la pagination]) --> Init["Initialiser curseur = null<br/>allObjects = []"]
    Init --> Query["Appeler getOwnedObjects<br/>(cursor, limit: 50)"]
    Query --> Resp["Recevoir la réponse :<br/>data[], hasNextPage, nextCursor"]
    Resp --> Append["Ajouter les éléments à<br/>la liste allObjects"]
    Append --> Check{"hasNextPage == true ?"}
    Check -->|Oui| Update["Mettre à jour curseur = nextCursor"]
    Check -->|Non| Done([Renvoyer tous les objets accumulés])
    Update -.->|Page suivante| Query
```

**ASCII**

```text
  Flux de pagination (boucle de curseur) :

  Démarrer la pagination
        │
        ▼
  Initialiser curseur = null
  allObjects = []
        │
        ▼
  Appeler getOwnedObjects(cursor, limit: 50)
        │
        ▼
  Recevoir la réponse :
  data[], hasNextPage, nextCursor
        │
        ▼
  Ajouter les éléments à allObjects
        │
        ▼
  hasNextPage == true?
        │
        ├── Oui ─► Mettre à jour curseur = nextCursor
        │          └──► Revenir à « Appeler getOwnedObjects »
        │
        └── Non ──► Renvoyer tous les objets accumulés
  ```

## Signature

```typescript title="Signature"
client.getOwnedObjects(input: GetOwnedObjectsParams): Promise<PaginatedObjectsResponse>
```

## Paramètres

La méthode accepte un objet de configuration contenant les propriétés suivantes :

| Paramètre | Type | Obligatoire | Description |
| :--- | :--- | :--- | :--- |
| `owner` | `string` | **Oui** | L’adresse hexadécimale de 32 octets du portefeuille cible. |
| `filter` | `SuiObjectDataFilter` | Non | Aucun critère pour filtrer les résultats par type, paquet ou module. |
| `options` | `SuiObjectDataOptions` | Non | Des indicateurs (flags) permettent d’inclure plus de détails, tels que `showType`, `showContent` et `showDisplay`. |
| `cursor` | `string \| null` | Non | Le token `nextCursor` provenant d’une réponse précédente est utilisé pour récupérer la page suivante. |
| `limit` | `number` | Non | Le nombre maximal d’éléments par page. Les nœuds RPC publics utilisent généralement une valeur par défaut de 50 et ne permettent pas plus de 50 éléments. |

### `SuiObjectDataFilter`

Le paramètre `filter` limite les requêtes sur le serveur fullnode, économisant ainsi des ressources en bande passante et en traitement côté client :

| Clé de filtrage | Type de valeur | Description |
| :--- | :--- | :--- |
| `MatchAll` | `SuiObjectDataFilter[]` | Exige l’application de tous les critères de filtrage. |
| `MatchAny` | `SuiObjectDataFilter[]` | Exige l’application d’un critère de filtrage quelconque. |
| `StructType` | `string` | Correspondance exacte avec un objet de type Move Struct, tel que `0x2::coin::Coin<0x2::sui::SUI>`. |
| `Package` | `string` | Correspond à tout objet instancié à partir des modules définis par l’ID du paquet spécifié. |
| `MoveModule` | `{ package: string, module: string }` | Correspond à tout objet défini dans un module particulier d’un paquet. |

---

## Valeur retournée

Retourne un objet `Promise` qui se résout en un objet `PaginatedObjectsResponse` :

```json title="Response"
{
  "data": [
    { "data": { "objectId": "0xA...", "version": "1", "type": "0x2::coin::Coin<0x2::sui::SUI>" } },
    { "data": { "objectId": "0xB...", "version": "4", "type": "0x2::coin::Coin<0x2::sui::SUI>" } }
  ],
  "hasNextPage": true,
  "nextCursor": "0x12345...ResultCursor"
}
```

L’enveloppe de la réponse comprend les champs suivants :

| Champ | Type | Description |
| :--- | :--- | :--- |
| `data` | `SuiObjectResponse[]` | Tableau des enveloppes de réponse pour la page actuelle. |
| `hasNextPage` | `boolean` | Indique s’il existe d’autres pages d’objets. |
| `nextCursor` | `string \| null` | Token de pagination opaque à passer en tant que `cursor` lors de l’appel suivant. Si `hasNextPage` est `false`, alors `nextCursor` est `null`. |

---

## Exemples d’utilisation

### Récupérer la première page d’un inventaire
Retirer les 5 premiers objets appartenant à une adresse donnée.

```javascript title="basicInventory.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    limit: 5,
    options: { showType: true }
});

response.data.forEach((item) => {
    if (item.data) {
        console.log(`ID: ${item.data.objectId}, Type: ${item.data.type}`);
    }
});
```

### Filtrer les actifs en fonction de leur type
Rechercher uniquement les objets de type SUI appartenant à un utilisateur. SUI est la monnaie native du réseau ; exclure les autres tokens et NFTs.

```javascript title="filterCoins.js"
const response = await client.getOwnedObjects({
    owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
    filter: {
        StructType: '0x2::coin::Coin<0x2::sui::SUI>'
    },
    options: { showContent: true }
});

console.log(`Found ${response.data.length} SUI coin objects`);
```

### Afficher les objets possédés de manière paginée
Utilisez une boucle `while` pour traiter tous les objets appartenant à une adresse :

```javascript title="pagination.js"
let hasNextPage = true;
let nextCursor = null;
const allObjects = [];

while (hasNextPage) {
    const response = await client.getOwnedObjects({
        owner: '0x0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef',
        cursor: nextCursor,
        limit: 50
    });

    allObjects.push(...response.data);
    
    hasNextPage = response.hasNextPage;
    nextCursor = response.nextCursor;
}

console.log(`Total objects fetched: ${allObjects.length}`);
```

---

## Erreurs courantes

| Code d’erreur | Cause | Solution |
| :--- | :--- | :--- |
| `cursor_invalid` | La chaîne de caractères `cursor` est expirée, a un format invalide, ou provient d’une autre requête. | Transmettez la chaîne de caractères exacte retournée par `nextCursor` à partir de la requête précédente. |
| `limit_exceeded` | La donnée `limit` demandée dépasse la limite de taille des pages de FullNode, qui est généralement de 50 éléments. | Définissez `limit` pour qu’il ne retourne que 50 éléments au maximum. |

---

## Voir aussi

- [`getObject`](https://pvega62.github.io/software/fr/docs/typescript-tutorial/api-reference/api-get-object.md) Retrouve les détails d’un objet en chaîne.
- [`multiGetObjects`](https://pvega62.github.io/software/fr/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) Récupère les détails de plusieurs objets en une seule requête de lot.
- [Comment récupérer des données d’objet](https://pvega62.github.io/software/fr/docs/typescript-tutorial/sui-data-fetcher.md) Propose un tutoriel pas à pas pour l’utilisation des opérations de lecture en Node.js.
- [L’architecture SuiClient](https://pvega62.github.io/software/fr/docs/typescript-tutorial/sui-client-concept.md) Explique la conception conceptuelle de `SuiClient` et des opérations de lecture.
