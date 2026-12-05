# Flux d'événements et pipelines d'observabilité

> Présentation conceptuelle des flux d'événements, de l'architecture des pipelines d'observabilité et de la place de Datadog et Galileo dans une pile de télémétrie moderne.

Les systèmes modernes émettent beaucoup de télémétrie. Les logs, les métriques, les traces, les événements de sécurité et les interactions avec les grands modèles linguistiques (LLM) arrivent tous en même temps. Ce document explique comment les **pipelines d'observabilité** collectent, transforment, acheminent et évaluent ces données en temps réel. Il montre aussi où se placent **Datadog** et **Galileo**.

## Pourquoi les pipelines d'observabilité sont importants

La télémétrie brute coûte cher, et elle arrive bruyante et mal structurée. Les pipelines d'observabilité s'intercalent entre vos applications et vos outils de supervision pour corriger cela :

- **Réduire les coûts** en filtrant ou en échantillonnant les logs volumineux avant qu'ils atteignent un stockage coûteux ou des outils de gestion des informations et des événements de sécurité (SIEM).
- **Améliorer la qualité des données** grâce à l'analyse syntaxique, à la normalisation et à l'enrichissement des métadonnées.
- **Protéger la confidentialité** en masquant ou en supprimant les informations personnelles identifiables (PII) dès l'entrée du pipeline.
- **Mesurer la qualité** en capturant et en évaluant les interactions LLM aux côtés de la télémétrie opérationnelle.

Les équipes d'ingénierie, d'ingénierie de fiabilité des sites (SRE) et d'IA ont toutes besoin de données rapides qui désignent une correction précise.

## Télémétrie opérationnelle et télémétrie des modèles

Une pile qui mêle services cloud classiques et fonctionnalités basées sur des LLM porte deux couches de télémétrie distinctes. Chaque couche demande ses propres outils.

### Télémétrie opérationnelle avec Datadog

**Datadog** gère la couche infrastructure et applications. Il collecte les logs et les métriques, puis achemine les événements dans des pipelines vers les alertes et les archives. Vous pouvez envoyer un log d'erreur `payment-gateway` et appliquer un Grok Parser pour extraire `transaction_id`. Ensuite, acheminez les événements `status:error` vers une alerte Slack ou une archive S3.

Datadog fournit **Log Management** pour l'ingestion et le traitement des pipelines. **Observability Pipelines** achemine la télémétrie à grande échelle depuis un worker installé dans votre infrastructure. **Log Explorer** ajoute la recherche en temps réel et Live Tail.

### Télémétrie des modèles avec Galileo

**Galileo** gère la couche LLM. Il trace chaque appel de modèle et enregistre les entrées, les sorties et la latence de chaque span. Il note ensuite chaque réponse avec des métriques d'évaluation. Vous voyez si votre fonction LLM `payment-query` renvoie des réponses exactes, fondées et concises, et si un déploiement change ce résultat.

Galileo cible les applications d'IA. Il associe évaluation et observabilité, et ses SDK Python et TypeScript s'intègrent aux principaux fournisseurs de LLM.

Ces couches fonctionnent ensemble. Datadog signale *qu'*un incident a eu lieu. Galileo révèle *pourquoi* la qualité du modèle a baissé.

## Architecture générale du pipeline

**Diagramme**

```mermaid
flowchart TD
    A["Sources d'événements<br/>• Applications cloud<br/>• Conteneurs<br/>• Services LLM"] --> B["Couche d'ingestion"]
    B --> B1["API d'ingestion de logs Datadog<br/>"]
    B --> B2["SDK Galileo"]
    B1 --> C["Couche de traitement<br/>• Analyse<br/>• Enrichissement<br/>• Masquage"]
    C --> D["Moteur d'acheminement<br/>• Filtres<br/>• Échantillonnage<br/>• Règles"]
    D --> E{{"Destinations opérationnelles"}}
    E --> E1["Archivage S3"]
    E --> E2["SIEM"]
    E --> E3["Alertes et tableaux de bord"]
    B2 --> F["Flux de logs Galileo<br/>• Traçages<br/>• Intervalle<br/>• Sessions"]
    F --> G{{"Évaluation de l'IA"}}
    G --> G1["Métriques et notation"]
    G --> G2["Expériences"]
```

