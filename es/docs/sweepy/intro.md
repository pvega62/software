# Introducción a Sweepy

> Aprende cómo Sweepy automatiza tu búsqueda de empleo en 79 tableros, 21 portales nacionales de empleo y 42 países.

Sweepy automatiza tu búsqueda de empleo en numerosas plataformas de contratación. Con un solo comando, recopila las ofertas disponibles y analiza tu currículum. A continuación, Sweepy evalúa cada oferta en función de tus habilidades y elabora un informe diario de coincidencias.

Sweepy se adapta a tu trayectoria profesional mediante un archivo de configuración. Elige títulos como Paralegal, Analista o Coordinador.

## Conoce a Alex

A lo largo de esta guía, seguirás los pasos de **Alex**. Alex acaba de graduarse en Ciencias Políticas y quiere encontrar puestos de **asistente jurídico** y **auxiliar jurídico** en **Nueva York**. Alex nunca ha utilizado un terminal, ni ha escrito código, ni _siquiera ha visto un archivo YAML_.

Esta guía os guiará a ti y a Alex desde la configuración hasta una búsqueda de empleo totalmente automatizada. Sweepy puntúa las ofertas que mejor se ajustan a un currículum real y crea un directorio en PDF que puedes utilizar a diario.

:::note
No necesitas ninguna experiencia en programación para utilizar Sweepy. Esta guía explica cada paso desde cero.
:::

## Características

Sweepy te ofrece todo lo necesario para encontrar tu próximo puesto más rápido:

- **Búsqueda multiplataforma** escanea cuatro motores integrados. Los lectores de empleadores abren tableros en Greenhouse, Ashby, Lever, Workable, SmartRecruiters, Workday, Personio, Recruitee, Rippling y Built In NYC. Los feeds sin clave devuelven JSON, cuatro agregadores requieren una clave gratuita, y JobSpy lee LinkedIn, Indeed, Glassdoor, ZipRecruiter, Google Jobs, Bayt, Naukri y BDJobs. Amplía la lista con tres motores opcionales.
- **Sectores en lugar de una lista de títulos** elige uno de los 23 grupos principales SOC. Un sector proporciona de 7 a 9 títulos de búsqueda y una lista de reconocimiento más amplia de 32 a 53 nombres de roles. También enumera los títulos para excluir y las credenciales que espera un campo.
- **Una búsqueda fuera de los Estados Unidos** abarca 42 países en nueve locales, 21 tableros nacionales, 18 sitios de Computrabajo y 19 países de Adzuna. Sweepy redirige Indeed por país e inserta títulos laborales locales. Filtra las publicaciones que mencionen otro país.
- **Puntuación inteligente de currículum** lee tu archivo PDF o Word de currículum y extrae tus habilidades. Sweepy dirige cada publicación a una pista de currículum y luego la puntúa frente al currículum de dicha pista. El motor funciona sin claves API ni servicios de pago.
- **Filtrado de enlaces rotos** comprueba cada publicación antes de que la veas. Sweepy descarta una publicación cuando el enlace devuelve un estado de eliminado, una página soft-404 o un error de conexión. Los límites de velocidad, los bloqueos de bots y los errores del servidor mantienen la publicación en tu informe, marcada como `unverified`.
- **Informes diarios en PDF** compilan tus resultados en un directorio PDF de alta densidad. Por defecto, cada página contiene seis tarjetas, con enlaces clicables, rangos salariales revelados y insignias codificadas por color.
- **Hoja de cálculo del rastreador de pipeline** exporta un CSV con 41 columnas, incluyendo todos los campos de las tarjetas además de un extracto de la publicación de 1,000 caracteres, junto con un archivo JSON para otras herramientas. El CSV termina con ocho columnas de seguimiento de empleos. Cubren fecha de solicitud, estado, etapa de entrevista, monto de la oferta, fecha de la oferta, fecha de seguimiento, contacto y notas. Sweepy conserva los valores que introduces para futuras búsquedas del mismo perfil. Abre el CSV en Microsoft Excel, Google Sheets o Notion. El PDF ofrece una sola pasada de lectura ordenada con enlaces clicables para postularse. La hoja de cálculo registra todo el pipeline, incluidos los roles que superan el límite de tarjetas del PDF.

