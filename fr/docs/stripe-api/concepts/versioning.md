# Versionnement et mises à jour de l’API

> Associez une version de l’API Stripe à chaque compte ou à chaque demande ; testez une mise à jour avant qu’elle ne soit déployée en production, et assurez que le traitement des réponses reste compatible.

Stripe versionne l’ensemble de son API, et non seulement certains points de terminaison. Une chaîne de version indique un état particulier des champs et du comportement de l’API. Votre compte est lié à une version spécifique ; toutes les demandes qui n’incluent pas de paramètre de surcharge utilisent cette version par défaut.

## Sources des informations sur les versions

| Couche | Paramètre | Portée |
|---|---|---|
| Compte | Version API par défaut dans le tableau de bord | Toutes les demandes qui omettent l’en-tête spécifique |
| Demande | En-tête `Stripe-Version` | Une seule demande |
| Bibliothèque client | Version incluse dans la version du SDK | Demandes envoyées via ce client |

L’association d’une version à un compte permet d’éviter des problèmes inattendus lors d’une mise à jour : même si Stripe lance une nouvelle version par défaut, votre intégration continuera à retourner les données analysées précédemment.

## Surcharger la valeur de la version

Envoyez l’en-tête `Stripe-Version` pour tester une autre version de l’API sans modifier la valeur par défaut associée au compte.

```bash
curl https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Stripe-Version: 2024-06-20"
```

```javascript title="Node.js"
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY, {
  apiVersion: "2024-06-20",
});
```

Le titre de la section accepte une version datée, du type `2024-06-20`. Certaines mises à jour incluent également un nom de code, que vous devez copier exactement depuis le tableau de bord.

:::note
Une modification (« override ») modifie le comportement d’une demande, et non seulement ses champs. Lisez d’abord le journal des modifications (changelog).
:::

## Ce qui peut changer…

Certaines modifications s’appliquent à toutes les versions ; d’autres nécessitent une nouvelle version. Le tableau les classe en conséquence.

| Modification | Mises à jour dans n’importe quelle version | Nécessite une nouvelle version |
|---|---|---|
| Nouveau paramètre de demande optionnel | Oui | Non |
| Nouveau champ de réponse | Oui | Non |
| Nouveau type d’événement pour les webhooks | Oui | Non |
| Champ renommé | Non | Oui |
| Type de champ modifié | Non | Oui |
| Champs supprimés | Non | Oui |
| Changement de la valeur par défaut | Non | Oui |

Un client qui ignore les champs inconnus accepte toutes les modifications apportées aux données. Les clients qui valident les réponses en fonction d’un schéma fixe échouent dès l’apparition d’un nouveau champ.

## Construire un parser compatible avec les mises à jour futures

Lisez uniquement les champs dont vous avez besoin et ignorez le reste. Ne faites jamais échouer la validation des données à cause d’un champ supplémentaire.

```javascript title="Node.js"
function readAmount(intent) {
  const amount = intent.amount;

  if (typeof amount !== "number") {
    throw new Error("amount is missing from the PaymentIntent response");
  }

  return amount;
}
```

La vérification confirme le champ sur lequel vous comptez pour fonctionner correctement. Elle n’affecte pas le reste de l’objet. `amount_details` Un clé ou une nouvelle valeur de statut ne fait pas crasher le parseur.

:::warning
Ne vous basez pas sur la structure complète des données reçues (par exemple, en comparant tous les champs à une liste prédéfinie). Stripe ajoute régulièrement de nouveaux champs dans ses versions, et une comparaison stricte entraînerait des erreurs.
:::

## Mise à niveau en mode de test

Exécutez cette séquence avant de modifier les paramètres de l’ compte.

1. Ouvrez le [journal des modifications de l’API](https://docs.stripe.com/changelog) et consultez chaque entrée correspondant à la période entre votre version actuelle et la version cible.
2. Identifiez les champs que votre code lit ainsi que les paramètres de la demande envoyée.
3. Envoyez des exemples de demandes réelles en configurant l’en-tête `Stripe-Version` pour qu’il corresponde à la version cible.
4. Comparez les réponses reçues avec celles produites par votre parser, et non simplement avec une différence visuelle entre les deux versions.
5. Exécutez l’ensemble des tests d’intégration sur la version cible.
6. Déployez le code qui gère les anciens et les nouveaux formats de réponse, si le changement le nécessite.
7. Modifiez la valeur par défaut de l’ compte dans le tableau de bord.
8. Suivez le taux d’erreurs ainsi que le taux d’échec des webhooks pendant un cycle de paiement.

:::tip
Testez avec une clé restreinte, spécifique aux ressources de la suite ; une clé secrète complète utilisée lors d’un test de version peut laisser des objets inutiles dans l’ compte.
:::

## Assurez la cohérence entre les versions du SDK et de l’ API

La sortie d’un SDK inclut par défaut une version spécifique de l’API. Même si l’identifiant d’accès (« pin ») n’a pas changé, la mise à jour de la bibliothèque peut faire que vos demandes soient envoyées vers une nouvelle version de l’API.

| Action | Effet sur la version de l’API |
|---|---|
| Mettre à jour le SDK et accepter ses paramètres par défaut. | Les demandes doivent utiliser la version incluse dans la nouvelle version du produit. |
| Mettez à jour le SDK et définissez la valeur de `apiVersion`. | Les demandes utilisent la version que vous avez spécifiée. |
| Modifiez la valeur par défaut du tableau de bord. | Cela affecte les demandes qui omettent l’en-tête ainsi que le client `apiVersion`. |

Définissez explicitement la valeur de `apiVersion` lors de la mise à jour de la bibliothèque ; cela permet de conserver la version de l’ API stable pendant que vous examinez les modifications apportées au SDK.

## Gérer les webhooks entre différentes versions

Un événement webhook enregistre la version de l’API qui l’a créé, sous `api_version`. Stripe envoie les événements avec la version associée à l’endpoint, et non avec la version associée au compte.

Lisez bien les conséquences avant d’utiliser le même gestionnaire (handler) pour les deux chemins (paths).

- **Séparez les versions utilisées par les différents endpoints.** Un endpoint peut envoyer des événements basés sur une version différente de celle utilisée par vos appels API.
- **Changement de structure des données.** Un champ que vous lisez dans une réponse API peut ne pas exister dans le contenu de l’événement lui-même.

Lisez la valeur de `api_version` de l’événement lorsque vous enregistrez son contenu, et validez uniquement les champs nécessaires au gestionnaire, et non l’ensemble de l’objet.

## Prochaines étapes

- [Erreurs et tentatives de réémission](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/errors.md) lorsqu’un changement de version perturbe une opération en production.
- Les requêtes [idempotentes](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/idempotency.md) sont utilisées pour définir le comportement de réessai lors d'une mise à niveau.
- [Historique des modifications de l’API Stripe](https://docs.stripe.com/changelog) pour chaque version.
