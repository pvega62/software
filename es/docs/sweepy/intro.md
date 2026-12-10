# Conoce a Sweepy

> Permite buscar fuentes de empleo disponibles en distintas profesiones y países, con límites claros en cuanto al alcance del mercado.

Sweepy automatiza la búsqueda de empleo en múltiples plataformas de contratación. Con una sola comando, recopila los puestos disponibles y lee tu currículo. A continuación, evalúa cada oferta en función de tus habilidades y genera un informe diario con las posibles coincidencias.

Sweepy acepta titulos de empleo de diversas profesiones o sectores a partir de su catálogo de 23 grupos. Busca en las fuentes disponibles para tu país, y la cobertura varía según la fuente y el mercado. Sweepy no garantiza una cobertura completa del mercado laboral.

## Conoce a Alex

A lo largo de esta guía, seguirás los pasos indicados por **Alex**. Alex acaba de graduarse con una licenciatura en Ciencias Políticas y desea encontrar empleos como **asistente legal** o **paralegal** en **Nueva York City**. Nunca ha utilizado un terminal, nunca ha escrito código, y ni siquiera ha visto un archivo marcado con YAML.

Esta guía acompaña a Alex desde la configuración hasta una búsqueda de empleo automatizada. Sweepy evalúa los puestos según las habilidades de su currículum y genera un informe PDF que puede consultar cada día.

:::note
No se necesita ninguna experiencia en programación para utilizar Sweepy. Esta guía explica cada paso desde cero.
:::

## Características

Sweepy te proporciona todo lo necesario para encontrar tu próximo empleo más rápidamente:

- **Búsqueda multiplataforma**: Escanea cuatro motores integrados. JobSpy lee bolsas de trabajo generales, mientras que los lectores a nivel nacional abarcan los mercados soportados. Los lectores de sistemas de gestión de candidatos (ATS) de empleadores aceptan bolsas de trabajo específicas o listas seleccionadas opcionalmente. Las fuentes de datos sin clave devuelven el valor JSON; cuatro agregadores requieren una clave gratuita, y tres motores adicionales ofrecen más fuentes de información.
- **Descubrimiento de bolsas sin archivo semilla**: Amplía las listas de empleadores con la evidencia que ya existe: direcciones de bolsas archivadas en Wayback Machine, [urlscan.io](https://urlscan.io) y cada empresa que una búsqueda anterior confirmó. Una bolsa que responde 404 queda anotada durante siete días y se omite, así que ninguna búsqueda vuelve a sondear una bolsa muerta.
- **Búsqueda alojada en bolsas con tu propia clave**: Pide a Brave, Tavily o a tu propia instancia de SearXNG las vacantes publicadas en los dominios de las bolsas. La clave vive en el almacén de secretos de tu sistema operativo, nunca en el perfil. Tú eliges la frecuencia, y la capa no hace nada mientras no añadas una clave.
- “Sectores en lugar de una lista de títulos” selecciona uno de los 23 grupos principales de seguridad cibernética (SOC – Security Operations Center). Un sector proporciona entre 7 y 9 títulos de búsqueda, así como una lista más amplia de 32 a 53 nombres de roles. También se indica qué títulos deben excluirse y qué credenciales son requeridos por un campo específico.
- Una búsqueda fuera de los Estados Unidos abarca 42 países en nueve idiomas locales, 24 portales de empleo nacionales, 18 sitios web de Computrabajo y 19 países de Adzuna. Sweepy dirige las búsquedas de Indeed por país e incorpora los títulos de empleo específicos de cada región. También elimina los anuncios que mencionan otro país.
- **Puntuación inteligente de currículos**: Este sistema lee el archivo PDF o Word de su currículo y extrae sus habilidades. Sweepy dirige cada solicitud de empleo a la categoría correspondiente de su currículo y luego evalúa dicha solicitud según las habilidades especificadas en ese currículo. El motor funciona sin necesidad de claves de API ni servicios pagados.
- **Filtrado de enlaces rotos**: Se verifica cada publicación antes de que sea mostrada. Sweepy elimina las publicaciones cuyos enlaces devuelven un estado de “no encontrado” (soft-404) o presentan errores de conexión. Los límites de uso, los bloqueos por bots y los errores del servidor mantienen dichas publicaciones en el informe, marcadas con `unverified`.
- **Informes diarios en PDF**: Compila tus resultados en un directorio PDF de alta densidad. Por defecto, cada página contiene seis elementos («tarjetas»), con enlaces clicables, rangos salariales revelados y insignias codificadas por color. Si la vacante paga en otra moneda, la tarjeta también muestra la cifra en la tuya, con la fecha del tipo de cambio.
- La hoja de cálculo **rastreadora de procesos** (Pipeline Tracker Spreadsheet) exporta un archivo CSV con 48 columnas, que incluyen todos los campos de la información del perfil laboral, además de un extracto del texto publicado de hasta 1000 caracteres. Junto con el archivo CSV, se proporciona un archivo con el marcador JSON para su uso en otras herramientas. El archivo CSV contiene ocho columnas adicionales para el seguimiento de las solicitudes de empleo: fecha de solicitud, estado, fase de la entrevista, cantidad de la oferta, fecha de la oferta, fecha de seguimiento, contacto y notas. Sweepy conserva los datos introducidos por el usuario para futuras consultas del mismo perfil. Se puede abrir el archivo CSV en Microsoft Excel, Google Sheets o Notion. El archivo PDF ofrece una vista organizada de la información, con enlaces para presentar la solicitud. La hoja de cálculo registra todo el proceso de selección de personal, incluso aquellos puestos que exceden el límite de detalles mostrados en el archivo PDF.

## Cómo funciona

Un barrido exitoso sigue cinco etapas:

1. **Cargue su perfil.** Sweepy lee su archivo de configuración, que contiene sus títulos laborales, ubicación y la ruta a su currículo.
2. **Descubre puestos de trabajo.** Sweepy consulta las plataformas de contratación y los feeds de empleos en busca de anuncios que coincidan con los requisitos.
3. **Validar enlaces.** Sweepy verifica cada enlace y elimina los anuncios que devuelven un estado de “desaparecido”, una página de tipo 404 o un error de conexión. Los anuncios con enlaces no verificables se mantienen en el proceso, marcados con `unverified`.
4. **Coincidencias en los requisitos.** Sweepy analiza tu archivo de currículo en formato PDF o Word y calcula un porcentaje de coincidencia ponderado para cada puesto de trabajo.
5. **Generar informes.** Sweepy compila los resultados en un PDF con formato estilizado o los exporta en formato CSV o JSON.

**Diagrama**

```mermaid
flowchart TD
    A["Cargar el perfil, los títulos de los empleos, la ubicación y la ruta del currículo."] --> B["Descubrir las plataformas de contratación y los flujos de empleos disponibles."]
    B --> C["Validar los enlaces."]
    C -->|gone, soft-404, or error| D["Eliminar el anuncio."]
    C -->|Que el anuncio siga siendo visible.| E["Continuar publicando anuncios."]
    C -->|Límite de uso; bloqueo por bot; código de error 5xx.| F["Continuar publicando anuncios, aunque estén marcados como no verificados."]
    E --> G["Evaluar si las palabras clave del currículo coinciden con las del anuncio."]
    F --> G
    G --> H["Generar informes en formato PDF o CSV."]
```

**ASCII**

```text title="ASCII diagrama"
 [Load profile]
   job titles, location, resume path
        |
        v
 [Discover roles]
   hiring platforms and job feeds
        |
        v
 [Validate links]
        |
        +--> gone, soft-404, or error ---- drop posting
        |
        +--> reachable ------------------- keep posting
        |
        +--> rate limit, bot block, 5xx -- keep it, marked unverified
        |
        v
 [Score matches]
   resume keywords against the posting
        |
        v
 [Generate reports]
   PDF, CSV, JSON
```

## Limitaciones

Sweepy abarca de forma intencional una franja estrecha del mercado laboral. Se combina con un modelo de lenguaje a través del servidor [Model Context Protocol (MCP)](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md), y el modelo se encarga de gestionar los parámetros predeterminados del sistema. Cuando el asistente “Solo” y las columnas relacionadas con MCP muestran el mismo comportamiento, la limitación afecta a ambas versiones de Sweepy.

| Limitación | Solo disponible a través del asistente (wizard) | Con el servidor MCP | Solución alternativa (workaround) |
|---|---|---|---|
| Puntuación de coincidencias | Cuenta las palabras clave compartidas entre tu currículo y el anuncio. La tarjeta muestra `KEYWORD OVERLAP`. | `submit_judgments` establece su propio porcentaje, y la tarjeta muestra `MATCH`. El modelo evalúa el currículo de la misma manera que lo haría un sistema de seguimiento de candidatos. | Aumenta el valor de `resume.keywords_weight` desde la pestaña **Ajustes de barrido** y agrega grupos manualmente con `resume.synonyms`. El asistente deja los sinónimos para que los utilices tú mismo. |
| Salario y beneficios | Imprime el rango salarial revelado, que se obtiene de los campos estructurados de la información del consejo de administración o del texto publicado. Los beneficios siempre se indican como `Not disclosed`. | `submit_judgments` puede representar cualquiera de esos dos valores. | Llene las columnas `comp` y `benefits` en su archivo de exportación en formato CSV. |
| Insignias y formato de la aplicación | Infiere si se trata de Amber o Slate a partir de una lista fija de palabras clave contenida en el motor del juego. | `submit_judgments` sobrescribe ambos campos. | Compruebe la información contenida en el distintivo con el contenido publicado en tiempo real antes de confiar en ella. |
| Resúmenes, requisitos y consejos de solicitud | Extrae el texto del anuncio y lo compara con tu currículo. | `submit_judgments` los reescribe, y `render_report` acepta un conjunto de instrucciones personalizado (playbook). | Edita los campos en tu archivo CSV o JSON para exportarlos. |
| Texto del currículo | Lee la capa de texto de los archivos PDF y Word. Un escaneo no devuelve ningún resultado para puntuar. | El modelo lee el escaneo y analiza las habilidades incluidas en él. | Incluya sus habilidades dentro de `resume.must_have_skills`. El paso relativo a las habilidades esenciales cubre este punto. |
| Cobertura | Lee los contenidos de diez empleadores, veintiuno foros nacionales, seis fuentes de datos sin necesidad de clave y cuatro herramientas de agregación que requieren clave, a través de cuatro motores integrados. Los motores adicionales permiten acceder a otros 49 foros. | `import_jobs` permite agregar información sobre puestos de trabajo desde cualquier fuente. | Puede agregar líneas de referencia en `data/sources/` o especificar nombres de foros en `sources.<reader>`. |
| Fuentes de datos sobre empleos | Están desactivados hasta que los active. Cada fuente de contenido (feed) muestra hasta 25 publicaciones por título correspondientes a los últimos 3 días. | Mismo interruptor. | Cambie el estado de un sitio que se encuentra bajo `sources.jobspy` a `glassdoor`, o viceversa. |
| Pago en otra moneda: | Se pueden elegir las opciones `$`, `€` o `£`, además de USD, EUR, GBP, CAD y AUD. Cualquier otra moneda se considera como `USD`; además, el uso de un punto como separador de miles deja el campo en blanco. | Utiliza el mismo analizador de datos (parser). | Lea la columna `currency` antes de confiar en los valores indicados; si no desea utilizar esa opción, seleccione `min_salary` y clasifique los resultados según su puntuación. |
| Títulos y filtros en otro idioma | Los títulos locales se muestran a través de un bloque específico para ocho idiomas. Los filtros de horario, programación y credenciales solo coinciden con los términos en inglés. | Mismos límites. | Establezca el valor «`search.locale`» y escriba los términos que realmente se utilizan en los anuncios locales. |
| Comprobaciones de enlaces | Un error de conexión elimina la publicación. | Mismo. | Mantén la exportación con el marcador JSON y revisa nuevamente tus principales objetivos en el sitio web de la empresa. |
| Longitud del PDF | Limita el tamaño del PDF a 24 páginas y indica el número total de páginas en la primera página. | Lo mismo. | Establece el valor `report.max_cards`; si se utiliza 0, se elimina este límite, y los archivos CSV y las exportaciones con JSON mostrarán todas las funciones disponibles. |
| Fragilidad del raspador | Se produce un corte en el servicio cuando una plataforma cambia sus condiciones de uso o aumenta los límites de velocidad de sus servicios. | Same. | Ejecute con `--debug` y luego con `--logs` para listar los errores de origen. Un error de origen nunca detiene el proceso de análisis. |

## Hoja de ruta del guía

Esta guía explica paso a paso seis etapas.

1. **Instale** Sweepy en su ordenador. Consulte [Instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md).
2. Configure un perfil de búsqueda de empleo personalizado, similar al perfil de Alex como asistente legal en Nueva York. Consulte [Configuración de Sweepy](https://pvega62.github.io/software/es/docs/sweepy/setup.md).
3. Ejecute su primera tarea automatizada de limpieza de datos y observe cómo funciona. Consulte [Primera limpieza](https://pvega62.github.io/software/es/docs/sweepy/first-sweep.md).
4. Lea su informe PDF personalizado y comprenda las puntuaciones de coincidencia, las insignias y las estrategias de solicitud. Consulte [Comprender los resultados](https://pvega62.github.io/software/es/docs/sweepy/understanding-results.md).
5. **Elige un campo** del catálogo de los 23 sectores y omite la lista de títulos. Consulta [Sectores laborales](https://pvega62.github.io/software/es/docs/sweepy/reference/sectors.md).
6. **Buscar en el extranjero** utilizando las configuraciones adecuadas para un mercado fuera de los Estados Unidos. Consulte [Precauciones relativas al idioma local](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md).

:::tip[Dónde vive Sweepy]
Sweepy es de código abierto. Puedes leer el [código fuente](https://github.com/pvega62/sweepy), informar sobre problemas en la plataforma en [Issues](https://github.com/pvega62/sweepy/issues) o descargar un archivo ZIP desde las [versiones disponibles](https://github.com/pvega62/sweepy/releases). GitHub te permite acceder a todos estos recursos sin necesidad de cuenta.
:::
