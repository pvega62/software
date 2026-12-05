# Referencia para desarrolladores de Sweepy

> Asigna cada etapa del proceso de Sweepy al módulo que la ejecuta; luego revisa la lista de módulos, sus dependencias y las versiones de Python soportadas.

Sweepy funciona como un pequeño proyecto Python con un motor sencillo. Esta página relaciona cada etapa del proceso con el módulo correspondiente, para que sepas dónde realizar cambios.

## Público objetivo

Lee esta página si planeas modificar el código de Sweepy o agregar nuevas fuentes de datos. Los revisores pueden utilizarla como guía para solicitudes de colaboración. Abarca únicamente aspectos internos: módulos, dependencias y versiones de Python

Lea esta página si tiene intenciones de modificar el código de Sweepy o agregar una nueva fuente de datos para su procesamiento. Los revisores pueden utilizarla como guía para evaluar las solicitudes de cambio. Esta información abarca únicamente los aspectos internos del sistema: módulos, dependencias y versiones de Python.

:::tip
Si deseas realizar operaciones de limpieza (sweep), ignora esta página. Comienza por [Instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md).
:::

## Etapas y módulos del pipeline

`swee.py` ejecuta cinco etapas en orden. La terminal muestra cada etapa con los nombres `[1/5]` hasta `[5/5]`.

| Etapa | Módulo | Qué hace |
|:------|:-------|:-------------|
| 1. Cargando el perfil | `engine/config.py` | Carga y valida tu perfil. El asistente dentro de este mismo módulo lo genera automáticamente. |
| 1. Resolviendo el lugar | `engine/countries.py`, `engine/locations.py` | Lee el país desde `search.country` o el nombre del lugar, y luego construye el filtro de área a partir de los lugares que configures, el radio y el gazetteer. |
| 1. Planificación de títulos | `engine/sectors.py`, `engine/locales.py` | Convierte `search.sectors` en consultas y títulos de reconocimiento, y luego añade los títulos locales para el país del perfil. |
| 2. Descubrimiento de roles | `engine/discovery.py` | Ejecuta los motores habilitados y clasifica cada plataforma. |
| 2. Lectura de tableros de empleadores | `engine/sources/` | Obtiene los diez lectores de empleadores desde sus puntos finales públicos y aplica las etiquetas de país de los archivos semilla. |
| 2. Lectura de tableros nacionales | `engine/sources/locale_boards.py` | Lee los 21 tableros nacionales, un sitio por mercado. El bloque está desactivado de forma predeterminada. |
| 2. Lectura de servicios con claves | `engine/adapters/keyed_api_adapter.py` | Consulta Adzuna, Jooble, USAJobs y Findwork mediante sus claves de variable de entorno. |
| 2. Deduplicación | `swee.py` | Une los resultados en una sola tarjeta por enlace de empleo. |
| 2. Filtrado por lugar | `engine/locations.py` | Aplica la puerta de país y el filtro de área. `unknown_location` decide las filas ilegibles. |
| 2. Obtención de cuerpos faltantes | `engine/backfill.py` | Lee el texto de la publicación para los principales roles que llegaron sin él, acotado por `backfill_limit`. |
| 2. Filtrado por turno y credencial | `engine/filters.py` | Elimina una publicación solo cuando el perfil establece los términos, y se retira cuando el filtro vaciaría el barrido. |
| 3. Validación de URL | `engine/validator.py` | Comprueba cada enlace mediante una solicitud HTTP `HEAD` y un plan de respaldo `GET`. Elimina los contenidos obsoletos o inactivos. |
| 4. Puntuación frente al currículum | `engine/scorer.py` | Extrae términos de la publicación y del currículum, y luego puntuación `0.6 * job_cover + 0.4 * resume_cover`. Etiqueta las publicaciones que exigen respuestas escritas. |
| 5. El sistema de enrutamiento resume las pistas | `engine/enrich.py` | Elige la pista con la mayor coincidencia de términos y le asigna el color del correspondiente distintivo. |
| 5. Tarjetas enriquecidas | `engine/enrich.py` | Genera resúmenes de las tarjetas, líneas de información sobre compensaciones y texto personalizado para las propinas. |
| 5. PDF de la tarjeta por defecto | `engine/report.py` | Renderiza el diseño de la tarjeta (seis tarjetas por página por defecto) y devuelve el número de páginas. |
| 5. PDF de tabla heredada | `engine/pdf_builder.py` | Muestra el diseño de la tabla cuando tu perfil está configurado con `report.style: legacy`. |
| 5. Exportaciones de datos | `engine/exporter.py` | Escribe las 41 columnas CSV y el archivo JSON de la misma lista ordenada de tarjetas, en el mismo orden. Rastrea las imágenes de página PNG a petición. |
| 5. Seguimiento de empleos | `engine/tracking.py` | Agrega las ocho columnas de seguimiento y lee las exportaciones anteriores para que los valores que introduzca se recuperen. |
| 5. Enlaces de transferencia | `engine/handoff.py` | Crea un enlace de búsqueda prellenado por cada canal bloqueado. |
| 5. Reloj del informe | `engine/timefmt.py` | Aplica `export.timezone` al sello del nombre del archivo del informe. |

