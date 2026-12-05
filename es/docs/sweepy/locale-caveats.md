# ¿Puedes confiar en un resultado de Sweepy fuera de EE. UU.?

> Dirige un barrido a Londres, Lagos o San Francisco de Macorís, y luego revisa qué omite, interpreta erróneamente o nunca recibe el motor antes de confiar en un resultado.

Sweepy lee un lugar en cualquier parte del mundo. Esta página abarca los ajustes que dirigen un barrido hacia un mercado local, y los límites que delimitan lo que puedes confiar.

La guía de Alex se mantiene en Nueva York. Lee esta página cuando tu búsqueda se realice en Londres, Berlín, Lagos, São Paulo o en cualquier otro lugar fuera de los Estados Unidos.

## Lista de verificación antes de tu primer barrido en el extranjero

Consulta cada valor predeterminado y cada tipo en la [referencia de configuración](https://pvega62.github.io/software/es/docs/sweepy/reference/configuration-reference.md).

| Ajuste | Ejemplo | Qué modifica |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | El sitio de Indeed, las líneas semilla, la puerta de entrada por país y el idioma del título |
| `search.location` | `"London, UK"` | Resuelve la ciudad y el país cuando `country` queda fuera |
| `search.radius_km` | `40` | Distancia. El proceso de pago incluye una tabla postal solo para los Estados Unidos |
| `search.min_salary` | `45000` | El piso, leído en la moneda del país del perfil |
| `search.locale` | `"en-GB"` | Títulos de empleo locales, o los canónicos en inglés |
| `sources.locale_boards.enabled` | `true` | La junta nacional de ese país, desactivada por defecto |
| `export.timezone` | `"Europe/London"` | La marca horaria en los nombres de los informes |

Un perfil breve que establece los siete:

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

Una publicación que enumera un país distinto al tuyo nunca coincide, sea cual sea su lugar de trabajo. Un perfil de Nueva York deja de recibir `Toronto, Canada (Remote)` y `Remote - EMEA`.

- **La evidencia decide un nombre ambiguo.** `Berlin, CT`, `Hamburg, PA` y `Toronto, OH` permanecen estadounidenses. `Berlin, Germany` y `Toronto, Canada` resuelven en el extranjero.
- **Un país en blanco deja la puerta desactivada.** `location: London` coincide con Londres, Ontario tanto como con Londres, Inglaterra, por lo que Sweepy conserva cada publicación y consulta el sitio estadounidense de Indeed. Escribe `London, UK` o configura `country: GB`, y el registro imprime esa corrección.
- **`unknown_location` decide lo ilegible.** `keep`, el valor predeterminado, retiene una publicación cuyo lugar Sweepy no puede analizar. `drop` la descarta.
- **Un nombre de país funciona en lugar de un código.** `country: "United Kingdom"` llega a `GB`.

## Cobertura de juntas por país

| Fuente | Alcance fuera de los Estados Unidos |
|:-------|:-------------------------------|
| Indeed, mediante JobSpy | Un sitio por país para 71 de los 252 países |
| Glassdoor, ZipRecruiter | Solo Estados Unidos. Una exploración en el extranjero omite ambos |
| Adzuna | 19 países bajo una única credencial gratuita |
| USAJobs | Solo Estados Unidos |
| Jooble, Findwork | Cualquier país |
| Lectores ATS nativos | 36 semillas verificadas de Workday, además de semillas con etiqueta de país en los otros nueve lectores |
| Computrabajo | 18 países de América Latina |
| Juntas nacionales | 21 juntas en 15 países, incluidas dos juntas estatales australianas |

Un país sin ruta de Indeed pierde Indeed, Glassdoor y ZipRecruiter. La exploración registra la brecha en `skipped_sources` en lugar de informar un mercado vacío. República Dominicana, Laos, Malí y Rusia no tienen sitio de Indeed, junto con otros 177.

Fuera de sus 19 países, Sweepy omite Adzuna y registra `no site for NG`. No recurre al índice estadounidense.

## Moneda

Sweepy lee `search.min_salary` en la moneda de tu país. Sweepy no incluye tipos de cambio, porque un tipo agrupado se vuelve obsoleto y luego oculta empleos reales. Una oferta publicada en otra moneda pasa el umbral sin modificarse.

El analizador de pagos acepta menos formatos que los tableros:

| Texto de publicación | Lo que almacena Sweepy |
|---|---|
| `$85,000 - $110,000 a year` | `85000 USD` / `110000 USD` |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | ningún pago en absoluto |
| `R$ 8.000 - R$ 12.000 por mes` | ningún pago en absoluto |
| `45.000 € - 55.000 €` | ningún pago en absoluto |

El analizador lee tres símbolos y cinco códigos: `$`, `€`, `£`, USD, EUR, GBP, CAD y AUD. Cualquier otro caso recurre a `USD`, y el texto ilegible deja un espacio en blanco.

Un punto como separador de miles lo invalida. `45.000 €` se interpreta como el número flotante `45.0`, por lo que el rango colapsa y Sweepy almacena un valor en blanco. Las publicaciones en alemán, neerlandés, italiano y portugués redactan el salario de esa manera. Esos cuatro mercados muestran con mayor frecuencia una columna en blanco. Una cantidad en euros con comas funciona.

Qué hacer hasta que el analizador se amplíe:

- Leer la columna `currency` antes de confiar en un suelo. Una tarjeta de Dubái o Lagos puede indicar `USD` cuando el tablero imprimió dirhams o nairas.
- Tratar un valor en blanco `min_amount` en un tablero nacional como un fallo de análisis, no como un salario faltante.
- Descartar `min_salary` fuera de los mercados del dólar, el euro y la libra, y ordenar por puntuación en su lugar.

## Idioma

Los títulos de empleo de un país llegan en sus propias palabras. Sweepy mapea 42 países a nueve localizaciones:

| Localización | Países | Ejemplo de título |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | Todavía no hay bloque local |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

Los bloques locales cubren 17 sectores en `en-GB` y tres en `en-CA`, en las posiciones 25, 31 y 53. El español tiene cinco, en las posiciones 15, 29, 41, 43 y 53. El francés, alemán, portugués, sueco y neerlandés tienen cuatro cada uno, en las posiciones 15, 41, 43 y 53. El italiano no tiene ninguno.

- **Un título local cuesta una solicitud.** Cada bloque separa los títulos de `search`, que se convierten en solicitudes, de los títulos de `match`, que amplían el reconocimiento sin gastar una solicitud. `search.max_locale_queries` limita las solicitudes a cuatro por defecto, y `0` envía cada título local. Un perfil de ventas de Madrid solicita entonces cuatro títulos en español y reconoce el resto.
- **`search.locale` sobrescribe el país.** Un perfil de Madrid que establece `en-GB` mantiene los canónicos en inglés.
- **El italiano mapea pero no tiene bloques.** Establece `locale: "it"` una vez que la lista de archivos del sector incluya títulos en italiano. Hasta entonces se ejecuta la lista en inglés.

Los filtros permanecen en inglés. `shifts`, `schedules`, `credentials_required` y `credentials_excluded` coinciden con palabras en inglés, por lo que `jornada completa` nunca coincide con `full-time` y `turno de noche` nunca coincide con `night`. Deja vacíos los cuatro fuera de un mercado en inglés, o escribe los términos que realmente usan las publicaciones locales.

Un currículum escrito en inglés obtiene una puntuación baja en una publicación en idioma local. La superposición de palabras clave compara palabras, y una publicación en español comparte pocas con un currículum en inglés. En ese caso, interpreta la puntuación como una señal de clasificación.

## Distancia y nombres de lugares

- **`radius_km` se expande a través del gazetteer.** `data/geo/cities.csv` enumera 34,255 ciudades de 15,000 habitantes o más en 244 países, y el checkout lo incluye.
- **Un pueblo pequeño puede no resolverse.** GeoNames se detiene en 15,000 habitantes, así que nombra la ciudad más cercana y amplía el radio.
- **La unidad sigue al país.** Un perfil de Estados Unidos usa millas como valor predeterminado, y todos los demás países usan kilómetros como valor predeterminado. `search.radius_unit` anula cualquiera de estos valores predeterminados.
- **Un código postal necesita su tabla de países, construida una sola vez.** El checkout incluye la tabla de Estados Unidos. Ejecuta `python tools/fetch_geo_data.py --postal GB` para Gran Bretaña o `--postal DE` para Alemania. Luego el barrido lee `data/geo/postal/GB.csv` sin cambiar el perfil. Un código que falte en esa tabla, o un país sin tabla, recurre a un radio alrededor de la ciudad en lugar de descartar el área.
- **Una ciudad nombrada limita el país.** `locations: ["Hong Kong"]` mantiene Hong Kong y Kowloon, y descarta Londres y Nueva York.
- **Los acentos se agrupan.** `São Paulo` coincide con `Sao Paulo`, y `Köln` coincide con `Koln`. Un nombre traducido debe tener la forma de los archivos del gazetteer: `Munich` se resuelve, `München` no.

## Tiempo

`export.timezone` configura la hora en los nombres de archivo de los informes. Acepta `local` por defecto, `UTC`, una zona IANA como `Europe/Berlin`, o un desfase como `+01:00`. Un valor incorrecto provoca un fallo antes de que comience el raspado.

Sweepy no modela días festivos públicos, fines de semana locales ni horarios comerciales. Un barrido a las 03:00 hora local consulta los mismos tableros.

## Peculiaridades de los tableros nacionales

| Tablero | Mercado | Peculiaridad |
|---|---|---|
| `reed` | Gran Bretaña | 27 tarjetas por página con el rango de pago y la ciudad |
| `ba` | Alemania | Lista las vacantes que los empleadores informan a la agencia. El cuerpo proviene de una segunda solicitud |
| `jobtech` | Suecia | La API pública de búsqueda con tipo de salario y municipio como campos estructurados |
| `mcf` | Singapur | La legislación de Singapur exige el salario estructurado. Cada respuesta ocupa 253 KB y puede tardar 13 segundos |
| `bayt` | Emiratos Árabes Unidos | 30 tarjetas por página, 22 segundos por respuesta. El tablero declara un tiempo de espera de 45 segundos |
| `jobbank`, `talentca` | Canadá | Juntas federales y comerciales con 25 y 20 tarjetas por página |
| `elempleo`, `empregos` | Colombia, Brasil | 20 tarjetas por página, cada una con el nombre del empleador |
| `mjm:ng`, `mjm:ke`, `mjm:za` | Nigeria, Kenia, Sudáfrica | Un lector en tres hosts, con precios en naira, chelines y rand |
| `cj`, `tnj` | Sudáfrica, Túnez | Rangos de rand y tarjetas en francés |
| `jbm:gh`, `jbm:ng`, `jwk` | Ghana, Nigeria, Kenia | La fila de insignias lista el municipio, el tipo de empleo y el salario |
| `jobswa`, `qldjob` | Australia Occidental, Queensland | Tablones estatales. Una búsqueda fuera de ese estado los omite |
| `ethical`, `nzgovt` | Australia, Nueva Zelanda | Juntas nacionales para los sectores sin fines de lucro y público |

`jobswa` y `ethical` coinciden una palabra a la vez. Ambos declaran `head_word: true`, por lo que una búsqueda `Shop Assistant` solicita `shop` y conserva el resultado. Un perfil que establece `sources.locale_boards.queries` anula eso y envía exactamente lo que escribió.

`jobswa`, `mcf` y `bayt` rechazan una solicitud sin formato. `jobswa` envía cinco campos ocultos y devuelve un Turbo Stream. `mcf` necesita un tiempo de espera largo, y `bayt` necesita 45 segundos. Cada lector maneja su propio caso, y un tablón que devuelve una comprobación de bot genera un error con nombre en lugar de informar un mercado vacío.

## Qué no puede hacer Sweepy en el extranjero

- **Sin filtro de visado ni de autorización laboral.** Sweepy lee lo que dice la publicación y no conoce tu derecho a trabajar.
- **Sin conversión de moneda.** Un piso se aplica a una moneda, y un rango en otra queda fuera de la comparación.
- **Sin puntuación en idioma local.** Un currículum en inglés obtiene una puntuación baja en una publicación en otro idioma.
- **Sin equivalencia de credenciales.** `credentials_required` compara palabras, no licencias. `C+E` no coincide con `CDL-A`.
- **Sin tablón tras un muro de bots.** SEEK, CareerOne, I Work for New South Wales, NEOGOV, hh.ru, Wuzzuf y el resto quedan excluidos por diseño.

## Lee el registro después de la primera ejecución

El registro imprime una de estas líneas cuando cambia la ruta:

```text title="Registrar líneas de registro que especifiquen una decisión de configuración regional"
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- La primera línea informa del tablón que tiene tu mercado mientras el bloque está desactivado.
- La segunda significa que el registro nunca encontró un país. Escribe el país junto con el lugar.
- La tercera significa que un tablón estatal cubre un estado diferente. Sweepy omite ese tablón.
- El cuarto significa que el idioma del título aún no tiene palabras. El barrido envía títulos en inglés.

A continuación, consulta [Fuentes y plataformas de Sweepy](https://pvega62.github.io/software/es/docs/sweepy/reference/sources-and-platforms.md) para obtener la lista completa de tableros, o [Puntuación y límites](https://pvega62.github.io/software/es/docs/sweepy/guides/scoring-and-limits.md) para saber qué mide un porcentaje.
