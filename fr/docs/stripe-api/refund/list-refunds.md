# Afficher la liste de tous les remboursements

> Retrouver une collection paginée de remboursements historiques filtrés par type de paiement ou intention de paiement.

Exécutez cette requête depuis votre serveur. Ne divulguez pas les clés API secrètes dans le code du côté client.

GET `https://api.stripe.com/v1/refunds`

:::note[Sécurité]

Exécutez cet appel depuis votre serveur. Ne divulguez pas les clés API confidentielles dans le code côté client.
:::

## Exemples

**cURL**

```bash title="cURL"
curl -X GET "https://api.stripe.com/v1/refunds?limit=3&charge=ch_1NirD82eZvKYlo2CIvbtLWuY" \
  -u "sk_test_51Mz0...:"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refunds = await stripe.refunds.list({
  limit: 3,
  charge: 'ch_1NirD82eZvKYlo2CIvbtLWuY',
});

console.log(`Fetched ${refunds.data.length} refund records`);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refunds = stripe.Refund.list(
    limit=3,
    charge="ch_1NirD82eZvKYlo2CIvbtLWuY",
)

print(f"Fetched {len(refunds.data)} refund records")
```

## Paramètres

### Paramètre Type Obligatoire Description

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `limit` | chaîne de caractères | Optionnel | Pointeur de curseur. Indiquez l'ID d'un objet pour récupérer la partie suivante des enregistrements. |
| `starting_after` | Chaîne de caractères | Opcional | Pointeur de curseur. Transmettre une identité d’objet (`re_123`) pour récupérer la portion suivante des enregistrements. |
| `ending_before` | Chaîne de caractères | Opcional | Pointeur de curseur. Transmettre une identité d’objet (`re_123`) pour récupérer la portion de données correspondante. |
| `charge` | Chaîne de caractères | Opcional | Filtrer les remboursements effectués pour un identifiant de paiement spécifique (`ch_123`). |
| `payment_intent` | Chaîne de caractères | Optionnel | Filtrer les remboursements effectués pour un PaymentIntent spécifique (`pi_123`). |
| `created` | Objet | Opcional | Filtrer par empreinte temporelle Unix à l’aide d’opérateurs de comparaison tels que `created[gte]=1690000000`. |
| `expand[]` | Un tableau de chaînes de caractères | Opcional | Développe les attributs imbriqués pour chaque élément retourné, comme `expand[]=data.balance_transaction`. |

## Réponses

| Code | Statut | Description |
|------|--------|-------------|
| `200` | Accès non autorisé | Clé API manquante ou expirée. |
| `400` | Demande incorrecte | Vérification des paramètres échouée (par exemple, spécification d’une limite invalide). |
| `401` | Accès non autorisé | Clé secrète manquante ou expirée. |

### Exemple de réponse

`200: OK`

```json title="Response"
{
  "object": "list",
  "data": [
    {
      "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
      "object": "refund",
      "amount": 2120,
      "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
      "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
      "created": 1692942318,
      "currency": "usd",
      "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
      "reason": "requested_by_customer",
      "status": "succeeded"
    }
  ],
  "has_more": false,
  "url": "/v1/refunds"
}
```

### Attributs de réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `object` | Chaîne de caractères | Identifiant constant. Retourne toujours `list`. |
| `data` | Tableau d’objets | Un tableau contenant les objets de remboursement qui correspondent aux filtres de votre requête. |
| `has_more` | Booleen | Set à `true` si des enregistrements supplémentaires existent au-delà de la fenêtre actuelle. |
| `url` | Chaîne de caractères | Adresse de ressource relative pour la collection. |

## Réponses aux erreurs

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

## Points de terminaison et concepts associés

- [Créer un remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/create-refund.md) : Effectuer de nouveaux remboursements complets ou partiels pour les clients.
- [Créer une remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/retrieve-refund.md) : Effectuer de nouvelles remboursements complets ou partielles pour le client.
- [Concept de pagination](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/pagination.md). Guide à l’itération du curseur à l’aide de `starting_after`.
