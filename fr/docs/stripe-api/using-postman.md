# Utiliser Postman pour se connecter à l’API de Stripe

> « Utilisez Postman pour vous connecter à l’API de Stripe. »

À la fin de cette page, vous disposerez d’une collection dédiée à Stripe et d’un environnement Postman qui authentifie chaque demande à l’aide de votre clé API. Vous envoyez une demande pour confirmer que Stripe accepte cette clé.

Postman envoie les demandes et affiche les réponses. Un espace de travail partagé permet à votre équipe de travailler sur la même collection.

## Prérequis de connexion

Rassemblez ces éléments avant de commencer :

- Un [compte Postman](https://www.postman.com/).
- Un compte Stripe avec accès au tableau de bord.
- Accès réseau à `https://api.stripe.com/`, l’adresse de base pour les demandes à l’API de Stripe.

## Configurer Postman

1.  Téléchargez et installez l’application [Postman](https://www.postman.com/).
2.  Ouvrez l’application Postman et suivez la procédure de configuration.

![Espace de travail Postman avec le champ de recherche en haut de l’écran](./img/postman-homepage.png)

Entrez “Stripe” dans le champ de recherche, puis sélectionnez l’espace de travail “Stripe Developers”.

3.  Choisissez l’icône “Collections”, puis sélectionnez la collection dont le nom contient la date la plus récente.

![Résultats de la recherche Postman listant les collections d’API de Stripe et leur date de création](./img/stripe-developers-apis-search.png)

La collection ainsi créée apparaîtra dans la section “Collections” de votre espace de travail.

4.  Sélectionnez l'icône **Collections**, puis choisissez la collection dont le nom comporte la date la plus récente.
5.  Sélectionnez **Fork** pour ajouter la collection à votre propre espace de travail.

Vous verrez la collection issue de la fork sous **Collections** dans votre espace de travail.

## Copier une clé API

Stripe authentifie chaque demande API à l’aide d’une clé API, envoyée via HTTPS, et lit cette clé depuis l’en-tête `Authorization`. Les méthodes d’authentification Basic Auth et les jetons (bearer tokens) sont toutes deux acceptées.

Votre compte contient déjà des clés API ; il vous suffit donc de copier une clé existante plutôt que de générer une nouvelle. Stripe recommande d’utiliser des clés API restreintes pour les nouvelles intégrations, car elles n’accordent que les permissions que vous avez sélectionnées. Une clé secrète fonctionne également, mais elle offre un accès illimité. Les clés restreintes commencent par `rk_`, tandis que les clés secrètes commencent par `sk_`. Ces étapes s’appliquent à les deux types de clés.

1.  Ouvrez le [Panneau de contrôle de Stripe](https://dashboard.stripe.com/), puis allez à **Développeurs** > **Clés API**.
2.  Affichez une clé secrète, ou créez une clé restreinte avec les autorisations nécessaires à vos demandes.
3.  Sélectionnez la clé que vous souhaitez copier dans votre presse-papiers.

    :::note
Ne partagez jamais votre clé API avec d’autres utilisateurs.
    :::

4.  Retournez à l’application Postman.
5.  Sélectionnez **Environnements**, puis choisissez **Ajouter (+)**.
6.  Entrez un nom dans la case **Nom**, par exemple **Stripe API**.
7.  Entrez `secret_key` dans la case **Variable**, puis collez la clé copiée dans la case **Valeur actuelle**.

![Boîte de dialogue de configuration de l'environnement Postman avec la variable « secret_key » et sa valeur actuelle](./img/image.png)

8.  Sélectionnez **Enregistrer**.
9.  Sélectionnez le menu déroulant **Environnement**, puis choisissez **Stripe API**.

Le menu déroulant affichera désormais **Stripe API**. Postman ajoutera votre clé à chaque demande.

## Vérification de la connexion

Envoyez une requête nécessitant votre clé. Le point de terminaison « balance » lit les données du compte. Une réponse `200` confirme que la clé fonctionne.

1.  Ouvrez la collection et sélectionnez une demande (demande représentée par un numéro, par exemple `GET`), comme par exemple `/v1/balance`.
2.  Sélectionnez **Envoyer**.

    :::tip[Réponse réussie]
Si la réponse est de type `200 OK`, cela signifie que Postman n’a pas envoyé de clé valide ; vérifiez que le nom de la variable utilisée correspond à celui défini dans la collection, et que la valeur affichée est bien la clé API (et non la clé publiable).
    :::

    :::danger[Réponse d’erreur]
Si la réponse est de type `401`, cela signifie que la clé n’a pas les autorisations nécessaires pour cet endpoint ; accordez ces autorisations dans le tableau de bord, ou utilisez une clé avec des droits plus larges.

Une réponse de type `403` indique que la clé ne dispose pas des autorisations nécessaires pour cet endpoint. Accordez les autorisations via le tableau de bord, ou utilisez une clé offrant un accès plus large.
    :::

## Prochaines étapes

- [Obtenir le solde](https://pvega62.github.io/software/fr/docs/stripe-api/balance/obtain-balance.md).
- [Créer un remboursement](https://pvega62.github.io/software/fr/docs/stripe-api/refund/create-refund.md).
