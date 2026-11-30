# Présentation de l’API Stripe

> « Découvrez l’API Stripe : transfert d’argent, authentification des demandes, gestion des versions et rapport d’erreurs. »

L’API Stripe permet de transférer de l’argent entre les clients, votre plateforme et votre compte bancaire. Chaque point de terminaison (endpoint) de cette référence fonctionne avec un ensemble d’objets commun. Lisez cette page avant d’envoyer votre première demande.

Tous les points de terminaison partagent une adresse de base : `https://api.stripe.com`

## Le modèle d’objet de paiement

Un paiement laisse derrière lui une série d’objets qui permettent de suivre le processus depuis le moment de la commande jusqu’au compte bancaire. Chacun de ces objets enregistre une étape du processus, ce qui facilite l’audit ultérieur.

| Objet | Préfixe d’ID | Rôle |
|---|---|---|
| `Customer` | `cus_` | Conserve les informations du payeur, les méthodes de paiement enregistrées et l'historique des factures. Obligatoire pour les paiements ponctuels. |
| `PaymentIntent` | `pi_` | Enregistre une tentative de collecte de paiement. Contient le montant, la monnaie et l’état actuel de la transaction. |
| `Charge` | `ch_` | Enregistre les mouvements de fonds liés à une méthode de paiement. Une tentative de paiement (PaymentIntent) réussie génère une seule opération de débit (Charge). |
| `BalanceTransaction` | `txn_` | Enregistre l’effet d’un paiement, d’un remboursement ou d’un virement sur votre solde, y compris les frais afférents. |
| `Payout` | `po_` | Le solde régularisé est transféré sur votre compte bancaire selon le calendrier de paiement. |

```mermaid
flowchart TD
    A["Client"] -->|"Moyen de paiement"| B["PaymentIntent"]
    B -->|"Confirme"| C["Débit"]
    C -->|"Brut"| D["Solde"]
    C -->|"Frais"| E["Transaction de solde"]
    E -.->|"Net"| D
    D -->|"Versement"| F["Compte bancaire"]
```

Un paiement commence sous forme d’une “intention” (PaymentIntent). Cette intention enregistre le montant et l’état du paiement jusqu’à ce que la méthode de paiement confirme celui-ci. La confirmation crée une charge (Charge) et transfère les fonds ; par la suite, une transaction (BalanceTransaction) enregistre le montant brut, la commission de Stripe et le montant net. Les fonds régularisés apparaissent dans le solde et sont ensuite versés via un virement (Payout).

[Comment les fonds se déplacent via Stripe](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/money-flow.md) explique chaque étape du processus, y compris les refus de paiement, les remboursements et les litiges.

## Conventions

Les corps des demandes et des réponses suivent les mêmes conventions sur toute la plateforme. Les exemples de code présentés dans cette référence s’appuient sur ces conventions.

| Convention | Règle | Exemple |
|---|---|---|
| Montants | Entiers, exprimés dans la plus petite unité monétaire (sans décimales). | `2120` facture 21,20 $ USD. |
| Horodatages | Temps Unix en secondes, UTC. | `1754447247` |
| Monnaie | Code ISO 4217 en minuscules. | `usd`, `eur`, `jpy` |
| Noms de champs | `snake_case` | `payment_method_types` |
| Type d’objet | Chaque réponse répète son type dans `object`. | `"object": "payment_intent"` |
| Nulabilité | Un champ non défini ou vide retourne `null`. Le champ lui-même est conservé. | `"customer": null` |

:::note
Une monnaie à zéro décimal considère l’amount comme une unité entière ; par exemple, une charge de 1 000 yens est enregistrée sous la forme de `1000` et non de `10.00`.
:::

## Authentification en un coup d’œil

