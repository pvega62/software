# Expansión de objetos anidados

> Sustituya un ID de objeto por el objeto anidado completo con expand, y adjunte sus propios identificadores con metadata.

Una respuesta devuelve los objetos relacionados en forma de IDs, no como objetos completos. El parámetro `expand` reemplaza el ID por el objeto al que se refiere; así, una sola solicitud devuelve los datos necesarios en lugar de tres.

## Leer una respuesta no expandida

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "amount": 2120,
  "customer": "cus_QyJ8bT2vLk9mNp",
  "payment_method": "pm_1Rsx4dDtWMrPDtgt"
}
```

El campo `customer` contiene un ID. Al proporcionar ese ID a `GET /v1/customers/{id}`, se obtiene información sobre el cliente, lo que implica una segunda solicitud y un segundo viaje de datos.

## Expandir el campo

Pase `expand[]` junto con el nombre del campo correspondiente; Stripe devolverá el objeto en formato directo.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "object": "payment_intent",
  "customer": {
    "id": "cus_QyJ8bT2vLk9mNp",
    "object": "customer",
    "email": "ada@example.com",
    "created": 1735689600
  }
}
```

El ID no desaparece, sino que se traslada a `customer.id`; por lo tanto, un cliente que solo lee IDs seguirá funcionando después de que se realice la expansión.

## Expandir más de un nivel

La notación de puntos permite acceder a objetos anidados. `payment_method.card` devuelve los detalles de la tarjeta dentro del método de pago.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" \
  -d "expand[]=payment_method.card"
```

La expansión se detiene después de cuatro niveles; cada nivel incrementa la cantidad de trabajo que realiza Stripe por solicitud. Un camino más complejo genera un error.

| Solicitud | Resultado |
|---|---|
| `expand[]=customer` | Objeto completo del cliente. |
| `expand[]=payment_method.card` | Objeto completo de la tarjeta dentro del método de pago. |
| `expand[]=customer.default_source` | Objeto completo del cliente. |
| `expand[]=customer.default_source.card.fingerprint` | Rechazada. La expansión devuelve objetos; `fingerprint` es un valor escalar. |

## Decida cuándo realizar la expansión…

La expansión implica un mayor número de solicitudes y una mayor demora en la respuesta.

| Situación | Utiliza la expansión cuando sea necesario. |
|---|---|
| Renderizar una única transacción junto con sus detalles del cliente | Sí; una solicitud es más eficiente que dos. |
| Listar 100 cargos para un informe | No; el volumen de datos supera el tamaño óptimo. |
| Comprobar un campo relacionado | No; lee el dato directamente desde el endpoint correspondiente. |
| Verificar un cargo en un handler de webhook | A veces; obtén el objeto relacionado solo cuando sea necesario. |

:::tip
Amplíe tanto el contenido de `POST` como el de `GET`. Envíe `expand[]` en el cuerpo de la solicitud para omitir la lectura adicional después de crear un objeto.
:::

## Amplíe los elementos dentro de una lista

El parámetro `expand[]` funciona con los puntos finales de la lista; al expandir un objeto relacionado en una página de 100 elementos, dicho objeto se repite en cada fila, lo que aumenta el tamaño de la respuesta. Solo amplíe la lista cuando cada fila necesite los datos anidados.

## Adjunte sus propios identificadores junto con los metadatos

`metadata` almacena pares de clave-valor; úselo para vincular un objeto de Stripe con un registro en su propia base de datos.

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "$STRIPE_SECRET_KEY:" \
  -d "amount=2120" \
  -d "currency=usd" \
  -d "metadata[order_id]=ord_8842" \
  -d "metadata[tenant]=acme"
```

```json
{
  "id": "pi_3Rsx4dDtWMrPDtgt0mUrePJ9",
  "metadata": {
    "order_id": "ord_8842",
    "tenant": "acme"
  }
}
```

- **Límites:** 50 pares por objeto; 40 caracteres por clave y 500 por valor.
- **No se debe utilizar para información confidencial:** El personal de Stripe puede acceder a los metadatos, y estos también se muestran en el panel de control y en las exportaciones.
- **Para eliminar un elemento, envíe una cadena vacía.**
- **A veces es posible buscar en los metadatos:** La búsqueda del panel de control los incluye, pero los filtros de la API no.

:::warning
No incluya información de identificación personal en los metadatos, a menos que su política de datos lo permita. Nombres de clientes, direcciones de correo electrónico y fragmentos de tarjetas de crédito deben almacenarse en los campos proporcionados por Stripe. Un almacenamiento de texto libre no es el lugar adecuado para ellos.
:::

## Comprueba la expansión

Envía la solicitud dos veces: una vez con `expand[]` y otra vez sin ella, y compara el campo `customer`. La respuesta no expandida devuelve una cadena de texto. La respuesta expandida devuelve un objeto que contiene el campo `id`.

```bash
curl -s -G https://api.stripe.com/v1/payment_intents/pi_3Rsx4dDtWMrPDtgt0mUrePJ9 \
  -u "$STRIPE_SECRET_KEY:" \
  -d "expand[]=customer" | jq '.customer | type'
```

La salida es `"object"`. Al eliminar ese elemento, el mismo comando imprime `"string"`.

## Pasos siguientes

- [Paginación y puntos de acceso a listas](https://pvega62.github.io/software/es/docs/stripe-api/concepts/pagination.md) para navegar por una colección con posibilidad de expansión.
- [Recuperar una transacción de saldo](https://pvega62.github.io/software/es/docs/stripe-api/balance/retrieve-balance-transaction.md) para un campo `source` que puede expandirse.
- [Crear una intención de pago](https://pvega62.github.io/software/es/docs/stripe-api/payment-intent/create-payment-intent.md) utilizando el parámetro `expand[]`.
