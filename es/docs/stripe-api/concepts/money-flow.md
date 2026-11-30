# Cómo fluye el dinero a través de Stripe

> Sigue el proceso de un pago desde el momento en que se genera una solicitud hasta el momento en que se realiza el cobro, así como el estado del saldo y los pagos efectuados.

Un pago pasa por cinco entidades antes de llegar a tu cuenta bancaria. Cada entidad registra una parte de este proceso; leyéndolas en orden, puedes rastrear todo el recorrido del pago desde el primer intento hasta el pago final.

## Etapas de un pago

| Etapa | Objeto | Lo que registra |
|---|---|---|
| 1 | `PaymentIntent` | La cantidad que el cliente intentó pagar y si el intento tuvo éxito. |
| 2 | `Charge` | El método de pago que realizó el transferencia y la cantidad capturada. |
| 3 | `BalanceTransaction` | La tarifa por el movimiento y la cantidad neta que se ha registrado en el saldo. |
| 4 | `Balance` | Cuánto puede retirar el cuenta en este momento. |
| 5 | `Payout` | ¿Qué cantidad dejó el titular de la cuenta en el banco, y cuándo? |

Las etapas se ejecutan en orden. Los objetos están conectados entre sí, por lo que puedes abrir cualquier etapa posteriormente y volver al propósito inicial.

### Etapa 1: El intento de pago se registra en el sistema

Un elemento de tipo `PaymentIntent` contiene la cantidad a pagar, la moneda y el estado del proceso. Este dato permanece incluso después de un intento fallido, lo que permite al cliente intentar nuevamente con otra tarjeta para el mismo pago.

| Estado | Significado | Siguiente paso |
|---|---|---|
| `requires_payment_method` | Aún no hay método de pago disponible. | Adjunte un método de pago y confirme el intento. |
| `requires_confirmation` | Listo para ser confirmado. | Confirme el intento de pago. |
| `requires_action` | El emisor del pago requiere que el cliente se autentifique. | Complete el proceso de autenticación en el cliente. |
| `processing` | La red está funcionando correctamente. | Espere una respuesta del servidor (webhook). |
| `requires_capture` | El pago ha sido autorizado, pero aún no se ha capturado. | Realice el cobro dentro del plazo establecido. |
| `succeeded` | El dinero ha sido transferido. | Cumpla con el pedido. |
| `canceled` | El pago ha fallado de manera permanente. | Cree un nuevo intento de pago. |

:::warning
El cliente informa el resultado del intento, pero la decisión final corresponde al servidor. Trate el dato `succeeded` enviado por el cliente como una indicación adicional. Confirme el estado del pago mediante un webhook o una llamada de recuperación de datos antes de completar el pedido.
:::

### Etapa 2: El pago se realiza efectivamente y el dinero es transferido

La confirmación genera un registro de tipo `Charge`. Este registro contiene información sobre el método de pago utilizado, la cantidad recaudada y el resultado obtenido de la red de tarjetas. Cada intento de pago exitoso da lugar a un único registro de carga (charge). Una vez que el pago se ha procesado, los datos del registro de carga no cambian más.

Puede autorizar y capturar los pagos de forma conjunta o separada. Establezca `capture_method` en `manual` para retener el dinero de momento y transferirlo más tarde. Un mercado que envía los productos antes de realizar el cobro necesita esta división de las operaciones. Los períodos de retención de fondos vencen, por lo que es necesario realizar la captura antes de que finalice el plazo.

### Etapa 3: La transacción de saldo registra el costo total de las operaciones realizadas

Cada movimiento financiero genera un nuevo registro de tipo `BalanceTransaction`, que incluye tres cantidades:

- **`amount`**: El movimiento completo en la unidad monetaria más pequeña.
- ### Etapa 4: Los fondos retenidos en el sistema quedan disponibles para su pago o transferencia. El objeto `fee` divide los fondos en dos arrays:
- **`net`.** La cantidad que realmente cambia el saldo.

Un reembolso genera una segunda transacción de saldo con un monto negativo; los pagos también generan una transacción similar. Concilie estos datos con el libro mayor. Ningún otro registro muestra los cargos asociados.

### Fase 4: Los fondos depositados quedan bloqueados en la cuenta

El objeto `Balance` divide los fondos en dos arrays:

| Array | Significado |
|---|---|
| `available` | Fondos que puedes retirar o transferir ahora. |
| `pending` | Fondos provenientes de cargos que aún no se han liquidado. |

Un tercer campo, `refund_and_dispute_prefunding`, mantiene el dinero reservado para futuros reembolsos, disputas o saldos negativos. Cada arreglo enumera una entrada por moneda.

