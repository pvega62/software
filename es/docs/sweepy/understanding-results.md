# Comprendiendo tus resultados

> Aprende a leer los informes en formato PDF, los porcentajes de coincidencia, las insignias de las publicaciones de empleo y los datos exportados en formato CSV.

Has realizado tu primera búsqueda y generado los archivos de informe diarios. Esta página te guía a través de los datos que Sweepy ha encontrado para ti.

[Abra el informe de ejemplo](https://github.com/pvega62/sweepy/blob/main/docs/sample_report.pdf) que corresponde al análisis realizado por el asistente legal de Alex. Muestra seis resultados relacionados con un mismo currículo. Úselo como referencia para seguir los pasos indicados.

## Leer los informes en formato PDF

Abre el archivo PDF en la carpeta indicada. Sweepy genera una estructura con 6 elementos por página, ordenados según el porcentaje de coincidencia de cada oferta

Abra el archivo PDF en su carpeta `results`. Sweepy genera una estructura de directorios con 6 tarjetas por página. El motor ordena los contenidos según el porcentaje de coincidencia más alto hasta el más bajo.

Puntuación de coincidencia: El sistema analiza la descripción del empleo y la compara con el texto de tu currículo. La coincidencia de requisitos representa el 60% de la puntuación, mientras que la coincidencia de palabras clave representa el 40% restante:

```powershell title="Tarjeta de trabajo de ejemplo"
┌────────────────────────────────────────────────────────────────────────┐
│  Rank: #1                                                              │
│  Match: 92% MATCH                                                      │
│  [SUBMIT: Alex_Rivera_Resume]                                          │
│  [STANDARD / QUICK APPLY]                                              │
│                                                                        │
│  Role: Entry-Level Legal Assistant - NY 2027                           │
│  Company: Milbank LLP                                                  │
│  Location: New York City Metropolitan Area                             │
│                                                                        │
│  Overview: Milbank hires entry-level legal assistants into a           │
│  single practice area, handling case files, document                   │
│  productions, docket monitoring, filings, and cite-checking.           │
│  Key Requirements: A four-year college degree required by the          │
│  time employment commences, plus Microsoft Office and Adobe            │
│  Acrobat proficiency.                                                  │
│  Application Tip: The only stated bar is a four-year degree by         │
│  the start date, and Alex earns one in May 2026.                       │
│                                                                        │
│  Comp & Benefits: $63K - $65K  |  Not disclosed                        │
│  Application Format: Standard Application                              │
│  Apply: [Apply on Linkedin Job Board]                                  │
└────────────────────────────────────────────────────────────────────────┘
```

[![Encabezado de informe para el barrido de asistente jurídico adjunto de Alex, seguido de la primera tarjeta de asistente legal con un 92 % de coincidencia](./sample_report_header.png)](./sample_report_header.png "Abrir la imagen en resolución completa")

### Otros detalles: El archivo contiene el texto completo de cada currículo, y el sistema lo analiza según sus propias reglas. La puntuación indica el nivel de compatibilidad entre tu perfil y las ofertas
Distintivos de aplicación: El icono indicado en la barra lateral indica a qué categoría de empleo corresponde cada resultado.

- **Compensación y beneficios**: La información sobre compensación se muestra de forma estructurada; Sweepy utiliza datos proporcionados por fuentes externas.
- **Otras notas**: Los detalles laborales también se incluyen en el informe.

Un puntaje del **75%** indica que el puesto y tu currículo abarcan la mayoría de los mismos criterios de evaluación (con pesos específicos). Un término considerado “requerido” tiene el doble de importancia que uno no etiquetado, mientras que un término “preferido” tiene la mitad de esa importancia.

La tarjeta imprime “`75% KEYWORD OVERLAP`” al lado de la puntuación cuando se obtiene una victoria por abrumadora diferencia. La etiqueta muestra la puntuación combinada, no la participación del 40%. Un modelo conectado a través del Protocolo de Contexto de Modelo puede establecer su propio porcentaje, y en ese caso las tarjetas mostrarán “`75% MATCH`”. La tarjeta de ejemplo muestra la etiqueta de un agente. La [guía de puntuación](https://pvega62.github.io/software/es/docs/sweepy/guides/scoring-and-limits.md) explica la fórmula completa.

`get_jobs` devuelve el texto analizado de cada sección (track) del currículo que se encuentra en `resume_documents`. El modelo lee ese archivo en lugar de tu lista de palabras clave y luego lo evalúa de la misma manera en que lo haría un sistema de seguimiento de candidatos. Un término que se encuentre dentro de una tabla, encabezado, imagen o barra lateral tiene menos importancia que el mismo término en una sección estándar.

:::tip
Interpreta la puntuación como una señal de clasificación: un número alto indica un mayor vocabulario compartido entre las personas involucradas. Consulta la información de la tarjeta (“Application Tip”) y luego juzga tú mismo el nivel de experiencia, el alcance del trabajo y la dirección profesional de cada persona. Compara las puntuaciones dentro del mismo informe, porque el valor `keywords_weight` cambia la escala de comparación entre los perfiles.
:::

### La insignia de envío
La insignia `[SUBMIT: <resume track>]` indica la ruta del currículo a través de la cual Sweepy ha dirigido el trabajo. Cuando tu perfil define un término específico (`resume.tracks`), el sistema envía cada publicación a la ruta que comparte más términos con ese término. La insignia se muestra en el color correspondiente a esa ruta. Un perfil que contiene solo un currículo utiliza el nombre del archivo del currículo como nombre de la ruta.

### Compensación y beneficios
Compensation imprime un rango formateado cuando Sweepy encuentra datos salariales. Los metadatos de Greenhouse, los rangos salariales de Lever y los niveles de compensación de Ashby proporcionan campos estructurados. La junta de la Ciudad de Nueva York, Built In NYC, enumera los salarios en cada publicación, y Sweepy los lee. Workable no envía datos salariales, por lo que Sweepy extrae la primera cifra fiable del texto de la publicación.

Las tarjetas (cards) utilizan la unidad de medida indicada en el texto original. Los roles que se actualizan cada hora se representan con `$45 - $55 / hour`, los que se actualizan mensualmente con `$8K - $10K / month` y los que se actualizan anualmente con `$85K - $110K`. Sweepy omite los números relacionados con bonificaciones, participaciones en capital, rondas de financiación o estipendios. Establezca `search.salary_from_description: false` en su perfil para que solo se muestren los campos estructurados.

[![Tarjetas dos a cuatro con puntuaciones de coincidencia, una tasa por hora, un rango salarial y una tarjeta donde Sweepy no encontró datos salariales](./sample_report_cards.png)](./sample_report_cards.png "Abrir la imagen en resolución completa")

El filtro `search.min_salary` compara los salarios anuales. Sweepy convierte una tarifa horaria en una tarifa mensual. A continuación, elimina cualquier puesto cuyo salario anual máximo sea inferior a `search.min_salary`.

Las tarjetas cuyo precio está en otra moneda también muestran la cantidad en la tuya, junto con la fecha del tipo de cambio:

```text title="Converted pay on a card"
Comp & Benefits: CA$95,000 - CA$110,000 / year  ≈ 70K - 81K USD / year @ 2026-12-08  |  Not disclosed
```

`report.currency_conversion` lo controla. El valor predeterminado del destino es la moneda del país de tu perfil, y un perfil que escribe `target: "USD"` lo fija. La cifra convertida aparece en los archivos CSV y JSON como `converted_currency`, `converted_min_amount`, `converted_max_amount`, `fx_rate`, `fx_as_of`, y `converted_comp`. Los tipos de interés proceden de la fuente de referencia del Banco Central Europeo a través de `api.frankfurter.app`, que no necesita clave, y `data/fx/rates.json` Es una instantánea fija, así que el barrido sin conexión sigue mostrándose. Un par sin cotización mantiene su cifra original en lugar de mostrar una inventada.

Los beneficios siempre se indican con `Not disclosed`, sin hacer referencia a ningún modelo en particular. Un modelo conectado a través de MCP escribe ambas líneas mediante `submit_judgments`, y puede proporcionar información sobre los pagos que el consejo directivo nunca ha hecho pública.

### Consejos para la solicitud y el “playbook”
Una tarjeta con consejos y una tabla de estrategias tienen objetivos diferentes: cada tarjeta muestra sus propios consejos, y el informe se cierra con una tabla de estrategias.

El texto “Consejo para la solicitud” se imprime en todas las tarjetas. El sistema selecciona los tres términos comunes entre el anuncio y tu currículo y los enumera en una frase; si no hay coincidencias, se muestra una instrucción genérica.

```text title="Líneas de consejo de aplicación"
Highlight your Litigation Support, document management, court filings experience in your application.
Tailor your cover letter to the core responsibilities listed in the role.
```

Un modelo puede reemplazar el contenido del campo `submit_judgments` por el del campo `alignment`.

El texto “Playbook” aparece una vez en el informe, después de la última tarjeta de la página final. El título es “`APPLICATION STRATEGY // DUAL RESUME ROUTING & WORKFLOW PLAYBOOK`”. La tabla agrupa los roles relacionados con cada tipo de solicitud y indica cuántos roles cubre cada currículo.

[![La tarjeta final y el libro de jugadas de estrategia de postulación, que enumera seis roles por trayectoria de currículum](./sample_report_playbook.png)](./sample_report_playbook.png "Abrir la imagen en resolución completa")

A través de MCP, un asistente puede reemplazar esa tabla por su propia nota estratégica. Pasa el texto a `render_report` en prosa sencilla, y se imprime casi exactamente como lo escribiste. Los signos de ampersand y los corchetes angulares se mantienen sin cambios; las nuevas líneas se convierten en saltos de línea, y `**bold**` añade énfasis al texto. Sweepy guarda la nota junto con la sesión actual; una posterior renderización la mantiene intacta.

Cada ficha lleva directamente a la propia oferta de empleo. Un lector nativo te da el enlace a la página de empleo de la empresa, mientras que un agregador te da el enlace al portal de empleo de origen. Al seleccionar `[Apply on <platform> Job Board]` abre esa página en tu navegador. Sweepy lee las ofertas de empleo de forma nativa desde diez plataformas de empleo, entre las que se incluyen Greenhouse, Lever, Ashby, Workable, SmartRecruiters y Workday. Las 24 bolsas de empleo nacionales y los 18 sitios de Computrabajo proporcionan sus propios enlaces. Si hay una oferta que Sweepy no ha podido leer, aparece en el bloque de transferencia como un enlace de búsqueda ya rellenado para ese canal.

## Insignias de las publicaciones de empleo y rutas del currículo

Sweepy analiza cada anuncio en busca de indicadores de respuestas extensas y asigna una insignia a cada tarjeta, según el nivel de complejidad de la solicitud.

- Utiliza estas insignias para planificar tus acciones: envía de 5 a 10 solicitudes de tipo “Slate” durante un descanso de 15 minutos, y reserva las solicitudes de tipo “Amber” para momentos en los que tengas tiempo dedicado a redactar respuestas personalizadas.
- Exportación en formato CSV

:::tip[Estrategia de gestión del tiempo]
Junto con el archivo PDF, el sistema genera un archivo CSV que contiene datos tabulares en formato separado por comas.
:::

## El archivo PDF es ideal para la lectura y el seguimiento de los procesos; el CSV facilita el análisis de los datos en herramientas como Excel

Además del PDF, el motor genera un archivo CSV complementario. CSV son las siglas de «Comma Separated Values» (valores separados por comas), y el archivo contiene datos tabulares sin procesar.

El PDF sirve para la lectura y los enlaces de apertura. El CSV admite el seguimiento de pipelines. Cada fila contiene 48 columnas. Los campos de las tarjetas, un extracto de la publicación y las ocho columnas de seguimiento conforman el conjunto. `export.description_chars` establece la longitud del extracto en 1.000 caracteres de forma predeterminada y corta en un límite de oración. Establecelo en `0` para todo el cuerpo. El extracto se ajusta al límite de 2.000 caracteres de una celda de Notion y se lee con claridad en Excel. Las columnas `badge`, `match_score`, `min_amount`, `max_amount`, `currency`, `key_matches`, `missing_skills` y `playbook` repiten los valores que el PDF muestra como insignias, porcentajes, rangos salariales y consejos de postulación.

### Cobertura por formato

El barrido clasifica los roles una vez y escribe esa lista en todos los archivos. Un rol mantiene el mismo rango, puntuación, título, empleador y enlace en el PDF, el PNG, el CSV y el JSON. El recuento difiere, porque un PDF con 400 tarjetas es ilegible.

El asistente, la línea de comandos y la herramienta MCP `run_sweep` invocan el mismo pipeline, por lo que los tres escriben los mismos archivos.

- **El CSV y el JSON enumeran todos los roles.** Las filas permanecen en orden de rango, del 1 al N.
- **El PDF y el PNG imprimen los 24 primeros.** Tanto `report.max_cards` (24) como `report.max_postings` (300) limitan el número de páginas, y se aplica el valor positivo menor. Establece cualquiera de ellos en `0` para eliminar ese límite.
- **Un PDF con límite indica ello en la primera página.** Dice: "Este PDF imprime los 24 primeros de 300 roles. Los archivos CSV y JSON enumeran los 300 en total." La línea de cobertura menciona `24 of 300 Live Links` en la misma oración.
- **Una barrida vacía sigue escribiendo cada archivo solicitado.** El PDF indica que no hubo coincidencia de rol, el CSV conserva su fila de encabezados, y el JSON mantiene `[]`. Una barrida que no encuentra nada nuevo porque ya viste los roles se comporta de la misma manera.

### El archivo CSV incluye ocho columnas de seguimiento; dupla-clicka en el archivo para abrirlo en Excel o subíralo a Google Sheets
El archivo CSV termina con ocho columnas de seguimiento: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` y `notes`. Rellénelas a medida que avanza el proceso. Haga doble clic en el archivo `.csv` para abrirlo en Excel, o súbalo a Google Sheets.

Sweepy lee los datos exportados previamente para el mismo perfil y copia tus entradas en el archivo más reciente. Un rol que marcaste como **Aplicado** el lunes seguirá mostrándose como **Aplicado** el viernes. Los filtros de búsqueda funcionan basándose en el enlace del puesto, por lo que un enlace reemplazado seguirá aplicando los mismos criterios de búsqueda (título del rol, empresa y ubicación). Puedes desactivar estas columnas utilizando `export.tracking: false` en el perfil o desde las **Configuraciones de Sweepy**.

### Lectura de salarios y fechas

- **`currency` nombra la etiqueta almacenada por Sweepy, no la moneda impresa en el tablero.** El analizador lee `$`, `€` y `£`, además de USD, EUR, GBP, CAD y AUD. Cualquier otra moneda recurre a `USD`, por lo que una tarjeta en dirham o naira podría mostrar `USD`.
- **Un punto usado como separador de miles deja un espacio en blanco.** `45.000 €` se interpreta como `45.0`, por lo que el rango se reduce y `min_amount` permanece en blanco. Las publicaciones en alemán, neerlandés, italiano y portugués registran los salarios de esa forma.
- **El reloj del nombre de archivo sigue a `export.timezone`.** `local` utiliza la máquina, `UTC` fija el Tiempo Universal Coordinado, y un nombre IANA como `Europe/London` o un desfase como `+01:00` marca los archivos con otra zona horaria.

[Precauciones de configuración regional](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) abarca toda la ruta fuera de los Estados Unidos.

### El app Notion agrega los datos del archivo CSV a una base de datos; no actualiza las filas existentes
Para importar el archivo CSV a Notion:

Para importar el archivo CSV a una base de datos de Notion:
1. Abra su espacio de trabajo en Notion.
2. Cree una página y seleccione **Tabla** o **Tablero** en la opción **Comenzar a usar**.
3. Abra el menú `...` en la base de datos de página completa, seleccione **Fusionar con CSV** y luego elija el archivo que generó.
4. Asigne cada columna del archivo CSV a una propiedad de Notion. Notion crea una propiedad para cada encabezado; los encabezados que coincidan con propiedades existentes se usarán en su lugar.

Notion no puede crear relaciones, resúmenes ni fórmulas a partir de un archivo CSV.

## Su búsqueda diaria…

Instaló Sweepy y configuró su perfil de búsqueda. También leyó sus primeros informes de resultados.

Ahora cuenta con todo lo necesario para automatizar su búsqueda de empleo: ejecute la búsqueda todas las mañanas y luego envíe solicitudes a los resultados más relevantes.

_Buena suerte._
