# Autenticación y gestión de claves

> Elija el tipo de clave de Stripe, envíela a través de HTTPS, limite su alcance y roteéla sin interrumpir el servicio en producción.

Las solicitudes a Stripe incluyen una clave API en el encabezado `Authorization`. El nombre de la clave identifica tu cuenta y hereda los permisos del rol que la generó. La divulgación de una clave secreta expone todos los cargos, clientes y pagos realizados con esa cuenta.

## Tipos de claves

Cada cuenta dispone de tres tipos de claves; solo una de ellas debe estar instalada en el servidor.

| Clave | Prefijo | Seguridad en el navegador | Uso para |
|---|---|---|---|
| Publicable | `pk_test_`, `pk_live_` | Sí | Tokenización en el lado del cliente y uso de Stripe.js; no otorga acceso a la API. |
| Secreto | `sk_test_`, `sk_live_` | No | Llamadas a la API en el lado del servidor; permisos completos para la cuenta. |
| Restringido | `rk_test_`, `rk_live_` | No | Las llamadas del lado del servidor están limitadas a recursos y operaciones con nombre específico. |

Una clave secreta puede leer y escribir todo lo que pertenece a la cuenta. Las claves restringidas limitan el acceso únicamente a los recursos específicos, por ejemplo, permitiendo operaciones de solo lectura. Utilice una clave restringida siempre que la integración no requiera acceso completo a la cuenta.

:::danger
Nunca incluyas claves secretas o restringidas en el código del cliente, en un archivo binario para dispositivos móviles, en un repositorio público, ni en un ticket de soporte. Cualquiera que cuente con dicha clave puede realizar transacciones financieras.
:::

## Envía la clave

Pasa la clave como nombre de usuario para autenticación básica con una contraseña vacía. Stripe acepta el mismo valor que un “bearer token”, pero la forma documentada para usarlo con cURL es a través del campo “nombre de usuario”.

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:"
```

```javascript title="Node.js"
const response = await fetch("https://api.stripe.com/v1/balance", {
  headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` },
});
```

```python title="Python"
import os, requests

response = requests.get(
    "https://api.stripe.com/v1/balance",
    auth=(os.environ["STRIPE_SECRET_KEY"], ""),
)
```

Las solicitudes deben utilizar HTTPS; una solicitud que utilice HTTP sin más fallará antes de que Stripe pueda leer la clave.

## Almacena la clave

Carga la clave desde el entorno en tiempo de ejecución. Nunca la guarde en el repositorio ni la registre en los registros de compilación.

```bash title=".env"
STRIPE_SECRET_KEY=sk_test_51N...
```

```javascript title="server.js"
if (!process.env.STRIPE_SECRET_KEY) {
  throw new Error("STRIPE_SECRET_KEY is not set");
}
```

Agrega el archivo de configuración del entorno al campo `.gitignore`. Las plataformas alojadoras guardan el valor en un almacén seguro y lo incorporan al entorno del proceso. De esta manera, la clave permanece fuera del repositorio y de los registros de compilación.

## Verifica la conexión

Envía una solicitud de lectura; una respuesta del tipo `200` que contenga un objeto de información sobre el saldo confirmará la validez de la clave, la dirección base y la ruta de red.

```bash
curl -s https://api.stripe.com/v1/balance -u "$STRIPE_SECRET_KEY:" | jq '.object, .livemode'
```

El valor “`"balance"`” o “`false`” indica que una clave es correcta para la cuenta; “`401`” significa que la clave está incorrecta, revocada o ausente; “`403`” indica que una clave restringida carece de permisos para acceder al recurso.

## Define el alcance de una clave restringida

Una clave restringida especifica los permisos necesarios para cada recurso; concede únicamente los mínimos permisos requeridos por la integración.

| Integración | Permisos sugeridos |
|---|---|
| Tarea de generación de informes | Consulta datos sobre cargos, transacciones y pagos. |
| Servidor de pago | Gestión de intentos de pago y reembolsos; información sobre clientes. |
| Verificador de webhook | Lectura de eventos; no se permite escribir datos. |

Dale a cada clave el nombre del servicio que la utiliza: Un nombre como `checkout-api-prod` facilita la revisión de incidentes, ya que el registro de auditoría indica qué clave fue utilizada.

## Rotar una clave

Realiza la rotación según un horario establecido y después de cualquier sospecha de exposición de datos. Una clave antigua seguirá funcionando hasta que se elimine; por lo tanto, la rotación no requiere interrupciones en el servicio

Procedimientos para rotar una clave:

1. Crea una clave de reemplazo con los mismos permisos.
2. Agrega la nueva clave al almacén de claves secreto con un nombre distinto.
3. Implementa el servicio que utilice la nueva clave.
4. Confirma que el tráfico funciona correctamente con la nueva clave.
5. Revoca la clave antigua en el panel de control.
6. Revisa el registro de solicitudes para comprobar si hubo llamadas realizadas desde la clave antigua después de la implementación de la nueva.

:::warning
La revocación de una clave afecta directamente la producción; por lo tanto, debe implementarse primero la nueva clave antes de revocar la antigua, y se debe observar la tasa de errores entre ambos pasos.
:::

## Cómo responder a una fuga de información

Se debe considerar que cualquier clave secreta que aparezca en un repositorio, registro o mensaje de chat está comprometida.

1. Revoca la clave en el Panel de Control, en la sección **Desarrolladores** → **Claves API**.
2. Crea una clave nueva y la implementa.
3. Revisa el registro de solicitudes en busca de direcciones IP desconocidas o puntos finales (endpoints) inusuales.
4. Comprueba el saldo y el historial de pagos para detectar movimientos que no hayas iniciado tú mismo.
5. Contacta al soporte de Stripe si detectas actividad no autorizada.

La revocación de una clave entra en efecto de inmediato; una clave revocada no funcionará correctamente en las solicitudes siguientes.

## Fallos comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `401 Invalid API Key provided` | La clave está incompleta, revocada o pertenece a otra cuenta. | Copie de nuevo la clave desde el Panel de Control. |
| `403` en un recurso | Una clave restringida carece de permiso. | Agrega el permiso o utiliza una clave con un alcance más amplio. |
| `401` solo en producción | La variable de entorno está vacía en esa implementación. | Revisa el almacén de claves secreto para el entorno de producción. |
| Las solicitudes se detienen y luego fallan | Un proxy bloquea las conexiones desde HTTPS hacia `api.stripe.com`. | Permite el acceso desde el servidor en el puerto 443. |

## Pasos siguientes

- [Solicitudes idempotentes](https://pvega62.github.io/software/es/docs/stripe-api/concepts/idempotency.md) para reintentar un `POST` de forma segura.
- [Errores y reintentos](https://pvega62.github.io/software/es/docs/stripe-api/concepts/errors.md) para asociar cada fallo con un paso de recuperación.
- [Versionamiento y actualizaciones de la API](https://pvega62.github.io/software/es/docs/stripe-api/concepts/versioning.md) para mantener la consistencia de las respuestas.
