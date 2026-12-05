# Authentification et champs d’application

> Approuvez l’écran de consentement ou générez un jeton avec curl, puis appelez une route protégée avec un jeton OAuth 2.0 signé. Comprend les dix portées et la différence entre un 401 et un 403.

Deux types de données d’authentification permettent d’accéder à des routes sécurisées ; le choix dépend du contexte d’exécution du code.

| Type de données d’authentification | Mode de transmission | Utilisateurs | Durée de validité |
|---|---|---|---|
| Jeton porteur (Bearer Token) | `Authorization: Bearer <token>` | Portails pour le personnel et intégrations avec les partenaires | Valide pendant une heure, avec un jeton de rafraîchissement valable pendant trente jours. |
| Clé API (API Key) | `X-API-Key: <key>` | Tâches serveur et terminaux de point de vente (POS) | Valide tant que l’administrateur ne l’a pas remplacée. |

Les deux types de données d’identification fonctionnent sur le portail de test (sandbox) ; chaque route sécurisée vérifie celui qu’elle accepte. Il s’agit d’alternatives, et non d’une séquence obligatoire. Envoyez un jeton (`X-API-Key`) pour accéder à une route commerciale, et l’appel se fera sans besoin de jeton.

Cinq routes restent accessibles à tous : `GET /animals`, `GET /animals/{animalId}`, `POST /applicants`, `POST /sessions` et `POST /webhooks/test-dispatch` n’ont aucune exigence de sécurité. Un futur utilisateur peut consulter le catalogue avant de créer un compte, et un destinataire n’a pas besoin de données d’identification pour effectuer un test.

## Se connecter depuis la référence

Le portail de sandbox exécute le serveur d’autorisation ; par conséquent, le bouton “Connect” effectue une véritable connexion.

