# Extracción de fuentes y compatibilidad con plataformas

> Revisa cada fuente que lee Sweepy, la configuración que la habilita, el archivo seed que la respalda y cuánto cuesta cada una en solicitudes.

Sweepy cuenta con cuatro motores integrados, tres motores opcionales y 79 tableros detrás del selector. Los lectores de empleadores abren sistemas de seguimiento de candidatos (ATS) y Built In NYC, mientras que 21 lectores cubren tableros nacionales de empleo. Los feeds sin clave publican JSON, y cuatro agregadores requieren una clave gratuita. Esta página documenta cada fuente y la configuración que la habilita.

## Motores integrados

| Motor | Qué lee | Clave necesaria | Solicitudes por barrido |
|:-------|:--------------|:-----------|:-------------------|
| `jobspy` | LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri, BDJobs | Ninguna | Una por título por tablero |
| `ats` | Tableros de empleadores, Computrabajo, tableros nacionales | Ninguna | Una por tablero o empleador |
| `free_api` | Feeds públicos que devuelven JSON | Ninguna | Una por feed |
| `keyed_api` | Adzuna, Jooble, USAJobs, Findwork | Una clave gratuita por proveedor | Una por título por proveedor |

`sources.enabled` enumera los motores para ejecutar. Omite la clave y Sweepy ejecuta `jobspy` junto con los lectores nativos de ATS:

```yaml title="profiles/london.yaml"
sources:
  enabled: [jobspy, ats, keyed_api]
```

## Tableros de empleadores

Los nueve lectores de ATS abren directamente un sistema de carreras, y cada uno llama a un punto final público, por lo que ninguna cuenta, navegador ni proxy entra en la solicitud. Built In NYC lee en su lugar un tablón de empleos público.

| Lector | Clave de configuración | Archivo de semillas | Punto final | Comportamiento por país |
|:-------|:-----------|:----------|:---------|:-----------------|
| Greenhouse | `sources.greenhouse` | `data/sources/greenhouse_boards.txt` (30) | `boards-api.greenhouse.io/v1/boards/{board}/jobs?content=true` | Las semillas sin etiquetar responden a cada perfil |
| Ashby | `sources.ashby` | `data/sources/ashby_orgs.txt` (38) | `api.ashbyhq.com/posting-api/job-board/{org}` | Las semillas sin etiquetar responden a cada perfil |
| Lever | `sources.lever` | `data/sources/lever_companies.txt` (8) | `api.lever.co/v0/postings/{company}?mode=json` | Las semillas sin etiquetar responden a cada perfil |
| Workable | `sources.workable` | `data/sources/workable_slugs.txt` (9) | `apply.workable.com/api/v1/widget/accounts/{slug}?details=true` | Las semillas sin etiquetar responden a cada perfil |
| SmartRecruiters | `sources.smartrecruiters` | `data/sources/smartrecruiters_slugs.txt` (11) | `api.smartrecruiters.com/v1/companies/{slug}/postings` | `country` filtra antes de la obtención del cuerpo |
| Personio | `sources.personio` | `data/sources/personio_tenants.txt` (6) | `{tenant}.jobs.personio.de/xml?language=en` | Lee únicamente los países que nombran sus semillas |
| Recruitee | `sources.recruitee` | `data/sources/recruitee_tenants.txt` (3) | `{tenant}.recruitee.com/api/offers/` | Lee únicamente los países que nombran sus semillas |
| Rippling | `sources.rippling` | `data/sources/rippling_slugs.txt` (1) | `api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | Lee únicamente los países que nombran sus semillas |
| Workday | `sources.workday` | `data/sources/workday_boards.txt` (36) | `{tenant}.{host}.myworkdayjobs.com/wday/cxs/{tenant}/{site}/jobs` | Una semilla termina con `US`, `CA` o `ALL` |
| Built In NYC | `sources.builtinnyc` | `data/sources/builtin_categories.txt` (5) | `builtinnyc.com/{category}` | Solo Nueva York |

Cada lector toma su propia bandera `enabled`, una lista de semillas y un presupuesto de detalles:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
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
  builtinnyc:
    enabled: true
    categories: ["jobs/legal", "jobs/legal/search/paralegal"]
    detail_pages: false
```

### Cómo funcionan las semillas y las etiquetas de país