**ASCII**

```text title="ASCII diagramme"
                [Event Sources]
    (Cloud Apps, Containers, LLM Services)
                       |
                       v
               [Ingestion Layer]
             /                       \
             v                       v
      [Datadog API]            [Galileo SDK]
             |                       |
             v                       v
       [Processing]            [Log Stream]
             |                       |
             v                       v
  (Parse, Enrich, Mask)      (Traces & Spans)
             |                       |
             v                       v
     [Routing Engine]         [AI Evaluation]
             |                       |
             v                       v
     (Filters, Rules)         (Luna scorers)
             |                       |
             v                       v
[Operational Destinations]     [Experiments]
             |                       |
             v                       v
    (S3, SIEM, Alerts)      [Metrics & Scoring]
```

## Concepts des flux d'événements

Un **flux d'événements** livre les données de télémétrie dans l'ordre chronologique et sans interruption. Dans une pile d'application moderne, les flux d'événements arrivent de nombreuses sources à la fois :

- Les logs d'application, comme les événements d'erreur de `payment-gateway`
- Les métriques d'infrastructure, comme la charge processeur, la mémoire et la latence
- Les spans de traçage distribué des outils de surveillance des performances applicatives (APM)
- Les logs d'audit de sécurité et d'authentification
- Les enregistrements d'appels LLM, qui couvrent les invites, les complétions, la latence et le nombre de jetons
- Les événements de conteneurs et de Kubernetes
- La télémétrie des appareils IoT

L'**enregistrement d'appel LLM** a rejoint cette liste le plus récemment. À mesure que les applications ajoutent des fonctions d'IA, capturer et évaluer ces interactions compte autant que capturer les logs d'application classiques.

## Composants principaux du pipeline

### 1. Couche d'ingestion

La télémétrie brute entre dans le système au niveau de la couche d'ingestion.

Pour les données opérationnelles, vous envoyez des charges utiles JSON à l'**API d'ingestion de logs Datadog**. Pointez la requête vers `https://http-intake.logs.{dd_site}/api/v2/logs` et authentifiez-vous avec un en-tête `DD-API-KEY`. Remplacez `{dd_site}` par l'hôte de votre région, comme `datadoghq.com` ou `datadoghq.eu`.

Datadog renvoie `400 Bad Request` pour un JSON mal formé.

Pour les données LLM, vous encapsulez les fonctions avec le décorateur `@log` ou une instance `GalileoLogger`. Le **SDK Galileo** capture alors les traces pour vous.

Le SDK Galileo lit sa clé dans la variable d'environnement `GALILEO_API_KEY` et déduit le projet et le flux de logs cibles de `GALILEO_PROJECT` et `GALILEO_LOG_STREAM`.

### 2. Couche de traitement

Une fois les données entrées dans le pipeline Datadog, des processeurs les transforment avant le routage :

- **Sensitive Data Scanner** : obscurcit les PII avant le stockage en aval. Il détecte des motifs comme les adresses e-mail et les numéros de carte bancaire.
- **Grok Parser** : extrait des champs structurés à partir de chaînes de logs brutes.
- **Remapper** : remappe les attributs imbriqués, comme `meta.customer_id`, vers des
  attributs de premier niveau pour simplifier le filtrage et les facettes.
- **Lookup Processor** : enrichit les logs avec des données de référence externes, comme la
  correspondance entre les noms de `service` et les balises `team_owner`.

Dans Galileo, vous configurez des **métriques** sur chaque flux de logs. Les évaluateurs Luna SLM notent chaque réponse journalisée sur l'exactitude, le respect du contexte et le ton.

### 3. Couche de routage

