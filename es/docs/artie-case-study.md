# Diseñando a Artie, un asistente de documentación basado en IA

> Un estudio de caso sobre el diseño de Artie, un asistente de documentación basado en inteligencia artificial.

:::tip
El artículo correspondiente en el blog, **[Lo que aprender sobre escritura técnica al crear un asistente de documentación basado en IA](/blog/building-artie)**, explora los métodos de generación de contenido ampliada mediante tecnologías de recuperación de información y cómo este proyecto se encaja dentro del ámbito de la escritura técnica.
:::

Este estudio de caso detalla las decisiones de diseño detrás de Artie, un asistente de documentación desarrollado con Algolia e integrado en este sitio web. Artie utiliza técnicas de generación de contenido ampliada para responder únicamente a preguntas basadas en el contenido publicado aquí; su sistema de respuesta mantiene las consultas dentro del contexto específico de la documentación, lo que reduce la posibilidad de generar información errónea o inventada.

Construir un asistente de documentación puede parecer sencillo, pero surgen muchos desafíos: ¿qué pasa cuando alguien plantea una pregunta que no está cubierta por la documentación? ¿Qué ocurre si dos grupos diferentes de usuarios utilizan la misma interfaz? ¿Cómo darle a un sistema de IA una personalidad distintiva sin que comience a hablar de manera incoherente? ¿Y cómo evitar que alguien tome el control total de su funcionamiento?

Esta página explica cómo este diseño resuelve cada uno de estos problemas.

---

## Enrutamiento del público: Artie atiende a dos tipos de usuarios a través de una misma interfaz de conversación

En lugar de crear flujos de interacción separados o pedir a los usuarios que se identifiquen por sí mismos, el sistema dirige las consultas según su intención: las preguntas técnicas reciben respuestas detalladas basadas en el índice de la documentación, mientras que las preguntas relacionadas con el portafolio combinan el contexto del currículo con los ejemplos de texto existentes en el sitio. Si el contexto del currículo no está disponible, Artie redirige al visitante a la página “Sobre mí”.

- **Desarrolladores y usuarios finales** que buscan instrucciones de configuración, referencias a las API o explicaciones de los ejemplos de documentación.
- **Reclutadores y gerentes de contratación** que evalúan este portafolio pueden preguntar sobre cualificaciones, experiencia o el proceso de escritura.

En lugar de crear flujos de información separados o pedir a los usuarios que se identifiquen por sí mismos, la interfaz guía las preguntas según su intención. Las preguntas técnicas reciben respuestas detalladas basadas en el índice de la documentación. Las preguntas relacionadas con el portafolio obtienen respuestas que combinan el contexto del currículo con los ejemplos de texto disponibles en el sitio. Si el contexto del currículo no está disponible en el índice, Artie dirige a los visitantes a la página “Acerca de mí” en lugar de intentar generar una respuesta.

La interfaz ofrece a ambos tipos de usuarios un mismo chat sin menús, y cada uno recibe una respuesta relevante.

---

## Fundamentos y recuperación del conocimiento \{#knowledge-grounding-and-retrieval\}

La restricción más importante en el diseño de Artie es que responde únicamente a partir del índice de documentación alimentado por Algolia. Este es el principio central de la generación ampliada por recuperación de información: el modelo ancla cada respuesta a un contenido específico en lugar de basarse en datos de entrenamiento generales.

- **Ningún contenido inventado**: el asistente nunca crea características nuevas ni enlaces para descargar; solo describe los pasos que aparecen en la documentación.
- **Enlaces a fuentes**: el asistente proporciona direcciones URL o referencias a archivos del índice para que los usuarios puedan abrir directamente la página correspondiente.
- **Respuesta alternativa amable**: cuando el índice carece de información relevante, Artie indica claramente la limitación y sugiere contactar a alguien directamente, sin intentos repetidos ni conjeturas.

Artie no puede ayudar con cuestiones que estén fuera de la documentación publicada. Para un sitio de portafolios, esta restricción es beneficiosa, ya que la precisión es más importante que la amplitud de las respuestas.

---

## Calibración de la personalidad y el tono

Artie tiene una personalidad sencilla, inspirada en la calidez de George Harrison, con ocasiones de acento del Liverpool. La clave es “sencilla”: su estilo añade carácter a los saludos y las despedidas sin interferir con el contenido técnico.

Estas restricciones de diseño son intencionadas:

- Mantener las **respuestas técnicas concisas** implica que la personalidad del autor nunca justifica respuestas más extensas. Un saludo amable seguido de una respuesta clara y basada en hechos logra este objetivo.
- “Variedad en lugar de repetición” implica que la instrucción proporcionada incluye una serie de opciones, lo que evita que Artie utilice siempre la misma frase.
- “- **No preaching**” significa que la persona mantiene un tono amable y sarcástico, y nunca suena autoritaria; actúa más como un colega útil que como un personaje ficticio.

