# Avant de commencer avec l'observabilité parallèle du cloud et de l'IA

> Prérequis, outils et contexte pour utiliser les pipelines de logs Datadog et l'observabilité des grands modèles linguistiques (LLM) avec Galileo.

Préparez les outils pour le travail sur les pipelines et l'observabilité. Configurez l'ingestion de logs Datadog. Tracez les appels aux grands modèles linguistiques dans Galileo. Vous pouvez utiliser les deux outils.

## Workflows couverts

Cette section contient deux workflows :

1. **Ingestion et routage des logs opérationnels avec Datadog**

   - Collectez les logs JSON des applications cloud. Utilisez l'API d'ingestion de logs Datadog. Appliquez des processeurs de pipeline. Acheminez les données vers des destinations en aval.

2. **Traçage et évaluation des LLM avec Galileo**

   - Ajoutez Galileo aux services d'IA. Capturez les traces d'appels et les spans.

Suivez la documentation dans l'ordre recommandé :

1. **[Flux d'événements et pipelines d'observabilité](https://pvega62.github.io/software/fr/docs/data-pipelines/concept-observability-pipelines.md)**. Explorez l'architecture conceptuelle et la manière dont Datadog et Galileo fonctionnent ensemble.
2. **[Envoyer des événements avec l'API d'ingestion de logs Datadog](https://pvega62.github.io/software/fr/docs/data-pipelines/api-ingest-stream.md)**. Découvrez les paramètres des points de terminaison, l'authentification et les schémas de charge utile.
3. **[Acheminer les logs des applications cloud vers un pipeline](https://pvega62.github.io/software/fr/docs/data-pipelines/route-cloud-app-logs-guide.md)**. Suivez un guide pratique pour envoyer et vérifier les logs d'une application exemple.

## Outils nécessaires

### Ingestion de logs Datadog
- **cURL ou [Postman](https://www.postman.com/)** envoie les requêtes API à l'API d'ingestion de logs Datadog.
- **Un terminal ou un shell** fonctionne sur macOS, Linux et Windows PowerShell.
- **`jq`** valide les charges utiles JSON avant leur envoi. Cet outil est facultatif mais recommandé.

### Traçage des grands modèles linguistiques avec Galileo
- **Python 3.9+** ou **Node.js 18+** prend en charge le SDK Galileo.
- **`pip` ou `npm`** installe le SDK.

**Python**

```bash
pip install galileo
```

**TypeScript**

```bash
npm install galileo
```

- **Un éditeur de code** prend en charge [VS Code](https://code.visualstudio.com/download), [Cursor](https://www.cursor.com/) et [Antigravity](https://antigravity.google/).

## Informations d'identification nécessaires

### point de terminaison Datadog
| Information d'identification | Où la trouver |
|---|---|
| **Clé API** | Datadog → **Paramètres de l'organisation** → **Clés API** |
| **Adresse du site Datadog** | Dépend de votre région. Utilisez `datadoghq.com` aux États-Unis. Utilisez `datadoghq.eu` dans l'UE. Consultez [Sites Datadog](https://docs.datadoghq.com/getting_started/site/). |

### Galileo
| Information d'identification | Où la trouver |
|---|---|
| **Clé API** | [app.galileo.ai](https://app.galileo.ai) → **Paramètres** → **Clés API** |
| **Nom du projet** | Défini lorsque vous créez un projet dans Galileo. |
| **Nom du flux de logs** | Définissez-le par environnement, par exemple `dev`, `staging` ou `production`. |

:::note
Pour plus d'informations, consultez [Trouver les clés de projet](https://v2docs.galileo.ai/references/faqs/find-keys) dans la documentation Galileo.
:::

## Publics visés

| Profil | Utilisation principale |
|---|---|
| **Ingénieurs plateforme** | Créer et maintenir des pipelines de logs Datadog |
| **Ingénieurs de fiabilité des sites (SRE) et DevOps** | Normaliser les logs, réduire le bruit et configurer le routage et les alertes |
| **Ingénieurs en IA et en apprentissage automatique (ML)** | Instrumenter les services LLM et évaluer la qualité des modèles avec Galileo |
| **Ingénieurs en sécurité** | Acheminer les logs d'audit et d'authentification vers des destinations de gestion des informations et des événements de sécurité (SIEM) |
| **Développeurs** | Envoyer les logs d'application et tracer les appels aux grands modèles linguistiques sans connaissance approfondie de l'infrastructure |

## Ce que vous devez déjà savoir

Cette documentation suppose :

- Une connaissance de base de JSON
- Une aisance dans l'exécution de commandes en ligne de commande
- Une compréhension générale des logs, des événements ou des métriques
- Une connaissance des environnements cloud ou de microservices

Le guide pratique explique les requêtes POST étape par étape.

## Modèle conceptuel

Les workflows couvrent deux volets :

**Diagramme**

```mermaid
flowchart LR
    A["Application cloud"] -->|HTTP POST| B["Datadog<br/>API d'ingestion des journaux"]
    B --> C["Pipeline<br/> • Analyse<br/> • Enrichissement<br/> • Acheminement"]
    C --> D{{"Destinations<br/> • S3<br/> • ⟦3⟦<br/> • Alertes"}}

    A -->|SDK Galileo| E["Flux de journaux Galileo<br/>"]
    E --> F["Moteur d'évaluation<br/>"]
    F --> G{{"Métriques et<br/>Évaluation"}}
```

**ASCII**

```text title="ASCII diagramme"
       [Cloud App]
      /           \
|HTTP POST|   |Galileo SDK|
     v               v
 [Datadog]       [Galileo]
 [Ingest API]    [Log Stream]
     |               |
     v               v
 [Pipeline]     [Evaluation]
 (Parse, Enrich,  [Engine]
     Route)          |
     |               v
     v          [Metrics and]
[Destinations]  [Evaluation]
  (S3, SIEM,
    Alerts)
```

Datadog collecte les logs. Il enregistre les erreurs. Il achemine les alertes.

Galileo collecte les données d'IA. Il enregistre les entrées des modèles. Il enregistre les sorties des modèles. Il mesure la vitesse. Il évalue la qualité des sorties.

Ensemble, ces outils couvrent une application cloud moderne de bout en bout.
