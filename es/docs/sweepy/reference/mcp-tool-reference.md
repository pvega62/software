# Referencia del herramienta Sweepy MCP

> Consulte los dieciocho herramientas de Sweepy MCP, incluyendo todos sus parámetros, valores por defecto, datos devueltos y sugerencias sobre el comportamiento de cada una.

El servidor MCP en `server.py` ofrece dieciocho herramientas. La página de [integración con MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md) explica el proceso de registro y los flujos de trabajo comunes. Esta página enumera todas las opciones disponibles, lo que permite predecir el funcionamiento de cada herramienta antes de que un asistente la ejecute.

## Carga útil de la respuesta

Cada herramienta devuelve una cadena JSON dentro de un bloque de contenido de texto. Las respuestas de éxito empiezan por `"status": "ok"`. Las de error empiezan por `"status": "error"` e incluyen un `message` que explica el motivo. Un «sweep» fallido también muestra `job_id` y `sweep_status: "failed"`.

Un asistente invoca una herramienta mediante una solicitud identificada por el código `tools/call`. Dicha herramienta ejecuta una operación de barrido („sweep“) que implica un largo período de espera durante su ejecución.

```json title="**Solicitud**"
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "run_sweep",
    "arguments": {
      "profile_path": "profiles/alex_rivera_paralegal.yaml",
      "wait_seconds": 300
    }
  }
}
```

```json title="**Respuesta (truncada)**"
{
  "status": "ok",
  "sweep_status": "completed",
  "job_id": "b41e9c0d7a12",
  "discovered_count": 137,
  "new_count": 41,
  "previously_seen_count": 96,
  "active_count": 137,
  "top_match": {
    "title": "Senior Paralegal",
    "company": "Acme",
    "match_score": 92,
    "url": "https://example.com/jobs/4412"
  },
  "reports": {
    "pdf": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.pdf",
    "csv": "C:\\Users\\Alex\\sweepy\\results\\alex_rivera_paralegal_mcp_2026-10-27-223115.csv"
  },
  "card_count": 24,
  "assessment_mode": "agent",
  "assessment_required": true,
  "elapsed_seconds": 214.6,
  "message": null
}
```

El contenido completo del payload también incluye los valores `top_roles`, `job_ids`, `skipped_sources` y `debug_log`.

## Herramienta de la API de búsqueda

### `site_search`

Ejecuta el código del perfil en el ámbito del tablero `site:` Buscar en todos los servidores de ATS. Es la solución a un barrido superficial: una publicación en un servidor de foros que no aparece en ningún directorio es, de otro modo, invisible, y una sola consulta en un servidor abarca a todos los usuarios que hay en él.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `titles` | cadena | `""` | Títulos separados por comas. Si se deja en blanco, se usan los títulos del propio perfil. |
| `location` | cadena | `""` | Lugar que hay que incluir en la consulta. |
| `hosts` | cadena | `""` | Hosts separados por comas: `greenhouse`, `lever`, `ashby`, `recruitee`, `personio`, `workday`, `rippling`. Borra todas las consultas. |
| `limit` | entero | `50` | Número máximo de publicaciones que se pueden mostrar. |

Devoluciones `postings`, `queries_spent`, `cache_hits`, `providers`, y `notes`. La herramienta es de solo lectura: no entra nada en la sesión hasta que pases lo que has verificado a `import_jobs`.

Necesita una clave de búsqueda en el almacén de secretos del sistema operativo, que se configura a través de `Sweepy's Toolbox → Set up API search`. Si no lo tienes, la herramienta devuelve `configured: false` y especifica la opción alternativa en lugar de dar un error, así que informa de ello en lugar de tratarlo como un error. Sweepy guarda la clave con DPAPI en Windows, Keychain en macOS y Secret Service en Linux, y nunca la guarda en un perfil. `SWEEPY_BRAVE_KEY`, `SWEEPY_TAVILY_KEY`, o `SWEEPY_SEARXNG_URL` en el entorno tienen prioridad sobre la tienda. Te informo de que...

La herramienta llama al proveedor con los nombres de los perfiles, y `providers` En la respuesta se indica quién la ha dado. Un SearXNG autohospedado no necesita clave: el perfil mantiene su URL base, así que `configured` eso es así para ese proveedor si no hay nada en el almacén de secretos.

Informe `queries_spent` Cuando comuniques el resultado: una clave de Brave te da 20 $ de crédito mensual, una clave de Tavily te da 1.000 créditos sin necesidad de tarjeta, y una SearXNG autohospedada te da respuestas gratis.

## Indicaciones de comportamiento

Sweepy incluye cuatro anotaciones de tipo MCP para cada herramienta. Un servidor compatible lee estas indicaciones antes de invocar la herramienta correspondiente.

