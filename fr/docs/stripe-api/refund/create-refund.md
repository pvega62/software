# Créer un remboursement

> Initier un remboursement complet ou partiel pour une transaction déjà effectuée.

Émet un remboursement total ou partiel d’un paiement ou d’un PaymentIntent capturé. Renvoie les fonds réglés sur le moyen de paiement d’origine du client, dans la devise de la transaction.

POST `https://api.stripe.com/v1/refunds`

:::note[Limites du solde]

Vous ne pouvez pas rembourser plus que le reste non remboursé d’un paiement capturé. Stripe refuse le remboursement d’un paiement déjà remboursé en totalité, ainsi que tout montant supérieur au solde restant.

:::

## Exemples

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_ord_9921_full" \
  -d "payment_intent=pi_3Rsx4dDtWMrPDtgt0mUrePJ9" \
  -d "amount=2120" \
  -d "reason=requested_by_customer"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_3Rsx4dDtWMrPDtgt0mUrePJ9',
    amount: 2120,
    reason: 'requested_by_customer',
  },
  {
    idempotencyKey: 'refund_ord_9921_full',
  }
);

console.log('Refund status:', refund.status);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.create(
    payment_intent="pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
    amount=2120,
    reason="requested_by_customer",
    idempotency_key="refund_ord_9921_full",
)

print(f"Refund status: {refund.status}")
```

## Paramètres

### Paramètres du corps

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `payment_intent` | Chaîne de caractères | Conditionnel | Identifiant de l’intention de paiement à rembourser. Indiquez soit `payment_intent`, soit `charge`. |
| `charge` | Chaîne de caractères | Conditionnel | Identifiant de la charge à rembourser (`ch_123`). Indiquez soit `payment_intent`, soit `charge`. |
| `amount` | Entier | Obligatoire ou non | Montant du remboursement dans la plus petite unité monétaire ; par exemple, 2120 pour 21,20 dollars. Omettre ce paramètre pour rembourser l’intégralité du solde restant. |
| `reason` | Chaîne de caractères | Opcional | Code de raison. Les valeurs autorisées sont `duplicate`, `fraudulent` ou `requested_by_customer`. Sélectionner `fraudulent` ajoute la méthode de paiement à votre liste de blocs Radar. |
| `metadata` | Objet | Optionnel | Paires clé-valeur pour références comptables internes. Jusqu’à 50 clés, dont la longueur ne doit pas dépasser 40 caractères. |
| `refund_application_fee` | booléen | Opcional | Lorsque `true` est activé, votre frais d’utilisation de l’application de la plateforme vous sont remboursés proportionnellement sur le compte connecté. |
| `reverse_transfer` | booléen | Opcional | Lorsque `true` est activé, les fonds transférés sont récupérés du compte connecté dans une proportion correspondant au montant du remboursement. |
| `expand[]` | Un tableau de chaînes de caractères | Opcional | Étend les attributs imbriqués de l’objet retourné, comme `expand[]=balance_transaction`. |

## Réponses

| Code | Statut | Description |
|------|--------|-------------|
| `200` | OK | Retourne l’objet de remboursement créé, contenant les informations indiquées par `status: "succeeded"` ou `"pending"`. |
| `400` | Demande incorrecte | La validation des paramètres a échoué car le montant du remboursement dépasse le solde restant. |
| `401` | Unauthorized | Clé secrète manquante ou expirée. |
| `409` | Conflit | Conflit d’idempotence résultant d’une tentative de remboursement simultanée. |

### Exemple de réponse

`200: OK`

```json title="Réponse"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {},
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### Attributs de réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `id` | string | Identifiant unique du remboursement, préfixé par `re_`. |
| `object` | string | Identifiant constant ; retourne toujours `refund`. |
| `amount` | integer | Montant total remboursé, exprimé dans la plus petite unité monétaire. |
| `balance_transaction` | string | Identifiant de l’enregistrement de la transaction de compensation montrant le mouvement des fonds (développable). |
| `charge` | string | Identifiant de la prestation qui a été remboursée. |
| `payment_intent` | string | Identifiant de l’intention de paiement qui a été remboursée. |
| `reason` | string | Code de raison fourni lors de la création du remboursement, ou `null`. |
| `status` | string | État de règlement : les valeurs possibles sont `pending`, `requires_action`, `succeeded`, `failed` ou `canceled`. |

## Réponses aux erreurs

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `charge_already_refunded` | Vérifiez l’état de la prestation dans votre base de données locale ; le solde de la prestation est déjà égal à zéro. |
| `400` | `invalid_request_error` | `amount_too_large` | Spécifiez un montant inférieur ou égal au solde non remboursé restant. |

`400: Bad Request`

```json title="Réponse"
{
  "error": {
    "type": "invalid_request_error",
    "code": "charge_already_refunded",
    "message": "The charge you are attempting to refund has already been refunded."
  }
}
```

## Idempotence et réconciliation via webhook

Fournissez toujours l’en-tête `Idempotency-Key` lors de l’initiation d’un remboursement. Si la connexion réseau est interrompue avant que le client ne reçoive la réponse 200, réenvoyez la demande identique. Stripe assure qu’aucun remboursement dupliqué n’est effectué pour les mêmes clés dans une fenêtre de 24 heures. Écoutez les webhook `charge.refunded` pour mettre à jour les états des commandes de manière asynchrone.

## Endpoints et concepts connexes

- [Liste des remboursements](https://pvega62.github.io/software/fr/docs/stripe-api/refund/list-refunds.md) : Retrouvez une liste des remboursements historiques, affichée de manière paginée.
- [Retirer un remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/retrieve-refund.md) : Consultez les numéros de suivi et les détails de règlement d’un remboursement spécifique.
- [Concept de flux de trésorerie](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/money-flow.md) : Examinez les frais retenu et les ajustements de solde lors des événements de remboursement.