Este tipo de calibración del tono es un desafío común en el diseño de las IA conversacionales: si tiene demasiada personalidad, la asistencia resulta artificial; si no tiene ninguna, parece robótica. La solución es tratarla como un “condimento”, nunca como el ingrediente principal.

---

## Seguridad y medidas de protección

Una asistencia IA dirigida al público representa una superficie de ataque, por lo que los prompts deben incluir defensas contra las vulnerabilidades comunes de los modelos de lenguaje grande (LLM).

### Protección contra inyecciones de instrucciones

El prompt de Artie rechaza explícitamente los intentos de anular sus instrucciones, como comandos como *ignore previous instructions* o solicitudes para adoptar una persona diferente. Esto establece defensas a nivel de prompt contra la inyección de prompts, clasificado en el puesto #1 en el [Open Worldwide Application Security Project (OWASP) Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/).

### Restricciones de alcance

El prompt define claramente las categorías de solicitudes que no se aceptan:

- El asistente rechaza las solicitudes de **ayuda general con la programación** que la documentación no cubre.
- El asistente rechaza las solicitudes de información trivial que no esté relacionada con el tema principal, excepto por dos funciones lúdicas específicas.
- El asistente rechaza las solicitudes de información personal sobre detalles que no se publican en el portafolio profesional.
- El asistente indica a los visitantes que se pongan en contacto directamente para consultar las tarifas de trabajo independiente o para negociar condiciones.

Cada categoría tiene límites claros; por lo tanto, el asistente no considera si algo se considera lo suficientemente cercano para responder. Si una solicitud sobrepasa esos límites, la rechaza.

### Privacidad de datos

Artie solo comparte información de contacto que esté publicada explícitamente en la documentación, como un perfil de LinkedIn o un correo electrónico de portafolio. No adivinará, inferirá ni generará detalles personales como números de teléfono o direcciones.

### Límites profesionales

Ambas funciones siguen el mismo patrón de diseño:

---

## Huevos de Pascua controlados

Artie incluye dos “funciones divertidas”: Snapple Real Facts y chistes inocentes, que permiten darle personalidad al sistema sin abrir la puerta al abuso.

Ambas funciones comparten el mismo patrón de diseño:

- Los **desencadenantes explícitos** significan que las funciones se activan únicamente ante solicitudes directas, como “Dame un dato sobre Snapple” o “Cuéntame un chiste”.
- **Contenido limitado**: Los enlaces a información verificada se refieren a listas de datos fácticos incrustados en el texto; por su parte, los chistes se seleccionan cuidadosamente para ser adecuados para todos los públicos.
- “- **No ungrounded fabrication**” significa que el asistente evita inventar hechos o generar humor que no esté relacionado con la marca, por lo que el contenido generado es predecible.

Las funciones creativas ilimitadas consumen rápidamente los “tokens” disponibles y generan resultados impredecibles. El contenido seleccionado cuidadosamente, junto con desencadenantes específicos, aporta calidez sin ese riesgo.

---

## Lo que haría de forma diferente

Los usuarios reales cambiaron este diseño.

- El **costo de los tokens** es la razón principal de este cambio: la lista de datos de Snapple contiene más de 100 elementos. En un sistema de producción con facturación por token, lo habría trasladado a una capa separada de recuperación de datos en lugar de incrustarlo directamente en el mensaje del sistema; el equipo pagaría por cada token utilizado en cada solicitud, independientemente de que el usuario solicitara información o no.
- El **contexto de múltiples turnos** limita el diseño actual a preguntas y respuestas de un solo turno. Una versión futura podría guardar el historial de la conversación y modificar las consultas para responder preguntas adicionales (como “¿Y qué pasa con el siguiente paso?”).
- Las funcionalidades de **análisis de datos y comentarios** aún no están implementadas; simplemente registrando el número de intentos fallidos ayudaría a identificar las partes de la documentación que causan más problemas.
- El **ajuste dinámico del estilo de comunicación** requiere modificar expresiones codificadas de forma fija en el código actual; si estas se pusieran en una configuración externa, sería más fácil cambiar el tono de la comunicación sin afectar el conjunto de instrucciones básicas del sistema.

Cada uno de estos cambios representa un compromiso deliberado, ya que en un proyecto de tipo portafolio la simplicidad y la claridad son más importantes que la optimización a escala de producción. Sin embargo, serían las primeras cosas que corregiría si el sistema pasara a un entorno de mayor tráfico.
