# Fuentes de scraping y soporte para plataformas

> Revisa los motores de búsqueda de Sweepy, las configuraciones de la plataforma para empleadores, las listas de datos iniciales y los costos de las solicitudes.

Sweepy cuenta con cuatro motores integrados, tres motores opcionales y 79 portales de empleo disponibles para su selección. Los usuarios que representan a empleadores acceden a sistemas de seguimiento de candidatos (ATS, por sus siglas en inglés), así como a servicios como Built In NYC y Sweepy; además, 21 portales más cubren ofertas laborales a nivel nacional. Los datos se publican sin necesidad de claves especiales, mientras que cuatro herramientas de agregación ofrecen listas de empleadores de forma gratuita. Sweepy no requiere listas de empleadores predefinidas para funcionar: los identificadores de los portales son suficientes para utilizarlos directamente, y la opción `sources.seed_lists.enabled` permite acceder a listas seleccionadas cuidadosamente.

## Motores integrados

| Motor | Lo que lee | Clave necesaria | Solicitudes por barrido |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | Ninguno | Uno por título por plataforma. |
| `ats` | Foros de empleadores, Computrabajo, foros nacionales | Ninguno | Uno por foro o empleador |
| `free_api` | Feeds públicos que devuelven datos | Ninguno | Uno por feed |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | Una clave gratuita por proveedor | Una clave por título y por proveedor |

`sources.enabled` enumera los motores que deben ejecutarse. Si se omite, Sweepy activa JobSpy y cualquier plataforma nacional que corresponda al país de búsqueda. Los lectores de sistemas de gestión de candidatos (ATS) del empleador se activan si se especifican las plataformas o se eligen listas seleccionadas.

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
  seed_lists:
    enabled: false
```

## Foros de empleadores

Los nueve lectores de sistemas de gestión de carreras (ATS) abren directamente el sistema correspondiente, y cada uno de ellos realiza una solicitud a un punto final (endpoint) público; por lo tanto, ningún cuenta, navegador ni proxy interviene en el proceso de solicitud. Por su parte, “Built In NYC” lee una plataforma de empleos pública. Las listas de empleos disponibles por defecto no se muestran; para incluirlas, se debe especificar el nombre de la plataforma en el perfil o utilizar el marcador `sources.seed_lists.enabled: true`.

| Lector | Clave de configuración | Lista de semillas opcional | Punto final | Comportamiento por país |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs` | Lee primero el listado y obtiene `/jobs/{id}` solo para los títulos coincidentes |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | Las “semillas” no etiquetadas responden a cada perfil. |
| Palanca | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | Las “semillas” no etiquetadas responden a cada perfil. |
| Viable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | Las respuestas generadas automáticamente („semillas“) se aplican a todos los perfiles. |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` filtros antes de recuperar el cuerpo, y `sectors` reduce el número de empresas |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | Solo lee los nombres de los países que están almacenados en sus datos. |
| Candidato | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | Solo lee los nombres de los países que se indican. |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | Solo lee los nombres de los países que se indican como “semillas”. |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | Una semilla termina con `US`, `CA` o `ALL` |
| Construido en Nueva York | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | Solo en Nueva York |

Cada lector recibe su propio indicador `enabled`, los identificadores de las tablas (board IDs) que desee, y un presupuesto detallado.

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  seed_lists:
    enabled: false
  greenhouse:
    enabled: true
    boards: ["databricks", "gitlab", "cloudflare"]
    discovery: standard   # broad adds 619 bundled slugs
    concurrency: 1
  smartrecruiters:
    enabled: true
    slugs: ["SGS", "Aramark"]
    country: us
    max_details: 40
    sectors: ["53"]       # muestra solo las empresas etiquetadas para el sector 53
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### Listas de semillas (seed lists) y etiquetas de país (country tags) optativas

Los archivos que se encuentran bajo `data/sources/` contienen nombres de empleadores optativos y rutas de la categoría “Built In NYC”. Las listas de destino vacías nunca los cargan, a menos que el perfil establezca `sources.seed_lists.enabled: true`. Los ID de las juntas directivas explícitos y las rutas de la categoría “Built In” se ejecutan independientemente de este ajuste. La función de descubrimiento amplio de Greenhouse sigue siendo una opción explícita; `discovery: broad` lee su lista amplia predefinida.

Cada línea numerada puede terminar con una nota de tipo `#`. Sweepy interpreta esta nota como el número de publicaciones que corresponden a dicha línea, así como el nombre del país indicado por las dos letras que siguen a la nota; el resto de los contenidos de la línea se ignora.

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- El interruptor “seed-list” controla las opciones de respaldo. Establezca `sources.seed_lists.enabled: true` para leer las listas de empleadores incluidas en los paquetes, así como las categorías proporcionadas por Built In NYC. Deje este valor en “false” si solo desea utilizar los identificadores de tablas y las rutas de categorías especificadas.
- **Una lista con nombre tiene prioridad.** Cuando el lector dispone de identificadores (IDs) específicos, estos se utilizan en lugar de la lista regular preparada previamente.
- **El “punto final” selecciona las líneas correspondientes.** Un perfil identificado por el código `GB` lee las líneas indicadas por `GB`, así como las líneas representadas por `ALL`; por lo tanto, una solicitud proveniente de Londres nunca afectará los datos almacenados en un sistema de Berlín.
- Una línea de Workday que no está etiquetada se presenta como `US`. Una línea que no está etiquetada en los otros nueve lectores se aplica a todos los perfiles.
- Los grupos de datos recopilados («pools of data») amplían la lista seleccionada únicamente cuando están activados. El botón `merge_harvested` permite agregar nuevas entradas para el país correspondiente al perfil; el botón `{reader}_harvested.txt` también realiza esta función. Se genera una línea de piscina sin etiquetas cuando el perfil establece un país.
- **Workday necesita una lista de candidatos.** Debido a que no existe un directorio público, `data/sources/workday_candidates.txt` contiene información sobre 278 empleadores de 17 sectores. `python tools/probe_workday_seeds.py --merge` verifica la existencia de cada uno de ellos en tiempo real y registra los datos de los empleadores que han respondido.

