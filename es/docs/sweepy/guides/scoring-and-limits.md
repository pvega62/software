# Cómo puntúa Sweepy tu currículum y cuáles son sus límites

> Descubre cómo Sweepy convierte tu currículum y una oferta de empleo en un porcentaje de compatibilidad, qué es lo que ese número no puede medir y cómo aumentar la puntuación en las coincidencias.

El porcentaje que aparece en cada ficha mide una sola cosa: la cantidad de vocabulario que comparten tu currículum y la oferta de empleo. Sweepy cuenta los términos compartidos, pero nunca los interpreta. Este diseño garantiza que el análisis sea gratuito, rápido y repetible. También establece un límite máximo.

## Cómo calcula Sweepy el porcentaje

Sweepy lee tu currículum una vez. A continuación, compara ese texto con todas las ofertas de empleo que ha validado.

La puntuación combina dos medidas de coincidencia:

- **Coincidencia de requisitos (60 por ciento):** qué parte de la redacción propia de la oferta de empleo ya aparece en tu currículum.
- **Solapamiento de palabras clave (40 %):** qué parte del vocabulario de tu currículum repite la oferta de empleo.

El solapamiento de requisitos representa el 60 % de la combinación, ya que es la oferta de empleo la que define qué significa la coincidencia.

Dentro de la coincidencia de requisitos, la oferta establece una ponderación para cada término:

- **Los términos obligatorios** tienen el doble de peso que los términos sin etiquetar.
- **Los términos preferidos** tienen la mitad de peso.
- **Los términos sin etiquetar** utilizan la ponderación base.

Sweepy combina ambas medidas en un único valor. A continuación, lo multiplica por tu configuración de `keywords_weight` y limita el resultado a 100. El asistente introduce `1,5`, y el mosaico **Configuración de Sweep** lo modifica. Un perfil que omita las palabras clave obtiene una puntuación de `1,0`.

- Aumenta `keywords_weight` para premiar la superposición.
- Redúcelo hacia `1,0` cuando tus puntuaciones se agrupen cerca de la parte superior.

:::note
Tu lista `resume.must_have_skills` entra primero en el conjunto de palabras clave, en el nivel más alto. Esos términos se tienen en cuenta en cada oferta que puntúas, y la puntuación recae únicamente en la superposición de palabras clave cuando una oferta no ofrece términos legibles.
:::

Cada tarjeta también enumera los términos que hay detrás del número. Sweepy muestra hasta seis términos coincidentes y hasta tres términos que faltan por cada puesto de trabajo.

## Etiquetas de las tarjetas

Cada tarjeta muestra la puntuación junto con una etiqueta. La etiqueta indica quién ha generado la cifra.

- **`COINCIDENCIA DE PALABRAS CLAVE`** indica el recuento propio de Sweepy a partir de un análisis estándar. El valor combina la coincidencia de requisitos y la coincidencia de palabras clave, y esta etiqueta aparece en todas las tarjetas generadas por un análisis básico.
- **`MATCH`** indica una tarjeta en la que un modelo ha leído la oferta a través de un cliente MCP y ha establecido su propio porcentaje.

Una tarjeta `MATCH` refleja un juicio. Una tarjeta `KEYWORD OVERLAP` refleja palabras compartidas. Ambas ordenan tu lista, pero solo la primera puede ponderar el significado.

## A qué hay que prestar atención

La puntuación determinista sacrifica la comprensión en aras de la rapidez. Las decisiones subjetivas quedan fuera del recuento.

- **Parafrasear.** Una publicación puede listar `guides for developers` mientras que un currículum lista `API documentation`. Las puntuaciones de coincidencia palabra por palabra emparejan en cero.
- **Antigüedad y alcance.** `Led` y `supported` se extraen de la misma manera. Los años de experiencia, el tamaño del equipo y la responsabilidad presupuestaria nunca llegan a la puntuación.
- **Transferencia entre campos.** Las habilidades de otro campo solo cuentan una vez que tu currículum menciona la superposición. `lesson planning` no coincide con ninguna publicación hasta que tu currículum también indique `instructional design`.
- **Dirección profesional y resultados.** Una fila del 30 % puede describir un mejor ajuste que una fila del 60 % con más vocabulario compartido. La puntuación no puede ver tus objetivos.
- **Idioma.** La superposición de palabras clave compara palabras. Un currículum en inglés obtiene una puntuación cercana a cero frente a una publicación en español, alemán o portugués. Un barrido en idioma local se ordena por salario y orden del consejo en lugar de por puntuación.

Considera el porcentaje como un orden de lectura. Te indica qué ofertas merecen tu tiempo.

