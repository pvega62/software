# Utilizando la operación de escritura para enviar una transacción

> Un tutorial sobre cómo realizar una operación de escritura con SuiClient para enviar una transacción que transfiera tokens Sui.

Utilice este tutorial para su primer cambio de datos en Sui.

Necesita un monedero Sui `devnet` con fondos y una configuración básica de Node.js.

Escriba un script para transferir tokens Sui; también aprenda cómo el “gas” y las firmas respaldan la transacción.

---

## Introducción

Puede utilizar `SuiClient` para consultar datos. Esta acción de lectura no incurre en ningún costo.

Ahora, realiza una **operación de escritura** para transferir tokens de Sui. Como este cambio actualiza el estado de la cadena, tienes que cumplir dos requisitos:

1. **Firma la solicitud.** Tu firma demuestra que eres el propietario de los fondos.
2. **Construye la transacción:** En Sui, se crea una **transacción** en lugar de enviar comandos sin formato; una transacción combina las acciones que la red debe realizar.

## Requisitos previos

Firme y envíe la transacción.
- Utiliza un monedero financiado. Tu monedero debe contar con una frase de recuperación de 12 palabras y tokens Sui `devnet`. Pide tokens gratuitos a través del [sifón de tokens de Sui](https://faucet.sui.io), el [sifón de tokens de Sui en Discord](https://discord.gg/sui) o un monedero compatible.
- **El paquete de claves Ed25519:** `@mysten/sui` para firmar la transacción.

Instale el paquete requerido si es necesario:

```bash title="Terminal"
npm install @mysten/sui
```

:::warning
Mantenga las claves fuera del código de la aplicación. Utilice variables de entorno, como `.env`.

La demostración almacena una frase en la memoria. Nunca guarde esa frase en GitHub.
:::

## 1. Importar dependencias y configurar el cliente

Crea un archivo llamado `transfer.js`. Importa `SuiClient` para la comunicación en red y `Ed25519Keypair` para firmar la transacción.

```javascript title="transfer.js"
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';
import { Transaction } from '@mysten/sui/transactions';

// 1. Connect to Devnet
const client = new SuiClient({ url: getFullnodeUrl('devnet') });

// 2. Load your Wallet (The Sender)
// REPLACE THIS with your actual 12-word mnemonic phrase
const MNEMONIC = "word1 word2 word3 ... word12"; 
const keypair = Ed25519Keypair.deriveKeypair(MNEMONIC);
const senderAddress = keypair.getPublicKey().toSuiAddress();

console.log(`📦 Sender Address: ${senderAddress}`);
```

:::tip 
Antes de enviar una transacción, su dirección de remitente necesita tokens de prueba para pagar los costos de procesamiento („gas fees“). Copie el texto impreso `Sender Address` de su terminal y solicite tokens Devnet desde el [Sui Faucet](https://faucet.sui.io). También puede unirse al grupo de [Sui en Discord](https://discord.gg/sui) y solicitar tokens en el canal correspondiente (`#devnet-faucet`).
:::

## 2. Construir la transacción

En Sui, se construye una **transacción** en lugar de enviar comandos en bruto. Una transacción combina las acciones que la red debe realizar.

Utilice el comando `tx.splitCoins` para retirar una cantidad específica de su moneda de combustible principal.

```javascript title="transfer.js"
// 3. Define the Recipient
const RECIPIENT = '0x9999...'; // Replace with a friend's address or a burn address

// 4. Create the Transaction Container
const tx = new Transaction();

// Split 1000 MIST (The smallest unit of SUI) from the gas coin
const [coinToSend] = tx.splitCoins(tx.gas, [1000]);

// Transfer the split coin to the recipient
tx.transferObjects([coinToSend], RECIPIENT);
```

## 3. Firma y envía la transacción

Este paso calcula y paga los costos de “gas” antes de ejecutar la transacción en la cadena.

**Diagrama**

```mermaid
flowchart LR
    Build["1. Construir Transacción<br/>(splitCoins, transferir)"] --> Sign["2. Firmar con Par de Claves<br/>(prueba criptográfica)"]
    Sign --> Submit["3. Enviar mediante SuiClient<br/>(Transmisión a Devnet)"]
```

**ASCII**

```text
  ┌─────────────────────────┐      ┌───────────────────────┐      ┌──────────────────────────┐
  │  1. Build Transaction   │ ───► │  2. Sign with Keypair │ ───► │  3. Submit via SuiClient │
  │  splitCoins, transfer   │      │  Cryptographic proof  │      │  Broadcast to Devnet     │
  └─────────────────────────┘      └───────────────────────┘      └──────────────────────────┘
  ```

Cuando se llama a `signAndExecuteTransaction`, se ejecuta `SuiClient`:
1. El método estima los costos de “gas”; calcula la complejidad computacional y establece el presupuesto necesario para estos costos.
2. El método firma la transacción; tu cuenta `keypair` aprueba el cambio de estado.
3. El método envía la transacción a la red a través de una llamada a procedimiento remoto.

```javascript title="transfer.js"
async function sendTransaction() {
    try {
        console.log("📝 Signing and submitting transaction...");

        const result = await client.signAndExecuteTransaction({
            signer: keypair,
            transaction: tx,
        });

        console.log("✅ Transaction Submitted!");
        console.log(`Digest (Tracking ID): ${result.digest}`);
        
    } catch (error) {
        console.error("❌ Transaction Failed:", error);
    }
}

sendTransaction();
```

## Comprender los costos de “gas” en esta transacción

No es necesario calcular manualmente los costos de “gas”.

- El SDK estima automáticamente estos costos y establece un presupuesto suficiente para pagarlos.
- El SDK selecciona una moneda Sui de tu billetera; asegúrate de tener suficientes monedas Sui en tu billetera para cubrir estos gastos.

## Resultado esperado

Tras el éxito, la script imprime un **Resumen de la transacción** (Transaction Digest). Utiliza este resumen para seguir el progreso de la transacción.

```text title="Salida de la terminal"
📦 Sender Address: 0x123...
📝 Signing and submitting transaction...
✅ Transaction Submitted!
Digest (Tracking ID): 5T7x...9B2a
```

Copia este resumen y busca información sobre él en [Suiscan](https://suiscan.xyz/devnet/home).

El explorador muestra el registro permanente de la transacción: incluye el uso de “gas” y el estado de confirmación, así como los efectos de la misma.

---

## Pasos siguientes

Ahora que has completado tu primera transacción en la cadena:

- Lee la información sobre cómo obtener datos de objetos ([Cómo obtener datos de objetos](https://pvega62.github.io/software/es/docs/typescript-tutorial/sui-data-fetcher.md)) para inspeccionar el objeto recién recibido por el destinatario.
- Consulta la arquitectura de SuiClient ([Arquitectura de SuiClient](https://pvega62.github.io/software/es/docs/typescript-tutorial/sui-client-concept.md)) para comprender el modelo conceptual de los nodos y los componentes de Sui.
- Echa un vistazo a la [`getObject` referencia de la API](https://pvega62.github.io/software/es/docs/typescript-tutorial/api-reference/api-get-object.md) para consultar los efectos detallados de las transacciones y los esquemas de los objetos.
