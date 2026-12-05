# Conformité vétérinaire et licences municipales

> Suivi par micro-puce conformément aux normes ISO, politiques de quarantaine pour la rage, frais de licence pour les animaux de compagnie, et vérification des stérilisations.

La plateforme Blüdhaven Pets applique les codes de santé animale de l’État ainsi que les ordonnances municipales concernant les animaux de compagnie. Les intégrateurs et les employés des magasins doivent respecter toutes les exigences légales avant de finaliser l’adoption d’un animal.

## Suivi par micro-puce obligatoire par la loi

L’article 14-802 du code municipal de Blüdhaven exige que chaque animal libéré par un refuge ou un magasin soit équipé d’une micro-puce conforme aux normes ISO 11784 et 11785.

| Règle | Exigence |
|---|---|
| Format | Exactement 15 chiffres numériques, sans formatage particulier. |
| Validation | Les trois premiers chiffres doivent correspondre à un code de pays reconnu par la norme ISO 3166 ou à un préfixe de fabricant attribué par ICAR. |
| Transfert | Lorsqu’un animal se déplace vers `ADOPTED`, la plateforme envoie des notifications (webhooks) de régistration à la base de données nationale de récupération d’animaux de compagnie. |

```json title="Charge utile d'enregistrement de Microchip"
{
  "microchip_id": "985141002348123",
  "implant_date": "2026-10-15",
  "implant_site": "subcutaneous_dorsal_scapular"
}
```

## Observation et quarantaine obligatoires pour la rage

Chaque animal qui arrive par abandon volontaire, recueil d’animaux errants ou signalement d’incident commence par une évaluation clinique.

1. **Observation à l’arrivée** : Les animaux sans dossier vétérinaire documenté passent 14 jours sous observation dans `VET_CLEARANCE`.
2. **Placement en quarantaine** : Les animaux soupçonnés de transmettre la rage ou ayant été mordus sont immédiatement placés en `MEDICAL_QUARANTINE`. Les clients ne peuvent pas retarder le processus de quarantaine.
3. **Certification vétérinaire** : Seul un professionnel licencié et titulaire d’une régistration valide (format `DVM-XXXXX`) peut soumettre un rapport de décharge de l’animal.

## Tarifs de licence pour les animaux de compagnie

Guides et références associés :

| Article | Prix | Ce qu’il couvre |
|---|---|---|
| Placement en adoption | 150,00 $ | Vaccination à l’arrivée, implantation de puce électronique et soins nutritionnels. |
| Licence pour animaux de compagnie municipaux | 25,00 $ | Licence annuelle délivrée par la Division de contrôle des animaux de la ville de Blüdhaven. |
| Dépôt de réservation | 50,00 $ | Non remboursable. Garantit la place d'un animal pour le ramassage prévu. |

## Guides et références associés

- [Modèle de domaine de Blüdhaven](https://pvega62.github.io/software/fr/docs/platform-api/domain-model.md) : révision complète des relations entre entités et des étapes de la machine d’état.
- [Les contrôles d’adoption et la concurrence](https://pvega62.github.io/software/fr/docs/platform-api/holds-and-concurrency.md) : découvrez comment les contrôles effectués toutes les 30 minutes empêchent les conflits de réservations simultanées.
-  Référence de l’API interactive – Testez des requêtes en temps réel conformément au contrat OpenAPI 3.1 dans Scalar.