Envoyez une clé API secrète avec chaque demande, en utilisant le nom d’utilisateur “Basic Auth” accompagné d’un mot de passe vide. Les clés de test commencent par `sk_test_`, tandis que les clés réelles commencent par `sk_live_`. Une clé secrète accorde tous les droits d’accès à l’ compte ; elle ne doit donc être envoyée que depuis le code du serveur.

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:"
```

[Gestion de l’authentification et des clés](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/authentication.md) aborde les questions relatives aux clés restreintes et à leur rotation. Elle indique également où stocker une clé sans la rendre accessible.

## Mode de test et mode réel

Chaque compte dispose de deux environnements distincts : les objets créés dans le mode de test ne manipulent jamais d’argent réel.

| Mode | Préfixe de la clé | Données | Utilisation |
|---|---|---|---|
| Test | `sk_test_` | Indépendantes des données réelles | Développement, tests automatisés, démos |
| Réel | `sk_live_` | Charges et paiements réels | Production |

Le mode de test associe les numéros de carte à des résultats spécifiques (refus de paiement, échec d’authentification). [Mode de test et cartes de test](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/test-mode.md) liste les cartes utilisées dans les exemples.

## Erreurs en un coup d’œil

En cas d’échec, un envoi est effectué dans un format spécifique, contenant une information stable (`type`) et une explication lisible par l’humain (`message`). Les codes `code` et `param` fournissent des détails supplémentaires sur la cause de l’échec.

```json
{
  "error": {
    "code": "parameter_invalid_integer",
    "doc_url": "https://stripe.com/docs/error-codes/parameter-invalid-integer",
    "message": "Invalid integer: 21.20",
    "param": "amount",
    "type": "invalid_request_error"
  }
}
```

| État de HTTP | Type d’erreur | Cause typique |
|---|---|---|
| `400` | `invalid_request_error` | Un paramètre est manquant, mal formé ou hors plage autorisée. |
| `401` | `invalid_request_error` | La clé est manquante, révoquée ou appartient à un autre compte. |
| `402` | `card_error` | L’émetteur a refusé la transaction. |
| `403` | `invalid_request_error` | La clé ne dispose pas des autorisations nécessaires pour accéder à cette ressource. |
| `404` | `invalid_request_error` | L’objet n’existe pas dans ce mode. |
| `429` | `rate_limit_error` | La clé a dépassé sa vitesse de demande autorisée. |

[Erreurs et tentatives de répétition](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/errors.md) associe chaque type d’erreur à une étape de récupération et explique quels échecs peuvent être sûrement réessayés.

## Versions de l’API

Stripe associe une version de son API à votre compte. Les demandes sans en-tête `Stripe-Version` utilisent cette version fixe ; par conséquent, une mise à jour du serveur ne modifie pas le format de la réponse sans avertissement. Vous pouvez surcharger cette version pour chaque demande pendant les tests.

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Stripe-Version: 2024-06-20"
```

[La versionning et les mises à niveau des API](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/versioning.md) expliquent le processus de mise à niveau. Elles décrivent également ce que protège la fonctionnalité “pin”.

## Assurer la sécurité des tentatives de réémission des demandes grâce à l’idempotence

Un temps d’attente réseau vous laisse incertain de savoir si Stripe a traité la demande. Envoyez une… `Idempotency-Key` header on every `POST` Et répéter la même opération lors d’une nouvelle tentative. Stripe renvoie le résultat initial au lieu de facturer deux fois.

Le document [Demandes idempotentes](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/idempotency.md) explique comment sélectionner une clé et combien de temps Stripe conserve les résultats des transactions. Il décrit également les erreurs qui peuvent survenir lors de la réutilisation d’une clé avec de nouveaux paramètres.

## Structure de la référence

- **Concepts.** Ces pages expliquent le comportement commun de chaque point de terminaison (endpoint). Commencez par ici.
- **Début rapide.** En acceptant les paiements par carte ([Accept a card payment](https://pvega62.github.io/software/fr/docs/stripe-api/quickstart/accept-a-payment.md)) et en gérant les webhook de paiement ([Handle payment webhooks](https://pvega62.github.io/software/fr/docs/stripe-api/quickstart/handle-webhooks.md)), vous pouvez mettre en place une intégration fonctionnelle à partir de ces concepts.
- **Référence d’extrémité de pointe (Endpoint reference).** Le document sur les groupes de solde, d’intention de paiement et de remboursement présente une extrémité de pointe (endpoint) par page, accompagnée des paramètres, des attributs de réponse et des exemples d’erreurs.
- **Guides.** [Utiliser Postman pour se connecter à l’API de Stripe](https://pvega62.github.io/software/fr/docs/stripe-api/using-postman.md) permet d’établir des demandes authentifiées sans avoir à écrire de code.

## Prochaines étapes

- [Comment l’argent circule via Stripe](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/money-flow.md) au cours du cycle de vie d’un objet.
- [Gestion de l’authentification et des clés](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/authentication.md) pour la première clé.
- [Accepter un paiement par carte](https://pvega62.github.io/software/fr/docs/stripe-api/quickstart/accept-a-payment.md) pour le flux d’ensemble (end-to-end).
- Les sections [Demandes idempotentes](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/idempotency.md) et [Erreurs et tentatives de récupération](https://pvega62.github.io/software/fr/docs/stripe-api/concepts/errors.md) aident à renforcer la robustesse de l’intégration.
