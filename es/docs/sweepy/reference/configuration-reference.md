# Referencia de configuración del perfil

> Consulte todos los ajustes que acepta un perfil de Sweepy, incluyendo filtros de búsqueda, rutas para el resumen profesional, fuentes de empleos, diseño de informes y formatos de exportación.

Esta página enumera todos los ajustes que acepta un perfil de Sweepy. Manténgala abierta mientras editas tu perfil. Para una guía paso a paso, consulta [Configuración de Sweepy](https://pvega62.github.io/software/es/docs/sweepy/setup.md).

## Donde se encuentran los perfiles

Sweepy lee los perfiles de la carpeta `profiles/` que se encuentra dentro de su directorio Sweepy. Cada perfil está en formato de texto plano organizado mediante indentación y puntos y comas (colon). Abra uno de estos perfiles con Notepad, VS Code o cualquier otro editor de texto que tenga a disposición.

Comience desde `config.sample.yaml` o desde un valor preestablecido como `profiles/paralegal_nyc.yaml`. Copie un modelo, cámbiele el nombre y edite los valores correspondientes.

```powershell title="Terminal"
copy config.sample.yaml profiles\my_search.yaml
notepad profiles\my_search.yaml
```

Luego dirige una acción de limpieza (o “sweep”) hacia ese archivo:

```powershell title="Terminal"
sweepy --profile profiles/my_search.yaml
```

:::note
Un perfil contiene toda tu configuración. Crea un perfil por ciudad o familia de roles. Sweepy almacena el estado de las búsquedas fuera del perfil, en la caché de descubrimiento, en la base de datos de historial, y en las carpetas `logs/` y `results/`.
:::

:::caution
Indentar con espacios, nunca con tabuladores. YAML rechaza los tabuladores; además, un solo tabulador fuera de lugar puede hacer que todo el perfil sea ilegible.
:::

## Ejemplo de perfil completo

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
  # Optional. Without this list, Sweepy enables JobSpy and supported national
  # boards for the profile country. Employer ATS readers need named boards or
  # the optional seed lists below.
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false

  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true

  # Name employer boards directly. Empty lists stay empty unless seed_lists.enabled is true.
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
  currency_conversion:
    enabled: true         # muestra el precio en tu moneda junto a la publicación
    target: ""            # deja en blanco después del país del perfil; o «USD», «CAD»

# ─── API de búsqueda opcional ──────────────────────────
site_search:
  enabled: true           # Si no hay ninguna clave guardada, la capa no hace nada
  provider: "brave"       # "brave", "tavily", or "searxng"
  base_url: ""            # solo es necesario para la búsqueda
  cadence: "weekly"       # "every_sweep", "weekly", or "custom"
  rotate_days: 7          # solo se usa cuando la cadencia es «personalizada»
  queries_per_sweep: 0    # 0 significa una pasada completa para la cadencia elegida
  cache_hours: 24

# ─── Salida de la consola ───────────────────────────────
log:
  console: "grouped"      # "grouped", "verbose", or "quiet"

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## Cada configuración

Cuando se omite algún parámetro de configuración en Sweepy, este utiliza los valores predeterminados. Para una limpieza efectiva, es necesario especificar una fuente del título y un destino para los resultados: `search.titles` o `search.sectors`, así como `search.location`, `search.locations` o `search.nationwide`. La opción `resume.path` es opcional si se proporcionan los criterios de evaluación con `must_have_skills`.

| Sección | Clave | Obligatorio | Valor por defecto | Descripción |
|:--------|:----|:--------:|:-------:|:------------|
| Nivel superior | `name` | No | `"Job Seeker"` | Su nombre. Aparece en el encabezado del informe en PDF. |
| Nivel superior | `debug` | No | `false` | Establecer que `true` escriba registros de depuración rotativos en `logs/`. |
| `search` | `titles` | Sí* | `[]` | Títulos de empleo a los que te diriges. Sweepy busca todos los títulos al mismo tiempo. Es necesario a menos que `sectors` complete la lista. |
| `search` | `sectors` | No | `[]` | Códigos de sector de la Clasificación Ocupacional Estándar. Consulte [ Sectores laborales](https://pvega62.github.io/software/es/docs/sweepy/reference/sectors.md). |
| `search` | `sector` | No | `""` | Abreviatura de un solo sector para `sectors`. |
| `search` | `title_aliases` | No | `{}` | Un mapa que relaciona un título con las palabras que también coinciden con él. Los alias también se convierten en consultas. |
| `search` | `exclude_titles` | No | `[]` | Títulos que se parecen pero corresponden a puestos de trabajo diferentes. La exclusión solo se aplica cuando ningún sector seleccionado desea ese título. |
| `search` | `location` | Sí* | `""` | Su mercado, denominado `"City, State"` o `"City, Country"`. Es necesario a menos que `locations` o `nationwide` cubra la búsqueda. |
| `search` | `locations` | No | `[]` | Hay más de un lugar para guardarlo. Suprime la opción `location` para filtrar. |
| `search` | `primary_location` | No | `""` | El único lugar donde los motores de consulta realizan la búsqueda. Si no encuentra nada, recurre a `location`, luego al primer elemento de `locations` y, finalmente, a `zip`. |
| `search` | `country` | No | `""` | Código de dos letras o nombre de país. Establece el índice de Indeed y Adzuna, líneas de inicio opcionales, el idioma del título y la región geográfica correspondiente. |
| `search` | `zip` | No | `""` | Código postal para el filtro de radio. El proceso de pago incluye la tabla de los Estados Unidos. Cree otra tabla para otro país utilizando `python tools/fetch_geo_data.py --postal <CC>`. Si el código postal no se encuentra en la tabla, se utiliza el código de la ciudad por defecto. |
| `search` | `radius_miles` | No | `0` | Radio en millas. | `0` omite la expansión.
| `search` | `radius_km` | No | `0` | Radio en kilómetros. |
| `search` | `radius_unit` | No | país | `mi` o `km`. Anula la unidad implícita en la clave. |
| `search` | `nationwide` | No | No hay lugar disponible. | `true` ignora el filtro de ubicación. El valor predeterminado es `true` solo cuando el perfil indica que no hay ningún lugar especificado. |
| `search` | `remote_only` | No | `false` | Establezca que el conjunto `true` contenga únicamente los roles remotos. |
| `search` | `include_remote` | No | `true` | Establezca que `false` deje de asumir funciones a distancia (es decir, que deje de desempeñar roles remotos). |
| `search` | `include_hybrid` | No | `true` | Establecer que el conjunto `false` deje de desempeñar funciones híbridas. |
| `search` | `min_salary` | No | `0` | Salario anual mínimo, indicado en la moneda del país del perfil. | `0` Desactiva el filtro.
| `search` | `salary_from_description` | No | `true` | Se deben leer los rangos salariales del texto del anuncio cuando la empresa no proporciona información salarial estructurada. |
| `search` | `shifts` | No | `[]` | Mantén estos turnos. Términos en inglés como `first`, `second`, `third`, `night`, `rotating`. |
| `search` | `schedules` | No | `[]` | Mantén estos horarios. | `full-time`, `part-time`, `weekend`, `seasonal`.
| `search` | `credentials_required` | No | `[]` | Conservar los anuncios que mencionen alguno de estos términos. |
| `search` | `credentials_excluded` | No | `[]` | Descartar los anuncios que mencionen alguno de estos términos. |
| `search` | `max_queries` | No | `12` | Títulos enviados por ubicación. Los títulos que exceden el límite siguen siendo reconocidos en los anuncios del foro. |
| `search` | `max_query_pairs` | No | `12` | Límite superior para la combinación de títulos y ubicaciones. |
| `search` | `max_locale_queries` | No | `4` | Títulos en el idioma local enviados por cada barrido. | `0` Envía todos.
| `search` | `unknown_location` | No | `"keep"` | `keep` mantiene un anuncio con un texto ilegible. | `drop` lo elimina.
| `search` | `locale` | No | País | Idioma del título. Suprime la asignación de país. |
| `search` | `backfill` | No | `true` | Obtener el texto de los anuncios para los puestos más importantes que llegaron sin contenido. |
| `search` | `backfill_limit` | No | `40` | Roles recuperados por cada barrido durante el proceso de relleno (backfill). |
| `resume` | `path` | No | `""` | Ruta a tu archivo PDF o Word con tu currículo (DOCX). Deja esta casilla vacía para obtener una puntuación en la casilla `must_have_skills`. |
| `resume` | `must_have_skills` | No | `[]` | Términos que reciben la mayor puntuación. |
| `resume` | `keywords_weight` | No | `1.0` | Factor de multiplicación para coincidencias de habilidades. Valores más altos recompensan mayor grado de superposición entre habilidades. |
| `resume` | `synonyms` | No | `[]` | Grupos de términos intercambiables. Consulte [Sinónimos de currículo](#resume-synonyms). |
| `resume` | `tracks` | No | `[]` | Solo se debe enviar un currículo por familia de puestos. Consulte [Rutas para enviar currículos](#resume-tracks). |
| `resume.tracks[]` | `name` | Sí | n/a | La etiqueta se muestra en el informe académico y en la insignia del estudiante. |
| `resume.tracks[]` | `path` | Sí | n/a | Ruta al PDF del currículo de esa persona o al archivo DOCX. |
| `resume.tracks[]` | `color` | No | `#1D4ED8` | El color del badge debe indicarse como código hexadecimal o como nombre de color, por ejemplo `navy`. |
| `resume.tracks[]` | `route_keywords` | No | `[]` | Palabras clave que asignan una publicación a esta categoría. |
| `platforms` | `greenhouse` | No | `true` | Ejecutar búsquedas en Greenhouse. |
| `platforms` | `ashby` | No | `true` | Ejecutar búsquedas en Ashby. |
| `platforms` | `lever` | No | `true` | Ejecutar búsquedas en Lever. |
| `platforms` | `workable` | No | `true` | Ejecutar búsquedas funcionales. |
| `platforms` | `smartrecruiters` | No | `true` | Ejecuta búsquedas en SmartRecruiters. |
| `platforms` | `workday` | No | `true` | Ejecutar búsquedas en Workday. |
| `platforms` | `personio` | No | `true` | Ejecutar búsquedas en Personio. |
| `platforms` | `recruitee` | No | `true` | Ejecutar búsquedas de empleados. |
| `platforms` | `rippling` | No | `true` | Ejecutar búsquedas de tipo “Rippling”. |
| `platforms` | `aggregators` | No | `false` | Ejecuta fuentes de agregación gratuitas como Remotive y Adzuna. |
| `platforms` | `custom` | No | `[]` | Dominios para sistemas de seguimiento de solicitantes adicionales (ATS). Cada entrada incluye `name`, `domain` y `enabled`. |
| `sources` | `enabled` | No | `["jobspy", "ats"]` | Motores que se deben ejecutar. Agrega `hirehunt`, `openroles`, `jobdrop`, `free_api` o `keyed_api` después de instalar o configurar cada uno. Consulta [Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.linkedin` | No | `true` | Consultar LinkedIn a través de `python-jobspy`. |
| `sources` | `jobspy.indeed` | No | `true` | Realizar una consulta en Indeed a través de `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | No | `true` | Realizar una consulta en Glassdoor a través de `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | No | `true` | Realiza una consulta a ZipRecruiter a través de `python-jobspy`. |
| `sources` | `jobspy.sites` | No | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | JobSpy muestra los datos en forma de lista. Tiene prioridad sobre los valores booleanos del estilo `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | No | `true` | Obtén el texto completo de la publicación dentro de JobSpy. Sweepy desactiva esto en tiempo de ejecución cuando se ejecuta `search.backfill`. |
| `sources` | `routing.enabled` | No | `false` | Enruta cada tablero compartido a un solo motor (`jobspy` o `jobdrop`) usando rendimientos aprendidos y completa los tableros vacíos o limitados por `429`. |
| `sources` | `jobspy.proxies` | No | `[]` | Los destinos de los proxies se escriben como `user:pass@host:port`. Las credenciales del proxy permanecen en su ordenador. |
| `sources` | `jobspy.user_agent` | No | `null` | Agente de usuario para las solicitudes de JobSpy. Omita este campo para utilizar el valor predeterminado de Chrome. |
| `sources` | `greenhouse.enabled` | No | `true` | Activa o desactiva la fuente de la estufa de invernadero. |
| `sources` | `seed_lists.enabled` | No | `false` | Se muestran listas de empleadores seleccionados y categorías de “Built In NYC” cuando el lector no tiene objetivos específicos. |
| `sources` | `greenhouse.boards` | No | `[]` | Tokens del panel de gestión de Greenhouse. Las lecturas vacías no muestran ningún panel, a menos que estén habilitadas las listas de inicio. |
| `sources` | `greenhouse.discovery` | No | `"standard"` | `broad` agrega los nombres de los 619 servicios ofrecidos (“slugs”) a cualquier nombre de archivo o ruta que se especifique en `boards`. |
| `sources` | `greenhouse.concurrency` | No | `1` | Los paneles se leen de una vez. El modo por defecto es `20`. |
| `sources` | `ashby.enabled` | No | `true` | Activa o desactiva la fuente de datos de Ashby. |
| `sources` | `ashby.orgs` | No | `[]` | Los nombres de las organizaciones de Ashby no se muestran en la lista. No se muestran tableros a menos que estén habilitadas las listas de inicio (seed lists). |
| `sources` | `lever.enabled` | No | `true` | Activa o desactiva la fuente “Gate the Lever”. |
| `sources` | `lever.companies` | No | `[]` | Tokens de la empresa Lever. Las lecturas vacías no muestran ninguna tabla a menos que estén habilitadas las listas de inicio (seed lists). |
| `sources` | `workable.enabled` | No | `true` | Activa o desactiva la fuente funcional. |
| `sources` | `workable.slugs` | No | `[]` | Nombres de cuentas viables para uso. Las lecturas vacías no mostrarán ninguna información a menos que las listas de inicio (seed lists) estén activadas. |
| `sources` | `smartrecruiters.enabled` | No | `true` | Activa o desactiva la fuente de SmartRecruiters. |
| `sources` | `smartrecruiters.slugs` | No | `[]` | Identificadores de compañías. No se muestran tablas a menos que estén habilitadas las listas de inicio (seed lists). |
| `sources` | `smartrecruiters.country` | No | `""` | Se aplica un filtro de código de país ISO de dos letras antes de que el lector obtenga el contenido del anuncio. |
| `sources` | `smartrecruiters.max_details` | No | `40` | El cuerpo de la respuesta se obtiene para cada empleador después de que se haya realizado la coincidencia con el título. |
| `sources` | `workday.enabled` | No | `true` | Activa o desactiva la fuente de datos de Workday. |
| `sources` | `workday.boards` | No | `[]` | `{tenant}.{host}/{site}` entradas. No se muestran tableros vacíos a menos que estén habilitadas las listas de inicio (seed lists). |
| `sources` | `workday.pages` | No | `3` | Se leen 20 publicaciones por página. |
| `sources` | `workday.search` | No | `true` | Pide a cada junta que proporcione un título; dicho título aparecerá más abajo en la lista. |
| `sources` | `workday.max_searches` | No | `6` | Títulos solicitados por junta directiva. |
| `sources` | `workday.max_details` | No | `15` | Cuerpos de publicaciones obtenidos por cada barrido. |
| `sources` | `workday.max_boards` | No | `40` | Los tableros se muestran en modo “seed”; los más grandes primero. |
| `sources` | `workday.states` | No | `[]` | Filtro de estado. El valor “Vacío” se deriva de `search.location`. |
| `sources` | `personio.enabled` | No | `true` | Activa o desactiva la fuente de datos Personio. Solo lee los nombres de los países incluidos en dicha fuente. |
| `sources` | `personio.tenants` | No | `[]` | Subdominios de `{tenant}.jobs.personio.de`. No se muestran tablas a menos que estén habilitadas las listas de inicio (seed lists). |
| `sources` | `recruitee.enabled` | No | `true` | Activa o desactiva la fuente de datos del candidato. |
| `sources` | `recruitee.tenants` | No | `[]` | Subdominios de `{tenant}.recruitee.com`. No se muestran tablas a menos que estén habilitadas las listas de inicio (seed lists). |
| `sources` | `rippling.enabled` | No | `true` | Activa o desactiva la fuente de señales “Rippling”. |
| `sources` | `rippling.boards` | No | `[]` | El “Board” golpea a `api.rippling.com/platform/api/ats/v1/board/{board}/jobs`. Los resultados vacíos no indican la presencia de ningún “board”, a menos que las listas de participantes (seed lists) estén activadas. |
| `sources` | `builtinnyc.enabled` | No | `false` | Habilitar la fuente “Built In” exclusiva para Nueva York. |
| `sources` | `builtinnyc.categories` | No | `[]` | Rutas de categorías de tipo “Built In NYC”, como `jobs/legal`. Los usos vacíos solo se producen cuando están activadas las listas de inicio (“seed lists”). |
| `sources` | `builtinnyc.detail_pages` | No | `false` | Lea el texto completo de cada publicación en su página de detalles. “Built In” desafía esas páginas después de unas pocas solicitudes. |
| `sources` | `computrabajo.enabled` | No | `false` | Habilitar Computrabajo para los 18 países de América Latina a los que sirve. |
| `sources` | `computrabajo.queries` | No | `[]` | Títulos solicitados por el consejo. Los casos en los que se utiliza el término “empty” corresponden a los títulos españoles del sector. |
| `sources` | `computrabajo.max_searches` | No | `6` | Títulos solicitados por cada barrido. |
| `sources` | `computrabajo.max_details` | No | `16` | Páginas publicadas leídas por cada barrido. |
| `sources` | `locale_boards.enabled` | No | `false` | Activa la junta nacional que corresponde a tu país. Los nuevos perfiles ATS seleccionan automáticamente una junta disponible. |
| `sources` | `locale_boards.sites` | No | `[]` | Limita la búsqueda a las listas que hayas especificado. La opción “Empty” utiliza todas las listas para el país del perfil. |
| `sources` | `locale_boards.queries` | No | `[]` | Títulos solicitados para cada junta directiva. Los casos en los que no se especifica nada utilizan los títulos locales del sector. |
| `sources` | `locale_boards.max_searches` | No | `6` | Títulos solicitados para cada junta durante cada revisión. |
| `sources` | `locale_boards.max_details` | No | `8` | Páginas publicadas leídas por cada barrido. |
| `sources` | `free_api.enabled` | No | `false` | Activa los seis canales de transmisión sin llave. |
| `sources` | `free_api.providers` | No | `[]` | Fuentes de datos para leer: `remotive`, `remoteok`, `arbeitnow`, `jobicy`, `himalayas`, `working_nomads`. Sweepy no lee ninguna de ellas hasta que se seleccione una. |
| `sources` | `free_api.max_age_days` | No | `0` | Elimina los anuncios anteriores a este. | `0` Conserva todos los anuncios.
| `sources` | `keyed_api.enabled` | No | `false` | Activa los cuatro agregadores con teclas. |
| `sources` | `keyed_api.providers` | No | `[]` | Agregadores para leer: `adzuna`, `jooble`, `usajobs`, `findwork`. Ninguno de ellos se ejecuta hasta que se especifique su nombre. |
| `sources` | `keyed_api.results_per_title` | No | `25` | Filas solicitadas por título. |
| `cache` | `enabled` | No | `true` | Reutilizar los resultados de la exploración entre las diferentes sesiones de análisis. |
| `cache` | `ttl_seconds` | No | `3600` | Seconds: Sweepy reutiliza un resultado almacenado en caché. |
| `cache` | `path` | No | `null` | Ubicación de la base de datos de caché. `null` usa `~/.sweepy/cache.db`, y `SWEEPY_CACHE_PATH` anula a ambos. |
| `history` | `enabled` | No | `true` | Ocultar los anuncios que ya han sido reportados en las rondas anteriores. |
| `history` | `retention_days` | No | `4` | Days Sweepy oculta los anuncios que se han reportado antes de que puedan volver a aparecer. |
“| `history` | `match` | No | `"url+role"` | `url`” solo coincide con una dirección de publicación idéntica. “| `url+role`” también coincide con el mismo título, empresa y ubicación en otra plataforma.
| `history` | `path` | No | `null` | Ubicación de la base de datos de historial. `null` usa `~/.sweepy/history.db`, y `SWEEPY_HISTORY_PATH` anula a ambos. |
| `orchestrator` | `timeout_per_source_seconds` | No | `180` | Un segundo es el tiempo máximo que puede ejecutarse una fuente antes de que Sweepy la detenga. |
| `orchestrator` | `parallel_engines` | No | `true` | Ejecuta el descubrimiento nativo de ATS y los motores opcionales de forma concurrente. |
| `orchestrator` | `engine_stagger_seconds` | No | `3` | Retraso antes de iniciar los motores opcionales junto al descubrimiento nativo. |
| `orchestrator` | `circuit_breaker.failure_threshold` | No | `5` | Si ocurren fallos consecutivos, Sweepy ignora esa fuente de datos. |
| `orchestrator` | `circuit_breaker.cooldown_seconds` | No | `30` | Los segundos que Sweepy espera antes de intentar de nuevo una fuente que se omitió. |
| `report` | `style` | No | `"cards"` | Diseño del informe: `cards` o `legacy`. |
| `report` | `cards_per_page` | No | `6` | Tarjetas colocadas en cada página PDF. |
| `report` | `max_cards` | No | `24` | Cantidad máxima de cartas. Los valores de `0` o inferiores indican que se mostrarán todos los partidos. El menor de los valores de `max_cards` y `max_postings` determina el número de páginas a mostrar. |
| `report` | `max_postings` | No | `300` | Límite superior de la lista con puntuaciones que se incluirá en el PDF. Los archivos CSV y JSON contendrán todas las filas. |
| `report` | `destinations` | No | `[]` | Carpetas adicionales que reciben una copia de los archivos PDF y PNG. |
| `report` | `assessment` | No | `"agent"` | `agent` bloquea la generación de informes siempre que al menos una de las tarjetas contenga palabras clave que se superpongan entre sí. `keyword` permite la creación de informes sin que sea necesaria la participación o el juicio de ningún agente. |
| `report` | `handoff` | No | `true` | Agrega un enlace de búsqueda prellenado para cada canal bloqueado al PDF. |
| `report` | `handoff_titles` | No | `2` | Los títulos se escriben dentro de cada enlace de transferencia de información. |
| `export` | `format` | No | `"pdf,csv"` | Cualquier combinación de `pdf`, `csv`, `json` y `png`, separadas por comas. |
| `export` | `output_dir` | No | `"results"` | Carpeta para tus archivos de informe. Sweepy la crea si no existe. |
| `export` | `tracking` | No | `true` | Agrega las columnas de seguimiento de empleos al archivo CSV: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` y `notes`. Sweepy conserva los valores que ingresas para futuras actualizaciones del mismo perfil. Establece `false` solo para datos sin procesar. |
| `export` | `description_chars` | No | `0` | Los caracteres del texto publicado se almacenan en el archivo CSV; `0` guarda todo el contenido de la publicación. Un número positivo indica el punto en el que debe cortarse la frase. |
| `export` | `timezone` | No | `"local"` | La hora que aparece detrás de la fecha y la hora en el nombre de cada archivo de informe. `local` sigue la configuración del equipo, `UTC` indica el Tiempo Universal Coordinado (UTC), un nombre de la IANA como `America/New_York` sigue esa zona horaria, y un desfase como `-05:00` funciona sin necesidad de una base de datos de zonas horarias. En Windows, los nombres de la IANA necesitan el paquete `tzdata`, que Sweepy instala junto con sus requisitos. |
| `report` | `currency_conversion.enabled` | No | `true` | Muestra el importe de la publicación en tu propia moneda junto a la cifra que aparece en la publicación. |
| `report` | `currency_conversion.target` | No | `""` | Código de moneda para la cifra convertida. Si lo dejas en blanco, se usa la moneda del país del perfil, y si el país no aparece en la tabla, se desactiva la capa. |
| `site_search` | `enabled` | No | `true` | Activa el ámbito de la placa `site:` Sigue buscando. Si no hay ninguna clave guardada, la capa no hace nada. |
| `site_search` | `provider` | No | `"brave"` | `brave`, `tavily`, o `searxng`. |
| `site_search` | `base_url` | No | `""` | Tu dirección de SearXNG. Solo es necesaria para `searxng`, que no necesita clave: la URL es la credencial, así que se queda en el perfil, mientras que una clave de Brave o Tavily se guarda en el almacén de secretos. |
| `site_search` | `cadence` | No | `"weekly"` | Cada cuánto avanza la rotación: `every_sweep`, `weekly`, o `custom`. |
| `site_search` | `rotate_days` | No | `7` | Días entre cada paso de rotación. Solo se usa cuando `cadence` es `custom`. |
| `site_search` | `queries_per_sweep` | No | `0` | Límite de consultas por barrido, `0` a `200`. `0` significa una pasada completa para la cadencia elegida, y un «cap» indica los pares que se ha saltado. |
| `site_search` | `cache_hours` | No | `24` | Cada vez que se reutiliza una respuesta de búsqueda, `0` a `168`. |
| `log` | `console` | No | `"grouped"` | `grouped` muestra los encabezados de las etapas y una línea por cada grupo de fuentes vacías, `verbose` muestra una línea por fuente, foro y URL, y `quiet` muestra solo los encabezados de las etapas y el bloque de cierre. |

:::tip
Los detalles sobre las fuentes y el soporte de la plataforma se encuentran en [Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md). Las reglas de acceso explican cómo funcionan conjuntamente `platforms.*` y `sources.*`. Los bloques opcionales `hirehunt`, `openroles` y `jobdrop` también se incluyen bajo `sources`, y la [referencia de comandos](https://pvega62.github.io/software/es/docs/sweepy/reference/cli-reference.md) enumera los parámetros que configuran su funcionamiento.
:::

## Configuraciones internacionales

Estas configuraciones determinan si un sistema de análisis de datos („sweep“) recopila información del mercado local o del mercado de los Estados Unidos. Las [advertencias sobre el entorno regional](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) explican qué cambia fuera de los Estados Unidos, y esta tabla detalla los mecanismos relacionados con la selección del mercado.

| Entorno | Qué decide | Notas |
|:--------|:----------------|:------|
| `country` | Idioma de la ruta, del portal de acceso, de los datos utilizados y del título de la página | Acepta los valores `GB` o `United Kingdom`. Se determina automáticamente si se omite este valor (a partir de la información proporcionada en `location`). |
| `locations` | Todos los lugares que retiene el filtro de área… | Se sobrescriben los valores `location` para el proceso de filtrado. Los motores de consulta aún necesitan una respuesta, la cual es proporcionada por el valor `primary_location`. |
| `radius_km` / `radius_miles` | Distancia alrededor de una ciudad o código postal | Un código postal requiere su correspondiente tabla de países. Una ciudad con el código `radius_km` utiliza la lista de ciudades incluida en el paquete. |
| `radius_unit` | `mi` o `km` | Anula la unidad que implica el nombre de la clave. |
| `nationwide` | Si el filtro de área se ejecuta en absoluto | `true` lo ignora. El valor predeterminado es `true` solo cuando el perfil se deja vacío. |
| `sectors` | Lista de títulos y lista de reconocimientos | [ Sectores laborales](https://pvega62.github.io/software/es/docs/sweepy/reference/sectors.md) enumera los 23 sectores laborales. |
| `locale` | Idioma del título | Un código que no contiene ningún bloque de sector, como `it`, mantiene las normas canónicas en inglés. |

Los mismos límites se aplican en todos los mercados. El analizador de salarios reconoce tres símbolos y cinco códigos; cualquier otro dato se trata como “`USD`”. Los filtros de turno, horario y credenciales solo coinciden con términos en inglés. Ambos tipos de límites se describen en las [advertencias sobre configuración regional](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md).

## Rutas de resumen \{#resume-tracks\}

Un “track” es un currículo con un nombre específico. Utiliza estos currículos cuando te diriges a dos puestos de trabajo diferentes y deseas que cada solicitud se evalúe en función del documento correspondiente.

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

Cada entrada contiene cuatro campos:

- **`name`** sirve para identificar el contenido de la pista correspondiente. La tarjeta de informes muestra esta etiqueta; por lo tanto, escriba una o dos palabras que describan su contenido.
- **`path`** hace referencia al PDF del currículo de esa persona o al archivo correspondiente a la opción DOCX.
- **`color`** establece el color del emblema. Utilice un código hexadecimal como `#1D4ED8` o un nombre de color como `navy`.
- **`route_keywords`** determina qué publicaciones Sweepy asignará a esta categoría.

Sweepy asigna cada publicación según la coincidencia de palabras clave. Calcula las coincidencias de palabras completas entre el título y la descripción de la publicación con los contenidos indicados por `route_keywords` en cada “pista” (track). Sweepy asigna la publicación a la “pista” con el mayor número de coincidencias. Cuando dos “pistas” tienen el mismo número de coincidencias, utiliza la primera de la lista.

:::tip
`route_keywords` Envía un currículo, y el porcentaje de coincidencia nunca cambia. Incluye las frases que cada familia de puestos realmente utiliza en sus anuncios.
:::

Si omites `tracks`, Sweepy usa `resume.path` como una pista implícita.

## Sinónimos de “resumen” \{#resume-synonyms\}

Los símbolos `resume.synonyms` delimitan grupos de palabras que significan lo mismo. En Sweepy, cada palabra dentro de un grupo se trata de forma igual a las demás. Por lo tanto, la coincidencia de términos se puede verificar en ambos sentidos. Consulte [Añadir términos específicos de la industria](https://pvega62.github.io/software/es/docs/sweepy/guides/resume-tips.md#adding-industry-specific-terms) para obtener una lista completa de formatos a seguir.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

Un grupo debe contener al menos dos términos; de lo contrario, Sweepy lo ignora. El proceso de coincidencia ignora mayúsculas y minúsculas y maneja tanto las formas singulares como las plurales regulares. El motor sigue detectando frases completas, por lo que debe listar `legal research` y `legal researcher` como términos separados si se desea que ambos sean contabilizados.

Alex escribe «`e-discovery`» en su currículo. Un anuncio que dice «`electronic discovery`» ahora coincide con ello, ya que ambos términos pertenecen al mismo grupo.

:::tip
Agrega un grupo cada vez que observes que una misma falta se repite dos veces. Copia la redacción exacta del anuncio en el grupo, junto a tu propio término.
:::

## Errores comunes de formato

La mayoría de los perfiles que no funcionan bien se deben a un par de errores habituales.

**Las rutas de Windows requieren barras diagonales hacia adelante o barras diagonales dobles.** YAML interpreta una barra diagonal hacia atrás como un carácter de escape; una ruta como `C:\Users\Alex` puede causar problemas al abrir el archivo.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "C:/Users/Alex/Documents/Alex_Rivera_Resume.pdf"     # ✅ works
  # path: "C:\\Users\\Alex\\Documents\\Alex_Rivera_Resume.pdf"  # ✅ also works
  # path: "C:\Users\Alex\Documents\Alex_Rivera_Resume.pdf"      # ❌ breaks YAML
```

:::caution
La presencia de una sola barra diagonal hacia atrás en una ruta impide que Sweepy lea correctamente tu perfil. El asistente de configuración añade automáticamente barras diagonales hacia adelante; por lo tanto, sigue ese estilo cuando edites el archivo a mano.
:::

**Los comentarios comienzan con `#`.** Sweepy ignora todo lo que sigue después de `#` en esa línea. Utiliza los comentarios para explicar por qué un valor es importante, tal y como se hace en el ejemplo de perfil.

**La indentación determina la estructura del código.** Indenta cada nivel de información con dos espacios; el uso de tabuladores en cualquier parte del archivo puede invalidar los marcadores de comentario (YAML).
