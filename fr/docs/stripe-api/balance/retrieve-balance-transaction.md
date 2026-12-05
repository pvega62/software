# Récupérer une transaction de solde

> Examiner les montants bruts, la répartition des frais de traitement et les règlements nets pour un événement comptable individuel.

Récupère un enregistrement de transaction de solde à partir de son identifiant. Chaque transaction de solde consigne le mouvement comptable exact d’un paiement, d’un remboursement, d’un versement ou d’un litige.

GET `https://api.stripe.com/v1/balance_transactions/{id}`

:::note[Immuabilité du grand livre]

Une transaction de solde ne change jamais après avoir été créée par Stripe. Lorsqu’un paiement modifie son état ou qu’un remboursement est effectué, Stripe enregistre une nouvelle transaction de solde au lieu de modifier l’ancienne.

:::

## Exemples

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/balance_transactions/txn_1NirD82eZvKYlo2CIvbtLWuY \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const txn = await stripe.balanceTransactions.retrieve(
  'txn_1NirD82eZvKYlo2CIvbtLWuY'
);
console.log(`Net amount: ${txn.net} ${txn.currency}`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

txn = stripe.BalanceTransaction.retrieve("txn_1NirD82eZvKYlo2CIvbtLWuY")
print(f"Net amount: {txn.net} {txn.currency}")
```

## Paramètres

### Variables de chemin

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `id` | Chaîne de caractères | Obligatoire | L’identifiant de la transaction de solde, commençant par le préfixe `txn_`. |

### Paramètres de requête

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `expand[]` | Chaîne de caractères | Optionnel | Permet d’afficher les objets associés sous forme détaillée. Le paramètre `expand[]=source` peut être utilisé pour obtenir l’objet complet “Charge” ou “Refund”. |

## Réponses

| Code | Statut | Description |
|------|--------|-------------|
| `200` | OK | Retourne l’objet relatif à la transaction. |
| `400` | Demande incorrecte (Bad Request) | L’ID de la transaction envoyée par le client est mal formé, ou un paramètre d’expansion est invalide. |
| `401` | Unauthorized | Clé secrète manquante ou expirée. |
| `404` | Introuvable (Not Found) | Aucun ID de transaction correspondant n’existe dans le compte. |

### Exemple de réponse

`200: OK`

```json title="Réponse"
{
  "id": "txn_1NirD82eZvKYlo2CIvbtLWuY",
  "object": "balance_transaction",
  "amount": 2120,
  "available_on": 1693028800,
  "created": 1692942400,
  "currency": "usd",
  "description": "Payment for invoice inv_9921",
  "exchange_rate": null,
  "fee": 91,
  "fee_details": [
    {
      "amount": 91,
      "application": null,
      "currency": "usd",
      "description": "Stripe processing fees",
      "type": "stripe_fee"
    }
  ],
  "net": 2029,
  "reporting_category": "charge",
  "source": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "status": "available",
  "type": "charge"
}
```

### Attributs de réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `id` | Chaîne de caractères    | Identifiant unique de l’enregistrement de transaction, préfixé par `txn_`. |
| `object` | Chaîne de caractères    | Identifiant constant ; renvoie toujours `balance_transaction`.         |
| `amount` | Entier           | Montant brut du mouvement comptable, exprimé dans la plus petite unité monétaire. |
| `available_on` | Horodatage        | Horodatage en époque Unix indiquant le moment où les fonds deviennent disponibles pour paiement. |
| `created` | Horodatage        | Horodatage en époque Unix indiquant le moment où Stripe a généré l’événement comptable. |
| `currency` | Chaîne de caractères | Code de monnaie en trois lettres minuscules, comme `usd`. |
| `fee` | Entier           | Total des frais de traitement déduits par Stripe, exprimé dans la plus petite unité monétaire. |
| `fee_details` | Tableau d’objets       | Décomposition détaillée des frais ; inclut les pourcentages de traitement de Stripe et les frais d’application. |
| `net` | Entier           | Impact net sur le compte, calculé comme `amount` moins `fee`.      |
| `reporting_category` | Chaîne de caractères | Catégorie de classification comptable, incluant `charge`, `refund` ou `payout`. |
| `source` | Chaîne de caractères    | Identifiant de la ressource source (`ch_`, `re_`, `po_`) ; peut être étendu pour obtenir l’objet complet. |
| `status` | Chaîne de caractères | État de règlement. Les valeurs sont `available` ou `pending`. |

## Réponses aux erreurs

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | Vérifiez que l’ID `txn_` existe dans votre environnement actuel. |

`404: Not Found`

```json title="Réponse"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such balance transaction: txn_invalid9999",
    "param": "id"
  }
}
```

## Idempotence et réconciliation

- L’idempotence ne s’applique pas aux opérations de lecture.
- Pour la réconciliation financière, calculez le total des règlements nets en additionnant les valeurs `net` pour toutes les transactions, plutôt que de suivre directement les frais.

## Étendues associées

- [Récupérer le solde](https://pvega62.github.io/software/fr/docs/stripe-api/balance/obtain-balance.md). Affichez les montants monétaires régulés et en attente.
- [Concept de flux de trésorerie](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/money-flow.md). Décomposition détaillée des calculs de frais et des calendriers de règlement.
