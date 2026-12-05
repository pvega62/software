# Cómo obtener datos de objetos

> Un tutorial sobre cómo obtener datos de objetos de la Sui `devnet`.

Los desarrolladores que crean su primera operación de lectura en Sui pueden seguir este tutorial.
Usa Node.js para escribir un script que recupera e inspecciona datos sin procesar de la `devnet` de Sui.

---

## Descripción general

En este tutorial, utilizas `SuiClient` para realizar una **operación de lectura**. Consultas la **`devnet` de Sui** para obtener un objeto de **token no fungible** en la cadena. Después, inspeccionas sus atributos.

El tutorial crea un script ligero de Node.js. El script se conecta a la red. Imprime JSON para el objeto que solicitas.

## Requisitos previos

- **Node.js:** v18.0.0 o posterior.
- **Gestor de paquetes:** `npm` o `yarn`.
- Accede a una terminal y usa conocimientos básicos de línea de comandos.

---

## 1. Configurar el proyecto

1.  Crea un nuevo directorio y ábrelo:
    ```bash title="Terminal"
    mkdir sui-data-fetcher && cd sui-data-fetcher
    ```

2.  Inicializa un proyecto de Node y configúralo para módulos ES:
    ```bash title="Terminal"
    npm init -y
    npm pkg set type="module"
    ```

3.  Instala el SDK de TypeScript de Sui:
    ```bash title="Terminal"
    npm install @mysten/sui
    ```

## 2. Inicializar el cliente

Crea un archivo llamado `index.js`. Comienza importando el cliente y conectándolo a la `devnet`.

```javascript title="index.js"
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client';

// Configuration
const NETWORK = 'devnet';

// 1. Initialize the client
// getFullnodeUrl automatically resolves the correct RPC endpoint for 'devnet'
const client = new SuiClient({
	url: getFullnodeUrl(NETWORK),
});

console.log(`✅ Connected to Sui ${NETWORK}`);
```

## 3. Escribir la lógica de consulta

Consulta un objeto conocido de **token no fungible** de `devnet`.
:::note
Los reinicios de la red eliminan objetos con frecuencia en `devnet`. Si el ID siguiente falla, es posible que debas obtener un nuevo ID de objeto desde el [Sui Explorer](https://suiscan.xyz/devnet/home).
:::
Añade el siguiente código a `index.js`:

```javascript title="index.js"
// A known Object ID on devnet (Example NFT)
const TARGET_OBJECT_ID = '0x7d6539b7a423b035109b823e20c641c73defd23b8f3107b38d1d368688c2797c';

async function fetchObjectData() {
	try {
		console.log(`🔍 Querying object: ${TARGET_OBJECT_ID}...`);

		// 2. Execute the fetch
		const response = await client.getObject({
			id: TARGET_OBJECT_ID,
			// "options" determines how much data the node returns.
			// We strictly request the content (fields) to keep the payload small.
			options: {
				showContent: true,
				showType: true
			}
		});

		// 3. Handle the response
		if (response.error) {
			throw new Error(`Object not found: ${response.error.code}`);
		}

		console.log('--- Object Data ---');
		console.dir(response.data, { depth: null, colors: true });

	} catch (err) {
		console.error('❌ Query failed:', err.message);
	}
}

fetchObjectData();
```

## 4. Ejecutar y verificar

Ejecuta el script en tu terminal:

```bash title="Terminal"
node index.js
```

### Comprender la salida

Deberías ver una estructura JSON como esta:

```json title="Salida"
{
  "objectId": "0x7d...",
  "version": "120",
  "digest": "AuF...",
  "type": "0x2::devnet_nft::DevNetNFT",
  "content": {
    "dataType": "moveObject",
    "fields": {
      "name": "Sui DevNet NFT",
      "description": "An NFT created by the Sui DevNet",
      "url": "ipfs://..."
    }
  }
}
```

- **`digest`**: un hash que verifica la versión del objeto.
- **`type`**: la definición de tipo específica del lenguaje Move, como `Package::Module::Type`.
- **`content.fields`**: los datos almacenados en la cadena, como el nombre, la descripción y la dirección web de la imagen del token no fungible.

---

## Pasos siguientes

Los datos sin procesar del objeto aparecen en la salida. El parámetro `options` controla los datos que devuelve la consulta. Continúa con estos recursos:

- Consulta la [referencia de la API de `getObject`](https://pvega62.github.io/software/es/docs/typescript-tutorial/api-reference/api-get-object.md) para ver todas las opciones de respuesta y filtros disponibles.
- Consulta [Cómo recuperar un lote de objetos](https://pvega62.github.io/software/es/docs/typescript-tutorial/api-reference/api-get-multi-objects.md) y [Cómo recuperar objetos propios](https://pvega62.github.io/software/es/docs/typescript-tutorial/api-reference/api-get-owned-objects.md) para realizar consultas por lotes.
- Pasa al siguiente tutorial, [Uso de la operación de escritura para enviar una transacción](https://pvega62.github.io/software/es/docs/typescript-tutorial/write-transaction-tutorial.md), para crear y ejecutar cambios de estado en la cadena.