La couche de routage détermine la destination des événements traités. Les règles de routage suivent le contenu, les besoins métier ou les exigences de conformité. Dans Datadog, vous configurez le routage via les **pipelines de logs** et les **index** :

- Acheminez les logs `status:error` vers une alerte d'astreinte et une archive S3 en même temps.
- Appliquez une règle d'échantillonnage pour réduire le volume de logs `status:info` qui atteignent votre index.
- Transférez les événements liés à la sécurité vers une intégration SIEM.
- Utilisez la fonctionnalité **Log Forwarding** pour envoyer des sous-ensembles de logs précis vers des
  points de terminaison HTTP externes.

Dans Galileo, vous acheminez la télémétrie en regroupant les enregistrements par projet et par flux de logs. Cette structure vous permet d'évaluer et de comparer les traces `dev`, `staging` et `production`.

### 4. Couche de destination

Les pipelines d'observabilité livrent les événements traités à des destinations en aval, chacune spécialisée dans une tâche :

| Type de destination | Exemples |
|---|---|
| Stockage d'objets | Amazon S3, Google Cloud Storage (GCS), Azure Blob Storage |
| SIEM | Splunk, Chronicle, QRadar |
| Recherche et analyse | Elastic, OpenSearch, Snowflake |
| Supervision et alertes | Datadog Log Explorer, tableaux de bord, moniteurs |
| Évaluation IA | Flux de logs Galileo, résultats d'expériences |

Un routage plus précis réduit les coûts et le temps de requête. Les logs bruts poussés dans un SIEM consomment une large part du budget d'observabilité.

## Cas d'utilisation courants

### Télémétrie opérationnelle avec Datadog
- **Alertes d'erreur** : acheminez en temps réel les logs `status:error` de `payment-gateway` vers PagerDuty ou Slack.
- **Réduction des coûts** : appliquez une règle d'échantillonnage de 10 % aux logs `status:info` avant l'indexation.
- **Analyse de sécurité** : transférez les échecs d'authentification et les logs d'audit vers un SIEM.
- **Normalisation des données** : utilisez un Grok Parser pour standardiser les formats de logs entre des services écrits dans différents langages.

### Signaux de qualité avec Galileo
- **Traçage LLM** : capturez chaque invite et chaque complétion de vos fonctions d'IA, regroupées par session et par trace.
- **Évaluation des réponses** : appliquez les évaluateurs Luna pour noter la sortie du modèle sur l'exactitude et le respect du contexte.
- **Expérimentation d'invites** : lancez des tests A/B sur les modifications d'invite dans Galileo Experiments avant de déployer vers votre flux de logs `production`.
- **Comparaison entre environnements** : comparez le comportement du modèle en `staging` et en `production` avec les mêmes critères.

## Principes de conception des pipelines

- Les applications modernes produisent deux flux de télémétrie. L'un porte les logs opérationnels, l'autre les enregistrements d'interactions LLM.
- Datadog gère l'ingestion, le traitement et le routage opérationnels avec un
  modèle à base de pipelines conçu pour les données d'infrastructure à haut débit.
- Galileo gère la télémétrie IA grâce à un traçage instrumenté par SDK et à une évaluation par métriques pour les fonctions basées sur des LLM.
- Le traitement nettoie et enrichit les données. Le routage envoie chaque enregistrement à la destination qui en a besoin.
- Un pipeline bien conçu réduit les coûts et garde les données fiables. Il présente les signaux de qualité de l'infrastructure et de l'IA à côté des signaux de qualité des modèles, dans une seule stratégie d'observabilité.

## Prochaines étapes

- [Flux d’événements et pipelines d’observabilité](https://pvega62.github.io/software/fr/docs/data-pipelines/api-ingest-stream.md)
- [Acheminer les logs des applications cloud](https://pvega62.github.io/software/fr/docs/data-pipelines/route-cloud-app-logs-guide.md)
- [Notions de base sur l'instrumentation Galileo](https://docs.galileo.ai/sdk-api/logging/logging-basics)
- [Gestion des logs Datadog](https://docs.datadoghq.com/logs/)
