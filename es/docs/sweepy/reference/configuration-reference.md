# Referencia de configuración del perfil

> Consulte todos los ajustes que acepta un perfil de Sweepy, incluyendo filtros de búsqueda, fuentes de empleos, diseño de informes y formatos de exportación.

Esta página enumera todos los ajustes que acepta un perfil de Sweepy. Manténgala abierta mientras edita su perfil. Para una guía paso a paso, consulte [Configuración de Sweepy](https://pvega62.github.io/software/es/docs/sweepy/setup.md).

## Dónde se guardan los perfiles

Comience desde el archivo `profiles/` o utilice un perfil predefinido. Copie un modelo, cámbiele el nombre y edite los valores.

Un perfil contiene toda su configuración. Cree tantos perfiles como desee. Sweepy almacena la información adicional fuera del perfil, en la caché de descubrimiento, la base de datos de historial y las carpetas `config.sample.yaml` y `profiles/paralegal_nyc.yaml`.

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

Utilice espacios para la indentación; los tabuladores no son compatibles con este formato. Un solo tabulador puede hacer que todo el perfil sea ilegible.

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
Un perfil contiene toda tu configuración. Puedes crear tantos perfiles como quieras: uno por ciudad o familia de roles. Sweepy almacena el estado de las búsquedas fuera del perfil, en la caché de descubrimiento, en la base de datos de historial y en las carpetas `logs/` y `results/`.
:::

:::caution
Saca sangría con espacios, nunca con tabulaciones. YAML no admite tabulaciones, y una sola tabulación de más hace que todo el perfil sea ilegible.
:::

## Tabla de configuración

El ejemplo a continuación muestra el perfil completo de Alex. Las líneas que comienzan con `#` funcionan como comentarios, y Sweepy las ignora:

```yaml title="profiles/paralegal_nyc.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile (New York City)
# ─────────────────────────────────────────────────

# Your name. It appears in the PDF report header.
name: "Alex Rivera"

# Set true to write rotating debug logs under logs/.
debug: false

# ─── Job search ───────────────────────────────────
search:
  # Every title Sweepy searches at the same time.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Optional. A SOC sector adds its own titles and recognition list.
  # sectors: ["23"]

  # Your target market.
  location: "New York, NY"
  country: "US"             # optional, resolved from the place when omitted
  zip: "10029"              # postal code for the radius filter
  radius_miles: 20          # radius_km outside the United States
  # nationwide: false       # true ignores the location filter

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false
  include_remote: true

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

  # Request budgets. Titles beyond the cap still recognize board postings.
  max_queries: 12
  max_query_pairs: 12

  # Optional filters. English terms only, and a filter that would empty the
  # sweep backs out and says so.
  # shifts: [first, second]
  # schedules: [full-time]
  # credentials_required: [paralegal certificate]
  # credentials_excluded: [JD]

  # Titles that look close and are a different job.
  # exclude_titles: ["attorney", "counsel"]

  # Unreadable locations: keep drops nothing, drop removes the posting.
  unknown_location: keep

  # Text backfill for the top roles that arrive without a body.
  backfill: true
  backfill_limit: 40

# ─── Resume ───────────────────────────────────────
resume:
  # Path to a PDF or DOCX resume. Forward slashes work on Windows.
  path: "Alex_Rivera_Resume.pdf"

  # Terms that carry the most weight when Sweepy scores a posting.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # 1.0 is standard. Raise it to reward exact skill matches.
  keywords_weight: 1.5

  # Interchangeable terms. Sweepy matches every member of a group either way.
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]

  # Optional: one resume per role family. Sweepy picks the best fit for each posting.
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]

# ─── Platforms ────────────────────────────────────
# Legacy switches. Both `platforms.<reader>` and `sources.<reader>.enabled`
# must be true, so either one turns the reader off.
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  smartrecruiters: true
  workday: true
  personio: true
  recruitee: true
  rippling: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
  # Optional. Omit it and Sweepy runs JobSpy plus the native ATS readers.
  enabled: [jobspy, ats, keyed_api]

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Leave a list empty to fall back to the seed lists in data/sources/.
  ashby:
    orgs:
      - "crosby"
      - "normlaw"
      - "hargrove-firm"
      - "lawhive"
  workable:
    slugs:
      - "shegerianand-associates-1"
      - "harper-james"
      - "legalvision"
  builtinnyc:
    enabled: true
    categories:
      - "jobs/legal"
      - "jobs/legal/search/paralegal"

  # Keyed aggregators read their keys from the environment, never this file.
  keyed_api:
    enabled: true
    providers: [adzuna, usajobs]
    results_per_title: 25

# ─── Cache and history ────────────────────────────
cache:
  enabled: true
  ttl_seconds: 3600       # reuse discovery results for an hour

history:
  enabled: true
  retention_days: 4       # hide a reported posting for four days
  match: "url+role"       # "url" matches only an identical posting address
  path: null              # null uses ~/.sweepy/history.db

orchestrator:
  timeout_per_source_seconds: 180
  circuit_breaker:
    failure_threshold: 5
    cooldown_seconds: 30

# ─── Report layout ────────────────────────────────
report:
  style: "cards"          # "cards" (default) or "legacy"
  cards_per_page: 6       # cards on each PDF page
  max_cards: 24           # 0 or less shows every match; the smaller cap wins
  max_postings: 300       # ceiling on the scored list before the PDF cap
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments
  handoff: true           # one search link per blocked channel

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## Cada configuración

Sweepy recurre a los valores predeterminados siguientes para cualquier configuración que omitas. Una barrida útil necesita una fuente de título y un lugar: `search.titles` o `search.sectors`, además de `search.location`, `search.locations` o `search.nationwide`. `resume.path` es opcional cuando `must_have_skills` proporciona los términos de puntuación.

| Sección | Clave | Obligatorio | Valor por defecto | Descripción |
|:--------|:----|:--------:|:-------:|:------------|
| Nivel superior | `name` | No | `"Job Seeker"` | Tu nombre. Aparece en el encabezado del informe PDF. |
| Nivel superior | `debug` | No | `false` | Establecer que `true` escriba registros de depuración rotativos en `logs/`. |
| `search` | `titles` | Sí* | `[]` | Títulos de empleo a los que te diriges. Sweepy busca cada título al mismo tiempo. Necesario a menos que `sectors` llene la lista. |
| `search` | `sectors` | No | `[]` | Códigos de sector de la Clasificación Ocupacional Estándar (SOC). Consulta [Sectores laborales](https://pvega62.github.io/software/es/docs/sweepy/reference/sectors.md). |
| `search` | `sector` | No | `""` | Abreviatura de un solo sector para `sectors`. |
| `search` | `title_aliases` | No | `{}` | Un mapa desde un título hasta las palabras que también coinciden con él. Los alias también se convierten en consultas. |
| `search` | `exclude_titles` | No | `[]` | Títulos que parecen similares pero corresponden a un empleo distinto. Una exclusión solo se aplica cuando ningún sector seleccionado desea ese título. |
| `search` | `location` | Sí* | `""` | Tu mercado, escrito como `"City, State"` o `"City, Country"`. Necesario a menos que `locations` o `nationwide` cubran la búsqueda. |
| `search` | `locations` | No | `[]` | Más de un lugar donde guardar. Sobrescribe `location` para el filtrado. |
| `search` | `primary_location` | No | `""` | El único lugar donde buscan los motores de consulta. Recurre a `location`, luego a la primera entrada de `locations`, y después a `zip`. |
| `search` | `country` | No | `""` | Código de dos letras o nombre del país. Establece el índice de Indeed y Adzuna, las líneas de semilla, el idioma del título y la puerta de enlace por país. |
| `search` | `zip` | No | `""` | Código postal para el filtro de radio. La comprobación incluye la tabla de Estados Unidos. Construye otro país con `python tools/fetch_geo_data.py --postal <CC>`. Un código que falte en la tabla recurre a la ciudad. |
| `search` | `radius_miles` | No | `0` | Radio en millas. `0` omite la expansión. |
| `search` | `radius_km` | No | `0` | Radio en kilómetros. |
| `search` | `radius_unit` | No | país | `mi` o `km`. Anula la unidad implícita por la clave. |
| `search` | `nationwide` | No | ningún lugar | `true` ignora el filtro de ubicación. Tiene como valor predeterminado `true` solo cuando el perfil deja el lugar vacío. |
| `search` | `remote_only` | No | `false` | Establecer `true` para conservar únicamente roles remotos. |
| `search` | `include_remote` | No | `true` | Establecer `false` para eliminar roles remotos. |
| `search` | `include_hybrid` | No | `true` | Establecer que `false` elimine los roles híbridos. |
| `search` | `min_salary` | No | `0` | Suelo salarial anual, leído en la moneda del país del perfil. `0` desactiva el filtro. |
| `search` | `salary_from_description` | No | `true` | Leer rangos salariales desde el texto de la oferta cuando una bolsa no publica salarios estructurados. |
| `search` | `shifts` | No | `[]` | Conservar estos turnos. Términos en inglés como `first`, `second`, `third`, `night`, `rotating`. |
| `search` | `schedules` | No | `[]` | Conservar estos horarios. `full-time`, `part-time`, `weekend`, `seasonal`. |
| `search` | `credentials_required` | No | `[]` | Conservar las ofertas que mencionen uno de estos términos. |
| `search` | `credentials_excluded` | No | `[]` | Eliminar las ofertas que mencionen uno de estos términos. |
| `search` | `max_queries` | No | `12` | Títulos enviados por ubicación. Los títulos que superen el límite siguen reconociendo las ofertas de la bolsa. |
| `search` | `max_query_pairs` | No | `12` | Límite superior en títulos por ubicaciones. |
| `search` | `max_locale_queries` | No | `4` | Títulos en idioma local enviados por barrido. `0` envía todos. |
| `search` | `unknown_location` | No | `"keep"` | `keep` conserva una publicación con un lugar ilegible. `drop` la elimina. |
| `search` | `locale` | No | país | Idioma del título. Sobrescribe el mapeo de país. |
| `search` | `backfill` | No | `true` | Obtener texto de publicación para los puestos principales que llegaron sin cuerpo. |
| `search` | `backfill_limit` | No | `40` | Puestos obtenidos por barrido durante el relleno. |
| `resume` | `path` | No | `""` | Ruta a tu archivo PDF o Word de currículum (DOCX). Déjala vacía para puntuar con `must_have_skills`. |
| `resume` | `must_have_skills` | No | `[]` | Términos que reciben la mayor puntuación. |
| `resume` | `keywords_weight` | No | `1.0` | Factor de ponderación para las coincidencias de habilidades; valores más altos indican mayor importancia de la superposición de habilidades. |
| `resume` | `synonyms` | No | `[]` | Grupos de términos intercambiables; consulte [Sinónimos de currículo](#resume-synonyms). |
| `resume` | `tracks` | No | `[]` | Un único currículo por familia de roles; consulte [Rutas de desarrollo profesional](#resume-tracks). |
| `resume.tracks[]` | `name` | Sí | n/a | La etiqueta se muestra en el informe y en la insignia correspondiente a la ruta de desarrollo profesional. |
| `resume.tracks[]` | `path` | Sí | n/a | Enlace al PDF del currículo o al archivo relacionado con esa ruta. |
| `resume.tracks[]` | `color` | No | `#1D4ED8` | Color del distintivo como código hexadecimal o nombre de color como `navy`. |
| `resume.tracks[]` | `route_keywords` | No | `[]` | Palabras clave que asignan un puesto a esa ruta de desarrollo profesional. |
| `platforms` | `greenhouse` | No | `true` | Ejecutar búsquedas en Greenhouse. |
| `platforms` | `ashby` | No | `true` | Ejecutar búsquedas en Ashby. |
| `platforms` | `lever` | No | `true` | Realizar búsquedas en Lever. |
| `platforms` | `workable` | No | `true` | Realizar búsquedas en Workable. |
| `platforms` | `smartrecruiters` | No | `true` | Ejecutar búsquedas en SmartRecruiters. |
| `platforms` | `workday` | No | `true` | Ejecutar búsquedas en Workday. |
| `platforms` | `personio` | No | `true` | Ejecutar búsquedas de Personio. |
| `platforms` | `recruitee` | No | `true` | Ejecutar búsquedas de Recruitee. |
| `platforms` | `rippling` | No | `true` | Ejecutar búsquedas de Rippling. |
| `platforms` | `aggregators` | No | `false` | Consultar fuentes de información laboral gratuitas como Remotive y Adzuna. |
| `platforms` | `custom` | No | `[]` | Dominios de sistemas de seguimiento de candidatos (ATS); cada entrada requiere los campos `name`, `domain` y `enabled`. |
| `sources` | `enabled` | No | `["jobspy", "ats"]` | Motores para ejecutar. Añade `hirehunt`, `openroles`, `jobdrop`, `free_api` o `keyed_api` después de instalar o configurar cada uno. Consulta [Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.linkedin` | No | `true` | Consultar LinkedIn mediante `python-jobspy`. |
| `sources` | `jobspy.indeed` | No | `true` | Consultar Indeed mediante `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | No | `true` | Consultar Glassdoor mediante `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | No | `true` | Consultar ZipRecruiter mediante `python-jobspy`. |
| `sources` | `jobspy.sites` | No | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | Listas de JobSpy como una lista. Tiene prioridad sobre los booleanos de estilo `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | No | `true` | Recupera el texto completo de las publicaciones para el proceso de puntuación; establece `false` para obtener resultados más rápidos, aunque con puntuaciones más bajas. |
| `sources` | `jobspy.proxies` | No | `[]` | Los destinos de los proxies se escriben como `user:pass@host:port`. Las credenciales del proxy permanecen en tu ordenador. |
| `sources` | `jobspy.user_agent` | No | `null` | Agente de usuario para las solicitudes de JobSpy. Omítelo para usar el valor predeterminado de Chrome integrado. |
| `sources` | `greenhouse.enabled` | No | `true` | Activar o desactivar la fuente Greenhouse. |
| `sources` | `greenhouse.boards` | No | `[]` | Tokens de la lista de Greenhouse. Si está vacío, se recurre a `data/sources/greenhouse_boards.txt`. |
| `sources` | `greenhouse.discovery` | No | `"standard"` | `broad` añade los 619 identificadores de entrada empaquetados a cualesquiera `boards` nombres. |
| `sources` | `greenhouse.concurrency` | No | `1` | Los tableros se leen de una sola vez. El modo Amplio usa por defecto `20`. |
| `sources` | `ashby.enabled` | No | `true` | Activa o desactiva la fuente Ashby. |
| `sources` | `ashby.orgs` | No | `[]` | Identificadores de entrada de la organización Ashby. Si está vacío, se recurre a `data/sources/ashby_orgs.txt`. |
| `sources` | `lever.enabled` | No | `true` | Activa o desactiva la fuente “Gate the Lever”. |
| `sources` | `lever.companies` | No | `[]` | Tokens de la empresa Lever. En caso de vacío, se utiliza `data/sources/lever_companies.txt`. |
| `sources` | `workable.enabled` | No | `true` | Activa o desactiva la fuente funcional. |
| `sources` | `workable.slugs` | No | `[]` | Nombres de cuentas viables para uso. En caso de vacío, se utiliza por defecto `data/sources/workable_slugs.txt`. |
| `sources` | `smartrecruiters.enabled` | No | `true` | Activa o desactiva la fuente SmartRecruiters. |
| `sources` | `smartrecruiters.slugs` | No | `[]` | Identificadores de empresa. Si está vacío, se recurre a `data/sources/smartrecruiters_slugs.txt`. |
| `sources` | `smartrecruiters.country` | No | `""` | Se aplica un filtro de código país ISO de dos letras antes de que el lector obtenga el cuerpo de una publicación. |
| `sources` | `smartrecruiters.max_details` | No | `40` | Obtenición del cuerpo por empleador tras el emparejamiento de títulos. |
| `sources` | `workday.enabled` | No | `true` | Activa o desactiva la fuente Workday. |
| `sources` | `workday.boards` | No | `[]` | `{tenant}.{host}/{site}` entradas. Si está vacío, se recurre a las 36 semillas verificadas. |
| `sources` | `workday.pages` | No | `3` | Se leen 20 publicaciones por página en cada tablero. |
| `sources` | `workday.search` | No | `true` | Se solicita a cada tablero un título, lo que accede a una publicación muy al final de la lista. |
| `sources` | `workday.max_searches` | No | `6` | Títulos solicitados por tablero. |
| `sources` | `workday.max_details` | No | `15` | Cuerpos de publicaciones obtenidos por barrido. |
| `sources` | `workday.max_boards` | No | `40` | Tableros leídos en modo semilla, del más grande al primero. |
| `sources` | `workday.states` | No | `[]` | Filtro de estado. El vacío lo deriva de `search.location`. |
| `sources` | `personio.enabled` | No | `true` | Activar o desactivar el punto final de Personio. Solo lee los países que nombran sus semillas. |
| `sources` | `personio.tenants` | No | `[]` | Subdominios de `{tenant}.jobs.personio.de`. |
| `sources` | `recruitee.enabled` | No | `true` | Activar o desactivar el punto final de Recruitee. |
| `sources` | `recruitee.tenants` | No | `[]` | Subdominios de `{tenant}.recruitee.com`. |
| `sources` | `rippling.enabled` | No | `true` | Activar o desactivar el punto final de Rippling. |
| `sources` | `rippling.boards` | No | `[]` | Identificadores únicos de tableros en `api.rippling.com/platform/api/ats/v1/board/{board}/jobs`. |
| `sources` | `builtinnyc.enabled` | No | `true` | Activa o desactiva la fuente de datos “Built In NYC”. |
| `sources` | `builtinnyc.categories` | No | `[]` | Rutas de categoría de “Built In NYC”, como `jobs/legal`. En caso de vacío, se utiliza por defecto `data/sources/builtin_categories.txt`. |
| `sources` | `builtinnyc.detail_pages` | No | `false` | Leer el texto completo de cada publicación desde su página de detalles. Built In desafía esas páginas tras unas pocas solicitudes. |
| `sources` | `computrabajo.enabled` | No | `true` | Activar o desactivar el punto final de Computrabajo. Solo lee los 18 países con un sitio. |
| `sources` | `computrabajo.queries` | No | `[]` | Títulos solicitados al punto final. Si está vacío, se usan los títulos en español del sector. |
| `sources` | `computrabajo.max_searches` | No | `6` | Títulos solicitados por barrido. |
| `sources` | `computrabajo.max_details` | No | `16` | Páginas de publicaciones leídas por barrido. |
| `sources` | `locale_boards.enabled` | No | `false` | Activa los 21 puntos finales nacionales. La puerta del país selecciona el punto final que atiende tu búsqueda. |
| `sources` | `locale_boards.sites` | No | `[]` | Reduce a los puntos finales que especifiques. Si está vacío, se usan todos los puntos finales para el país del perfil. |
| `sources` | `locale_boards.queries` | No | `[]` | Títulos solicitados a cada punto final. Si está vacío, se usan los títulos locales del sector. |
| `sources` | `locale_boards.max_searches` | No | `6` | Títulos solicitados a cada punto final por barrido. |
| `sources` | `locale_boards.max_details` | No | `8` | Páginas de publicaciones leídas por barrido. |
| `sources` | `free_api.enabled` | No | `false` | Activa las seis fuentes sin clave. |
| `sources` | `free_api.providers` | No | `[]` | Fuentes a leer: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`. Sweepy no lee ninguna de ellas hasta que especifiques una. |
| `sources` | `free_api.max_age_days` | No | `0` | Descarta publicaciones anteriores a esta fecha. `0` conserva todas las publicaciones. |
| `sources` | `keyed_api.enabled` | No | `false` | Activa los cuatro agregadores con clave. |
| `sources` | `keyed_api.providers` | No | `[]` | Agregadores para leer: `adzuna`, `jooble`, `usajobs`, `findwork`. Ninguno se ejecuta hasta que lo nombres. |
| `sources` | `keyed_api.results_per_title` | No | `25` | Filas solicitadas por título. |
| `cache` | `enabled` | No | `true` | Reutiliza los resultados obtenidos en sesiones anteriores. |
| `cache` | `ttl_seconds` | No | `3600` | Indica los segundos que “Sweepy” puede reutilizar un resultado almacenado en caché. |
| `cache` | `path` | No | `null` | Ubicación de la base de datos de caché; `null` utiliza `~/.sweepy/cache.db`, y `SWEEPY_CACHE_PATH` sobrescribe estos valores. |
| `history` | `enabled` | No | `true` | Oculta las publicaciones que ya han sido analizadas en sesiones anteriores. |
| `history` | `retention_days` | No | `4` | Determina los días durante los cuales una publicación ocultada no puede volver a aparecer. |
| `history` | `match` | No | `"url+role"` | `url` solo compara direcciones de publicaciones idénticas; `url+role` también compara título, empresa y ubicación en otras listas. |
| `history` | `path` | No | `null` | Ubicación de la base de datos de historial; `null` utiliza `~/.sweepy/history.db`, y `SWEEPY_HISTORY_PATH` sobrescribe estos valores. |
| `orchestrator` | `timeout_per_source_seconds` | No | `180` | Indica los segundos que un mismo origen puede ser procesado antes de que “Sweepy” lo detenga. |
| `orchestrator` | `circuit_breaker.failure_threshold` | No | `5` | Si ocurren errores consecutivos al procesar un origen, “Sweepy” lo ignora. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | No | `30` | Indica los segundos que “Sweepy” espera antes de intentar de nuevo con ese origen. |
| `report` | `style` | No | `"cards"` | Diseño de la presentación de los resultados: `cards` o `legacy`. |
| `report` | `cards_per_page` | No | `6` | Número de elementos que se muestran en cada página PDF. |
| `report` | `max_cards` | No | `24` | Mayor número de tarjetas. `0` o menos muestra cada coincidencia. El menor de `max_cards` y `max_postings` determina el recuento de páginas. |
| `report` | `max_postings` | No | `300` | Techo en la lista puntuada que llega al PDF. El CSV y JSON incluyen cada fila. |
| `report` | `destinations` | No | `[]` | Carpetas adicionales que reciben una copia de los archivos PDF y PNG. |
| `report` | `assessment` | No | `"agent"` | `agent` bloquea un informe mientras cualquier tarjeta tenga solapamiento de palabras clave por sí sola. `keyword` permite informes sin juicios de agente. |
| `report` | `handoff` | No | `true` | Añade un enlace de búsqueda prellenado por cada canal bloqueado al PDF. |
| `report` | `handoff_titles` | No | `2` | Títulos escritos en cada enlace de transferencia. |
| `export` | `format` | No | `"pdf,csv"` | Cualquier combinación de `pdf`, `csv`, `json` y `png`, separadas por comas. |
| `export` | `output_dir` | No | `"results"` | Carpeta para tus archivos de informe. Sweepy la crea si no existe. |
| `export` | `tracking` | No | `true` | Agrega las columnas de seguimiento de tareas al archivo CSV: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` y `notes`. Sweepy conserva los valores que ingreses para futuras actualizaciones del mismo perfil. Establece `false` solo para datos sin procesar. |
| `export` | `description_chars` | No | `0` | Caracteres del texto de publicación guardados en el CSV y JSON. `0` guarda toda la publicación. Un número positivo corta en un límite de oración. |
| `export` | `timezone` | No | `"local"` | Reloj detrás de la fecha y hora en cada nombre de archivo de informe. `local` sigue la máquina, `UTC` fija la Hora Universal Coordinada, un nombre IANA como `America/New_York` sigue esa zona, y un desfase como `-05:00` funciona sin una base de datos de zonas horarias. En Windows, los nombres IANA necesitan el paquete `tzdata`, que Sweepy instala con sus requisitos. |

:::tip
Detalle sobre fuentes y compatibilidad con plataformas aparece en [Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md). Las reglas de control allí explican cómo `platforms.*` y `sources.*` funcionan juntos. Los bloques opcionales `hirehunt`, `openroles` y `jobdrop` también están bajo `sources`, y la [referencia de comandos](https://pvega62.github.io/software/es/docs/sweepy/reference/cli-reference.md) enumera las banderas que establecen sus claves.
:::

## Perfiles de currículum

Estos ajustes determinan si un barrido lee un mercado local o el de Estados Unidos. [Precauciones de idioma](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) abarcan los cambios fuera de Estados Unidos, y esta tabla cubre la mecánica.

| Ajuste | Qué decide | Notas |
|:--------|:----------------|:------|
| `country` | Ruta, punto final, semillas y idioma del título | Acepta `GB` o `United Kingdom`. Se resuelve a partir de `location` cuando se omite. |
| `locations` | Todos los lugares que mantiene el filtro por área | Sobrescribe `location` para el filtrado. Los motores de consulta aún necesitan una respuesta, la cual proporciona `primary_location`. |
| `radius_km` / `radius_miles` | Distancia alrededor de una ciudad o código postal | Un código postal requiere su tabla de países. Una ciudad con `radius_km` utiliza la lista de ciudades incluida. |
| `radius_unit` | `mi` o `km` | Sobrescribe la unidad implícita por el nombre de la clave. |
| `nationwide` | Si el filtro por área se ejecuta en absoluto | `true` lo ignora. Se establece como `true` solo cuando el perfil deja el campo vacío. |
| `sectors` | Lista de títulos y lista de reconocimiento | [Sectores laborales](https://pvega62.github.io/software/es/docs/sweepy/reference/sectors.md) enumera los 23. |
| `locale` | Idioma del título | Un código sin bloque de sector, como `it`, mantiene las formas canónicas en inglés. |

Los mismos límites se aplican en cada mercado. El analizador de salarios reconoce tres símbolos y cinco códigos, y cualquier otro caso recurre a `USD`. Los filtros de turno, horario y credenciales coinciden únicamente con términos en inglés. Ambos límites aparecen en [Precauciones por región](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md).

## Rutas de seguimiento de currículos (Resume Tracks): Una “ruta” es un currículo con un nombre específico. Utilízalas cuando se trata de dos roles/títulos diferentes y se desea que cada publicación se compare con el documento correspondiente \{#resume-tracks\}

Cada entrada incluye cuatro campos:

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  tracks:
    - name: "Paralegal Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Paralegal.pdf"
      color: "#1D4ED8"
      route_keywords: ["paralegal", "litigation", "e-discovery"]
    - name: "Legal Assistant Resume"
      path: "C:/Users/Alex/Documents/Alex_Rivera_Legal_Assistant.pdf"
      color: "#7E22CE"
      route_keywords: ["legal assistant", "legal secretary", "scheduling"]
```

Sweepy asigna las publicaciones basándose en la coincidencia de palabras clave entre el título y la descripción de la publicación con la etiqueta de la ruta. En caso de empate, utiliza la primera ruta de la lista.

- **`name`** sirve para identificar la pista. El informe muestra esta etiqueta; por lo tanto, escriba una o dos palabras que la describan.
- **`path`** hace referencia al PDF del currículo de esa persona o al archivo correspondiente a la opción DOCX.
- **`color`** establece el color del distintivo. Utilice un código hexadecimal como `#1D4ED8` o un nombre de color como `navy`.
- **`route_keywords`** determina qué publicaciones Sweepy asignará a esta categoría.

Los comentarios deben comenzar con `route_keywords`; utilízalos para explicar la importancia de los valores.

:::tip
`route_keywords` Envía un currículo, y el porcentaje de coincidencia nunca cambia. Añade las frases que cada familia de roles realmente utiliza en sus anuncios de empleo.
:::

Omite `tracks` y Sweepy utiliza `resume.path` como una pista implícita.

## Sinónimos de “resumen” \{#resume-synonyms\}

Los símbolos como `resume.synonyms` se utilizan para indicar grupos de palabras que significan lo mismo; en Sweepy, cada palabra dentro de un grupo es tratada de forma igual a las demás. Por lo tanto, la búsqueda funciona en ambos sentidos. Consulte [Añadir términos específicos de la industria](https://pvega62.github.io/software/es/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) para obtener una lista completa de formatos a seguir.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

Un grupo debe contener al menos dos términos; de lo contrario, Sweepy lo ignora. El proceso de coincidencia ignora mayúsculas y minúsculas y maneja tanto las formas singulares como las plurales de los términos. El motor sigue detectando frases completas, por lo que se deben listar `legal research` y `legal researcher` como términos separados si se desea que ambos sean contabilizados.

Alex escribe “`e-discovery`” en su currículo. Un anuncio que dice “`electronic discovery`” ahora coincide con ello, porque ambos términos pertenecen al mismo grupo.

:::tip
Agrega un grupo cada vez que observes que una misma falta se repite dos veces. Copia la redacción exacta del mensaje al grupo, junto a tu propio término.
:::

## Errores comunes de formato

La mayoría de los perfiles que no funcionan correctamente se deben a un par de errores comunes.

**Las rutas de archivos en Windows requieren barras diagonales hacia adelante o dobles barras diagonales (\).** La notación YAML interpreta una sola barra diagonal como un carácter de escape; por lo tanto, una ruta como `C:\Users\Alex` puede causar problemas al intentar abrir el archivo.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
Una barra invertida (“\”) aislada en una ruta de archivo impide que Sweepy lea tu perfil. El asistente de configuración escribe barras normales (“/”) en su lugar; por lo tanto, copia ese estilo cuando edites el archivo manualmente.
:::

**Los comentarios comienzan con `#`.** Sweepy ignora todo lo que sigue después de `#` en esa línea. Utilice los comentarios para explicar por qué un valor es importante, tal como se hace en el ejemplo del perfil.

**La indentación determina la estructura.** Indente cada nivel con dos espacios. El uso de una tabuladora en cualquier parte del archivo rompe el formato establecido por YAML.
