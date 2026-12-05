# Ingérer des événements à l’aide de l’API d’ingestion de journaux de Datadog

> Référence de l’API permettant d’envoyer des données de journaux et d’événements à Datadog pour traitement, routage et livraison ultérieure.

**Cette API prend en charge l’ingestion à haute vitesse et en temps réel de données structurées et semi-structurées.**

Actions supportées par cette API :
Voir les clés API et les informations relatives aux applications (JSON) pour gérer vos identifiants d’accès.

## Avant de commencer

- Envoyer les journaux (logs) directement depuis les applications cloud sans installer l’agent Datadog.
- Appliquer des traitements de pipeline, tels que le Grok Parser, le Remapper et le Lookup Processor, aux données reçues.
- Diriger les journaux de route vers des index, des archives ou des destinations d’alerte en fonction de leur contenu.
- Réduire le coût d’indexation en combinant cet endpoint avec des règles d’échantillonnage et de filtrage.

:::note
Consultez la section [API et clés d’application de Datadog](https://docs.datadoghq.com/fr/account_management/api-app-keys/) pour gérer vos identifiants d’accès.
:::

## Avant de commencer

Assurez-vous d’avoir :

- Une **clé API de Datadog** dotée des autorisations d’ingestion des logs. La trouver dans **Paramètres de l’organisation** → **Clés API**.
- Votre **adresse du site Datadog**. Cette adresse varie en fonction de la région.

| Région | Adresse du site |
  |---|---|
| US Est | `datadoghq.com` |
| US3 West | `us3.datadoghq.com` |
| US5 Central | `us5.datadoghq.com` |
| UE | `datadoghq.eu` |
| AP1 Japon | `ap1.datadoghq.com` |
| AP2 Australie | `ap2.datadoghq.com` |

- Vérifiez que `curl` ou Postman est installé.
- Les données de journalisation doivent être au format spécifié par JSON.

## Aperçu du pipeline

**Diagramme**

```mermaid
flowchart LR
    A["Application cloud<br/>ou microservice"] -->|POST /api/v2/logs| B["API d'ingestion de logs Datadog<br/>"]
    B --> C["Pipeline de logs<br/>• Analyseur Grok<br/>• Rémappeur<br/>• Processeur de recherche"]
    C --> D["Moteur d'acheminement<br/>• Filtres<br/>• Index<br/>• Règles d'échantillonnage"]
    D --> E{{"Destinations<br/>Explorateur de logs · S3 · SIEM · Alertes"}}
```

**ASCII**

```text title="ASCII diagramme"
 [Cloud App]      POST /api/v2/logs     [Datadog Log]
 [or Microservice] -------------------> [Ingestion API]
                                               |
                                               v
                                        [Log Pipeline]
                                       (Grok, Remap,
                                           Lookup)
                                               |
                                               v
                                        [Routing Engine]
                                       (Filters, Indexes,
                                             Rules)
                                               |
                                               v
                                        { Destinations }
                                       (Explorer, S3,
                                        SIEM, Alerts)
```

## Pointe de terminaison d’ingestion

POST `https://http-intake.logs.{dd_site}/api/v2/logs`

Remplacez `{dd_site}` par l’adresse du site de votre région, par exemple `datadoghq.com` ou `ap2.datadoghq.com`.

### En-têtes de la demande

| En-tête | Valeur | Obligatoire | Description |
|---|---|---|---|
| `DD-API-KEY` | `<your_api_key>` | Oui | Votre clé API Datadog |
| `Content-Type` | `application/json` | Oui | Format du contenu de la demande |
| `Content-Encoding` | `gzip` | Optionnel | Format compressé du contenu de la demande. Datadog le recommande pour les lots de données volumineux. |

### Corps de la demande

Le corps de la demande est un tableau contenant un ou plusieurs objets de journalisation. Chaque objet de journalisation comprend les champs suivants :

| Champ | Type | Obligatoire | Description |
|---|---|---|---|
| `message` | Chaîne de caractères | Oui | Contenu du message de journalisation |
| `ddsource` | Chaîne de caractères | Recommandé | Le nom d’intégration de la technologie à partir de laquelle provient le journal (log), tel que `python` ou `nginx` |
| `ddtags` | Chaîne de caractères | Opcional | Des balises séparées par des virgules, comme `env:prod,team:payments` |
| `hostname` | Chaîne de caractères | Optionnel | Nom de l’hôte qui a généré le journalisation |
| `service` | Chaîne de caractères | Recommandé | Nom de l’application ou du service concerné |
| `status` | Chaîne de caractères | Recommandé | La gravité de l’événement de journalisation, par exemple `info` ou `ERROR` |
| `timestamp` | Chaîne de caractères | Opcional | L’heure de l’événement, par exemple `2025-11-15T08:30:00Z`. Voir la note sur le format de l’horodatage. |

:::note
Incluez obligatoirement `message`. Datadog utilise `service`, `ddsource` et `ddtags` pour filtrer, trier et comparer les données. Les autres champs sont optionnels.
:::

### Exemple de contenu de la demande

```json title="Charge utile : journal unique"
[
  {
    "message": "Transaction failed: Gateway timeout",
    "ddsource": "java",
    "ddtags": "env:prod,region:us-east-1",
    "hostname": "payments-host-01",
    "service": "payment-gateway",
    "status": "ERROR",
    "timestamp": "2025-11-15T08:30:00Z",
    "transaction_id": "txn_998877",
    "customer_id": "cus_554433"
  }
]
```

:::note
Utilisez le format Coordonné Universel du Temps (UTC) de l’Organisation Internationale de Normalisation (ISO) pour `timestamp`. Datadog aligne la chronologie des journaux dans l’explorateur de journaux (Log Explorer) sur cette valeur. Les journaux sans horodatage utilisent l’heure d’ingestion. Datadog accepte des horodatages allant jusqu’à 18 heures dans le passé.
:::

### Exemple de commande cURL

```bash title="cURL"
export DD_API_KEY="your_datadog_api_key_here"
export DD_SITE="datadoghq.com"

curl -X POST "https://http-intake.logs.$DD_SITE/api/v2/logs" \
  -H "DD-API-KEY: $DD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "message": "Transaction failed: Gateway timeout",
      "ddsource": "java",
      "ddtags": "env:prod,region:us-east-1",
      "hostname": "payments-host-01",
      "service": "payment-gateway",
      "status": "ERROR",
      "transaction_id": "txn_998877"
    }
  ]'
```

## Codes de réponse

| Code | Statut | Description |
|---|---|---|
| `202` | Accepté | Le contenu de la demande a été accepté et mis en file d’attente pour indexation |
| `400` | Demande incorrecte | Erreur de formatage ou de validation |
| `401` | Non autorisé | L’en-tête `DD-API-KEY` manque |
| `403` | Interdit | La clé API est invalide ou ne dispose pas des autorisations nécessaires pour l’ingestion des journaux |
| `408` | Délai d’attente de la demande expiré | La demande a expiré. Essayez à nouveau après un bref délai. |
| `413` | Contenu de la demande trop volumineux | Le contenu dépasse les 5 Mo (non compressé) |
| `429` | Trop de demandes | Le client a dépassé la limite d’envoi de demandes |
| `500` | Erreur interne du serveur | Datadog a rencontré un problème inattendu. Essayez à nouveau après un bref délai. |
| `503` | Service indisponible | Datadog est à pleine capacité. Essayez à nouveau après un bref délai. |

### 202 : La demande a été acceptée

Une réponse de type `202 Accepted` confirme que Datadog a reçu le contenu de la demande. Le corps de la réponse contient un objet JSON vide. Les événements journaliers apparaîtront dans l’explorateur de journaux en quelques secondes.

```http title="Réponse : 202 Accepté"
HTTP/1.1 202 Accepted
Content-Type: application/json
```

```json title="Corps de la réponse : 202 Accepté"
{}
```

### 400 : Demande incorrecte

Datadog retourne ce code lorsque le contenu de la demande ne passe pas la validation :

- 401 : Non autorisé et 403 : Interdit
- Le contenu du payload omet le champ obligatoire `message`.
- 413 : Contenu de la demande trop volumineux

```json title="Réponse : 400 Demande invalide"
{
  "errors": [
    {
      "detail": "Invalid JSON",
      "status": "400",
      "title": "Bad Request"
    }
  ]
}
```

### Datadog retourne ce code lorsque le contenu de la demande dépasse les 5 Mo (non compressé)

Datadog retourne la valeur `401 Unauthorized` lorsque l’en-tête `DD-API-KEY` est absent. Datadog retourne la valeur `403 Forbidden` lorsque la clé API ne passe pas la validation ou que les autorisations d’ingestion des journaux sont manquantes.

```json title="Réponse : 403 Interdit"
{
  "errors": [
    {
      "detail": "Forbidden",
      "status": "403",
      "title": "Forbidden"
    }
  ]
}
```

### Vous avez envoyé trop de demandes. Envoiez moins de demandes, ou regroupez-les dans un seul fichier

Autres erreurs pouvant être réessayées

```json title="Réponse : 413 Charge utile trop volumineuse"
{
  "errors": [
    {
      "detail": "Payload too large",
      "status": "413",
      "title": "Payload Too Large"
    }
  ]
}
```

### Trop de demandes

Vous avez envoyé trop de demandes. Envoiez-en moins, ou regroupez les objets de journalisation dans un seul ensemble de données (array payload).

### D'autres erreurs pouvant être réessayées

Datadog retourne également les valeurs `408 Request Timeout`, `500 Internal Server Error` et `503 Service Unavailable` pour les échecs temporaires. Réessayez la demande avec un mécanisme de retraitement progressif. Envoyez des lots plus petits si le problème `408 Request Timeout` persiste.

## Grouper les événements de journalisation

Vous pouvez envoyer jusqu’à **1 000 entrées de journalisation** dans une seule demande en passant un tableau. Datadog recommande cette approche pour les services à fort volume.

```json title="Charge utile : journaux groupés"
[
  {
    "message": "User login succeeded",
    "service": "auth-service",
    "ddsource": "python",
    "ddtags": "env:prod",
    "status": "INFO"
  },
  {
    "message": "Transaction failed: Gateway timeout",
    "service": "payment-gateway",
    "ddsource": "python",
    "ddtags": "env:prod",
    "status": "ERROR",
    "transaction_id": "txn_998877"
  }
]
```

**Limites :**

- Cas d’utilisation courants
- Dépannage
- Prochaines étapes

## Cas d'utilisation courants

- Consommer des journaux (logs) provenant de microservices sans déployer l’agent Datadog.
- Envoyer des événements structurés de type JSON depuis des fonctions sans serveur telles que Amazon Web Services (AWS) Lambda ou Google Cloud Run.
- Telemétrie en continu provenant de dispositifs IoT ou de services d’edge computing.
- Affecter les événements enrichis à des systèmes d’information sur la sécurité et de gestion des événements (SIEM), à des services de stockage en ligne tels que S3, ou à des systèmes d’alerte via des pipelines de traitement des journaux (Log Pipelines).
- Soumission des journaux de suivi (logs) provenant des pipelines d’intégration continue et de livraison continue (CI/CD), ou des scripts de déploiement.

## Dépannage

| Problème | Cause probable | Solution |
|---|---|---|
| `401 Unauthorized` | Clé API incorrecte ou manquante. | Vérifiez `DD_API_KEY` dans **Org Settings** → **API Keys** |
| `400 Bad Request` | Format non valide JSON | Vérifiez avec `jq . payload.json` avant d'envoyer |
| Ne pas se connecter à l’explorateur | Filtre de pipeline excluant les logs | Effacer les filtres. Vérifier ensuite les règles de routage de l’index. |
| Horodatage incorrect | Format non UTC ou non ISO 8601, ou datant d’il y a plus de 18 heures | Utilisez le format `"2025-11-15T08:30:00Z"`. Envoyez les journaux d’activité dans les 18 heures suivant l’événement. |
| `429 Too Many Requests` | Limite de fréquence dépassé | Grouper les objets de journalisation en un seul ensemble de données (array payload) |

## Prochaines étapes

- [Diriger les journaux d’applications cloud vers un pipeline](https://pvega62.github.io/software/fr/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [Créez un serveur d’ simulation Postman](https://pvega62.github.io/software/fr/docs/data-pipelines/creating-postman-mock-server.md).
- [Aperçu de l’observabilité parallèle](https://pvega62.github.io/software/fr/docs/data-pipelines/before-you-begin.md)
- [Flux d’événements et pipelines d’observabilité](https://pvega62.github.io/software/fr/docs/data-pipelines/concept-observability-pipelines.md)
- [Référence de l’API d’ingestion des logs de Datadog](https://docs.datadoghq.com/api/latest/logs/)
- [Procédurs de traitement des pipelines de logs](https://docs.datadoghq.com/fr/logs/log_configuration/processors/)
