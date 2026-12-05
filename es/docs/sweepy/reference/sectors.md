# Sectores laborales

> Elige un grupo principal de Clasificación Ocupacional Estándar (SOC) en lugar de redactar una lista de títulos, y consulta las consultas, los nombres de roles y los filtros que proporciona cada sector.

Un sector es un archivo en `data/sectors/`, estructurado según un grupo principal de Clasificación Ocupacional Estándar (SOC). Nombrar un sector sustituye una lista de títulos escrita a mano por una lista curada. El archivo proporciona las consultas de búsqueda y los nombres de roles que reconocen una publicación, además de los títulos que deben excluirse. También enumera las credenciales que espera un campo y las variantes en idioma local.

Sweepy incluye 23 sectores: 190 consultas de búsqueda y 1,005 nombres de roles reconocidos.

## Campos del archivo de sector

| Campo | Qué se convierte en | Ejemplo (sector 53) |
|:------|:----------------|:--------------------|
| `titles` | Las consultas enviadas a un tablón | `warehouse manager`, `logistics manager`, `fleet manager` |
| `aliases` | Nombres de roles adicionales acotados a un título canónico | `warehouse manager` también coincide con `distribution supervisor`, `fulfillment manager` |
| `exclude_titles` | Títulos similares que corresponden a un empleo distinto | `product manager`, `project manager`, `case manager` |
| `locales` | Títulos de búsqueda y coincidencia en idioma local | `es`: `jefe de almacén` |
| `credentials` | Palabras de credencial que espera un campo | `forklift certification`, `OSHA 30`, `CDL-A` |
| `shifts` | Desplazar las palabras que utiliza un campo | `1st shift`, `overnight`, `rotating shift` |
| `coverage` | Cuánto reclutamiento ocurre en la web abierta | `high` |
| `notes` | Un párrafo sobre qué esperar | Las agencias de empleo y los 3PL publican a través de SmartRecruiters y Workable |

Los alias permanecen dentro de su propio título. Un alias de almacén no puede ampliar una búsqueda de enfermería. Sweepy almacena los alias en un mapa claveado por el título canónico.

## El catálogo

| Código | Sector | Cobertura | Consultas | Reconocidos | Bloques locales |
|:-----|:-------|:---------|--------:|-----------:|:-------------|
| `11` | Gestión | alta | 8 | 42 | ninguno |
| `13` | Operaciones empresariales y financieras | alta | 9 | 51 | `en-GB` |
| `15` | Informática y matemáticas | alta | 9 | 53 | `de`, `es`, `fr`, `nl`, `pt`, `sv` |
| `17` | Arquitectura e ingeniería | media | 9 | 46 | ninguno |
| `19` | Ciencias de la vida, físicas y sociales | media | 9 | 47 | ninguno |
| `21` | Servicio comunitario y social | media | 8 | 49 | `en-GB` |
| `23` | Legal | bajo | 7 | 32 | `en-GB` |
| `25` | Instrucción Educativa y Biblioteca | medio | 9 | 47 | `en-CA`, `en-GB` |
| `27` | Artes, Diseño, Entretenimiento, Deportes y Medios | alto | 9 | 53 | ninguno |
| `29` | Profesionales de la Salud y Técnico | alto | 9 | 52 | `en-GB`, `es` |
| `31` | Apoyo en Salud | alto | 8 | 44 | `en-CA`, `en-GB` |
| `33` | Servicio de Protección | medio | 8 | 41 | `en-GB` |
| `35` | Preparación y Servicio de Alimentos Relacionado | alto | 9 | 47 | `en-GB` |
| `37` | Limpieza y Mantenimiento de Edificios e Instalaciones | medio | 8 | 38 | `en-GB` |
| `39` | Cuidado Personal y Servicio | medio | 9 | 43 | `en-GB` |
| `41` | Ventas y Relacionado | alto | 8 | 45 | `de`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `43` | Apoyo de Oficina y Administrativo | alto | 8 | 45 | `de`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `45` | Agricultura, Pesca y Silvicultura | bajo | 8 | 39 | `en-GB` |
| `47` | Construcción y Extracción | bajo | 9 | 46 | `en-GB` |
| `49` | Instalación, Mantenimiento y Reparación | medio | 8 | 42 | `en-GB` |
| `51` | Producción | medio | 8 | 46 | `en-GB` |
| `53` | Transporte y Movimiento de Materiales | alto | 7 | 37 | `de`, `en-CA`, `en-GB`, `es`, `fr`, `nl`, `pt`, `sv` |
| `55` | Específico Militar | bajo | 6 | 32 | ninguno |

