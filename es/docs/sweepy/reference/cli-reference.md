# Referencia de la línea de comandos

> Consulta cada comando y opción de Sweepy, el proceso de limpieza en cinco etapas, la conversión de documentos y las ejecuciones programadas.

Sweepy se instala con una sola comando: `sweepy`. Escribe esta cadena y presiona **Entrar**. Agrega opciones si el comando necesita más configuraciones que las predeterminadas; cada perfil, proceso de limpieza e informe comienza desde aquí.

```powershell title="Terminal"
sweepy
```

Alex ejecuta `--run` cada mañana, y recurre a `--logs` cuando una ejecución parece incorrecta.

:::note
Ejecuta cada comando desde la carpeta `sweepy`. Si cerraste el terminal desde el paso anterior, abrelo de nuevo y ejecuta primero `cd sweepy`.
:::

### Descubrimiento de tableros

Ningún ATS publica un directorio de inquilinos, así que estas marcas amplían las listas de foros a partir de la información disponible: URL de foros archivadas, urlscan.io y todos los inquilinos que ya se hayan confirmado en un análisis anterior.

| Opción | Para qué sirve |
|:-----|:-------------|
| `--discover-boards` | Analiza a los posibles inquilinos y añade a los activos a la lista de candidatos de la plataforma. |
| `--discover-boards --deep` | Incorpora la función «Wayback CDX walk», que recorre las URL archivadas del foro a través de meses de instantáneas. |
| `--limit <n>` | Limita el número de nombres de empresas que se tienen en cuenta en una búsqueda de información. |
| `--platforms <names>` | Limita la ejecución a plataformas concretas, como `--platforms lever,greenhouse`. |
| `--recheck-boards` | Ignora el registro de placas inactivas durante siete días, por lo que una placa que ya se haya registrado como inactiva se vuelve a comprobar en esta ronda. |

### API de búsqueda

| Opción | Para qué sirve |
|:-----|:-------------|
| `--forget-search-key` | Elimina las credenciales de búsqueda del almacén de secretos de tu sistema operativo y, a continuación, se cierra. |

## Referencia de comandos

Ejecuta `sweepy` sin ninguna opción para abrir la interfaz de inicio. Las tablas siguientes agrupan las opciones según la función que desempeñan.

:::tip[Forma del comando]
Ejecuta `pip install -e .` dentro de la carpeta `sweepy`; las páginas siguientes muestran la forma abreviada de este comando. Si tu shell no puede encontrar `sweepy`, abre el terminal o ejecuta `python swee.py` en su lugar.
:::

### Procesos de limpieza y perfiles

| Indicador | Función |
|:-----|:-------------|
| `--run` | Ejecuta una limpieza (sweep) con el último perfil guardado. |
| `--profile <path>` | Ejecuta una limpieza (sweep) a partir de un perfil identificado por YAML. |
| `--setup` | Abre la plataforma de búsqueda para realizar búsquedas y configurar perfiles. |
| `--non-interactive` | Construye o actualiza un perfil basándose en parámetros específicos (flags) en lugar de preguntas al usuario. Utilícelo junto con `--setup`. |

### Sobrescripciones de una sola ejecución

| Indicador | Función |
|:-----|:-------------|
| `--no-dedupe` | Permite agrupar publicaciones duplicadas de diferentes foros en una sola operación de limpieza. |
| `--include-seen` | También muestra los resultados de una limpieza anterior. |
| `--include-dead` | Vuelve a revisar las publicaciones confirmadas como muertas en el último día. |
| `--no-backfill` | Omite la obtención del texto de la publicación para los puestos principales que llegaron sin él. |
| `--reset-history` | Olvida los publicaciones que ya se han reportado para el perfil. |

### Servicios con claves

| Indicador | Función |
|:-----|:-------------|
| `--check-keys` | Muestra qué servicios con claves tienen su variable de entorno definida. |
| `--live` | Con `--check-keys`, solicita a cada servicio listo tres filas reales. |

### Documentos

| Indicador | Función |
|:-----|:-------------|
| `--docx <path>` | Convierte un archivo de tipo DOCX en PDF y luego sale del programa. |
| `--convert <path>` | Convierte un documento compatible en PDF junto al archivo fuente y luego sale del programa. |

### Motores de búsqueda de empleo

