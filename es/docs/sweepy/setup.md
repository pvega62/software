# Configuración de Sweepy

> Configure su perfil de búsqueda utilizando un archivo de configuración (YAML) o el asistente de configuración interactivo.

¡Ha instalado Sweepy! Ahora necesita un perfil. Esta guía le ayudará a crear ese perfil y a iniciar su primera búsqueda.

Un perfil de configuración define la ubicación objetivo, los títulos de empleo que se buscarán y el currículo con el que se evaluarán esas posiciones.

Un perfil es un pequeño archivo de texto en formato YAML; organiza los datos mediante indentaciones, puntos y saltos de línea. No necesita escribir código: si puede leer una lista de la compra, puede entender cómo usar este archivo.

## Opción A: Ejecuta el asistente de configuración interactivo

El asistente de configuración crea un perfil operativo a partir de respuestas sencillas. Abre la pantalla de inicio de búsqueda antes del cuestionario y genera el archivo de configuración por ti.

El asistente muestra información sobre el perfil cargado; si aún no hay datos cargados, se mostrará un mensaje indicándolo.

```powershell title="Terminal"
sweepy --setup
```

El asistente muestra su banner y, a continuación, la pantalla de inicio (launchpad). La línea de estado que se encuentra debajo de las opciones muestra el perfil cargado; en este caso, aparece “`Current profile: Alex Rivera  /  4 titles  /  Ready`”. Dado que aún no se ha cargado ningún perfil, se muestra “`Current profile: none loaded  /  build one to start`”.

La pantalla de inicio muestra seis iconos. **Start Sweep** ejecuta el perfil cargado. **Load Profile** abre una búsqueda guardada. **Build Profile** inicia una nueva búsqueda y te hace preguntas en lenguaje sencillo. **Sweep Settings** controla la clasificación, las tarjetas y el historial. **Sweepy's Toolbox** incluye la edición de perfiles, la gestión del motor, la gestión del agregador, el botón de depuración, la ayuda, los registros recientes, la conversión de documentos y las actualizaciones. **Exit Sweepy** guarda tus cambios y cierra el asistente.

