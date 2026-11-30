# SuiClient, le guichetier de votre application

> Comment SuiClient gère la communication entre votre application et le réseau blockchain Sui.

- **Public visé.** Développeurs novices en matière de blockchain Sui.
- **Prérequis.** Connaissances de base sur les concepts de la blockchain, les portefeuilles et les transactions.
- **Objectif.** Comprendre le rôle de `SuiClient` dans l'architecture de l'application.

---

## Introduction

Votre application ne peut pas se connecter directement à la blockchain Sui. Le SDK TypeScript de Sui fournit un client pour les requêtes réseau.

Le **`SuiClient`** est l'interface principale du SDK TypeScript de Sui à cette fin.

### Analogie avec un bureau de poste

L'architecture Sui suit le même flux de requêtes qu'un bureau de poste :
- **Votre application** joue le rôle du client.
- **`SuiClient`** joue le rôle de l'employé.
- **Le point de terminaison RPC (Remote Procedure Call)** relie l'employé au bureau de poste approprié.

L'application transmet ses requêtes à l'employé. L'employé envoie les requêtes au réseau et renvoie la réponse à l'application.

**Diagram**

```mermaid
sequenceDiagram
    participant A as Votre application (Client)
    participant B as SuiClient (Guichetier)
    participant C as Nœud de réseau Sui (Système postal)
    A->>B: Demande de service
    B->>C: Traite la demande
    C-->>B: Délivre le résultat
    B-->>A: Remet l'élément
```

**ASCII**

```text
  ┌───────────────────┐  Demande de service  ┌──────────────┐  Traite la demande   ┌────────────────────┐
  │ Votre application │────────────────────► │  SuiClient   │────────────────────► │ Nœud de réseau Sui │
  │     (Client)      │◄──────────────────── │ (Guichetier) │◄──────────────────── │  (Système postal)  │
  └───────────────────┘   Remet l'élément    └──────────────┘ Délivre le résultat  └────────────────────┘
  ```

## Connexion au réseau

Un guichetier travaille dans une agence. Le client cible un réseau via un point de terminaison RPC.

Choisissez un réseau lors de la création du client :

| Réseau | Description | Cas d'utilisation |
| :--- | :--- | :--- |
| **Mainnet** | Le réseau de production en direct. Les actifs ont une valeur monétaire. | Applications de production. |
| **Testnet** | Réseau de test public. Reflète la gestion des versions du `Mainnet`. | Tests de préproduction et d'intégration. |
| **Devnet** | Réseau expérimental que les développeurs réinitialisent fréquemment. | Prototypage rapide et tests publics. |
| **Localnet** | Réseau de test local fonctionnant sur votre machine. | Développement et tests hors ligne. |

## Fonctionnalités principales

`SuiClient` prend en charge les opérations de lecture et d'écriture. Chaque type remplit un rôle différent dans la conception d'une application.

### 1. Opérations de lecture (requêtes)

Il s'agit de requêtes visant à consulter des données existantes sur le registre.

- **Coût.** Pas de frais de gaz.
- **Sécurité.** Aucune signature de portefeuille n'est requise.
- **Mécanisme.** Le client interroge la base de données locale du nœud et renvoie le résultat.
- **Exemples :**
    - `getObject()` : récupérer les métadonnées d'un jeton non fongible (NFT).
    - `getBalance()` : vérifier le solde d'un portefeuille.

### 2. Opérations d'écriture (transactions)

Il s'agit de requêtes visant à **modifier** l'état du registre.

- **Coût.** Les frais de gaz sont payés en jetons Sui. Le MIST est la plus petite unité de Sui.
- **Sécurité.** L'opération nécessite une signature cryptographique provenant du portefeuille de l'utilisateur.
- **Mécanisme.** Le client soumet la transaction signée via un nœud complet RPC. Le nœud complet transmet la transaction aux validateurs pour traitement et consensus.
- **Exemples :**
    - Transfert de pièces.
    - Création de NFT.
    - Modification de données de jeu sur la chaîne.

---

## Étapes suivantes

Maintenant que vous comprenez l'architecture, l'étape suivante consiste à effectuer une **opération de lecture**. Le guide suivant, [Comment récupérer des données d'objet](https://pvega62.github.io/software/fr/docs/typescript-tutorial/sui-data-fetcher.md), fournit un script permettant d'interroger les données en temps réel du `devnet` de Sui.
