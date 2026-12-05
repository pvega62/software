# Referencia del herramienta Sweepy MCP

> Consulte los trece herramientas disponibles en Sweepy MCP, incluyendo todos sus parámetros, valores por defecto, datos devueltos y consejos sobre su comportamiento.

El servidor MCP en `server.py` ofrece trece herramientas. La página de [integración de MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md) explica el proceso de registro y los flujos de trabajo comunes. Esta página enumera todas las opciones disponibles, lo que permite predecir el funcionamiento de cada herramienta antes de que un asistente la ejecute.

## Carga útil de la respuesta

Cada herramienta devuelve una cadena JSON dentro de un bloque de contenido de texto. Las respuestas correctas empiezan por `"status": "ok"`. Las respuestas fallidas empiezan por `"status": "error"` e incluyen un `message` que explica la causa. Un barrido fallido también informa de `job_id` y `sweep_status: "failed"`.

Un asistente activa una herramienta mediante una solicitud `tools/call`. Esta ejecuta un barrido con una espera de bloqueo prolongada:

```json title="Solicitud"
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

```json title="Respuesta, truncada"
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

## Indicaciones de comportamiento

Sweepy incluye cuatro anotaciones de tipo MCP para cada herramienta. Un servidor compatible lee estas indicaciones antes de invocar la herramienta correspondiente.

| Sugerencia | Significado |
|:-----|:--------|
| `readOnlyHint` | La llamada no conserva los cambios realizados. |
| `destructiveHint` | La llamada puede sobrescribir o eliminar archivos, perfiles o historial. |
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

## Motor y herramientas de entrevista

### `engine_catalog`

Informa las pruebas para elegir un motor y una junta. No elige.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Perfil guardado. Su ubicación determina el país y el estado que deciden qué juntas nacionales pueden atenderlo. |
| `location` | string | `null` | Ubicación para evaluar antes de que exista un perfil, como `"Sydney, Australia"`. Prevalece sobre la ubicación de un perfil guardado. |
| `country` | string | `null` | Código ISO o nombre del país, como `"GB"`. Prevalece sobre `search.country`. |

Devuelve `engines` (juntas, capacidades, estado de instalación, errores de preflight), `locale_boards` (una fila por cada junta nacional con `serves_country` y `serves_place`), `native_readers` (cuentas de semilla para el país), `profile` cuando se pasa una ruta, y `guidance`.

Llámalo antes de `configure_engines` o `create_profile`. OpenRoles informa `seeded_boards`, por lo que un asistente nunca tiene que pedir al usuario los slugs de empleador.

### `configure_engines`