| Indicador | Función |
|:-----|:-------------|
| `--list-engines` | Lista cada motor, las tablas que lee y su estado de instalación. |
| `--install-engines [names]` | Descarga cada motor opcional, o solo los motores que especifiques. |
| `--allow-engine-conflicts` | Instala un motor cuyo “pin” (información de configuración) esté en conflicto con uno ya instalado; ignora ese motor. Utiliza esta opción junto con `--install-engines`. |

### Actualizaciones y versiones

| Indicador | Función |
|:-----|:-------------|
| `--update` | Descarga el código más reciente de Sweepy y reinstala las dependencias necesarias. |
| `--check-update` | Informa si existe una versión más nueva de Sweepy. |
| `--version` | Muestra la versión del motor y sus dependencias. |

### Registro de errores

| Indicador | Función |
|:-----|:-------------|
| `--debug` | Activa el registro de errores bajo la opción `logs/`. |
| `--log-dir <dir>` | Cambia la ubicación de la carpeta de registros de errores. |
| `--logs` | Imprime los últimos registros de errores. |
| `-q`, `--quiet` | Muestra solo los encabezados de las etapas y el bloque de cierre. Es lo mismo que `log.console: quiet`. |
| `--verbose-sources` | Muestra una línea por fuente, foro y URL. Es lo mismo que `log.console: verbose`. |

### Valores de configuración

Estas banderas completan un perfil cuando añades `--setup --non-interactive`. Un nuevo perfil necesita `--name`, `--titles` o `--sector`, `--location` y `--resume`. Un `--profile` existente puede proporcionar cualquiera de ellos.

| Indicador | Función |
|:-----|:-------------|
| `--sources <names>` | Habilita estos motores. |
| `--jobspy-sites <sites>` | Configura los tableros de JobSpy, separados por comas. |
| `--hirehunt-sources <sources>` | Configura las fuentes de datos de HireHunt. |
| `--jobdrop-sites <sites>` | Configura las tablas de JobDrop. |
| `--openroles-companies <slugs>` | Establece los nombres de las empresas para OpenRoles. |
| `--timeout <seconds>` | Define el tiempo de espera para cada fuente de datos. |
| `--cache-ttl <seconds>` | Establece la duración de la caché de datos descubiertos. |
| `--no-cache` | Desactiva la caché de descubrimiento de contenidos. |
| `--history-days <days>` | Establece el número de días durante los cuales un contenido publicado no puede aparecer de nuevo. |
| `--no-history` | Notifica la aparición de cada nuevo contenido en cada ejecución del programa. |
| `--job-tracking` / `--no-job-tracking` | Activa o desactiva las columnas de seguimiento de tareas en los archivos CSV. |
| `--name <name>` | Define el nombre del perfil. |
| `--titles <titles>` | Configura los títulos de los documentos objetivo. |
| `--sector <codes>` | Configura los códigos de sector, separados por comas, o `all` para todo el catálogo. |
| `--location <location>` | Determina la ubicación de los documentos objetivo. |
| `--locations <places>` | Conserva más de un lugar, separados por comas. Sobrescribe `--location` para el filtrado. |
| `--zip <code>` | Configura un código postal para una búsqueda por radio. El proceso de pago incluye la tabla de Estados Unidos. Crea otro país con `--postal <CC>` en `tools/fetch_geo_data.py`. |
| `--radius <distance>` | Establece el radio alrededor de `--zip` o `--location`. Millas en EE. UU., kilómetros en otros lugares. |
| `--radius-unit {mi,km}` | Establece la unidad para `--radius`. |
| `--nationwide` / `--no-nationwide` | Ignora el filtro de ubicación y conserva todas las publicaciones. |
| `--resume <path>` | Establece la ruta del archivo de currículo. |
| `--portfolio <value>` | Agrega un portafolio del cual Sweepy puede extraer información; se aceptan URLs, archivos PDF locales, archivos en formato Markdown o texto. Puede repetirse para múltiples fuentes; ante cada fuente adicional, añada el prefijo `TRACK=` para asociarla a un único registro de currículo. |
| `--portfolio-track <track>` | Establece la ruta del currículo (resume) para los valores de `--portfolio` sin el prefijo `TRACK=`. |