1. Ouvrez la [référence interactive](https://pvega62.github.io/software/fr/docs/platform-api/reference.md). La liste déroulante présente en premier l’option **Sandbox gateway** ; sélectionnez-la si une autre cible est affichée.
2. Ouvrez le panneau d’authentification et cliquez sur **Connect** à partir de `bludhaven_oauth`.
3. Approuvez l’écran de consentement : il liste les autorisations demandées par le client ; les boutons Approve et Deny sont disponibles pour accepter ou refuser ces autorisations.
4. La console retourne un jeton d’autorisation. Envoiez une demande sécurisée ; le passerelle vérifie la signature du jeton, sa date d’expiration ainsi que les autorisations accordées.

L’écran de consentement reste affiché sur la passerelle pendant le processus d’authentification. Si la demande est effectuée depuis un élément intégré (embed) et que la fenêtre pop-up ne peut pas retourner le code d’autorisation, ouvrez la référence indépendante ([standalone reference](https://pvega62.github.io/software/scalar-view)) et connectez-vous depuis là.

## Le flux du code d’autorisation

Le gateway publie les deux points de terminaison (endpoints), et le contrat les déclare sous la mention `bludhaven_oauth`.

1. Processus d’autorisation : Le client génère un “verifier” et envoie `code_challenge` accompagné du hash SHA-256 de ce dernier à `https://sandbox.bludhaven-pets.workers.dev/oauth/authorize`.
2. La passerelle redirige alors le client vers une page contenant le code d’autorisation, valable pendant deux minutes.
3. La passerelle redirige le client vers une page contenant un code d'autorisation, valable pendant deux minutes.
4. Le client envoie le code et le vérificateur d'origine à l'adresse `https://sandbox.bludhaven-pets.workers.dev/oauth/token`.
5. Réponse de l’api : La réponse contient `access_token`, `token_type`, `expires_in`, le jeton `scope` accordé, ainsi que des informations relatives à `refresh_token`.

PKCE est important ici car l’intégration avec un partenaire se déroule sur un appareil que personne ne contrôle. Un code intercepté est inutile sans le vérificateur correspondant.

L’ID du client est `bludhaven-staff-portal`. Une démo publique ne peut pas conserver de secrets ; donc ce client s’authentifie uniquement avec PKCE, et il n’existe aucun secret à divulguer.

## Créer un jeton à l’aide de curl

Un script ne dispose pas de navigateur pour valider l’écran de consentement. Les informations d’authentification du client permettent de créer un jeton en une seule opération.

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=bludhaven-staff-portal" \
  -d "scope=read:animals write:animals"
```

```json title="200 OK"
{
  "access_token": "blud_at_eyJzdWIiOiJjbHVk...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "read:animals write:animals"
}
```

Si l’ID du client (`scope`) est omis, le passerelle accorde les quatre droits de lecture requis. Si un droit hors catalogue est demandé, la réponse contient à la fois `400` et `invalid_scope`.

Chaque appel ultérieur inclut le jeton dans son en-tête.

```bash
curl https://sandbox.bludhaven-pets.workers.dev/animals/pet_krypto_210/health-records \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Cette route nécessite l’ID du client (`read:animals`) ; un jeton contenant uniquement `write:animals` renvoie alors la réponse `403`.

## Rafraîchir un jeton

Envoyer le jeton de rafraîchissement avant qu’il n’expire. Le passerelle fournit une nouvelle paire de jetons, et l’ancien jeton d’accès devient obsolète.

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=<REFRESH_TOKEN>" \
  -d "client_id=bludhaven-staff-portal"
```

Un jeton d’authentification client ne contient pas de jeton de rafraîchissement, car le client peut en créer un nouveau à tout moment.

## S’authentifier avec une clé API

Un terminal de gestion et une tâche nocturne n’utilisent pas de navigateur ni de session ; chacun d’eux possède sa propre clé, qui couvre uniquement les routes nécessaires à ses fonctions.

Le environnement de test (sandbox) publie deux clés utilisables. Les informations d’authentification de test doivent être copiables, donc elles sont mises à disposition publiquement.

| Clé | Accessibles | Appelants typiques |
|---|---|---|
| `bpk_sandbox_pos_7f3a91c4` | `read:retail`, `write:retail` | Registre de point de vente |
| `bpk_sandbox_ops_2d8be05f` | `read:animals`, `write:animals`, `write:adoptions`, `read:retail` | Tâche d’intégration nocturne |

Envoyez la clé dans l’en-tête et sautez chaque étape liée aux tokens

```bash
curl https://sandbox.bludhaven-pets.workers.dev/retail/inventory \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4"
```

La clé permet de consulter les stocks et de passer des commandes d’approvisionnement ; si cette même clé est utilisée pour modifier les informations d’un animal, le système refuse l’opération

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/animals \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4" \
  -H "Content-Type: application/json" \
  -d '{"name": "Orion", "species": "dog", "microchip_id": "985141002348999", "intake_branch_id": "loc_harbor_04"}'
```

```json title="403 Forbidden"
{
  "type": "https://api.bludhavenpets.com/errors/insufficient-scope",
  "title": "Insufficient Scope",
  "status": 403,
  "detail": "This API key lacks write:animals. Use a key assigned that scope, or send an OAuth token.",
  "instance": "/animals"
}
```

Remplacez-la par une clé de gestion des opérations : la même demande retourne alors la valeur `201`. Les clés définissent un ensemble d’autorisations spécifiques, et non l’ensemble du catalogue ; un registre laissé ouvert toute la nuit ne devrait pas pouvoir modifier les données des animaux

Une valeur non reconnue retourne la valeur `401`, et le système indique le nom du problème (le schéma de fonctionnement plutôt que le token en cause)

```http
WWW-Authenticate: ApiKey realm="bludhaven", error="invalid_key"
```

La rotation des clés se fait en trois étapes :

1. Émettre la nouvelle clé de remplacement.
2. Déployer la nouvelle valeur.
3. Supprimer l’ancienne clé après le dernier appelant ayant utilisé celle-ci.

Une clé qui est remplacée un vendredi soir rend le registre inutilisable pour les ventes le samedi.

## Lorsqu’une appel échoue…

Le passerelle détecte deux types d’échecs, et l’en-tête permet de les distinguer.

| Statut | Signification | Problème |
|---|---|---|
| `401` | Aucune authentification (credentiel manquant, jeton falsifié ou expiré, session obsolète, ou clé non répertoriée dans le registre) | `Bearer … error="invalid_token"` ou `ApiKey … error="invalid_key"` |
| `403` | Credentiel valide mais ne possédant pas la portée requise par la route | `error="insufficient_scope", scope="write:animals"` |

Le corps de la ligne `403` indique l’élément manquant dans la ligne `detail`. Demandez cet élément au moment de l’autorisation, puis essayez à nouveau. Un portail interne qui a rencontré ce problème en production n’a pas demandé suffisamment d’informations lors de l’identification de l’utilisateur.

Le corps du message `401` explique le problème de manière claire, afin que l’utilisateur sache quel credentiel est nécessaire. Une route qui ne nécessite que un jeton refuse tout autre type de clé (indiqué par `That route takes an OAuth bearer token, not an API key.`).

## Le catalogue des portées…

Chaque portée autorise l’accès à des fonctionnalités spécifiques. Il faut demander uniquement les informations nécessaires au flux de travail, car un jeton provenant d’un partenaire (indiqué par `admin:adoptions`) peut annuler une restriction temporaire („hold“).

| Portée | Autorisations accordées |
|---|---|
| `read:animals` | Accès aux données des animaux, historique des admissions, et conditions d’adoption |
| `write:animals` | Création, modification et suppression des fiches d’animaux |
| `read:adoptions` | Gère les demandes d’adoption. |
| `write:adoptions` | Retient les informations relatives à l’accueil des animaux, à leur libération et aux soumissions de demandes. |
| `read:applicants` | Conserve les comptes des candidats pendant la révision par le conseiller. |
| `write:applicants` | Crée et modifie les comptes des candidats. |
| `vet:clearance` | Dépose les certificats vétérinaires (seuls les professionnels agréés peuvent le faire). |
| `read:retail` | Gère les niveaux de stock et les commandes d’approvisionnement. |
| `write:retail` | Place et annule les commandes d’approvisionnement. |
| `admin:adoptions` | Surmonte les conflits liés aux restrictions d’accès et effectue les remboursements pour toute ligne de coût. |

## Séances d’adoption

Le candidat ne voit jamais les détails précis de l’adoption ; le portail public échange son e-mail et son mot de passe contre un jeton temporaire.

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/sessions \
  -H "Content-Type: application/json" \
  -d '{"email": "nadia.okafor@fastmail.com", "password": "<PASSWORD>"}'
```

```json title="200 OK"
{
  "token": "blud_sess_eyJzdWIiOiJ1c3JfOTkyMWJjIn0.9c1f4d2b7a",
  "expires_at": "2027-01-15T21:04:11Z",
  "scope": "read:applicants write:applicants"
}
```

Le système génère un nouveau jeton à chaque demande ; copiez donc la valeur du jeton présent dans votre réponse. L’exemple ci-dessus montre la structure de ce jeton, mais il ne s’agit pas d’une carte d’accès fonctionnelle.

Le portail conserve le jeton en mémoire et ne l'enregistre jamais sur le support de stockage. Il permet uniquement au demandeur d'accéder aux informations de lecture, rien de plus ; ainsi, une session piratée ne peut pas affecter les services d'accueil ni la vente au détail. La commande `DELETE /sessions/current` désactive le jeton, et tout appel ultérieur utilisant ce jeton renvoie le code d'erreur `401`.

## Quel cible valide quoi ?

| Cible | Vérification des identifiants |
|---|---|
| Démo en navigateur | Aucun besoin d’identifiant ; chaque requête est traitée sans authentification. |
| Portail de sandbox | Signature du jeton, date d’expiration et portée des droits ; ou recherche dans un registre pour vérifier la portée des droits. Un identifiant invalide renvoie `401`, une portée manquante renvoie `403`. |
| Production | Mêmes vérifications, plus un registre des clients révocables et un historique des actions effectuées pour chaque identifiant. |

La production n’ajoute rien de nouveau par rapport à ce que le lecteur peut tester dans l’environnement de sandbox, car la démo utilise un serveur d’autorisation réel.

## Les schémas d’authentification supportés par la plateforme

Quatre types d’identifiants sont acceptés par l’API : trois sont considérés comme des schémas de sécurité, et le quatrième est utilisé sous forme de jeton.

| Schéma déclaré dans le contrat | Ce qu’il permet d’identifier | Où il est applicable |
|---|---|---|
| `bludhaven_oauth` : Code d’autorisation | Membre du personnel ou partenaire, avec une étape de consentement | Portails pour le personnel, intégrations avec des partenaires |
| `bludhaven_oauth` : Identifiants du client | Services fonctionnant automatiquement, sans intervention humaine | Tâches nocturnes, scripts de conciliation |
| `api_key` : Identifiant d’un appareil ou d’une intégration | Portée des droits fixe | Enregistreurs de paiements, synchronisation entre serveurs |
| Token porteur provenant de `POST /sessions` | Pour une seule session d’utilisateur | Le portail d’adoption public |

OAuth couvre les intégrations qui nécessitent des informations d’identification fournies par une personne, tandis qu’un token couvre les informations stockées sur un appareil.

### Ce que la version de production ajoute…

Deux fonctionnalités sont disponibles derrière le portail de production, car une démo publique ne peut pas les présenter.

- **Sécurisation par connexion unique pour le personnel.** OpenID Connect déléguera l’authentification au fournisseur d’identité municipal, et l’échange de tokens reste inchangé.
- **TLS mutuel.** Les serveurs internes présentent un certificat client sur un domaine personnalisé. Cependant, le serveur de Cloudflare (`workers.dev`) ne l’accepte pas, ce qui empêche le sandbox de le démontrer.

Les webhooks sortants signent chaque requête avec HMAC (`X-Bludhaven-Signature`), et le sandbox expose un point de terminaison qui accepte des envois de test réels ([guide des webhooks](https://pvega62.github.io/software/fr/docs/platform-api/webhooks.md)).

La version « Basic » de ce système n’est pas mentionnée ici. Une paire de données codées en Base64 est transmise sous forme de texte brut avec chaque demande, tandis qu’un token porteur gère les communications entre serveurs, avec des paramètres d’accès spécifiques.

## Informations d’authentification requises

Envoyez un e-mail à **budbaker@bludhavenpets.com** pour obtenir un identifiant de client partenaire ou une clé API attribuée. Indiquez les paramètres d’accès requis par l’intégration ainsi que la branche logicielle concernée. Incluez également le contenu du champ `X-Request-Id` présent dans toute réponse erronée.
