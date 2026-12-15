# Referencia para desarrolladores de Sweepy

> Asigne cada etapa del proceso de trabajo (pipeline) de Sweepy al módulo que la ejecuta, y luego revise la lista de módulos, sus dependencias y las versiones de Python compatibles con ellos.

Sweepy funciona como un pequeño proyecto en Python que utiliza un motor de ejecución sencillo y directo. Esta página asigna cada etapa del proceso a su correspondiente módulo, lo que te permite saber dónde realizar los cambios necesarios.

## Público objetivo

Lea esta página si tiene intenciones de modificar el código de Sweepy o agregar una nueva fuente de empleos. Los revisores pueden utilizarla como guía para evaluar las solicitudes de cambios. Esta información abarca únicamente aspectos internos del sistema, como los módulos utilizados, las dependencias y las versiones de Python.

:::tip
Si deseas ejecutar las operaciones de limpieza (sweep), ignora esta página. Comienza por [Instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md).
:::

## Etapas y módulos del pipeline

`swee.py` ejecuta cinco etapas en orden. La terminal muestra cada etapa como `[1/5]` hasta `[5/5]`.

| Etapa | Módulo | Qué hace |
|:------|:-------|:-------------|
| 1. Cargando perfil | `engine/config.py` | Carga y valida tu perfil. El asistente dentro de este mismo módulo lo genera automáticamente. |
| 1. Resolución de la ubicación | `engine/countries.py`, `engine/locations.py` | Lee el país a partir de `search.country` o del nombre de la localidad, y luego crea el filtro de área basado en las localidades que has especificado, el radio y el registro geográfico. |
| 1. 1. Títulos de planificación | `engine/sectors.py`, `engine/locales.py` | Convierte los valores `search.sectors` en consultas y títulos de reconocimiento, y luego agrega los títulos locales correspondientes al país del perfil. |
| 2. Descubriendo funciones | `engine/discovery.py` | Ejecuta los motores habilitados y clasifica cada plataforma. |
| 2. Lectura de foros de empleadores | `engine/sources/` | Recupera los foros de empleadores especificados, o una lista inicial opcional si `sources.seed_lists.enabled` es verdadero. |
| 2. Exámenes nacionales | `engine/sources/locale_boards.py` | El registro nacional de tableros: las reglas del país, la puerta de acceso regional, los analizadores por tablero y el único `LOCALE_SITES` tabla en la que se registra cada lector. informo |
| 2. Buscar anfitriones de foros | `engine/site_search.py` | Convierte los títulos de los perfiles en `site:` búsquedas en Brave, Tavily o tu propio SearXNG, al ritmo que hayas elegido y almacenadas en caché durante un día. Lee tus credenciales a través de `engine/secrets.py`. |
| 2. Servicios de lectura de datos | `engine/adapters/keyed_api_adapter.py` | Consultas a Adzuna, Jooble, USAJobs y Findwork a través de sus claves de variable de entorno. |
| 2. Procesamiento de datos para eliminar duplicaciones | `swee.py` | Fusiona los resultados en una única información por cada enlace de empleo. |
| 2. Filtrado por lugar | `engine/locations.py` | Aplica el filtro de país y el filtro de área. `unknown_location` determina las filas que no se pueden leer. |
| 2. Recuperación de los cadáveres que faltan | `engine/backfill.py` | Lee el texto de la publicación de los roles principales que llegaron sin él, delimitado por `backfill_limit`. Además, recopila los enlaces a los ATS de las empresas a los que apunta cada página, para la recopilación de datos del inquilino. |
| 2. Cómo anunciar que una placa ha dejado de funcionar | `engine/board_health.py` | Registra un tablero que respondió 404 o 410 durante siete días y almacena los rendimientos de enrutamiento por tablero (`routing_yields.json`). Un 403, un 429 o un tiempo de espera agotado nunca retira un tablero. |
| 2. Enrutamiento de tableros compartidos | `engine/routing.py` | Asigna a cada tablero compartido un propietario a partir de rendimientos aprendidos y planifica complementos acotados cuando un propietario no devuelve nada o alcanza un 429. |
| 2. Ampliar las listas de la junta | `engine/board_discovery.py` | Busca posibles inquilinos en el índice Wayback CDX, en urlscan.io, en la página de clientes de Ashby y entre los nombres de las empresas que hay en el disco. `swee.py --discover-boards` lo lleva. |
| 2. Filtrado por turno y credenciales | `engine/filters.py` | Se elimina un anuncio solo cuando el perfil establece los términos requeridos; se retira el filtro si este haría que la lista de anuncios quedara vacía. |
| 3. 3. Validación de URL | `engine/validator.py` | Comprueba cada enlace mediante una solicitud de tipo HTTP `HEAD` y, como alternativa, utiliza una solicitud de tipo `GET`. Además, elimina los contenidos que ya no son relevantes (es decir, los “postings” obsoletos). |
| 4. Calificación de los currículos | `engine/scorer.py` | Extrae términos de los anuncios y de los currículos para luego realizar la calificación | `0.6 * job_cover + 0.4 * resume_cover`. Etiqueta los anuncios que requieren respuestas escritas.
| 5. Enrutamiento de las pistas del resumen musical | `engine/enrich.py` | Se elige la pista que presenta la mayor coincidencia en sus elementos («términos») y se le asigna el color correspondiente al distintivo asociado. |
| 5. Tarjetas enriquecedoras | `engine/enrich.py` | Crea resúmenes de tarjetas, líneas de remuneración y textos de propina personalizados. Además, convierte un precio en moneda extranjera a la moneda del perfil mediante `engine/currency.py`. |
| 5. PDF de tarjetas por defecto | `engine/report.py` | Renderiza el diseño de las tarjetas, con seis tarjetas por página por defecto, y devuelve el número de páginas. |
| 5. PDF de tabla heredada | `engine/pdf_builder.py` | Renderiza el diseño de la tabla cuando tu perfil establece `report.style: legacy`. |
| 5. Exportación de datos | `engine/exporter.py` | Escribe las 48 columnas del archivo CSV y el archivo generado por JSON, en el mismo orden. Rasteriza las imágenes PNG de las páginas a petición. |
| 5. Seguimiento de empleos | `engine/tracking.py` | Agrega las ocho columnas de seguimiento y lee los datos exportados anteriormente para que los valores introducidos se mantengan. |
| 5. Enlaces de transferencia | `engine/handoff.py` | Crea un enlace de búsqueda prellenado para cada canal bloqueado. |
| 5. Horario de generación de informes | `engine/timefmt.py` | Aplica la configuración `export.timezone` al nombre del archivo de informe. |

