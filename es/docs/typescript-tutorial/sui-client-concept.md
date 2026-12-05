# SuiClient, el empleado de correos de tu aplicación

> Cómo SuiClient gestiona la comunicación entre tu aplicación y la red blockchain de Sui.

- **Audiencia.** Desarrolladores nuevos en la blockchain Sui.
- **Requisitos previos.** Comprensión básica de blockchain, billeteras y transacciones.
- **Objetivo.** Comprender el papel de `SuiClient` en la arquitectura de la aplicación.

---

## Introducción

Tu aplicación no puede conectarse directamente a la blockchain de Sui. El SDK de TypeScript de Sui proporciona un cliente para las solicitudes de red.

El **`SuiClient`** es la interfaz principal en el SDK de TypeScript de Sui para este propósito.

### Analogía de la oficina de correos

La arquitectura de Sui sigue el mismo flujo de solicitudes que una oficina de correos:
- **Tu aplicación** representa al cliente.
- **`SuiClient`** representa al empleado.
- El **extremo de llamada a procedimiento remoto (RPC)** conecta al empleado con la oficina de correos correcta.

La aplicación entrega solicitudes al empleado. El empleado envía las solicitudes a la red y devuelve la respuesta a la aplicación.

**Diagrama**

```mermaid
sequenceDiagram
    participant A as Tu aplicación (cliente)
    participant B as SuiClient (administrador)
    participant C as Nodo de la red Sui (sistema postal)
    A->>B: Requests Service
    B->>C: Processes Request
    C-->>B: Delivers Result
    B-->>A: Hands Over Item
```

**ASCII**

```text
  ┌──────────────┐ Requests Service  ┌──────────────┐ Processes Request ┌──────────────────┐
  │   Your App   │─────────────────► │  SuiClient   │─────────────────► │ Sui Network Node │
  │  (Customer)  │◄───────────────── │   (Clerk)    │◄───────────────── │ (Postal System)  │
  └──────────────┘  Hands Over Item  └──────────────┘  Delivers Result  └──────────────────┘
  ```

## Conexión a la red

Un empleado trabaja en una sucursal. El cliente se dirige a una red mediante un extremo RPC.

Selecciona una red cuando creas el cliente:

| Red | Descripción | Caso de uso |
| :--- | :--- | :--- |
| **Mainnet** | La red de producción activa. Los activos tienen valor monetario. | Aplicaciones de producción. |
| **Testnet** | Red de pruebas pública. Refleja las versiones de `Mainnet`. | Pruebas de integración y staging. |
| **Devnet** | Red experimental que los desarrolladores reinician con frecuencia. | Creación rápida de prototipos y pruebas públicas. |
| **Localnet** | Red de pruebas local que se ejecuta en tu ordenador. | Desarrollo y pruebas sin conexión. |

## Capacidades principales

`SuiClient` admite operaciones de lectura y escritura. Cada tipo cumple un propósito distinto en el diseño de aplicaciones.

### 1. Operaciones de lectura (consultas)

Estas son solicitudes para consultar datos existentes en el libro mayor.

- **Coste.** Sin tarifas de gas.
- **Seguridad.** No necesitas una firma de billetera.
- **Mecanismo.** El cliente consulta la base de datos local del nodo y devuelve el resultado.
- **Ejemplos:**
    - `getObject()`: obtiene metadatos de tokens no fungibles (NFT).
    - `getBalance()`: consulta los fondos de una billetera.

### 2. Operaciones de escritura (transacciones)

Estas son solicitudes para **cambiar** el estado del libro mayor.

- **Coste.** Las tarifas de gas requieren tokens SUI. MIST es la unidad más pequeña de SUI.
- **Seguridad.** La operación requiere una firma criptográfica de la billetera del usuario.
- **Mecanismo.** El cliente envía la transacción firmada a través de un nodo completo RPC. El nodo completo retransmite la transacción a los validadores para su procesamiento y consenso.
- **Ejemplos:**
    - Transferir monedas.
    - Acuñar NFTs.
    - Modificar datos de juegos en la cadena.

---

## Pasos siguientes

Ahora que ya conoces la arquitectura, el siguiente paso es realizar una **operación de lectura**. La siguiente guía, [Cómo obtener datos de objetos](https://pvega62.github.io/software/es/docs/typescript-tutorial/sui-data-fetcher.md), proporciona un script para consultar datos en tiempo real desde la `devnet` de Sui.
