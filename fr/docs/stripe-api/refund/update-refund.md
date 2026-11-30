# Mise à jour d’un remboursement

> Mise à jour des métadonnées personnalisées (clé-valeur) associées à un enregistrement de remboursement existant.

Exemples: …

POST `https://api.stripe.com/v1/refunds/{id}`

:::note[Données financières immuables]

Vous pouvez mettre à jour la valeur de `metadata` lors d’un remboursement, à tout moment. Vous ne pouvez pas modifier le montant du remboursement ni les détails de la carte de destination.

:::

## Réponses possibles

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_meta_ticket_8821" \
  -d "metadata[internal_support_ticket]=ticket_8821" \
  -d "metadata[approved_by]=ops_manager_2"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.update(
  're_1Nispe2eZvKYlo2Cd31jOCgZ',
  {
    metadata: {
      internal_support_ticket: 'ticket_8821',
      approved_by: 'ops_manager_2',
    },
  },
  {
    idempotencyKey: 'refund_meta_ticket_8821',
  }
);

console.log('Updated metadata:', refund.metadata);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.modify(
    "re_1Nispe2eZvKYlo2Cd31jOCgZ",
    metadata={
        "internal_support_ticket": "ticket_8821",
        "approved_by": "ops_manager_2",
    },
    idempotency_key="refund_meta_ticket_8821",
)

print(f"Updated metadata: {refund.metadata}")
```

## Paramètres

### Variables de chemin

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `id` | Chaîne de caractères | Obligatoire | Identifiant unique pour le remboursement, préfixé par `re_`. |

### Paramètres de en-tête

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `Idempotency-Key` | Chaîne de caractères | Recommandé | Clé générée par le client qui permet d’assurer la sécurité des mises à jour réessayées. Stripe rediffuse la réponse stockée pendant 24 heures lorsque la clé et le corps de la demande correspondent. |

### Paramètres de corps

| Paramètre | Type | Obligatoire | Description |
|-----------|------|----------|-------------|
| `metadata` | Objet | Opcional | Paires clé-valeur pour des références internes. Définir une clé comme une chaîne vide (`""`) supprime cette clé. Maximum de 50 clés. |
| `expand[]` | Un tableau de chaînes de caractères | Opcional | Identifie les attributs imbriqués dans l’objet retourné pour les afficher en ligne. |

## Réponses

| Code          | État        | Description            |
|------|--------|-------------|
| `200` | OK | Retourne l’objet de remboursement mis à jour. |
| `400` | Demande incorrecte | La validation des paramètres a échoué car les clés de métadonnées dépassent la limite de caractères autorisée. |
| `400` | Demande incorrecte | Une valeur de `Idempotency-Key` déjà utilisée a été envoyée avec un corps de demande différent. |
| `401` | Accès non autorisé | Clé secrète manquante ou expirée. |
| `404` | Non trouvé | Stripe ne trouve aucun enregistrement de remboursement correspondant. |
| `409` | Conflit | Une demande avec le même identifiant (`Idempotency-Key`) est toujours en cours d’exécution. |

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
  "metadata": {
    "internal_support_ticket": "ticket_8821",
    "approved_by": "ops_manager_2"
  },
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### Attributs de la réponse

| Attribut | Type | Description |
|-----------|------|-------------|
| `id` | Chaîne de caractères | Identifiant unique pour la remboursement, préfixé par `re_`. |
| `object` | Chaîne de caractères | Identifiant constant. Retourne toujours `refund`. |
| `amount` | Entier | Montant total remboursé, exprimé dans la plus petite unité monétaire. |
| `metadata` | Objet | Paires clé-valeur personnalisées stockées dans cet enregistrement. |
| `status` | Chaîne de caractères | État de l’opération de règlement. Les valeurs possibles sont `pending`, `requires_action`, `succeeded`, `failed` ou `canceled`. |

## Réponses d’erreur

| HTTP État | Type d’erreur | Code | Solution |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `metadata_key_too_long` | Gardez les noms des clés de métadonnées sous 40 caractères. |
| `404` | `invalid_request_error` | `resource_missing` | Vérifiez que l’identifiant de la remboursement existe dans l’environnement actuel. |
| `400` | `idempotency_error` | Aucun résultat. Le message indique que la clé appartient à un ensemble de paramètres différent. | Une clé ne doit être réutilisée que pour un corps de données identique ; tout changement dans le corps de données nécessite l’utilisation d’une nouvelle clé. |
| `409` | `idempotency_error` | Aucune action à entreprendre pour l’instant. Le message indique que une demande est en cours d’exécution. | Attendez la fin de la demande précédente avant de consulter son résultat. |

`400: Bad Request`

```json title="Response"
{
  "error": {
    "type": "invalid_request_error",
    "code": "metadata_key_too_long",
    "message": "Metadata keys can be at most 40 characters.",
    "param": "metadata"
  }
}
```

## Idempotence

Une mise à jour peut sembler sûre à réessayer, mais ce n’est pas toujours le cas : une réessaye pourrait dupliquer ou supprimer des données déjà enregistrées.

- Une connexion interrompue masque le résultat de l’opération ; une réessaye effectuée de manière aléatoire pourrait entraîner des données contradictoires.
- Un temps d’attente au niveau du réseau peut provoquer l’exécution de deux demandes avec des valeurs de métadonnées différentes ; la seconde demande pourrait alors effacer la première. Il est donc impossible de déterminer quelle valeur a été conservée.

Envoyez un… `Idempotency-Key` À chaque mise à jour, Stripe conserve la réponse reçue pendant 24 heures, puis la rediffuse lorsque la clé et le contenu correspondent. Créez une nouvelle clé pour chaque modification prévue. `refund_meta_ticket_8821`Une nouvelle valeur de métadonnées correspond à une nouvelle clé.

L’extrémité de service (endpoint) retourne la valeur de `409 Conflict` tant que une demande précédente utilisant la même clé est en cours d’exécution. Attendez la fin de cette demande avant de lire le résultat. Si vous réutilisez la même clé avec un corps de demande différent, l’extrémité de service retournera la valeur de `400` accompagnée de la nouvelle valeur de `idempotency_error`, car la réponse stockée ne correspond plus à votre demande.

## Extrémités de service et concepts associés

- [Obtenir un remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/retrieve-refund.md) : Consultez le suivi détaillé du règlement pour un remboursement existant.
- [Créer un remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/create-refund.md) : Déclenchez un nouveau remboursement pour le client.
- [Expansion et métadonnées](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/expansion.md) : Comprenez les limites de taille et le codage des caractères pour les champs de métadonnées.