`engine/session.py` Almacena la información de las tarjetas según el protocolo Model Context Protocol (MCP); mantiene las tarjetas en un mapa seguro para múltiples procesos, indexadas por un hash único de cada enlace de trabajo.

### Dónde realizar cambios

| Donde deseas modificar algo | Comienza aquí. |
|:-------------------|:---------|
| Fuente del empleo o su punto final | `engine/sources/`; las listas de inicio en `data/sources/` son complementos optativos. |
| Una nueva plataforma nacional | `engine/sources/locale_boards.py` y `LOCALE_SITES` |
| Ruta de envío de datos o nombre de lugar | `engine/countries.py` y `engine/locations.py` |
| Sector, alias o exclusión | `data/sectors/` y `engine/sectors.py` |
| Títulos de empleos locales | `data/sectors/*.yaml`, luego `engine/locales.py` |
| Términos relacionados con turnos laborales o credenciales | `engine/filters.py` |
| Cómo se compara la calidad de las candidaturas | `engine/scorer.py` |
| Qué muestra cada tarjeta | `engine/enrich.py`, luego `engine/report.py` |
| Cómo se verifican los enlaces | `engine/validator.py` |
| Cómo se almacena una credencial de búsqueda | `engine/secrets.py` (la tienda) y `engine/site_search.py` (la llamada del proveedor) |
| El `site:` texto de la consulta o los administradores del foro | `engine/site_search.py`, y luego `engine/config.py` para el asistente |
| A qué equivale un precio en moneda extranjera | `engine/currency.py`; la instantánea es `data/fx/rates.json` |
| ¿Qué foros se consideran activos? | `engine/board_health.py`, `data/sources/<platform>_dead.txt` y `data/sources/routing_yields.json` |
| Una opción de línea de comandos | `swee.py` |
| Una herramienta basada en MCP | `server.py` |

:::tip
`server.py` Importa los mismos módulos que la herramienta de línea de comandos; prueba la ruta correspondiente después de cualquier cambio en los módulos, ya que una corrección puede afectar ambos puntos de entrada.
:::