Sweepy maneja `--logs`, `--version`, `--update`, `--check-update`, `--check-keys`, `--list-engines` y `--install-engines` primero, luego convierte los documentos. `--setup` sigue, y el barrido se ejecuta por último. Ejecuta un trabajo por comando.

## Ejecute su último perfil utilizando el parámetro `--run`

Guarde un perfil una vez y, a continuación, elimíne todos los demás con una sola comando breve. Sweepy almacena el último perfil que guardó en `profiles/.last_profile` y lo reutiliza posteriormente.

```powershell title="Terminal"
sweepy --run
```

El programa busca los perfiles en el siguiente orden:

1. La ruta especificada en `profiles/.last_profile`.
2. El perfil más reciente se encuentra en `profiles/`.
3. Los parámetros `profiles/custom_profile.yaml`, `profiles/paralegal_nyc.yaml` y `config.sample.yaml`.

Si ninguno de estos existe, Sweepy genera un error y le indica que revise el archivo `--setup`.

## Cree un perfil utilizando el parámetro `--setup`

Un asistente le ayuda a configurar el perfil.

```powershell title="Terminal"
sweepy --setup
```

| Placa de inicio | Permite iniciar la limpieza con el perfil seleccionado. |
|:---------------|:-------------|
| Iniciar limpieza | Ejecuta la acción de limpieza con el perfil elegido; una línea de estado le informa sobre el progreso hasta que se seleccione un perfil. |
| Cargar perfil | Le permite elegir un perfil ya guardado para la próxima limpieza. |
| Caja de herramientas de Sweepy | Accede a las opciones de configuración del programa. |
| Crear perfil | Le formula preguntas sencillas en español y luego guarda el nuevo perfil. |
| Ajustes de limpieza | Permite modificar el peso de las palabras clave, los límites de las tarjetas de crédito, el estilo de los informes, el comportamiento del historial de operaciones y las columnas de seguimiento de tareas en el archivo CSV. |
| Salir de Sweepy | Guarda tus cambios y regresa a la shell. |

**Caja de herramientas de Sweepy** contiene diez entradas:

| Entrada de la caja de herramientas | ¿Para qué sirve? |
|:--------------|:-------------|
| Editar un perfil existente | Carga un perfil desde `profiles/` y te permite modificarlo, incluyendo la opción de activar o desactivar las columnas de seguimiento de tareas. |
| Gestionar motores de trabajo | Activar o desactivar los motores y editar sus configuraciones. |
| Descargar motores de trabajo | Instala los motores optativos después de que lo confirme. |
| Agregar o editar agregadores | Activa/desactiva fuentes de datos y gestiona agregadores personalizados. |
| Activar/desactivar el registro de depuración | Cambia el valor de `debug` del perfil. |
| Mostrar ayuda | Imprime instrucciones para el asistente (wizard). |
| Mostrar registros recientes | Imprime las entradas de registro de depuración más recientes. |
| Convertir un documento a PDF (bonus) | Convierte un archivo de tipo DOCX, DOC, TXT, MD o PDF y lo devuelve al conjunto de herramientas. |
| Actualizar Sweepy | Descarga el código más reciente y reinstala las dependencias. |
| Salir | Cierra el asistente desde la caja de herramientas. |