## Sin modelo frente a con modelo

| | Sin LLM | Con LLM sobre MCP |
| :--- | :--- | :--- |
| **Qué se ejecuta** | Solo `run_sweep` | `run_sweep → get_jobs → submit_judgments → render_report` |
| **Número de coincidencias** | Superposición de vocabulario | Valoración del modelo a partir del currículum analizado, o el valor de superposición cuando el modelo no aprueba ninguna |
| **Etiqueta de la ficha** | `NN % DE SOLAPAMIENTO DE PALABRAS CLAVE` | `NN % DE COINCIDENCIA` |
| **Resumen, requisitos, alineación** | Extraído del texto de la oferta | Redactado por el modelo |
| **Remuneración y prestaciones** | Remuneración a partir de los campos estructurados del panel y, a continuación, del texto de la oferta. Las tarifas por hora y mensuales conservan su unidad. Las prestaciones siempre aparecen como `No reveladas` | El modelo escribe ambas líneas a partir del texto de la oferta |
| **Coste** | Gratis, sin conexión, repetible | Requiere un cliente MCP y tokens del modelo |
| **Lo mejor en** | Clasificar cientos de ofertas de empleo a la vez | Leer en profundidad entre 10 y 20 ofertas preseleccionadas |

Cada modo cubre lo que al otro se le escapa. El barrido clasifica un amplio conjunto de ofertas de empleo. El modelo lee tu lista de preseleccionadas tal y como lo haría una persona.

## Currículum analizado en la puntuación del modelo

`get_jobs` entrega a tu asistente el texto del currículum analizado en `resume_documents`, junto a las fichas. También proporciona `resume_default_path` y `resume_guidance`. A continuación, el asistente evalúa ese archivo, no tu lista de `must_have_skills`.

Solicita dos lecturas, ya que detectan lagunas diferentes. Un reclutador valora las habilidades transferibles, el alcance, la antigüedad, el ámbito y los resultados, mientras que un analizador se guía por los títulos de las secciones, las fuentes estándar y una sola columna de texto.

La lectura del analizador explica las puntuaciones que sorprenden a la gente. Un diseño de dos columnas puede colocar tu lista de habilidades en una barra lateral. El extractor devuelve entonces ese texto después de la sección de formación, o lo omite. El modelo lee ese mismo orden y le otorga una puntuación más baja, registrando la pérdida en `concerns`.

Asocia el rastreador con la publicación cuando el enlace de solicitud lo muestre. Un portal de Workday y un portal de Greenhouse analizan los currículums de forma diferente, y una línea de `concerns` puede indicar cuál pierde texto.

## Cómo reducir la diferencia

Ve completando esta lista. Cada paso reduce la distancia entre los dos modos.

1. **Declara los sinónimos de tu campo.** Añade equivalencias a `resume.synonyms`, como `docs-as-code` y `documentation as code`. Este paso aumenta la puntuación de las coincidencias reales más que cualquier otro.
2. **Selecciona `must_have_skills`.** Estos términos entran en el conjunto de palabras clave en el nivel más alto, por lo que influyen en cada oferta de empleo que puntúes.
3. **Divide los currículos por objetivo.** Asigna a cada entrada de `resume.tracks[]` su propia `path`. A continuación, Sweepy puntúa un puesto en función del currículum redactado para esa familia de puestos.
4. **Ajusta `keywords_weight`.** El mosaico **Configuración de Sweep** aplica una nueva ponderación a cada tarjeta en la siguiente pasada.
5. **Lee las listas de coincidencias de cada tarjeta.** `missing_skills` muestra los términos que hay que añadir. La lista de términos coincidentes indica con qué debes empezar en una carta de presentación.
6. **Conecta un cliente MCP y ejecuta el flujo híbrido.** Pide al modelo que lea tus tarjetas principales y el currículum analizado; a continuación, configura `match_pct` mediante `submit_judgments`. Esas tarjetas se volverán a mostrar como `NN % DE COINCIDENCIA`. Consulta la [integración con MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md).
7. **Califica una muestra manualmente.** Califica tú mismo entre 20 y 30 ofertas de empleo como «sólidas», «parciales» o «débiles». Compara tu orden con el de Sweepy. Cuando ambos discrepen sobre el mismo tipo de puestos, añade los conceptos que falten a `resume.synonyms` o `must_have_skills`.

:::tip
Ejecuta ambos modos. Deja que `run_sweep` clasifique el conjunto completo y, a continuación, envía las 10 primeras a tu cliente MCP para obtener una segunda opinión. Así mantienes el barrido amplio y obtienes la valoración final. Solo la preselección consume tokens del modelo.
:::