## Referencia de módulos

### Puntos de entrada

| Módulo | Propósito |
|:-------|:--------|
| `swee.py` | Orquestador principal y punto de entrada en la línea de comandos (`argparse`) para el proceso de cinco etapas. |
| `server.py` | Servidor del Protocolo de Contexto de Modelo (`stdio`) que pone las herramientas del motor a disposición de los asistentes de IA. `get_jobs` devuelve el texto del currículum analizado para que el asistente evalúe el documento, no la lista de palabras clave del perfil. |

### Módulos del motor

| Módulo | Propósito |
|:-------|:--------|
| `engine/config.py` | Asistente interactivo, más procesos de carga y validación. |
| `engine/discovery.py` | Orquestación de scrapers para cada motor, detección de sistemas de seguimiento de candidatos (ATS, por sus siglas en inglés) y deduplicación de datos. |
| `engine/validator.py` | Enlace para verificar el tiempo de actividad del servidor, con detección de errores tipo 404 (soft-404). Los enlaces que no se puedan verificar se mantienen activos durante el proceso. |
| `engine/scorer.py` | Reanuda la extracción de términos, el cálculo del porcentaje de coincidencia (`0.6 * job_cover + 0.4 * resume_cover`), el etiquetado de los datos y la puntuación de cada pista. |
| `engine/enrich.py` | Enriquecimiento de la información de las tarjetas para resúmenes, compensaciones, seguimiento de rutas y consejos personalizados. |
| `engine/session.py` | Almacén de tarjetas seguro para múltiples usuarios (thread-safe), con identificadores estables para el flujo de trabajo basado en el sistema MCP. |
| `engine/report.py` | Diseño predeterminado de la tarjeta en formato PDF, delimitado por `report_limit`; el tamaño es el más pequeño entre `max_postings` y `max_cards`. Tanto la línea de registro del proceso de limpieza como la puerta de evaluación de MCP hacen referencia a `report_limit`. |
| `engine/pdf_builder.py` | PDF con diseño de tabla heredado para `report.style: legacy`. |
| `engine/exporter.py` | Exportaciones en formato CSV y JSON, además de la rasterización de los archivos PDF de los informes en formato PNG. El sistema clasifica los roles una vez y envía esa lista a cada herramienta de exportación; incluso si no se solicita ningún archivo, el sistema genera todos los que se han pedido. |
| `engine/tracking.py` | Columnas de seguimiento y datos de las exportaciones anteriores. |
| `engine/docx.py` | Conversión de los archivos DOCX a formato PDF utilizando los valores `python-docx` y `reportlab`; además, se proporciona una opción alternativa basada en el software Microsoft Word. |
| `engine/documents.py` | Envío de documentos para el convertidor `--convert`, que soporta formatos como DOC, texto, Markdown y PDF. |
| `engine/logging.py` | Registros de depuración para activar (opt-in) bajo `logs/`. |
| `engine/cache.py` | Caché de datos extraídos de SQLite, organizada por consulta y motor utilizado; tiene una vigencia de una hora. |
| `engine/circuit_breaker.py` | Cuenta los errores consecutivos en el código fuente y pausa las llamadas durante un período de espera (cooldown). |
| `engine/engine_defaults.py` | Listas de sitios predeterminadas compartidas y configuraciones del motor; se mantienen sin necesidad de importación para evitar ciclos. |
| `engine/engines.py` | Registro e instalador de adaptadores para los tres motores optativos. |
| `engine/history.py` | Registro persistente de las publicaciones ya reportadas. Una revisión diaria informa únicamente sobre los nuevos puestos de trabajo. |
| `engine/normalize.py` | Normaliza las filas de datos bruto del motor para que coincidan con las columnas utilizadas en la publicación compartida. |
| `engine/salary.py` | Extracción de la información sobre el salario del texto publicado cuando el anuncio no proporciona datos estructurados al respecto. |
| `engine/sweep_config.py` | Aplica los valores predeterminados del motor compartido según la configuración del perfil. |
| `engine/updater.py` | Comprobación de actualizaciones basada en Git y reinstalación de dependencias para el proceso de extracción de código (checkout). |
| `engine/countries.py` | Registro de países, así como rutas relacionadas con Indeed y Adzuna, basadas en códigos ISO. |
| `engine/locations.py` | Procesamiento de datos, directorio geográfico, expansión del radio de búsqueda y filtro de ubicación. |
| `engine/locales.py` | Mapa de configuraciones regionales para 42 países, junto con las etiquetas de los títulos locales. |
| `engine/sectors.py` | Catálogo de sectores, expansión de aliases, eliminación de datos innecesarios y planificador de consultas. |
| `engine/filters.py` | Filtros de tipo “shift”, horario y credenciales; mecanismo para evitar resultados vacíos. |
| `engine/backfill.py` | Obtención de texto publicado para los puestos que llegaron sin contenido. |
| `engine/harvest.py` | Recopilación de información de puestos de trabajo y sus etiquetas de país. |
| `engine/handoff.py` | Enlaces de búsqueda prellenados para canales que Sweepy no puede leer. |
| `engine/fonts.py` | Resolución de fuentes de texto en archivos PDF, incluyendo símbolos fuera del conjunto ASCII. |
| `engine/timefmt.py` | Definición de la zona horaria para nombres de archivos de informes. |
| `engine/portfolio.py` | Fuentes de información sobre portafolios profesionales y búsqueda de detalles específicos por puesto. |
| `engine/resolve.py` | Herramientas de comparación de títulos y empresas, utilizadas por los adaptadores de visualización. |
| `engine/routing.py` | Propiedad de tableros, anulaciones de rendimientos aprendidos y planificación de complementos acotados entre `jobspy` y `jobdrop`. |

