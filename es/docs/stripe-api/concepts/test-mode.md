# Modo de prueba y tarjetas de prueba

> Ejerce cada ruta de pago con el modo de prueba de Stripe; muestra los números de las tarjetas que provocan cada resultado, así como una lista de verificación antes de cambiar a las claves reales.

El modo de prueba ejecuta toda la API con un conjunto de datos separado. Los cargos tienen éxito y los saldos se asientan sin mover dinero real. Los campos de respuesta son idénticos a los del modo en vivo.

## Separa los entornos

| | Modo de prueba | Modo en vivo |
|---|---|---|
| Prefijo de clave | `sk_test_`, `pk_test_` | `sk_live_`, `pk_live_` |
| Objetos | Separados de los datos reales | Registros de producción |
| Movimiento de dinero | Simulado | Real |
| Bandera del panel de control | Insignia naranja de “modo de prueba” | Sin insignia |

Los objetos nunca cruzan las fronteras entre los modos: un cliente de prueba no existe para una clave real, y un cargo real es invisible para una clave de prueba. Un valor de `404` en un objeto que acabas de crear indica que esa clave y ese objeto pertenecen a modos diferentes.

## Activa un resultado con una tarjeta de prueba

Stripe reserva los números de tarjeta que producen un resultado determinado. Puede utilizarse cualquier fecha de vencimiento futura, así como cualquier código CVC (código de verificación de la tarjeta) de tres dígitos, a menos que la tabla especifique lo contrario.

| Número de tarjeta | Resultado | Código de error |
|---|---|---|
| `4242 4242 4242 4242` | La carga se realiza con éxito. | Ninguno |
| `4000 0025 0000 3155` | El emisor requiere autenticación 3D Secure. | Ninguno; Stripe envía un desafío para la autenticación. |
| `4000 0000 0000 9995` | Rechazo debido a fondos insuficientes. | `insufficient_funds` |
| `4000 0000 0000 0002` | Rechazo general. | `card_declined` |
| `4000 0000 0000 0069` | Rechazo debido a que la tarjeta ha caducado. | `expired_card` |
| `4000 0000 0000 0127` | Rechazo debido a un código CVC incorrecto. | `incorrect_cvc` |
| `4000 0000 0000 0119` | Fallo durante el proceso. | `processing_error` |

La respuesta de rechazo también incluye el código `decline_code`, que su cliente debe asignar a su propio sistema de gestión de errores. Consulte [Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md) para ver la tabla de correspondencia.

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "payment_method=pm_card_visa" \
  -d "confirm=true"
```

Stripe proporciona métodos de pago para pruebas; por ejemplo, el método `pm_card_visa`, que omite la entrada del número de tarjeta en las pruebas realizadas únicamente en el servidor.

## Ejecute los cuatro caminos de prueba indicados

Se deben analizar cuatro posibles resultados antes de iniciar el proceso de pago.

1. **Éxito.** Confirme con `4242 4242 4242 4242` y verifique que el PaymentIntent llegue a `succeeded`.
2. **Rechazo suave.** Confirme con `4000 0000 0000 9995` y verifique que el cliente ofrezca intentar nuevamente con otra tarjeta.
3. **Autenticación.** Confirme con `4000 0025 0000 3155` y verifique que el cliente complete el proceso de autenticación.
4. **Protección contra duplicaciones de pagos.** Reproduzca la llamada de confirmación con el mismo clave de idempotencia y verifique que no haya cargos duplicados.

## Inspeccione el resultado

Los datos de prueba se comportan igual que los de producción. Comprueba el saldo, revisa los cargos y reproduce un webhook para comprobar cada ruta.

```bash
curl -s https://api.stripe.com/v1/charges -u "$STRIPE_SECRET_KEY:" | jq '.data[] | {id, amount, status}'
```

Utilice el registro de solicitudes en el Panel de Control para confirmar el contenido exacto del mensaje enviado (payload). El valor `request_log_url` que aparece en un sobre de error (error envelope) corresponde a la misma entrada en el registro.

## Avanzar el tiempo con relojes de prueba

Las pruebas de suscripción dependen del tiempo. Un reloj de prueba adelanta los ciclos de facturación sin esperar al calendario.

| Operación | Efecto |
|---|---|
| Crear un reloj de prueba | Inicia una línea de tiempo simulada en un momento fijo. |
| Adjuntar un cliente | Vincula al cliente a esa línea de tiempo específica. |
| Avanzar el “reloj” | Desencadena las renovaciones, el final de los períodos de prueba y los intentos de generación de facturas según lo programado. |

Un “reloj” de prueba aísla a sus clientes; utiliza un “reloj” distinto para cada caso de prueba para que un mismo cliente no reciba información contradictoria sobre los horarios.

## Limpiar los datos de prueba

El modo de prueba acumula objetos; elimina los registros creados durante una ejecución de prueba o recrea la cuenta correspondiente. De lo contrario, la demostración mostrará cientos de cargos idénticos.

:::warning
La eliminación de un objeto en modo de prueba es permanente; asegúrate de que la clave utilizada pertenezca efectivamente al modo de prueba antes de ejecutar cualquier script de limpieza.
:::

## Lista de verificación para la puesta en producción

1. Reemplaza cada clave de prueba por la clave correspondiente en el almacén de datos de producción.
2. Confirma que la versión API predeterminada de la cuenta coincida con la que se probó.
3. Registra el punto final de conexión (webhook) de producción y verifica la clave de firma utilizada.
4. Realiza un pago de valor reducido y una devolución de dinero.
5. Confirma el calendario de pagos y la cuenta bancaria registrada.
6. Activa las notificaciones para las respuestas de `5xx` y para los fallos de los webhooks.

## Pasos siguientes

- [Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md) para el manejo de rechazos detrás de cada tarjeta de prueba.
- [Autenticación y gestión de claves](https://pvega62.github.io/software/es/docs/stripe-api/concepts/authentication.md) para el lanzamiento del nuevo sistema de claves en tiempo real.
- [Versionado y actualizaciones de APIs](https://pvega62.github.io/software/es/docs/stripe-api/concepts/versioning.md) para congelar la versión que has probado.
