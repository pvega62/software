# Referencia para desarrolladores de Sweepy

> Asigna cada etapa del proceso de Sweepy al módulo que la ejecuta; luego revisa la lista de módulos, sus dependencias y las versiones de Python soportadas.

Sweepy funciona como un pequeño proyecto Python con un motor sencillo. Esta página relaciona cada etapa del proceso con el módulo correspondiente, para que sepas dónde realizar cambios.

## Público objetivo

Público objetivo: Lee esta página si planeas modificar el código de Sweepy o agregar nuevas fuentes de datos. Los revisores pueden utilizarla como guía para solicitudes de colaboración. Abarca únicamente aspectos internos: módulos, dependencias y versiones de Python

Lea esta página si tiene intenciones de modificar el código de Sweepy o agregar una nueva fuente de datos para su procesamiento. Los revisores pueden utilizarla como guía para evaluar las solicitudes de cambio. Esta información abarca únicamente los aspectos internos del sistema: módulos, dependencias y versiones de Python.

:::tip
Si deseas realizar operaciones de limpieza (sweep), ignora esta página. Comienza por [Instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md).
:::

## Etapas y módulos del pipeline

`swee.py` ejecuta cinco etapas en orden. La terminal muestra cada etapa con los nombres `[1/5]` hasta `[5/5]`.

| Etapa | Módulo | Qué hace |
|:------|:-------|:-------------|
| 1. Cargando el perfil | `engine/config.py` | Carga y valida tu perfil. El asistente dentro de este mismo módulo lo genera automáticamente. |
| 2. Descubriendo funciones y roles | `engine/discovery.py` | Los feeds de agregación de consultas se procesan a través de `python-jobspy` y se clasifican según la plataforma correspondiente. |
| 2. Descubriendo funciones y herramientas | `engine/sources/` | Recupera las tablas de información de Greenhouse, Ashby, Lever, Workable y Built In NYC desde puntos finales (endpoints) públicos. |
| 2. Deduplicación | `swee.py` | Fusiona los resultados del agregador y de la fuente en una única tarjeta por enlace de trabajo. |
| 3. Validación de URL | `engine/validator.py` | Comprueba cada enlace mediante una solicitud HTTP `HEAD` y un plan de respaldo `GET`. Elimina los contenidos obsoletos o inactivos. |
| 4. Evaluación de los currículos | `engine/scorer.py` | Extrae términos de los anuncios y de los currículos, y luego evalúa la coincidencia en requisitos y palabras clave. Etiqueta los anuncios que requieren respuestas escritas. |
| 5. El sistema de enrutamiento resume las pistas | `engine/enrich.py` | Elige la pista con la mayor coincidencia de términos y le asigna el color del correspondiente distintivo. |
| 5. Tarjetas enriquecidas | `engine/enrich.py` | Genera resúmenes de las tarjetas, líneas de información sobre compensaciones y texto personalizado para las propinas. |
| 5. PDF de la tarjeta por defecto | `engine/report.py` | Renderiza el diseño de la tarjeta (seis tarjetas por página por defecto) y devuelve el número de páginas. |
| 5. PDF de tabla heredada | `engine/pdf_builder.py` | Muestra el diseño de la tabla cuando tu perfil está configurado con `report.style: legacy`. |
| 5. Exportación de datos | `engine/exporter.py` | Escribe archivos CSV y JSON. Rasteriza imágenes en formato PNG a solicitud. |
| 5. Seguimiento de tareas | `engine/tracking.py` | Añade las columnas de seguimiento y lee las exportaciones anteriores para que los valores que introduzcas se mantengan. |

`engine/session.py` almacena la información relativa a las “tarjetas” (cards) en el flujo del Protocolo de Contexto de Modelo con Estado. Estas tarjetas se guardan en un mapa seguro para múltiples hilos (thread-safe), indexadas mediante un hash estable generado a partir de cada enlace de trabajo (job link).

### ¿Dónde realizar un cambio?