### Fuentes determinísticas

| Módulo | Propósito |
|:-------|:--------|
| `engine/sources/__init__.py` | El componente “Fetcher” exporta y carga la lista de semillas (seed-list) desde `data/sources/`. |
| `engine/sources/_common.py` | Herramientas compartidas para los encabezados HTTP, filtrado previo de títulos y conversión de HTML a texto. |
| `engine/sources/greenhouse.py` | Recopilador de ofertas laborales de Greenhouse. |
| `engine/sources/ashby.py` | Recopilador de ofertas laborales de Ashby. |
| `engine/sources/lever.py` | Herramienta para recuperar publicaciones de empleos. |
| `engine/sources/workable.py` | Recuperador de datos a través de la API del widget “Workable”. |
| `engine/sources/smartrecruiters.py` | Recuperador de publicaciones de SmartRecruiters. |
| `engine/sources/workday.py` | Recuperador de datos Workday CXS, con funcionalidad de paginación, búsqueda por título y carga de datos iniciales. |
| `engine/sources/personio.py` | Recopilador de datos del feed XML de Personio. |
| `engine/sources/recruitee.py` | Recurritee ofrece un herramienta para obtener datos a través de la API. |
| `engine/sources/rippling.py` | Recuperador de datos a través de la API Rippling Board. |
| `engine/sources/builtinnyc.py` | Rastreador de categorías “Built In NYC”. |
| `engine/sources/computrabajo.py` | Herramienta para recopilar información laboral de 18 sitios de América Latina. |
| `engine/sources/locale_boards.py` | Los 21 consejos nacionales, las reglas del país y los analizadores específicos de cada consejo. |
| `engine/sources/world_boards.py` | Hay foros adicionales a nivel nacional y estatal, cada uno con su propia estructura de páginas. Diecisiete en total, incluyendo Eluta, Alberta y Bandana. |
| `engine/sources/africa_boards.py` | MyJobMag está disponible en tres servidores: CareerJunction y Tanitjobs. |

### Adaptadores de motor

| Módulo | Propósito |
|:-------|:--------|
| `engine/adapters/__init__.py` | Un registro que asigna cada nombre de motor a su adaptador. |
| `engine/adapters/base.py` | `ScraperAdapter` Clase base; `User-Agent` Archivo de cabecera (header) compartido; y herramientas para determinar la forma del resultado. |
| Adaptador de agregación `engine/adapters/jobspy_adapter.py` | `python-jobspy` para cuatro plataformas: LinkedIn, Indeed, Glassdoor y ZipRecruiter. |
| `engine/adapters/ats_adapter.py` | Adaptador para los diez dispositivos de lectura utilizados por los empleadores en `engine/sources/`. |
| `engine/adapters/free_api_adapter.py` | Adaptador para los seis tipos de alimentación sin llave. |
| `engine/adapters/keyed_api_adapter.py` | Adaptador para Adzuna, Jooble, USAJobs y Findwork, que utiliza la variable de entorno para realizar comprobaciones previas antes del funcionamiento del sistema. |
| `engine/adapters/hirehunt_adapter.py` | Adaptador opcional para motores de búsqueda de empleos. |
| `engine/adapters/openroles_adapter.py` | Adaptador del motor openroles. |
| `engine/adapters/jobdrop_adapter.py` | Adaptador opcional para el motor Jobdrop. |

