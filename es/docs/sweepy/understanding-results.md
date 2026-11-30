# Comprendiendo tus resultados

> Aprende a leer los informes en formato PDF, los porcentajes de coincidencia y los datos exportados en formato CSV.

Has realizado tu primera búsqueda y generado los archivos de informe diarios. Esta página te guía a través de los datos que Sweepy ha encontrado para ti.

[Abra el informe de ejemplo](https://github.com/pvega62/sweepy/blob/main/docs/sample_report.pdf) que corresponde al análisis realizado por el asistente legal de Alex. Muestra seis resultados relacionados con un mismo currículo. Úselo como referencia para seguir los pasos indicados.

## Leer los informes en PDF

Leer los informes en formato PDF: Abre el archivo PDF en la carpeta indicada. Sweepy genera una estructura con 6 elementos por página, ordenados según el porcentaje de coincidencia de cada oferta

Abra el archivo PDF en su carpeta `results`. Sweepy genera una estructura de directorios con 6 tarjetas por página. El motor ordena los contenidos según el porcentaje de coincidencia más alto hasta el más bajo.

Cada tarjeta representa una oferta de trabajo activa. En este ejemplo se muestra una tarjeta de la selección de puestos de asistente jurídico de Alex:

```powershell title="Sample job card"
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

[¡Encabezado del informe sobre la revisión legal realizada por Alex, seguido de la primera tarjeta del asistente legal con un nivel de coincidencia del 92%!](./sample_report_header.png)](./sample_report_header.png "Abra la imagen en resolución completa")

Otros detalles: El archivo contiene el texto completo de cada currículo, y el sistema lo analiza según sus propias reglas. La puntuación indica el nivel de compatibilidad entre tu perfil y las ofertas

- **Compensación y beneficios**: La información sobre compensación se muestra de forma estructurada; Sweepy utiliza datos proporcionados por fuentes externas.
- **Otras notas**: Los detalles laborales también se incluyen en el informe.

Un puntaje del **75%** indica que el puesto y tu currículo abarcan la mayoría de los mismos criterios de evaluación (con pesos específicos). Un término considerado “requerido” tiene el doble de importancia que uno no etiquetado, mientras que un término “preferido” tiene la mitad de esa importancia.

La tarjeta imprime “`75% KEYWORD OVERLAP`” al lado de la puntuación cuando se obtiene una victoria por abrumadora diferencia. La etiqueta muestra la puntuación combinada, no la participación del 40%. Un modelo conectado a través del Protocolo de Contexto de Modelo puede establecer su propio porcentaje, y en ese caso las tarjetas mostrarán “`75% MATCH`”. La tarjeta de ejemplo muestra la etiqueta de un agente. La [guía de puntuación](https://pvega62.github.io/software/es/docs/sweepy/guides/scoring-and-limits.md) explica la fórmula completa.

`get_jobs` devuelve el texto analizado de cada sección (track) del currículo que se encuentra en `resume_documents`. El modelo lee ese archivo en lugar de tu lista de palabras clave y luego lo evalúa de la misma manera en que lo haría un sistema de seguimiento de candidatos. Un término que se encuentre dentro de una tabla, encabezado, imagen o barra lateral tiene menos importancia que el mismo término en una sección estándar.

### Puntuación porcentual del partido
:::tip
Interpreta la puntuación como una señal de clasificación: un número alto indica un mayor vocabulario compartido entre las personas involucradas. Consulta la información proporcionada en la tarjeta (“Application Tip”) y luego juzga tú mismo el nivel de experiencia, el alcance del trabajo y la dirección profesional de cada persona. Compare las puntuaciones dentro del mismo informe, ya que el valor `keywords_weight` modifica la escala de comparación entre los perfiles.
:::

### La insignia de envío
La insignia `[SUBMIT: <resume track>]` indica la ruta del currículo a través de la cual Sweepy ha dirigido el trabajo. Cuando tu perfil define un término específico (`resume.tracks`), el sistema envía cada publicación a la ruta que comparte más términos con ese término. La insignia se muestra en el color correspondiente a esa ruta. Un perfil que contiene solo un currículo utiliza el nombre del archivo del currículo como nombre de la ruta.

### Compensación y beneficios
Cuando Sweepy encuentra datos sobre salarios, “Compensation” imprime un rango de valores formateado. Los metadatos de “Greenhouse”, los rangos salariales de “Lever” y las categorías de compensación de “Ashby” proporcionan campos estructurados. El consejo de administración de Nueva York (New York City Board) indica los salarios en cada publicación, y “Sweepy” los lee. “Workable” no envía datos salariales; por lo tanto, “Sweepy” extrae la primera cifra fiable del texto de la publicación.

Las tarjetas (cards) utilizan la unidad de medida indicada en el texto original. Los roles que se actualizan cada hora se representan con `$45 - $55 / hour`, los que se actualizan mensualmente con `$8K - $10K / month` y los que se actualizan anualmente con `$85K - $110K`. Sweepy omite los números relacionados con bonificaciones, participaciones en capital, rondas de financiación o estipendios. Establezca `search.salary_from_description: false` en su perfil para que solo se muestren los campos estructurados.

[¡Tarjetas dos a cuatro con los resultados de los partidos, una tarifa horaria, un rango salarial, y una tarjeta en la que Sweepy no encontró datos sobre el salario!](./sample_report_cards.png)](./sample_report_cards.png "Abra la imagen en resolución completa")

El filtro `search.min_salary` compara los salarios anuales. Sweepy convierte una tarifa horaria en una tarifa mensual. A continuación, elimina cualquier puesto cuyo salario anual máximo sea inferior a `search.min_salary`.

Los beneficios siempre se indican con `Not disclosed`, sin hacer referencia a ningún modelo en particular. Un modelo conectado a través de MCP escribe ambas líneas mediante `submit_judgments`, y puede proporcionar información sobre los pagos que el consejo directivo nunca ha hecho pública.

### Consejos para la solicitud y el “playbook”
Una tarjeta con consejos y una tabla de estrategias tienen objetivos diferentes: cada tarjeta muestra sus propios consejos, y el informe se cierra con una tabla de estrategias.

**Consejo para la solicitud** aparece impreso en todas las tarjetas. El evaluador elige los tres términos principales que coinciden entre la oferta de empleo y tu currículum, y luego los menciona en una sola frase. Cuando no hay términos que coincidan, el consejo se convierte en una instrucción genérica.

```text title="Application Tip lines"
Highlight your Litigation Support, document management, court filings experience in your application.
Tailor your cover letter to the core responsibilities listed in the role.
```

Un modelo puede reemplazar el contenido del campo `submit_judgments` por el del campo `alignment`.

**Playbook** aparece una vez por informe, después de la última ficha de la página final. El encabezado dice `APPLICATION STRATEGY // DUAL RESUME ROUTING & WORKFLOW PLAYBOOK`. La tabla agrupa los roles «ámbar» y los roles «slate», y luego indica cuántos roles cubre cada vía de currículum.

[¡La tarjeta final y el libro de estrategias de la aplicación, que enumera seis roles por área de especialización!](./sample_report_playbook.png)](./sample_report_playbook.png "Abra la imagen en resolución completa")

A través de MCP, un asistente puede reemplazar esa tabla por su propia nota estratégica. Pasa el texto a `render_report` en prosa sencilla, y se imprime casi exactamente como lo escribiste. Los signos de ampersand y los corchetes angulares se mantienen sin cambios; las nuevas líneas se convierten en saltos de línea, y `**bold**` añade énfasis al texto. Sweepy guarda la nota junto con la sesión actual; una posterior renderización la mantiene intacta.

### Enlaces clicables
Cada tarjeta contiene un enlace directo al propio anuncio de empleo. Un lector integrado proporciona la página de carreras profesionales del empleador, mientras que un agregador muestra la fuente del anuncio (la plataforma donde se publicó). Al seleccionar `[Apply on <platform> Job Board]`, dicha página se abrirá en su navegador. Sweepy recopila información sobre los puestos de trabajo directamente de las plataformas Greenhouse, Lever, Ashby y Built In NYC; los motores opcionales `openroles` y `jobdrop` también incluyen datos de Workday.

## Insignias de las solicitudes y tipos de respuestas

Sweepy analiza cada anuncio en busca de indicadores de respuestas extensas y asigna una insignia a cada tarjeta, según el nivel de complejidad de la solicitud.

- **Las fichas de Slate** indican si se trata de una solicitud estándar o rápida. En la solicitud tienes que subir tu currículum y dar tus datos de contacto básicos. La mayoría solo te llevará unos minutos.
- **Las tarjetas ámbar** indican que hay que dar respuestas escritas más extensas. La solicitud exige que escribas de verdad. Prepárate para enviar muestras de tu portfolio, una carta de presentación o redacciones personalizadas sobre la empresa.