`engine/session.py` almacena la información relativa a las “tarjetas” (cards) en el flujo del Protocolo de Contexto de Modelo con Estado. Estas tarjetas se guardan en un mapa seguro para múltiples hilos (thread-safe), indexadas mediante un hash estable generado a partir de cada enlace de trabajo (job link).

### ¿Dónde realizar un cambio?

| Quieres cambiar | Comienza en |
|:-------------------|:---------|
| Fuente de empleo o su punto final de conexión | `engine/sources/`, más una lista inicial en `data/sources/` |
| Un nuevo consejo nacional | `engine/sources/locale_boards.py` y `LOCALE_SITES` |
| Enrutamiento por país o nombre de lugar | `engine/countries.py` y `engine/locations.py` |
| Un sector, alias o exclusión | `data/sectors/` y `engine/sectors.py` |
| Títulos de empleo locales | `data/sectors/*.yaml`, luego `engine/locales.py` |
| Un turno o término de credencial | `engine/filters.py` |
| Cómo se calcula la puntuación de las coincidencias | `engine/scorer.py` |
| Qué muestra la “tarjeta” de información | `engine/enrich.py`, y luego `engine/report.py` |
| Cómo se verifican los enlaces | `engine/validator.py` |
| Una opción de línea de comandos | `swee.py` |
| Una herramienta MCP | `server.py` |

:::tip
`server.py` importa los mismos módulos que la herramienta de línea de comandos. Pruebe la ruta de acceso a MCP después de cualquier cambio en los módulos, ya que una corrección puede afectar ambos puntos de entrada.
:::

## Referencia al módulo

### Puntos de entrada

| Módulo | Propósito |
|:-------|:--------|
| `swee.py` | Orquestador principal y punto de entrada en la línea de comandos (`argparse`) para el proceso en cinco etapas. |
| `server.py` | Servidor del Protocolo de Contexto del Modelo (`stdio`) que expone las herramientas del motor a los asistentes de inteligencia artificial. `get_jobs` devuelve el texto del currículo analizado para que el asistente evalúe el documento, no la lista de palabras clave del perfil. |

### Módulos del motor