Workday envía solicitudes de cobertura (requests for coverage).

| Configuración | Valor predeterminado | Qué cambia |
|:--------|:--------|:----------------|
| `boards` | `[]` | Si no están habilitadas las listas de empleadores (“seed lists”), la función “Empty” no muestra ninguna información. Al activar el modo “seed”, se muestran hasta 36 listas de empleadores verificadas, ordenadas por tamaño descendente. |
| `pages` | 3 | Se muestran 20 publicaciones por página, es decir, 60 filas por tabla. |
| `search` | `true` | Pide al consejo directivo un título; dicho título se encuentra en las cientos de filas siguientes del documento. |
| `max_searches` | 6 | Títulos solicitados por junta |
| `max_details` | 15 | Cuerpos de publicaciones recuperados por cada barrido |
| `max_boards` | 40 | Los tableros se leen en modo de inicio (seed mode). |
| `states` | `[]` | “Empty” deriva su estado de `search.location`. |

### Trabajo en la Informática

Cada país de América Latina tiene su propio sitio web; en total, son 18. El lector puede generar el subdominio basándose en el país del perfil correspondiente. El perfil de Londres no incluye este subdominio. Cada tarjeta muestra al empleador, la ciudad y la remuneración. Cada página de publicación contiene un elemento con el código `schema.org` que contiene el texto completo del anuncio de trabajo.

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## Juntas nacionales

24 lectores cubren 16 mercados. Cada tablero solo responde de su propio mercado. Una configuración implícita del ATS habilita los tableros disponibles para el país de búsqueda. Si configuras `sources.enabled` tú mismo, incluye `ats` y configura `sources.locale_boards.enabled: true` para consultar los exámenes nacionales.

