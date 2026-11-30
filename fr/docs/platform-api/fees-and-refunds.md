# Frais d’adoption, acomptes et remboursements

> Comment Blüdhaven Pets calcule les frais de placement, les acomptes de réservation ainsi que les conditions de remboursement.

Une demande d’adoption sur Blüdhaven Pets comporte quatre postes de frais. Chaque poste suit ses propres règles de remboursement. Les intégrations avec les magasins et les systèmes de paiement doivent appliquer la bonne règle au bon poste ; sinon, le règlement mensuel ne pourra pas être effectué correctement.

## Postes de frais de l’application

| Article | Champs | Montant | Remboursable ? |
|---|---|---|---|
| Taxe de placement | `placement_fee_cents` | 15000 | Oui, pendant la période de qualification |
| Dépôt de réservation | `reservation_deposit_cents` | 5000 | Non |
| Licence municipale | `license_fee_cents` | 2500 | Non, transférée au service de contrôle des animaux |
| fournitures pour le commerce de détail | `supplies_subtotal_cents` | Prix variable | Oui, uniquement non ouvertes |

La plateforme facture une taxe de placement une seule fois par adoption. Un ménage qui adopte deux animaux doit payer deux taxes de placement, car chaque animal entraîne des frais distincts pour son accueil, ses vaccinations et sa puce électronique.

## Dépôts de réservation

Un acompte de réservation de 50 $ transforme une réserve de 30 minutes en une collecte programmée. L’acompte est non remboursable dans tous les cas. Il couvre le coût de la rétention d’un animal spécifique et dissuade les réservations spéculatives qui privent d’autres adoptants de l’animal souhaité.

L’acompte est transférable. Si l’adoptant choisit un autre animal dans les 14 jours, la plateforme applique l’acompte initial à la nouvelle demande. Annulez la réserve précédente en utilisant `DELETE /adoptions/holds/{holdId}`, puis appelez `POST /adoptions/holds` pour l’animal nouveau et indiquez l’ID de la demande initiale en `notes`. Un conseiller crédite l’acompte lors de l’examen de la nouvelle demande.

:::warning[Perte du dépôt]

Un adoptant qui rate la collecte programmée perd son acompte après une période de grâce de 24 heures. L’animal est réintégré dans la liste des animaux disponibles (`AVAILABLE`) et la demande est réaffectée à la liste des animaux en attente d’adoption (`CANCELLED_NO_SHOW`).

:::

## Frais de licence municipaux

Prenez en compte cette distinction dans les rapports : la taxe de licence apparaît dans le total des frais de la demande, mais elle n’est pas incluse dans les revenus remboursables.

## Périodes de qualification pour le remboursement

La plateforme mesure la période de validité de la fenêtre d’action à partir de la date indiquée par `submitted_at` dans l’application, et non à partir de la date de début de l’utilisation du service.

| Fenêtre | État de l’application | Remboursement émis |
La ville de Blüdhaven perçoit les frais de licence d'un montant de 25 $. Blüdhaven Pets perçoit ces frais pour le compte de la ville et les reverse chaque mois. Ces frais ne sont jamais remboursés à l'adoptant via l'API. En cas d'annulation d'une adoption, la plateforme annule l'enregistrement de la licence auprès du service de contrôle des animaux et émet un avoir par l'intermédiaire de la municipalité, et non via le prestataire de paiement.
|---|---|---|
| Entre 0 et 48 heures après `submitted_at` | Avant la livraison | Tarif de placement plus fournitures non ouvertes. |
| De 48 heures à 7 jours après `submitted_at` | Avant la livraison | 50 % du montant de la réservation, plus les fournitures non ouvertes. |
| Après la livraison, à tout moment | Dans n’importe quel état | L’application devient non remboursable. Il conviendra de procéder à une annulation. |
| Désqualification médicale | Tout État | Toute la somme de l’adoption, y compris le dépôt. |

### Annulation de la désqualification médicale

Lorsqu’un vétérinaire découvre une condition qui entraîne la désqualification de l’animal après son placement mais avant sa récupération, la plateforme annule toutes les règles relatives aux délais. L’API retourne le montant total de l’application, y compris le dépôt, et place l’animal dans l’état `MEDICAL_QUARANTINE`.

