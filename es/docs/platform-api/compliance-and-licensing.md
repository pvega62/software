# Cumplimiento veterinario y licencias municipales

> Rastreo mediante microchips según las normas ISO, políticas de cuarentena para la rabia, tasas de licencia para mascotas municipales, y verificación de esterilización.

La plataforma Blüdhaven Pets aplica los códigos de salud animal estatales y las ordenanzas municipales sobre animales de compañía. Los integradores y empleados de las tiendas deben cumplir con todos los requisitos legales antes de que se complete el procedimiento de adopción de un animal.

## Rastreo mediante microchips obligatorios por ley

El artículo 14-802 del código municipal de Blüdhaven exige que cada animal liberado por un refugio o tienda minorista cuente con un microchip de tipo full-duplex. El microchip debe cumplir con las normas ISO 11784 y 11785.

| Regla | Requisito |
|---|---|
| Formato | Exactamente 15 dígitos numéricos, sin formato alguno. |
| Validación | Los tres primeros dígitos deben corresponder a un código de país reconocido por la norma ISO 3166 o a un prefijo de fabricante asignado por ICAR. |
| Transferencia | Cuando un animal se traslada a `ADOPTED`, la plataforma envía notificaciones (webhooks) de registro a la base de datos nacional de recuperación de mascotas. |

```json title="Carga útil de registro de Microchip"
{
  "microchip_id": "985141002348123",
  "implant_date": "2026-10-15",
  "implant_site": "subcutaneous_dorsal_scapular"
}
```

## Observación obligatoria y cuarentena por rabia

Cada animal que llega a través de entrega voluntaria, recogida de animales errantes o informe de algún incidente comienza con una evaluación clínica:

1. **Observación al ingreso**: Los animales sin registros veterinarios documentados pasan 14 días en `VET_CLEARANCE` bajo observación.
2. **Ubicación en cuarentena**: Los animales sospechados de transmitir la rabia o que han sido mordidos son trasladados inmediatamente a `MEDICAL_QUARANTINE`. Los clientes no pueden solicitar la retención de los registros de cuarentena.
3. **Certificación veterinaria**: Solo un profesional licenciado con un registro estatal válido puede ejercer esta profesión. `DVM-XXXXX`Cualquier usuario puede enviar un registro de autorización.

## Tarifas de licencia para mascotas municipales

Las solicitudes de adopción detallan los costos de registro municipal junto con los gastos de colocación del compañero del animal.

| Artículo | Costo | Qué cubre |
|---|---|---|
| Colocación en adopción | $150.00 | Vacunación al ingreso, implante de microchip y cuidado nutricional. |
| Licencia para mascotas municipales | $25.00 | Licencia anual emitida por la División de Control de Animales de la Ciudad de Blüdhaven. |
| Depósito para reserva | $50.00 | No reembolsable. Reserva el espacio para un animal durante la recogida programada. |

## Guías y referencias relacionadas

- [Modelo de dominio de Blüdhaven](https://pvega62.github.io/software/es/docs/platform-api/domain-model.md): Revisar las relaciones entre entidades completas y las etapas del estado automático (state machine).
- [Las reservas temporales y la concurrencia](https://pvega62.github.io/software/es/docs/platform-api/holds-and-concurrency.md): Aprenda cómo las reservas de 30 minutos previenen colisiones en las reservaciones simultáneas.
-  Referencia de la API interactiva – Prueba solicitudes en tiempo real contra el contrato OpenAPI 3.1 en Scalar.