| Módulo | Propósito |
|:-------|:--------|
| `engine/config.py` | Asistente interactivo, así como herramientas para la carga y validación de datos. |
| `engine/discovery.py` | Orquestación de rastreadores para cada motor, detección de Sistema de Seguimiento de Candidatos (ATS) y deduplicación. |
| `engine/validator.py` | Verificación del estado de funcionamiento de los enlaces, con detección de errores tipo 404. Los enlaces no verificados se mantienen en el proceso. |
| `engine/scorer.py` | Extracción de términos de currículum, coincidencia porcentual (`0.6 * job_cover + 0.4 * resume_cover`), etiquetado y puntuación por trayectoria. |
| `engine/enrich.py` | Enriquecimiento de la información mostrada en las “tarjetas” de información, para resúmenes, detalles sobre compensaciones, redirección de datos y consejos personalizados. |
| `engine/session.py` | Almacén de datos seguro para uso en múltiples procesos simultáneos (thread-safe), con identificadores únicos para el flujo de trabajo de MCP. |
| `engine/report.py` | PDF con disposición de tarjetas predeterminada, delimitado por `report_limit`, el menor de `max_postings` y `max_cards`. La línea de registro del barrido y la puerta de evaluación MCP ambos llaman a `report_limit`. |
| `engine/pdf_builder.py` | PDF con diseño de tabla heredado para `report.style: legacy`. |
| `engine/exporter.py` | Exportaciones en CSV y JSON, además de rasterización en PNG de los PDFs de informes. El barrido clasifica los puestos una vez y pasa esa lista a cada exportador, y un barrido vacío sigue escribiendo cada archivo solicitado. |
| `engine/tracking.py` | Columnas de seguimiento y recuperación de datos de exportaciones anteriores. |
| `engine/docx.py` | Conversión de los datos en formato PDF utilizando DOCX, junto con `python-docx` y `reportlab`; también se proporciona una opción de respaldo en formato Microsoft Word. |
| `engine/documents.py` | Proceso de envío de documentos para el conversor `--convert` y el sistema MCP, que abarca formatos como DOC, texto, Markdown y PDF. |
| `engine/logging.py` | Registro de errores bajo el control de `logs/`. |
| `engine/cache.py` | Caché de datos extraídos de bases de datos SQLite, organizado por consulta y configuración del motor de procesamiento; la información permanece activa durante una hora. |
| `engine/circuit_breaker.py` | Conteo de errores consecutivos en el proceso de extracción de datos, así como pausas en las llamadas al motor durante períodos de inactividad. |
| `engine/engine_defaults.py` | Listas de puestos de trabajo y configuraciones del motor compartidas entre los sistemas; su mantenimiento se realiza sin necesidad de importaciones para evitar ciclos innecesarios. |
| `engine/engines.py` | Registro de adaptadores e instalador para los tres motores opcionales. |
| `engine/history.py` | Registro persistente de los anuncios de empleo ya reportados; solo se generan informes diarios sobre puestos nuevos. |
| `engine/normalize.py` | Procesamiento de los datos brutos extraídos por los motores para adaptarlos a los formatos comunes utilizados en el sistema. |
| `engine/salary.py` | Extracción de información sobre salarios del texto de los anuncios cuando estos no contienen datos estructurados al respecto. |
| `engine/sweep_config.py` | Aplicación de las configuraciones predeterminadas del motor a los perfiles de los usuarios. |
| `engine/updater.py` | Verificación de actualizaciones basada en repositorios Git y reinstalación de dependencias necesarias. |
| `engine/countries.py` | Registro de países y las rutas de Indeed, Adzuna y locales claveadas por código ISO. |
| `engine/locations.py` | Procesamiento de ubicaciones, gazetteer, expansión de radio y filtro de ubicación. |
| `engine/locales.py` | Mapa de locales de 42 países y etiquetas de título locales. |
| `engine/sectors.py` | Catálogo de sectores, expansión de alias, poda de exclusiones y planificador de consultas. |
| `engine/filters.py` | Filtros de desplazamiento, programación y credenciales, con la protección que descarta un resultado vacío. |
| `engine/backfill.py` | Obtención del texto de publicación para los principales puestos que llegaron sin cuerpo. |
| `engine/harvest.py` | Conjuntos de tableros recolectados y sus etiquetas de país. |
| `engine/handoff.py` | Enlaces de búsqueda prellenados para los canales que Sweepy no puede leer. |
| `engine/fonts.py` | Resolución de fuentes para el PDF, incluidos símbolos fuera de Latin-1. |
| `engine/timefmt.py` | Resolución de zona horaria para los nombres de archivos de informe. |
| `engine/portfolio.py` | Fuentes de portafolio, extracción de piezas y consulta por pista. |
| `engine/resolve.py` | Ayudantes de coincidencia de título y empresa compartidos por los adaptadores de lector. |

### Fuentes de datos determinísticas

| Módulo | Propósito |
|:-------|:--------|
| `engine/sources/__init__.py` | Función para descargar datos y cargar listas iniciales desde `data/sources/`. |
| `engine/sources/_common.py` | Herramientas comunes para el manejo de encabezados de los anuncios y la conversión de datos en formato de texto. |
| `engine/sources/greenhouse.py` | Recopilador de tablones de empleo de Greenhouse. |
| `engine/sources/ashby.py` | Recopilador de tablones de empleo de Ashby. |
| `engine/sources/lever.py` | Herramienta para recuperar publicaciones de LinkedIn. |
| `engine/sources/workable.py` | Herramienta para interactuar con widgets relacionados con la visualización de datos. |
| `engine/sources/smartrecruiters.py` | Recopilador de publicaciones de SmartRecruiters. |
| `engine/sources/workday.py` | Recopilador de CXS de Workday, con paginación, búsqueda por título y el cargador inicial. |
| `engine/sources/personio.py` | Recopilador de fuente XML de Personio. |
| `engine/sources/recruitee.py` | Recopilador de la API de ofertas de Recruitee. |
| `engine/sources/rippling.py` | Recopilador de la API de tablones de Rippling. |
| `engine/sources/builtinnyc.py` | Herramienta para extraer información de tablones de empleo de la ciudad de Nueva York. |
| `engine/sources/computrabajo.py` | Recopilador de Computrabajo para 18 sitios de América Latina. |
| `engine/sources/locale_boards.py` | Los 21 tablones nacionales, las reglas por país y los analizadores por tablón. |
| `engine/sources/world_boards.py` | Tablones nacionales y estatales adicionales, cada uno con su propia estructura de página. Catorce en total. |
| `engine/sources/africa_boards.py` | MyJobMag en tres hosts, CareerJunction y Tanitjobs. |