Aplica una elección de motor y tablero a un perfil guardado. Las comprobaciones previas de los adaptadores se ejecutan antes de que Sweepy escriba el archivo.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | Obligatorio | Perfil guardado que se va a modificar. |
| `engines` | string array | `null` | IDs de motores para habilitar. Sustituye a `sources.enabled`; cualquier motor que omitas quedará desactivado. Déjalo sin establecer para reutilizar la lista actual. |
| `boards` | object | `null` | Selecciones de tablero por motor, como `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. También funciona una lista de `"engine:board"` strings. |
| `locale_sites` | string array | `null` | IDs de tableros nacionales para activar, como `["reed"]` o `["ethical"]`. Cada ID debe corresponder al país del perfil. |
| `sources_config` | object | `null` | Configuraciones adicionales de `sources` que se fusionan primero, como `{"keyed_api": {"providers": ["adzuna"]}}`. |
| `dry_run` | boolean | `false` | Valida el plan y lo informa sin escribir el archivo. |

Devuelve `profile_path`, `enabled_engines`, `boards_in_use`, `locale_boards`, `engines_not_enabled`, el bloque `sources` escrito, y `dry_run`.

### `profile_interview_questions`

Devuelve las preguntas del asistente, en orden, para que un asistente pueda realizar la misma entrevista en el chat.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | string | `null` | Perfil guardado cuyas respuestas sirven de base para todos los valores predeterminados. |

Devuelve `questions`, cada uno con `id`, `label`, `writes_to`, `answer_type`, `hint`, `required`, `default` y `choices`. Sweepy requiere únicamente `name`, `titles`, `location` y `resume_path`. La pregunta opcional `zip` refina el área con un código postal. La pregunta `radius` que sigue mide a partir de ese código o de la ciudad en `location`. Un barrido de metro funciona con la ciudad sola. Un código postal fuera de los Estados Unidos necesita su tabla de países, construida una vez con `python tools/fetch_geo_data.py --postal <CC>`. Cuando falta esa tabla, el radio recurre a la ciudad.

### `create_profile_from_interview`

Construye un perfil a partir de las respuestas de entrevista claveadas por id. de pregunta. El archivo utiliza la misma estructura que guarda el asistente.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `answers` | objeto | Obligatorio | Id. de pregunta a responder, como `{"name": "Alice", "titles": ["UX Writer"], "location": "New York, NY", "zip": "10032", "radius": "25 mi", "resume_path": "C:/cv/alice.pdf"}`. |
| `profile_path` | cadena | `null` | Perfil guardado para actualizar. Sus respuestas completan cada pregunta que omita el llamante. |
| `output_filename` | cadena | `null` | Ruta personalizada YAML. Por defecto, el perfil guardado; o `profiles/{name}_{title}.yaml` para uno nuevo. |

Devuelve `profile_path`, `enabled_engines`, `engines_not_enabled`, `resume_tracks`, los documentos de currículum y el estado del portafolio.

## Herramientas de perfil y difusión de información

### `create_profile`

Valida cada motor habilitado y luego crea el archivo de perfil YAML.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `name` | cadena de texto | Obligatorio | Nombre completo que se incluirá en el perfil. |
| `titles` | matriz de cadenas | Obligatorio | Títulos de empleo objetivo, como `["Paralegal", "Legal Assistant"]`. |
| `location` | cadena de texto | Obligatorio | Ubicación objetivo, como `"New York, NY"`. |
| `resume_path` | cadena de texto | Obligatorio | Ruta hacia un PDF o un currículo en formato DOCX. |
| `resume_tracks` | arreglo de objetos | `null` | Una entrada por cada puesto de trabajo; cada una incluye información adicional sobre el currículo (`name`) y, opcionalmente, otros datos complementarios (`path`). Sweepy evalúa cada publicación según el puesto al que corresponde. |
| `portfolios` | Una matriz de objetos | `null` | Entradas del portafolio; cada una con una lista opcional de `track`, `url` o `path`, y una lista opcional de `pieces`. |
| `pieces_per_card` | entero | `3` | Número de elementos del portafolio que se muestran en cada tarjeta, de 1 a 10. |
| `remote_only` | booleano | `false` | Restringe los resultados a puestos 100% remotos. |
| `include_hybrid` | booleano | `true` | Incluye puestos híbridos en los resultados. |
| `min_salary` | entero | `0` | Salario base anual mínimo. El valor cero indica que no hay requisito mínimo. |
| `must_have_skills` | arreglo de cadenas de texto | `null` | Términos relacionados con las habilidades que aumentan las posibilidades de coincidencia con los requisitos del puesto. |
| `synonyms` | arreglo de arreglos | `null` | Grupos de términos intercambiables, como `[["docs-as-code", "documentation as code"]]`. |
| `boards` | objeto | `null` | Selecciones por motor de tablero, en el formato que devuelve el selector del asistente, como `{"ats": ["greenhouse", "locale_boards"], "jobspy": ["indeed"]}`. También funciona una lista de `"engine:board"` cadenas. |
| `engines` | matriz de cadenas | `null` | Ids. de motores para habilitar, como `["jobspy", "ats", "keyed_api"]`. Sustituye a `sources.enabled`. |
| `locale_sites` | matriz de cadenas | `null` | Ids. de tableros nacionales para activar, como `["reed"]`. Cada id. debe corresponder al país del perfil. |
| `custom_platforms` | matriz de objetos | `null` | Dominios adicionales, cada uno con `name` y `domain`, como `[{"name": "Dice", "domain": "dice.com"}]`. |
| `platforms` | objeto | `null` | Información sobre las plataformas utilizadas, incorporada al bloque `platforms` del perfil. |
| `sources_config` | objeto | `null` | Selección del motor utilizado para procesar los datos, incorporada al bloque `sources` del perfil. Cada motor es validado antes de escribir los datos. |
| `cache_config` | Objeto | `null` | Ajustes de caché: `enabled` y `ttl_seconds`. |
| `orchestrator_config` | objeto | `null` | Configuraciones de tiempo de espera y mecanismos de detención automática de errores. |
| `history_config` | objeto | `null` | Parámetros que determinan qué publicaciones se omitirán durante el proceso de difusión de información. |
| `job_tracking` | boolean | `true` | Agrega las columnas de seguimiento de tareas al archivo CSV y mantiene los valores anteriores. |
| `export_formats` | matriz de cadenas | `["pdf", "csv", "json"]` | Cualquier combinación de `pdf`, `csv` y `json`. |
| `output_dir` | cadena | `null` | Carpeta para los archivos del barrido. El valor predeterminado es `results`. |
| `timezone` | cadena | `null` | Reloj detrás de los nombres de los informes, como nombre IANA u offset `±HH:MM`. El valor predeterminado es la zona horaria de la máquina. |
| `report_config` | objeto | `null` | `style`, `cards_per_page`, `max_cards` y `max_postings`. `0` para `max_cards` significa ilimitado. |
| `assessment` | cadena | `"agent"` | Compuerta del informe. `agent` bloquea un informe mientras cualquier tarjeta tenga solapamiento de palabras clave por sí sola. `keyword` permite informes con solo palabras clave. |
| `output_filename` | string | `null` | Ruta personalizada para el procesamiento de datos; por defecto, utiliza la ruta `profiles/{name}_{title}.yaml`. Sweepy convierte en minúsculas ambas partes de la ruta y reemplaza todos los caracteres no alfanuméricos por `_`. |

`orchestrator_config` toma el objeto `timeout_per_source_seconds` y los objetos `circuit_breaker`, junto con `failure_threshold` y `cooldown_seconds`.

`history_config` recibe como argumentos a `enabled`, `retention_days`, `match` y `path`. `retention_days` utiliza por defecto el valor de `4`; `match` acepta los valores de `url` o `url+role`; `path` utiliza por defecto el valor de `~/.sweepy/history.db`.

`portfolios` acepta una URL en línea, un archivo PDF local, texto en formato Markdown, un archivo en formato texto, o una lista de elementos. Asigne un nombre a cada elemento (`track`) para mantener un portafolio separado para cada pieza de trabajo, y luego envíe los elementos seleccionados a `submit_judgments` según las instrucciones indicadas (`portfolio_highlight`). Utilice [`set_portfolio`](#set_portfolio) para cambiar el portafolio asociado a un perfil que ya existe.

Devuelve `profile_path`, `enabled_engines`, `engines_not_enabled` y `resume_documents` del nuevo perfil. Cada entrada del currículo indica su `path` y las pistas (tracks) que la utilizan, sin el texto analizado (parsed).

### `set_portfolio`

Parámetro Tipo Valor predeterminado Descripción

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena de texto | Obligatorio | Ruta a un archivo de perfil existente YAML. |
| `portfolios` | Array de objetos | `null` | Entradas a agregar. Una entrada sin `track` se aplica a todas las pistas. Pase una lista vacía con `replace` para eliminar todos los portafolios. |
| `replace` | boolean | `false` | Elimina los portafolios guardados antes de agregar los nuevos. | `false` Conserva las entradas guardadas para cada pista que no sea nombrada en las nuevas entradas.
| `pieces_per_card` | Entero | `3` | Piezas del portafolio listadas por tarjeta. Deje este campo sin definir para mantener el valor almacenado. |

Pasa `portfolios`, `pieces_per_card` o ambos. Una entrada admite un `track` opcional, un `url` o `path` opcional y una lista opcional `pieces` de `{title, url, tags}`.

Devuelve `profile_path`, `resume_tracks`, `portfolio_configured`, `portfolio_sources`, `portfolio_pieces_per_card` y `portfolio_guidance`. Cuando el perfil no tiene portafolio, `portfolio_guidance` indica qué preguntar al usuario.

### `run_sweep`

Ruta al archivo del perfil a utilizar. Si se omite, Sweepy utiliza el último perfil guardado, luego el más reciente.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena_de_caracteres | `null` | Ruta al perfil YAML. Cuando se omite, Sweepy utiliza el último perfil guardado; a continuación, el perfil más reciente que se encuentre en `profiles/`; y por último, el primer perfil convencional en el disco: `profiles/custom_profile.yaml`, `profiles/paralegal_nyc.yaml` o `config.sample.yaml`. |
| `deduplicate` | boolean | `true` | Fusiona URL repetidas y publicaciones que coincidan de diferentes foros para esta ejecución. |
| `include_seen` | boolean | `false` | Reporta publicaciones de barridos anteriores y actualiza su historial. |
| `include_dead` | booleano | `false` | Vuelve a revisar las publicaciones confirmadas como muertas en el último día. |
| `wait_seconds` | Entero | `45` | El tiempo de espera más largo antes de que la llamada devuelva información sobre su progreso. Se mantiene en el rango de 0 a 600. |
| `timestamp` | cadena de texto | `null` | La hora local del usuario para los nombres de los informes, según el formato `YYYY-MM-DD-HHMMSS` o ISO 8601. Un asistente proporciona la hora que ya conoce a partir de la conversación, y esta se utiliza para marcar cada informe con la hora del usuario en lugar de la del servidor. |

Una operación de limpieza en tiempo real („live sweep“) suele durar más que el tiempo de espera establecido por el cliente. El proceso se encarga de cubrir ese intervalo ejecutándose en un hilo de fondo. Una llamada que devuelve el valor `sweep_status: "running"` incluye también el valor `job_id`; este identificador debe ser pasado a la función `get_sweep_status` hasta que el estado final sea `completed`.

Una segunda llamada con el mismo perfil y parámetros se une al trabajo en ejecución en lugar de iniciar otro nuevo. El proceso del servidor debe seguir funcionando. Los identificadores de los trabajos en ejecución permanecen en la memoria; un reinicio los elimina.

Devuelve uno de los tres tipos de resultados:

- Ejecución: `sweep_status`, `job_id`, `progress` con `step`, `total` y `label`, además de `elapsed_seconds`, `debug_log` y `message`.
- Completadas: `sweep_status`, `job_id`, `discovered_count`, `new_count`, `previously_seen_count`, `active_count`, `top_match`, `top_roles`, `reports`, `job_ids`, `card_count`, `assessed_count`, `assessment_mode`, `assessment_required`, `skipped_sources`, `elapsed_seconds`, `debug_log` y `message`. `top_roles` corresponde a los primeros cinco puestos.
- Error: `status: "error"`, `message`, `job_id` y `sweep_status: "failed"`.

Espera a que el trabajo iniciado por `job_id` finalice y luego informa sobre su progreso.

Cuando cada publicación descubierta es una repetición, `previously_seen_count` informa el número total de repeticiones y `active_count` informa cero. Llame a `run_sweep` con `include_seen` configurado en `true` para revisarlas.

Un barrido MCP escribe los mismos nombres de artefactos que la línea de comandos y añade un marcador `mcp`, como en `results/alex_rivera_paralegal_mcp_2026-10-27-223115.pdf` y sus archivos `.csv` y `.json` correspondientes. Una ejecución de CLI o asistente escribe el nombre sin el marcador, de modo que la carpeta muestre qué ruta generó cada informe. Pasa `timestamp` para estampar los archivos con la fecha y hora propias del usuario. Sin él, Sweepy lee el reloj desde `export.timezone` del perfil.

El asistente, la CLI y `run_sweep` llaman todos a `run_sweep_pipeline`, por lo que escriben los mismos archivos a partir de una misma lista ordenada. El PDF se limita a `report_limit` y indica el recuento total en la primera página. El CSV y JSON mantienen cada rol en el mismo orden. Un barrido sin coincidencias sigue escribiendo cada formato solicitado.

### `get_sweep_status`

Espera a que se complete la operación iniciada por `run_sweep` y informa sobre su progreso.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `job_id` | cadena_de_caracteres | `null` | ID de la limpieza obtenido de `run_sweep`. Por defecto, se utiliza el último trabajo realizado. |
| `wait_seconds` | Entero | `45` | El tiempo de espera más largo antes de que la llamada devuelva información sobre su progreso. Se mantiene en el rango de 0 a 600. |

Cada respuesta devuelve los mismos campos que el resultado correspondiente a `run_sweep`. Si `job_id` falta o es desconocido, se genera un error que remite a `run_sweep`.

Una limpieza final también carga sus tarjetas en la sesión en vivo; por lo tanto, `get_jobs`, `submit_judgments` y `render_report` funcionan una vez que el estado se muestra como `completed`.

### `get_jobs`

Devuelve los registros de tarjetas almacenados en la sesión actual, clasificados según la coincidencia de palabras clave o la puntuación del resultado enviado.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_stem` | cadena de texto | `null` | Identificador de perfil utilizado para cargar una sesión guardada, como `pedro_writer`. |
| `results_dir` | cadena_de_caracteres | `"results"` | Carpeta que contiene a `report_session.json`. |
| `limit` | Entero | `null` | Número de tarjetas a devolver. Omítalo para devolver todas las tarjetas. Sweepy exige que se devuelva al menos una tarjeta. |
| `needs_description` | boolean | `null` | `true` devuelve únicamente tarjetas sin contenido de publicación. `false` devuelve únicamente tarjetas con contenido de publicación. |