Puedes reiniciar el asistente en cualquier momento para crear un nuevo perfil o modificar uno ya existente. Los perfiles antiguos no se eliminan. La página [Configurar Sweepy](https://pvega62.github.io/software/es/docs/sweepy/setup.md) explica paso a paso todos los pasos necesarios.

### Convertir un documento a PDF

La Caja de Herramientas de Sweepy realiza la conversión incluso sin un perfil definido. Elige la opción Convertir un documento a PDF y proporciona la ruta del archivo a convertir

**Proceso de conversión**: Sweepy utiliza herramientas como python-docx y reportlab para generar el texto en formato PDF; en caso necesario, recurre a Microsoft Word.

| Entrada | ¿Qué hace Sweepy? |
|:------|:-----------------|
| `.docx` | Reconstruye el texto limpio utilizando python-docx y reportlab; en caso contrario, recurre a Microsoft Word. |
| `.doc` | Se procesa mediante Microsoft Word, que requiere el paquete `docx2pdf`. |
| `.txt`, `.md` | Renderiza el texto con títulos y viñetas. |
| `.pdf` | Pasa el archivo o lo copia a la ruta de salida que especifiques. |

Sweepy emite una advertencia cuando se proporciona una ruta incorrecta y vuelve a mostrar el comando de inicio. Un error de ortografía hace que el usuario regrese al asistente de configuración.

### Ir directamente a un perfil

Añada `--profile` para abrir un perfil y editarlo directamente, sin pasar por el lanzador (launchpad).

```powershell title="Terminal"
sweepy --setup --profile profiles/paralegal_nyc.yaml
```

El asistente inicializa la pantalla de revisión con los valores actuales de ese archivo.

### Construir un perfil sin preguntas ni indicaciones adicionales

Escriba un script para crear un perfil cuando necesite la misma configuración en todas las máquinas; incluya `--setup --non-interactive` y pase cada valor como una opción de configuración (flag).

```powershell title="Terminal"
sweepy --setup --non-interactive `
  --name "Alex Rivera" `
  --titles "Paralegal,Legal Assistant" `
  --location "New York, NY" `
  --resume C:\Users\Alex\sweepy\Alex_Rivera_Resume.pdf `
  --sources jobspy,openroles `
  --openroles-companies figma,stripe,notion `
  --timeout 120 --no-cache
```

Sweepy comprueba cada motor habilitado antes de escribir el archivo. Un valor faltante, como los slugs de empresa de OpenRoles, imprime `Error:` y sale con el código `1`.

Sin `--profile`, Sweepy construye el nombre del archivo a partir de tu nombre y tu primer cargo, por lo que el perfil de Alex se guarda en `profiles/alex_rivera_paralegal.yaml`. En su lugar, añade `--profile <path>` para actualizar un archivo existente.

### Crea un perfil para otro país

Un sector, un país, un radio y una zona horaria son suficientes para una búsqueda fuera de Estados Unidos:

```powershell title="Terminal"
sweepy --setup --non-interactive `
  --name "London Sales" `
  --sector 41 `
  --location "London, UK" `
  --radius 40 --radius-unit km `
  --sources jobspy,ats,keyed_api `
  --profile profiles/london.yaml
```

`--sector` llena la lista de títulos, la puerta de país lee `GB` desde el lugar, y `--radius-unit km` establece los kilómetros. La página [Precauciones de idioma](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) enumera los ajustes que aún necesita un perfil extranjero, y [Sectores](https://pvega62.github.io/software/es/docs/sweepy/reference/sectors.md) explica qué cubre cada código.

## Comprueba tus claves con `--check-keys`

Adzuna, Jooble, USAJobs y Findwork leen sus claves de las variables de entorno. Imprime el estado de cada una:

```powershell title="Terminal"
sweepy --check-keys
```

Agrega `--live` para solicitar a cada servicio listo tres filas reales:

```powershell title="Terminal"
sweepy --check-keys --live
```

`--live` demuestra que la clave funciona contra la API en vivo. Consume una solicitud por cada servicio listo, y un proveedor sin su clave se reporta como omitido en lugar de hacer fallar el comando. [Fuentes y plataformas](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md#keyed-aggregators) enumera las variables.

## Actualizaciones de Sweepy

Actualizar Sweepy a través de la Caja de Herramientas de Sweepy (Sweepy’s Toolbox) realiza la misma operación de actualización.

```powershell title="Terminal"
sweepy --update
```

Sweepy recupera el contenido del repositorio remoto indicado por `origin`, avanza rápidamente hasta la rama actual y ejecuta la acción especificada por `python -m pip install -r requirements.txt`. Se niega a ejecutar si los archivos bajo seguimiento contienen cambios no confirmados, por lo que nunca descarta las modificaciones locales. Es preferible utilizar el modo de solo lectura para verificar si existe alguna actualización.

```powershell title="Terminal"
sweepy --check-update
```

**Actualizar Sweepy** en **La caja de herramientas de Sweepy** ejecuta la misma actualización.

## Sobrescribir los parámetros de ejecución

Lista cada motor, los tableros que lee y su estado de instalación:

```powershell title="Terminal"
sweepy --list-engines
```

Qué sucede durante una búsqueda:

```powershell title="Terminal"
sweepy --install-engines all
```

El conjunto `all` omite JobDrop mientras JobSpy mantiene su pin conflictivo. Instala JobDrop por separado con `--allow-engine-conflicts`:

```powershell title="Terminal"
sweepy --install-engines jobdrop --allow-engine-conflicts
```

Al instalar un motor, este queda desactivado. Agrégalo a `sources.enabled` en un perfil o pasa `--sources` durante una configuración sin interfaz gráfica. El comando sale con código `1` cuando falla una instalación. [Motores opcionales](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md#optional-engines) abarca cada motor.

## Ejecuta una limpieza (sweep) con `--profile`

Mantén un perfil por ciudad o tipo de rol; luego dirige tu selección hacia el que desees con `--profile`. Sweepy se encarga del resto.

```powershell title="Terminal"
sweepy --profile profiles/paralegal_nyc.yaml
```

Reemplace el nombre del archivo por el suyo propio. Utilice `--run` si desea que Sweepy utilice de nuevo el último perfil que guardó.

:::tip
Almacene un perfil por ciudad o tipo de rol. Cambie el nombre del archivo para alternar entre las búsquedas.
:::

## Sobrescribir un resultado de ejecución

`--run` y `--profile` aceptan cinco sobrescrituras. Cada una se aplica a ese comando y deja el perfil sin cambios.

```powershell title="Terminal"
sweepy --run --no-dedupe
sweepy --run --include-seen
sweepy --run --include-dead
sweepy --run --no-backfill
sweepy --run --reset-history
```

- **`--no-dedupe`** conserva la lista de cada tablero cuando dos tableros publican el mismo rol.
- **`--include-seen`** reporta las publicaciones que ya cubrió un barrido anterior. Un barrido solo reporta publicaciones nuevas, y `history.retention_days` establece ese intervalo en cuatro días de forma predeterminada.
- **`--include-dead`** vuelve a verificar las publicaciones confirmadas como muertas en el último día.
- **`--no-backfill`** omite la obtención del texto de la publicación para los roles principales que llegaron sin cuerpo.
- **`--reset-history`** borra el historial almacenado y luego realiza el barrido. Ejecútalo por separado para borrar el historial y salir sin realizar el barrido.

## ¿Qué ocurre durante una limpieza?

Cada ejecución sigue las mismas cinco etapas, en el mismo orden.

| Etapa | ¿Qué ocurre? |
|:------|:-------------|
| 1. Carga del perfil | Lee tu archivo YAML y comprueba la configuración. También resuelve el país y la zona horaria, y luego planifica los títulos de sector. |
| 2. Descubrimiento | Ejecuta los motores habilitados y recopila publicaciones. La puerta de control del país y el filtro de área se aplican a cada resultado. |
| 3. Validación | Elimina enlaces dañados y detecta redirecciones de tipo 404 “blandas”. Los posts que no pasen la verificación permanecen en el proceso de publicación. |
| 4. Análisis de coincidencias de términos | Analiza el PDF de tu currículo o el contenido representado por DOCX en busca de términos comunes entre las diferentes posiciones, y luego genera una sugerencia de texto para cada solicitud de empleo. |
| 5. Generación | Construye los archivos con marca de fecha PDF, CSV y JSON, además de los enlaces de transferencia. Añade `png` a tus formatos de exportación para las imágenes de página. |

La terminal imprime cada etapa como `[1/5]` hasta `[5/5]` mientras trabaja. [Ejecutar tu primer barrido](https://pvega62.github.io/software/es/docs/sweepy/first-sweep.md) muestra la salida completa.

### Qué decide la etapa 2

El descubrimiento realiza cuatro comprobaciones antes de que comience la puntuación:

1. **La puerta de control del país** descarta una publicación que mencione otro país, por lo que un perfil de Nueva York deja de recibir `Toronto, Canada (Remote)`.
2. **El filtro de área** mantiene los lugares que hayas definido, el radio y el estado. Un código postal se expande a partir de su tabla de países; `radius_km` se expande mediante el nomenclátor, que enumera lugares en países sin tabla de códigos postales.
3. **El planificador de zona horaria** sustituye por títulos locales los correspondientes al país del perfil, dentro del presupuesto de `max_locale_queries`.
4. **Los filtros de turno y credenciales** descartan una publicación únicamente cuando el perfil establece los términos, y la vuelven a incluir si el filtro vaciaría el barrido.

El registro imprime una línea por decisión, por lo que una primera ejecución en un nuevo mercado tarda un minuto en leerse.

## Convierte un DOCX en un PDF utilizando un `--docx`

Proporciona `--docx` un archivo Word. Sweepy lo convierte, guarda el PDF y sale.

```powershell title="Terminal"
sweepy --docx path/to/resume.docx
```

Luego Sweepy solicita una ubicación de destino para el PDF.

```text title="Salida de Terminal"
Where should the PDF go? (leave blank to save next to the DOCX):
```

**Convierte cualquier documento utilizando `PDF saved:`**: El proceso se realiza automáticamente sin necesidad de instrucciones adicionales; el PDF resultante se guarda junto al archivo original.

:::note
Sweepy primero reconstruye el PDF a partir del texto indicado en DOCX. Si tu ordenador cuenta con Microsoft Word, Sweepy recurre al texto de `docx2pdf` para obtener una mayor similitud visual entre el resultado final y el documento original.
:::

## Convierte cualquier documento con `--convert` \{#convert-any-document-with---convert\}

`--convert` se ejecuta sin solicitar instrucciones y genera el archivo PDF junto al archivo original. Apúntelo a un archivo de tipo `.docx`, `.doc`, `.txt`, `.md` o `.pdf`.

```powershell title="Terminal"
sweepy --convert path/to/resume.docx
```

```text title="Salida de Terminal"
PDF saved: C:\Users\Alex\sweepy\resume.pdf
```

La salida mantiene el nombre del archivo original y cambia su extensión; por ejemplo, `notes.md` se convierte en `notes.pdf`, siempre dentro de la misma carpeta. Un archivo con la extensión `.pdf` ya existe, por lo que Sweepy informa sobre el cambio de nombre del archivo `This file is already a PDF:` sin modificarlo físicamente.

| Entrada | ¿Qué hace Sweepy? |
|:------|:-----------------|
| `.docx` | Reconstruye el texto limpio utilizando python-docx y reportlab; en caso contrario, recurre a Microsoft Word. |
| `.doc` | Se procesa mediante Microsoft Word, que requiere el paquete `docx2pdf`. |
| `.txt`, `.md` | Renderiza el texto con títulos y viñetas. |
| `.pdf` | Deja el archivo sin modificar y muestra su ruta. |

Si un archivo falta o no es compatible, se muestra el mensaje `Error:` y la ejecución termina con el código de error `1`. Esto hace que la comando sea segura para usar en scripts y tareas programadas.

Una vez que el PDF esté disponible, dirija `resume.path` en su perfil hacia él y ejecute una [Primera búsqueda automatizada](https://pvega62.github.io/software/es/docs/sweepy/first-sweep.md).

## Compruebe su versión con `--version`

Utiliza este comando para confirmar que el motor y sus bibliotecas estén instalados.

```powershell title="Terminal"
sweepy --version
```

```text title="Salida de Terminal"
Sweepy v4.0.0
Python 3.13.5 | pymupdf 1.28.2 | reportlab 5.0.1
Ready to sweep.
```

Si `pymupdf` o `reportlab` indica que se debe leer el contenido de `MISSING`, reinstale sus dependencias. El paso correspondiente se explica en [Instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md).

## Activa el registro de depuración

Los registros de depuración (debug logs) registran lo que hace el motor, paso a paso. Se pueden activar mediante una marca (flag), una configuración de perfil (profile setting) o una variable de entorno (environment variable).

| Método | Dónde se configura | Cuánto dura |
|:-------|:-----------------|:------------------|
| `--debug` | Agregue esta opción a su comando en el terminal. | Solo tendrá efecto durante esa ejecución. |
| `debug: true` | Agregue esta opción a su perfil (YAML). | Seguirá teniendo efecto en cada ejecución hasta que la elimine. |
| `SWEEPY_DEBUG=1` | Establezca esta opción como una variable de entorno. | Seguirá teniendo efecto en cada ejecución hasta que cierre el terminal. |

Agregue esta opción a cualquier proceso de búsqueda.

```powershell title="Terminal"
sweepy --debug --profile profiles/paralegal_nyc.yaml
```

O active permanentemente el registro de datos dentro de su perfil.

```yaml title="profiles/paralegal_nyc.yaml"
# Write a rotating debug log under logs/ on every run.
debug: true
```

O establezca directamente la variable de entorno.

```powershell title="Terminal"
$env:SWEEPY_DEBUG = "1"
sweepy --profile profiles/paralegal_nyc.yaml
```

En macOS o Linux, reemplace `export SWEEPY_DEBUG=1` por el nombre correspondiente del elemento a buscar.

Sweepy guarda los registros (logs) en la carpeta de la aplicación, en la ubicación indicada por `logs/`. Para enviarlos a otro lugar, se utiliza `--log-dir`.

```powershell title="Terminal"
sweepy --debug --log-dir C:\Users\Alex\sweepy-logs --profile profiles/paralegal_nyc.yaml
```

Para leer los registros más recientes sin abrir un archivo, ejecute el comando correspondiente.

```powershell title="Terminal"
sweepy --logs
```

:::note
El comando `--logs` imprime los contenidos de `No debug logs found. Run Sweepy with --debug to enable logging.` hasta que se genere un registro de depuración (debug log).
:::

## Programación de ejecuciones diarias \{#schedule-daily-runs\}

Sweepy genera archivos de informe cuando encuentra nuevas publicaciones; incluye en el nombre del archivo el perfil utilizado, la fecha y la hora. En macOS o Linux, asegúrese de usar el nombre correcto del elemento a buscar.

```powershell title="Terminal"
sweepy --profile profiles/paralegal_nyc.yaml
```

Sweepy escribe archivos de informe cuando una ejecución encuentra nuevas publicaciones. Sweepy incluye el perfil, la fecha y la hora en cada nombre de archivo de informe, como en `paralegal_nyc_2026-10-08-081500.pdf` y `paralegal_nyc_2026-10-08-081500.csv`. Una revisión que se ejecuta mediante MCP añade `mcp` al nombre, como en `paralegal_nyc_mcp_2026-10-08-081500.pdf`, para que puedas distinguir las dos rutas.

La fecha y la hora provienen del reloj de `export.timezone`, que tiene como valor predeterminado `local`. Establece `UTC`, un nombre de IANA como `America/New_York`, o un desfase como `-05:00` para sellar los archivos con otra zona horaria. El sello evita que una ejecución sobrescriba a otra, por lo que `results` contiene un historial completo de tu búsqueda.

Sweeps informa únicamente sobre nuevas publicaciones, y por defecto recuerda cada publicación durante cuatro días. Cuando por la mañana no se encuentran nuevas publicaciones, el programa imprime `No new postings since your last sweep` y no genera archivos de informe. Lo mismo ocurre cuando todos los enlaces descubiertos han expirado.

### Programación en Windows

1. Abra **Task Scheduler** desde el menú Inicio.
2. Elija **Crear Tarea Básica** y denle un nombre como `Sweepy morning sweep`.
3. Seleccione **Daily** y configure la hora de inicio.
4. Escoja **Start a program** como acción.
5. Configure el **Program/script** como el ejecutable Python correspondiente (`(Get-Command python).Source`).
6. Indique la ruta completa del ejecutable (`swee.py`) junto con el perfil (`"C:\Users\Alex\sweepy\swee.py" --profile profiles\paralegal_nyc.yaml`).
7. Establezca **Start in** en su carpeta `sweepy`. El motor encuentra el archivo `profiles` y lo escribe en la carpeta `results`.

### Programación en macOS y Linux

1. Abra su archivo crontab utilizando `crontab -e`.
2. Agregue una línea que ejecute el proceso de búsqueda a las 8:00 AM, según la zona horaria de su sistema.

```bash title="Terminal"
0 8 * * * cd /path/to/sweepy && python3 swee.py --profile profiles/paralegal_nyc.yaml
```

La parte `cd` es importante. El motor lee `profiles` y escribe `results` con respecto a la carpeta desde la que lo ejecutas. Utiliza el `python3` que instaló los paquetes de Sweepy. Pruébalo con `python3 -c "import swee"`.

:::caution
Una ejecución programada comienza sin abrir una ventana de terminal; por lo tanto, las configuraciones de la shell de sesiones anteriores no se aplican. Ejecute el comando manualmente una vez para confirmar que funciona antes de programarlo.
:::