:::note
El saldo muestra cuánto puedes pagar; no muestra tus ingresos. Para el informe de ingresos, suma los valores de `net` de las transacciones de saldo durante el período.
:::

### Etapa 5: El pago sale del cuenta

Un `Payout` traslada los fondos disponibles a la cuenta bancaria registrada. Tu horario de pago lo determina: diario, semanal, mensual o manual. Los retrasos en la liquidación varían según el país y el método de pago utilizado.

Un pago cubre varios cargos a la vez. Para reconciliar un pago con sus cargos originales, lista las transacciones de saldo filtradas por `payout={payout_id}`.

## Ejemplo práctico

Un cliente compra un plan mensual por 21,20 $. La plataforma aplica la tarifa estándar de la tarjeta (2,9 % más 0,30 $).

| Etapa | Objeto | Importe | Notas |
|---|---|---|---|
| 1 | PaymentIntent `pi_...` | `2120` | Creado con `amount=2120`, `currency=usd`. |
| 2 | Se realiza el cargo `ch_...` | `2120` | El emisor aprueba el pago. |
| 3 | BalanceTransaction `txn_...` | `amount: 2120` | `fee: 91`, `net: 2029`, `type: charge`. |
| 4 | Saldo | `available: 2029` | Los fondos se muestran después del retraso en el proceso de liquidación. |
| 5 | Desembolso `po_...` | `2029` | Pagado junto con otros cargos liquidados. |

La tarifa es de 91 centavos: un 2,9% representa 61,48 centavos; la tarifa fija suma 30 centavos, resultando en un total de 91. El saldo del cuenta aumenta en 20,29 dólares, no 21,20 dólares.

## ¿Qué cambia el curso de los eventos?

### Un rechazo de pago

Un rechazo pone fin al intento de pago sin que se realice ningún cobro. El estado del pedido vuelve a “`requires_payment_method`” y mantiene el importe inicial. Reintentar con el mismo pedido evita la creación de órdenes duplicadas.

Los rechazos se clasifican según sea posible o no reintentar el pago:

- **Rechazos definitivos.** El emisor rechaza la tarjeta de forma inmediata, por ejemplo… `lost_card` or `stolen_card`No intente de nuevo.
- Un reembolso genera un nuevo registro (“`insufficient_funds`”) y una segunda transacción de saldo con un monto negativo. El reembolso no incluye la tarifa de procesamiento original.

### Reembolso

Un reembolso genera un objeto `Refund` y una segunda transacción de saldo con un monto negativo; el reembolso no incluye la tarifa de procesamiento original.

| Tipo de reembolso | Saldo de la transacción | Efecto en el saldo |
|---|---|---|
| Reembolso completo | `amount: -2120`, `fee: 0`, `net: -2120` | Se retira el importe total. |
| Reembolso parcial | `amount: -1000`, `fee: 0`, `net: -1000` | Se retira parte del importe. |
| Dos o más reembolsos parciales | Una transacción por reembolso | Cada reembolso constituye una entrada independiente en el libro mayor. |

La cuenta sigue pagando la tarifa inicial de 91 centavos; un reembolso completo cuesta $21,20 en fondos devueltos más esa tarifa.

### Disputa

Una devolución (chargeback) anula el cobro e impone una tarifa de disputa. Stripe retira el monto en cuestión de la cuenta `available` cuando el emisor inicia el procedimiento legal; además, se aplica una tarifa fija de disputa de 15 dólares en los Estados Unidos.

Una disputa puede generar tres registros en el libro mayor de cuentas: el primero retira el monto en disputa, el segundo aplica la tarifa de disputa y el tercero restituye el monto si el banco toma una decisión a favor del cliente. Consulte los detalles a través del objeto `Dispute` en lugar de solo consultar el saldo.

### Captura parcial

Una captura manual puede involucrar un monto inferior al autorizado; por ejemplo, si se retiene 40 dólares de un total de 50, se realiza un cobro de 40 dólares de la cuenta `4000` y los 10 dólares restantes se devuelven al cliente. Una sola transacción de saldo registra estos movimientos.

## Siguientes pasos

- [Autenticación y gestión de claves](https://pvega62.github.io/software/es/docs/stripe-api/concepts/authentication.md) para enviar la primera solicitud de reembolso.
- [Solicitudes idénticas](https://pvega62.github.io/software/es/docs/stripe-api/concepts/idempotency.md) para intentar el reembolso sin duplicar la operación.
- [Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md) para manejar rechazos, límites de frecuencia y interrupciones en el servicio.
- [Recuperar una transacción de saldo](https://pvega62.github.io/software/es/docs/stripe-api/balance/retrieve-balance-transaction.md) para obtener la lista completa de atributos.