Totales: 23 sectores, 190 consultas, 1,005 nombres de roles reconocidos tras la deduplicación intersectorial. La columna Reconocidos suma 1,017 porque doce duplicados se fusionan a nivel del catálogo. La cobertura `high` aplica a diez sectores, `medium` a nueve, y `low` a cuatro.

## Desde la selección de sector hasta las consultas

Un sector proporciona dos listas de títulos, y cada lista realiza una función distinta:

- **Las consultas consumen solicitudes.** Un motor de consultas envía una solicitud por título, por ubicación, por tablero.
- **Los nombres de roles reconocidos son gratuitos.** Cada lector de tableros devuelve sus publicaciones, y la lista de reconocimiento determina cuáles de ellas puntúan.

El sector 53 muestra la brecha: 7 consultas y 37 nombres de roles reconocidos. Sweepy solicita siete palabras y aun así coincide con una publicación titulada `distribution supervisor`.

El presupuesto de consultas recorta la primera lista, nunca la segunda:

```text
  * Query budget: 12 of 190 titles go to the search engines; the other 178 still recognize board postings.
```

`search.max_queries` tiene como valor predeterminado 12 y `search.max_query_pairs` tiene como valor predeterminado 12, lo que limita títulos por ubicaciones. Los 23 sectores en conjunto alcanzan el límite, por lo que un barrido que selecciona todo envía 12 consultas y reconoce 1,005 nombres de roles.

## Apilamiento de sectores

`search.sectors` acepta una lista, por lo que los campos relacionados se apilan:

```yaml title="profiles/warehouse_ops.yaml"
search:
  sectors: ["53", "51"]
```

El apilamiento sigue dos reglas:

- **Los duplicados se fusionan.** Un título que aparece en dos sectores se convierte en una sola consulta.
- **Sweepy elimina una exclusión cuando otro sector seleccionado incluye ese título.** El sector 53 excluye `case manager` como un puesto diferente, mientras que el sector 21 lo desea. Seleccionar ambos mantiene a los gestores de casos de trabajo social, porque `_prune_excludes` elimina una exclusión cuando un título deseado coincide con él.

El mismo recorte se aplica a `search.exclude_titles`, por lo que una exclusión escrita a mano no puede eliminar el propio título de un sector.

## Títulos locales

Un bloque de localización almacena dos listas por cada título canónico:

| Clave | Qué hace |
|:----|:-------------|
| `search` | El título local se convierte en una consulta, dentro del presupuesto de `max_locale_queries` |
| `match` | El título local se une a la lista de reconocimiento, sin tener consulta propia |

El país del perfil selecciona el bloque, y `search.locale` lo sobrescribe. Un perfil de ventas `GB` envía `sales assistant`, `sales advisor` y `sales executive` como consultas y alcanza 46 títulos reconocidos. Un perfil `ES` reconoce 54 títulos y pone en cola siete consultas en español, cuatro de las cuales coinciden con la `max_locale_queries` predeterminada.

El italiano se asigna a dos países, y aún no hay un bloque italiano para ningún sector. Un perfil italiano ejecuta los canónicos en inglés. [Precauciones de idioma](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) cubren el resto de la ruta.

## Credenciales y turnos

Un sector enumera las palabras de credencial y de turno que utiliza un campo. Los filtros provienen de las listas propias del perfil `shifts`, `credentials_required` y `credentials_excluded`:

```yaml title="profiles/warehouse_ops.yaml"
search:
  sectors: ["53"]
  shifts: [first, second]
  credentials_excluded: [CDL-A]
```

- **El sector propone, el perfil decide.** El sector 53 enumera seis palabras de turno y seis palabras de credencial, y Sweepy filtra cuando el perfil establece una.
- **Un filtro que vaciaría el barrido se retira y lo indica.** La ejecución continúa con el filtro desactivado.
- **Los filtros son en inglés.** `jornada completa` no coincide con `full-time`, así que deja los filtros vacíos fuera de un mercado en inglés.

## Cobertura

La etiqueta `coverage` mide qué proporción de la contratación de un campo aparece en un punto final abierto:

| Etiqueta | Significado | Sectores |
|:------|:--------|:--------|
| `high` | La mayoría de los puestos se publican en un tablón que lee Sweepy | 11, 13, 15, 27, 29, 31, 35, 41, 43, 53 |
| `medium` | Se publican puestos de supervisión y de oficina. El trabajo por hora a menudo no | 17, 19, 21, 25, 33, 37, 39, 49, 51 |
| `low` | La mayor parte de las contrataciones se realizan mediante referidos, sindicatos o un proceso en papel | 23, 45, 47, 55 |

Un sector `low` sigue devolviendo ofertas. Devuelve menos, y un resultado silencioso dice más sobre el campo que sobre la búsqueda. El trabajo legal y los puestos militares obtienen `low` porque las empresas reclutan por red y las fuerzas armadas reclutan a través de su propio canal.

## Configurarlo

Establece un sector en el perfil:

```yaml title="profiles/paralegal_nyc.yaml"
search:
  sectors: ["23"]
  titles: ["paralegal", "legal assistant"]   # optional, stacks on top
  location: "New York, NY"
  max_queries: 12
```

O sobrescribe un perfil desde la terminal:

```powershell title="Terminal"
sweepy --sector 53 --location "Newark, NJ" --radius 25 --radius-unit mi
sweepy --sector 41,43 --locations "London, UK" --nationwide
```

`--sector` acepta un código, una lista separada por comas o `all`. El asistente de configuración recopila títulos en su lugar, así que añade `sectors` al perfil que escribe cuando quieras el catálogo.

## Generar un perfil a partir de un sector

`tools/make_sector_profile.py` lee un archivo de sector y comprueba los tablones de empleadores que enumeras. Luego escribe un perfil con la misma estructura que `profiles/warehouse_ops.yaml`:

```powershell title="Terminal"
python tools/make_sector_profile.py --sector 29 --name "Healthcare" `
  --location "New York, NY" --zip 10029 --radius 20 `
  --companies "Mount Sinai" "Northwell Health" --out profiles/healthcare.yaml
```

| Bandera | Qué hace |
|:-----|:-------------|
| `--sector` | Un código o una lista separada por comas |
| `--companies` | Nombres de empleadores consultados en cada punto final de tablón público, en paralelo |
| `--workers` | Consultas en paralelo, valor predeterminado 8 |
| `--verify` | Lee una página en vivo e informa los recuentos |
| `--out` | Escribe el perfil. Lo imprime si se omite |

Una empresa sin junta directiva confirmada pasa a una lista no verificada y queda fuera del archivo. Un perfil nunca incluye una suposición.

## Límites

- **Un sector es un punto de partida.** Añade `titles` para las palabras de nicho que utiliza tu mercado, ya que un sector abarca todo un grupo SOC.
- **Las etiquetas de cobertura no miden tu adecuación.** Un sector `high` devuelve más publicaciones, no mejores. La puntuación decide la adecuación.
- **Ningún sector sustituye un currículum.** El porcentaje de coincidencia sigue procediendo de la superposición de palabras clave, y un sector determina qué publicaciones entran en la comparación.
- **Los bloques locales se retrasan respecto al catálogo.** El italiano no tiene ninguno, aunque dos países se asignan a él.