:::tip[Estrategia de gestión del tiempo]
Usa las insignias para dosificar tus esfuerzos. Envía entre cinco y diez solicitudes de tipo «Slate» durante un breve descanso de 15 minutos. Guarda las solicitudes de tipo «Amber» para cuando tengas una hora libre en la que puedas concentrarte en redactar respuestas personalizadas.
:::

## Uso de la exportación CSV

Además del PDF, el motor genera un archivo CSV complementario. CSV son las siglas de «Comma Separated Values» (valores separados por comas), y el archivo contiene datos tabulares sin procesar.

El formato PDF es ideal para la lectura y el abrir de enlaces. El formato CSV permite el seguimiento de los procesos. Cada fila contiene los campos de la información, además de un extracto del contenido correspondiente. La herramienta Sweepy reduce ese extracto a 1000 caracteres y lo corta en los límites de las oraciones. Este extracto cumple con el límite de 2000 caracteres de una celda en Notion y se muestra de manera clara en Excel. Las columnas `badge`, `match_score`, `min_amount`, `max_amount`, `currency`, `key_matches`, `missing_skills` y `playbook` repiten los mismos valores que se muestran en el PDF (como insignias, porcentajes, rangos salariales y consejos de uso). El archivo CSV también incluye datos adicionales sobre los roles, que el PDF no muestra.

### Seguimiento en Microsoft Excel o Google Sheets

El archivo CSV termina con ocho columnas de seguimiento: `date_applied`, `status`, `interview_stage`, `offer_amount`, `offer_date`, `follow_up_date`, `contact` y `notes`. Rellénelas a medida que avanza el proceso. Haga doble clic en el archivo `.csv` para abrirlo en Excel, o súbalo a Google Sheets.

Sweepy lee los datos exportados previamente para el mismo perfil y copia tus entradas en el archivo más reciente. Un rol que marcaste como **Aplicado** el lunes seguirá mostrándose como **Aplicado** el viernes. Los filtros de búsqueda funcionan basándose en el enlace del puesto, por lo que un enlace reemplazado seguirá aplicando los mismos criterios de búsqueda (título del rol, empresa y ubicación). Puedes desactivar estas columnas utilizando `export.tracking: false` en el perfil o desde las **Configuraciones de Sweepy**.

### Importar a Notion

El app Notion agrega los datos del archivo CSV a una base de datos; no actualiza las filas existentes

Para importar el archivo CSV a una base de datos de Notion:
1. Abra su espacio de trabajo en Notion.
2. Cree una página y seleccione **Tabla** o **Tablero** en la opción **Comenzar a usar**.
3. Abra el menú `...` en la base de datos de página completa, seleccione **Fusionar con CSV** y luego elija el archivo que generó.
4. Asigne cada columna del archivo CSV a una propiedad de Notion. Notion crea una propiedad para cada encabezado; los encabezados que coincidan con propiedades existentes se usarán en su lugar.

Notion no puede crear relaciones, resúmenes ni fórmulas a partir de un archivo CSV.

## Tu repaso diario

Instaló Sweepy y configuró su perfil de búsqueda. También leyó sus primeros informes de resultados.

Ahora cuenta con todo lo necesario para automatizar su búsqueda de empleo: ejecute la búsqueda todas las mañanas y luego envíe solicitudes a los resultados más relevantes.

_Buena suerte._
