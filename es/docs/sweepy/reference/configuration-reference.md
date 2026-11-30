# Referencia de configuración del perfil

> Consulte todos los ajustes que acepta un perfil de Sweepy, incluyendo filtros de búsqueda, fuentes de empleos, diseño de informes y formatos de exportación.

Esta página enumera todos los ajustes que acepta un perfil de Sweepy. Manténgala abierta mientras edita su perfil. Para una guía paso a paso, consulte [Configuración de Sweepy](https://pvega62.github.io/software/es/docs/sweepy/setup.md).

## Dónde se guardan los perfiles

Sweepy lee los perfiles de la carpeta `profiles/` que hay dentro de tu directorio de Sweepy. Cada perfil utiliza YAML, un formato de texto sin formato que se organiza mediante sangrías y dos puntos. Abre uno en el Bloc de notas, VS Code o cualquier editor de texto que ya tengas.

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

  # Your target market.
  location: "New York, NY"

  # true keeps remote roles only. false keeps remote, hybrid, and on-site roles.
  remote_only: false

  # false removes hybrid roles from every report.
  include_hybrid: true

  # Annual salary floor. Use 0 to skip salary filtering.
  min_salary: 65000

  # true reads pay from the posting text when a board omits structured pay.
  salary_from_description: true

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
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  aggregators: false

  # Extra ATS domains. Sweepy labels matching postings with this name.
  custom:
    - name: "SmartRecruiters"
      domain: "smartrecruiters.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Sources ──────────────────────────────────────
sources:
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
  max_cards: 24           # 0 or less shows every match
  destinations: []        # extra folders for a copy of the PDF
  assessment: "agent"     # "keyword" accepts reports without agent judgments

# ─── Exports ──────────────────────────────────────
export:
  format: "pdf,csv,json"  # add "png" for page images
  output_dir: "results"
  tracking: true          # job-tracking columns in the CSV
  description_chars: 1000 # posting excerpt length in the CSV and JSON
  timezone: "local"       # clock behind the report filename stamp
```

## Cada ajuste

Sweepy utiliza los valores predeterminados en caso de que se omitan algunos parámetros. Aún es necesario proporcionar los valores `search.titles`, `search.location` y `resume.path` para obtener resultados útiles.

| Sección | Clave | Obligatorio | Valor por defecto | Descripción |
|:--------|:----|:--------:|:-------:|:------------|
| Nivel superior | `name` | No | `"Job Seeker"` | Tu nombre. Aparece en el encabezado del informe PDF. |
| Nivel superior | `debug` | No | `false` | Establecer que `true` escriba registros de depuración rotativos en `logs/`. |
| `search` | `titles` | Sí | `[]` | Títulos de empleo que te interesan. Sweepy busca todos los títulos al mismo tiempo. |
| `search` | `location` | Sí | `""` | Tu mercado, escrito como `"City, State"`. |
| `search` | `remote_only` | No | `false` | Establece que `true` muestre únicamente los roles remotos. |
| `search` | `include_hybrid` | No | `true` | Establecer que `false` elimine los roles híbridos. |
| `search` | `min_salary` | No | `0` | Mínimo salario anual. | `0` Desactiva el filtro.
| `search` | `salary_from_description` | No | `true` | Se deben leer los rangos salariales del texto del anuncio cuando la empresa no proporciona información salarial estructurada. Establezca `false` para utilizar únicamente campos estructurados. |
| `resume` | `path` | Sí | `""` | Ruta a tu archivo PDF o Word con tu currículo (DOCX). Sweepy lee el texto para su evaluación, y la herramienta MCP `get_jobs` lo transmite a tu asistente. |
| `resume` | `must_have_skills` | No | `[]` | Términos que reciben la mayor puntuación. |
| `resume` | `keywords_weight` | No | `1.0` | Factor de ponderación para las coincidencias de habilidades; valores más altos indican mayor importancia de la superposición de habilidades. |
| `resume` | `synonyms` | No | `[]` | Grupos de términos intercambiables; consulte [Sinónimos de currículo](#sinónimos-del-currículum). |
| `resume` | `tracks` | No | `[]` | Un único currículo por familia de roles; consulte [Rutas de desarrollo profesional](#perfiles-de-currículum). |
| `resume.tracks[]` | `name` | Sí | n/a | La etiqueta se muestra en el informe y en la insignia correspondiente a la ruta de desarrollo profesional. |
| `resume.tracks[]` | `path` | Sí | n/a | Enlace al PDF del currículo o al archivo relacionado con esa ruta. |
| `resume.tracks[]` | `color` | No | `#1D4ED8` | El color del distintivo puede ser un código hexadecimal o un nombre de color, como `navy`. |
| `resume.tracks[]` | `route_keywords` | No | `[]` | Palabras clave que asignan un puesto a esa ruta de desarrollo profesional. |
| `platforms` | `greenhouse` | No | `true` | Realizar búsquedas en Greenhouse. |
| `platforms` | `ashby` | No | `true` | Realizar búsquedas en Ashby. |
| `platforms` | `lever` | No | `true` | Realizar búsquedas en Lever. |
| `platforms` | `workable` | No | `true` | Realizar búsquedas en Workable. |
| `platforms` | `aggregators` | No | `false` | Consultar fuentes de información laboral gratuitas como Remotive y Adzuna. |
| `platforms` | `custom` | No | `[]` | Dominios de sistemas de seguimiento de candidatos (ATS); cada entrada requiere los campos `name`, `domain` y `enabled`. |
| `sources` | `jobspy.linkedin` | No | `true` | Realizar búsquedas en LinkedIn a través de `python-jobspy`. |
| `sources` | `jobspy.indeed` | No | `true` | Realizar búsquedas en Indeed a través de `python-jobspy`. |
| `sources` | `jobspy.glassdoor` | No | `true` | Realizar búsquedas en Glassdoor a través de `python-jobspy`. |
| `sources` | `jobspy.zip_recruiter` | No | `true` | Realizar búsquedas en ZipRecruiter a través de `python-jobspy`. |
| `sources` | `greenhouse.enabled` | No | `true` | Activar o desactivar la fuente de datos de Greenhouse. |
| `sources` | `greenhouse.boards` | No | `[]` | Tokens del panel de gestión (Greenhouse). En caso de vacío, se utiliza por defecto `data/sources/greenhouse_boards.txt`. |
| `sources` | `ashby.enabled` | No | `true` | Activa o desactiva la fuente de Ashby. |
| `sources` | `ashby.orgs` | No | `[]` | Los nombres de las organizaciones de Ashby. En caso de vacío, se utiliza `data/sources/ashby_orgs.txt`. |
| `sources` | `lever.enabled` | No | `true` | Activa o desactiva la fuente de “Gate the Lever”. |
| `sources` | `lever.companies` | No | `[]` | Tokens de la empresa Lever. En caso de vacío, se utiliza `data/sources/lever_companies.txt`. |
| `sources` | `workable.enabled` | No | `true` | Activa o desactiva la fuente funcional. |
| `sources` | `workable.slugs` | No | `[]` | Nombres de cuentas viables para uso. En caso de vacío, se utiliza por defecto `data/sources/workable_slugs.txt`. |
| `sources` | `builtinnyc.enabled` | No | `true` | Activa o desactiva la fuente de datos “Built In NYC”. |
| `sources` | `builtinnyc.categories` | No | `[]` | Rutas de categoría de “Built In NYC”, como `jobs/legal`. En caso de vacío, se utiliza por defecto `data/sources/builtin_categories.txt`. |
| `sources` | `builtinnyc.detail_pages` | No | `false` | Lee el texto completo de cada publicación desde su página de detalles. “Built In” realiza pruebas en esas páginas después de varias solicitudes; por lo tanto, “Sweepy” recupera una publicación a la vez y se detiene en la primera que encuentra. La lista sigue mostrando información sobre la empresa, la ubicación y las condiciones de pago. |
| `sources` | `enabled` | No | `["jobspy", "ats"]` | Motores que se pueden utilizar; agrega `hirehunt`, `openroles`, `jobdrop` o `apify` después de instalarlos. Consulta [Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md). |
| `sources` | `jobspy.sites` | No | `["linkedin", "indeed", "glassdoor", "zip_recruiter"]` | Mostrar las publicaciones en formato de lista; esta opción tiene prioridad sobre los valores booleanos definidos en `jobspy.linkedin`. |
| `sources` | `jobspy.fetch_descriptions` | No | `true` | Recupera el texto completo de las publicaciones para el proceso de puntuación; establece `false` para obtener resultados más rápidos, aunque con puntuaciones más bajas. |
| `sources` | `jobspy.proxies` | No | `[]` | Los destinos de los proxies se escriben como `user:pass@host:port`. Las credenciales del proxy permanecen en tu ordenador. |
| `sources` | `jobspy.user_agent` | No | `null` | El agente de usuario utilizado por “JobSpy”; deja este campo vacío para usar el valor predeterminado de Chrome. |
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
| `report` | `max_cards` | No | `24` | Si el número máximo de tarjetas es `0` o menos, se mostrarán todos los resultados coincidentes. |
| `report` | `destinations` | No | `[]` | Carpetas adicionales que reciben una copia de los archivos PDF y PNG. |
| `report` | `assessment` | No | `"agent"` | `agent` bloquea la generación de informes si existe alguna coincidencia de palabras clave. `keyword` permite generar informes sin juicios por parte de los agentes. |
| `export` | `format` | No | `"pdf,csv"` | Cualquier combinación de `pdf`, `csv`, `json` y `png`, separadas por comas. |
| `export` | `output_dir` | No | `"results"` | Carpeta para tus archivos de informe. Sweepy la crea si no existe. |
| `export` | `tracking` | No | `true` | Agrega las columnas de seguimiento de tareas al archivo CSV: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` y `notes`. Sweepy conserva los valores que ingreses para futuras actualizaciones del mismo perfil. Establece `false` solo para datos sin procesar. |
| `export` | `description_chars` | No | `1000` | Los caracteres del texto publicado se guardan en el archivo CSV; Sweepy corta el texto en las fronteras de las oraciones. `0` guarda todo el contenido de la publicación. |
| `export` | `timezone` | No | `"local"` | La fecha y la hora aparecen detrás del nombre de cada archivo de informe. `local` sigue la configuración del equipo; `UTC` utiliza el Tiempo Universal Coordinado (Coordinated Universal Time). Un nombre de zona como `America/New_York` indica la región horaria correspondiente, y un ajuste como `-05:00` funciona sin necesidad de una base de datos de zonas horarias. En Windows, los nombres de archivos requieren el paquete `tzdata`, que Sweepy instala junto con sus dependencias. |

:::tip
Más detalles sobre fuentes y soporte de plataformas se encuentran en [Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md). Las reglas de selección explican cómo funcionan `platforms.*` y `sources.*`. Los bloques opcionales `hirehunt`, `openroles`, `jobdrop` y `apify` también están incluidos bajo `sources`; la [referencia de comandos](https://pvega62.github.io/software/es/docs/sweepy/reference/cli-reference.md) enumera los parámetros que los configuran.
:::

## Perfiles de currículum

Una «track» es un currículum con nombre. Usa las «tracks» cuando te dirijas a dos puestos o cargos diferentes y quieras que cada oferta se evalúe en función del documento adecuado.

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

Sweepy analiza cada publicación en función de la coincidencia de palabras clave. Cuenta las coincidencias de palabras completas entre el título y la descripción de la publicación y los `route_keywords` de cada categoría. Sweepy asigna la publicación a la categoría con el mayor número de coincidencias. Cuando dos categorías empatan, Sweepy utiliza la primera de tu lista.

:::tip
`route_keywords` Envía un currículo, y el porcentaje de coincidencia nunca cambia. Añade las frases que cada familia de roles realmente utiliza en sus anuncios de empleo.
:::

Omite `tracks` y Sweepy utiliza `resume.path` como una pista implícita.

## Sinónimos del currículum

Los símbolos como `resume.synonyms` se utilizan para indicar grupos de palabras que significan lo mismo; en Sweepy, cada palabra dentro de un grupo es tratada de forma igual a las demás. Por lo tanto, la búsqueda funciona en ambos sentidos. Consulte [Añadir términos específicos de la industria](https://pvega62.github.io/software/es/docs/sweepy/guides/resume-tips.md#añadir-términos-específicos-del-sector) para obtener una lista completa de formatos a seguir.

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

Un grupo debe contener al menos dos términos; de lo contrario, “Sweepy” lo ignora. El proceso de coincidencia ignora mayúsculas y minúsculas y maneja tanto las formas singulares como las plurales. El motor sigue detectando frases completas; por lo tanto, incluya a `legal research` y `legal researcher` como términos separados si desea que ambos se computen.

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
