# Ejecutando tu primera búsqueda automatizada de empleos

> Ejecuta tu primera búsqueda automatizada de empleos y observa cómo Sweepy descubre, verifica y evalúa las posiciones disponibles en tiempo real.

Has creado tu perfil de configuración. En este tutorial, ejecutarás tu primera búsqueda y abrirás los informes que genera Sweepy.

## Ejecuta la búsqueda

1. Abre tu terminal en la carpeta que contiene el clon de tu perfil (`sweepy`). Si cerraste el terminal desde el paso anterior, ábrelo de nuevo y vuelve a la pantalla `sweepy`.

    ```powershell title="Terminal"
    cd sweepy
    ```

2. Ejecuta el programa con tu perfil configurado.

    ```powershell title="Terminal"
    sweepy --profile profiles/paralegal_nyc.yaml
    ```

Sweepy incluye el archivo de configuración (`paralegal_nyc.yaml`) en la carpeta `profiles`; también es posible usar una forma abreviada para iniciar la búsqueda.

```powershell title="Terminal"
sweepy --run
```

`--run` reutiliza el último perfil que guardaste.

:::tip
Si creaste tu perfil utilizando el asistente, Sweepy lo guardó con el nombre `profiles/alex_rivera_paralegal.yaml` (que combina tu nombre y tu primer título profesional); utiliza ese camino de acceso en lugar del perfil predefinido.
:::

## Comprendiendo la salida del terminal

Sweepy muestra mensajes de progreso en tiempo real mientras realiza la búsqueda; no necesitas interactuar con él, solo espera a que finalice.

La salida del terminal que se muestra a continuación corresponde a una búsqueda realizada por Alex; los detalles (números de resultados, nombres de archivos, puntuaciones, etc.) pueden variar con cada ejecución.

```text title="Salida de la terminal"
================================================================================
Sweepy v4.0.0
Profile: Alex Rivera — Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary (New York, NY)
Execution method: cli
================================================================================

[1/5] Loading profile...
  * Profile loaded: profiles/paralegal_nyc.yaml
  * Search titles: Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary
  * Location: New York, NY (including remote)

[2/5] Discovering roles...
  * Cross-board duplicate checking: enabled
  -> Searching Greenhouse............... Found 0 postings
  -> Searching Ashby.................... Found 1 postings
  -> Searching Lever.................... Found 0 postings
  -> Searching Workable................. Found 1 postings
  -> Searching SmartRecruiters.......... Found 0 postings
  -> Searching Workday.................. Found 12 postings
  -> Searching Glassdoor................ Found 30 postings
  -> Searching Indeed................... Found 20 postings
  -> Searching LinkedIn................. Found 66 postings
  -> Searching Built In NYC............. Found 19 postings
  * Total discovered: 137 postings
  Coverage gaps (excluded from the counts above):
    [x] zip_recruiter: bot check, so the board answered nothing
  -> Dropped 8 postings outside the area filter

[3/5] Validating URLs...
  -> Checking all 137 links for active status...
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301949473
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301526719
  ...
  * 137 active postings remain (90 unverified)

[4/5] Scoring against resume...
  -> Parsing resume: Alex_Rivera_Resume.pdf
  -> Extracted 46 keywords: Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research, Litigation Support, relativity, document management...
  -> Scoring 137 roles against keywords...
  * Scored all 137 roles (range: 3% — 92%)

[5/5] Generating reports...
  -> Building PDF: 4 pages (24 roles)
  * PDF saved: results\paralegal_nyc_2026-10-21-010656.pdf
  -> Building CSV: 137 rows, 41 columns
  * Tracking: ready to fill in Excel, Sheets, or Notion
  * CSV saved: results\paralegal_nyc_2026-10-21-010656.csv

================================================================================
Sweep Complete!
  Active roles found: 137
  Top match: Litigation Paralegal at Hoagland Longo Moran Dunst Doukas (92%)
  Reports saved to: results
================================================================================
```

La búsqueda tarda unos minutos, dependiendo de la velocidad de tu conexión a Internet, el estado de la caché y el número de plataformas consultadas.

El registro imprime tres líneas que modifican un resultado:

