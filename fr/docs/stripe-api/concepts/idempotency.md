# Demandes idempotentes

> Envoyez une clé d’idempotence afin que la répétition d’une demande (POST) retourne le même résultat que la première, sans générer de frais supplémentaires.

Un délai d’attente peut rendre l’issue incertaine : la demande a pu être effectuée et entraîner un prélèvement, mais la réponse a pu être perdue en chemin. La répétition sans clé d’idempotence risque de provoquer un nouveau prélèvement.

L’en-tête `Idempotency-Key` élimine ce risque ; Stripe stocke le résultat de la première demande sous cette clé et le renvoie à chaque tentative ultérieure.

## Mécanisme de fonctionnement de la clé d’idempotence

1. Le client génère une clé unique pour chaque opération logique.
2. La valeur `POST` est envoyée à Stripe avec la clé incluse dans l’en-tête de la demande.
3. Stripe exécute la demande et stocke la réponse sous la clé correspondante pendant 24 heures.
4. Une tentative de réémission avec la même clé renvoie la réponse stockée, sans exécuter à nouveau l’opération.

Stripe cache à la fois les erreurs et les succès. Si la première demande retourne une valeur de type `400`, toute tentative de répétition avec ce même identifiant (clé) renverra également la valeur `400`.

## Envoyer une clé

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: a1b2c3d4-0001-4f8e-9a1c-7d2e3f4a5b6c" \
  -d "amount=2120" \
  -d "currency=usd"
```

```javascript title="Node.js"
const key = crypto.randomUUID();

const response = await fetch("https://api.stripe.com/v1/payment_intents", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}`,
    "Content-Type": "application/x-www-form-urlencoded",
    "Idempotency-Key": key,
  },
  body: new URLSearchParams({ amount: "2120", currency: "usd" }),
});
```

```python title="Python"
import os, uuid, requests

response = requests.post(
    "https://api.stripe.com/v1/payment_intents",
    auth=(os.environ["STRIPE_SECRET_KEY"], ""),
    headers={"Idempotency-Key": str(uuid.uuid4())},
    data={"amount": 2120, "currency": "usd"},
)
```

## Choisissez la valeur de la clé

La clé doit être unique pour chaque opération et rester stable lors des tentatives de réexécution (retries). N’importe quelle chaîne de caractères de longueur maximale 255 caractères peut être utilisée. La plupart des intégrations adoptent l’une des deux stratégies suivantes.

| Stratégie | Clé-valore | Compromis |
|---|---|---|
| Generated | Un identifiant universellement unique (UUID), créé une seule fois par opération et transmis à la couche de réessai (retry layer). | Facile à générer. Le client doit conserver cet identifiant jusqu’à la fin de l’opération. |
| Valeur dérivée | Une valeur stable, telle que `order-4471-charge-1`. | Lisible dans les journaux d’activité (logs). Exige une règle de unicité que vous contrôlez. |

:::warning
Le cas où la clé `crypto.randomUUID()` est utilisée indique probablement un bug : la même clé a été envoyée avec des valeurs, une monnaie ou des paramètres différents. Stripe ne peut pas déterminer quelle demande l’appelant voulait effectuer.
:::

## Gérer les trois résultats possibles

| Résultat | Signification | Action |
|---|---|---|
| Même réponse, même contenu. | Stripe a affiché à nouveau le résultat stocké. | Traitez cela comme un succès ou un échec normal. |
| `409 Conflict` | Une demande utilisant cette clé est toujours en cours d’exécution. | Attendez, puis essayez à nouveau avec la même clé. |
| `400` avec `idempotency_error` | L’appelant a réutilisé la clé avec des paramètres différents. | Utilisez une nouvelle clé pour une nouvelle opération. |

Le cas `idempotency_error` indique une erreur : la même clé a été envoyée avec une quantité, une monnaie ou un ensemble de paramètres différents. Stripe refuse d’essayer de deviner quelle demande l’utilisateur voulait effectuer.

```json
{
  "error": {
    "message": "Keys for idempotent requests can only be used with the same parameters they were first used with.",
    "type": "idempotency_error"
  }
}
```

## Définir la période de conservation des données

**Où l’appliquer**
- **Réconciliation différée.** Une tâche qui réitère les demandes d’hier rencontre le même problème (un écart dans les données). Il faut lire l’objet en fonction de son identifiant (ID) plutôt que de réécrire les données.
- **Réutilisation des clés sur plusieurs jours.** Une clé basée sur une date, comme `charge-2026-11-09`, peut entraîner un conflit avec la tentative de réexécution de la même opération prévue pour demain. Il est nécessaire d’inclure l’ID de l’objet dans la clé, et non seulement la date.

## Vérifier le comportement

Envoyez la même valeur `POST` deux fois, avec la même clé et le même contenu ; la seconde réponse contiendra le même ID de paiement (PaymentIntent ID).

```bash
KEY=$(uuidgen)

curl -s https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: $KEY" \
  -d "amount=2120" -d "currency=usd" | jq -r '.id'

curl -s https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Idempotency-Key: $KEY" \
  -d "amount=2120" -d "currency=usd" | jq -r '.id'
```

Les deux commandes affichent la même valeur `pi_...`. Modifiez alors la valeur `amount` lors de la seconde appel, tout en conservant la même clé ; Stripe retournera la valeur `idempotency_error`.

## Où l’appliquer

Appliquez une clé à chaque `POST` qui crée ou modifie de l’argent.

- Créer un objet PaymentIntent pour effectuer un remboursement, un paiement ou gérer une souscription.
- Effectuer un prélèvement autorisé.
- Création d’un client, même si l’appelant peut tenter à nouveau.

Omettre les informations contenues dans les éléments `GET` et `DELETE`. Un élément `GET` n’a aucun effet sur le processus, et une répétition de l’élément `DELETE` retourne naturellement le même résultat.

## Prochaines étapes

- [Erreurs et tentatives de réessai](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/errors.md) : description du calendrier de réessais et des règles de temporisation.
- [Comment l’argent est transféré via Stripe](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/money-flow.md) : explication du fonctionnement des objets créés par ces appels.