### Datos, scripts y pruebas

| Ruta | Propósito |
|:-----|:--------|
| `data/sources/*.txt` | Listas de fuentes („seed lists“) para tableros, empresas, organizaciones y categorías. Cada línea puede terminar con un número de publicaciones y una etiqueta de país. |
| `data/geo/` | `cities.csv` (34.255 ciudades en 244 países), `countries.json` (252 países, 5.429 subdivisiones), `us_zips.csv` y `us_cities.csv`. El proceso de pago incluye los cuatro archivos necesarios. `tools/fetch_geo_data.py` los actualiza. `--postal <CC>` escribe una tabla con datos postales de un país en `data/geo/postal/<CC>.csv`, fuera del repositorio Git. |
| `data/sectors/*.yaml` | 23 archivos del sector: títulos, alias, exclusiones, títulos locales, credenciales y turnos de trabajo. |
| `tools/make_sector_profile.py` | Construye un perfil basado en el sector elegido y verifica las listas de empleadores que has especificado. |
| `tools/probe_workday_seeds.py` | Las sondas (Probes) envían datos a los dispositivos (`workday_candidates.txt`) y luego escriben en los paneles de control (boards) las respuestas recibidas. |
| `tools/probe_openroles_seeds.py` | Verifica la lista de empresas de OpenRoles. |
| `tools/resolve_boards.py` | Convierte el nombre de una empresa en su correspondiente plataforma de gestión de candidatos (ATS, por sus siglas en inglés). |
| `tools/prune_ats_boards.py` | Elimina las líneas que ya no funcionan correctamente. |
| `tools/fetch_geo_data.py` | Descarga y reconstruye los cuatro archivos mencionados en `data/geo/`, y crea una tabla postal para cada país de forma secuencial, utilizando `--postal <CC>`. |
| `scripts/make_sample.py` | Herramienta para generar el informe de ejemplo almacenado en `docs/`. |
| `tests/` | Existen 56 archivos de prueba (uno por área); abarcan adaptadores, configuraciones, países, documentos, formatos como DOCX, motores de procesamiento de datos, filtros, historiales de operaciones, opciones de idioma, etc. Otros archivos se relacionan con registro de actividad, generación de informes, salarios, análisis de datos, servidores, sesiones de usuario, fuentes de información, seguimiento de procesos, actualizaciones y validación de datos. |

:::note
Agrega un archivo de prueba adicional cada vez que modifiques `discovery.py`, `exporter.py` o `pdf_builder.py`; colócalo en la carpeta `tests/`.
:::

## Dependencias

Los paquetes necesarios para el funcionamiento del programa provienen de `requirements.txt`; las versiones utilizadas deben coincidir con las especificadas en ese archivo.

| Paquete | Versión | Función principal para Sweepy |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | Genera informes en formato PDF con enlaces interactivos. |
| `pymupdf` | 1.28.2 | Extrae texto de currículos en formato PDF y convierte imágenes en formato PNG. |
| `python-docx` | 1.2.0 | Lee los currículos almacenados en `.docx` y genera nuevos archivos PDF sin utilizar el software Word. |
| `requests` | 2.32.5 | Comunica con los servidores ATS y verifica si los enlaces a empleos están activos. |
| `beautifulsoup4` | 4.15.0 | Procesa datos provenientes de fuentes como Greenhouse, Lever y Built In NYC. |
| `pyyaml` | 6.0.3 | Lee y escribe perfiles de empleos. |
| `questionary` | 2.1.1 | Gestiona las preguntas del asistente interactivo durante el proceso de generación del informe. |
| `prompt-toolkit` | 3.0.53 | Controla la entrada de texto en el asistente interactivo. |
| `python-jobspy` | 1.2.0 | Recopila datos de LinkedIn, Indeed, Glassdoor y ZipRecruiter sin necesidad de credenciales de API. |
| `pandas` | 2.2.3 | Estructura los datos y genera el archivo CSV; también realiza las exportaciones. |
| `mcp` | 1.30.0 | Ejecuta el servidor del Protocolo de Contexto del Modelo. |
| `anyio` | 4.12.1 | Ejecuta el transporte asincrónico de MCP. |
| `tzdata` | 2026.5 | Suministra la base de datos de la zona IANA en Windows; por lo tanto, `export.timezone` acepta un nombre como `America/New_York`. |

