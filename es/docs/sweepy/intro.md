# Introducción a Sweepy

> Descubre cómo Sweepy automatiza tu búsqueda de empleo en Greenhouse, Ashby, Lever, Workable y muchas otras plataformas.

Sweepy automatiza tu búsqueda de empleo en numerosas plataformas de contratación. Con un solo comando, recopila las ofertas disponibles y analiza tu currículum. A continuación, Sweepy evalúa cada oferta en función de tus habilidades y elabora un informe diario de coincidencias.

Sweepy se adapta a tu trayectoria profesional mediante un archivo de configuración. Elige títulos como Paralegal, Analista o Coordinador.

## Conoce a Alex

A lo largo de esta guía, seguirás los pasos de **Alex**. Alex acaba de graduarse en Ciencias Políticas y quiere encontrar puestos de **asistente jurídico** y **auxiliar jurídico** en **Nueva York**. Alex nunca ha utilizado un terminal, ni ha escrito código, ni _siquiera ha visto un archivo YAML_.

Esta guía os guiará a ti y a Alex desde la configuración hasta una búsqueda de empleo totalmente automatizada. Sweepy puntúa las ofertas que mejor se ajustan a un currículum real y crea un directorio en PDF que puedes utilizar a diario.

:::note
No necesitas ninguna experiencia en programación para utilizar Sweepy. Esta guía explica cada paso desde cero.
:::

## Características

Sweepy te ofrece todo lo necesario para encontrar tu próximo puesto más rápido:

- **Búsqueda multiplataforma**: rastrea Greenhouse, Ashby, Lever y Workable, cuatro sistemas de seguimiento de candidatos que albergan bolsas de empleo públicas. También lee la bolsa de empleo de Built In NYC y, una vez que las actives, los feeds de LinkedIn, Indeed, Glassdoor y ZipRecruiter.
- **Puntuación inteligente de currículums**: lee tu currículum en formato PDF o Word y extrae tus habilidades. Sweepy asigna cada oferta a una categoría de currículum y, a continuación, la puntúa en comparación con el currículum correspondiente a esa categoría. El motor funciona sin claves API ni servicios de pago.
- **Filtrado de enlaces rotos**: comprueba cada oferta antes de que la veas. Sweepy descarta una oferta cuando el enlace devuelve un estado de «página no encontrada», una página de error 404 suave o un error de conexión. Los límites de frecuencia, los bloqueos de bots y los errores de servidor mantienen la oferta en tu informe, marcada como `unverified`.
- **Los informes diarios en PDF**: recopilan tus resultados en un directorio PDF de alta densidad. Cada página contiene seis fichas por defecto, con enlaces en los que se puede hacer clic, rangos salariales revelados e insignias codificadas por colores.
- **Hoja de cálculo de seguimiento del proceso de selección**: exporta un archivo CSV con todos los campos de las fichas, además de un extracto de la oferta de 1.000 caracteres, junto con un archivo JSON para otras herramientas. El CSV termina con columnas de seguimiento de la oferta de empleo que incluyen la fecha de solicitud, el estado, la fase de la entrevista, la oferta, la fecha de seguimiento, el contacto y las notas. Sweepy conserva los valores que introduzcas en posteriores barridos del mismo perfil. Abre el archivo CSV en Microsoft Excel, Google Sheets o Notion. El PDF ofrece una lectura ordenada con enlaces en los que se puede hacer clic para presentar la solicitud. La hoja de cálculo registra todo el proceso de selección, incluidos los puestos que superan el límite de la ficha del PDF.

## Cómo funciona

Un barrido satisfactorio sigue cinco etapas:

1. **Carga tu perfil.** Sweepy lee tu archivo de configuración, que contiene tus puestos de trabajo, ubicación y ruta al currículum.
2. **Descubre puestos.** Sweepy consulta las plataformas de contratación y los canales de ofertas de empleo en busca de anuncios que coincidan.
3. **Validar enlaces.** Sweepy comprueba cada enlace y descarta las ofertas que devuelven un estado de «página no encontrada», una página «soft-404» o un error de conexión. Las ofertas con enlaces no verificables permanecen en el proceso, marcadas como `unverified`.
4. **Calcular la puntuación de las coincidencias.** Sweepy analiza tu currículum en formato PDF o Word y calcula un porcentaje de coincidencia ponderado para cada puesto.
5. **Generar informes.** Sweepy recopila los resultados en un PDF con formato y los exporta a CSV o JSON.

**Diagram**

```mermaid
flowchart TD
    A["Cargar perfil<br/>puestos de trabajo, ubicación, ruta al currículum"] --> B["Descubrir puestos<br/>plataformas de contratación y fuentes de empleo"]
    B --> C["Validar enlaces"]
    C -->|no encontrada, soft-404 o error| D["Descartar oferta"]
    C -->|accesible| E["Mantener oferta"]
    C -->|límite de frecuencia, bloqueo de bot, 5xx| F["Mantener oferta, marcada como no verificada"]
    E --> G["Puntuar coincidencias<br/>palabras clave del currículum con la oferta"]
    F --> G
    G --> H["Generar informes<br/>PDF, CSV, JSON"]
```

**ASCII**

