# Étendre les objets imbriqués

> Développez les objets associés en ligne avec le paramètre expand pour éliminer les appels d’API secondaires.

Une réponse retourne les objets associés sous forme d’IDs, et non sous forme d’objets complets. Le paramètre `expand` remplace l’ID d’un objet par l’objet lui-même ; une seule demande suffit donc pour obtenir toutes les informations.

## Lire une réponse non étendue

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "customer": "cus_QyJ8bT2vLk9mNp",
  "payment_method": "pm_1Rsx4dDtWMrPDtgt"
}
```

Le champ `customer` contient une identité (ID). L’affichage de cette ID dans le champ `GET /v1/customers/{id}` permet de retrouver l’information correspondante au client. Cela implique cependant une seconde demande et un second échange de données.

## Étendre la zone de saisie

Transmettre `expand[]` accompagné du nom du champ. Stripe retourne l’objet directement dans le résultat.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "customer": {
    "id": "cus_QyJ8bT2vLk9mNp",
    "object": "customer",
    "email": "ada@example.com",
    "created": 1735689600
  }
}
```

L’identité (ID) ne disparaît pas ; elle est simplement transférée dans le champ `customer.id`. Ainsi, un client qui ne consulte que les identités (IDs) continuera à fonctionner normalement même après l’ajout de la fonctionnalité d’expansion des données.

## Étendre plus d’un niveau

La notation par points permet d’accéder à un objet imbriqué. `payment_method.card` retourne les détails de la carte utilisée pour le paiement.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" \
  -d "expand[]=payment_method.card"
```

L’expansion s’arrête à quatre niveaux ; à chaque niveau, le travail effectué par Stripe pour une demande est multiplié. Un chemin plus complexe provoque une erreur.

| Demande | Résultat |
|---|---|
| `expand[]=customer` | Objet client complet. |
| `expand[]=payment_method.card` | Objet de la carte complète (dans le cadre de la méthode de paiement). |
| `expand[]=customer.default_source` | Objet source complet du client. |
| `expand[]=customer.default_source.card.fingerprint` | Rejetée. L’expansion retourne des objets ; `fingerprint` est un valeur scalaire. |

## Déterminer quand effectuer l’expansion…

L’expansion entraîne un nombre de demandes plus élevé et un retard supplémentaire dans la réponse.

| Situation | Utiliser l’expansion ? |
|---|---|
| Afficher une seule transaction avec son client correspondant | Oui. Une seule demande suffit. |
| Afficher 100 transactions dans un rapport | Non. La taille du contenu dépasserait la limite utile. |
| Vérifier un champ associé | Non. Lire le champ depuis l’extrémité de connexion (endpoint) appropriée. |
| Valider une transaction dans un gestionnaire de webhook | Parfois. Récupérer l’objet associé lorsque c’est nécessaire. |

:::tip
Développez le contenu de la balise `POST` ainsi que celui de la balise `GET`. Transmettez la valeur de `expand[]` dans le corps de la demande afin d’éviter une lecture ultérieure des données après la création d’un objet.
:::

## Développer le contenu d’une liste

Le paramètre `expand[]` s’applique aux points de terminaison liés aux listes. Lorsque vous développez un objet associé à une liste de 100 éléments, cet objet est répété dans chaque ligne du résultat, ce qui augmente la taille de la réponse. Ne développez une liste que si chaque ligne nécessite les données imbriquées.

## Associez vos propres identifiants aux métadonnées

La balise `metadata` permet de stocker des paires clé-valeur avec l’objet. Utilisez-la pour lier un objet Stripe à une entrée dans votre propre base de données.

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "metadata[order_id]=ord_8842" \
  -d "metadata[tenant]=acme"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "metadata": {
    "order_id": "ord_8842",
    "tenant": "acme"
  }
}
```

- **Limitations.** 50 paires par objet ; 40 caractères par clé et 500 caractères par valeur.
- **Non destiné aux informations sensibles.** Le personnel de Stripe peut accéder aux métadonnées, qui sont également affichées dans le tableau de bord et dans les exportations.
- **Suppression par envoi d’une chaîne vide.** Envoyez une chaîne vide pour supprimer une entrée.
- **Parfois indexable.** La recherche dans le tableau de bord peut prendre en compte les métadonnées, mais les filtres API ne le font pas.

:::warning
Évitez d’inclure des informations personnellement identifiables dans les métadonnées, sauf si votre politique de confidentialité le permet. Les noms des clients, les adresses e-mail et les fragments de cartes de crédit doivent être stockés dans les champs fournis par Stripe. Un espace de stockage de texte libre n’est pas approprié pour cela.
:::

## Vérifier le fonctionnement de l’expansion

Envoyez la demande deux fois : une fois avec `expand[]` et une fois sans ; comparez ensuite la valeur du champ `customer`. La réponse non étendue retourne une chaîne de caractères (string), tandis que la réponse étendue retourne un objet contenant un champ `id`.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" | jq '.customer | type'
```

La sortie affiche « `"object"` ». Si l’on supprime ce marqueur, le même commandement affiche « `"string"` ».

## Prochaines étapes…

- [Pagination et points de terminaison de liste](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/pagination.md) pour parcourir une collection avec possibilité d’expansion des données.
- [Récupérer une transaction de solde](https://pvega62.github.io/software/fr/docs/stripe-api/balance/retrieve-balance-transaction.md) pour un champ « `source` » qui peut être étendu.
- [Créer une intention de paiement](https://pvega62.github.io/software/fr/docs/stripe-api/payment-intent/create-payment-intent.md) en utilisant le paramètre « `expand[]` ».
