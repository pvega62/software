# Erreurs et détails du problème

> La structure des informations relatives aux problèmes décrite dans le RFC 9457, les neuf types d’erreurs générés par la plateforme, et la manière dont un client doit gérer ces erreurs.

Chaque échec est représenté par la valeur `application/problem+json`, accompagnée du contenu spécifié dans le RFC 9457. Une seule structure couvre les cas de validation, d’autorisation, d’absence de données et de conflits de données ; le client doit donc créer un seul analyseur (parser) pour traiter ces erreurs.

```json title="409 Conflict"
{
  "type": "https://api.bludhavenpets.com/errors/adoption-hold-conflict",
  "title": "Adoption Hold Conflict",
  "status": 409,
  "detail": "Animal pet_krypto_210 is currently reserved under active hold hld_77a28f expiring at 2026-11-17T08:15:00Z.",
  "instance": "/adoptions/holds",
  "request_id": "req_6c1f90ab3d4e"
}
```

## Champs

| Champ          | Obligatoire    | But                |
|---|---|---|
| `type`         | Oui         | URI stable identifiant l’échec. Le client doit travailler sur cette valeur. |
| `title`         | Oui         | Etiquette courte et compréhensible pour la catégorie de l’échec. |
| `status`         | Oui         | Code d’état (HTTP), également présent dans le contenu de l’erreur. |
| `detail`         | Oui         | Phrase décrivant l’enregistrement, le champ ou la limite qui a causé l’échec. |
| `instance`         | Non         | Chemin de la demande ayant entraîné l’échec. |
| `request_id`         | Non         | Valeur de l’en-tête `X-Request-Id`, utilisée pour les tickets d’assistance. |

Faites une branche à partir de `type`. Cette URI reste constante entre les différentes versions du logiciel, tandis que `detail` contient du texte destiné aux humains. Un client qui effectue une recherche par motif va rencontrer des problèmes dès que le contenu de cette section sera modifié.

## Le catalogue des erreurs

| `type` | État | Apparaît lorsque… |
|---|---|---|
| `/errors/invalid-request` | 400 | Un paramètre ou un champ du corps de la demande ne respecte pas le schéma requis. |
| `/errors/unauthorized` | 401 | La demande ne contient aucune authentification valide ; l’authentification est expirée, ou la clé utilisée n’existe pas dans le registre. |
| `/errors/insufficient-scope` | 403 | L’authentification a été réussie, mais le jeton manque des autorisations nécessaires pour accéder à la ressource demandée. |
| `/errors/record-not-found` | 404 | Aucun enregistrement ne correspond à cet identifiant. |
| `/errors/microchip-already-registered` | 409 | Le numéro de puce appartient déjà à un autre animal. |
| `/errors/adoption-hold-conflict` | 409 | Un autre candidat a déjà réclamé cet animal. |
| `/errors/duplicate-refund` | 409 | Un remboursement a déjà été effectué pour cette dépense dans la demande. |
| `/errors/business-rule-rejected` | 422 | La demande a été analysée, mais une règle de politique l’a rejetée. |
| `/errors/rate-limited` | 429 | La clé d’authentification utilisée dépasse la limite autorisée pour la période en cours. |

Le préfixe `https://api.bludhavenpets.com` est omis dans le tableau pour des raisons de lisibilité. L’ajoutez à toute valeur pour obtenir l’URI complet.

