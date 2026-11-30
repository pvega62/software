# Modèle de domaine de Blüdhaven Pets

> Relations entre les entités principales, suivi par micro-puce obligatoire, quarantaine vétérinaire et cycles de vie liés aux états des animaux chez Blüdhaven Pets.

La plateforme Blüdhaven Pets coordonne l’accueil des animaux de compagnie, la délivrance des licences municipales obligatoires, les vérifications de santé vétérinaire ainsi que l’inventaire en magasin, via trois succursales physiques et un catalogue d’adoption en ligne.

:::note[Vue d’ensemble de l’architecture]

Ce document décrit la logique commerciale, les machines d’état et les invariants réglementaires sous-jacents au contrat Blüdhaven Pets OpenAPI 3.1.

:::

## Entités principales

**Diagram**

```mermaid
flowchart TD
    Branch["Retail Branch"] --> Animal["Animal"]
    Animal <--> Health["Health Record"]
    Animal <--> Hold["Adoption Hold"]
    Animal --> Inventory["Inventory"]
    Hold --> Applicant["Applicant"]
```

**ASCII**

```text
                      +-------------------+
                      |   Retail Branch   |
                      +-------------------+
                                |
                                v
+------------------+     +-------------------+     +--------------------+
|  Health Record   |<--->|       Animal      |<--->|   Adoption Hold    |
+------------------+     +-------------------+     +--------------------+
                                |                            |
                                v                            v
                         +-------------------+     +--------------------+
                         |     Inventory     |     |     Applicant      |
                         +-------------------+     +--------------------+
```

### Succursale

Trois installations servent Blüdhaven ; leurs identifiants sont définis dans l’枚举 `BranchId`. Chaque enregistrement d’accueil, chaque demande d’adoption et chaque commande de fourniture correspond à l’un de ces identifiants.

| Champs | Types | Contraintes | Description |
|---|---|---|---|
| `id` | string | `BranchId` enum | `loc_harbor_04`, `loc_downtown_01`, or `loc_westend_08`. |
| `name` | chaîne_de_caractères | – | Nom commercial de l’installation |
| `kind` | string | Enum | `intake`, `retail`, or `transitional`. |
| `city` | Chaîne de caractères | - | Municipalité desservie par l’établissement. |
| `address` | Chaîne de caractères | - | Adresse de rue pour les visites des clients. |
| `phone` | Chaîne de caractères | `+1` Code pays | Numéro de la réception. |
| `services` | Tableau de chaînes de caractères | Texte libre | Services réservables, tels que `spay-neuter`. |

### Animal

L’entité centrale qui suit l’animal de compagnie d’un individu tout au long des procédures municipales d’enregistrement, des soins vétérinaires et de l’adoption.