`requirements.txt` también enumera un paquete opcional. Descomente `docx2pdf` cuando Word deba generar el PDF.

- `docx2pdf`: Convierte los datos de DOCX en formato PDF mediante Microsoft Word en Windows. Sweepy lo utiliza cuando Word está instalado en el sistema.

:::note
`mcp` se mantiene deliberadamente en la versión 1.x. El SDK de la versión 2.x solo es compatible con el protocolo del período del 28 de julio de 2026. Un cliente que intenta comunicarse mediante `server/discover` y luego recurre a la opción alternativa de `initialize` recibirá un error de tipo `-32022`. VS Code Copilot sigue este procedimiento de respaldo.
:::

:::tip
`pandas` Se mantiene deliberadamente en la versión 2.x; Pandas 3.x requiere Python 3.11 o superior, mientras que los sistemas de integración continua (CI) todavía prueban Python 3.10.
:::

### Paquetes de desarrollo (`requirements-dev.txt`)

| Paquete | Versión | Función |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | Ejecuta el conjunto de pruebas en `tests/`. |
| `pytest-cov` | 7.1.0 | Reporta el alcance de las pruebas para `swee.py`, `server.py` y `engine/scorer.py`. |
| `ruff` | 0.17.0 | Analiza el código y organiza las importaciones. |
| `tomli` | 2.2.1 | Materiales necesarios `tomllib` para los ejecutivos de pruebas de Python 3.10. |

```bash title="**Terminal**"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## Requisitos y versiones de Python soportadas

| Requisito | Detalle |
|:-----|:-------|
| Requisito mínimo de Python | Sweepy requiere Python 3.10 o una versión más reciente; todos los módulos utilizan la sintaxis de Python 3.10. |
| Rango de prueba | El flujo de trabajo de CI en `.github/workflows/ci.yml` ejecuta versiones de Python 3.10, 3.11 y 3.12 en Ubuntu. |
| Objeto de revisión (Lint target): | `pyproject.toml`: establece un valor “ruff”; `target-version = "py310"`: establece un valor “smooth”. Una construcción disponible únicamente en versiones más recientes hace que el proceso de revisión (lint) falle. |
| Longitud de la línea | Ruff impone un límite de 100 caracteres por línea e ignora los marcadores `E501`. |
| Pasos de CI | El proceso instala ambos archivos necesarios y ejecuta `ruff check .` antes de ejecutar `pytest`. |

:::note
`pyproject.toml` declara la existencia de `requires-python = ">=3.10"`; por lo tanto, pip rechaza cualquier interpretador más antiguo durante el proceso de instalación. La matriz CI y el objetivo de referencia (ruff target) definen el rango que se analiza en la prueba. Python 3.13 funciona en la práctica, pero se encuentra fuera de ese rango de versiones oficialmente soportadas.
:::

:::caution[Python 3.13]
El paquete `pymupdf` puede compilarse desde el código fuente si no existe una versión precompilada. Instale las [Herramientas de compilación de C++ de Microsoft](https://visualstudio.microsoft.com/visual-cpp-build-tools/) y seleccione la opción **“Desarrollo de escritorio con C++”** antes de instalar las dependencias.
:::

## Diseño del repositorio

```text title="**Diseño del repositorio**"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Employer, Computrabajo, national, and world board readers
engine/adapters/     Engine adapters
data/sources/        Seed lists for each reader
data/geo/            Gazetteer, country registry, and postal tables
data/geo/postal/     Per-country postal tables, built by --postal <CC>
data/sectors/        Sector files: titles, aliases, local titles, filters
tools/               Seed probes, geo refresh, and sector profile builder
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

Al modificar la información de un herramienta en `server.py`, actualice también la referencia correspondiente en el repositorio ([MCP tool reference](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-tool-reference.md)) en el mismo cambio de código.