Cada línea de semilla puede terminar con una nota `#`. Sweepy lee la nota para el recuento de publicaciones que validó la línea y para un país de dos letras al final, e ignora el resto.

```text title="data/sources/workday_boards.txt"
bmo.wd3/External   # 918 postings, finance, BMO, CA
chipotle.wd5/chipotecareers   # 202 postings, food, Chipotle
```

- **Una lista vacía recurre al archivo de semillas curado.** `boards: []` lee el archivo. Una lista nombrada lo reemplaza.
- **La puerta de control de país selecciona las líneas.** Un perfil `GB` lee las líneas `GB` más las líneas `ALL`, por lo que un barrido en Londres nunca consulta un tablero de Berlín.
- **Una línea de Workday sin etiquetar se interpreta como `US`.** Una línea sin etiquetar en los otros nueve lectores se aplica a cada perfil.
- **Los conjuntos cosechados amplían la lista curada.** `merge_harvested` añade entradas `{reader}_harvested.txt` para el país del perfil. Elimina una línea de conjunto sin etiquetar cuando el perfil establece un país, porque un tablero desconocido consume una solicitud que el filtro por área descarta posteriormente.
- **Workday necesita una lista de candidatos.** Como no existe un directorio público, `data/sources/workday_candidates.txt` contiene 278 empleadores repartidos en 17 sectores. `python tools/probe_workday_seeds.py --merge` verifica cada uno en tiempo real y escribe los tableros que respondieron.

Workday intercambia solicitudes por cobertura:

| Configuración | Valor predeterminado | Qué cambia |
|:--------|:--------|:----------------|
| `boards` | `[]` | El valor vacío lee las 36 semillas verificadas, comenzando por el tablero más grande |
| `pages` | 3 | 20 publicaciones por página, por lo que 60 filas por tablero |
| `search` | `true` | Pide al tablero un título, el cual localiza publicaciones cientos de filas más abajo |
| `max_searches` | 6 | Títulos solicitados por tablero |
| `max_details` | 15 | Cuerpos de publicaciones obtenidos por barrido |
| `max_boards` | 40 | Tableros leídos en modo semilla |
| `states` | `[]` | El estado vacío se deriva de `search.location` |

### Computrabajo

Un sitio por país latinoamericano, 18 en total. El lector construye el subdominio a partir del país del perfil. Un perfil de Londres lo omite. Cada tarjeta enumera al empleador, la ciudad y la remuneración. Cada página de publicación publica una `schema.org` JobPosting con el cuerpo completo.

```yaml title="profiles/madrid.yaml"
sources:
  computrabajo:
    enabled: true
    queries: []        # empty uses the sector's Spanish titles
    max_searches: 6
    max_details: 16
    detail_pages: true
```

## Tableros nacionales

21 lectores cubren 15 países. Cada tablero responde únicamente para su propio mercado, y todo el bloque está desactivado por defecto. Un perfil estadounidense lo omite.

| Clave | Tablero | Mercado |
|:----|:------|:-------|
| `reed` | Reed | Gran Bretaña |
| `ba` | Arbeitsagentur Jobsuche | Alemania |
| `jobtech` | Arbetsformedlingen | Suecia |
| `mcf` | MyCareersFuture | Singapur |
| `bayt` | Bayt | Emiratos Árabes Unidos |
| `jobbank` | Job Bank Canada | Canadá |
| `talentca` | Talent.com Canada | Canadá |
| `elempleo` | Elempleo | Colombia |
| `empregos` | Empregos.com.br | Brasil |
| `mjm:ng` | MyJobMag | Nigeria |
| `mjm:ke` | MyJobMag | Kenia |
| `mjm:za` | MyJobMag | Sudáfrica |
| `jbm:ng` | Jobberman | Nigeria |
| `jbm:gh` | Jobberman | Ghana |
| `jwk` | Jobweb Kenya | Kenia |
| `cj` | CareerJunction | Sudáfrica |
| `tnj` | Tanitjobs | Túnez |
| `jobswa` | Jobs WA | Australia Occidental |
| `qldjob` | SmartJobs Queensland | Queensland |
| `ethical` | Ethical Jobs | Australia |
| `nzgovt` | NZ Government Jobs | Nueva Zelanda |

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

Mientras el bloque permanece desactivado, el registro informa del tablón que atiende tu mercado:

```text
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
```