Devuelve los valores `count`, `session_count`, `needs_description_count` y `jobs`, así como los documentos de resumen del perfil activo. Mientras se realiza una limpieza (sweep), el contenido enviado añade los valores `sweep_status`, `running_job_id` y `progress`, además de un aviso (`message`) que indica que dichas tarjetas (cards) existían antes de dicha limpieza.

#### Documentos de currículo

`resume_documents` enumera una entrada por archivo de currículum. Cada entrada indica `path`, los `tracks` que usan ese archivo y `text`, el documento analizado. Los tracks que comparten un archivo comparten una entrada, así que Sweepy nunca repite el texto. La carga útil también incluye `resume_default_path`, `resume_configured` y `resume_guidance`.

Tu asistente evalúa ese texto. Los campos `must_have_skills` y `synonyms` del perfil solo determinan si el candidato cumple con los requisitos básicos. La puntuación obtenida a partir de estos campos mide el rendimiento del mismo, no del candidato en sí.

El asistente lee el archivo del mismo modo en que lo haría un reclutador: considera habilidades transferibles, experiencia, conocimientos del sector, herramientas utilizadas y otros aspectos relevantes. Luego asigna una puntuación al archivo según lo interpreta el sistema de seguimiento de candidatos (ATS, por sus siglas en inglés) utilizado por la empresa que publicó el anuncio.

