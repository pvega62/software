# ¿Puedes confiar en el resultado de Sweepy fuera de EE. UU.?

> Dirija una búsqueda hacia Londres, Lagos o San Francisco de Macoris; luego analice qué información el sistema omite, interpreta incorrectamente o simplemente no recibe antes de confiar en algún resultado.

Sweepy puede funcionar en cualquier lugar del mundo. Esta página explica los ajustes necesarios para dirigir la función de limpieza a un mercado local, así como los límites que determinan qué información se puede confiar.

La guía de Alex se queda en Nueva York. Lea esta página cuando su búsqueda se encuentre en Londres, Berlín, Lagos, São Paulo o cualquier otro lugar fuera de los Estados Unidos.

## Lista de verificación antes de tu primer viaje de limpieza al extranjero

Consulte cada valor predeterminado y cada tipo en la [referencia de configuración](https://pvega62.github.io/software/es/docs/sweepy/reference/configuration-reference.md).

| Configuración | Ejemplo | Qué cambia |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | El sitio web Indeed, las líneas iniciales del documento, la selección del país y el idioma del título. |
| `search.location` | `"London, UK"` | Se determina la ciudad y el país cuando `country` no se especifica. |
| `search.radius_km` | `40` | Distancia. El proceso de pago incluye una tabla de tarifas postales únicamente para los Estados Unidos. |
| `search.min_salary` | `45000` | El suelo; se indica en la moneda del país del perfil. |
| `search.locale` | `"en-GB"` | Títulos de empleos locales, o sus correspondientes versiones en inglés canónicas |
| `sources.locale_boards.enabled` | `true` | El consejo nacional de ese país; se utiliza por defecto. |
| `export.timezone` | `"Europe/London"` | El nombre de los archivos de informe incluye la hora. |

Un breve perfil que incluye los siete elementos siguientes:

```yaml title="profiles/london.yaml"
name: "Martha Jones"
search:
  titles: ["Account Executive", "Sales Manager"]
  country: GB
  location: "London, UK"
  radius_km: 40
  min_salary: 45000
  locale: "en-GB"
  sectors: ["41"]
sources:
  locale_boards:
    enabled: true
export:
  timezone: "Europe/London"
```

## Enrutamiento por país

Una publicación que menciona un país distinto al tuyo nunca coincidirá, independientemente de su lugar de trabajo. Un perfil de Nueva York dejará de recibir los indicadores `Toronto, Canada (Remote)` y `Remote - EMEA`.

- “La evidencia es la que determina el significado de un nombre ambiguo”. Los términos `Berlin, CT`, `Hamburg, PA` y `Toronto, OH` se mantienen en inglés. Los términos `Berlin, Germany` y `Toronto, Canada` se traducen al español.
- Un país “en blanco” omite la información necesaria para el proceso. La expresión `location: London` se refiere tanto a Londres, Ontario como a Londres, Inglaterra; por lo tanto, Sweepy conserva todas las publicaciones y realiza consultas en el sitio web de Indeed de EE. UU. Escriba `London, UK` o establezca `country: GB` para corregir este problema. El registro mostrará los cambios realizados.
- **`unknown_location`** se encarga de determinar si un contenido es ilegible o no. **`keep`**, por defecto, mantiene aquellos anuncios cuyo formato no puede ser procesado por Sweepy. **`drop`** los descarta.
- Un nombre de país puede usarse en lugar de un código. `country: "United Kingdom"` llega hasta `GB`.

## Cobertura de los servicios por país

| Fuente | Amplía tu alcance más allá de Estados Unidos |
|:-------|:-------------------------------|
| De hecho, a través de JobSpy | Una página web dedicada a 71 de los 252 países |
| Glassdoor, ZipRecruiter | Solo en Estados Unidos. Una campaña en el extranjero se salta ambos |
| Adzuna | 19 países con una única credencial gratuita |
| USAJobs | Solo en Estados Unidos |
| Jooble, Findwork | Cualquier país |
| Lectores nativos de ATS | Las tablas de empresas específicas, o las entradas predeterminadas opcionales con código de país cuando `sources.seed_lists.enabled` es cierto |
| Computrabajo | 18 países latinoamericanos |
| Consejos nacionales | 24 organismos reguladores repartidos por 16 mercados, entre los que se incluyen dos organismos estatales australianos y un organismo provincial canadiense |

Un país que no cuenta con una página web de Indeed pierde el acceso a servicios como Indeed, Glassdoor y ZipRecruiter. El sistema de análisis registra esta información en el marcador `skipped_sources` en lugar de indicar que el mercado laboral está “vacío”. La República Dominicana, Laos, Malí y Rusia no disponen de página web de Indeed, al igual que otras 177 países.

Fuera de sus 19 países de operación, Sweepy omite Adzuna y registra el valor `no site for NG`; no recurre al índice estadounidense en tales casos.

## Moneda

Lecturas de Sweepy `search.min_salary` en la moneda de tu país. El límite mínimo nunca se convierte, porque una tarifa combinada pierde vigencia y acaba ocultando los trabajos reales. Una oferta con el precio en otra moneda supera el límite mínimo sin que se vea afectada.

La tarjeta te sigue mostrando a cuánto equivale el pago en tu propio dinero. `report.currency_conversion` muestra la cifra convertida junto a la de la entrada, con la fecha del tipo de cambio, y la guarda en los archivos CSV y JSON como `converted_min_amount`, `fx_rate`, y `fx_as_of`. La conversión es una capa de visualización: nunca cambia `min_amount`, `max_amount`, o `currency`, y nunca se le pasa por alto ninguna publicación. Los tipos de interés proceden de la fuente de referencia del Banco Central Europeo a través de `api.frankfurter.app`, que no necesita clave, y `data/fx/rates.json` es una instantánea fija para una ejecución sin conexión. Establece `enabled: false` para apagarlo.

El analizador de salarios acepta menos formatos que las plataformas de gestión de datos laborales.

| Texto publicado | ¿Qué almacena Sweepy? |
|---|---|
| `$85,000 - $110,000 a year` | `85000 USD` / `110000 USD` |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | No se paga en absoluto |
| `R$ 8.000 - R$ 12.000 por mes` | No se paga en absoluto |
| `45.000 € - 55.000 €` | No se paga en absoluto |

El analizador lee tres símbolos y cinco códigos: `$`, `€`, `£`, USD, EUR, GBP y AUD. Cualquier otro valor se considera como `USD`; el texto ilegible se omite.

El uso de un punto como separador de miles provoca problemas: `45.000 €` se interpreta como el número flotante `45.0`, lo que hace que el rango de valores se reduzca a cero y que Sweepy almacene un valor vacío. Los anuncios publicados en alemán, neerlandés, italiano y portugués utilizan este formato para indicar los salarios; por eso, en esos mercados es común que las columnas relacionadas con los salarios queden vacías. En cambio, el uso de comas para indicar una cantidad en euros funciona sin problemas.

¿Qué hacer hasta que el analizador (parser) complete su trabajo?

- Lea la columna `currency` antes de confiar en cualquier información. Una tarjeta de Dubái o Lagos puede mostrar el valor `USD`, aunque el billete esté impreso en dirhames o nairas.
- Considerar un espacio en blanco (`min_amount`) en una tabla nacional como un error de análisis (parse failure), y no como una información sobre el salario que falta.
- Eliminar los símbolos `min_salary` en las secciones referentes a los mercados del dólar, el euro y la libra esterlina, y clasificar los resultados según la puntuación obtenida.

## Idioma

Los títulos de los empleos en un país se expresan en su propio lenguaje. Sweepy relaciona 42 países con nueve idiomas locales:

| Idioma local | Países | Título de ejemplo |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | Aún no hay bloque local. |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

Los bloques locales abarcan 17 sectores en `en-GB` y tres en `en-CA` (en los índices 25, 31 y 53). El español incluye cinco sectores (en los índices 15, 29, 41, 43 y 53). El francés, alemán, portugués, sueco y neerlandés incluyen cuatro sectores cada uno (en los índices 15, 41, 43 y 53). El italiano no incluye ningún sector.

- Un título local cuesta una solicitud. Cada bloque separa los títulos de tipo `search` de los títulos de tipo `match` (que aumentan el reconocimiento del producto sin necesidad de realizar ninguna solicitud adicional). Por defecto, el valor `search.max_locale_queries` limita el número de solicitudes a cuatro; el valor `0`, por su parte, envía todos los títulos locales disponibles. Posteriormente, un perfil de ventas de Madrid solicita cuatro títulos en español y reconoce el resto.
- **`search.locale` anula la configuración del país.** Un perfil de Madrid que establece `en-GB` mantiene las opciones por defecto en inglés.
- **Mapas italianos, pero sin bloques de información.** Activa el marcador `locale: "it"` cuando la lista de archivos del sector contenga títulos en italiano; hasta entonces, se muestra la lista en inglés.

Los filtros se mantienen en inglés. `shifts`, `schedules`, `credentials_required` y `credentials_excluded` corresponden a palabras en inglés; por lo tanto, `jornada completa` nunca corresponde con `full-time`, y `turno de noche` nunca corresponde con `night`. Deje todos estos campos vacíos en un mercado de habla inglesa, o escriba los términos que realmente se utilizan en los anuncios locales.

Un currículo escrito en inglés obtiene una puntuación baja en un anuncio publicado en un idioma local. La coincidencia de palabras clave es importante para la evaluación; un anuncio en español comparte pocas palabras clave en común con un currículo en inglés. En ese caso, considere esa puntuación como una señal de clasificación.

## Distancias y nombres de lugares

- **`radius_km`** realiza una búsqueda en el directorio de datos (gazetteer). **`data/geo/cities.csv`** enumera 34.255 ciudades con una población de 15.000 personas o más, ubicadas en 244 países; dicha información también se incluye en el proceso de pago (checkout).
- Un pequeño pueblo puede no ser suficiente para obtener la información necesaria. GeoNames solo cubre áreas con hasta 15,000 habitantes; por lo tanto, debe utilizarse el nombre de la ciudad más cercana y ampliarse el radio de búsqueda.
- **La unidad de medida depende del país.** Un perfil de los Estados Unidos utiliza por defecto las millas como unidad de medida, mientras que en todos los demás países se utilizan los kilómetros. `search.radius_unit` anula este ajuste predeterminado.
- Un código postal requiere una tabla de países, que debe generarse una vez. El proceso de pago incluye la tabla correspondiente a los Estados Unidos. Ejecute `python tools/fetch_geo_data.py --postal GB` para el Reino Unido o `--postal DE` para Alemania; a continuación, se lee `data/geo/postal/GB.csv` sin necesidad de cambiar ningún perfil. Si un código postal no está incluido en dicha tabla, o si un país no tiene una tabla asociada, se utiliza como alternativa un radio de búsqueda alrededor de la ciudad en lugar de descartar toda esa área.
- Una ciudad con nombre delimita el territorio de un país. `locations: ["Hong Kong"]` mantiene Hong Kong y Kowloon, pero excluye Londres y Nueva York.
- **Los acentos se mantienen.** `São Paulo` corresponde con `Sao Paulo`, y `Köln` corresponde con `Koln`. Un nombre traducido debe mantener la misma forma que en los archivos de referencia (gazetteer): `Munich` es la opción correcta; `München` no lo es.

## Tiempo

`export.timezone` establece la configuración horaria para los nombres de los informes. Por defecto, utiliza `local`; también se pueden especificar una zona horaria (`UTC`) como `Europe/Berlin` o un desfase horario (`+01:00`). Un valor incorrecto hará que el proceso fracase antes de que comience la recopilación de datos.

Sweepy no tiene en cuenta los días festivos públicos, los fines de semana locales ni las horas de negocio. Una búsqueda realizada a las 03:00 hora local consulta los mismos tableros de información.

## Curiosidades del consejo nacional

| Tablero | Mercado | Curiosidad |
|---|---|---|
| `reed` | Gran Bretaña | 27 tarjetas por página que muestran el rango salarial y la ciudad correspondiente. |
| `ba` | Alemania | Lista los puestos de trabajo que los empleadores informan a la agencia. El contenido principal proviene de una segunda solicitud. |
| `jobtech` | Suecia | La API de búsqueda pública que incluye campos estructurados para el tipo de pago y la ciudad. |
| `mcf` | Singapur | La legislación de Singapur exige un sistema de pago estructurado. Cada respuesta tiene un tamaño de 253 KB y puede tardar 13 segundos en ser procesada. |
| `bayt` | Emiratos Árabes Unidos | 30 tarjetas por página, 22 segundos para responder. El tablero establece un tiempo límite de 45 segundos. |
| `jobbank`, `talentca` | Canadá | Juntas federales y comerciales; 25 y 20 tarjetas por página |
| `elempleo`, `empregos` | Colombia, Brasil | 20 tarjetas por página; cada una con el nombre del empleador. |
| `mjm:ng`, `mjm:ke`, `mjm:za` | Nigeria, Kenia, Sudáfrica | Un lector en tres dispositivos; los precios se indican en naira, chelines y rand. |
| `cj`, `tnj` | Sudáfrica, Túnez | Rangos de moneda (rand) y tarjetas en idioma francés |
| `jbm:gh`, `jbm:ng`, `jwk` | Ghana, Nigeria, Kenia | La fila de insignias muestra la ciudad, el tipo de empleo y el salario. |
| `jobswa`, `qldjob` | Australia Occidental, Queensland | Juntas estatales. Una búsqueda fuera de esos estados las ignora. |
| `ethical`, `nzgovt` | Australia, Nueva Zelanda | Juntas nacionales para los sectores sin ánimo de lucro y público |
| `eluta`, `alberta` | Canadá, Alberta | Eluta muestra una tarifa por hora como `/hr` y una cifra anual sin sufijo, así que la magnitud es la unidad. Alberta es la junta provincial: solo responde ante `AB`, y no aparece ningún nombre de empresa porque la provincia es la empresa |
| `bandana` | Estados Unidos | Un índice que da prioridad a los resultados locales y que responde a un rectángulo delimitador, no a un nombre de lugar. Sus filas no tienen título, así que cada consulta lee hasta doce páginas de indexación. Si no puede localizar una ciudad, no muestra nada, en lugar de mostrar resultados de cualquier lugar de EE. UU. |

`jobswa` y `ethical` se corresponden una palabra a la vez. Ambos indican el valor de `head_word: true`; por lo tanto, una búsqueda realizada con `Shop Assistant` busca por `shop` y muestra ese resultado. Un perfil que establece el valor de `sources.locale_boards.queries` anula esta configuración y envía exactamente lo que ha sido ingresado.

`jobswa`, `mcf` y `bayt` rechazan una solicitud sencilla. `jobswa` envía cinco campos ocultos y devuelve un “Turbo Stream”. `mcf` requiere un tiempo de espera largo (“timeout”), y `bayt` necesita 45 segundos para procesarse. Cada componente maneja su propio caso de forma independiente; si un componente devuelve un resultado incorrecto, se genera un error específico en lugar de indicar que el mercado está vacío.

## Lo que Sweepy no puede hacer en el extranjero

- **Sin filtro de visa ni autorización laboral.** Sweepy lee lo que indica el anuncio y no conoce si tienes derecho a trabajar en ese país.
- **No se realiza conversión de divisas.** Se aplica un umbral fijo para una moneda en particular, mientras que los rangos de otra moneda no se incluyen en el cálculo comparativo.
- **No hay conversión de moneda para el piso.** En una tarjeta aparece tu dinero junto al de la publicación, pero `min_salary` Sigue comparando cifras en una moneda, y el rango en la otra queda fuera de la comparación. Te informo de que...
- **No hay equivalencia de credenciales.** `credentials_required` corresponde a palabras, no a licencias. `C+E` no coincide con `CDL-A`.
- **No hay paneles de control detrás de un “muro de bots”**. SEEK, CareerOne, I Work for New South Wales, NEOGOV, hh.ru, Wuzzuf… y el resto están excluidos por diseño.

## Lea el registro de actividad después de la primera ejecución

El registro (log) muestra una de estas líneas cuando cambia la ruta (routing).

```text title="Líneas de registro que mencionan una decisión relativa al ajuste cultural/localización (locale)."
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- La primera línea informa sobre los paneles de búsqueda disponibles en el mercado. Una configuración implícita del sistema ATS permite utilizar paneles nacionales específicos para el país de búsqueda. Un perfil que contenga una lista explícita de opciones (`sources.enabled`) puede ayudar a restringir la selección mediante otras opciones (`sources.locale_boards`) y nombres específicos (`sites`).
- El segundo resultado indica que el sistema de registro (log) nunca encontró información sobre ese país; por lo tanto, se debe escribir el nombre del país junto con el lugar correspondiente.
- El término “tercero” se refiere a un estado en el que una junta estatal tiene jurisdicción; Sweepy omite ese estado al procesar la información.
- El número 4 indica que el idioma del título aún no ha sido definido; por lo tanto, se envían títulos en inglés.

A continuación, lea las [fuentes y plataformas de Sweepy](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md) para obtener la lista completa de servicios, o los [informes sobre puntuación y límites](https://pvega62.github.io/software/es/docs/sweepy/guides/scoring-and-limits.md) para saber qué porcentaje mide cada indicador.
