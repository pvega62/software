# Configuración de Sweepy

> Configure su perfil de búsqueda utilizando un archivo de configuración YAML o el asistente de configuración interactivo.

Has instalado Sweepy. Ahora necesitas un perfil. Esta guía te ayudará a crear ese perfil y a iniciar tu primera búsqueda (o “sweep”).

Un perfil de configuración establece tu ubicación objetivo, los títulos de empleo que se deben buscar y el currículo con el que se evaluarán esas posiciones laborales.

Un perfil es un pequeño archivo de texto en formato YAML. Este archivo organiza los datos mediante indentaciones, puntos y comas, y saltos de línea. No es necesario escribir código; si puedes leer una lista de la compra, puedes leer un perfil.

## Opción A: Ejecutar el asistente de configuración interactivo

El asistente de configuración crea un perfil funcional a partir de las respuestas proporcionadas. Abre la plataforma de búsqueda antes de mostrar el cuestionario y genera el archivo de configuración en su lugar.

Ejecuta este comando:

```powershell title="Terminal"
sweepy --setup
```

El mago imprime su bandera y, a continuación, la plataforma de lanzamiento. La línea de estado que se muestra debajo de las tiles indica el perfil que ha sido cargado; por ejemplo, «`Current profile: Alex Rivera  /  4 titles  /  Ready`». Si aún no se ha cargado ningún perfil, la línea de estado muestra «`Current profile: none loaded  /  build one to start`».

La pantalla de inicio muestra seis iconos. **Iniciar Sweep** ejecuta el perfil cargado. **Cargar perfil** abre una búsqueda guardada. **Crear perfil** inicia una nueva búsqueda y te hace preguntas en lenguaje sencillo. **Configuración de Sweep** controla la clasificación, las tarjetas, la moneda de pago y el historial. **Caja de herramientas de Sweepy** incluye la edición de perfiles, la gestión del motor, la gestión del agregador, la clave de búsqueda de la API, los detalles de salida de la consola, el botón de depuración, la ayuda, los registros recientes, la conversión de documentos y las actualizaciones. **Salir de Sweepy** guarda tus cambios y cierra el asistente.