| Clave | Junta Directiva | Mercado | Ámbito |
|:----|:------|:------- |:------|
| `reed` | Reed | Gran Bretaña | País |
| `ba` | Busca de empleo en agencias de trabajo | Alemania | País |
| `jobtech` | Arbetsformedlingen | Suecia | País |
| `mcf` | MyCareersFuture | Singapur | País |
| `bayt` | Bayt | Emiratos Árabes Unidos | País |
| `jobbank` | Banco de Empleo de Canadá | Canadá | País |
| `talentca` | Talent.com Canadá | Canadá | País |
| `eluta` | Eluta | Canadá | País |
| `alberta` | Alberta Job Postings | Alberta | Provincia: `AB` solo |
| `bandana` | Bandana | Estados Unidos | País, y hace falta una ciudad que se pueda identificar |
| `elempleo` | Empleo | Colombia | País |
| `empregos` | Empregos.com.br | Brasil | País |
| `mjm:ng` | MyJobMag | Nigeria | País |
| `mjm:ke` | MyJobMag | Kenia | País |
| `mjm:za` | MyJobMag | Sudáfrica | País |
| `jbm:ng` | Jobberman | Nigeria | País |
| `jbm:gh` | Jobberman | Ghana | País |
| `jwk` | Jobweb Kenia | Kenia | País |
| `cj` | CareerJunction | Sudáfrica | País |
| `tnj` | Tanitjobs | Túnez | País |
| `jobswa` | Empleos en Australia Occidental | Australia Occidental | Estado: `WA` solo |
| `qldjob` | SmartJobs Queensland | Queensland | Estado: `QLD` solo |
| `ethical` | Empleos éticos | Australia | País |
| `nzgovt` | Empleos del Gobierno de Nueva Zelanda | Nueva Zelanda | País |

```yaml title="profiles/london.yaml"
sources:
  locale_boards:
    enabled: true
    sites: []          # empty uses every board for the profile country
    queries: []        # empty uses the sector's local titles
    max_searches: 6
    max_details: 8
    detail_pages: true
```

Mientras el bloque esté desactivado, el registro informa sobre el panel que sirve a su mercado:

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

El asistente enumera todos los organismos nacionales de empleo correspondientes al país del perfil, cada uno etiquetado con su región. Un perfil de Sídney ve las opciones Jobs WA, Ethical Jobs y SmartJobs Queensland (Queensland). En el momento de la búsqueda, solo se considera el organismo que abarca la ciudad correspondiente; por lo tanto, se ejecuta Ethical Jobs, mientras que los otros dos organismos no muestran resultados.