Déclenchez cette action avec `POST /refunds` et `reason: MEDICAL_DISQUALIFICATION`. La demande nécessite un `veterinary_record_id` qui indique que le certificat est valide.

## Motifs du remboursement

La variable `reason` peut prendre quatre valeurs ; le tableau des délais détermine le motif applicable.

| Utilisation de `reason` | Cas où | Résultat retourné |
|---|---|---|
| `CANCELLATION_INSIDE_48H` | L’adoptant annule dans les 48 heures suivant la réservation et avant la récupération de l’animal | Montant de l’adoption + fournitures non utilisées. |
| `CANCELLATION_AFTER_48H` | L’adoptant annule après les 48 heures suivant la réservation et avant la récupération de l’animal | 50 % du montant de l’adoption + fournitures non utilisées. |
| `RETAIL_SUPPLIES_ONLY` | Seule la ligne concernant les fournitures est renvoyée | Fournitures non ouvertes |
| `MEDICAL_DISQUALIFICATION` | Un vétérinaire détecte une condition médicale incompatible avec l’adoption avant la récupération de l’animal | Montant total de l’adoption, y compris le dépôt ; le code `veterinary_record_id` est nécessaire pour finaliser le remboursement. |

## Procédure de remboursement

```bash title="Issue a partial placement-fee refund"
curl -X POST https://api.bludhavenpets.com/v1/refunds \
  -H "Authorization: Bearer $BLUDHAVEN_TOKEN" \
  -H "Idempotency-Key: 8f14e45f-ceea-467f-a1c2-3d4e5f607182" \
  -H "Content-Type: application/json" \
  -d '{
    "application_id": "app_2026_1188",
    "amount_cents": 10000,
    "reason": "CANCELLATION_AFTER_48H",
    "refund_retail_supplies": true
  }'
```

La réponse confirme la distinction entre la frais de réservation et les frais de fournitures.

```json title="201 Created"
{
  "id": "rfd_01HQ9B7TX4",
  "application_id": "app_2026_1188",
  "amount_cents": 10000,
  "breakdown": {
    "placement_fee_cents": 7500,
    "retail_supplies_cents": 2500
  },
  "withheld": {
    "reservation_deposit_cents": 5000,
    "license_fee_cents": 2500
  },
  "status": "PENDING",
  "settles_at": "2026-11-19T14:00:00Z"
}
```

## Durée du remboursement

Les remboursements par carte sont effectués dans un délai de trois à cinq jours ouvrés. Les avoirs en magasin sont crédités immédiatement. La requête `POST /refunds` nécessite l'autorisation `admin:adoptions` ; un conseiller doit donc approuver la demande avant que le virement ne soit effectué.

L’horodatage `settles_at` reflète l’estimation du processeur. Lisez la valeur `status` plutôt que de deviner le temps écoulé, et attendez la réponse du webhook `refund.settled` avant de fermer l’application.

## Idempotence

Les demandes de remboursement doivent inclure un champ `Idempotency-Key`. Une nouvelle tentative avec le même identifiant de demande renverra l’objet de remboursement initial dans un état `200`, au lieu d’émettre un deuxième remboursement. Les identifiants de demande expirent après 24 heures.

Ne soumettez une nouvelle clé que lorsque le montant, la raison ou l’application changent. Réutiliser une clé avec un contenu différent renverra la valeur `422 idempotency_key_reuse`.

## Guides connexes

- [Conformité et licences](https://pvega62.github.io/software/fr/docs/platform-api/compliance-and-licensing.md) – Lisez le calendrier complet des frais municipaux ainsi que les règles relatives à la délivrance des licences.
- [Adoption des mécanismes de concurrence et de gestion des réservations](https://pvega62.github.io/software/fr/docs/platform-api/holds-and-concurrency.md) : découvrez comment les dépôts interagissent avec les verrous de réservation d’une durée de 30 minutes.
- [Modèle de domaine](https://pvega62.github.io/software/fr/docs/platform-api/domain-model.md) : Examinez les entités de l’application ainsi que les mécanismes d’adoption sur lesquels cette logique tarifaire repose.
