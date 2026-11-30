# Référence API interactive

> Explorez et testez le contrat OpenAPI 3.1 de Blüdhaven Pets dans la référence à trois panneaux de Scalar.

La plateforme Blüdhaven Pets publie un contrat OpenAPI 3.1 qui couvre les opérations relatives aux animaux (réception, autorisations municipales, certificats vétéraires, listes d’attente pour l’adoption, inventaire des magasins). Effectuez des appels depuis la console ci-dessous. Ouvrez la référence autonome pour une vue en plein écran.

## Sélection d’un serveur

Scalar identifie chaque serveur par son adresse ; la liste affiche trois URL.

La première entrée est `https://sandbox.bludhaven-pets.workers.dev`. Elle figure en tête de la liste et correspond à une véritable entrée HTTP. Les routes publiques acceptent les appels anonymes ; les routes sécurisées nécessitent une authentification provenant du serveur d’autorisation du sandbox.

La deuxième entrée se termine également par `/software/api-mock` et lance la démo en ligne. Les requêtes sont traitées directement depuis la page, sans nécessité d’authentification. La page affiche la réponse de la démo lors de la première visite ; il s’agit de données publiées, et non de l’état réel des systèmes. De plus, la démo ignore les paramètres de requête tels que `limit`.

La troisième entrée est `https://api.bludhavenpets.com/v1`. Elle concerne le portail de production, qui nécessite des identifiants contractuels.

La barre latérale contient un bouton **Open API Client**. Ce bouton transmet les informations contractuelles à l’application cliente de Scalar. Celle-ci récupère ensuite le fichier de spécification lui-même. L’importation se déroule sur le site déployé ; une prévisualisation depuis localhost ou une adresse de réseau locale ne peut pas accéder à ce fichier.

## Où aller ensuite

- [Demandes de test](https://pvega62.github.io/software/fr/docs/platform-api/test-requests.md) : Envoyez des appels depuis cette console, puis validez le contrat localement.
- [Authentification et champs d’application](https://pvega62.github.io/software/fr/docs/platform-api/authentication.md) : L’échange d’informations, les clés API et le catalogue des champs d’application.
- [Dépannage](https://pvega62.github.io/software/fr/docs/platform-api/troubleshooting.md) : Symptômes, état du problème, causes et solutions.