Le code d’erreur 429 est dû à un problème de configuration, et non à une défaillance des données. Le [guide sur les limites de fréquentation](https://pvega62.github.io/software/fr/docs/platform-api/rate-limits.md) explique le nombre autorisé de tentatives par identifiant (`Retry-After`) ainsi que les mécanismes de réduction de la vitesse de demande (backoff).

## Distinction entre les codes 401 et 403

- 401 peut également être dû à l’absence d’un en-tête essentiel, à une signature falsifiée, ou à un jeton expiré (dépassant sa validité).

- Le code **401** indique l’absence d’un en-tête, une signature falsifiée, ou un jeton qui dépasse sa limite (indiquée par `exp`). L’en-tête `WWW-Authenticate` contient la valeur `error="invalid_token"`.
- Le code d'erreur **403** correspond à un jeton valide dont la portée ne correspond pas à celle déclarée par la route. Le message d'erreur contient `error="insufficient_scope"` ainsi qu'un paramètre `scope` précisant l'objet de la requête.

Les deux réponses mentionnent toutes deux l’erreur présente dans le champ `type` ; par conséquent, le client doit effectuer une action en fonction de la valeur contenue dans l’en-tête `/errors/unauthorized` ou `/errors/insufficient-scope`, et non en fonction du numéro lui-même.

## Un code 400 met en évidence une erreur commise par le client ; un code 422 indique qu’une règle commerciale empêche l’exécution de la demande

Les deux termes signifient que la demande est incorrecte. La différence réside dans le fait de déterminer qui va la corriger.

- Le code **400** indique que le contenu transmis ne respecte pas les spécifications du schéma prévu. Un champ obligatoire est manquant, une chaîne de caractères est utilisée à la place d’un nombre entier, ou la valeur dépasse les limites autorisées.
- Le code **422** indique que le contenu transmis est bien formaté, mais la plateforme refuse toujours de l’accepter. Les causes les plus fréquentes sont un animal en quarantaine, un article épuisé en stock, ou un candidat qui ne passe pas la vérification de ses conditions de résidence.

Un score de 400 points pour le client qui a soumis la demande, et un score de 422 points pour une règle commerciale que l’utilisateur doit consulter.

```json title="422 Contenu non traitable"
{
  "type": "https://api.bludhavenpets.com/errors/business-rule-rejected",
  "title": "Business Rule Rejected",
  "status": 422,
  "detail": "Animal pet_krypto_210 is under medical quarantine until 2026-11-24 and cannot accept a hold.",
  "instance": "/adoptions/holds",
  "request_id": "req_9a02ce41b8f7"
}
```

## Politique de réessaye en fonction de l’état d’erreur

| État d’erreur | Nombre de réessayes | Motif de la réessaye |
|---|---|---|
| 400 | Non | Le même problème se reproduit. |
| 401 | Une seule réessaye, avec un nouveau jeton | Le jeton a expiré. |
| 403 | Après une demande utilisant le mauvais jeton | Un jeton plus large ou un nouvel accord résolvent le problème. |
| 404 | Non | L’enregistrement n’existe pas avec cet identifiant. |
| 409 | À l'expiration du blocage | Le blocage se libère automatiquement à `expires_at`. |
| 422 | Après un changement de règle commerciale | La quarantaine est levée, les produits sont disponibles, ou un conseiller intervient. |
| 429 | Après `Retry-After` secondes | La fenêtre se remplit automatiquement. |

Un essai de réessaye (`POST`) nécessite d’abord une action préalable (`Idempotency-Key`). L’opération `POST /refunds` en requiert également un essai de réessaye ; une nouvelle demande utilisant la même clé entraînera le remboursement initial, et non un deuxième paiement.

## Suivi des erreurs en production

L’en-tête `X-Request-Id` apparaît dans chaque réponse, y compris celles réussies. Il doit être enregistré et cité dans les messages d’assistance. L’équipe d’assistance peut consulter les traces de l’activité de la plateforme sans avoir besoin que vous reproduisez l’appel.

Les clients signalent le symptôme, et un identifiant permet de transformer ce rapport en une entrée dans le journal d’activité, accompagnée de la raison du problème. `Animal is stuck as reserved` devient ainsi une ligne dans ce journal, contenant les détails de l’incident.

## Guides connexes

- [Authentification et autorisations](https://pvega62.github.io/software/fr/docs/platform-api/authentication.md) : Les règles relatives aux données d’authentification qui peuvent entraîner un message d’erreur 401.
- [Limites de fréquence d’utilisation](https://pvega62.github.io/software/fr/docs/platform-api/rate-limits.md) : Les en-têtes HTTP 429 et les mécanismes de limitation des tentatives d’accès.
- [Gestion des données et concurrence](https://pvega62.github.io/software/fr/docs/platform-api/holds-and-concurrency.md) : Les erreurs 409 générées par des actions simultanées.
- [Dépannage](https://pvega62.github.io/software/fr/docs/platform-api/troubleshooting.md) : Les symptômes à corriger pour résoudre le problème.