## Cómo funciona

Un barrido satisfactorio sigue cinco etapas:

1. **Carga tu perfil.** Sweepy lee tu archivo de configuración, que contiene tus puestos de trabajo, ubicación y ruta al currículum.
2. **Descubre puestos.** Sweepy consulta las plataformas de contratación y los canales de ofertas de empleo en busca de anuncios que coincidan.
3. **Validar enlaces.** Sweepy comprueba cada enlace y descarta las ofertas que devuelven un estado de «página no encontrada», una página «soft-404» o un error de conexión. Las ofertas con enlaces no verificables permanecen en el proceso, marcadas como `unverified`.
4. **Calcular la puntuación de las coincidencias.** Sweepy analiza tu currículum en formato PDF o Word y calcula un porcentaje de coincidencia ponderado para cada puesto.
5. **Generar informes.** Sweepy recopila los resultados en un PDF con formato y los exporta a CSV o JSON.

**Diagrama**

```mermaid
flowchart TD
    A["Cargar perfil<br/>títulos de puesto, ubicación, ruta del currículum"] --> B["Descubrir roles<br/>plataformas de contratación y fuentes de empleo"]
    B --> C["Validar enlaces"]
    C -->|desaparecido, soft-404 o error| D["Eliminar publicación"]
    C -->|alcanzable| E["Mantener publicación"]
    C -->|límite de velocidad, bloqueo de bots, 5xx| F["Mantener publicación, marcado como no verificado"]
    E --> G["Puntuar coincidencias<br/>palabras clave del currículum frente a la publicación"]
    F --> G
    G --> H["Generar informes<br/>PDF, CSV, JSON"]
```

**ASCII**

```text title="ASCII diagrama"
 [Load profile]
   job titles, location, resume path
        |
        v
 [Discover roles]
   hiring platforms and job feeds
        |
        v
 [Validate links]
        |
        +--> gone, soft-404, or error ---- drop posting
        |
        +--> reachable ------------------- keep posting
        |
        +--> rate limit, bot block, 5xx -- keep it, marked unverified
        |
        v
 [Score matches]
   resume keywords against the posting
        |
        v
 [Generate reports]
   PDF, CSV, JSON
```

## Limitaciones

Sweepy abarca, por diseño, un segmento reducido del mercado laboral. Si se combina con un modelo de lenguaje a través del [servidor del Protocolo de Contexto del Modelo (MCP)](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-integration.md), el modelo se encarga de las tareas mecánicas predeterminadas. Cuando el asistente Solo y las columnas del MCP muestran el mismo comportamiento, la limitación afecta a ambas versiones de Sweepy.

