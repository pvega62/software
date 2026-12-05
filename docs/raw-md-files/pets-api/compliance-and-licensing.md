---
id: bludhaven-compliance-licensing
title: Veterinary compliance and municipal licensing
sidebar_label: 'Compliance and licensing'
sidebar_position: 4
slug: /platform-api/compliance-and-licensing
description: 'ISO microchip tracking, rabies quarantine policies, municipal pet licensing fees, and spay/neuter verification.'
---

import { ScalarStandaloneLink } from '@site/src/components/ScalarConsole';

The Blüdhaven Pets platform enforces state animal health codes and municipal companion animal ordinances. Integrators and store associates must clear every statutory milestone before a placement completes.

## Statutory microchip tracking

Blüdhaven municipal code section 14-802 requires a full-duplex microchip in every animal a shelter or retail store releases. The chip must conform to ISO standards 11784 and 11785.

| Rule | Requirement |
|---|---|
| Format | Exactly 15 numeric digits, unformatted. |
| Validation | The first three digits must name a recognized ISO 3166 country code or an ICAR-assigned manufacturer prefix. |
| Transfer | When an animal moves to `ADOPTED`, the platform dispatches registration webhooks to the national pet recovery database. |

```json title="Microchip registration payload"
{
  "microchip_id": "985141002348123",
  "implant_date": "2026-10-15",
  "implant_site": "subcutaneous_dorsal_scapular"
}
```

## Mandatory rabies observation and quarantine

Every animal that arrives through surrender, stray pickup, or an incident report starts with a clinical evaluation:

1. **Intake observation**. Animals without documented veterinary records spend 14 days in `VET_CLEARANCE` under observation.
2. **Quarantine placement**. Animals tied to a suspected rabies transmission or a bite incident move to `MEDICAL_QUARANTINE` at once. Clients can't place holds on quarantined records.
3. **Veterinary certification**. Only a licensed practitioner with a valid state registration (format `DVM-XXXXX`) can submit a clearance record.

## Municipal pet licensing fees

Adoption applications itemize municipal registration fees alongside companion placement costs:

| Item | Cost | What it covers |
|---|---|---|
| Adoption placement | $150.00 | Intake vaccination, microchip implant, and nutritional care. |
| Municipal pet license | $25.00 | Annual license issued by the City of Blüdhaven Animal Control Division. |
| Reservation deposit | $50.00 | Non-refundable. Holds one animal for a scheduled pickup. |

## Related guides and reference

- [Blüdhaven domain model](./domain-model.md) - review complete entity relationships and state machine stages.
- [Adoption holds and concurrency](./holds-and-concurrency.md) - learn how 30-minute holds prevent concurrent booking collisions.
- <ScalarStandaloneLink>Interactive API reference</ScalarStandaloneLink> - test live requests against the OpenAPI 3.1 contract in Scalar.