| Sugerencia | Significado |
|:-----|:--------|
| `readOnlyHint` | La llamada no mantiene los cambios realizados. |
| `destructiveHint` | La llamada puede sobrescribir o eliminar archivos, perfiles o el historial de actividad. |
| `idempotentHint` | Repetir la misma llamada conduce al mismo estado final. |
| `openWorldHint` | La llamada se extiende más allá de la máquina local. |

| Herramienta | Solo lectura | Destructiva | Idempotente | Mundo abierto |
|:-----|:----------|:------------|:-----------|:-----------|
| `engine_catalog` | Sí | No | Sí | No |
| `configure_engines` | No | Sí | Sí | No |
| `create_profile` | No | Sí | Sí | No |
| `profile_interview_questions` | Sí | No | Sí | No |
| `create_profile_from_interview` | No | Sí | Sí | No |
| `set_portfolio` | No | Sí | Sí | No |
| `run_sweep` | No | Sí | No | Sí |
| `get_sweep_status` | No | No | Sí | No |
| `get_jobs` | No | No | Sí | No |
| `submit_judgments` | No | Sí | Sí | No |
| `import_jobs` | No | Sí | Sí | Sí |
| `render_report` | No | Sí | Sí | No |
| `get_results` | Sí | No | Sí | No |
| `export_report` | No | Sí | Sí | No |
| `clear_history` | No | Sí | Sí | No |
| `convert_document` | No | Sí | Sí | No |
| `convert_docx` | No | Sí | Sí | No |

## Herramientas de motor y entrevista

### `engine_catalog`

Informa sobre las razones para elegir un motor y una plataforma. No realiza la selección en sí misma.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena de texto | `null` | Perfil guardado; determina el país y el estado que determinarán qué plataformas nacionales pueden ser utilizadas. |
| `location` | cadena de texto | `null` | Lugar donde se realiza la evaluación antes de que exista un perfil, como `"Sydney, Australia"`. Tiene prioridad sobre la ubicación de un perfil ya guardado. |
| `country` | cadena de texto | `null` | Código ISO o nombre del país, como `"GB"`. Gana sobre `search.country`. |

Devuelve `engines` (tableros, capacidades, estado de instalación, errores de comprobación previa), `locale_boards` (una fila por tablero nacional con `serves_country` y `serves_place`), `native_readers` (número de semillas disponibles para el país), `profile` cuando se pasa una ruta, y `guidance`.
Cada `locale_boards` row también incluye `currency`, `market`, `search`, y `regions`, para que puedas ver qué incluye cada tabla antes de elegirla. `regions` Así es como una junta provincial define su ámbito de actuación: `alberta` respuestas solo para `AB`, y `jobswa` solo para `WA`. El `site_search` El bloque indica si hay alguna credencial de búsqueda configurada para el proveedor del perfil, de qué proveedor se trata y la cadencia que usa el perfil.

Se llama antes de ejecutar `configure_engines` o `create_profile`. OpenRoles muestra las opciones de `seeded_boards` solo si `sources.seed_lists.enabled` es verdadero; de lo contrario, pide al usuario los nombres de las empresas.

### `configure_engines`