La [referencia de comando](https://pvega62.github.io/software/es/docs/sweepy/reference/cli-reference.md) enumera las opciones disponibles («flags») para cada entrada.

Aquí está la salida del terminal de la primera sesión del asistente de Alex, que utiliza la ruta **Build Profile**:

```powershell title="Launchpad"
╭────────────────────────────────────────────────────────────────────────────╮
│  SWEEPY  /  SEARCH LAUNCHPAD                                               │
├────────────────────────────────────────────────────────────────────────────┤
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 01  START SWEEP                │   │ 04  BUILD PROFILE              │   │
│  │ Run your job search now        │   │ Set up your job search         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 02  LOAD PROFILE               │   │ 05  SWEEP SETTINGS             │   │
│  │ Open a search you saved        │   │ Ranking, cards, tracking       │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
│  ╭────────────────────────────────╮   ╭────────────────────────────────╮   │
│  │ 03  SWEEPY'S TOOLBOX           │   │ 06  EXIT SWEEPY                │   │
│  │ Edit profile, logs, help       │   │ Save changes and close         │   │
│  ╰────────────────────────────────╯   ╰────────────────────────────────╯   │
├────────────────────────────────────────────────────────────────────────────┤
│  Current profile: none loaded  /  build one to start                       │
│  ↑ ↓ ← → navigate   Enter select   Esc exit                                │
╰────────────────────────────────────────────────────────────────────────────╯
```
```powershell title="Preguntas de perfil"
Selected: 04  BUILD PROFILE

What is your name? Alex Rivera
What job titles are you looking for?
  (Separate multiple titles with a comma)
  > Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary

Where do you want to work? (City, Country, or City, State): New York, NY

ZIP or postal code for your search area? (Leave blank to skip): 10032

How far from 10032 should the search reach, in miles? (Leave blank to search the city alone): 25

Do you want to see remote-only roles? (yes/no): no

Do you want to include hybrid roles? (yes/no): yes

What is the path to your resume PDF?
  Hint: In File Explorer, select the file and press Ctrl+Shift+C (Windows 11); on older Windows, Shift+right-click and pick Copy as path.
  > Alex_Rivera_Resume.pdf

What is your minimum target salary? (Leave blank to skip): 65000

Which boards do you want to search? Employer boards, national boards, and downloaded engines are grouped.
  ── jobspy · built in ──
  ● LinkedIn  [jobspy · built in]
  ● Indeed  [jobspy · built in]
  ● Glassdoor  [jobspy · built in]
  ● ZipRecruiter  [jobspy · built in]
  ○ Google Jobs  [jobspy · built in]
  ○ Bayt  [jobspy · built in]
  ○ Naukri  [jobspy · built in]
  ○ BDJobs  [jobspy · built in]
  ── ats · built in ──
  ● Greenhouse  [ats · built in]
  ● Ashby  [ats · built in]
  ● Lever  [ats · built in]
  ● Workable  [ats · built in]
  ● Workday  [ats · built in]
  ● SmartRecruiters  [ats · built in]
  ● Personio  [ats · built in]
  ● Recruitee  [ats · built in]
  ● Rippling  [ats · built in]
  ● Built In NYC  [ats · built in]
  ● Computrabajo  [ats · built in]
  ○ Locale boards  [ats · built in]
  ── free_api · built in ──
  ○ Remotive  [free_api · built in]
  ○ RemoteOK  [free_api · built in]
  ○ Arbeitnow  [free_api · built in]
  ○ Jobicy  [free_api · built in]
  ○ Himalayas  [free_api · built in]
  ○ Working Nomads  [free_api · built in]
  ── keyed_api · built in ──
  ○ Adzuna  [keyed_api · built in]
  ○ Jooble  [keyed_api · built in]
  ○ USAJobs  [keyed_api · built in]
  ○ Findwork  [keyed_api · built in]

Do you want to add custom platforms or ATS domains? (yes/no): yes

Enter custom platform names and domains (format: Name:domain.com, comma-separated):
  e.g. SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr
  > SmartRecruiters:smartrecruiters.com, Breezy HR:breezy.hr

Enter must-have skills or keywords to prioritize (comma-separated, leave blank to extract from resume): Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research

What export formats do you want?
  [x] PDF Report
  [x] CSV Spreadsheet
  [ ] JSON Data

Add job-tracking columns to the CSV? (date applied, status, interview stage, offer, follow-up date, contact, notes): (yes/no): yes

Do you want to configure multiple resume tracks (e.g. Tech Writer vs UX Writer)? (yes/no): no

Do you have a portfolio, writing samples, or case studies to submit with applications? (yes/no): no

Enable debug logging? (Logs are saved under logs/ in the application directory): (yes/no): no

What would you like to do?
  1. Submit profile
  2. Edit an answer
  3. Toggle job tracking columns
  4. Manage job engines
  5. Adjust engine performance
  6. Download job engines
  7. Convert a document to PDF (bonus)
  8. Show help
  9. Show recent logs
  10. Start over
```

El selector enumera las listas de contenidos que Sweepy puede buscar, agrupadas según el motor que las lee. Después de los cuatro motores integrados, se presentan otros grupos de motores opcionales.

![El selector de portales del asistente muestra los grupos «jobspy», «ats», «free_api» y «keyed_api», con las fuentes de «jobspy» y los lectores de «ats» marcados por defecto](./screenshots/sweepy-12-board-picker.png)

:::tip
Puede ejecutar de nuevo `sweepy --setup` en cualquier momento para crear un nuevo perfil o editar uno existente. El asistente de configuración guarda los cambios en el archivo que se genera y no afecta a los demás perfiles.

Para omitir el proceso de inicio y editar un perfil guardado directamente, utilice la marca `--profile`:

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## Opción B: Edite el archivo de configuración manualmente

Para ingresar sus configuraciones directamente, copie el modelo de ejemplo y ábralo en un editor de texto simple como Notepad o VS Code. Evite usar procesadores de texto, ya que estos reemplazan las comillas rectas por comillas curvas y dañan los marcadores como YAML.

**Windows**

```powershell title="Terminal"
copy config.sample.yaml profiles\alex_rivera_paralegal.yaml
notepad profiles\alex_rivera_paralegal.yaml
```

**macOS / Linux**

```bash title="Terminal"
cp config.sample.yaml profiles/alex_rivera_paralegal.yaml
open profiles/alex_rivera_paralegal.yaml    # macOS
# or: nano profiles/alex_rivera_paralegal.yaml   # Linux
```

### Perfil de Alex

El asistente genera este archivo en la dirección `profiles/alex_rivera_paralegal.yaml`. Las líneas que comienzan con `#` son comentarios; Sweepy las ignora y utiliza los valores predeterminados para cualquier sección o configuración que se omita.

```yaml title="profiles/alex_rivera_paralegal.yaml"
# ─────────────────────────────────────────────────
# Sweepy — Alex's Paralegal Profile
# ─────────────────────────────────────────────────

# Your name (appears in the PDF report header)
name: "Alex Rivera"

# ─── Job Search Settings ──────────────────────────
search:
  # List every job title you want to find.
  # The engine searches for ALL of these titles simultaneously.
  titles:
    - "Paralegal"
    - "Legal Assistant"
    - "Litigation Support Specialist"
    - "Legal Secretary"

  # Your target city and state.
  location: "New York, NY"

  # Set to true to ONLY see remote roles.
  # Set to false to see remote, hybrid, and on-site roles.
  remote_only: false

  # Set to false to exclude hybrid positions.
  include_hybrid: true

  # Minimum annual salary filter (optional).
  # Leave as 0 or remove this line to skip salary filtering.
  min_salary: 65000

# ─── Resume Settings ─────────────────────────────
resume:
  # The full path to your resume PDF on your computer.
  # On Windows, use double backslashes (\\) or forward slashes (/).
  path: "Alex_Rivera_Resume.pdf"

  # Must-have skills to prioritize for the match percentage.
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"

  # How heavily to weigh keyword matches when scoring roles.
  # 1.0 = standard weight. Increase to 2.0 if you want
  # exact skill matches to dominate the score.
  keywords_weight: 1.5

# ─── Source Settings ──────────────────────────────
# The wizard writes `sources`, which names the engines and the boards.
sources:
  enabled: [jobspy, ats]
  seed_lists:
    enabled: false
  routing:
    enabled: true

  jobspy:
    sites: [linkedin, indeed, glassdoor, zip_recruiter]
    request_delay_seconds: 1
    fetch_descriptions: false

  greenhouse:
    enabled: true
    boards: []           # e.g. ["relativity", "rocketlawyer"]; empty requires seed_lists.enabled: true
  ashby:
    enabled: true
    orgs: []
  lever:
    enabled: true
    companies: []
  workable:
    enabled: true
    slugs: []
  smartrecruiters:
    enabled: true
    slugs: []
  workday:
    enabled: true
    boards: []           # empty reads the 36 verified seeds

# Optional: extra domains Sweepy has no reader for.
platforms:
  custom:
    - name: "Dice"
      domain: "dice.com"
      enabled: true
    - name: "Breezy HR"
      domain: "breezy.hr"
      enabled: true

# ─── Export Settings ──────────────────────────────
export:
  # Comma-separated list of output formats.
  # Options: pdf, csv, json
  format: "pdf,csv"

  # Where to save the output files.
  # The engine creates this folder if it does not exist.
  output_dir: "results"
```

:::caution
**En Windows:** utilice dobles barras invertidas (`\\`) o barras normales (`/`) en las rutas (YAML). Una sola barra invertida (`\`) rompe el formato correcto.

✅ Correcto: `"C:\\Users\\Alex\\Documents\\resume.pdf"` o `"C:/Users/Alex/Documents/resume.pdf"`

❌ Incorrecto: `"C:\Users\Alex\Documents\resume.pdf"`
:::

## Uso de perfiles predefinidos

Sweepy incluye preconfiguraciones de perfiles listas para usar en la carpeta `profiles/`. Estas ocho cubren búsquedas comunes, y una plantilla se adapta a cualquier carrera.

| Archivo | Ruta profesional | Qué busca el perfil |
|:-----|:------------|:-----------------|
| `paralegal_nyc.yaml` | Área legal | Asistente jurídico, Auxiliar legal, Especialista en apoyo a litigios, Secretario jurídico |
| `frontend_developer.yaml` | Ingeniería de software | Desarrollador front end, Desarrollador React, Ingeniero de interfaz de usuario |
| `tech_writer.yaml` | Redacción técnica | 23 titulos, desde Redactor técnico hasta Gerente de localización |
| `healthcare.yaml` | Sanidad | Sector 29, con nueve titulos y 52 nombres de roles reconocidos |
| `retail.yaml` | Comercio minorista | Sector 41, con ocho titulos y 45 nombres de roles reconocidos |
| `warehouse_ops.yaml` | Logística | Sector 53, con siete titulos y 37 nombres de roles reconocidos |
| `london.yaml` | Ventas en Gran Bretaña | Sector 41, `London, UK`, con los títulos locales británicos |
| `k_jenkins_teacher.yaml` | Educación | Profesor |
| `template_custom.yaml` | Cualquier carrera | Ejemplos de titulos que puedes utilizar según tus necesidades. Cada configuración viene acompañada de una descripción. |

Para usar una preconfiguración, indica su nombre de archivo al ejecutar Sweepy.

```powershell title="Terminal"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
Puedes crear tantos perfiles como quieras; guarda uno diferente para cada variante de título de trabajo o ciudad objetivo. Cambia entre ellos al instante utilizando la opción `--profile`.
:::

## La caja de herramientas de Sweepy

Hay dos opciones en la caja de herramientas que determinan cuánto gasta Sweepy y cuánto imprime.

**Configurar la búsqueda por API** guarda una clave de proveedor de búsqueda para que Sweepy pueda buscar ofertas en dominios de bolsas de empleo que no aparecen en ningún directorio. El asistente te pide el proveedor, recoge la clave en un cuadro de diálogo oculto, realiza una consulta en tiempo real para validarla y, solo entonces, la guarda en el almacén de secretos de tu sistema operativo. Nunca guarda la clave en el perfil. La última pregunta es la frecuencia, que se muestra junto con su coste:

```text
How often should each job board be checked?
  > Every sweep      all 7 boards each run   ~84 queries/sweep, ~2,520/month
    Weekly rotation  ~1 board each run       ~12 queries/sweep,   ~360/month
    Custom interval  every N days            shown once N is entered
```

Elige la frecuencia que te puedas permitir. Una rotación semanal en un perfil diario revisa todos los foros en el plazo de una semana, cubriendo aproximadamente 1/7 de las consultas. `sweepy --forget-search-key` elimina la clave guardada.

**Detalles de salida del barrido** determina la cantidad de información que se imprime en un barrido. `Grouped` escribe los encabezados de cada etapa y una línea para las fuentes que no han devuelto nada, `Verbose` escribe una línea por fuente, placa y enlace, y `Quiet` escribe solo los encabezados de etapa y el bloque de cierre. Esta misma opción está disponible en cada ejecución como `--verbose-sources` o `-q`.

## Opción C: Automatización con la aplicación de escritorio Antigravity

Google Antigravity es una aplicación gratuita para agentes de IA que se conecta a Sweepy mediante el Protocolo de Contexto de Modelo. Esta opción te permite buscar empleos directamente desde la ventana de chat, sin abrir un terminal.

### ¿Por qué usar Sweepy a través de MCP?

* **Análisis de cualificaciones.** Gemini lee las descripciones completas de los empleos y identifica las habilidades requeridas, mientras que una búsqueda desde el terminal solo compara palabras clave.
* **Utiliza tu cuota de Google**: La aplicación consume la asignación estándar de tu cuenta de Google, evitando así suscripciones a API de terceros.
* **Búsquedas desde la conversación**: Describe los roles deseados en una solicitud de chat, y Antigravity genera el perfil y el informe PDF final.

### Comparación de métodos

| Característica | Opción A | Opción B | Opción C (Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **Interfaz** | Terminal CLI | Editor de texto | Interfaz gráfica de escritorio |
| **Configuración del perfil** | Cuestionario guiado | Edición manual de archivos | Comandos `/sweepy` |
| **Metodo de evaluación** | Superposición de palabras clave | Superposición de palabras clave | Coincidencia semántica de cualificaciones |
| **Costo de herramientas externas de IA** | Ninguno | Ninguno | Ninguno |
| **Requisitos previos** | Entorno de ejecución de Python | Entorno de ejecución de Python | Entorno de ejecución de Python + Interfaz gráfica Antigravity |

### Configuración rápida

Para configurar Sweepy en Antigravity se necesitan dos componentes: el servidor MCP para las herramientas de búsqueda y la función asociada al atajo `/sweepy`.

:::note[Descargar Antigravity]
Descargue la última versión de Antigravity desde la página oficial de Antigravity ([Antigravity page](https://antigravity.google)).
:::

#### Método 1: Preguntar al agente

Abra la aplicación de escritorio Antigravity, inicie una conversación y envíe este mensaje:

> > “Configúrame Sweepy: registra su servidor MCP local que está ejecutando `python <PATH_TO_SWEEPY>/server.py` e instala la habilidad desde `<PATH_TO_SWEEPY>/skills/sweepy`.”

Antigravity genera la configuración necesaria y agrega los archivos de habilidades (skill files) a su sistema.

#### Método 2: Configuración manual

Sigue estos pasos para configurar la app tú mismo:

1. **Agregar el servidor MCP**:
   - En la aplicación Antigravity Desktop, abra **Configuraciones** > **Servidores MCP**.
   - Agregar el servidor Sweepy:
     - **Nombre**: `sweepy`
     - **Comando**: `python`
     - **Argumentos**: `["<PATH_TO_SWEEPY>/server.py"]`

2. **Instale la habilidad.** El archivo de la habilidad habilita la función de acceso rápido del menú `/sweepy`.
   - Abra la carpeta de habilidades de su ordenador:
     - **Windows**: Presione <kbd>Win</kbd>+<kbd>R</kbd> y luego introduzca `%USERPROFILE%\.gemini\config\skills`.
     - **macOS**: En el Finder, presione <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> y luego introduzca `~/.gemini/config/skills`.
   - Copia la carpeta `sweepy` directamente desde la carpeta `sweepy/skills/sweepy` al directorio `skills`.
   - Reinicie la aplicación de escritorio Antigravity.

3. **Realiza tu búsqueda.** Escribe `/sweepy` en el chat, o pregunta directamente:
   > Crear un perfil a partir de mi currículo en `C:/path/to/resume.pdf` buscando puestos de asistente legal a distancia, y realizar mi primera búsqueda de empleos.

Para configurar otros clientes como VS Code, consulte la [referencia de integración con MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md).

## Comprobar dónde busca Sweepy empleos

Sweepy no requiere archivos de inicio proporcionados por los empleadores. Un perfil puede especificar directamente los ID de plataformas como Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Workday, Personio o Rippling para agregar listas de empleos seleccionadas. Puedes configurar `sources.seed_lists.enabled: true` para incluir estas listas adicionales. Los perfiles nuevos utilizan JobSpy y otras plataformas nacionales según el país de búsqueda.

Los motores de búsqueda opcionales necesitan ser descargados antes de su uso; OpenRoles también requiere una lista de empresas. La opción “Descargar motores de búsqueda” del asistente de configuración los instala automáticamente.

Si tu perfil está fuera de Estados Unidos, puedes usar 24 bolsas de empleo nacionales, 18 sitios web de Computrabajo y el índice de Adzuna para 19 países. Sweepy dirige cada fuente únicamente a los mercados en los que opera. Puedes activar Computrabajo o los feeds personalizados cuando se ajusten a tu búsqueda.

La página “[Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md)” proporciona información sobre los motores de búsqueda disponibles, los archivos de inicio y las consideraciones de compatibilidad.

Tu perfil está listo. Es hora de [ejecutar tu primera búsqueda](https://pvega62.github.io/software/es/docs/sweepy/first-sweep.md).
