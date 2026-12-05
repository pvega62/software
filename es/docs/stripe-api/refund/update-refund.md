# Actualizar un reembolso

> Actualiza los metadatos personalizados de tipo clave-valor asociados a un registro de reembolso existente.

Actualiza los metadatos personalizados asociados a un reembolso ya existente. Los valores económicos y las rutas de destino son inalterables una vez generados.

POST `https://api.stripe.com/v1/refunds/{id}`

:::note[Datos financieros inmutables]

Puede actualizar el valor de `metadata` en cualquier momento durante el proceso de reembolso; no es posible modificar la cantidad reembolsada ni los detalles de la tarjeta de destino.

:::

## Ejemplos

**cURL**

```bash title="cURL"
curl -X POST https://api.stripe.com/v1/refunds/re_1Nispe2eZvKYlo2Cd31jOCgZ \
  -u "sk_test_51Mz0...:" \
  -H "Idempotency-Key: refund_meta_ticket_8821" \
  -d "metadata[internal_support_ticket]=ticket_8821" \
  -d "metadata[approved_by]=ops_manager_2"
```

**Node.js**

```javascript title="Node.js"
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

const refund = await stripe.refunds.update(
  're_1Nispe2eZvKYlo2Cd31jOCgZ',
  {
    metadata: {
      internal_support_ticket: 'ticket_8821',
      approved_by: 'ops_manager_2',
    },
  },
  {
    idempotencyKey: 'refund_meta_ticket_8821',
  }
);

console.log('Updated metadata:', refund.metadata);
```

**Python**

```python title="Python"
import os
import stripe

stripe.api_key = os.environ["STRIPE_SECRET_KEY"]

refund = stripe.Refund.modify(
    "re_1Nispe2eZvKYlo2Cd31jOCgZ",
    metadata={
        "internal_support_ticket": "ticket_8821",
        "approved_by": "ops_manager_2",
    },
    idempotency_key="refund_meta_ticket_8821",
)

print(f"Updated metadata: {refund.metadata}")
```

## Parámetros

### Variables de ruta

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `id` | cadena de texto | Obligatorio | Identificador único para el reembolso, prefijado con `re_`. |

### Parámetros de cabecera

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `Idempotency-Key` | cadena | Recomendado | Clave generada por el cliente que asegura la seguridad de las actualizaciones. Stripe reproduce la respuesta almacenada durante 24 horas si la clave y el cuerpo de la solicitud coinciden. |

### Parámetros del cuerpo

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|----------|-------------|
| `metadata` | objeto | Opcional | Pares de clave-valor para referencias internas; establecer una clave como cadena vacía (`""`) elimina dicha clave. Máximo de 50 claves. |
| `expand[]` | arreglo de cadenas | Opcional | Identifica atributos anidados en el objeto devuelto para su expansión en línea. |

## Respuestas

| Código | Estado | Descripción |
|------|--------|-------------|
| `200` | OK | Devuelve el objeto de reembolso actualizado. |
| `400` | Solicitud incorrecta | Falla en la validación de los parámetros cuando las claves de metadatos exceden los límites de caracteres. |
| `400` | Solicitud incorrecta | Se ha utilizado una clave (`Idempotency-Key`) con un cuerpo de solicitud diferente. |
| `401` | No autorizado | Clave secreta faltante o caducada. |
| `404` | No encontrado | Stripe no encuentra un registro de reembolso correspondiente. |
| `409` | Conflicto | Una solicitud con el mismo identificador (`Idempotency-Key`) aún está en proceso. |

### Ejemplo de respuesta

`200: OK`

```json title="Respuesta"
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 2120,
  "balance_transaction": "txn_1Nispe2eZvKYlo2CYezqFhEx",
  "charge": "ch_1NirD82eZvKYlo2CIvbtLWuY",
  "created": 1692942318,
  "currency": "usd",
  "metadata": {
    "internal_support_ticket": "ticket_8821",
    "approved_by": "ops_manager_2"
  },
  "payment_intent": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "reason": "requested_by_customer",
  "status": "succeeded"
}
```

### Atributos de la respuesta

| Atributo | Tipo | Descripción |
|-----------|------|-------------|
| `id` | cadena | Identificador único para el reembolso, prefijado con `re_`. |
| `object` | cadena | Identificador constante; siempre devuelve `refund`. |
| `amount` | entero | Importe total reembolsado en la unidad monetaria más pequeña. |
| `metadata` | objeto | Pares de clave-valor almacenados en este registro. |
| `status` | cadena | Estado del proceso de liquidación. Posibles valores: `pending`, `requires_action`, `succeeded`, `failed` o `canceled`. |

## Respuestas de error

| HTTP Estado | Tipo de error | Código | Solución |
|-------------|------------|------|------------|
| `400` | `invalid_request_error` | `metadata_key_too_long` | Mantén los nombres de las claves de metadatos por debajo de 40 caracteres. |
| `404` | `invalid_request_error` | `resource_missing` | Comprobar si el identificador del reembolso existe en el entorno actual. |
| `400` | `idempotency_error` | Ninguno. El mensaje indica que la clave pertenece a un conjunto de parámetros diferente. | Solo se puede reutilizar una clave para un cuerpo idéntico; un cuerpo modificado requiere una nueva clave. |
| `409` | `idempotency_error` | Ninguno. El mensaje indica que una solicitud está en proceso de tramitación. | Espere a que la solicitud anterior finalice y luego lea su resultado. |

`400: Bad Request`

```json title="Respuesta"
{
  "error": {
    "type": "invalid_request_error",
    "code": "metadata_key_too_long",
    "message": "Metadata keys can be at most 40 characters.",
    "param": "metadata"
  }
}
```

## Idempotencia

Una actualización puede parecer segura para intentarla de nuevo, pero no siempre lo es: un intento repetido puede duplicar o sobrescribir datos.

- Una conexión interrumpida oculta el resultado del proceso; un intento automático repite la operación de escritura.
- Un tiempo de espera en el nivel de red deja dos solicitudes en curso con valores de metadatos diferentes; la segunda solicitud sobrescribe la primera, y no se puede saber cuál valor sobrevivió.

Envía una `Idempotency-Key` en cada actualización. Stripe guarda la respuesta durante 24 horas y luego la reproduce cuando la clave y el cuerpo coinciden. Genera una clave por cada cambio que quieras hacer, como por ejemplo `refund_meta_ticket_8821`. Un nuevo valor de metadatos implica una nueva clave.

El punto final de conexión (endpoint) devuelve el valor `409 Conflict` mientras que una solicitud anterior con el mismo clave todavía está en ejecución. Espere a que esa solicitud termine antes de leer el resultado. Devuelve el valor `400` junto con `idempotency_error` cuando se reutiliza la misma clave con un contenido diferente, ya que la respuesta almacenada ya no describe lo que se solicitó.

## Puntos de conexión y conceptos relacionados

- [Recuperar un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/retrieve-refund.md): Consulte el seguimiento detallado del proceso de reembolso para un reembolso existente.
- [Crear un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/create-refund.md): Inicie un nuevo proceso de reembolso para el cliente.
- [Expansión y metadatos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/expansion.md): Conozca los límites de tamaño y el formato de codificación de los campos de metadatos.
