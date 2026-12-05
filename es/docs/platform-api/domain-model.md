# Modelo de dominio de Blüdhaven Pets

> Relaciones entre entidades principales, seguimiento mediante microchips obligatorio, cuarentena veterinaria y ciclos de vida relacionados con las transiciones de estado para los animales de compañía en Blüdhaven Pets.

La plataforma Blüdhaven Pets coordina la admisión de animales de compañía, la obtención de licencias municipales obligatorias, los controles de salud veterinaria, así como el inventario minorista a través de tres sucursales físicas y un catálogo de adopciones en línea.

:::note[Descripción general de la arquitectura]

Este documento especifica la lógica empresarial, las máquinas de estados y las invariantes regulatorias que subyacen al contrato Blüdhaven Pets OpenAPI 3.1.

:::

## Entidades principales

**Diagrama**

```mermaid
flowchart TD
    Branch["Sucursal minorista"] --> Animal["Animal"]
    Animal <--> Health["Historial médico"]
    Animal <--> Hold["Retención de adopción"]
    Animal --> Inventory["Inventario"]
    Hold --> Applicant["Solicitante"]
```

**ASCII**

```text
                      +-------------------+
                      |   Retail Branch   |
                      +-------------------+
                                |
                                v
+------------------+     +-------------------+     +--------------------+
|  Health Record   |<--->|       Animal      |<--->|   Adoption Hold    |
+------------------+     +-------------------+     +--------------------+
                                |                            |
                                v                            v
                         +-------------------+     +--------------------+
                         |     Inventory     |     |     Applicant      |
                         +-------------------+     +--------------------+
```

### Sucursal \{#branch\}

Hay tres instalaciones que prestan servicios en Blüdhaven; sus identificadores están definidos en el enumenador `BranchId`. Cada registro de admisión, solicitud de adopción o orden de suministro corresponde a una de estas sucursales.

| Campo | Tipo | Restricción | Descripción |
|---|---|---|---|
| `id` | cadena_de_caracteres | `BranchId` | `loc_harbor_04`, `loc_downtown_01` o `loc_westend_08` |
| `name` | cadena_de_caracteres | – | Nombre comercial de la instalación. |
| `kind` | cadena_de_caracteres | enumenador | `intake`, `retail` o `transitional` |
| `city` | cadena de texto | - | Municipio al que sirve la instalación. |
| `address` | cadena de texto | - | Dirección postal para las visitas de los clientes. |
| `phone` | cadena_de_caracteres | `+1` código_país | Número de la recepción. |
| `services` | arreglo de cadenas de texto | Texto libre | Servicios reservables, como `spay-neuter`. |

### Animal

La entidad central que sigue el rastro de un animal de compañía a lo largo de los procesos de admisión, atención veterinaria y adopción.