- **`Country: US`** nombra la ruta elegida por Sweepy. Un país en blanco se interpreta como `undetermined`, y Sweepy solicita a Indeed los Estados Unidos.
- **`Location filter`** imprime el radio, el código postal y el número de lugares cercanos añadidos por el gazetteer.
- **`Coverage gaps`** nombra cada fuente que no respondió nada. Una tabla detrás de una comprobación de bot aparece aquí en lugar de desaparecer en el recuento total.

### Etapas del proceso de búsqueda

| Etapa | ¿Qué ocurre? | ¿Qué debemos observar? |
|:------|:-------------|:------------------|
| **Carga del perfil** | Lee tu archivo de configuración YAML | Confirma que tus títulos y ubicación coinciden con los de tu perfil. |
| **Descubrimiento** | Envía solicitudes de búsqueda a cada sistema de seguimiento de candidatos | Muestra cuántos anuncios brutos devolvió cada plataforma |
| **Validación** | Revisa cada enlace y elimina las publicaciones obsoletas. | Conserva las publicaciones que no se pueden verificar y las marca con `unverified`. |
| **Puntuación** | Extrae términos de tu currículo y les asigna una puntuación | Muestra el número de veces que aparece cada término y el rango de puntuación |
| **Generación** | Crea la estructura de directorios para las tarjetas PDF, realiza la exportación en formato CSV y otros formatos habilitados | Muestra las rutas de los archivos donde el motor guarda los informes generados |

:::note
Sweepy elimina los anuncios que devuelven un error 404 o cuando la conexión falla.
Los límites de uso, los bloqueos por bots, los errores temporales del servidor o los tiempos de espera no afectan la calidad de los resultados.
En esos casos, se devuelve un código de error o no se recibe ninguna respuesta.
Sweepy mantiene el contenido publicado en ejecución y lo marca con `unverified`.
:::

## Localice sus archivos

Una vez que la tarea de búsqueda se haya completado, abra la carpeta `results` en su instalación de Sweepy.

```powershell title="Terminal"
Get-ChildItem results
```

En este directorio encontrará archivos con la fecha y hora del día; los nombres de los archivos indican el tiempo de ejecución de la búsqueda, según la zona horaria configurada por `export.timezone`.

```text title="Salida de la terminal"
    Directory: C:\Users\Alex\sweepy\results

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          10/21/2026 1:06 AM          19065 paralegal_nyc_2026-10-21-010656.pdf
-a---          10/21/2026 1:06 AM         215694 paralegal_nyc_2026-10-21-010656.csv
```

:::tip[Apertura rápida en Windows]
Haga doble clic en el archivo PDF desde el Explorador de Archivos, o ejecute este comando en su terminal para abrirlo inmediatamente.

```powershell title="Terminal"
start results\paralegal_nyc_2026-10-21-010656.pdf
```
:::

## Ejecución diaria de las tareas de búsqueda

Sweepy permite realizar búsquedas diarias; simplemente ejecute el mismo comando cada mañana para detectar nuevas publicaciones.

```powershell title="Terminal"
sweepy --run
```

Cada nueva búsqueda asignará la fecha y hora correspondiente al archivo resultante, de modo que no sobrescriba los resultados anteriores. Si no aparecen nuevos datos, la aplicación mostrará el mensaje `No new postings since your last sweep` y dejará intacta la carpeta `results`. Con el tiempo, la carpeta `results` acumulará un historial completo de sus búsquedas de empleo.

:::tip[Automatizar las búsquedas diarias]
En Windows, puede crear una tarea programada para que Sweppy se ejecute todos los días a las 8:00 de la mañana; en macOS/Linux, utilice herramientas como `cron`. La [referencia de línea de comandos](https://pvega62.github.io/software/es/docs/sweepy/reference/cli-reference.md#schedule-daily-runs) explica ambos métodos.
:::

Ha completado su primera búsqueda automatizada. A continuación, abra el archivo PDF y revise los resultados, así como las indicaciones visuales (los “badges” de color).

**[Abra su informe de resultados](https://pvega62.github.io/software/es/docs/sweepy/understanding-results.md).**
