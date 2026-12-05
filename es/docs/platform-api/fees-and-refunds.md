# Tasas de adopción, depósitos y reembolsos

> Cómo calcula Blüdhaven Pets las tasas de acogida, los depósitos de reserva y los plazos para obtener reembolsos.

Una solicitud de adopción en Blüdhaven Pets incluye cuatro categorías de costos. Cada categoría sigue sus propias reglas de reembolso. Los empleados de la tienda y las integraciones de pago deben aplicar la regla correcta a cada categoría; de lo contrario, el reembolso no se podrá realizar al final del mes.

## Líneas de costo de la aplicación

| Ítem | Campo | Cantidad | Reembolsable |
|---|---|---|---|
| Tarifa de colocación | `placement_fee_cents` | 15000 | Sí, dentro del plazo de elegibilidad |
| Depósito de reserva | `reservation_deposit_cents` | 5000 | No |
| Licencia municipal | `license_fee_cents` | 2500 | No; transferido al Departamento de Control de Animales. |
| Suministros para el comercio minorista | `supplies_subtotal_cents` | Varía | Sí, solo productos sin abrir |

La plataforma cobra una tarifa de colocación una vez por adopción. Un hogar que adopta dos animales paga dos tarifas de colocación, ya que cada animal incurre en costos propios de admisión, vacunación y colocación del microchip.

## Depósitos de reserva

Un depósito de reserva de $50 convierte una retención del animal durante 30 minutos en una recogida programada. El depósito no es reembolsable en ningún caso. Sirve para cubrir los costos de retener al animal y desalienta las reservas especulativas que impiden que otros adoptantes puedan adoptar.

El depósito se transfiere a la nueva solicitud de adopción. Si el adoptante elige otro animal dentro de los 14 días, la plataforma aplica el depósito inicial a la nueva solicitud. Se cancela la retención anterior con el comando `DELETE /adoptions/holds/{holdId}` y, para la nueva adopción, se debe llamar al número `POST /adoptions/holds` indicando el ID de la solicitud original en `notes`. Un asesor de adopciones acredita el depósito durante el proceso de revisión.

:::warning[Pérdida del depósito]

El adoptante que no acude a la recogida programada pierde el depósito después de un plazo de gracia de 24 horas. El animal es devuelto a `AVAILABLE` y la solicitud pasa a la fase siguiente (`CANCELLED_NO_SHOW`).

:::

## Tarifas de licencia municipales

La Ciudad de Blüdhaven cobra una tarifa de licencia de $25. Blüdhaven Pets recibe esta tarifa en nombre de la ciudad y la envía mensualmente. El dinero no se devuelve al adoptante a través de la API. En caso de cancelación de la adopción, la plataforma anula el registro de licencia ante el Departamento de Control de Animales y realiza el reembolso a través del gobierno municipal, no del procesador de pagos

El Ayuntamiento de Blüdhaven cobra la tasa de licencia de 25 dólares. Blüdhaven Pets se encarga de recaudar la tasa en nombre del ayuntamiento y la ingresa mensualmente. La tasa nunca se devuelve al adoptante a través de la API. Cuando se cancela una adopción, la plataforma anula el registro de la licencia en el Servicio de Control de Animales y emite un abono a través del ayuntamiento, no a través del procesador de pagos.

Se debe tener en cuenta esta distinción en los informes: la línea relativa a la licencia aparece en el total de la aplicación, pero no se incluye en los ingresos reembolsables.

## Períodos de elegibilidad para reembolsos

La plataforma mide el período de tiempo desde el punto indicado por `submitted_at` en la aplicación, y no desde la fecha de inicio del servicio.

| Ventana | Estado de la aplicación | Reembolso emitido |
|---|---|---|
| Entre 0 y 48 horas después de `submitted_at` | Antes de la recogida | Tarifa de colocación más suministros al por menor sin abrir |
| De 48 horas a 7 días después de `submitted_at` | Antes de la recogida | El 50 por ciento de la tarifa de colocación más los suministros al por menor que no se hayan abierto. |
| Después de la recogida, en cualquier momento | Cualquier estado | La reserva se vuelve no reembolsable. Procese una cancelación en su lugar. |
| Descalificación médica | Cualquier estado | Se aplica la tarifa completa de colocación, incluido el depósito |

### Anulación de la descalificación médica

Cuando un veterinario detecta una afección que supone la descalificación después de la asignación y antes de la recogida, la plataforma anula todas las reglas de plazo. La API devuelve el importe total de la solicitud, incluido el depósito, y traslada al animal a `MEDICAL_QUARANTINE`.

Activa esta ruta utilizando los elementos `POST /refunds` y `reason: MEDICAL_DISQUALIFICATION`. La solicitud requiere un documento oficial que acredite la aptitud del adoptante (`veterinary_record_id`).

## Razones para el reembolso

`reason` acepta cuatro valores. La tabla de ventanas determina cuál de ellos se aplica.

| `reason` | Usar cuando “| Returns”. |
|---|---|---|
| `CANCELLATION_INSIDE_48H` | El adoptante cancela dentro de 48 horas y antes de la recogida | La tarifa de colocación más los suministros que no se han utilizado. |
| `CANCELLATION_AFTER_48H` | El adoptante cancela la adopción después de 48 horas y antes de la recogida del animal | Se aplica el 50 por ciento de la tarifa de colocación, más los suministros que no se han utilizado. |
| `RETAIL_SUPPLIES_ONLY` | Solo la línea sobre los suministros se muestra | Suministros sin abrir |
| `MEDICAL_DISQUALIFICATION` | Un veterinario detecta una condición que descalifica al animal antes de su recogida | El importe total, incluido el depósito. Se necesita `veterinary_record_id` |

## Emisión de un reembolso

```bash title="Emitir un reembolso parcial de la tarifa de colocación"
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

La respuesta confirma la separación entre la tarifa de ubicación y los costos de suministros.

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

## Tiempo de reembolso

Los reembolsos por tarjeta se realizan en tres a cinco días hábiles; los créditos en la tienda se abonan de inmediato. Para realizar un reembolso, se necesita que el asesor apruebe la solicitud (`POST /refunds`) y que se cumpla el alcance especificado en `admin:adoptions`).

La marca de tiempo `settles_at` refleja la estimación del procesador. Consulte la información de `status` en lugar de hacer conjeturas basadas en el tiempo transcurrido, y espere la respuesta del webhook `refund.settled` antes de cerrar la aplicación.

## Idempotencia

Las solicitudes de reembolso deben incluir el elemento `Idempotency-Key`. Una solicitud reintentada con el mismo código de reembolso devolverá el objeto de reembolso original, manteniendo el estado `200`; no se emitirá un segundo reembolso. Los códigos de reembolso expiran después de 24 horas.

Envíe una nueva clave únicamente cuando cambie la cantidad, el motivo o la solicitud. Reutilizar una clave con un contenido diferente devolverá el mensaje `422 idempotency_key_reuse`.

## Guías relacionadas

- [Cumplimiento y licencias](https://pvega62.github.io/software/es/docs/platform-api/compliance-and-licensing.md): Lea el completo calendario de tarifas municipales y las reglas de emisión de licencias.
- [Adopción de mecanismos de concurrencia y bloqueo de reservas](https://pvega62.github.io/software/es/docs/platform-api/holds-and-concurrency.md): Aprenda cómo los depósitos interactúan con los sistemas de bloqueo de reservas que duran 30 minutos.
- [Modelo de dominio](https://pvega62.github.io/software/es/docs/platform-api/domain-model.md): Revisa las entidades de la aplicación y de adopción sobre las que depende esta lógica de tarifas.