- Cualquier término presente en las secciones estándar `Experience` o `Skills` cuenta como evidencia válida para la evaluación.
- El mismo término que aparezca dentro de tablas, encabezados, pies de página, imágenes o barras laterales de dos columnas no se tiene en cuenta, ya que su importancia es menor.
- El asistente indica la familia ATS cuando el enlace de solicitud lo revela, como Workday, Greenhouse, Lever, Ashby, iCIMS, Taleo, Workable o SmartRecruiters.
- Todo lo que el sistema de análisis omita o no pueda procesar se incluye en el campo `concerns`.

Un archivo faltante o ilegible devuelve el valor `text` y no genera ningún error. La ruta del archivo sigue apareciendo en la salida, por lo que el asistente puede informar del problema.

### `submit_judgments`

La evaluación realizada por el asistente se incorpora en una única tarjeta de información sobre el candidato o en un lote completo de tarjetas. Solo los campos que no contengan valores nulos se modifican.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `job_id` | cadena de texto | `null` | ID de la tarjeta estable (stable card) proveniente de `run_sweep` o `get_jobs`. Es obligatorio a menos que se proporcione `judgments`. |
| `match_pct` | Entero | `null` | Porcentaje de coincidencia entre 0 y 100. Lea primero el valor de `resume_documents`, luego califique el archivo según el método de análisis (ATS) utilizado en el post. Al proporcionar este valor, la etiqueta del elemento se cambiará a `MATCH`. |
| `resume_track` | cadena_de_caracteres | `null` | Ruta del currículo que se mostrará en la tarjeta. |
| `resume_color` | Cadena de texto | `null` | Color del badge para esa pista. |
| `domain` | Cadena de texto | `null` | El dominio del rol que se muestra en la tarjeta. |
| `summary` | Cadena de texto | `null` | Texto resumido de la tarjeta. |
| `requirements` | cadena_de_caracteres | `null` | Texto de requisitos. |
| `alignment` | cadena_de_caracteres | `null` | Tenga en cuenta que esto conecta las pruebas de su currículo con el puesto de trabajo solicitado. |
| `concerns` | string | `null` | Factores que desventajan al candidato: requisitos no cumplidos, brechas en la experiencia profesional, incompatibilidad con el área de conocimiento requerida, expectativas del puesto no satisfechas, salario por debajo del mínimo establecido, o contenido que no podría ser procesado o interpretado adecuadamente por los sistemas correspondientes. |
| `has_extended_response` | boolean | `null` | Marca una publicación que requiere respuestas escritas. |
| `app_format` | Cadena de texto | `null` | Formato de la aplicación, como un portal o un correo electrónico. |
| `comp` | cadena_de_caracteres | `null` | Línea de compensación. |
| `benefits` | cadena_de_caracteres | `null` | Línea sobre beneficios. |
| `page_theme` | cadena_de_caracteres | `null` | Sobrescripción del tema de la tarjeta. |
| `portfolio_fit` | Entero | `null` | Puntuación del portafolio que varía de 0 a 100. La tarjeta la muestra como `PORTFOLIO FIT`. |
| `portfolio_highlight` | cadena | `null` | Nombra los elementos que se enviarán con esta aplicación; una tarjeta sin este campo enumera los elementos guardados en el perfil. |
| `description` | cadena | `null` | Cuerpo del mensaje publicado, leído desde la URL de la tarjeta (en caso de que Sweepy no haya podido analizarla correctamente). |
| `judgments` | array | `null` | Lista de objetos relacionados con la tarjeta, cada uno incluyendo un campo adicional (`job_id`). No combinar este campo con `job_id`. |