![El grupo de portales nacionales del asistente para Australia, que incluye Jobs WA con la etiqueta WA, Ethical Jobs con la etiqueta AU y SmartJobs (Queensland) con la etiqueta QLD](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt` y `jobswa` requieren un manejo especial; cada lector debe interpretarlos según corresponda. `mcf`, `bayt` y `nzgovt` extienden el tiempo de espera (timeout). `jobswa` publica cinco campos ocultos y responde mediante un flujo de datos (stream) acelerado (Turbo Stream). Una tabla que devuelve un resultado de verificación del bot genera un error específico en lugar de indicar que el mercado está vacío. Las [advertencias relativas al entorno local](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) detallan las peculiaridades de cada tabla.

Particularidades del analizador y del transporte específicas de cada tablero:

- **`eluta`** muestra `/hr` en las tarifas por hora y omite las unidades en los salarios anuales. El lector infiere la unidad a partir de la magnitud. El servidor también rechaza el conjunto de cifrados DHE predeterminado de Python. Sweepy monta un contexto TLS sin DHE en lugar de bajar el nivel de seguridad.
- **`alberta`** omite el campo del empleador porque la provincia es el empleador. Declara `regions: ("AB",)`. Un perfil de Toronto lo omite igual que Jobs WA para Sydney.
- **`bandana`** consulta mediante un cuadro delimitador geográfico y omite los títulos de las filas de búsqueda. El lector geocodifica el centro de una ciudad de EE. UU. y lee hasta doce páginas de publicaciones para extraer los títulos. Las ciudades sin ubicar o fuera de EE. UU. devuelven cero filas.

## Feeds gratuitos

Estos puntos finales publican JSON sin ninguna clave:

| Proveedor | Plataforma |
|:---------|:------|
| `remotive` | Remotive |
| `remoteok` | RemoteOK |
| `arbeitnow` | Arbeitnow |
| `jobicy` | Jobicy |
| `himalayas` | Himalayas |
| `working_nomads` | Working Nomads |

```yaml title="profiles/remote.yaml"
sources:
  free_api:
    enabled: true
    providers: [jobicy, remoteok, working_nomads]
    max_age_days: 0    # 0 keeps every posting
```

Este bloque está desactivado por defecto, ya que cada fuente de datos publica información durante un período de tiempo corto; se realiza una solicitud por fuente de datos en cada ronda de recopilación de datos, y si una fuente deja de responder, se omite en la siguiente ronda.

## Agregadores que requieren clave de acceso \{#keyed-aggregators\}

Adzuna, Jooble, USAJobs y Findwork proporcionan una clave de acceso gratuita; cada clave proviene de una variable de entorno, lo que evita que las credenciales queden almacenadas en un archivo compartido.

| Proveedor | Variables | Aplica a |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 países, cada uno con su propio índice |
| `jooble` | `JOOBLE_API_KEY` | Cualquier país |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | Contrataciones federales en los Estados Unidos |
| `findwork` | `FINDWORK_API_TOKEN` | Cualquier país |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

Si se habilita un proveedor sin su clave de acceso, la recopilación de datos se detiene antes de realizar la primera solicitud; `sweepy --check-keys` muestra las claves disponibles en el entorno y `sweepy --check-keys --live` solicita tres registros reales a cada servicio.

Adzuna consulta el índice para determinar el país del perfil; si el país no pertenece a los 19 incluidos, se omite y se registra como “`no site for NG`”. No se recurre al índice alternativo.

## Motores de agregación de datos

Desde `jobspy` hasta `python-jobspy`, se leen los datos de ocho paneles (boards).

| Plataforma | Alcance geográfico |
|:------|:------|
| LinkedIn | A nivel mundial |
| Indeed | En 71 de los 252 países |
| Glassdoor | Solo en los Estados Unidos |
| ZipRecruiter | Solo en los Estados Unidos |
| Google Jobs | Si el país del perfil tiene una página web oficial |
| Bayt | Oriente Medio |
| Naukri | India |
| BDJobs | Bangladés |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  routing:
    enabled: true
  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: false
```

Establecer `sources.routing.enabled: true` asigna a cada tablero compartido un propietario entre `jobspy` y `jobdrop`, usando rendimientos aprendidos en `data/sources/routing_yields.json`. Cuando un propietario no devuelve nada o recibe HTTP `429`, Sweepy completa ese tablero en el motor hermano. Cada complemento se limita a 3 títulos y 30 segundos por título, y omite los hermanos que ya recibieron `429` en el mismo barrido.

### Motores opcionales \{#optional-engines\}

Los motores opcionales se instalan por sí mismos. Cada uno añade nuevas funcionalidades en lugar de reemplazar las ya existentes.

| Motor | Tableros | Antes de instalar |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | Ninguno |
| `openroles` | Las herramientas Greenhouse, Lever, Ashby y Workday que mencionas | Una `companies` lista |
| `jobdrop` | 33 plataformas de empleo, entre ellas Google, Wellfound, iCIMS, Dice y USAJobs | `--allow-engine-conflicts`, junto con JobSpy |

```powershell title="Terminal"
sweepy --install-engines all
```

El conjunto `all` omite el paso de JobDrop; este paso, de hecho, “fija” el estado de `curl-cffi<0.8` en cierto estado, mientras que JobSpy necesita el valor de `curl_cffi>=0.16.2`. Instale JobDrop por separado.

```powershell title="Terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

La opción **Descargar motores de trabajo** del asistente de configuración realiza las mismas instalaciones. Luego, se enumera el motor correspondiente bajo `sources.enabled` y se configuran sus opciones.

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## Reglas de acceso

Un lector se ejecuta cuando ambos interruptores están activados.

1. `sources.enabled` nombra su motor; si el perfil omite la clave, Sweepy ejecuta tanto `jobspy` como `ats`.
2. Si `sources.<reader>.enabled` es verdadero y `platforms.<reader>` también es verdadero, entonces…

Ambas opciones (“reader gates”) están configuradas por defecto en “true”, pero no eligen directamente al empleador. La opción `sources.seed_lists.enabled` controla las listas de empleadores seleccionados cuidadosamente. El bloque `platforms` se mantiene para los perfiles creados antes de que la opción `sources` ampliara sus listas de empleadores; los nuevos perfiles deben utilizar la opción `sources`.

«Built In NYC» y «Glassdoor» rompen este patrón.

- “Built In NYC” no contiene el marcador `platforms.builtinnyc`; por lo tanto, el contenido correspondiente a `sources.builtinnyc.enabled` se decide de forma independiente.
- **Glassdoor** utiliza el comando `python-jobspy` y respeta las instrucciones especificadas en `sources.jobspy.glassdoor`. La clave `platforms.glassdoor` no existe.

## Plataformas personalizadas

Para registrar un tablero (board) en Sweepy, es necesario tener una cuenta con un nivel de acceso superior a `platforms.custom`. El motor de Sweepy compara cada enlace a empleo que encuentra con los dominios especificados por el usuario y envía los resultados que coincidan a su directorio de informes interno.

```yaml title="profiles/paralegal_nyc.yaml"
platforms:
  custom:
    - name: "LawCrossing"
      domain: "lawcrossing.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true
```

| Campo | Obligatorio | ¿Para qué sirve? |
|:------|:--------:|:-------------|
| `name` | **Sí** | La etiqueta “Sweepy” se muestra en los informes. |
| `domain` | **Sí** | El dominio o la ruta comparada con cada enlace de trabajo |
| `enabled` | No | `false` mantiene la entrada y omite el resultado del partido. |

## Costo de la solicitud

Una inspección (o “barrida”) cuesta una solicitud por junta directiva o empleador, más una solicitud adicional por cada puesto de trabajo en el motor de búsqueda de empleos. Todo el presupuesto se basa en esta distribución.

- `max_queries` (12) Títulos en mayúsculas para cada ubicación.
- `max_query_pairs` (12): Indica el producto que se refiere, así como las ubicaciones en las que está disponible.
- `max_searches` (6): Títulos en mayúsculas para cada junta nacional y para cada junta de Workday.
- `max_details`: La cantidad de datos que se obtienen por lector.

Una selección que abarca 23 sectores envía aproximadamente 190 anuncios de empleo. La consulta con presupuesto específico envía solo 12 anuncios; los otros 178 siguen mostrando los anuncios publicados por los lectores del tablón de empleos, lo que implica un costo de una solicitud por empleador, independientemente del título del puesto. Así lo indica el registro.

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` establece el tiempo de pausa entre las solicitudes y su valor predeterminado es de 0.2 segundos. Si se utilizan listas de inicio (seed lists), las listas más pequeñas se completarán más rápidamente.

## Compatibilidad de la plataforma

Sweepy interpreta los valores HTML y JSON sin utilizar un navegador sin interfaz gráfica (headless browser).

| Tipo de plataforma | Ejemplos | Compatibilidad | Precauciones |
|:--------------|:---------|:--------------|:--------|
| **Sistemas de gestión de procesos de contratación (ATS) públicos JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **Completamente soportados** | Una carga útil proporciona el título y el lugar. Ashby, Lever, Workable, Personio y Recruitee también devuelven el cuerpo. Greenhouse obtiene `/jobs/{id}` para los títulos coincidentes. SmartRecruiters y Workday obtienen los cuerpos por separado, limitados por `max_details`. Rippling puntúa según el título hasta que el relleno lee la página |
| **Renderizado por el servidor HTML** | Built In NYC, Reed, Bayt, CareerJunction | **Soportado** | El cuerpo del anuncio puede requerir una segunda solicitud, limitada por `max_details` |
| **Portales con autenticación restringida** | Intranets corporativos | **No soportado** | Requieren cookies de sesión o credenciales de autenticación unificada (SSO). |
| **Tableros protegidos por bot** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **Rechazado** | Un mensaje de error específico reemplaza el resultado vacío, y el tablero se mantiene fuera del sistema por diseño. |

Una tabla que no cuenta con ningún lector sigue apareciendo en un informe cuando un agregador la incluye. Registre su dominio bajo `platforms.custom` para redirigir dichas publicaciones a su propio directorio.