Aplica la elección de motor y plataforma a un perfil guardado. Las comprobaciones previas realizadas por los adaptadores se ejecutan antes de que Sweepy escriba el archivo.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena de texto | Obligatorio | Perfil que se va a modificar. |
| `engines` | array de cadenas de texto | `null` | Identificadores de los motores que se deben activar. Reemplaza a `sources.enabled`; cualquier motor que se omita quedará desactivado. Deje este campo sin definir para usar la lista actual. |
| `boards` | Objeto | `null` | Selecciones específicas para cada motor (engine), como `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. También es posible utilizar una lista de `"engine:board"` cadenas de texto. |
| `locale_sites` | array de cadenas de texto | `null` | Se deben activar los identificadores (IDs) del consejo nacional, como `["reed"]` o `["ethical"]`. Cada ID debe corresponder al país al que pertenece el perfil. |
| `sources_config` | Objeto | `null` | Los ajustes adicionales (Extra `sources`) se fusionan primero, como `{"keyed_api": {"providers": ["adzuna"]}}`. |
| `dry_run` | boolean | `false` | Valida el plan y lo informa sin escribir el archivo. |

Devuelve los valores `profile_path`, `enabled_engines`, `boards_in_use`, `locale_boards`, `engines_not_enabled`, el bloque de texto escrito `sources` y el resultado `dry_run`.

### `profile_interview_questions`

Devuelve las preguntas del asistente, en orden, para que un ayudante pueda realizar la misma entrevista a través del chat.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Perfil guardado cuyas respuestas sirven como referencia para todos los parámetros por defecto. |

Devuelve los valores `questions`, `id`, `label`, `writes_to`, `answer_type`, `hint`, `required`, `default` y `choices`. Sweepy solo necesita los valores `name`, `titles`, `location` y `resume_path`. La pregunta opcional `zip` especifica el área con un código postal; la pregunta `radius` determina el rango de búsqueda basándose en ese código o en la ciudad indicada en `location`. La función de búsqueda por zona metropolitana funciona únicamente con ciudades. Si el código postal corresponde a un país que no está dentro de los Estados Unidos, es necesario utilizar la tabla de países, creada con el valor `python tools/fetch_geo_data.py --postal <CC>`; en caso contrario, el rango de búsqueda se basa en la ciudad misma.

### `create_profile_from_interview`

Construye un perfil a partir de las respuestas a las preguntas, utilizando la misma estructura que el asistente utiliza para guardar los datos.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `answers` | Objeto | Obligatorio | Id de la pregunta a responder, como `{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`. |
| `profile_path` | string | `null` | Perfil guardado que se va a actualizar; sus respuestas completan las preguntas que el usuario omitió. |
| `output_filename` | cadena de texto | `null` | Ruta personalizada (YAML). Por defecto, se utiliza el perfil guardado; para uno nuevo, se utiliza `profiles/{name}_{title}.yaml`. |

Devuelve los siguientes datos: `profile_path`, `enabled_engines`, `engines_not_enabled` y `resume_tracks`, así como los documentos del currículo y el estado del portafolio.

## Herramientas de creación de perfiles y búsqueda de empleos

### `create_profile`

Valida cada motor de procesamiento de datos activado y, a continuación, guarda el perfil en el archivo YAML.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `name` | cadena de texto | Obligatorio | Nombre completo registrado en el perfil. |
| `titles` | array de cadenas de texto | Obligatorio | Títulos de empleo objetivo, como `["Paralegal", "Legal Assistant"]`. |
| `location` | cadena de texto | Obligatorio | Ubicación destino, como `"New York, NY"`. |
| `resume_path` | cadena de texto | Obligatorio | Ruta a un archivo PDF o a un currículo en formato DOCX. |
| `resume_tracks` | Array de objetos | `null` | Cada entrada corresponde a una pista (track) del currículo; cada pista incluye `name` y, opcionalmente, un currículo completo `path`. Sweepy evalúa cada publicación según la pista a la que la dirige. |
| `portfolios` | Array de objetos | `null` | Entradas del portafolio; cada una con una lista opcional de `track`, una lista opcional de `url` o `path`, y una lista opcional de `pieces`. |
| `pieces_per_card` | Entero | `3` | Piezas del portafolio listadas en cada tarjeta. |
| `remote_only` | boolean | `false` | Restringe los resultados a puestos de trabajo 100% remotos. |
| `include_hybrid` | boolean | `true` | Mantiene los roles híbridos en los resultados. |
| `min_salary` | Entero | `0` | Salario base anual mínimo. Cero significa que no hay mínimo. |
| `must_have_skills` | Array de cadenas de texto | `null` | Términos relacionados con habilidades que mejoran el proceso de coincidencia. |
| `synonyms` | Array de arrays | `null` | Grupos de términos intercambiables, como `[["docs-as-code", "documentation as code"]]`. |
| `boards` | Objeto | `null` | Selecciones realizadas por cada motor; por ejemplo: `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. También es posible utilizar una lista de cadenas de texto de tipo `"engine:board"`. |
| `engines` | array de cadenas de texto | `null` | Identificadores del motor (engine IDs) que se deben activar, como `["jobspy", "ats", "keyed_api"]`. Reemplaza a `sources.enabled`. |
| `locale_sites` | array de cadenas de texto | `null` | Identificadores nacionales de los servicios que se deben activar, como `["reed"]`. Cada identificador debe corresponder al país del perfil correspondiente. |
| `custom_platforms` | Array de objetos | `null` | Dominios adicionales, cada uno con `name` y `domain`, como `[{"name": "Dice", "domain": "dice.com"}]`. |
| `platforms` | Objeto | `null` | Los conmutadores de plataforma se han fusionado en el bloque `platforms` del perfil. |
| `sources_config` | Objeto | `null` | La selección del motor se ha fusionado con el bloque `sources`. Cada motor se valida antes de la escritura. |
| `cache_config` | Objeto | `null` | Configuraciones de caché: `enabled` y `ttl_seconds`. |
| `orchestrator_config` | Objeto | `null` | Configuraciones de tiempo de espera y disyuntor de circuito. |
| `history_config` | Objeto | `null` | Configuraciones de ejecución cruzada que determinan qué publicaciones se omiten en el proceso de análisis. |
| `job_tracking` | boolean | `true` | Agrega las columnas de seguimiento del trabajo al archivo CSV y conserva los valores anteriores. |
| `export_formats` | array de cadenas de texto | `["pdf", "csv", "json"]` | Cualquier combinación de `pdf`, `csv` y `json`. |
| `output_dir` | cadena de texto | `null` | Carpeta para los archivos del proceso de limpieza. El valor predeterminado es `results`. |
| `timezone` | cadena de texto | `null` | Indica la hora en relación con los nombres de los archivos de informe; puede utilizarse como un nombre o como un desplazamiento horario (tipo `±HH:MM`). El valor predeterminado corresponde a la zona horaria de la máquina. |
| `report_config` | object | `null` | `style`, `cards_per_page`, `max_cards` y `max_postings`. Que `0` se refiera a `max_cards` significa “ilimitado”. |
| `assessment` | string | `"agent"` | Filtro de informes. `agent` bloquea un informe si alguna de las fichas tiene solo coincidencia de palabras clave. `keyword` permite los informes basados únicamente en palabras clave. |
| `output_filename` | cadena de texto | `null` | Ruta personalizada. El valor por defecto es `profiles/{name}_{title}.yaml`. Sweepy convierte ambas partes de la ruta a minúsculas y reemplaza cualquier carácter no alfanumérico por `_`. |

`orchestrator_config` toma el objeto `timeout_per_source_seconds` y los objetos `circuit_breaker` y `failure_threshold` y `cooldown_seconds`.

`history_config` recibe los valores de `enabled`, `retention_days`, `match` y `path`. `retention_days` utiliza por defecto el valor de `4`; `match` acepta los valores de `url` o `url+role`; y `path` utiliza por defecto el valor de `~/.sweepy/history.db`.

`portfolios` acepta una URL en línea, un archivo PDF local, texto en formato Markdown, un archivo en formato texto, o una lista de elementos. Asigne un nombre a cada elemento (`track`) para mantener un portafolio separado para cada proyecto, y luego envíe los elementos seleccionados a `submit_judgments` según las instrucciones indicadas (`portfolio_highlight`). Utilice [`set_portfolio`](#set_portfolio) para modificar el portafolio de un perfil que ya existe.

Devuelve `profile_path`, `enabled_engines`, `engines_not_enabled` y `resume_documents` del nuevo perfil. Cada entrada del currículo informa sobre su `path` y los elementos que la utilizan, sin el texto analizado.

### `set_portfolio` \{#set_portfolio\}

Agrega o reemplaza los portafolios que se envían con un perfil ya guardado. Se debe llamar a esta función después de que el usuario seleccione su nombre de perfil y el portafolio correspondiente.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena de texto | Obligatorio | Ruta a un archivo de perfil existente YAML. |
| `portfolios` | Array de objetos | `null` | Entradas a agregar. Una entrada sin `track` se aplica a todas las pistas. Pasa una lista vacía con `replace` para eliminar todos los portafolios. |
| `replace` | boolean | `false` | Borra los portafolios guardados antes de agregar los nuevos. `false` Conserva las entradas ya existentes para cada pista; sin embargo, las nuevas entradas no reciben nombre alguno. |
| `pieces_per_card` | Entero | `3` | Piezas del portafolio listadas por tarjeta. Deje este campo sin definir para mantener el valor almacenado. |

Puede pasar por los valores `portfolios`, `pieces_per_card` o por ambos. Una entrada puede contener, de forma opcional: una lista de `track`, una lista de `url` o `path`, y una lista de `pieces`; cada una de estas listas puede, a su vez, contener elementos del tipo `{title, url, tags}`.

Devuelve los valores `profile_path`, `resume_tracks`, `portfolio_configured`, `portfolio_sources`, `portfolio_pieces_per_card` y `portfolio_guidance`. Cuando el perfil no cuenta con un portafolio, `portfolio_guidance` indica qué preguntar al usuario.

### `run_sweep`

Inicia el proceso de cinco etapas y devuelve puntuaciones determinísticas basadas en la superposición de palabras clave. No recurre a la evaluación realizada por el modelo LLM.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena de texto | `null` | Ruta al perfil YAML. Cuando se omite, Sweepy utiliza el último perfil guardado; a continuación, el perfil más reciente que se encuentre en `profiles/`; y por último, el primer perfil convencional en el disco: `profiles/custom_profile.yaml`, `profiles/paralegal_nyc.yaml` o `config.sample.yaml`. |
| `deduplicate` | boolean | `true` | Fusiona URL repetidas y publicaciones que coincidan de diferentes foros para esta ejecución. |
| `include_seen` | boolean | `false` | Reporta publicaciones de barridos anteriores y actualiza su historial. |
| `include_dead` | boolean | `false` | Revisa de nuevo los anuncios que se confirmaron como inactivos en el último día. |
| `wait_seconds` | entero | `45` | Tiempo máximo de espera antes de que la llamada devuelva información sobre el progreso. Rango: 0 a 600 segundos. |
| `timestamp` | cadena de texto | `null` | La hora local del usuario para los nombres de los informes, según el formato `YYYY-MM-DD-HHMMSS` o ISO 8601. Un asistente proporciona la hora que ya conoce a partir de la conversación; esta hora se utiliza para marcar cada informe con la hora del usuario en lugar de la del servidor. |

Una limpieza en tiempo real (live sweep) suele durar más que el tiempo de espera establecido por el cliente. El proceso (pipeline) maneja esta diferencia ejecutándose en un hilo de fondo. Una llamada que devuelve `sweep_status: "running"` incluye también a `job_id`; pása ese identificador a `get_sweep_status` hasta que el estado cambie a `completed`.

Una segunda llamada con el mismo perfil y parámetros se une al trabajo en ejecución en lugar de iniciar uno nuevo. El proceso del servidor debe seguir funcionando. Los identificadores de los trabajos (job IDs) se almacenan en memoria en tiempo real; un reinicio los elimina.

Devuelve uno de tres tipos de datos (cargas útiles):

- Ejecución: `sweep_status`, `job_id`, `progress` junto con `step`, `total` y `label`, además de `elapsed_seconds`, `debug_log` y `message`.
- Completado: `sweep_status`, `job_id`, `discovered_count`, `new_count`, `previously_seen_count`, `active_count`, `top_match`, `top_roles`, `reports`, `job_ids`, `card_count`, `assessed_count`, `assessment_mode`, `assessment_required`, `skipped_sources`, `elapsed_seconds`, `debug_log` y `message`. `top_roles` corresponde a los primeros cinco roles.
- Fallido: `status: "error"`, `message`, `job_id` y `sweep_status: "failed"`.

Una ruta de perfil faltante o ilegible provoca el fracaso antes de que comience un trabajo. Ese error no contiene ningún marcador como `job_id`.

Cuando cada publicación descubierta es una repetición, `previously_seen_count` informa el número total y `active_count` informa cero. Llama a `run_sweep` con `include_seen` configurado en `true` para revisarlas.

Un proceso de limpieza (sweep) de tipo MCP escribe los mismos nombres de los artefactos que la línea de comando y agrega un marcador `mcp`, al igual que en los archivos `results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf` y sus correspondientes `.csv` y `.json`. Una interfaz de línea de comando (CLI) o un asistente automatizado escribe el nombre sin el marcador, de modo que la carpeta muestre qué ruta generó cada informe. Pasa el valor `timestamp` para estampar los archivos con la fecha y hora del usuario. Sin este parámetro, Sweepy obtiene la información de la hora del perfil a través de la clave `export.timezone`.

El asistente, la interfaz de línea de comandos (CLI) y `run_sweep` todos llaman a `run_sweep_pipeline`, por lo que escriben los mismos archivos a partir de una misma lista ordenada. El archivo PDF termina en `report_limit` y muestra el recuento total en la primera página. Los archivos CSV y JSON mantienen cada rol en el mismo orden. Incluso si no hay coincidencias en la búsqueda, se generan los formatos solicitados.

### `get_sweep_status`

Espera a que se complete el proceso de limpieza iniciado por `run_sweep` y luego informa su progreso.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `job_id` | cadena de texto | `null` | ID de la limpieza obtenido de `run_sweep`. Por defecto, se utiliza el último trabajo registrado. |
| `wait_seconds` | entero | `45` | Tiempo máximo de espera antes de que la llamada devuelva información sobre el progreso. Rango: 0 a 600 segundos. |

Cada respuesta devuelve los mismos campos que el resultado correspondiente a la entrada `run_sweep`. Si la entrada `job_id` falta o es desconocida, se genera un error que remite a la entrada `run_sweep`.

Una limpieza completada también carga sus tarjetas en la sesión en vivo; por lo tanto, `get_jobs`, `submit_judgments` y `render_report` funcionan una vez que el estado se muestra como `completed`.

### `get_jobs`

Devuelve los registros almacenados en la sesión actual, clasificados según la coincidencia de palabras clave o la puntuación de las solicitudes.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_stem` | cadena de texto | `null` | Identificador de perfil utilizado para cargar una sesión guardada, como `alex_rivera_paralegal`. |
| `results_dir` | cadena de texto | `"results"` | Carpeta que contiene a `report_session.json`. |
| `limit` | entero | `null` | Número de registros a devolver. Si se omite este parámetro, se devuelven todos los registros. Sweepy exige al menos un registro. |
| `needs_description` | booleano | `null` | `true` solo devuelve registros sin contenido textual; `false` solo devuelve registros con contenido textual. |

Devuelve los valores `count`, `session_count`, `needs_description_count` y `jobs`, así como los documentos del currículo (resume) correspondientes al perfil activo. Mientras se realiza una limpieza (sweep) de datos, el contenido enviado incluye también los valores `sweep_status`, `running_job_id` y `progress`, además de un aviso (`message`) que indica que dichos datos son anteriores a la limpieza en curso.
Una carta cuyo precio esté en una moneda distinta a la del perfil también conlleva `converted_currency`, `converted_min_amount`, `converted_max_amount`, `converted_period`, `fx_rate`, `fx_as_of`, y `converted_comp`. `min_amount`, `max_amount`, y `currency` se mantienen tal y como aparecieron en la publicación, así que la cifra convertida es una capa de visualización y nunca un filtro.

#### Documentos de currículo

`resume_documents` enumera una entrada por cada archivo de currículo. Cada entrada indica: `path`, el nombre del archivo; `tracks`, los programas que utilizan dicho archivo; y `text`, el documento analizado. Los archivos que comparten un mismo contenido solo se registran una vez, por lo que Sweepy nunca repite el mismo texto. El “payload” también incluye información adicional: `resume_default_path`, `resume_configured` y `resume_guidance`.

Tu asistente evalúa ese texto. Los marcadores `must_have_skills` y `synonyms` del perfil únicamente determinan si la solicitud cumple con los criterios de selección. La puntuación obtenida a partir de ellos se refiere al perfil en sí, no al candidato.

El asistente interpreta el archivo del mismo modo en que lo haría un reclutador: considera habilidades transferibles, alcance profesional, experiencia, herramientas utilizadas y otros aspectos relevantes. Luego asigna una puntuación según el sistema de seguimiento de candidatos (ATS) utilizado por la empresa.

- Un término incluido en una sección estándar marcada con `Experience` o `Skills` se considera como evidencia.
- Los mismos términos dentro de tablas, encabezados, pies de página, imágenes o barras laterales no se consideran relevantes para la evaluación.
- El asistente indica el sistema de seguimiento de candidatos utilizado (por ejemplo, Workday, Greenhouse, Lever, iCIMS, Taleo, Workable o SmartRecruiters).
- Todo lo que un analizador (parser) omitiría se incluye dentro de `concerns` en esa tarjeta.

Un archivo faltante o ilegible devuelve el valor `text` y no genera ningún error. La ruta del archivo sigue apareciendo en la pantalla, por lo que el asistente puede informar del problema.

### `submit_judgments`

Combina la evaluación de un asistente en una sola tarjeta o en un lote completo de tarjetas. Solo cambian los campos que no sean nulos.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `job_id` | cadena de texto | `null` | ID de la tarjeta estable (stable card) proveniente de `run_sweep` o `get_jobs`. Es obligatorio a menos que se proporcione `judgments`. |
| `match_pct` | Entero | `null` | Porcentaje de coincidencia entre 0 y 100. Lee primero el valor de `resume_documents`, luego evalúa el archivo según el método de análisis utilizado por el sistema ATS del anuncio. Al proporcionar este valor, la etiqueta de la tarjeta se cambia a `MATCH`. |
| `resume_track` | cadena de texto | `null` | Ruta del currículo que se mostrará en la tarjeta. |
| `resume_color` | Cadena de texto | `null` | Color del badge para esa pista. |
| `domain` | Cadena de texto | `null` | Dominio del rol que se muestra en la tarjeta. |
| `summary` | Cadena de texto | `null` | Texto resumido de la tarjeta. |
| `requirements` | cadena de texto | `null` | Texto de requisitos. |
| `alignment` | cadena de texto | `null` | Nota que conecta la información del currículo con el puesto de trabajo solicitado. |
| `concerns` | Cadena de texto | `null` | Factores que perjudican al candidato: requisitos no cumplidos, brechas en la experiencia profesional, incompatibilidad con el área de conocimiento del puesto, expectativas poco realistas en el lugar de trabajo, salario inferior al mínimo establecido, o contenido que no puede ser procesado por los sistemas informáticos correspondientes. |
| `has_extended_response` | boolean | `null` | Indica si un anuncio requiere respuestas por escrito. |
| `app_format` | cadena de texto | `null` | Formato de una aplicación, como un portal o un correo electrónico. |
| `comp` | cadena_de_caracteres | `null` | Línea de compensación. |
| `benefits` | cadena_de_caracteres | `null` | Línea de beneficios. |
| `page_theme` | cadena de texto | `null` | Sobrescripción del tema de la tarjeta. |
| `portfolio_fit` | Entero | `null` | Puntuación del portafolio de 0 a 100. La tarjeta la muestra como `PORTFOLIO FIT`. |
| `portfolio_highlight` | cadena_de_caracteres | `null` | Indica los elementos que se enviarán con esta solicitud. Una tarjeta sin este campo muestra los elementos guardados en el perfil. |
| `description` | cadena de texto | `null` | Cuerpo del mensaje publicado, leído desde la URL de la tarjeta que no pudo ser procesada por el sistema de limpieza de datos. |
| `judgments` | Array | `null` | Lista de objetos de juicio; cada uno incluye un `job_id` y cualquier campo adicional que se desee agregar. No combinarlo con `job_id`. |

Evalúe el documento, no el perfil. `get_jobs` devuelve el texto del currículo analizado en `resume_documents`, mientras que `must_have_skills` y `synonyms` proporcionan únicamente la información procesada de manera determinística. Anote todo lo que un analizador podría perderse en `concerns`, como las habilidades mostradas dentro de un gráfico en la barra lateral.

Devuelve la tarjeta fusionada como `job`. Un lote devuelve `applied`, `jobs` y `rejected`;`rejected` se refiere a cualquier entrada cuyo ID falta en la sesión.

### `import_jobs`

Añade funciones (roles) que investigaciones independientes han encontrado y verificado. Por defecto, Sweepy no las confirma.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `jobs_json` | cadena de texto | Obligatorio | JSON arreglo de registros de tarjeta. |
| `validate` | boolean | `false` | Ejecuta cada URL a través del comprobador de enlaces antes de su importación. |

Devuelve los valores `imported` y `skipped`. Una respuesta de límite de velocidad o de protección contra bots se considera “no verificada”, por lo que no demuestra que un anuncio ya no esté activo.

### `render_report`

Renderiza las tarjetas en formato PDF desde la sesión actual.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_stem` | cadena de texto | `null` | Identificador de perfil utilizado para cargar una sesión guardada. |
| `results_dir` | Cadena de texto | `"results"` | Carpeta para la salida predeterminada y la sesión guardada. |
| `output_filename` | cadena de texto | `null` | Ruta PDF explícita. Debe permanecer dentro del espacio de trabajo. Un valor vacío escribirá `{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf` en `results_dir`. Ese nombre coincide con los nombres fechados de la línea de comando y añade un marcador `mcp`. |
| `playbook` | Cadena de texto | `""` | Nota estratégica en texto plano. Se utilizan los símbolos «`&`» para indicar las escapas y los corchetes angulares; el texto contenido entre ellos se visualiza en negrita (`**bold**`). Los saltos de línea se convierten en nuevos renglones. El programa «Sweepy» guarda el texto junto con la sesión actual, de modo que una nueva llamada al mismo puede reutilizar el texto ya almacenado. Un valor vacío genera un «playbook» predeterminado (es decir, un conjunto de instrucciones fijas sin posibilidad de modificación). |
| `timestamp` | cadena de texto | `null` | La hora local del usuario para el nombre de archivo predeterminado, según la especificación `YYYY-MM-DD-HHMMSS` o el formato ISO 8601. Solo se aplica cuando `output_filename` está vacío. |

Devuelve los valores `pdf_report`, `pages`, `card_count`, `pdf_cards`, `pdf_limit` y `playbook_saved`. El valor `card_count` indica el número total de tarjetas en la sesión. El valor `pdf_cards` cuenta las tarjetas impresas en el PDF, mientras que el valor `pdf_limit` informa sobre los datos provenientes de `report_limit`.

Los perfiles utilizan por defecto el valor `report.assessment: "agent"`, lo que impide la generación de los informes correspondientes siempre que alguna tarjeta presente solamente coincidencias en las palabras clave utilizadas. Las listas de errores contienen los valores `unassessed_job_ids` y `unassessed_titles` para que el asistente sepa qué criterios utilizar al evaluar los perfiles. Puede establecer el valor `report.assessment: "keyword"` para permitir informes mixtos, o el valor `SWEEPY_REQUIRE_JUDGMENTS=1` para aplicar ciertos filtros a todos los perfiles; además, también existe el valor `export_report`.

## Herramientas de resultados e historial

### `get_results`

Lee la última información recopilada del disco. Nunca repite los procesos de exploración o evaluación.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_stem` | cadena de texto | `null` | Identificador de perfil que filtra los archivos de resultado. Omitirlo para leer el archivo de resultado más reciente. |
| `results_dir` | cadena de texto | `"results"` | Carpeta que contiene los archivos de resultado. |
| `limit` | Entero | `10` | Número de los puestos más importantes que se deben devolver. El valor está limitado al rango de 1 a 100. |

Devuelve `result_file`, `pdf_report`, `csv_report`, `total_roles` y `top_roles`. Cada rol contiene `title`, `company`, `location`, `match_score`, `match_kind`, `resume_track`, `domain`, `url` y `playbook`.

Las puntuaciones marcadas con `KEYWORD OVERLAP` son valores determinísticos obtenidos en la primera pasada del proceso. Utilice `get_jobs` y `submit_judgments` antes de presentarlas como resultados coincidentes.

### `export_report`

Reconstruye los archivos de informes a partir de un análisis previo (sweep) existente (JSON).

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `json_source` | cadena de texto | `null` | Ruta hacia la función de limpieza JSON. Tiene prioridad sobre `profile_stem`. |
| `profile_stem` | cadena de texto | `null` | Identificador de perfil utilizado para encontrar el último elemento que coincida con JSON. |
| `results_dir` | cadena de texto | `"results"` | Carpeta que contiene los archivos de resultado. |
| `formats` | arreglo de cadenas de texto | `["pdf"]` | Formatos de salida: `pdf`, `png`, `csv` o `json`. |
| `candidate_name` | cadena de texto | `"Job Seeker"` | Nombre en el encabezado del PDF. |
| `output_dir` | cadena de texto | `null` | Carpeta de salida. Por defecto, se utiliza la carpeta que contiene el archivo fuente JSON. |
| `job_tracking` | boolean | `null` | Agrega las columnas de seguimiento del trabajo a la exportación en formato CSV. Deja esta opción sin definir para seguir la configuración especificada por el perfil (`export.tracking`). |

Devuelve los valores `source_file`, `roles_exported`, `pdf_cards`, `pdf_limit`, `generated` y `errors`. El objeto `generated` contiene los valores `pdf`, `pdf_pages`, `png`, `csv`, `csv_rows` y `json` cuando la solicitud incluye dichos formatos. `pdf_cards` cuenta el número de tarjetas impresas en el PDF; `pdf_limit` proporciona los nombres de los documentos compilados a partir de los datos contenidos en `report_limit`. Una solicitud en formato PNG genera primero el archivo PDF correspondiente. La salida generada por JSON es almacenada en `{stem}_export.json`, por lo que nunca sobrescribe el archivo de inicio («sweep file») del proceso. La herramienta lee los datos contenidos en `profiles/<stem>.yaml`. El PDF reproduce el encabezado, la información de enrutamiento y otros elementos visuales utilizados en el proceso de compilación. En el caso de un PDF con límites especificados, estos se indican en la primera página; el archivo CSV, por su parte, almacena todas las filas de datos.

### `clear_history`

Olvida los anuncios reportados, de modo que la siguiente ronda de revisión pueda informar sobre ellos nuevamente.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena de texto | `null` | Ruta al perfil YAML. |
| `profile_stem` | cadena de texto | `null` | Identificador de perfil, como `alex_rivera_paralegal`. |

Devuelve los valores `scope`, `cleared` y `remaining`. Los historiales corresponden a cada perfil. Llame a la herramienta sin ningún parámetro después de realizar una limpieza (sweep) para borrar el perfil afectado por dicha operación. En caso de fallo, la herramienta leerá el estado del servidor en ejecución; por lo tanto, proporcione el valor `profile_path` o `profile_stem` tras un reinicio.

## Herramientas de conversión de documentos

### `convert_document`

Convierte los valores `.docx`, `.doc`, `.txt`, `.md` o `.pdf` en archivos PDF. Los archivos PDF de origen se transfieren sin modificaciones. Los archivos antiguos de tipo `.doc` requieren el uso de Microsoft Word para su procesamiento.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `document_path` | cadena de texto | Obligatorio | Ruta al archivo que se va a convertir. |
| `pdf_path` | cadena de texto | `null` | Ruta de salida. Por defecto, utiliza la carpeta de origen. |

Devuelve `pdf_path` y `source_path`.

### `convert_docx`

Convierte un currículo representado por el código DOCX en un archivo PDF utilizando los datos proporcionados por `python-docx` y `reportlab`. Si Microsoft Word está disponible, se utiliza como alternativa el método `docx2pdf`.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `docx_path` | cadena de texto | Obligatorio | Ruta al archivo `.docx` que contiene el currículo. |
| `pdf_path` | cadena de texto | `null` | Ruta de salida del archivo PDF. El valor por defecto es la carpeta DOCX. |

Devuelve el archivo PDF generado en `pdf_path`.

## Escribir rutas

Los herramientas que generan datos de salida los almacenan dentro de la carpeta «Sweepy». Cualquier archivo de destino que se encuentre fuera de dicha carpeta no será procesado correctamente, a menos que se cambie el valor de «`SWEEPY_ALLOW_EXTERNAL_WRITES`» a «`1`». Los archivos de entrada («reads») pueden ser de cualquier ruta que el proceso pueda abrir.
