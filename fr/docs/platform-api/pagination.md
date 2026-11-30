# Pagination avec des curseurs

> L’enveloppe du curseur pour la requête GET /animals, les limites de pagination, et un boucle qui s’arrête à la dernière page plutôt qu’à un tableau vide.

La fonction `GET /animals` retourne une seule page à la fois. Chaque réponse contient les données de la page, un indicateur pour la page suivante, ainsi qu’un signal indiquant s’il existe une autre page.

```json title="200 OK"
{
  "data": [
    { "id": "pet_krypto_210", "name": "Krypto", "status": "AVAILABLE" },
    { "id": "pet_luna_118", "name": "Luna", "status": "AVAILABLE" }
  ],
  "next_cursor": "eyJvZmZzZXQiOjQwfQ",
  "has_more": true
}
```

## Paramètres

| Paramètre | Type | Valeur par défaut | Plage de valeurs |
|---|---|---|---|
| `limit` | integer | 20 | 1 to 100 |
| `cursor` | Chaîne de caractères | Aucun | La valeur `next_cursor` de la page précédente |

Omettre `cursor` lors de la première appelation ; chaque appel ultérieur transmet la valeur retournée par la réponse précédente, sans modification.

## Lisez le drapeau, pas l’array

Une page peut contenir moins de lignes que le nombre indiqué par `limit`, et pourtant en inclure davantage, car les filtres s’exécutent après le tri des données. Le fait qu’une page affiche vingt lignes ne donne aucune information sur le nombre de lignes restantes.

`has_more: false` marque la fin d’une boucle, et `next_cursor` renvoie la valeur de `null` sur la même page. Une boucle qui utilise un tableau vide (`data`) s’arrêtera prématurément, ce qui entraînera une perte de ressources. Une boucle qui utilise le tableau `has_more` s’arrêtera exactement une seule fois.

## Parcourez chaque page

```bash
cursor=""
while :; do
  page=$(curl -s -G https://api.bludhavenpets.com/v1/animals \
    --data-urlencode "status=AVAILABLE" \
    --data-urlencode "limit=100" \
    --data-urlencode "cursor=${cursor}")
  echo "$page" | jq -r '.data[] | [.id, .name] | @tsv'
  has_more=$(echo "$page" | jq -r '.has_more')
  [ "$has_more" = "true" ] || break
  cursor=$(echo "$page" | jq -r '.next_cursor')
done
```

```javascript title="Node.js"
async function listAvailableAnimals(token) {
  const animals = [];
  let cursor = '';

  for (;;) {
    const url = new URL('https://api.bludhavenpets.com/v1/animals');
    url.searchParams.set('status', 'AVAILABLE');
    url.searchParams.set('limit', '100');
    if (cursor) url.searchParams.set('cursor', cursor);

    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (!response.ok) throw new Error(`List failed with ${response.status}`);

    const page = await response.json();
    animals.push(...page.data);
    if (!page.has_more) return animals;
    cursor = page.next_cursor;
  }
}
```

```python title="Python"
import requests


def list_available_animals(token):
    animals = []
    cursor = ""
    while True:
        params = {"status": "AVAILABLE", "limit": 100}
        if cursor:
            params["cursor"] = cursor
        response = requests.get(
            "https://api.bludhavenpets.com/v1/animals",
            params=params,
            headers={"Authorization": f"Bearer {token}"},
            timeout=20,
        )
        response.raise_for_status()
        page = response.json()
        animals.extend(page["data"])
        if not page["has_more"]:
            return animals
        cursor = page["next_cursor"]
```

## Traiter le curseur comme opaque

Traitez le curseur comme étant « opaque » (c’est-à-dire qu’il ne doit pas être utilisé pour interagir directement avec les données)

La valeur codée représente une position choisie par le serveur. Un client qui la décode et construit ses propres données peut rencontrer des problèmes lorsque le formatage de cette valeur change ; ce changement n’est pas prévu par le contrat initial.

Transmettez la valeur telle quelle, sans la tronquer, la décoder ni la reformater. Elle doit pouvoir être incluse dans un paramètre de requête ; certains proxy peuvent toutefois couper une partie de la valeur s’ils la jugent excessive. Conservez l’intégralité de la valeur transmise.

## Garder les filtres fixes

Gardez les filtres inchangés pendant toute la session de navigation

Le curseur appartient au jeu de filtres qui l’a générée. Envoyez constamment les valeurs `status`, `species`, `branch_id` et `temperament_tag` sans les modifier, sur chaque page visitée.

Si vous modifiez un filtre en cours de session, la position indiquée ne correspond plus aux mêmes résultats. Il faut alors recommencer depuis la valeur initiale `cursor` ; c’est d’ailleurs ce que fait une boîte de recherche à chaque saisie.

## Les collections retournent toutes les données disponibles

Les valeurs `GET /retail/inventory` et `GET /animals/{animalId}/health-records` renvoient un objet complet, et non une seule page de données. L’inventaire contient une carte des références produits (SKU), et chaque enregistrement de santé est associé à un seul animal.

Un client qui écrit dans le format spécifié par le contrat gère ces deux cas en utilisant la même variable `Array.isArray(body.data)`. Lisez les données telles qu’elles sont déclarées dans le contrat, et non en supposant qu’il s’agit d’une liste.

## Guides connexes

- [Détails des erreurs et des problèmes](https://pvega62.github.io/software/fr/docs/platform-api/errors.md) : ce qu’un résultat `400` retourne lorsqu’une requête `limit` est incorrecte.
- [Limites de fréquence](https://pvega62.github.io/software/fr/docs/platform-api/rate-limits.md) : les erreurs 429 qui peuvent être générées par une boucle de chargement de page trop lente (page “lourde” en termes de ressources).
- [Référence API interactive](https://pvega62.github.io/software/fr/docs/platform-api/reference.md) : exécutez le paramètre `cursor` via le portail d’essai (sandbox).
