# Introducción

> Portafolio de ejemplos de documentación de software en formato Markdown y MDX, que incluye guías para desarrolladores, referencias a APIs, así como documentación del producto Sweepy.

## Bienvenido a mi portafolio de escritura técnica

Este portafolio cubre guías para desarrolladores, referencias de API y casos de estudio de seis proyectos. Cada página tiene un archivo fuente en Markdown o MDX en el repositorio para que puedas comparar el resultado con el código original.

## Navegación por el portafolio

Navegue por los ejemplos según el tipo de documento y el dominio:

### Guías para desarrolladores y sistemas
- [Instalación y aplicación de un tema en Google Chrome](/docs/google-chrome-theme-installation). Guía paso a paso para personalizar el navegador, que incluye pestañas interactivas y un diseño adaptativo a diferentes dispositivos.
- [Flujo de trabajo de Microsoft Word a GitHub Wiki con Writage](/docs/word-github-wiki-writage). Una guía para escribir contenido en formato Markdown desde Word y luego enviar las revisiones del wiki a GitHub Desktop.
- [Usar Postman para conectarse a la API de Stripe](/docs/stripe-api/using-postman). Una guía para autenticarse y realizar solicitudes API en Postman.
- [Crea un servidor de simulación (mock server) con Postman](/docs/data-pipelines/creating-postman-mock-server). Un tutorial práctico para configurar servidores de simulación a fin de probar integraciones de webhooks y esquemas de API.
- [Ruta para conectar los registros de la aplicación en la nube a un flujo de trabajo](/docs/data-pipelines/route-cloud-app-logs-guide). Procedimiento operativo para la ingesta y filtrado de datos telemétricos de aplicaciones en la nube.
- [Cómo obtener datos de objetos](/docs/typescript-tutorial/sui-data-fetcher). Tutorial que explica cómo realizar consultas de lectura mediante el SDK Sui TypeScript.
- [Uso de la operación de escritura para enviar transacciones](/docs/typescript-tutorial/write-transaction-tutorial). Guía para desarrolladores sobre cómo firmar y enviar transacciones programables.

