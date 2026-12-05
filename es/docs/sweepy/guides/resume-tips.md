# Formato de currículo para obtener mejores resultados en los procesos de selección.

> Formatee su currículo de manera que los sistemas de seguimiento de candidatos puedan leer todas las habilidades que menciona.

Sweepy evalúa el contenido del archivo de currículo: al abrirlo, extrae el texto y lo compara con los requisitos de los empleos. El formato del archivo determina cuánto texto el sistema puede analizar.

Un segundo campo de texto o una página escaneada pueden ocultar toda la lista de habilidades; simplemente ajustando el formato, es posible mejorar los resultados sin modificar ninguna información sobre su experiencia.

:::note
Esta página explica cómo funciona el proceso de análisis de currículos por parte de Sweepy. Para conocer la fórmula de evaluación y el diseño de los informes, consulte [Comprender sus resultados](https://pvega62.github.io/software/es/docs/sweepy/understanding-results.md).
:::

## ¿Qué puede leer Sweepy

Sweepy puede leer archivos en formato PDF y Word. No es necesario convertir el currículo primero; el propio convertidor de Sweepy genera un archivo PDF simplificado

Sweepy puede leer archivos PDF y Word en la ubicación indicada por `resume.path`. Señale la ruta del archivo en `.docx`, y Sweepy leerá directamente sus párrafos y tablas. No es necesario convertir primero el archivo de Word en otro formato. Mantenga la opción `.docx` si su editor soporta ambos formatos; un conversor de terceros puede reorganizar el contenido del archivo y luego Sweepy lo leerá en ese nuevo orden.

Cuando necesite una copia en formato PDF, utilice el propio convertidor de Sweepy. Este genera un PDF sencillo y ordenado a partir de los mismos párrafos y tablas. El proceso de extracción recupera las mismas palabras de ambos archivos. Consulte [Convierta cualquier documento con `--convert`](https://pvega62.github.io/software/es/docs/sweepy/reference/cli-reference.md#convert-any-document-with---convert).

Realice una prueba de copia-y-pega: Abra su currículo, seleccione todo el texto y cópielo a un editor de texto simple. Esto le mostrará el orden en el que se extraen los datos.

- **Archivos que no son PDF ni de tipo DOCX:** Solo un archivo PDF o de tipo DOCX puede ser procesado por Sweepy para generar texto. Los archivos de tipos `.pages`, `.odt`, `.doc` o `.txt` no proporcionan información útil para el motor de análisis. El convertidor de Sweepy puede manejar archivos de tipos `.txt` y `.md`; además, puede procesar archivos de tipo `.doc` mediante Microsoft Word. Para exportar un archivo de tipos `.pages` o `.odt`, primero debe realizarse la exportación desde la aplicación correspondiente.
- **Páginas escaneadas sin capa de texto.** Un escaneo proporciona a Sweepy una imagen de las palabras, pero no el texto en sí. Como Sweepy no puede detectar dicha capa de texto, la puntuación se reduce únicamente a `must_have_skills`.
- **Para obtener un mejor resultado, asegúrese de que su currículo cumpla con los requisitos de formato de **Sweepy**.**
- **Archivos faltantes o dañados:** Si la ruta indicada es incorrecta, se genera una advertencia y el proceso de extracción se omite. En este caso, solo el archivo `must_have_skills` se utiliza para calcular el resultado.

:::caution
Cuando Sweepy no puede leer tu currículo y dejas el campo `must_have_skills` vacío, cada puesto obtiene una puntuación del 75%. Este número no tiene ningún significado concreto, ya que se aplica a todos los anuncios publicados en el informe.
:::

:::tip
Ejecute reconocimiento óptico de caracteres (OCR) en la imagen escaneada antes de dirigir el dispositivo Sweepy hacia ella. El OCR añade una capa de texto real a la imagen, lo que permite que el dispositivo interprete correctamente las palabras contenidas en ella. La mayoría de las aplicaciones de escaneo y editores de PDF incluyen esta opción.
:::

### Ejecuta la prueba de copiar y pegar

Abra su currículo, seleccione todo el texto y cópielo en un editor de texto plano. El texto plano muestra el orden en el que los elementos fueron extraídos, algo que un panel de texto enriquecido podría ocultar.

:::tip[Atajos de copia por plataforma]
- En **Windows**, abra el archivo PDF con Edge, Chrome o Acrobat. Presione **Ctrl+A** y **Ctrl+C**, y luego pegue el contenido en Notepad.
- En **macOS**, abra el PDF en “Preview” y presione **⌘+A**, luego **⌘+C**. Cambie TextEdit a modo de texto plano con **⇧+⌘+T** antes de pegar el contenido.
- En **Linux**, abra el PDF con Evince u Okular, luego presione **Ctrl+A** y después **Ctrl+C**. Pegue el texto en un editor como gedit o Kate.

En un teclado de macOS, **⌘** es la tecla Comando y **⇧** es la tecla Mayús.
:::

Si el contenido que se intenta pegar está desordenado, vacío o no tiene sentido, Sweepy lo interpreta de la misma manera. Arregle el archivo antes de ejecutar la tarea de limpieza (sweep).

## Un formato que interrumpe el flujo de texto

Los extractores de texto leen el contenido de una página de arriba abajo. Los cambios en el diseño de la página alteran el orden en el que devuelven el texto. Los sistemas de seguimiento de candidatos utilizan el mismo tipo de extracción de datos.

| Formato | Lo que lee Sweepy |
|:-----------|:-----------------|
| **Dos o más columnas** | Las columnas entrelazan y desordenan el texto, ya que el extractor lee de un extremo a otro de la página. |
| **Tablas, cuadros de texto y barras laterales** | El contenido puede aparecer en un orden diferente al previsto o fusionarse con el de otro elemento adyacente. |
| **Imágenes, iconos y gráficos** | El proceso de extracción ignora todo lo que esté representado en forma de imagen, incluyendo barras de habilidades y logotipos. |
| **Encabezados y pies de página** | Muchos analizadores (parsers) ignoran esta zona del documento. Guarde su nombre y sus datos de contacto en el cuerpo del texto. |
| **Saltos de línea con guion** | Un término dividido en dos líneas (`e-` y luego `discovery`) rompe la coincidencia del término completo. |
| **Letras compuestas y fuentes decorativas** | Las letras compuestas `fi` y `fl`, así como otros glifos poco comunes, pueden ser interpretados incorrectamente o generar resultados inútiles (es decir, “basura” en términos de datos procesables). |
| **Emojis y glifos de viñetas personalizados** | A menudo no se muestran correctamente o se distorsionan. Utiliza un guion común o una viñeta redonda en su lugar. |

## Un solo campo, de arriba abajo: Evite diseños con barras laterales

Los sistemas de seguimiento de candidatos (ATS) analizan cientos de currículos utilizando el mismo tipo de extracción que usa Sweepy. Dales una columna limpia con texto real.

- **Solo texto real**: Sin imágenes, logotipos ni barras de habilidades.
- **Títulos de secciones sencillas.** Utilice `Experience`, `Education` y `Skills`. Evite usar tablas e iconos en los títulos.
- **Viñetas sencillas y fechas consistentes**: Utilice un formato de fecha uniforme.
- **Fuentes estándar:** Arial, Calibri, Helvetica o Times New Roman, en tamaño de 10-12 pt.
- **Puntos sencillos y fechas consistentes.** Utilice un único formato de fecha en todo el texto, como `Jan 2024 – Present`.
- **Exporte desde su procesador de texto**: Guarde el archivo en formato PDF.
- **Repita la redacción del anuncio**: Use los mismos términos que se utilizan en el anuncio.
- **Exporte desde su procesador de texto:** Guarde un archivo en formato PDF desde su editor, y mantenga el símbolo `.docx` por si algún portal lo requiere.
- **Repita textualmente la redacción del anuncio de trabajo.** Si un anuncio menciona `e-discovery` o `docs-as-code`, utilice ese término exactamente para que coincida con lo que se busca.

:::tip
Ten siempre un currículum limpio para la mayoría de las solicitudes. Sweepy puede enviar un archivo diferente por cada pista, ya que `tracks[].route_keywords` elige el currículum que se va a adjuntar. Esa configuración nunca cambia la puntuación de coincidencia.
:::

### Puntuación del modelo en el texto extraído

A través del Protocolo de Contexto del Modelo, tu asistente recibe el texto extraído de cada sección del currículo, indicado en `resume_documents`. Ese texto es evaluado de la misma manera en que lo analiza el sistema de selección de personal (ATS) utilizado por la empresa que publicó el anuncio. Un término que se encuentre dentro de una tabla, encabezado, pie de página, imagen o barra lateral tiene menos importancia que el mismo término en una sección indicada en `Experience` o `Skills`.

Un modelo también puede registrar errores o problemas (pérdidas de datos). Se espera que aparezca una línea del tipo `concerns`, por ejemplo: “Las habilidades mostradas en la barra lateral podrían no ser procesadas correctamente” cuando el diseño de la página oculta cierto contenido. Aplique el mismo arreglo para los nombres de las tablas de formato: utilice una sola columna de texto real.

## Las palabras clave provienen de `must_have_skills`

Sweepy evalúa cada publicación según dos criterios de coincidencia (overlap measures):

| Superposición | Ponderación | Lo que mide |
|:--------|:-------|:-----------------|
| Superposición de requisitos | 60% | ¿Qué porcentaje de los requisitos del puesto tu currículo ya cumple? |
| Superposición de palabras clave | 40% | ¿Qué porcentaje del vocabulario de tu currículo se repite en el anuncio? |

El anuncio define el significado de cada término; por lo tanto, la superposición de requisitos representa el 60% de la puntuación total. Las calificaciones obligatorias tienen el doble de peso que los términos no especificados. Las calificaciones preferenciales tienen la mitad de ese peso.

Tu lista de términos combina `must_have_skills` con una breve lista incorporada de términos comunes del ámbito tecnológico y legal. El perfil de Alex enumera las mismas habilidades:

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  path: "Alex_Rivera_Resume.pdf"
  must_have_skills:
    - "Westlaw"
    - "LexisNexis"
    - "e-discovery"
    - "Contract Review"
    - "Legal Research"
```

Sweepy genera la lista a partir de tus habilidades esenciales y de las mencionadas en tu currículo, clasificándolas en cinco niveles (del más importante al menos importante):

1. Tu lista `must_have_skills`.
2. Cada término cuenta en el cálculo de la superposición de palabras clave; no incluyas términos que no realmente poseas.
3. Al agregar términos específicos de tu industria, ten en cuenta que Sweppy ignora la diferencia entre mayúsculas y minúsculas y trata las formas plurales de los términos.
4. Sus términos no contables más frecuentes.
5. Las frases que ya se encuentran en un nivel superior (denominado “tier stronger”) deben escribirse en mayúsculas.

Los 60 términos más relevantes sobreviven, en ese mismo orden. Los términos que se publican siguen la misma estructura; su número máximo es de 25 y provienen del bloque de requisitos o calificaciones de la publicación que los incluye.

:::tip
Trate a `must_have_skills` como la lista de términos real que debe incluirse. Añada los siguientes términos:

- Cada habilidad, herramienta y plataforma que menciones en tu currículo, como `Westlaw`, `Relativity` o `case management`.
- Los términos que utiliza tu industria, incluso si en tu currículo se escriben de manera diferente. `e-discovery` or `litigation support`.
- Frases exactas de los contenidos que desees traducir. Sweepy reconoce palabras completas; por lo tanto, copia textualmente el texto del contenido cuando sea necesario.
:::

:::caution
Cada término cuenta para el cálculo de la superposición de palabras clave. Una lista larga sigue disminuyendo la puntuación de los roles que no incluyen la mayoría de esos términos; por lo tanto, mantén la lista solo con los términos que realmente tienes.
:::

## Agregar términos específicos de la industria \{#adding-industry-specific-terms\}

El proceso de coincidencia ignora la mayúscula y la minúscula y maneja las formas plurales. Sweepy incluye una lista de alias integrada para acrónimos técnicos comunes, entre los que se encuentran:

- `API` / `application programming interface`
- `UX` / `user experience`
- `WCAG` / `web content accessibility guidelines`

Añade `resume.synonyms` para abarcar el resto del vocabulario de tu campo:

```yaml title="profiles/paralegal_nyc.yaml"
resume:
  synonyms:
    - ["e-discovery", "ediscovery", "electronic discovery"]
    - ["legal research", "case law research"]
    - ["docketing", "case calendaring"]
    - ["legal assistant", "legal secretary"]
    - ["contract review", "contract analysis", "agreement review"]
```

Sweepy considera que todos los términos dentro de un mismo grupo son intercambiables. Una publicación que utiliza el término `electronic discovery` se corresponde con un currículo que utiliza el término `e-discovery`, y viceversa.

- Un grupo debe contener al menos dos términos. Sweepy ignora los grupos que solo tienen un término.
- Para que la coincidencia sea válida, es necesario que se utilice toda la frase. Enumere `legal research` y `legal researcher` como términos separados si desea que ambos sean contabilizados.

La [referencia de configuración](https://pvega62.github.io/software/es/docs/sweepy/reference/configuration-reference.md#resume-synonyms) describe estos ajustes campo por campo.

## Cómo funcionan las clasificaciones

El porcentaje de coincidencia mide el vocabulario común. Un rol que encaje dentro del contexto puede obtener una puntuación baja; una alta superposición indica que es necesario examinar más detenidamente el contenido publicado. Tú decides si aplicas este criterio o no.

## Escribe el currículum en el idioma del mercado

Una búsqueda en Madrid, Berlín o São Paulo devuelve ofertas redactadas en español, alemán o portugués. Sweepy puede enviar los títulos de empleo locales, pero la puntuación sigue comparando palabras. Un currículum en inglés comparte casi nada con una oferta en español. Cada tarjeta obtiene una puntuación cercana a cero.

Estas rutas reducen la brecha:

- **Añade una pista por idioma.** Proporciona a `resume.tracks[]` un currículum en español o alemán con su propio `route_keywords`, y Sweepy dirige cada oferta al currículum escrito para ella.
- **Copia las palabras de la oferta en `resume.synonyms`.** Escribir `jefe de almacén` junto a `warehouse manager` permite que un mismo grupo cubra ambos idiomas.
- **Ordena por salario y orden del tablero.** Descarta `min_salary` y lee el CSV en orden del tablero cuando una búsqueda en idioma local es la única opción.

[Precauciones por región](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) enumera la ruta y los límites del analizador que se aplican fuera de los Estados Unidos.

:::tip[Conectar Sweepy con IA]
Sweepy compara los términos y nunca adivina la intención del usuario. [Conecte un modelo lingüístico grande (LLM) a través del Protocolo de Contexto de Modelo](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md) si desea que Sweepy utilice el contexto y razonamiento avanzado en sus resultados.
:::