La [referencia de comandos](https://pvega62.github.io/software/es/docs/sweepy/reference/cli-reference.md) enumera las opciones («flags») disponibles para cada comando.

Aquí está la salida del terminal de la primera sesión del asistente de Alex, la cual utiliza la ruta **Build Profile**:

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
```powershell title="Profile questions"
Selected: 04  BUILD PROFILE

What is your name? Alex Rivera
What job titles are you looking for?
  (Separate multiple titles with a comma)
  > Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary

Where do you want to work? (City, State): New York, NY

Do you want to see remote-only roles? (yes/no): no

Do you want to include hybrid roles? (yes/no): yes

What is the path to your resume PDF?
  Hint: In File Explorer, select the file and press Ctrl+Shift+C (Windows 11); on older Windows, Shift+right-click and pick Copy as path.
  > Alex_Rivera_Resume.pdf

What is your minimum target salary? (Leave blank to skip): 65000

Which boards do you want to search? Pick from any engine; downloaded engines are labeled.
  ── jobspy · built in ──
  [ ] LinkedIn  [jobspy · built in]
  [ ] Indeed  [jobspy · built in]
  [ ] Glassdoor  [jobspy · built in]
  [ ] ZipRecruiter  [jobspy · built in]
  ── ats · built in ──
  [x] Greenhouse  [ats · built in]
  [x] Ashby  [ats · built in]
  [x] Lever  [ats · built in]
  [x] Workable  [ats · built in]
  [x] Built In NYC  [ats · built in]
  ── hirehunt · needs download ──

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

:::tip
Puede ejecutar de nuevo `sweepy --setup` en cualquier momento para crear un nuevo perfil o editar uno existente. El asistente de configuración guarda los cambios en el archivo que se genera y no afecta a los demás perfiles.

Para omitir el proceso de inicio y editar directamente un perfil guardado, utilice la marca `--profile`:

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

:::

## Opción B: Edite el archivo de configuración manualmente

Para introducir tus ajustes directamente, copia la plantilla de ejemplo y ábrela en un editor de texto sin formato, como el Bloc de notas o VS Code. Evita los procesadores de texto, ya que sustituyen las comillas rectas por comillas curvas y hacen que el YAML deje de funcionar.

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

### El perfil de Alex

El asistente de configuración escribe este archivo en la ubicación indicada por `profiles/alex_rivera_paralegal.yaml`. Las líneas que comienzan con `#` son comentarios; explican cada opción de configuración y Sweepy las ignora. Sweepy asigna un valor predeterminado para cualquier sección o opción que se omita.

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

# ─── Platform Settings ────────────────────────────
# Set each platform to true or false to enable or disable it.
platforms:
  greenhouse: true
  ashby: true
  lever: true
  workable: true
  aggregators: false   # Free feeds like Remotive, Adzuna

  # Optional: custom ATS endpoints or company career domains
  custom:
    - name: "SmartRecruiters"
      domain: "smartrecruiters.com"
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
**En Windows:** utilice dobles barras invertidas (`\\`) o barras normales (`/`) en las rutas indicadas en YAML. Una sola barra invertida (`\`) rompe el formato correcto de la ruta.

✅ Correcto: `"C:\\Users\\Alex\\Documents\\resume.pdf"` o `"C:/Users/Alex/Documents/resume.pdf"`

❌ Incorrecto: `"C:\Users\Alex\Documents\resume.pdf"`
:::

## Uso de perfiles predefinidos

Sweepy incluye preconfiguraciones de perfiles listas para usar en la carpeta `profiles/`. Estas cuatro cubren búsquedas comunes:

| Archivo | Trayectoria profesional | Títulos buscados |
|:-----|:------------|:----------------|
| `paralegal_nyc.yaml` | Área legal | Asistente legal, Especialista en apoyo a litigios, Secretario legal |
| `frontend_developer.yaml` | Ingeniería de software | Desarrollador front end, Desarrollador React, Ingeniero de interfaz de usuario |
| `tech_writer.yaml` | Redacción técnica | Redactor técnico, Redactor de experiencia de usuario, Diseñador de contenido |
| `template_custom.yaml` | Cualquier carrera | Ejemplos de títulos profesionales; cada opción incluye una nota explicativa. |

Para usar un preajuste, introduce el nombre del archivo cuando ejecutes un barrido:

```powershell title="Terminal"
sweepy --profile profiles/frontend_developer.yaml
```

:::tip
Puedes crear tantos perfiles como quieras. Almacena uno diferente para cada variación de título de trabajo o ciudad a la que te diriges. Cambia entre ellos al instante utilizando el indicador `--profile`.
:::

## Opción C: Automatizar con la aplicación de escritorio Antigravity

Google Antigravity es una aplicación de escritorio gratuita para agentes de IA. Se conecta a Sweepy mediante el Protocolo de Contexto de Modelo (MCP). Esta configuración te permite buscar tareas en el chat sin tener que abrir un terminal.

### ¿Por qué utilizar Sweepy a través de MCP?

* **Uso de la cuota de Google:** Los resultados se obtienen con la cuota de su cuenta de Google, evitando así costos adicionales por suscripciones a API de terceros.
* **Búsquedas desde el chat:** Describa los puestos de trabajo deseados y Antigravity generará el perfil y el informe final en formato PDF.
* **Realiza búsquedas desde el chat.** Describe los puestos que buscas en un mensaje coloquial y Antigravity se encarga de crear el perfil y el informe final en PDF.

### Comparación de métodos

| Funcionalidad | Opción A | Opción B (manual YAML) | Opción C (Antigravity MCP) |
| :--- | :--- | :--- | :--- |
| **Interfaz** | Terminal CLI (Línea de comandos) | Editor de texto | Panel de chat de interfaz gráfica de escritorio |
| **Configuración del perfil** | Cuestionario guiado | Edición manual de archivos | Comando “prompt” o `/sweepy` |
| **Método de puntuación** | Superposición de palabras clave | Superposición de palabras clave | Coincidencia en la calificación semántica |
| **Costo del LLM externo** | Ninguno | Ninguno | Ninguno (usa la cuota de tu cuenta de Google) |
| **Requisitos previos** | Entorno de ejecución de Python | Entorno de ejecución de Python | Entorno de ejecución de Python + Interfaz gráfica Antigravity |

### Configuración rápida

Para configurar Sweepy en Antigravity se necesitan dos componentes: el servidor MCP para las herramientas de búsqueda y la función de atajo `/sweepy`.

:::note[Descarga de Antigravity]
Descarga la última versión desde la [página oficial de Antigravity](https://antigravity.google).
:::

#### Método 1: preguntar al agente

> > “Configúrame Sweepy: registra su servidor MCP local que está ejecutando `python <PATH_TO_SWEEPY>/server.py` e instala la habilidad desde `<PATH_TO_SWEEPY>/skills/sweepy`.”

Antigravity genera el archivo de configuración y agrega los archivos relacionados con las habilidades a su sistema.

#### Método 2: Configuración manual

Siga estos pasos para configurar la aplicación por su cuenta:

1. **Añada el servidor MCP**:
   - En la aplicación Antigravity Desktop, abra **Configuraciones** > **Servidores MCP**.
   - Instale la función correspondiente: El archivo de configuración habilitará el atajo de menú para utilizarla.
     - **Nombre**: `sweepy`
     - **Comando**: `python`
     - **Ejecute la búsqueda**: Escriba `["<PATH_TO_SWEEPY>/server.py"]` en el chat o solicite directamente:

2. **Instale la habilidad.** El archivo de la habilidad habilita la función de acceso rápido del menú `/sweepy`.
   - Abre la carpeta «Habilidades» de tu ordenador:
     - **Windows**. Pulsa <kbd>Win</kbd>+<kbd>R</kbd> y, a continuación, escribe `%USERPROFILE%\.gemini\config\skills`.
     - **macOS**: En el Finder, presione <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> y luego introduzca `~/.gemini/config/skills`.
   - Copie la carpeta `sweepy` directamente desde la carpeta `sweepy/skills/sweepy` al directorio `skills`.
   - Reinicie la aplicación de escritorio Antigravity.

3. **Realiza tu búsqueda.** Escribe `/sweepy` en el chat, o pregunta directamente:
   > Crear un perfil a partir de mi currículo en `C:/path/to/resume.pdf` buscando puestos de “Redactor Técnico Remoto”, y ejecutar mi primera búsqueda (sweep).

Para configurar otros clientes como VS Code, consulte la [referencia de integración de MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md).

## Comprobar dónde busca empleos Sweepy

Por defecto, se realizan consultas en cuatro sistemas de seguimiento de candidatos públicos: Greenhouse, Ashby, Lever y Workable. También se consulta en Built In NYC, una plataforma de empleos de Nueva York. El agregador recopila datos de LinkedIn, Indeed y Glassdoor; además, ZipRecruiter se integra a través de `python-jobspy` si tu perfil lo permite.

Los motores opcionales añaden bolsas de empleo. Las opciones son HireHunt, OpenRoles, JobDrop y Apify. OpenRoles necesita una lista de empresas antes de funcionar. Apify necesita un `APIFY_TOKEN`. JobDrop entra en conflicto con la fijación de dependencias de JobSpy. La opción **Descargar motores de empleo** del asistente de configuración los instala.

La página de [fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md) trata sobre motores opcionales, archivos de inicio (seed files), entradas para plataformas personalizadas y advertencias relativas a la compatibilidad.

Tu perfil está listo. Es hora de [ejecutar tu primera limpieza](https://pvega62.github.io/software/es/docs/sweepy/first-sweep.md).

Abre la app de escritorio Antigravity, inicia un chat y envía este mensaje:
