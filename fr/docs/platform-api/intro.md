# Présentation de l’API Blüdhaven Pets

> Aperçu de l’API d’entreprise Blüdhaven Pets, couvrant l’accueil des animaux, les autorisations vétérinaires, le blocage des réservations d’adoption et les inventaires en magasin.

L’API Blüdhaven Pets (`api.bludhavenpets.com`) gère l’accueil des animaux via divers canaux, les licences municipales obligatoires, les autorisations de santé vétérinaire, le blocage des réservations d’adoption pendant 30 minutes ainsi que les inventaires en points de vente.

## Architecture du système

Blüdhaven Pets relie trois refuges physiques et des installations de vente au détail à un catalogue en ligne pour les adoptions et les fournitures :
- **Harbor Branch** (`loc_harbor_04`) s’occupe du traitement des demandes d’admission, de l’observation en quarantaine, des procédures chirurgicales et de la récupération post-opératoire.
- **Le service « Commerce de détail du centre-ville »** (`loc_downtown_01`) gère l'espace d'adoption, le comptoir de fournitures, le centre de nutrition et les rendez-vous de toilettage.
- Le **West End Shelter** (`loc_westend_08`) assure un accueil temporaire à long terme ainsi que l’intégration des animaux sauvés par des organisations partenaires.

## Modules disponibles

### [Référence API interactive](https://pvega62.github.io/software/fr/docs/platform-api/reference.md)
Explorez les points de terminaison (endpoints), examinez les schémas représentés par JSON, et testez des requêtes en temps réel dans la référence à trois panneaux de Scalar.

### [Modèle de domaine](https://pvega62.github.io/software/fr/docs/platform-api/domain-model.md)
Examinez les modèles d’entité principaux, les dossiers vétérinaires, les cycles de vie des machines à états (de `INTAKE` à `ADOPTED`) ainsi que les règles invariantes.

### [Blocages et concurrence](https://pvega62.github.io/software/fr/docs/platform-api/holds-and-concurrency.md)
Découvrez comment la plateforme gère les verrous de réservation d’une durée de 30 minutes et résout les situations de concurrence (« race conditions ») entre les caisses en magasin et les points de règlement en ligne (HTTP `409 Conflict`).

### [Frais et remboursements](https://pvega62.github.io/software/fr/docs/platform-api/fees-and-refunds.md)

### [Conformité et licences](https://pvega62.github.io/software/fr/docs/platform-api/compliance-and-licensing.md)

### [Demandes de test](https://pvega62.github.io/software/fr/docs/platform-api/test-requests.md)
Envoyez des appels en direct à partir de la documentation interactive de ce site, vers la passerelle de test ou la démo du navigateur.

### [Authentification et champs d’application](https://pvega62.github.io/software/fr/docs/platform-api/authentication.md)
Acceptez l'écran de consentement ou générez un jeton à l'aide de curl, puis consultez les dix champs d'application qu'un jeton peut comporter.

### [Détails des erreurs et des problèmes](https://pvega62.github.io/software/fr/docs/platform-api/errors.md)
Lisez le document RFC 9457, puis étudiez les neuf types d’erreurs retournés par la plateforme.

### [Pagination](https://pvega62.github.io/software/fr/docs/platform-api/pagination.md)
Parcourez la page `GET /animals` ligne par ligne, et arrêtez-vous à la ligne `has_more` plutôt qu’à un tableau vide.

### [Limites de fréquence d’utilisation](https://pvega62.github.io/software/fr/docs/platform-api/rate-limits.md)
Lire `Retry-After` à partir d'un `429` et prendre du recul sans se précipiter sur une fenêtre.

### [Versionnement](https://pvega62.github.io/software/fr/docs/platform-api/versioning.md)
Séparez le chemin indiqué par `/v1` de la version du contrat datée, et identifiez les modifications apportées lors d’une mise à jour majeure (« major update »).

### [Dépannage](https://pvega62.github.io/software/fr/docs/platform-api/troubleshooting.md)
Associez chaque symptôme à sa cause, ainsi qu’au correctif qui le résout.

### [Webhooks et signatures](https://pvega62.github.io/software/fr/docs/platform-api/webhooks.md)
Vérifiez les signatures des événements envoyés par la plateforme, et testez les envois avec l’extrémité de distribution (dispatch endpoint) de la sandbox.

## Accès à l’API et environnements

