# Créer un serveur de simulation Postman

> Configurez un serveur de simulation Postman pour simuler l’API d’ingestion des données de connexion à Datadog. Testez les formats des demandes et les flux de travail sans envoyer de données réelles.

Utilisez les fichiers d’exemple fournis par Postman pour simuler localement l’API d’ingestion des données de connexion à Datadog. Vérifiez les formats des demandes et les réponses aux erreurs, et exécutez les exemples pratiques sans envoyer de données vers un compte Datadog en ligne.

## Étape 1 : Configurer le projet

- **[Postman](https://www.postman.com/downloads/)**.
- Les fichiers JSON inclus dans ce projet doivent être téléchargés avant de commencer.

| Fichier | But |
  |---|---|
| [`DataPipeline-Environment.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-Environment.json) | Définit des variables réutilisables : `dd_site`, `mock_base_url` et `dd_api_key`. |
| [`DataPipeline-postman-collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-postman-collection.json) | Envoie des demandes réelles à l’API d’ingestion des logs de Datadog (`/api/v2/logs`). |
| [`DataPipeline-MockServer-Collection.json`](pathname:///software/downloads/mock-postman-json/DataPipeline-MockServer-Collection.json) | Configure des réponses fictives pour les mêmes points de terminaison en utilisant un serveur de simulation Postman. |

Consultez les mêmes fichiers dans le [répertoire de logiciels sur GitHub](https://github.com/pvega62/software/tree/main/downloads/mock-postman-json).

## Importez les fichiers dans Postman

1. Ouvrez Postman et sélectionnez **Import**.
2. Sélectionnez les trois fichiers JSON téléchargés en même temps.
3. Dans le sélecteur d’environnement de l’outil de barre d’outils, sélectionnez **Data Pipeline Environment**.

Après l’importation, Postman affiche trois éléments :

- Le **Projet de documentation du pipeline de données** envoie les demandes en temps réel.
- La **Collection de serveurs d’imitation de pipelines de données** („Data Pipeline Mock Server Collection“) contient les réponses simulées qui ont été enregistrées.
- L’**environnement de pipeline de données** fournit les variables communes aux deux collections.

## Créer le serveur de simulation

1. Dans la barre latérale de Postman, ouvrez le menu « Ajouter », puis sélectionnez **Serveur de simulation (Mock Server) ».
2. Sélectionnez **Collection existante**.
3. Sous **Collection**, sélectionnez **Data Pipeline Mock Server Collection**. Sous **Environment**, sélectionnez **Data Pipeline Environment**.
4. Sélectionnez **Déployer**.
5. Copiez l’adresse du serveur de simulation depuis l’environnement de travail (workbench).

Postman génère une adresse unique pour le serveur de simulation, du type :
`https://a12b34cd-1234-5678.mock.pstmn.io`

## Cliquez sur Enregistrer pour conserver les modifications

1. Envoyez votre première demande de simulation :
2. Trouvez la variable `mock_base_url`.
3. Testez une réponse d’erreur :

```text title="mock_base_url"
# Before
https://mock-server-url-from-postman.io

# After
https://a12b34cd-1234-5678.mock.pstmn.io
```

4. Cliquez sur **Enregistrer** pour conserver les modifications.

## Le serveur de simulation reproduit alors l’exemple enregistré sans vérifier les informations d’authentification

1. Ouvrez **POST /api/v2/logs** dans la **Collection de serveurs d' simulation de pipelines de données (Data Pipeline Mock Server Collection)**.
2. Alternance entre tests réels et tests avec serveur de simulation :
3. Choisissez **Envoyer**.

Le serveur de simulation retourne une réponse simulant la valeur `202 Accepted` et rejoue le contenu de l’exemple enregistré.

```json title="Réponse : 202 Accepté"
{
  "status": "accepted",
  "message": "Log event received by mock server."
}
```

La véritable API d’ingestion des logs de Datadog retourne `202 Accepted` accompagné d’un objet JSON vide (`{}`). La collection fictive (mock) retourne un objet lisible afin de confirmer que le serveur de simulation a bien reçu la demande.

## 5. Tester une réponse d’erreur

Datadog rejette les événements qui omettent le champ obligatoire `message`. Pour reproduire ce rejet, supprimez le champ `message` du corps de la demande et sélectionnez à nouveau **Envoyer**. Postman compare le contenu de la demande avec chaque exemple enregistré et affiche alors l’exemple correspondant (indiqué par le numéro `400`).

```json title="Réponse : 400 Demande invalide"
{
  "errors": [
    {
      "detail": "Malformed payload: the 'message' field is required",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

Pour renvoyer un exemple spécifique, quel que soit le corps de la requête, ajoutez un en-tête `x-mock-response-code` avec le code d'état souhaité, par exemple `400`.

Le serveur de simulation rejoue un exemple enregistré et ne valide jamais les informations d’identification (les « credentials »), donc il ne retourne aucune réponse (pas de valeur correspondant à `401`). Pour tester le cas où une clé API est manquante, supprimez l’en-tête `DD-API-KEY` et envoyez la requête **POST /api/v2/logs** depuis le **Projet de documentation du pipeline de données** (Data Pipeline Documentation Project). La page [API d’ingestion des journaux](https://pvega62.github.io/software/fr/docs/data-pipelines/api-ingest-stream.md) liste la réponse associée à chaque code d’erreur.

## 6. Alterner entre les tests en temps réel et les tests de simulation

Les deux collections utilisent le même fichier d’environnement. Pour passer d’un environnement réel à un environnement de simulation (mock), il suffit de modifier ce fichier.
Pour les tests, changez la collection que vous utilisez :

| Objectif | Collection | Variable d’adresse de base |
|---|---|---|
| Tester avec le véritable Datadog | `DataPipeline-postman-collection.json` | `{{dd_site}}` → `datadoghq.com` |
| Tester localement ou hors ligne | `DataPipeline-MockServer-Collection.json` | `{{mock_base_url}}` → votre adresse de simulation |

Définissez la valeur de `dd_api_key` dans l’environnement avant d’envoyer une demande en temps réel. Cette approche vérifie les formats des demandes et des réponses avant que les données ne soient envoyées sur votre compte Datadog.

## Visualisation du flux de requêtes

**Diagramme**

```mermaid
sequenceDiagram
    participant Dev as Postman (utilisateur)
    participant Mock as Serveur d'émulation Postman
    participant Resp as Réponse d'émulation

    Dev->>Mock: POST /api/v2/logs
    Note right of Dev: En-têtes : DD-API-KEY, Content-Type
    Note right of Dev: Corps : JSON tableau de journaux
    Mock-->>Resp: Evaluate against saved examples
    Resp-->>Dev: Return 202 Accepted or 400/401 error
```

**ASCII**

```text title="ASCII diagramme"
+-----------------------+                       +-----------------------+
|        Postman        |   POST /api/v2/logs   |      Mock Server      |
|       (Client)        | --------------------> |                       |
|                       |                       |  Evaluate request     |
|   - DD-API-KEY header |                       |  against examples     |
|   - JSON log body     | <-------------------- |                       |
|                       |   202 / 400 / 401     |                       |
+-----------------------+                       +-----------------------+
```

## Vérification avant le trafic réel

Cette configuration de serveur simulé illustre le même schéma de vérification que celui que vous appliquez lorsque vous
développez ou documentez une intégration API réelle :

- **Vérifiez la structure de la demande** et les en-têtes requis (`DD-API-KEY`, `Content-Type`) avant d’envoyer le trafic réel.
- **Confirmez que les charges utiles JSON** correspondent au schéma attendu : un tableau d’objets de journalisation, chacun avec un champ `message`.
- **Testez la gestion des erreurs** (`400`, `401`, `429`) sans consommer de quota API ni polluer un index de journaux de production.
- **Développez et vérifiez les exemples de documentation** sur un point de terminaison stable et reproductible.

Le même schéma s’applique lorsque vous documentez le **kit de développement logiciel (SDK) Galileo**. Vous testez les fonctions instrumentées
dans un flux de journaux `dev` avant de les promouvoir en `production`, ce qui garantit la configuration correcte
des métriques d’évaluation avant l’arrivée du trafic utilisateur réel.

## Prochaines étapes

- [Flux d’événements et pipelines d’observabilité](https://pvega62.github.io/software/fr/docs/data-pipelines/api-ingest-stream.md)
- [Diriger les journaux d’applications cloud vers un pipeline](https://pvega62.github.io/software/fr/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [Aperçu de l’observabilité parallèle](https://pvega62.github.io/software/fr/docs/data-pipelines/before-you-begin.md)
- [Flux d’événements et pipelines d’observabilité](https://pvega62.github.io/software/fr/docs/data-pipelines/concept-observability-pipelines.md)