### Adaptadores de motores de procesamiento

| Módulo | Propósito |
|:-------|:--------|
| `engine/adapters/__init__.py` | Registro que asigna cada nombre de motor a su correspondiente adaptador. |
| `engine/adapters/base.py` | `ScraperAdapter` clase base, encabezado compartido `User-Agent`, y auxiliares de forma del resultado. |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` adaptador agregador para cuatro tableros, incluidos LinkedIn, Indeed, Glassdoor y ZipRecruiter. |
| `engine/adapters/ats_adapter.py` | Adaptador sobre los diez lectores de empleadores en `engine/sources/`. |
| `engine/adapters/free_api_adapter.py` | Adaptador para los seis feeds sin teclado. |
| `engine/adapters/keyed_api_adapter.py` | Adaptador para Adzuna, Jooble, USAJobs y Findwork, con el preflight mediante variable de entorno. |
| `engine/adapters/hirehunt_adapter.py` | Adaptador opcional para motores de búsqueda de empleos. |
| `engine/adapters/openroles_adapter.py` | Adaptador opcional para motores de gestión de puestos abiertos. |
| `engine/adapters/jobdrop_adapter.py` | Adaptador opcional para sistemas de publicación de ofertas de trabajo. |

### Datos, scripts y pruebas

| Ruta | Propósito |
|:-----|:--------|
| `data/sources/*.txt` | Siembra listas para tableros, empresas, organizaciones y categorías. Cada línea puede terminar con un recuento de publicaciones y una etiqueta de país. |
| `data/geo/` | `cities.csv` (34,255 ciudades en 244 países), `countries.json` (252 países, 5,429 subdivisiones), `us_zips.csv`, y `us_cities.csv`. El proceso de pago incluye los cuatro archivos. `tools/fetch_geo_data.py` los actualiza. `--postal <CC>` escribe una tabla postal por país en `data/geo/postal/<CC>.csv`, fuera de git. |
| `data/sectors/*.yaml` | 23 archivos de sector: títulos, alias, exclusiones, títulos locales, credenciales y turnos. |
| `tools/make_sector_profile.py` | Crea un perfil a partir de un sector y verifica las listas de empleadores que especifiques. |
| `tools/probe_workday_seeds.py` | Explora `workday_candidates.txt` y escribe las tablas que respondieron. |
| `tools/probe_openroles_seeds.py` | Verifica la lista de empresas OpenRoles. |
| `tools/resolve_boards.py` | Resuelve un nombre de empresa a su tablero ATS. |
| `tools/prune_ats_boards.py` | Elimina líneas de semilla que ya no responden. |
| `tools/fetch_geo_data.py` | Descarga y reconstruye los cuatro archivos en `data/geo/`, y construye una tabla postal por país a la vez con `--postal <CC>`. |
| `scripts/make_sample.py` | Herramienta para generar informes de ejemplo almacenados en `docs/`. |
| `tests/` | 56 archivos pytest, uno por área. Cubren los adaptadores, configuración, países, documentos, docx, motores, enrich, filtros, historial, locales y tableros de locale. Otros archivos cubren registro, informe, salario, scorer, sectores, servidor, sesión, fuentes, swee, seguimiento, actualizador y validador. |

:::note
Agrega un archivo de prueba dedicado cada vez que modifiques los elementos `discovery.py`, `exporter.py` o `pdf_builder.py`; colócalo en la carpeta `tests/`.
:::

## Dependencias

Los paquetes necesarios para el funcionamiento del sistema provienen de `requirements.txt`; las versiones mencionadas coinciden con las especificadas en ese archivo.

| Paquete | Versión | Función para Sweepy |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | Genera informes en formato PDF con enlaces interactivos. |
| `pymupdf` | 1.28.2 | Extrae texto de currículos en formato PDF y convierte imágenes en formato PNG. |
| `python-docx` | 1.2.0 | Lee los currículos contenidos en `.docx` y reconstruye el texto de DOCX en formato PDF, sin necesidad de usar Word. |
| `requests` | 2.32.5 | Accede a los puntos de conexión de los sistemas ATS y verifica si los enlaces a empleos están activos. |
| `beautifulsoup4` | 4.15.0 | Parsea HTML desde las fuentes Greenhouse, Lever, Workable y Built In NYC. |
| `pyyaml` | 6.0.3 | Lee y escribe perfiles de empleados. |
| `questionary` | 2.1.1 | Gestiona las preguntas del asistente interactivo. |
| `prompt-toolkit` | 3.0.53 | Controla la entrada de texto en el asistente interactivo. |
| `python-jobspy` | 1.2.0 | Rastrea LinkedIn, Indeed, Glassdoor y ZipRecruiter sin credenciales de API. |
| `pandas` | 2.2.3 | Organiza los datos recopilados y genera archivos en formato CSV y JSON. |
| `mcp` | 1.30.0 | Ejecuta el servidor que utiliza el Model Context Protocol. |
| `anyio` | 4.12.1 | Ejecuta el transporte asincrónico de MCP. |
| `tzdata` | 2026.5 | Suministra la base de datos de la zona IANA en Windows; por lo tanto, `export.timezone` acepta un nombre como `America/New_York`. |

`requirements.txt` También enumera un paquete opcional. Descomente `docx2pdf` cuando Word deba generar el PDF.

- `docx2pdf`: Convierte DOCX en PDF mediante Microsoft Word en Windows. Sweepy lo llama siempre que Microsoft Word esté instalado en el equipo.

:::note
`mcp` Se mantiene deliberadamente en la versión 1.x. El SDK 2.x solo es compatible con el protocolo del 28 de julio de 2026. Un cliente que prueba con `server/discover` y luego recurre a la opción `initialize` recibe un error de tipo `-32022`. VS Code Copilot sigue este procedimiento de respaldo.
:::

:::tip
`pandas` Se mantiene deliberadamente en la versión 2.x. Pandas 3.x requiere Python 3.11 o una versión más reciente, pero el proceso de integración continua (CI) todavía prueba con Python 3.10.
:::

### Paquetes de desarrollo (`requirements-dev.txt`)

| Paquete | Versión | Función |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | Ejecuta el conjunto de pruebas en `tests/`. |
| `pytest-cov` | 7.1.0 | Reporta el nivel de cobertura de las pruebas para `swee.py`, `server.py` y `engine/scorer.py`. |
| `ruff` | 0.17.0 | Analiza el código y organiza las importaciones. |
| `tomli` | 2.2.1 | Suministros `tomllib` para los ejecutivos de pruebas de Python 3.10. |

```bash title="Terminal"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## Requisitos y versiones de Python soportadas

| Requisito | Detalles |
|:-----|:-------|
| Requisito mínimo de Python | Sweepy exige Python 3.10 o una versión más reciente; todos los módulos utilizan la sintaxis de Python 3.10. |
| Rango de pruebas | El flujo de trabajo de CI en `.github/workflows/ci.yml` ejecuta Python 3.10, 3.11 y 3.12 en Ubuntu. |
| Objeto de revisión de código (Lint target) | `pyproject.toml` establece las reglas de formato (ruff `target-version = "py310"`). Una construcción disponible únicamente para versiones más recientes hace que el proceso de revisión de código (lint) falle. |
| Pasos del proceso de integración continua | El proceso instala ambos archivos necesarios y ejecuta `E501` antes de iniciar las pruebas. |
| Pasos de CI | El proceso instala ambos archivos de requisitos y ejecuta `ruff check .` antes de ejecutar `pytest`. |

:::note
`pyproject.toml` declara `requires-python = ">=3.10"`, así que pip rechaza un intérprete más antiguo durante la instalación. La matriz de CI y el objetivo de ruff definen el rango probado. Python 3.13 funciona en la práctica, pero queda fuera de ese rango.
:::

:::caution[Python 3.13]
El paquete `pymupdf` puede compilarse a partir del código fuente cuando no existe una versión precompilada. Instale las [Herramientas de Compilación de C++ de Microsoft](https://visualstudio.microsoft.com/visual-cpp-build-tools/) y seleccione la opción de **“Desarrollo de escritorio con C++”** antes de instalar las dependencias.
:::

## Diseño del repositorio

```text title="Estructura del repositorio"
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

Cuando cambies la firma de una herramienta en `server.py`, actualiza la [referencia a la herramienta MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-tool-reference.md) en el mismo commit.
