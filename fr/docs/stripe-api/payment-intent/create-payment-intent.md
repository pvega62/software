# Créer un objet PaymentIntent

> « Créez un objet PaymentIntent pour initier et suivre l’ensemble du processus de commande et de règlement du client. »

Crée un objet de type `PaymentIntent` pour lancer et suivre le cycle de paiement d’un client, depuis la création de l’intention de paiement jusqu’à l’autorisation et à la capture des fonds.

POST `https://api.stripe.com/v1/payment_intents`

:::note[Sécurité]

Instructions d’utilisation : Exécutez toujours cette fonction depuis votre serveur. Transmettez la valeur `client_secret` retournée à votre application cliente pour collecter les détails de la carte via Stripe Elements. Ne révélez jamais les clés API secrètes dans le code du navigateur.

:::

## Exemples

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/payment_intents \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: order_checkout_9921_init" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "automatic_payment_methods[enabled]=true" \
  -d "metadata[order_id]=ord_9921"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2120,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
    metadata: { order_id: 'ord_9921' },
  },
  {
    idempotencyKey: 'order_checkout_9921_init',
  }
);

console.log('Client secret:', paymentIntent.client_secret);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

payment_intent = stripe.PaymentIntent.create(
    amount=2120,
    currency="usd",
    automatic_payment_methods={"enabled": True},
    metadata={"order_id": "ord_9921"},
    idempotency_key="order_checkout_9921_init",
)

print(f"Client secret: {payment_intent.client_secret}")
```

## Paramètres

### Paramètres de corps

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `amount` | Entier | Obligatoire | Montant à facturer dans la plus petite unité de la monnaie. Indiquez `2120` pour facturer 21,20 dollars. |
| `currency` | string | Obligatoire | Code de monnaie en trois lettres minuscules, tel que `usd` ou `eur`. |
| `automatic_payment_methods` | object | Optionnel | Affiche dynamiquement les méthodes de paiement supportées en fonction de l’emplacement du client et de son appareil. Fournir `automatic_payment_methods[enabled]=true`. |
| `customer` | string | Optionnel | Identifiant d’un objet Client existant (`cus_123`). L’ajout d’un client permet de sauvegarder ses cartes pour une utilisation ultérieure. |
| `description` | string | Optionnel | Chaîne de texte arbitraire décrivant la transaction à des fins de comptabilité interne. Maximum 1 000 caractères. |
| `metadata` | object | Optionnel | Paires clé-valeur pour stocker des références structurées personnalisées. Maximum 50 clés, avec des clés limitées à 40 caractères. |
| `capture_method` | string | Optionnel | Valeur par défaut : `automatic`. Fournir `manual` pour autoriser le prélèvement immédiatement et conserver les données pendant jusqu’à 7 jours. |
| `confirm` | boolean | Optionnel | Si `true` est activé, une tentative de confirmation du PaymentIntent est immédiatement effectuée avec la méthode de paiement sélectionnée. |
| `payment_method` | string | Optionnel | Identifiant de la méthode de paiement (`pm_123`) à associer directement à cet intent. |
| `expand[]` | Un tableau de chaînes de caractères | Opcional | Identifie des ressources associées à afficher en ligne, comme `expand[]=latest_charge`. |

## Réponses

| Code | Statut | Description |
|------|--------|-------------|
| `200` | OK | Retourne l’objet PaymentIntent créé avec les informations fournies (`status: "requires_payment_method"`). |
| `400` | Demande incorrecte | Vérification des paramètres échouée en raison de l’absence de monnaie ou d’un montant non interprétable. |
| `401` | Accès non autorisé | Clé secrète manquante ou expirée. |
| `409` | Conflit | Une demande concurrente est déjà en cours avec cette clé d’idempotence. |

### Exemple de réponse

`200: OK`

```json title="Response"
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "amount_capturable": 0,
  "amount_received": 0,
  "automatic_payment_methods": {
    "enabled": true
  },
  "capture_method": "automatic",
  "client_secret": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9_secret_7sqfufxuIYiBhbw52Vi51Z47o",
  "confirmation_method": "automatic",
  "created": 1754447247,
  "currency": "usd",
  "customer": null,
  "livemode": false,
  "metadata": {
    "order_id": "ord_9921"
  },
  "status": "requires_payment_method"
}
```

### Attributs de la réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `id` | string | Identifiant unique pour le PaymentIntent, préfixé par `pi_`. |
| `object` | string | Identifiant constant. Retourne toujours `payment_intent`. |
| `amount` | integer | Montant total de la charge, exprimé dans la plus petite unité monétaire. |
| `client_secret` | string | Secret client éphémère utilisé par Stripe Elements sur votre front-end pour confirmer le paiement. |
| `status` | string | État actuel du cycle de vie. Débute à `requires_payment_method` avant de passer à `processing` ou `succeeded`. |
| `capture_method` | Chaîne de caractères | Soit `automatic`, soit `manual`. |
| `metadata` | Objet | Paires clé-valeur personnalisées stockées avec cette transaction. |
| `livemode` | Booleen | La valeur est `true` pour les transactions en production en temps réel, et `false` en mode test. |

## Réponses d’erreur

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `parameter_invalid_integer` | Convertissez `amount` en entier dans la plus petite unité monétaire, par exemple `2120`. |
| `409` | `idempotency_error` | `idempotency_key_in_use` | Une demande concurrente est en cours avec ce clé d’idempotence ; attendre et réessayer avec une stratégie de retente. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "param": "amount",
    "message": "Invalid integer: 21.20. You must provide an integer in cents (e.g. 2120)."
  }
}
```

## Idempotence et retentes sécurisées

Assurez-vous toujours d’inclure l’en-tête `Idempotency-Key` lors de la création d’une PaymentIntention. Si une attente réseau interrompt la demande, réenvoyez le même contenu de la demande avec la même clé. Stripe garantit que les clients ne seront jamais facturés deux fois pour des jetons d’idempotence identiques au cours d’une période de 24 heures.

## Points de terminaison et concepts connexes

- [Début rapide pour accepter des paiements](https://pvega62.github.io/software/fr/docs/stripe-api/quickstart/accept-a-payment.md) : Tutoriel pas à pas pour créer une intention de paiement et la confirmer dans le navigateur.
- [Concept d’idempotence](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/idempotency.md) : Comprendre le mécanisme de cache sur 24 heures et la gestion des conflits.
- [Liste des Intentions de paiement](https://pvega62.github.io/software/fr/docs/stripe-api/payment-intent/list-payment-intents.md) : Afficher et filtrer les intentions de paiement historiques.
