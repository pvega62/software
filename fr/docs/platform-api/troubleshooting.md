# Dépannage d’une demande échouée

> Symptômes à corriger lorsqu’une intégration avec Blüdhaven Pets échoue (allant d’un message d’erreur 401 à une réponse indéfinie).

La plupart des problèmes peuvent être résolus en suivant cet ordre de procédure.

1. **1. **`status`** : Nom de la catégorie d’échec.
2. **2. **`type`** : Nom de la règle qui a été déclenchée ([catalogue des erreurs](https://pvega62.github.io/software/fr/docs/platform-api/errors.md)).
3. **3. **`request_id`** : Liens entre l’échec et les traces d’exécution de la plateforme.

## Recherches rapides

| Symptôme | État | Cause habituelle | Solution |
|---|---|---|---|
| Toute route sécurisée refuse l’appel | 401 | En-tête manquant, ou jeton expiré | Créez un nouveau jeton et envoyez-le à `Authorization: Bearer <token>`, ou envoyez une clé appropriée. |
| Une route refuse l’appel, tandis que les autres répondent | 403 | Les données d’authentification n’ont pas le niveau d’accès requis pour cette route | Demandez le niveau d’accès spécifié dans le système d’authentification. |
| Un jeton qui fonctionnait pour les demandes générales échoue pour les demandes relatives aux animaux | 403 | Les jetons ont un niveau d’accès prédéfini | Envoyez la clé d’opération appropriée, ou créez un nouveau jeton avec `write:animals`. |
| Une clé renvoie le code d’erreur 401. | 401 | La valeur associée à cette clé est saisie incorrectement ou n’est plus utilisée. | Copiez la clé depuis la section [authentification](https://pvega62.github.io/software/fr/docs/platform-api/authentication.md). |
| Un enregistrement dont l’existence est connue renvoie une réponse vide | Code 404 | Il s’agit probablement d’une erreur de frappe ou d’un identifiant obsolète | Récupérez à nouveau l’identifiant dans une réponse actualisée. |
| La deuxième tentative d’obtention de l’animal échoue | Code 409 | Un autre demandeur détient déjà cet animal | Consultez la section `expires_at` et proposez une liste d’attente. |
| L’opération d’attente échoue car aucun détenteur actuel n’est identifié | Code 422 | L’animal est en quarantaine ou ne dispose pas des autorisations nécessaires | Vérifiez les informations dans `status` et `spay_neuter_certified`. |
| La console envoie une erreur, mais le programme d’exécution (shell) échoue également | Code 401 | Le programme omet un en-tête ajouté par la console | Copiez cet en-tête depuis le fragment de code de la console. |
| Les demandes échouent de manière sporadique. | 429 | Les informations d’authentification ont dépassé la période de validité prévue. | Respectez les restrictions de fréquence spécifiées par `Retry-After` ([limites de vitesse](https://pvega62.github.io/software/fr/docs/platform-api/rate-limits.md)). |

## Une demande sécurisée renvoie également le code 401

L’en-tête `WWW-Authenticate` spécifie le type de procédure à suivre.

```http
WWW-Authenticate: Bearer realm="bludhaven", error="invalid_token"
```

Cinq raisons peuvent entraîner ce type de réponse :

- Le titre (le « header ») est absent. Un navigateur ou un proxy peut le supprimer.
- Le terme “scheme” est incorrect. La valeur `Authorization: Basic` ne fonctionne pas correctement avec une route de type “bearer”.
- Le jeton est falsifié ou modifié. Le passerelle vérifie la signature (indiquée par HMAC) ; seuls les jetons qu’elle a elle-même créés sont autorisés à être utilisés.
- Le token passé est `exp`. Il faut en générer un nouveau ([authentification](https://pvega62.github.io/software/fr/docs/platform-api/authentication.md)).
- La clé saisie est incorrecte, obsolète, ou elle a été envoyée vers une route qui ne prend en charge que des tokens. Dans ce cas, la réponse est `ApiKey` et non `Bearer`.

Une erreur 401 n’apparaît jamais sur une route ouverte, car cinq routes ne nécessitent aucune authentification (`GET /animals`, `GET /animals/{animalId}`, `POST /applicants`, `POST /sessions`, `POST /webhooks/test-dispatch`).

## Une demande sécurisée retourne une erreur 403

Le passerelle a reconnu le token, mais la route requiert un champ de données (un “scope”) qui manque au token. La réponse indique le nom de ce champ de données.

```http
WWW-Authenticate: Bearer realm="bludhaven", error="insufficient_scope", scope="write:animals"
```

La valeur `type` correspond à `https://api.bludhavenpets.com/errors/insufficient-scope`, tandis que `detail` décrit le champ de données manquant.

Deux situations peuvent entraîner cette erreur :

- La correction doit être appliquée au moment de l’autorisation ; une nouvelle tentative avec le même token retournera toujours la même réponse.
- Une demande concernant un animal retourne une erreur 404.

La solution réside dans la phase d'autorisation. Une nouvelle tentative avec le même jeton renvoie le même code d'erreur `403`.

## Un animal renvoie un code d’erreur 404

`GET /animals/{animalId}` récupère l’identifiant d’entrée, qui commence par `pet_`. Un numéro de puce électronique renvoie la valeur `404`, tout comme un nom, ainsi qu’une variante en majuscules.

Envoyez d’abord `GET /animals?status=AVAILABLE`, puis copiez `id` depuis la page. Cette action confirme à la fois la forme de l’identifiant et la branche qui contient l’animal.

## L’identifiant utilisé pour le contrôle de l’animal retourne maintenant un code d’erreur 404

Deux cibles perdent automatiquement leur contrôle sur l’animal.

| Cible | Pourquoi cet identifiant ne fonctionne-t-il plus ? |
|---|---|
| Démo en navigateur | Le réenchargement de la page efface la liste des contrôles associés à cette cible. |
| Portail de test (sandbox) | Le système d’isolation Edge élimine les informations de contrôle stockées en mémoire. |

Aucune des deux solutions n’a permis de libérer l’animal via l’API ; effectuez donc un nouveau contrôle et considérez `404` comme un enregistrement manquant, et non comme un animal déjà libéré.

Un contrôle en mode production survit à ces deux cas, car il est stocké dans un espace de stockage fiable.

## Une tentative de libération échoue avec le code d’erreur 422

La plateforme refuse de libérer un animal qui ne répond pas aux critères requis, même s’il n’existe aucun contrôle actif sur cet animal.

- L’animal conserve un état autre que `AVAILABLE`, par exemple `MEDICAL_QUARANTINE`.
- La valeur `spay_neuter_certified` correspond à celle de `false`, mais le code municipal bloque la libération de l’animal.
- La documentation sur la rage est expirée avant la période de suspension des services.

Lisez le dossier de l’animal et présentez la valeur `status` au conseiller. Une entrée sur la liste d’attente est préférable à une tentative de réémission de la demande, car rien dans celle-ci ne peut changer le résultat final.

## La démo fonctionne correctement, mais le environnement de test (sandbox) refuse d’accepter la demande

Le portail d’accès à l’environnement de test impose des exigences de sécurité que la démo basée sur le navigateur ignore ; cette différence explique presque toutes les disparités entre les deux environnements.

Envoyez un token généré par le portail depuis une route autre que celles autorisées. Vous pouvez créer ce token avec les informations d’authentification fournies par le client, ou cliquez sur “Connecter” dans l’interface de référence. Une chaîne de caractères inventée retournera la valeur `401`, tandis qu’un token valide mais provenant d’une route non autorisée retournera la valeur `403`.

## Le portail répond par un code d’erreur 404 pour une opération bien documentée

Un déploiement obsolète est probablement à l’origine du problème ; vérifiez le contrat chargé par le portail.

```bash
curl https://sandbox.bludhaven-pets.workers.dev/health
```

Un déploiement actuel retournera les valeurs `operations: 24` et `secured: 19`. Un nombre inférieur à ces valeurs indique que l’environnement d’exécution utilise une ancienne version des données de réponse ; un redéploiement résoudra ce problème ([versionning](https://pvega62.github.io/software/fr/docs/platform-api/versioning.md)).

## En cas d’urgence, écrivez à budbaker@bludhavenpets.com en incluant quatre informations essentielles

Écrivez à **budbaker@bludhavenpets.com** en indiquant quatre valeurs.

- Le `X-Request-Id` présent dans la réponse erronée.
- L’opération et le cible.
- L’état de l’application et l’URI correspondant (`type`).
- Une date-horaire avec l’heure de zone.

La fonctionnalité de suivi des appels (traces) qui permet d’identifier les problèmes sans avoir à reproduire l’appel lui-même ; un rapport sans cette information coûte un aller-retour en réseau.

## Guides connexes

- [Erreurs et détails des problèmes](https://pvega62.github.io/software/fr/docs/platform-api/errors.md) : les neuf types d’erreurs et les actions à entreprendre pour chaque type.
- [Authentification et autorisations](https://pvega62.github.io/software/fr/docs/platform-api/authentication.md) : comment obtenir un jeton d’autorisation valide.
- [Gestion des demandes en attente et concurrence](https://pvega62.github.io/software/fr/docs/platform-api/holds-and-concurrency.md) : les règles derrière les codes d’état 409 et 422.
- [Demandes de test](https://pvega62.github.io/software/fr/docs/platform-api/test-requests.md) : les contraintes imposées par chacun des trois cibles concernées.