### Documentación de Sweepy para búsqueda de empleo
[Sweepy](https://github.com/pvega62/sweepy) consulta sistemas de seguimiento de candidatos y portales de empleo en 79 plataformas en 42 países, y luego clasifica cada oferta en función del currículum. Este proyecto de código abierto en Python incluye un conjunto de documentación de 16 páginas. El conjunto abarca la instalación, la configuración del perfil, 23 sectores laborales y las exportaciones a PDF o CSV. También documenta un servidor Model Context Protocol (MCP) que ejecuta búsquedas desde un asistente de IA.

#### Leer los resultados
- [Conoce a Sweepy](/docs/sweepy/intro). Explica qué hace Sweepy, las cinco etapas del proceso y cómo evalúa un currículo.
- [Instalación de Sweepy](/docs/sweepy/installation): Guía paso a paso para configurar Python, Git y el repositorio en Windows, macOS y Linux.
- [Configurar Sweepy](/docs/sweepy/setup). Crea un perfil de búsqueda con el asistente de configuración o con un archivo YAML.
- [Ejecutando tu primera “sweep”](/docs/sweepy/first-sweep). Se describe el proceso desde la creación del perfil hasta la visualización de los avances del análisis.

#### Leer los resultados
- [Comprender sus resultados](/docs/sweepy/understanding-results): Describe en detalle la estructura de las tarjetas PDF, los porcentajes de coincidencia, las insignias de las publicaciones de empleo y las columnas de seguimiento en archivos CSV.
- [¿Puedes confiar en el resultado de Sweepy fuera de los EE. UU.?](/docs/sweepy/locale-caveats). Explica la configuración del mercado local y los límites de cobertura que restringen un barrido en el extranjero.
- [Resúmenes y puntuaciones de coincidencia](/docs/category/resumes-and-match-scores): Explica cómo se formatean los resúmenes y el proceso de cálculo de la puntuación en porcentajes.
- [Cómo Sweepy evalúa un currículo](/docs/sweepy/guides/scoring-and-limits): Detalla el sistema de puntuación utilizado y lo que no puede medir con dicha puntuación.

#### Referencias e integraciones
- [Referencia de comandos y configuraciones de Sweepy](/docs/category/command-and-configuration-reference): Lista todos los comandos disponibles, las opciones de configuración y las fuentes de empleos soportadas.
- [Sectores laborales](/docs/sweepy/reference/sectors). Abarca los 23 archivos sectoriales basados en SOC, así como las 190 consultas y los 1.005 nombres de puestos que estos proporcionan.
- [Integración de Sweepy con MCP](/docs/sweepy/reference/mcp-integration): Muestra cómo conectar el servidor incorporado de Sweepy con herramientas como Antigravity, Claude Desktop o VS Code.
- [Referencia de herramientas asociadas a Sweepy MCP](/docs/sweepy/reference/mcp-tool-reference): Describe las diecisiete herramientas utilizadas en esta integración, sus parámetros y los datos devueltos por cada una.

[Índice de la documentación de Sweepy](/docs/category/automated-job-search-with-sweepy): Recoge información sobre la instalación, el primer uso del software, notas para desarrolladores y estudios de caso relacionados con la experiencia de usuario.

### Referencias a APIs
- [API de Stripe](/docs/category/stripe-api): Guía detallada para la infraestructura de pagos; una página por punto de acceso, con secciones separadas para conceptos básicos y guías rápidas de inicio.
  - [APIs de Balance](/docs/category/balance-apis)
  - [APIs de Payment Intent](/docs/category/payment-intent-apis)
  - [APIs de reembolso](/docs/category/refund-apis)
- [API de Blüdhaven Pets](/docs/platform-api/intro): Gestión de animales de compañía para empresas, licencias municipales e inventario minorista, documentado según un contrato OpenAPI 3.1.
  - [Referencia interactiva de la API](/docs/platform-api/reference)
  - [Modelo de dominio](/docs/platform-api/domain-model)
  - [Autenticación y ámbitos de acceso](/docs/platform-api/authentication)
  - [Errores y detalles de problemas](/docs/platform-api/errors)
  - [Paginación](/docs/platform-api/pagination)
  - [Límites de uso y mecanismos de reintentos](/docs/platform-api/rate-limits)
  - [Política de versionamiento y cambios](/docs/platform-api/versioning)
  - [Gestores de eventos (Webhooks) y firmas digitales](/docs/platform-api/webhooks)
  - [Solicitudes de prueba](/docs/platform-api/test-requests)
  - [Resolución de problemas](/docs/platform-api/troubleshooting)
  - [Procesos de adopción y concurrencia de solicitudes](/docs/platform-api/holds-and-concurrency)
  - [Tarifas y reembolsos](/docs/platform-api/fees-and-refunds)
  - [Cumplimiento y licencias](/docs/platform-api/compliance-and-licensing)
- [API de Ingestión de Logs de Datadog](/docs/data-pipelines/api-ingest-stream): Referencia de la API de transmisión en tiempo real para enviar datos de telemetría por lotes.
- Referencia del SDK de Sui en TypeScript:
  - [`SuiClient.getObject`](/docs/typescript-tutorial/api-reference/api-get-object)
  - [`SuiClient.multiGetObjects`](/docs/typescript-tutorial/api-reference/api-get-multi-objects)
  - [`SuiClient.getOwnedObjects`](/docs/typescript-tutorial/api-reference/api-get-owned-objects)

### Documentación arquitectónica y conceptual
- [Introducción a la API de Stripe](/docs/stripe-api/intro). Resumen conceptual del ciclo de vida de los pagos, claves de configuración, intentos de ejecución (retries), paginación y versionado.
- [Conceptos de la API de Stripe](/docs/category/concepts): Cómo fluye el dinero a través de Stripe, así como el comportamiento común de cada punto final (endpoint): autenticación, idempotencia, errores, paginación, versiónamiento y modo de prueba.
- [Guía rápida para la API de Stripe](/docs/category/quickstart): Procedimientos paso a paso para aceptar pagos con tarjeta y luego procesar el pedido a través de un webhook verificado.
- [Cadenas de eventos y pipelines de observabilidad](/docs/data-pipelines/concept-observability-pipelines). Visión general arquitectónica del procesamiento de flujos de datos, enrutamiento de datos en el perímetro (edge routing) y transformación de datos.
- [Observabilidad paralela para la nube y la IA](/docs/data-pipelines/before-you-begin): Guía arquitectónica que compara modelos de enrutamiento de registros para sistemas empresariales.
- [El SuiClient](/docs/typescript-tutorial/sui-client-concept): Explica cómo los clientes RPC distribuidos enrutan las consultas de estado.

### Mensajes de commit y solicitudes de pull
- [Corrección de problemas relacionados con los arrays ordenados de forma F en los formatos de datos protobuf](/docs/cm-pr/numpy-f-ordered-arrays): Mensaje de commit y descripción de la solicitud de pull procedentes de un ejercicio de escritura; el parche correspondiente se incluye para contexto.
- [Haciendo que ak.mean sea diferenciable bajo JAX](/docs/cm-pr/ak-mean-jax). Mensaje de commit y descripción de la solicitud de extracción desde un ejercicio de escritura para llevar a casa, con el parche proporcionado reproducido para contexto.

### Estudios de caso
- [Diseño de Artie, un asistente de documentación basado en IA](/docs/artie-case-study): Estudio de caso técnico que analiza el diseño de las preguntas utilizadas por los modelos de IA (LLM), la seguridad de estos modelos y la arquitectura de recuperación de información (RAG).
- [Cuando el 92% puede significar cosas diferentes](/docs/sweepy/case-study): Estudio de caso de usabilidad sobre las etiquetas de puntuación, las líneas de estado y las sugerencias de uso en la interfaz de terminal de Sweepy.

Para consultar los fuentes originales en formato Markdown, visite el **[repositorio de GitHub](https://github.com/pvega62/software/tree/main/docs/raw-md-files)**.

## Flujo de trabajo de “docs como código”
- Redacción de documentos en formato Markdown y MDX utilizando VS Code y Antigravity.
- Verificación de la calidad del texto y su estilo mediante herramientas como Vale.
- Internacionalización y traducción con DeepL y Lara.
- Diagramación de arquitectura de sistemas con Mermaid.
- Redacción de documentación del producto para una herramienta de línea de comandos y su servidor MCP en cada lanzamiento.
- Control de versiones y revisión colaborativa de código con Git y GitHub.
- Exploración y validación de APIs con Postman y Swagger/OpenAPI.
- Creación de contratos OpenAPI 3.1 con esquemas compartidos y renderizado Scalable.
- Despliegue continuo con Docusaurus.

## Docusaurus: Genera sitios estáticos, barras laterales de navegación y versiones localizadas
- **VS Code**: Es la principal herramienta de edición para la creación de contenido en formato Markdown y MDX.
- **Postman**: Valida los puntos finales de las APIs y genera ejemplos de solicitudes/respuestas.
- **OpenAPI 3.1 y Scalar**: Definen el contrato de Blüdhaven Pets y lo presenta en una interfaz interactiva de tres paneles.
- **OpenAPI 3.1 y Scalar**: Define el contrato de Blüdhaven Pets y lo presenta como una referencia interactiva en tres paneles.
- **Vale**: Revisa el texto técnico para asegurarse de que cumpla con las directrices de la documentación de Google Developers.
- **Git y GitHub**: Realiza el seguimiento de los cambios en las ramas y despliega el sitio web.
- **Mermaid**: Genera diagramas de flujos de trabajo y de procesos de datos.
- **Python y MCP**: Ejecuta el motor de análisis Sweepy, así como el servidor que lo conecta con asistentes inteligentes.
- **DeepL y Lara**: Automatizan la traducción de la documentación a otros idiomas.

Cada página cuenta con un archivo en formato Markdown o MDX en el mismo repositorio; compara el resultado generado con el texto original.

> > Cada ejemplo sigue el mismo proceso: desde la investigación y redacción hasta las pruebas, la revisión y la publicación.