| Champs | Types | Contraintes | Description |
|---|---|---|---|
| `id` | Chaîne de caractères | Préfixe `pet_` | Identifiant unique de la plateforme. |
| `name` | Chaîne de caractères | Jusqu’à 60 caractères | Nom attribué à l’animal. |
| `species` | Chaîne de caractères | Énumération | Les valeurs autorisées sont `dog`, `cat`, `rabbit`, `bird` ou `small_mammal`. |
| `breed` | Chaîne de caractères | Jusqu’à 100 caractères | Race principale reconnue ou lignée mixte. |
| `age_months` | Entier | 0 ou supérieur | Âge en mois entiers au moment de l’accueil. |
| `sex` | Chaîne de caractères | Type d’élément défini par une énumération | `male` ou `female`. |
| `weight_kg` | Chiffre | Valeur flottante | Poids corporel en kilogrammes lors du dernier examen. |
| `microchip_id` | Chaîne de caractères | Composé d’exactement 15 chiffres | Identifiant de micro-puce conforme aux normes ISO 11784 et ISO 11785. |
| `status` | Chaîne de caractères | Enum | Étape de la machine d'état. |
| `intake_branch_id` | string | `BranchId` enum | L’établissement d’origine se trouve parmi les trois mentionnés dans [Branch](#succursale). |
| `intake_date` | Chaîne de caractères (date) | Format ISO 8601 | Moment officiel de la soumission ou de l’adoption de l’animal. |
| `adoption_fee_cents` | Entier | Centimes | Taxe de placement. La branche Harbor facture 15 000 centimes pour un chien. |
| `temperament_tags` | Un tableau de chaînes de caractères | Texte libre | Détermine les critères utilisés par les filtres d’adoption, tels que `good-with-cats`. |
| `health_record` | Objet | `AnimalHealthRecord` | Enregistrement clinique imbriqué pour l’animal. |
| `photo_urls` | Tableau d’URLs | Adresses web absolues | Images provenant du serveur de médias. |

### Enregistrement de santé

Stocke les évaluations cliniques, les registres de vaccination réglementaires et les étapes obligatoires de quarantaine.

| Champs | Types | Contraintes | Description |
|---|---|---|---|
| `rabies_tag_number` | Chaîne de caractères | Format `RB-YYYY-XXXX` | Code obligatoire du certificat municipal relatif aux vaccins contre la rage. |
| `rabies_expiration_date` | Chaîne de caractères (date) | ISO 8601, obligatoire | Date d’expiration du certificat contre la rage ; une date expirée empêche le blocage de l’animal. |
| `spay_neuter_certified` | Booleen | Obligatoire | Prérequis légal pour la finalisation de l’adoption conformément au code municipal. |
| `quarantine_release_date` | Chaîne de caractères | Nulle | Observation obligatoire de 14 jours pour les cas de morsure ou d’introduction de l’animal. |
| `veterinarian_license` | Chaîne de caractères | Format `DVM-XXXXX` | Numéro de licence du vétérinaire qui a délivré le certificat. |
| `last_exam_date` | Chaîne de caractères (date) | ISO 8601 | Date de l’examen clinique le plus récent. |

### Blocage de l’adoption

Mécanisme de réservation exclusif permettant de bloquer l’animal pendant les entretiens en personne et la vérification des antécédents.

| Champs | Types | Contraintes | Description |
|---|---|---|---|
| `id` | Chaîne de caractères | Préfixe `hld_` | Identifiant unique de l’enregistrement de blocage. |
| `animal_id` | Chaîne de caractères | Clé étrangère | Référence à l’animal concerné. |
| `applicant_id` | Chaîne de caractères | Préfixe `usr_` | Les références doivent être vérifiées avant d’adopter le profil de l’animal. |
| `branch_id` | Chaîne de caractères | Clé étrangère | Branche où l’interview a lieu. |
| `expires_at` | Chaîne de caractères représentant une date et une heure | Format ISO 8601 | Date d’expiration obligatoire toutes les 30 minutes depuis la création. |
| `seconds_remaining` | Entier | Calculé automatiquement | Le décompte du temps restant est affiché pour que le client n’ait pas besoin de décoder les dates-heure. |
| `status` | Chaîne de caractères | Énumération | L’état de l’animal peut être `ACTIVE`, `EXPIRED`, `RELEASED` ou `CONVERTED`. |

---

## Cycle de vie de l’animal

Chaque animal suit strictement un ensemble d’états prédéfinis. Un état non enregistré ou non certifié ramène l’animal à l’état initial (`422 Unprocessable Content`).

**Diagram**

```mermaid
flowchart TD
    Intake["INTAKE"] --> Vet["VET_CLEARANCE"]
    Vet -->|Passes exam and rabies log| Available["AVAILABLE"]
    Vet -->|Fails quarantine or illness| Quarantine["MEDICAL_QUARANTINE"]
    Quarantine -->|Cured and certified| Available
    Available --> Reserved["RESERVED_HOLD"]
    Reserved -->|Adoption fee paid and license filed| Adopted["ADOPTED"]
    Reserved -->|30-min TTL expires or cancelled| Available
```

**ASCII**

```text
[INTAKE]
   │
   ▼
[VET_CLEARANCE] ──(Fails quarantine / illness)──► [MEDICAL_QUARANTINE]
   │                                                     │
   │ (Passes exam & rabies log)                          │ (Cured & certified)
   ▼                                                     │
[AVAILABLE] ◄────────────────────────────────────────────┘
   │
   ▼
[RESERVED_HOLD] ──(30-min TTL expires / cancelled)──► [AVAILABLE]
   │
   │ (Adoption fee paid & license filed)
   ▼
[ADOPTED]
```

### États du cycle de vie

- `INTAKE` : L’animal est admis par l’aide d’un refuge municipal ou après avoir été sauvé dans la rue ; sa visibilité dans le catalogue est désactivée.
- `VET_CLEARANCE` : L’animal passe un examen clinique et se fait implanter une puce électronique conformément à la réglementation.
- `MEDICAL_QUARANTINE` : L’animal est isolé en raison de problèmes infectieux ou d’une morsure ; les clients ne peuvent ni consulter ni accéder à son dossier.
- `AVAILABLE` : L’animal a été examiné par un vétérinaire agréé et a reçu le certificat `spay_neuter_certified: true`. Il est présenté dans le catalogue en ligne ainsi que sur les rayons de vente en magasin.
- `RESERVED_HOLD` : Verrou de réservation exclusif d’une durée de 30 minutes créé par le personnel du magasin ou l’application client. Il empêche la double réservation.
- `ADOPTED` : L’adoption est finalisée après le paiement de la taxe de licence pour animaux de compagnie et le transfert des données du registre des puces électroniques.

---

## Règles de concurrence et délais de réserve de 30 minutes

Pour éviter les conditions de concurrence lorsqu’un client en magasin et un candidat en ligne tentent de réserver le même animal au même moment :

1. La fonction **Atomic hold placement** vérifie que l’animal cible stocke la valeur `status: "AVAILABLE"` avant d’écrire l’enregistrement de verrouillage contenant la valeur `POST /adoptions/holds`.
2. **Réponse aux conflits** : La fonction **Conflict Response** utilise la norme RFC 9457 `ProblemDetails` pour gérer les cas où un animal est déjà soumis à une mesure de rétention (hold). Dans ces cas, elle renvoie automatiquement le `409 Conflict` HTTP correspondant.
3. **Expiration automatique** : L’animal est ramené à l’état `AVAILABLE` lorsque le demandeur ne effectue pas le paiement dans les 1 800 secondes. Un webhook de type `adoption.hold.expired` est alors envoyé aux partenaires concernés.

---

## Conformité réglementaire et municipale

Les ordonnances municipales relatives aux animaux de Blüdhaven imposent trois contraintes immuables :

1. Les restrictions en vigueur empêchent les animaux d’accéder aux états `AVAILABLE` ou `ADOPTED` sans une vérification complète de la condition `spay_neuter_certified: true`.
2. Le **format de puce électronique obligatoire** exige que `microchip_id` respecte les normes ISO et comporte exactement 15 chiffres numériques.
3. La **validation de l’étiquette de rage** exige que les chiens et les chats âgés de plus de 12 semaines enregistrent une étiquette valide (`rabies_tag_number`) avant de quitter un lieu (`VET_CLEARANCE`).
