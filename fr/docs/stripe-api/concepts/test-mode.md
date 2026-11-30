# Mode de test et cartes de test

> Exercez chaque chemin de paiement en utilisant le mode de test de Stripe, les numéros de carte qui déclenchent chaque résultat, ainsi qu’une liste de contrôle avant de passer aux clés réelles.

Le mode de test exécute l’ensemble de l’API sur un ensemble de données distinct. Les paiements sont effectués sans que de l’argent réel ne soit déplacé ; les champs de réponse correspondent à ceux du mode en ligne.

## Séparer les environnements

| | Mode de test | Mode en ligne |
|---|---|---|
| Préfixe de clé | `sk_test_`, `pk_test_` | `sk_live_`, `pk_live_` |
| Objets | Distincts des données en ligne | Enregistrements de production |
| Déplacement d’argent | Simulé | Réel |
| Bannière du tableau de bord | Badge “Mode de test” orange | Aucun badge |

Les objets ne franchissent jamais la frontière entre les modes : un client de test n’existe pas pour une clé réelle, et un paiement réel est invisible pour une clé de test. Un numéro de carte de type `404` indique que la clé et l’objet appartiennent à des modes différents.

## Déclenchez un résultat à l'aide d'une carte de test

Stripe conserve les numéros de carte qui produisent un résultat prédéfini. Vous pouvez utiliser n’importe quelle date d’expiration future. Utilisez également n’importe quel code CVC (code de vérification de la carte) à trois chiffres, sauf indication contraire dans le tableau.

| Numéro de carte | Résultat | Code d’erreur |
|---|---|---|
| `4242 4242 4242 4242` | La charge s’est effectuée avec succès. | Aucun code d’erreur. |
| `4000 0025 0000 3155` | L’émetteur de la carte exige une authentification 3D Secure. | Code d’erreur : « None ». Stripe envoie alors un défi à l’utilisateur pour compléter l’authentification. |
| `4000 0000 0000 9995` | La transaction a été refusée en raison de fonds insuffisants. | Code d’erreur : `insufficient_funds` |
| `4000 0000 0000 0002` | La transaction a été refusée pour des raisons générales. | Code d’erreur : `card_declined` |
| `4000 0000 0000 0069` | La transaction a été refusée car la carte est expirée. | Code d’erreur : `expired_card` |
| `4000 0000 0000 0127` | La transaction a été refusée car le code CVC est incorrect. | Code d’erreur : `incorrect_cvc` |
| `4000 0000 0000 0119` | La transaction a échoué lors du traitement. | Code d’erreur : `processing_error` |

Une réponse de refus inclut également le code `decline_code`, que votre client doit interpréter selon ses propres besoins. Consultez la table de correspondance [Erreurs et tentatives de réapprovisionnement](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/errors.md) pour plus de détails.

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "payment_method=pm_card_visa" \
  -d "confirm=true"
```

Stripe propose des méthodes de paiement destinées aux tests, comme `pm_card_visa`, qui permettent de sauter l’étape de saisie du numéro de carte dans les tests exclusivement serveur.

## Testez les quatre scénarios

Prévoyez quatre scénarios possibles avant de lancer la procédure de paiement.

1. **Success (Succès).** Confirmez avec `4242 4242 4242 4242` et vérifiez que le message PaymentIntent atteint la destination `succeeded`.
2. **Soft Decline.** Confirmez avec `4000 0000 0000 9995` et vérifiez que le client propose de réessayer avec une autre carte.
3. **Authentication.** Confirmez avec `4000 0025 0000 3155` et vérifiez que le client a complété les étapes d’authentification.
4. **Duplicate Protection.** Répétez l’appel de confirmation en utilisant le même identifiant d’indépendance (idempotency key) et vérifiez qu’une seule charge a été effectuée.

## Vérifiez le résultat

Les données de test se comportent comme les données de production. Vérifiez le solde, répertoriez les frais et relancez un webhook pour vérifier chaque chemin.

```bash
curl -s https://api.stripe.com/v1/charges -u "$STRIPE_SECRET_KEY:" | jq '.data[] | {id, amount, status}'
```

Utilisez le journal des demandes (request log) présent dans le tableau de bord pour confirmer le contenu exact du paquet de données envoyé (payload). La valeur `request_log_url` présente dans un envoi d’erreur correspond à la même entrée dans ce journal.

## Faire avancer le temps avec les horloges de test

Les tests d'abonnement dépendent du temps. Une horloge de test fait avancer les cycles de facturation sans tenir compte du calendrier.

| Opération | Effet |
|---|---|
| Créer une horloge de test | Démarre une chronologie simulée à un moment fixe. |
| Ajoutez une référence au client | Cela associe le client à cette chronologie des événements. |
| Avancer l’horloge | Déclenche automatiquement les renouvellements, la fin des périodes d’essai et les tentatives de facturation selon le calendrier préétabli. |

Une horloge de test isole les clients ; utilisez une horloge distincte pour chaque cas de test afin qu’un même client ne reçoive pas deux calendriers contradictoires.

## Effacer les données de test

Le mode de test accumule des données ; supprimez les enregistrements créés par une session de test, ou recréez l’ compte correspondant. Sinon, la démo affichera des frais identiques à plusieurs reprises.

:::warning
La suppression d’un objet en mode de test est définitive ; assurez-vous que l’objet concerné appartient bien au mode de test avant d’exécuter un script de nettoyage sur une liste d’identifiants.
:::

## Liste de contrôle de mise en production

1. Remplacez chaque clé de test par une clé réelle dans le stockage de secrets de production.
2. Vérifiez que la version API par défaut de l’ compte correspond à celle que vous avez testée.
3. Enregistrez l’ endpoint webhook de production et vérifiez le secret de signature associé.
4. Effectuez un paiement de faible montant et une demande de remboursement.
5. Confirmez le calendrier de paiement ainsi que l’ compte bancaire utilisé.
6. Activer l’alerte pour les réponses de type `5xx` ainsi que pour les échecs des webhooks.

## Prochaines étapes

- [Erreurs et tentatives de réémission](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/errors.md) pour la gestion des refus associés à chaque carte de test.
- [Gestion de l’authentification et des clés](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/authentication.md) pour le lancement officiel des nouvelles fonctionnalités liées aux clés.
- [Versionnement et mises à jour de l’API](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/versioning.md) pour conserver la version que vous avez testée.
