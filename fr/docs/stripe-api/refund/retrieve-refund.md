# Obtenir un remboursement

> Vérifiez l’état du règlement, les détails de la carte de destination et les numéros de référence de l’acquéreur pour un remboursement effectué.

Récupère les détails d’un remboursement existant à partir de son identifiant unique.

GET `https://api.stripe.com/v1/refunds/{id}`

:::note[Suivi du réseau de cartes]

Lors du remboursement de paiements par carte, vérifiez la valeur de `destination_details.card.reference` pour obtenir le numéro de référence de l’acquéreur (Acquirer Reference Number – ARN). Les clients peuvent fournir ce numéro à leur banque afin de suivre le processus de créditisation en cas de retard dans le traitement des fonds, qui dépasse les délais standards de cinq à dix jours.

:::

## Paramètres

**cURL**

```bash title="cURL"
curl -X GET https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.retrieve(
  're_1Nispe2eZvKYlo2Cd31jOCgZ'
);
console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.retrieve("re_1Nispe2eZvKYlo2Cd31jOCgZ")
print(f"Refund status: {refund.status}")
```

## Réponses possibles

### Variables de chemin

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `id` | Chaîne de caractères | Obligatoire | Identifiant unique pour le remboursement, préfixé par `re_`. |

### Paramètres de requête

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `expand[]` | Un tableau de chaînes de caractères | Opcional | Affiche les ressources associées en ligne. Prend en charge les valeurs `expand[]=payment_intent` et `expand[]=balance_transaction`. |

## Réponses

| Code          | État        | Description            |
|------|--------|-------------|
| `200` | OK | Retourne l’objet de remboursement demandé. |
| `401` | Accès non autorisé | Clé secrète manquante ou expirée. |
| `404` | Introuvable | Stripe ne trouve aucune information de remboursement correspondante. |

### Exemple de réponse

`200: OK`

```json title="Response"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "destination_details": {
    "card": {
      "reference": "12345678901234567890123",
      "reference_status": "available",
      "reference_type": "acquirer_reference_number",
      "type": "refund"
    },
    "type": "card"
  },
  "metadata": {},
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### Attributs de réponse

| Attribut          | Type            | Description                                                                                                 |
|-----------|------|-------------|
| `id` | Chaîne de caractères | Identifiant unique pour le remboursement, préfixé par `re_`. |
| `object` | Chaîne de caractères | Identifiant constant. Retourne toujours `refund`. |
| `amount` | Entier | Montant total remboursé, exprimé dans la plus petite unité monétaire. |
| `balance_transaction` | Chaîne de caractères | ID du enregistrement de transaction créé dans votre compte. Pouvant être étendu. |
| `charge` | Chaîne de caractères | ID de la charge qui a été remboursée. |
| `destination_details` | Objet | Détails sur la manière dont Stripe a acheminé les fonds. Pour les remboursements par carte, contient l’état de référence, le type de réseau et l’ARN. |
| `payment_intent` | Chaîne de caractères | ID de l’intention de paiement associée. |
| `status` | Chaîne de caractères | État de règlement. Les valeurs possibles sont `pending`, `requires_action`, `succeeded`, `failed` ou `canceled`. |

## Réponses d’erreur

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `404` | `invalid_request_error` | `resource_missing` | Vérifiez si l’identifiant du remboursement existe dans l’environnement actuel. |

`404: Not Found`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "resource_missing",
    "message": "No such refund: re_missing9921",
    "param": "id"
  }
}
```

## Points de terminaison et concepts connexes

- [Créer un remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/create-refund.md). Initier des remboursements complets ou partiels.
- [Mettre à jour un remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/update-refund.md). Modifier les métadonnées des enregistrements de remboursement existants.
- [Lister les remboursements](https://pvega62.github.io/software/fr/docs/stripe-api/refund/list-refunds.md). Afficher les historiques des remboursements effectués.
