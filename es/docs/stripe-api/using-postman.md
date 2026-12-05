# Utilizando Postman para conectarse a la API de Stripe

> Use Postman para establecer una conexión con la API de Stripe.

Al final de esta página, dispondrá de una colección de datos relacionada con Stripe y un entorno de trabajo en Postman que autentifica todas las solicitudes con su clave API. Enviará una solicitud para confirmar que Stripe acepta dicha clave.

Postman envía las solicitudes y muestra las respuestas correspondientes. Un espacio de trabajo compartido asegura que todo el equipo trabaje con la misma información.

## Prerrequisitos para la conexión

Configuración de Postman:

- Una cuenta de [Postman](https://www.postman.com/).
- Una cuenta de Stripe con acceso al Panel de Control.
- Acceso a la red para `https://api.stripe.com/`, la dirección base para las solicitudes de la API de Stripe.

## Configurar Postman

1.  Descargue e instale la aplicación [Postman](https://www.postman.com/).
2.  Abra la aplicación Postman y complete el proceso de configuración.

![Área de trabajo de Postman con el campo de búsqueda en la parte superior](./img/postman-homepage.png)

Introduzca “Stripe” en el campo de búsqueda y luego seleccione el espacio de trabajo “Stripe Developers”.

3.  Haga clic en el ícono de “Colecciones” y elige la colección con la fecha más reciente en su nombre.

![Resultados de búsqueda en Postman en los que aparecen el espacio de trabajo de Stripe Developers y las colecciones de la API de Stripe ordenadas por fecha](./img/stripe-developers-apis-search.png)

La colección copiada aparecerá en la sección “Colecciones” de su espacio de trabajo.

4.  Stripe autentica cada solicitud API utilizando una clave API, que se envía junto con los datos de solicitud. Tanto el método de autenticación básico (“Basic Auth”) como los tokens de portador (“Bearer Tokens”) son compatibles.
5.  Selecciona **Fork** para añadir la colección a tu propio espacio de trabajo.

Verás la colección dividida (forked) en la sección **Colecciones** de tu espacio de trabajo.

## Copiar una clave de API

Stripe autentifica cada solicitud API con una clave API, que se envía a través de HTTPS, y lee dicha clave desde el encabezado `Authorization`. Tanto el método Basic Auth como los tokens de tipo “bearer” son compatibles.

Tu cuenta ya incluye claves de acceso; por lo tanto, copias una clave existente en lugar de generar una nueva. Stripe recomienda usar claves de API restringidas para nuevas integraciones, ya que solo otorgan los permisos que eliges. También se pueden utilizar claves secretas, pero estas brindan acceso ilimitado. Las claves restringidas comienzan por `rk_`, mientras que las claves secretas comienzan por `sk_`. Estos pasos se aplican a ambos tipos de claves.

1.  Abra el [Panel de Control de Stripe](https://dashboard.stripe.com/) y luego vaya a **Desarrolladores** > **Claves API**.
2.  Revele una clave secreta, o cree una clave restringida con los permisos que necesiten sus solicitudes.
3.  Seleccione la clave para copiarla en el portapapeles.

    :::note
Nunca comparta su clave API con otros usuarios.
    :::

4.  Vuelva a la aplicación Postman.
5.  Seleccione **Entornos**, y luego haga clic en **Añadir (+)**.
6.  Introduzca un nombre en el campo **Nombre**, por ejemplo **Stripe API**.
7.  Introduzca `secret_key` en la celda **Variable**, y luego pegue la clave copiada en la celda **Valor Actual**.

![Cuadro de diálogo de configuración del entorno de Postman con la variable «secret_key» y su valor actual](./img/image.png)

8.  Haga clic en **Guardar**.
9.  Seleccione el menú desplegable **Entorno** y luego elige **Stripe API**.

Ahora el menú desplegable mostrará **Stripe API**. Postman añadirá su clave a cada solicitud.

## Verificación de la conexión

Se envía una solicitud que requiere tu clave. El punto final de conexión (“endpoint”) lee los datos de la cuenta. Una respuesta del tipo `200` demuestra que la clave funciona correctamente.

1.  Abre la colección bifurcada y selecciona una solicitud `GET`, como `/v1/balance`.
2. Haz clic en “Enviar” (“Send”).

    :::tip[Respuesta correcta]
Una respuesta del tipo `200 OK` indica que Stripe ha aceptado la clave.
    :::

    :::danger[Respuesta de error]
Una respuesta del tipo `401` significa que Postman no envió una clave válida; asegúrate de que el nombre de la variable utilizada coincida con el nombre de la variable correspondiente en la colección, y también de que el campo “Valor Actual” (“Current Value”) contenga la clave API, no la clave pública.

Una respuesta del tipo `403` indica que la clave no tiene permisos para acceder a ese punto final de conexión; concede los permisos en el Panel de Control (“Dashboard”), o utiliza una clave con acceso más amplio.
    :::

## Pasos siguientes

- [Recuperar el saldo](https://pvega62.github.io/software/es/docs/stripe-api/balance/obtain-balance.md).
- [Crear un reembolso](https://pvega62.github.io/software/es/docs/stripe-api/refund/create-refund.md).