Se evalúa el documento, no el perfil: `get_jobs` devuelve el texto del currículo analizado (`resume_documents`), mientras que `must_have_skills` y `synonyms` proporcionan datos utilizados únicamente para el proceso de análisis. Registra cualquier información que el analizador omita (`concerns`), como las habilidades mostradas en gráficos laterales.

Se devuelve la tarjeta fusionada en formato PDF (`job`); una solicitud en lotes incluye `applied`, `jobs` y `rejected`; `rejected` indica los elementos cuyo identificador falta en la sesión actual.

### `import_jobs` Añade roles encontrados y verificados mediante investigación independiente; por defecto, Sweepy no los confirma

Parámetro Tipo Valor por defecto Descripción

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `jobs_json` | booleano | | Comprueba cada URL antes de su importación. |
| `validate` | boolean | `false` | Procesa cada URL con el comprobador de enlaces antes de su importación. |

Se devuelven los valores «`imported`» y «`skipped`». Las respuestas relacionadas con límites de uso o protección contra bots se consideran no verificadas, por lo que no demuestran que una publicación esté desactivada.

### `render_report`

Genera un PDF con las tarjetas de la sesión actual.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_stem` | cadena de texto | `null` | Identificador de perfil utilizado para cargar una sesión guardada. |
| `results_dir` | cadena de texto | `"results"` | Carpeta para la salida predeterminada y la sesión guardada. |
| `output_filename` | cadena_de_caracteres | `null` | Ruta explícita al archivo PDF. Debe estar dentro del espacio de trabajo. Un valor vacío escribirá «`{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf`» en «`results_dir`». Este nombre coincide con los nombres especificados en la línea de comando y añade un marcador «`mcp`». |
| `playbook` | Cadena de texto | `""` | Nota de estrategia en texto plano. Los símbolos `&` y los corchetes angulares se renderizan en negrita (`**bold**`). Los saltos de línea se convierten en nuevos renglones. Sweepy guarda el texto junto con la sesión, por lo que una nueva llamada sin esta opción reutiliza el texto ya almacenado. Un valor vacío sin texto guardado genera un “playbook” predeterminado. |
| `timestamp` | cadena de texto | `null` | La hora local del usuario para el nombre de archivo predeterminado, en formato `YYYY-MM-DD-HHMMSS` o ISO 8601. Solo se aplica cuando `output_filename` está vacío. |

Devuelve `pdf_report`, `pages`, `card_count`, `pdf_cards`, `pdf_limit` y `playbook_saved`. `card_count` cuenta cada tarjeta en la sesión. `pdf_cards` cuenta las tarjetas que imprimió el PDF, y `pdf_limit` informa el resumen de `report_limit`.

Los perfiles por defecto están configurados en `report.assessment: "agent"`, lo que impide la visualización de los resultados mientras alguna tarjeta tenga solamente coincidencias de palabras clave. Las opciones `unassessed_job_ids` y `unassessed_titles` se utilizan para indicar los errores que deben ser considerados; esto ayuda al asistente a tomar las decisiones adecuadas. Puede establecerse `report.assessment: "keyword"` para permitir informes mixtos, o `SWEEPY_REQUIRE_JUDGMENTS=1` para aplicar ciertas restricciones a todos los perfiles, o incluso `export_report` para configuraciones específicas.

## Herramientas de resultados e historial

### `get_results`

Lee la información más reciente sobre el proceso de limpieza (sweep) almacenada en el disco (JSON). Nunca ejecuta nuevamente los procedimientos de detección ni de puntuación.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_stem` | cadena de texto | `null` | Identificador del perfil que filtra los archivos de resultado. Omítalo para leer el archivo de resultado más reciente. |
| `results_dir` | cadena de texto | `"results"` | Carpeta que contiene los archivos de resultado. |
| `limit` | entero | `10` | Número de roles principales a devolver; rango: 1 a 100. |

Devuelve `result_file`, `pdf_report`, `csv_report`, `total_roles` y `top_roles`. Cada rol contiene `title`, `company`, `location`, `match_score`, `match_kind`, `resume_track`, `domain`, `url` y `playbook`.

Las puntuaciones marcadas como `KEYWORD OVERLAP` son valores determinísticos obtenidos en la primera pasada. Usa `get_jobs` y `submit_judgments` antes de presentarlos como coincidencias.

### `export_report`

Reconstruye los archivos de informe a partir de un análisis previo (JSON).

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `json_source` | cadena de texto | `null` | Ruta al análisis (JSON); tiene prioridad sobre `profile_stem`. |
| `profile_stem` | cadena de texto | `null` | Identificador del perfil utilizado para encontrar la última coincidencia (JSON). |
| `results_dir` | cadena de texto | `"results"` | Carpeta que contiene los archivos de resultado. |
| `formats` | arreglo de cadenas de texto | `["pdf"]` | Formatos de salida: `pdf`, `png`, `csv` o `json`. |
| `candidate_name` | cadena de texto | `"Job Seeker"` | Nombre que se mostrará en el encabezado del PDF. |
| `output_dir` | cadena de texto | `null` | Carpeta de salida; por defecto, es la misma que contiene el archivo fuente (JSON). |
| `job_tracking` | booleano | `null` | Incluir columnas de seguimiento del trabajo en la exportación en CSV; déjalo desactivado para seguir la configuración del perfil (`export.tracking`). |

Devuelve `source_file`, `roles_exported`, `pdf_cards`, `pdf_limit`, `generated` y `errors`. El objeto `generated` contiene `pdf`, `pdf_pages`, `png`, `csv`, `csv_rows` y `json` cuando la solicitud incluye esos formatos. `pdf_cards` cuenta las tarjetas que imprimió el PDF y `pdf_limit` nombra el resumen de `report_limit`. Una solicitud de PNG renderiza primero el PDF. La salida JSON escribe `{stem}_export.json`, por lo que nunca sobrescribe el archivo del barrido que la alimenta. La herramienta lee `profiles/<stem>.yaml`. El PDF repite el encabezado del barrido, la ruta del portafolio y el límite máximo. Un PDF con límite máximo indica su propio límite en la primera página, y el CSV conserva cada fila.

### `clear_history`

Olvida los resultados ya reportados para que el siguiente análisis pueda volver a generarlos.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `profile_path` | cadena de texto | `null` | Ruta al perfil (YAML). |
| `profile_stem` | cadena de texto | `null` | Identificador del perfil (`pedro_writer`). |

Devuelve `scope`, `cleared` y `remaining`. Los registros históricos se guardan por perfil; llama a la herramienta sin estos parámetros después de un análisis para borrar los datos del perfil correspondiente. En ese caso, se lee el estado del servidor en ejecución; utiliza `profile_path` o `profile_stem` después de reiniciar.

## Herramientas de conversión de documentos

### `convert_document`

Convierte `.docx`, `.doc`, `.txt`, `.md` o `.pdf` en PDF. Los archivos en formato legado (`.doc`) requieren procesamiento con Microsoft Word.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `document_path` | cadena de texto | Obligatorio | Ruta del archivo que se va a convertir. |
| `pdf_path` | cadena de texto | `null` | Ruta de salida. Por defecto, utiliza la carpeta de origen. |

Devuelve los valores de `pdf_path` y `source_path`.

### `convert_docx`

Convierte un DOCX currículum a PDF con `python-docx` y `reportlab`. Cuando Microsoft Word está disponible, recurre a `docx2pdf`.

| Parámetro | Tipo | Valor por defecto | Descripción |
|:----------|:-----|:--------|:------------|
| `docx_path` | cadena | Obligatorio | Ruta al archivo `.docx`. |
| `pdf_path` | cadena_de_caracteres | `null` | Ruta de salida. Por defecto, utiliza la carpeta DOCX. |

Devuelve `pdf_path`.

## Escribir rutas

Los herramientas que generan salida la guardan dentro de la carpeta “Sweepy”. Cualquier intento de ejecución que se produzca fuera de esa carpeta fallará, a menos que se cambie el valor de `SWEEPY_ALLOW_EXTERNAL_WRITES` a `1`. Los archivos de entrada pueden estar en cualquier ruta que el proceso pueda abrir.