| Quieres cambiar | Comienza en |
|:-------------------|:---------|
| Fuente de empleo o su punto final de conexión | `engine/sources/`, más una lista inicial en `data/sources/` |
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
| `engine/discovery.py` | Orquestación de scrapers para `python-jobspy` y detección de fuentes determinísticas, Sistema de Seguimiento de Candidatos (ATS), así como deduplicación de datos. |
| `engine/validator.py` | Verificación del estado de funcionamiento de los enlaces, con detección de errores tipo 404. Los enlaces no verificados se mantienen en el proceso. |
| `engine/scorer.py` | Extracción de términos del currículo, cálculo de porcentajes de coincidencia, etiquetado de datos y puntuación de cada elemento del currículo. |
| `engine/enrich.py` | Enriquecimiento de la información mostrada en las “tarjetas” de información, para resúmenes, detalles sobre compensaciones, redirección de datos y consejos personalizados. |
| `engine/session.py` | Almacén de datos seguro para uso en múltiples procesos simultáneos (thread-safe), con identificadores únicos para el flujo de trabajo de MCP. |
| `engine/report.py` | PDF con diseño predeterminado para la presentación de las tarjetas de información. |
| `engine/pdf_builder.py` | PDF con diseño de tabla heredado para `report.style: legacy`. |
| `engine/exporter.py` | Exportación de datos en formato CSV y JSON, además de la conversión de los informes en formato PNG. |
| `engine/tracking.py` | Columnas de seguimiento y recuperación de datos de exportaciones anteriores. |
| `engine/docx.py` | Conversión de los datos en formato PDF utilizando DOCX, junto con `python-docx` y `reportlab`; también se proporciona una opción de respaldo en formato Microsoft Word. |
| `engine/documents.py` | Proceso de envío de documentos para el conversor `--convert` y el sistema MCP, que abarca formatos como DOC, texto, Markdown y PDF. |
| `engine/logging.py` | Registro de errores bajo el control de `logs/`. |
| `engine/cache.py` | Caché de datos extraídos de bases de datos SQLite, organizado por consulta y configuración del motor de procesamiento; la información permanece activa durante una hora. |
| `engine/circuit_breaker.py` | Conteo de errores consecutivos en el proceso de extracción de datos, así como pausas en las llamadas al motor durante períodos de inactividad. |
| `engine/engine_defaults.py` | Listas de puestos de trabajo y configuraciones del motor compartidas entre los sistemas; su mantenimiento se realiza sin necesidad de importaciones para evitar ciclos innecesarios. |
| `engine/engines.py` | Registro de adaptadores y herramientas de instalación para motores opcionales como hirehunt, openroles, apify y jobdrop. |
| `engine/history.py` | Registro persistente de los anuncios de empleo ya reportados; solo se generan informes diarios sobre puestos nuevos. |
| `engine/normalize.py` | Procesamiento de los datos brutos extraídos por los motores para adaptarlos a los formatos comunes utilizados en el sistema. |
| `engine/salary.py` | Extracción de información sobre salarios del texto de los anuncios cuando estos no contienen datos estructurados al respecto. |
| `engine/sweep_config.py` | Aplicación de las configuraciones predeterminadas del motor a los perfiles de los usuarios. |
| `engine/updater.py` | Verificación de actualizaciones basada en repositorios Git y reinstalación de dependencias necesarias. |

### Fuentes de datos determinísticas

| Módulo | Propósito |
|:-------|:--------|
| `engine/sources/__init__.py` | Función para descargar datos y cargar listas iniciales desde `data/sources/`. |
| `engine/sources/_common.py` | Herramientas comunes para el manejo de encabezados de los anuncios y la conversión de datos en formato de texto. |
| `engine/sources/greenhouse.py` | Herramienta para recuperar información de tablones de empleo de tipo “Greenhouse”. |
| `engine/sources/ashby.py` | Herramienta para recuperar información de tablones de empleo de tipo “Ashby”. |
| `engine/sources/lever.py` | Herramienta para recuperar publicaciones de LinkedIn. |
| `engine/sources/workable.py` | Herramienta para interactuar con widgets relacionados con la visualización de datos. |
| `engine/sources/builtinnyc.py` | Herramienta para extraer información de tablones de empleo de la ciudad de Nueva York. |

### Adaptadores de motores de procesamiento

| Módulo | Propósito |
|:-------|:--------|
| `engine/adapters/__init__.py` | Registro que asigna cada nombre de motor a su correspondiente adaptador. |
| `engine/adapters/base.py` | Clase base `ScraperAdapter`, encabezado compartido `User-Agent` y herramientas para dar forma al resultado. |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` Adaptador de agregadores para LinkedIn, Indeed, Glassdoor y ZipRecruiter. |
| `engine/adapters/ats_adapter.py` | Un adaptador que reemplaza a los mecanismos determinísticos de obtención de datos de empleos (ATS) utilizados en `engine/sources/`. |
| `engine/adapters/hirehunt_adapter.py` | Adaptador opcional para motores de búsqueda de empleos. |
| `engine/adapters/openroles_adapter.py` | Adaptador opcional para motores de gestión de puestos abiertos. |
| `engine/adapters/apify_adapter.py` | Adaptador opcional para herramientas de automatización de procesos. |
| `engine/adapters/jobdrop_adapter.py` | Adaptador opcional para sistemas de publicación de ofertas de trabajo. |

### Datos, scripts y pruebas

| Ruta | Propósito |
|:-----|:--------|
| `data/sources/*.txt` | Listas de referencia para tableros de información, empresas, organizaciones y categorías. |
| `scripts/make_sample.py` | Herramienta para generar informes de ejemplo almacenados en `docs/`. |
| `tests/` | Conjunto de pruebas (pytest) que incluye archivos específicos para cada área: adaptadores, configuraciones, documentos, informes, etc. Otros archivos tratan temas como salarios, servidores, fuentes de datos, seguimiento de procesos, actualizaciones y validación de datos. |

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
| `requests` | 2.32.5 | Accede a los puntos finales de los sistemas ATS y verifica si los enlaces a empleos están activos. |
| `beautifulsoup4` | 4.15.0 | Procesa datos provenientes de fuentes como Greenhouse, Lever y Built In NYC. |
| `pyyaml` | 6.0.3 | Lee y escribe perfiles de empleados. |
| `questionary` | 2.1.1 | Gestiona las preguntas del asistente interactivo. |
| `prompt-toolkit` | 3.0.53 | Controla la entrada de texto en el asistente interactivo. |
| `python-jobspy` | 1.2.0 | Recopila información de LinkedIn, Indeed, Glassdoor y ZipRecruiter sin necesidad de credenciales API. |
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

```text title="Repository layout"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Deterministic ATS fetchers
engine/adapters/     Aggregator and optional engine adapters
data/sources/        Seed lists for each fetcher
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

Cuando cambies la firma de una herramienta en `server.py`, actualiza la [referencia a la herramienta MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-tool-reference.md) en el mismo commit.