| Environnement | URL de base | But |
Vérifiez les différents postes de frais figurant sur le dossier de demande d'adoption, le montant de l'acompte de réservation non remboursable, ainsi que les délais d'éligibilité régissant les remboursements.
Examiner les normes réglementaires relatives aux puces électroniques (ISO 11784/11785), les périodes d'observation obligatoires en matière de rage, ainsi que les barèmes tarifaires applicables à l'enregistrement municipal des animaux de compagnie.
|---|---|---|
| Portail de sandbox | `https://sandbox.bludhaven-pets.workers.dev` | Répond à toutes les opérations avec des enregistrements représentatifs et gère le serveur d’autorisation OAuth 2.0. Les autorisations et les paiements sont simulés ; la réserve temporaire est annulée lorsque le système est réinitialisé. |
| Démo pour navigateur | `/software/api-mock` | Permet d’explorer les fonctionnalités du service sans avoir de compte. |
| Portail de production | `https://api.bludhavenpets.com/v1` | Synchronisation en temps réel des données de vente en magasin et gestion des processus d’adoption. Exige des identifiants contractuels. |

La liste déroulante affiche ces trois environnements dans cet ordre, avec le portail de sandbox en premier. L’accès au portail de production nécessite des identifiants contractuels.

### Groupes d’extrémités

- `animals` Gère les enregistrements des demandes, les conditions d’adoption et les téléchargements de photos.
- `adoptions` Gère les réservations temporaires de 30 minutes, la libération des réservations, les soumissions de demandes et les remboursements.
- `applicants` Gère les comptes des adoptants ainsi que les jetons de session.
- `retail` Gère les inventaires des produits et les commandes de réapprovisionnement.
- `veterinary` Gère les certificats de vaccination antirabique, les certifications de stérilisation et la libération des animaux après quarantaine.
- La fonctionnalité `webhooks` assure la livraison des événements signés ainsi que l’envoi des tests correspondants. Les deux enveloppes contenant ces informations se trouvent dans la section `webhooks` du contrat, et le chemin d’envoi est défini sous `paths` afin que la console puisse effectuer l’expédition.

### Authentification

Cinq requêtes ne nécessitent aucune vérification de sécurité.

- La fonctionnalité `GET /animals` affiche les enregistrements reçus.
- La fonctionnalité `GET /animals/{animalId}` retourne le profil d’un animal.
- La fonctionnalité `POST /applicants` crée un nouveau compte.
- La fonctionnalité `POST /sessions` échange les données d’identification contre un jeton de session.
- La fonctionnalité `POST /webhooks/test-dispatch` fournit un échantillon de livraison signé pour que le destinataire puisse effectuer un test.

Le catalogue reste accessible au public car les futurs adoptants peuvent y jeter un coup d’œil avant de s’inscrire. L’enregistrement et le connexion sont également accessibles pour la même raison : l’applicationur n’a pas encore de compte. Le chemin d’envoi reste ouvert afin que les tests puissent être effectués avant que les données d’identification ne soient mises en œuvre.

Toutes les autres requêtes utilisent l’un des deux schémas suivants :

- Le **jeton porteur OAuth 2.0** autorise les portails internes de l’organisation ainsi que les organisations partenaires chargées des sauvetages. Appuyez sur “Connect” pour valider l’écran de consentement, ou générez un jeton à l’aide des données d’identification de l’utilisateur. Ce jeton définit les autorisations (scopes) qui séparent les opérations de lecture de celles d’écriture et restreint l’accès aux informations vétérinaires aux professionnels agréés.
- **La clé API** permet d'authentifier les tâches de serveur à serveur et les terminaux de caisse. Envoyez-la dans l'en-tête `X-API-Key`. Chaque clé dispose d'un champ d'application défini ; ainsi, une clé de caisse n'accède qu'aux stocks de vente au détail et à rien d'autre.

Le portail de sandbox vérifie les deux identifiants (credentials). Il contrôle la signature, l’expiration et la portée (scope) d’un jeton (token), puis recherche l’identifiant dans son registre. Un identifiant manquant ou non reconnu retourne la valeur `401` ; un identifiant ne possédant pas la portée requise par la route retournée retourne la valeur `403`.

Pour obtenir des identifiants de test ou pour enregistrer une application partenaire d’intégration, veuillez contacter **budbaker@bludhavenpets.com**.
