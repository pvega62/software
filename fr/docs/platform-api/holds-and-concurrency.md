# Gestion des réservations et concurrence

> Isolation de la concurrence, réservations temporaires de 30 minutes, expiration automatique des réservations et résolution des conflits.

Blüdhaven Pets coordonne les adoptions d’animaux de compagnie à travers trois magasins physiques et un portail public en ligne. Un conseiller en magasin ainsi qu’un candidat en ligne peuvent solliciter l’adoption de l’animal en même temps. L’API assure l’application de mécanismes de verrouillage atomiques pour empêcher les réservations doubles.”

## Comment fonctionnent les retenues de 30 minutes

Lorsqu’un candidat commence un entretien ou effectue une commande en ligne, votre application cliente doit demander un blocage temporaire des données concernées.

**Diagramme**

```mermaid
flowchart LR
    Animal["Animal disponible"] --> Post["POST /adoptions/holds"]
    Post --> Hold["Retenue de 30 minutes accordée"]
    Post -->|Deuxième demande concurrente| Conflict["HTTP Conflit 409"]
```

**ASCII**

```text
[Available Animal] ──► POST /adoptions/holds ──► [30-Minute Hold Granted]
                             │
                             ▼ (Second concurrent request)
                    [HTTP 409 Conflict]
```

1. **Vérification de l’état de l’animal**. L’API confirme que l’animal est stocké à l’emplacement indiqué par `status: "AVAILABLE"` et lit les informations correspondantes à l’emplacement `true` depuis la source `health_record.spay_neuter_certified`.
2. **Création d’un verrou (Lock creation)**. L’API enregistre une entrée de type `AdoptionHold` et met le statut de l’animal à `RESERVED_HOLD`.
3. **Date d’expiration (TTL)**. Le serveur attribue une date d’expiration immuable exactement 1 800 secondes après la création de l’élément.
4. **Résolution.**
   - Si le demandeur complète les documents nécessaires et paie les frais d’adoption, le personnel soumet la demande et l’état de l’affaire passe à `CONVERTED`.
   - Si 30 minutes s’écoulent sans que l’opération ne soit terminée, un système automatisé marque l’état “en attente” (`EXPIRED`) et ramène l’animal à l’état initial (`AVAILABLE`).

## Retention d’une réservation

Envoyez une demande de type `POST` vers `/adoptions/holds`, accompagnée des identifiants de l’animal et du demandeur.

```bash title="cURL"
curl -X POST https://api.bludhavenpets.com/v1/adoptions/holds \
  -H "Authorization: Bearer <STAFF_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "animal_id": "pet_krypto_210",
    "applicant_id": "usr_9921bc",
    "notes": "In-person consultation at the Downtown adoption floor"
  }'
```

### Réponse réussie

`201 Created`

```json title="Réponse"
{
  "id": "hld_77a28f",
  "animal_id": "pet_krypto_210",
  "applicant_id": "usr_9921bc",
  "branch_id": "loc_harbor_04",
  "status": "ACTIVE",
  "created_at": "2026-11-17T07:45:00Z",
  "expires_at": "2026-11-17T08:15:00Z",
  "seconds_remaining": 1782
}
```

## Gestion des collisions de conflit 409

Lorsqu’un autre membre du personnel ou un candidat en ligne réserve un animal en premier, le point de terminaison retourne la valeur HTTP `409 Conflict` conformément à la norme RFC 9457 `ProblemDetails`.

```json title="Réponse au conflit 409"
{
  "type": "https://api.bludhavenpets.com/errors/adoption-hold-conflict",
  "title": "Adoption Hold Conflict",
  "status": 409,
  "detail": "Animal pet_krypto_210 is currently reserved under active hold hld_77a28f expiring at 2026-11-17T08:15:00Z.",
  "instance": "/adoptions/holds"
}
```

## Libérer une réservation prématurément

Le conseiller déverrouille l’animal dès que l’entretien échoue ou que le candidat quitte les lieux. Dans le cas contraire, l’animal reste invisible pour les autres adoptants pendant le reste de la demi-heure.

```bash title="cURL"
curl -X DELETE https://api.bludhavenpets.com/v1/adoptions/holds/hld_77a28f \
  -H "Authorization: Bearer <STAFF_TOKEN>"
```

La confirmation de la libération est effectuée par `204 No Content`, et l’animal retourne immédiatement à `AVAILABLE`. Une demande qui avait déjà été transformée en application est renvoyée à `409`, car une libération ne peut pas annuler une demande déjà soumise.

### Processus de récupération recommandé pour le client

1. Analysez le message contenue dans `detail` ou examinez le profil de l’animal cible.
2. Vérifiez la valeur de `expires_at` pour le service d’attente actif.
3. Si le client souhaite attendre, invitez-le à rejoindre une file d’attente de notifications qui l’avertira lorsque la période d’attente en cours expirera sans que la conversion n’ait eu lieu.
4. Proposez des animaux de compagnie alternatifs correspondant à la même espèce et au même profil de tempérament.