```text title="Diagrama ASCII"
 [Cargar perfil]
   puestos de trabajo, ubicación, ruta al currículum
        |
        v
 [Descubrir puestos]
   plataformas de contratación y fuentes de empleo
        |
        v
 [Validar enlaces]
        |
        +--> no encontrada, soft-404 o error ---- descartar oferta
        |
        +--> accesible -------------------------- mantener oferta
        |
        +--> límite de frecuencia, bot, 5xx ----- mantener, marcada como no verificada
        |
        v
 [Puntuar coincidencias]
   palabras clave del currículum con la oferta
        |
        v
 [Generar informes]
   PDF, CSV, JSON
```

## Limitaciones

Sweepy abarca, por diseño, un segmento reducido del mercado laboral. Si se combina con un modelo de lenguaje a través del [servidor del Protocolo de Contexto del Modelo (MCP)](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md), el modelo se encarga de las tareas mecánicas predeterminadas. Cuando el asistente Solo y las columnas del MCP muestran el mismo comportamiento, la limitación afecta a ambas versiones de Sweepy.

| Limitación | Asistente Solo | Con el servidor MCP | Solución alternativa |
|---|---|---|---|
| Puntuaciones de coincidencia | Cuenta las palabras clave compartidas entre tu currículum y la oferta de empleo. La ficha muestra `KEYWORD OVERLAP`. | `submit_judgments` establece su propio porcentaje, y la ficha muestra `MATCH`. El modelo puntúa el currículum analizado de la misma forma que lo hace un sistema de seguimiento de candidatos. | Aumenta `resume.keywords_weight` desde el mosaico **Configuración de Sweep** y añade manualmente los grupos `resume.synonyms`. El asistente te deja a ti la tarea de añadir los sinónimos. |
| Salario y prestaciones | Muestra un rango salarial divulgado, extraído de los campos estructurados del tablón o del texto de la oferta. Las prestaciones siempre aparecen como `Not disclosed`. | `submit_judgments` proporciona cualquiera de los dos valores. | Rellena las columnas `comp` y `benefits` en tu exportación CSV. |
| Distintivos y formato de la solicitud | Deduce Amber o Slate a partir de una lista fija de palabras clave del motor. | `submit_judgments` anula ambos campos. | Comprueba la insignia con la oferta actual antes de darla por buena. |
| Resúmenes, requisitos y consejos para la solicitud | Extrae el texto de la oferta y lo compara con tu currículum. | `submit_judgments` los reescribe, y `render_report` acepta un manual de estrategias personalizado. | Edita los campos en tu exportación CSV o JSON. |
| Texto del currículum | Lee la capa de texto de los archivos PDF y Word. Un escaneo no devuelve nada que puntuar. | El modelo lee el escaneo mediante visión artificial y introduce las habilidades. | Enumera tus habilidades en `resume.must_have_skills`. El paso «Habilidades imprescindibles» del asistente se encarga de esto. |
| Cobertura | Consulta 41 tableros de empresas específicas, además de 5 categorías de Built In NYC. | `import_jobs` añade puestos de cualquier origen. | Añade fuentes a `sources.greenhouse.boards`, `sources.ashby.orgs`, `sources.lever.companies` o `sources.workable.slugs`. |
| Fuentes de empleo | Desactivadas hasta que las habilites. Cada fuente devuelve hasta 25 ofertas por título de los últimos 3 días. | El mismo interruptor. | Activa o desactiva un sitio en `sources.jobspy`, como `glassdoor`. |
| Comprobación de enlaces | Un error de conexión elimina la oferta. | Lo mismo. | Conserva la exportación JSON y vuelve a comprobar tus principales objetivos en la web de la empresa. |
| Longitud del PDF | Limita el PDF a 24 fichas. | Lo mismo. | Configura `report.max_cards`. Un valor de 0 elimina el límite, y tus exportaciones CSV y JSON incluirán todos los puestos. |
| Fragilidad del rastreador | Deja de funcionar cuando un portal cambia su código o endurece sus límites de frecuencia. | Igual. | Ejecútalo con `--debug` y, a continuación, con `--logs`, para ver los errores de las fuentes. Un error de fuente nunca detiene un barrido. |

## Hoja de ruta de la guía

Esta guía te guía a través de cuatro pasos:

1. **Instala** Sweepy en tu ordenador. Consulta [Instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md).
2. **Configura** un perfil personalizado de búsqueda de empleo, como el perfil de asistente jurídico de Alex en Nueva York. Consulta [Configuración de Sweepy](https://pvega62.github.io/software/es/docs/sweepy/setup.md).
3. **Ejecuta** tu primera búsqueda automatizada de empleo y observa cómo funciona. Consulta [Primera búsqueda](https://pvega62.github.io/software/es/docs/sweepy/first-sweep.md).
4. **Lee** tu informe PDF personalizado y comprende las puntuaciones de coincidencia, las insignias y las estrategias de solicitud. Consulta [Cómo interpretar los resultados](https://pvega62.github.io/software/es/docs/sweepy/understanding-results.md).

:::tip[Dónde se encuentra Sweepy]
Sweepy es de código abierto. Lee el [código fuente](https://github.com/pvega62/sweepy), informa de un tablero defectuoso en [Issues](https://github.com/pvega62/sweepy/issues) o descarga un archivo ZIP desde [Versiones](https://github.com/pvega62/sweepy/releases). GitHub te permite acceder a las tres opciones sin necesidad de tener una cuenta.
:::