El asistente enumera todos los tablones nacionales del país del perfil, cada uno con su etiqueta de región. Un perfil de Sídney ve Jobs WA (WA), Ethical Jobs (AU) y SmartJobs Queensland (QLD). Al buscar, el filtro de región solo lee el tablón que cubre la ciudad, así que Ethical Jobs se ejecuta y los dos tablones estatales registran la omisión.

![El grupo de tablones nacionales del asistente para Australia, que lista Jobs WA con la etiqueta WA, Ethical Jobs con la etiqueta AU y SmartJobs Queensland con la etiqueta QLD](../screenshots/sweepy-13-national-boards.png)

`mcf`, `bayt`, `nzgovt` y `jobswa` requieren un tratamiento especial, y cada lector gestiona su propio caso. `mcf`, `bayt` y `nzgovt` amplían el tiempo de espera, y `jobswa` publica cinco campos ocultos y responde mediante un Turbo Stream. Un tablón que devuelve una comprobación de bot genera un error nombrado en lugar de informar de un mercado vacío. [Precauciones por región](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) enumera las peculiaridades de cada tablón.

## Feeds gratuitos

Estos puntos finales publican JSON sin clave:

| Proveedor | Tablero |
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

El bloque está desactivado de forma predeterminada porque cada fuente publica un intervalo de fechas corto. Una solicitud por fuente por barrido, y una fuente que deja de responder registra un salto.

## Agregadores con clave \{#keyed-aggregators\}

Adzuna, Jooble, USAJobs y Findwork emiten cada uno una clave gratuita. Cada clave proviene de una variable de entorno en lugar del perfil, lo que mantiene las credenciales fuera de un archivo compartido.

| Proveedor | Variables | Se aplica a |
|:---------|:----------|:-----------|
| `adzuna` | `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | 19 países, cada uno con su propio índice |
| `jooble` | `JOOBLE_API_KEY` | Cualquier país |
| `usajobs` | `USAJOBS_API_KEY`, `USAJOBS_EMAIL` | Contratación federal de Estados Unidos |
| `findwork` | `FINDWORK_API_TOKEN` | Cualquier país |

```yaml title="profiles/london.yaml"
sources:
  keyed_api:
    enabled: true
    providers: [adzuna, jooble]
    results_per_title: 25
```

Un proveedor que activas sin su clave detiene el barrido antes de la primera solicitud y nombra la variable. `sweepy --check-keys` imprime las claves presentes en tu entorno, y `sweepy --check-keys --live` solicita a cada servicio tres filas reales.

Adzuna consulta el índice para el país del perfil. Fuera de sus 19 países, el lector omite Adzuna y registra `no site for NG`. No recurre al índice estadounidense.

## Motores de agregación

`jobspy` lee ocho tableros mediante `python-jobspy`:

| Tablero | Alcance |
|:------|:------|
| LinkedIn | Mundial |
| Indeed | Un sitio por país para 71 de los 252 países |
| Glassdoor | Solo Estados Unidos |
| ZipRecruiter | Solo Estados Unidos |
| Google Jobs | Donde el país del perfil tenga un sitio |
| Bayt | Oriente Medio |
| Naukri | India |
| BDJobs | Bangladés |

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  jobspy:
    linkedin: true
    indeed: true
    glassdoor: true
    zip_recruiter: true
    proxies: []          # opt-in, read from this file only
    fetch_descriptions: true
```

### Motores opcionales \{#optional-engines\}

Los motores opcionales se instalan por separado. Cada uno añade tableros en lugar de reemplazar uno integrado:

| Motor | Tableros | Antes de instalar |
|:-------|:-------|:-------------------|
| `hirehunt` | LinkedIn, Indeed, Naukri, Shine, Internshala, Unstop, Google Careers, Amazon, Meta, Apple, Netflix, Microsoft | Ninguno |
| `openroles` | Tableros Greenhouse, Lever, Ashby y Workday que especifiques | Una `companies` lista |
| `jobdrop` | 33 tableros, incluidos Google, Wellfound, iCIMS, Dice y USAJobs | `--allow-engine-conflicts` junto con JobSpy |

```powershell title="Terminal"
sweepy --install-engines all
```

El conjunto `all` omite JobDrop, que fija `curl-cffi<0.8` mientras que JobSpy necesita `curl_cffi>=0.16.2`. Instálalo por separado:

```powershell title="Terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

La opción **Descargar motores de trabajo** del asistente de configuración ejecuta las mismas instalaciones. Luego, enumera el motor en `sources.enabled` y configura sus opciones:

```yaml title="profiles/paralegal_nyc.yaml"
sources:
  enabled: [jobspy, ats, openroles]
  openroles:
    ats: [greenhouse, lever, ashby, workday]
    companies: ["figma", "stripe", "notion"]
```

## Reglas de control de acceso

Un lector se ejecuta cuando ambos interruptores están activados:

1. `sources.enabled` nombra su motor, o el perfil omite la clave y Sweepy ejecuta `jobspy` junto con `ats`.
2. `sources.<reader>.enabled` es verdadero y `platforms.<reader>` es verdadero, siempre que ambos existan.

Ambos tienen como valor predeterminado verdadero. El bloque `platforms` persiste para perfiles escritos antes de que `sources` ampliara sus semillas, y los nuevos perfiles deben escribir `sources`.

Built In NYC y Glassdoor rompen este patrón:

- **Built In NYC** no tiene la clave `platforms.builtinnyc`, por lo que `sources.builtinnyc.enabled` decide por sí solo.
- **Glassdoor** ejecuta `python-jobspy` y respeta `sources.jobspy.glassdoor`. No existe la clave `platforms.glassdoor`.

## Plataformas personalizadas

Registra un tablero para el que Sweepy no tenga lector bajo `platforms.custom`. El motor compara cada enlace de empleo que descubre con tus dominios y envía una coincidencia a su propio directorio de informes.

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

| Campo | Obligatorio | Qué hace |
|:------|:--------:|:-------------|
| `name` | **Sí** | La etiqueta Sweepy que se muestra en los informes |
| `domain` | **Sí** | El dominio o la ruta comparada con cada enlace de trabajo |
| `enabled` | No | `false` mantiene la entrada y omite la coincidencia |

## Coste de la solicitud

Un barrido consume una solicitud por tablero o empleador, más una por título en un motor de consultas. Cada presupuesto deriva de esa distribución:

- `max_queries` (12) limita los títulos por ubicación.
- `max_query_pairs` (12) limita el producto de títulos y ubicaciones.
- `max_searches` (6) limita los títulos por tablero nacional y por tablero de Workday.
- `max_details` limita las obtenciones del cuerpo por lector.

Una selección de 23 sectores envía aproximadamente 190 títulos. El presupuesto de consulta envía 12 y los otros 178 siguen reconociendo publicaciones de los lectores de tableros, lo que cuesta una solicitud por empleador independientemente del título. El registro así lo indica:

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`SWEEPY_SOURCE_DELAY` establece la pausa entre solicitudes y tiene como valor predeterminado 0,2 segundos. Las listas de semilla más pequeñas terminan más rápido, así que recórtalas primero cuando un barrido parezca lento.

## Compatibilidad de la plataforma

Sweepy lee HTML y JSON sin un navegador sin cabeza.

| Tipo de plataforma | Ejemplos | Compatibilidad | Precauciones |
|:--------------|:---------|:--------------|:--------|
| **ATS público JSON** | Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Personio, Recruitee, Rippling, Workday | **Totalmente compatible** | Una carga útil proporciona el título y el lugar. Greenhouse, Ashby, Lever, Workable, Personio y Recruitee también devuelven el cuerpo. SmartRecruiters y Workday lo obtienen por separado, limitado por `max_details`. Rippling puntúa con el título hasta que una actualización posterior lea la página |
| **Renderizado en servidor HTML** | Built In NYC, Reed, Bayt, CareerJunction | **Compatible** | El cuerpo de una publicación puede requerir una segunda solicitud, limitada por `max_details` |
| **Portales protegidos con autenticación** | Handshake, intranets corporativas | **No compatible** | Estos requieren cookies de sesión o credenciales de SSO |
| **Tableros protegidos con bots** | SEEK, CareerOne, I Work for NSW, NEOGOV, hh.ru, Wuzzuf | **Denegado** | Un error nombrado reemplaza un resultado vacío, y el tablero permanece fuera por diseño |

Un tablero sin lectores sigue apareciendo en un informe cuando un agregador lo incluye. Registra su dominio bajo `platforms.custom` para enrutar esas publicaciones a su propio directorio.