| Campo | Tipo | Restricción | Descripción |
|---|---|---|---|
| `id` | cadena de texto | Prefijo `pet_` | Identificador único de la plataforma. |
| `name` | cadena de texto | Máximo 60 caracteres | Nombre asignado al animal. |
| `species` | cadena de texto | Lista desplegable | Valores permitidos: `dog`, `cat`, `rabbit`, `bird` o `small_mammal`. |
| `breed` | cadena de texto | Máximo 100 caracteres | Raza principal reconocida o linaje mixto. |
| `age_months` | entero | 0 o mayor | Edad en meses al momento de la admisión. |
| `sex` | cadena_de_caracteres | Enumeración | `male` o `female`. |
| `weight_kg` | número | Flotante | Peso corporal en kilogramos en el último examen. |
| `microchip_id` | cadena_de_caracteres | Exactamente 15 dígitos | Identificador de microchip conforme a las normas ISO 11784 y 11785. |
| `status` | cadena_de_caracteres | enum | Etapa del estado maquinista. |
| `intake_branch_id` | cadena_de_caracteres | `BranchId` enum | Instalación de origen (entre las tres disponibles en [Sucursal](#branch)). |
| `intake_date` | cadena_de_caracteres | ISO 8601 | Hora oficial de entrega o admisión del animal. |
| `adoption_fee_cents` | entero | Centavos | Tarifa de admisión; la sucursal de Harbor cobra 15000 centavos ($150) por cada perro. |
| `temperament_tags` | arreglo_de_cadenas_de_caracteres | texto_libre | Características según las cuales se filtran los registros de retención, como `good-with-cats`. |
| `health_record` | objeto | `AnimalHealthRecord` | Registro clínico detallado del animal. |
| `photo_urls` | arreglo_de URI | URL absolutos | Imágenes de la galería servidas desde el servidor de medios. |

### Registro de salud

Almacena evaluaciones clínicas, registros de inmunización regulatorios y hitos obligatorios de cuarentena.

| Campo | Tipo | Restricción | Descripción |
|---|---|---|---|
| `rabies_tag_number` | cadena de texto | Formato `RB-YYYY-XXXX` | Código obligatorio del certificado municipal para las vacunaciones contra la rabia. |
| `rabies_expiration_date` | cadena de texto | ISO 8601; obligatorio | Fecha de vencimiento del certificado contra la rabia. Una fecha vencida impide el procedimiento de retención del animal. |
| `spay_neuter_certified` | booleano | Obligatorio | Requisito legal para la finalización del proceso de adopción según el código municipal. |
| `quarantine_release_date` | cadena de texto-hora | Nulo; obligatorio | Período de observación obligatorio de 14 días en casos de mordeduras o ingreso del animal. |
| `veterinarian_license` | cadena de texto | Formato `DVM-XXXXX` | Número de licencia del profesional que emitió el certificado. |
| `last_exam_date` | cadena de texto | ISO 8601 | Fecha del último examen clínico del animal. |

### Retención por adopción: Procedimiento exclusivo que bloquea al animal durante las entrevistas en persona y la verificación de antecedentes

Campo | Tipo | Restricción | Descripción

| Campo | Tipo | Restricción | Descripción |
|---|---|---|---|
| `id` | cadena_de_caracteres | prefijo `hld_` | Identificador único del registro de retención. |
| `animal_id` | cadena de texto | Clave externa | Referencia al animal objetivo. |
| `applicant_id` | cadena_de_caracteres | prefijo `usr_` | Referencias al perfil del adoptante verificado. |
| `branch_id` | cadena_de_caracteres | Clave externa | Rama en la que tiene lugar la entrevista. |
| `expires_at` | Cadena de fecha-hora | ISO 8601 | Tiempo de vencimiento obligatorio de 30 minutos desde la creación. |
| `seconds_remaining` | entero | calculado | Cuenta regresiva del tiempo restante para la lectura del registro; así, el cliente no necesita analizar las fechas-hora. |
| `status` | cadena_de_caracteres | enumeración | El estado puede ser `ACTIVE`, `EXPIRED`, `RELEASED` o `CONVERTED`. |

---

## Ciclo de vida del animal

Cada animal atraviesa una estricta máquina de estados; si no está registrado o no ha sido certificado, regresa al estado inicial (`422 Unprocessable Content`).

**Diagrama**

```mermaid
flowchart TD
    Intake["INTAKE"] --> Vet["VET_CLEARANCE"]
    Vet -->|Aproba el examen y registro de rabia| Available["AVAILABLE"]
    Vet -->|Falla la cuarentena o enfermedad| Quarantine["MEDICAL_QUARANTINE"]
    Quarantine -->|Curado y certificado| Available
    Available --> Reserved["RESERVED_HOLD"]
    Reserved -->|Cuota de adopción pagada y licencia presentada| Adopted["ADOPTED"]
    Reserved -->|Expira o se cancela el TTL de 30 min| Available
```

**ASCII**

```text
[INTAKE]
   │
   ▼
[VET_CLEARANCE] ──(Fails quarantine / illness)──► [MEDICAL_QUARANTINE]
   │                                                     │
   │ (Passes exam & rabies log)                          │ (Cured & certified)
   ▼                                                     │
[AVAILABLE] ◄────────────────────────────────────────────┘
   │
   ▼
[RESERVED_HOLD] ──(30-min TTL expires / cancelled)──► [AVAILABLE]
   │
   │ (Adoption fee paid & license filed)
   ▼
[ADOPTED]
```

### Estados del ciclo de vida

- `INTAKE`: Animal admitido a través de un refugio municipal o rescate de animales callejeros; su visibilidad en el catálogo permanece desactivada.
- `VET_CLEARANCE`: Animal sometido a examen clínico y microchipado obligatorio.
- `MEDICAL_QUARANTINE`: Animal aislado debido a condiciones infecciosas o observaciones relacionadas con mordeduras; los clientes no pueden ver ni acceder a su registro.
- `AVAILABLE`: Animal examinado por un veterinario licenciado con `spay_neuter_certified: true`; incluido en el catálogo web y en la zona de venta al por menor.
- `RESERVED_HOLD`: Bloqueo exclusivo de la reserva por 30 minutos creado por el personal del establecimiento o a través de la aplicación del cliente. Esto evita la doble reserva.
- `ADOPTED`: El proceso de adopción se completa con el pago de la tarifa correspondiente y la transferencia de los datos del microchip del animal al registro oficial.

---

## Reglas de concurrencia y periodos de retención de 30 minutos

Para evitar situaciones en las que un cliente en tienda y un solicitante en línea intenten reservar el mismo animal al mismo tiempo:

1. **Colocación de bloqueos atomica**: Se verifica si el animal deseado se encuentra en el estado `status: "AVAILABLE"` antes de crear el registro de reserva con el estado `POST /adoptions/holds`.
2. **Respuesta a conflictos**: devuelve un HTTP `409 Conflict` siguiendo los estándares RFC 9457`ProblemDetails` siempre que ya existe un registro de retención activo para ese animal.
3. La **expiración automática** devuelve al animal al estado `AVAILABLE` siempre que el solicitante no realice el pago en un plazo de 1800 segundos. Un webhook de tipo `adoption.hold.expired` envía la información a los socios correspondientes.

---

## Cumplimiento normativo y municipal

Las ordenanzas municipales de Blüdhaven imponen tres requisitos inmutables:

1. Las **restricciones de integridad** impiden que los animales pasen al estado `AVAILABLE` o `ADOPTED` sin que se verifique la presencia de un microchip de tipo `spay_neuter_certified: true`.
2. El **formato legal del microchip** exige que los microchips de tipo `microchip_id` cumplan con las normas ISO y contengan exactamente 15 dígitos numéricos.
3. **Validación de la etiqueta contra la rabia** exige que los perros y gatos mayores de 12 semanas de edad registren una etiqueta válida. `rabies_tag_number` Antes de irme `VET_CLEARANCE`.