| Limitación | Asistente Solo | Con el servidor MCP | Solución alternativa |
|---|---|---|---|
| Puntuaciones de coincidencia | Contabiliza las palabras clave compartidas entre tu currículum y la publicación. La tarjeta muestra `KEYWORD OVERLAP`. | `submit_judgments` establece su propio porcentaje, y la tarjeta muestra `MATCH`. El modelo puntúa el currículum analizado de la misma manera que lo hace un sistema de seguimiento de candidatos. | Eleva `resume.keywords_weight` desde la ficha **Configuración de barrido**, y añade `resume.synonyms` grupos manualmente. El asistente deja los sinónimos en tus manos. |
| Salario y beneficios | Imprime un rango salarial revelado, leído desde campos estructurados del tablero o del texto de la publicación. Los beneficios siempre muestran `Not disclosed`. | `submit_judgments` proporciona cualquiera de los dos valores. | Rellena las columnas `comp` y `benefits` en tu exportación CSV. |
| Insignias y formato de aplicación | Infiere Amber o Slate a partir de una lista fija de palabras clave en el motor. | `submit_judgments` sobrescribe ambos campos. | Verifica la insignia contra la publicación en vivo antes de confiar en ella. |
| Resúmenes, requisitos y consejos de solicitud | Extrae el texto de la publicación y lo puntúa frente a tu currículum. | `submit_judgments` los reescribe, y `render_report` acepta un guion personalizado. | Edita los campos en tu CSV o en la exportación JSON. |
| Resumen de texto | Lee la capa de texto de archivos PDF y Word. Un escaneo no devuelve nada para puntuar. | El modelo lee el escaneo con visión e introduce las habilidades. | Lista tus habilidades en `resume.must_have_skills`. El paso de habilidades imprescindibles del asistente cubre esto. |
| Cobertura | Lee diez lectores de empleadores, 21 juntas nacionales, seis fuentes sin clave y cuatro agregadores con clave mediante cuatro motores integrados. Los motores opcionales añaden 49 juntas más. | `import_jobs` agrega roles desde cualquier lugar. | Añade líneas semilla a `data/sources/`, o nombra juntas en `sources.<reader>`. |
| Fuentes de empleo | Desactivado hasta que las actives. Cada fuente devuelve hasta 25 publicaciones por título para los últimos 3 días. | Mismo interruptor. | Activa o desactiva un sitio bajo `sources.jobspy`, como `glassdoor`. |
| Pagar en otra moneda | Lee `$`, `€` y `£`, además de USD, EUR, GBP, CAD y AUD. Cualquier otra moneda recurre a `USD`, y un punto usado como separador de miles deja un espacio en blanco. | Mismo analizador. | Lee la columna `currency` antes de confiar en un suelo, o elimina `min_salary` y ordena por puntuación. |
| Títulos y filtros en otro idioma | Los títulos locales llegan mediante un bloque de sector para ocho locales. Los filtros de turno, programación y credenciales solo coinciden con términos en inglés. | Mismos límites. | Configura `search.locale`, y escribe los términos que realmente usan las publicaciones locales. |
| Verificaciones de enlaces | Un error de conexión descarta la publicación. | Igual. | Conserva la exportación JSON y vuelve a revisar tus principales objetivos en el sitio de la empresa. |
| Longitud del PDF | Limita el PDF a 24 tarjetas y indica el recuento total en la primera página. | Igual. | Configura `report.max_cards`. Un valor de 0 elimina el límite, y tus exportaciones CSV y JSON enumeran cada rol. |
| Fragilidad del rastreador | Falla cuando una junta cambia su marcado o endurece sus límites de velocidad. | Igual. | Ejecuta con `--debug`, luego con `--logs`, para listar errores de origen. Un error de origen nunca detiene un barrido. |

## Hoja de ruta de la guía

Esta guía te guía a través de cuatro pasos:

1. **Instala** Sweepy en tu computadora. Consulta [Instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md).
2. **Configura** un perfil personalizado de búsqueda de empleo, como el perfil de paralegal de Alex en Nueva York. Consulta [Configurar Sweepy](https://pvega62.github.io/software/es/docs/sweepy/setup.md).
3. **Ejecuta** tu primer barrido automático de empleos y observa cómo funciona. Consulta [Primer barrido](https://pvega62.github.io/software/es/docs/sweepy/first-sweep.md).
4. **Lee** tu informe PDF personalizado y comprende las puntuaciones de coincidencia, los insignias y las estrategias de solicitud. Consulta [Comprender resultados](https://pvega62.github.io/software/es/docs/sweepy/understanding-results.md).
5. **Selecciona un campo** del catálogo de 23 sectores, y omite la lista de títulos. Consulta [Sectores laborales](https://pvega62.github.io/software/es/docs/sweepy/reference/sectors.md).
6. **Busca en el extranjero** con la configuración que requiere un mercado fuera de los Estados Unidos. Consulta [Precauciones sobre la región](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md).

:::tip[Dónde se encuentra Sweepy]
Sweepy es de código abierto. Lee el [código fuente](https://github.com/pvega62/sweepy), informa de un tablero defectuoso en [Issues](https://github.com/pvega62/sweepy/issues) o descarga un archivo ZIP desde [Versiones](https://github.com/pvega62/sweepy/releases). GitHub te permite acceder a las tres opciones sin necesidad de tener una cuenta.
:::
