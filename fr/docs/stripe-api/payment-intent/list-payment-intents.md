# Liste toutes les intentions de paiement

> Consultez et filtrez les données historiques relatives aux intentions de paiement à l’aide d’une pagination basée sur un curseur.

Remarque: Exécutez toujours cette requête depuis votre serveur ; ne divulguez pas les clés API secrètes dans le code du côté client.

GET `https://api.stripe.com/v1/payment_intents`

:::note[Sécurité]

Effectuez toujours cet appel depuis votre serveur. Ne divulguez pas de clés API confidentielles dans le code côté client.

:::

## Exemples

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/payment_intents?limit=3&customer=cus_9921" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntents = await stripe.paymentIntents.list({
  limit: 3,
  customer: 'cus_9921',
});

console.log(`Fetched ${paymentIntents.data.length} records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intents = stripe.PaymentIntent.list(
    limit=3,
    customer="cus_9921",
)

print(f"Fetched {len(payment_intents.data)} records")
```

## Paramètres

### Paramètres de requête

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `limit` | Entier | Opcional | Nombre d’objets à retourner. La valeur par défaut est 10. |
| `starting_after` | string | Obligatoire | Pointeur de curseur. Fournir une ID d’objet pour récupérer la prochaine portion des résultats créés avant cet enregistrement. |
| `ending_before` | string | Obligatoire | Pointeur de curseur. Fournir une ID d’objet pour récupérer la portion de résultats précédente. |
| `customer` | string | Obligatoire | Filtrer les résultats pour ne retourner que les éléments PaymentIntents associés à une ID de client spécifique. |
| `created` | object | Obligatoire | Filtrer par timestamp Unix à l’aide d’opérateurs de comparaison tels que `created[gte]=1690000000`. |
| `expand[]` | tableau de chaînes | Obligatoire | Développer les attributs imbriqués pour chaque élément retourné, comme indiqué par `expand[]=data.latest_charge`. |

## Réponses

| Code | Statut | Description |
|------|--------|-------------|
| `200` | OK | Retourne une liste paginée de PaymentIntents. |
| `400` | Bad Request | Erreur de validation des paramètres (par exemple, spécifier un limite supérieure à 100). |
| `401` | Unauthorized | Clé secrète manquante ou expirée. |

### Exemple de réponse

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "object": "payment_intent",
      "amount": 2120,
      "amount_received": 2120,
      "currency": "usd",
      "customer": "cus_9921",
      "status": "succeeded",
      "created": 1754447247
    }
  ],
  "has_more": false,
  "url": "/v1/payment_intents"
}
```

### Attributs de réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `object` | Chaîne de caractères | Identifiant constant. Retourne toujours `list`. |
| `data` | Tableau d’objets | Un tableau contenant des objets PaymentIntent correspondant aux filtres de votre requête. |
| `has_more` | Booleen | Set à `true` si des enregistrements supplémentaires existent au-delà de la fenêtre actuelle. |
| `url` | Chaîne de caractères | Adresse de ressource relative pour la collection. |

## Réponses d'erreur

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | Veuillez saisir la valeur `limit` sous forme d’entier compris entre 1 et 100. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "limit",
    "message": "Limit must be a number between 1 and 100"
  }
}
```

## Fonctionnement de la pagination par curseur

Stripe utilise une pagination basée sur un curseur, avec `starting_after` et `ending_before` plutôt que des numéros de page ou des décalages. Pour passer à la page suivante :
1. Effectuez votre demande initiale en utilisant `limit=100`.
2. Si `has_more` est égal à `true`, lisez la valeur de `id` correspondante à l’élément le plus récent de l’array `data`.
3. Appelez à nouveau l’endpoint en transmettant à nouveau la valeur `starting_after=<last_id>`.

## Points de terminaison et concepts associés

- [Créer un PaymentIntent](https://pvega62.github.io/software/fr/docs/stripe-api/payment-intent/create-payment-intent.md) : Initiez des transactions de paiement.
- [Concept de pagination](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/pagination.md) : Découvrez en détail la sémantique du curseur et les règles de filtrage.
- [Rechercher des PaymentIntents](https://pvega62.github.io/software/fr/docs/stripe-api/payment-intent/search-payment-intents.md) : Exécutez des requêtes de recherche structurées au format Lucene sur les données historiques.
