# Récupérer le solde

> Récupérer le montant actuel disponible pour le paiement ainsi que les opérations en attente de règlement dans toutes les devises supportées.

Récupère le solde actuel du compte, réparti entre fonds disponibles et règlements en attente, dans toutes les devises prises en charge.

GET `https://api.stripe.com/v1/balance`

:::note[Sécurité]

Appelez toujours cet endpoint depuis votre serveur sécurisé ; ne divulguez jamais les clés secrètes dans les applications clients.

:::

## Exemples

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const balance = await stripe.balance.retrieve();
console.log('Available USD:', balance.available[0].amount);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

balance = stripe.Balance.retrieve()
print(f"Available USD: {balance.available[0].amount}")
```

## Paramètres

### Paramètres de requête

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `expand[]` | Un tableau de chaînes de caractères | Opcional | Identifie les objets imbriqués à afficher en ligne. Vérifiez les chemins pris en charge dans la référence API pour votre type de compte. |

## Réponses

| Code | Statut | Description |
|------|--------|-------------|
| `200` | OK | Retourne l’objet détaillant le solde complet. |
| `401` | Non autorisé | La demande ne contenait pas de clé API valide ou une clé secrète expirée. |
| `403` | Interdit | La clé utilisée n’a pas les droits de lecture sur la ressource “Balance”. |

### Exemple de réponse

`200: OK`

```json title="Réponse"
{
  "object": "balance",
  "available": [
    {
      "amount": 202900,
      "currency": "usd",
      "source_types": {
        "card": 202900
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 42000,
      "currency": "usd",
      "source_types": {
        "card": 42000
      }
    }
  ],
  "instant_available": [
    {
      "amount": 150000,
      "currency": "usd",
      "source_types": {
        "card": 150000
      }
    }
  ],
  "refund_and_dispute_prefunding": {
    "available": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ],
    "pending": [
      {
        "amount": 0,
        "currency": "usd"
      }
    ]
  }
}
```

### Attributs de réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `object` | string | Identifiant constant. Toujours vaut `balance`. |
| `available` | tableau d’objets | Fonds disponibles pour transfert ou paiement par monnaie. Chaque élément contient `amount`, `currency` et `source_types`. |
| `pending` | tableau d’objets | Fonds non encore liquidés suite à des paiements récents, par monnaie. Les fonds deviennent disponibles après l’achèvement du règlement bancaire. |
| `instant_available` | Un ensemble d’objets | Les fonds éligibles à un paiement immédiat par carte de débit lors de l’inscription aux services Instant Payouts. |
| `refund_and_dispute_prefunding` | Un objet | Des réserves préfinancées destinées à couvrir les litiges et les remboursements des clients. |
| `livemode` | Une valeur booléenne | La valeur est `true` pour les transactions en production réelle et `false` en mode de test. |

## Réponses aux erreurs

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `401` | `invalid_request_error` | `api_key_expired` | Rotation de la clé secrète dans le tableau de bord de Stripe, puis mise à jour des variables d’environnement de la déploiement. |
| `403` | `invalid_request_error` | Aucun code stable disponible. Le message d’erreur indique l’autorisation manquante. | Accordez l’accès en lecture à la clé API restreinte sur la ressource “Balance”. |

`401: Unauthorized`

```json title="Réponse"
{
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid API Key provided: sk_test_********************1234"
  }
}
```

## Idempotence et mise en cache

- **Idempotence.** `GET /v1/balance` lit les données ; Stripe ignore donc les clés liées à l’idempotence.
- **Cacheage.** Stripe calcule les montants de solde en temps réel. Ne consultez pas cet endpoint dans un boucle trop rapide ; surveillez plutôt les webhook de `balance.available`.

## Étendues associées

- [Obtenir une information sur une transaction de solde](https://pvega62.github.io/software/fr/docs/stripe-api/balance/retrieve-balance-transaction.md). Examiner le livre des transactions sous-jacent aux montants réglés.
- [Concept de flux monétaire](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/money-flow.md). Consulter le cycle de vie en cinq étapes de la régularisation des paiements.
