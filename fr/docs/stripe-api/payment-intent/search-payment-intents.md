# Rechercher les intentions de paiement

> Rechercher des données historiques sur les intentions de paiement en utilisant le langage de requête de recherche de Stripe.

Les requêtes concernant les intentions de paiement historiques (PaymentIntents) correspondent aux clauses de recherche structurées. Elles prennent en charge la correspondance des champs tels que le montant, la monnaie, le client, l’état et les métadonnées.

GET `https://api.stripe.com/v1/payment_intents/search`

:::warning[Latence de cohérence]

Ne pas utiliser l’API de recherche pour l’exécution des commandes en temps réel ou pour les flux de confirmation après écriture. L’indexation se déroule de manière asynchrone ; les enregistrements nouvellement créés apparaissent généralement en moins d’une minute dans des conditions normales. En cas d’incident sur la plateforme, le retard d’indexation peut atteindre une heure. Utilisez l’extrémité [ListPaymentIntents](https://pvega62.github.io/software/fr/docs/stripe-api/payment-intent/list-payment-intents.md) ou les événements webhook lorsque la cohérence immédiate est importante.

:::

## Exemples

**cURL**

```bash title="cURL"
curl -G -X GET https://api.stripe.com/v1/payment_intents/search \
  -u "sk_test_51Mz0...:" \
  --data-urlencode "query=status:'succeeded' AND metadata['order_id']:'ord_9921'" \
  -d "limit=5"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const results = await stripe.paymentIntents.search({
  query: "status:'succeeded' AND metadata['order_id']:'ord_9921'",
  limit: 5,
});

console.log(`Matched ${results.data.length} payment intents`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

results = stripe.PaymentIntent.search(
    query="status:'succeeded' AND metadata['order_id']:'ord_9921'",
    limit=5,
)

print(f"Matched {len(results.data)} payment intents")
```

## Paramètres

### Paramètres de requête

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `query` | Chaîne de caractères | Obligatoire | Chaîne de requête de recherche utilisant la syntaxe de recherche de Stripe, par exemple `status:'succeeded' AND amount>2000`. |
| `limit` | Entier | Obligatoire | Nombre de enregistrements à afficher par page. La valeur par défaut est 10. |
| `page` | Chaîne de caractères | Obligatoire | Curseur de pagination. Indiquez le token `next_page` retourné par une réponse précédente pour obtenir la prochaine portion des données. |
| `expand[]` | Un tableau de chaînes de caractères | Optionnel | Étend les attributs imbriqués des objets correspondants, tels que `expand[]=data.customer`. |

## Réponses

| Code | Statut | Description |
|------|--------|-------------|
| `200` | OK | Retourne les enregistrements correspondant à la recherche ainsi que les tokens de pagination. |
| `400` | Demande incorrecte | L’expression de recherche contient une erreur de syntaxe ou utilise un filtre de champ non pris en charge. |
| `401` | Accès non autorisé | Clé secrète manquante ou expirée. |

### Exemple de réponse

`200: OK`

```json title="Response"
{
  "object": "search_result",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "metadata": {
        "order_id": "ord_9921"
      },
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "next_page": null,
  "total_count": 1,
  "url": "/v1/payment_intents/search"
}
```

### Attributs de la réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `object` | Chaîne de caractères | Identifiant constant. Retourne toujours `search_result`. |
| `data` | Tableau d’objets | Objets de type PaymentIntent correspondant à la requête de recherche. |
| `has_more` | Booleen | Vaut `true` si des enregistrements supplémentaires correspondent à la requête. |
| `next_page` | Chaîne de caractères | Token de curseur transmis à `page` lors des appels ultérieurs. Retourne `null` lorsque plus aucune page n’est disponible. |
| `total_count` | Entier | Nombre approximatif d’enregistrements correspondants. |
| `url` | Chaîne de caractères | Adresse relative de la ressource recherchée. |

## Réponses d’erreur

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `search_query_syntax_error` | Vérifie la correspondance des citations, les opérateurs booleens (`AND`, `OR`, `NOT`) et les noms des champs par rapport à la référence de recherche. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "search_query_syntax_error",
    "message": "Malformed search query: unclosed quote at position 18",
    "param": "query"
  }
}
```

## Règles de pagination de la recherche

La pagination de la recherche diffère des points de terminaison standards de la liste fournis par Stripe :
- Il est interdit d’utiliser les symboles `starting_after` ou `ending_before` avec les points de terminaison de recherche.
- Lisez la valeur du champ `next_page` dans la réponse ; si elle n’est pas nulle, fournissez-la directement en tant que `page=<next_page>`.
- Les jetons utilisés pour le curseur de recherche expirent après 30 minutes.

## Points de terminaison et concepts connexes

- [List PaymentIntents](https://pvega62.github.io/software/fr/docs/stripe-api/payment-intent/list-payment-intents.md) – Point de terminaison standard permettant de lister les intentions de paiement avec une cohérence des données immédiate.
- [Concept de pagination](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/pagination.md) – Comparaison des déplacements du curseur avec le système de pagination basé sur les jetons de recherche.
