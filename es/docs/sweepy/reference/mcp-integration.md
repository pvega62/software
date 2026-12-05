# Ejecutar Sweepy desde un asistente de IA con MCP

> Conecta el servidor MCP incorporado en Sweepy a herramientas como Antigravity, Claude Desktop o VS Code para ejecutar tareas desde una conversación. Un asistente de IA puede realizar estas tareas en tu lugar; tú describes el rol que quieres que desempeñe y el asistente llama a Sweepy en tu nombre, en vez de pedirte que escribas comandos en la terminal.

Esta conexión utiliza el Model Context Protocol, un lenguaje compartido que permite que los asistentes de IA interactúen con las herramientas instaladas en su computadora. Sweepy incluye un servidor MCP integrado. La comunicación se realiza a través de un protocolo específico, sin necesidad de abrir puertos de red.

Esa conexión utiliza el **Model Context Protocol (MCP)**. El MCP es un lenguaje común que conecta a un asistente de inteligencia artificial con las herramientas instaladas en su ordenador. Sweepy incluye un servidor MCP integrado en `server.py`. Funciona a través del protocolo de transporte `stdio`, por lo que interactúa localmente con su dispositivo sin necesidad de abrir puertos de red.

:::note
MCP es opcional. Sweepy funciona completamente desde comandos de terminal sin ningún asistente de IA. El servidor añade una capa conversacional sobre el mismo motor. También permite que tu asistente evalúe cada coincidencia y registre por qué el candidato encaja.
:::

## Nota importante: Haga copia de la ruta absoluta al archivo del servidor MCP y pegue dicha ruta en la configuración de su herramienta de IA. Reinicie la herramienta después de modificar la configuración

- Complete la [instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md) para que Python y las dependencias de Sweepy estén listas. Los paquetes `mcp` y `anyio` llegan junto con `requirements.txt`.
- Tenga en cuenta la ruta absoluta de `server.py`. Péguela en la configuración de su cliente.
- Reinicie su cliente de IA después de cambiar su configuración MCP.

## Herramientas disponibles

Sweepy expone diecisiete herramientas a tu asistente. Cada una devuelve un JSON payload. Cada una declara cuatro indicaciones: solo lectura, destructiva, idempotente y mundo abierto.

| Herramienta | Para qué sirve |
| :--- | :--- |
| `engine_catalog` | Informa de cada motor, tablero y recuento de semillas para un lugar, además de qué tableros nacionales lo atienden. |
| `configure_engines` | Aplica una elección de motor y tablero a un perfil guardado. |
| `create_profile` | Construye, valida y guarda un perfil (YAML) a partir de un PDF o un currículo (DOCX). |
| `profile_interview_questions` | Devuelve las preguntas del asistente para que un asistente pueda realizar la misma entrevista. |
| `create_profile_from_interview` | Construye un perfil a partir de las respuestas de la entrevista indexadas por ID de pregunta. |
| `set_portfolio` | Permite adjuntar una URL de portafolio, un archivo o una lista de elementos a un perfil ya guardado. |
| `run_sweep` | Ejecuta el proceso en cinco etapas en segundo plano y almacena los resultados obtenidos. |
| `get_sweep_status` | Espera a que se realice una limpieza en curso y informa sobre su progreso. |
| `get_jobs` | Devuelve las cartas que se encuentran en la sesión actual, ordenadas por puntuación. |
| `submit_judgments` | Reemplaza los campos determinísticos de una tarjeta con el juicio de tu asistente. |
| `import_jobs` | Añade tareas que tu asistente ha verificado en otros lugares. |
| `render_report` | Renderiza los archivos PDF de la sesión actual. |
| `get_results` | Lee el resultado más reciente del análisis de datos del disco. |
| `export_report` | Reconstruye archivos PDF, PNG, CSV o JSON a partir de un análisis (sweep) existente. |
| `clear_history` | Olvida los publicaciones reportadas para un perfil. |
| `convert_document` | Convierte un documento compatible en PDF. |
| `convert_docx` | Convierte un currículo (DOCX) en un archivo PDF. |

Consulta la [referencia de herramientas MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-tool-reference.md). Enumera todos los parámetros, valores predeterminados, payloads e indicaciones.

## Elija los motores de búsqueda de empleo

El asistente comienza con `engine_catalog`. Esa herramienta informa del estado de instalación, de la disponibilidad de credenciales, de la cobertura de países, de los recuentos de semillas para el país del perfil y de qué tableros nacionales atienden el lugar. No elige. El asistente pondera las pruebas.

`configure_engines` luego escribe la elección en un perfil guardado. Recibe `engines`, `boards` y `locale_sites`, y cada adaptador supera su comprobación previa antes de que se modifique el archivo. Un `dry_run` informa del plan sin escribir.

Cuando omites `sources_config`, `create_profile` activa los motores integrados de JobSpy y del sistema de seguimiento de solicitantes (ATS), además de motores opcionales que tengan una instalación funcional y valores predeterminados válidos. La herramienta devuelve `enabled_engines` y `engines_not_enabled`, así que puedes ver qué motores se ejecutan y cuáles aún necesitan configuración.

OpenRoles busca únicamente en los tableros de empresas que especifiques. Cuando no nombres ninguno, `engine_catalog` informa del `seeded_boards` que leería. Sweepy no instala paquetes opcionales automáticamente. Elige motores explícitamente solo cuando uno necesite configuración, credenciales o una restricción de búsqueda.

Pasa `sources_config` cuando elijas motores explícitamente. Sweepy mantiene esa selección en lugar de añadir otros motores. Este JSON selecciona dos motores:

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## Ejecutar una búsqueda fuera de los Estados Unidos

El asistente pasa el lugar, y Sweepy resuelve el país a partir de él:

```json
{
  "name": "Alice Chen",
  "titles": ["Account Executive"],
  "location": "London, United Kingdom",
  "resume_path": "C:/cv/alice.pdf",
  "engines": ["jobspy", "ats", "keyed_api"],
  "locale_sites": ["reed"]
}
```

El lugar establece tres reglas:

- **Un consejo nacional debe atenderlo.** `locale_sites` acepta `reed` para Gran Bretaña y rechaza `mcf` para una búsqueda en Londres, porque ese consejo atiende Singapur.
- **`search.country` anula al lugar.** Un perfil que nombra `GB` mantiene esa ruta incluso cuando la cadena de ubicación es ambigua.
- **El idioma del título sigue al país.** Una búsqueda en un sector en español envía los títulos en español dentro del presupuesto de `max_locale_queries`.

El analizador de pagos y los filtros solo en inglés limitan las búsquedas en otros mercados. [Precauciones por región](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) enumera cada diferencia.

## Flujos de herramientas de uso único e híbridos

Sweepy funciona en dos modos. Elige el que se adecúe a cuán autónoma quieres que sea la decisión del asistente.

**Flujo de una sola vez.** Tu asistente configura y ejecuta todo, y el motor evalúa cada rol basándose en la coincidencia de palabras clave del currículo.

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

**Flujo híbrido y con estado persistente.** Tu asistente revisa cada elemento («tarjeta») y emite su propio juicio antes de que se genere el informe.

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

Una operación de limpieza en tiempo real (live sweep) puede continuar ejecutándose incluso después de que se produzca un tiempo de espera (timeout) por parte del cliente. Cuando `run_sweep` devuelva el valor `sweep_status: "running"`, llame a `get_sweep_status` con el valor `job_id` recibido, y espere hasta que esta función informe el resultado `completed`. Luego, continúe con la ejecución de `get_jobs`.

:::tip
No necesitas un modelo de lenguaje grande (LLM) para un informe funcional. La herramienta `run_sweep` por sí sola genera el PDF completo de tarjetas a partir de campos deterministas, lo que coincide con lo que produce un barrido desde la terminal.
:::

Cada tarjeta muestra una de las dos etiquetas de puntuación:

- `NN% KEYWORD OVERLAP` proviene del motor determinista. Compara el texto de tu currículum con cada publicación.
- “- `NN% MATCH`” proviene de tu asistente. Aparece cuando llamas a “`submit_judgments`” con un valor especificado por “`match_pct`”.

`get_jobs` devuelve `resume_documents`, el texto analizado de cada sección del currículo, junto a las tarjetas correspondientes. Tu asistente evalúa ese texto de la misma manera en que lo hace el sistema de selección automática (ATS) utilizado en el anuncio de empleo, y luego registra lo que un analizador convencional perdería al procesar ese mismo texto en `concerns`.

## Verificar y complementar los resultados de la limpieza

Trata cada resultado del barrido como un conjunto inicial y luego verifica cada coincidencia frente a la publicación. Después de `run_sweep`, inspecciona `skipped_sources` e informa los fallos de origen. Revisa los puestos con `get_jobs` y, a continuación, compara cada publicación con tu currículum y tus preferencias declaradas antes de que tu asistente presente un juicio de LLM.

Cuando tu asistente cuente con herramientas web o de búsqueda, pídele que verifique los puestos prometedores en las páginas de carreras del empleador o en su ATS. También puede buscar puestos relevantes que Sweepy haya pasado por alto. Añade publicaciones verificadas y sin duplicados mediante `import_jobs` y luego inclúyelas en el informe con `render_report`. Tu asistente no debe inventar publicaciones ni completar detalles laborales faltantes con conjeturas.

El comprobador de URL de Sweepy mantiene algunas URL como no verificadas cuando un host bloquea el acceso, limita las solicitudes por tasa o se agota el tiempo de espera. Un 403 o 429 no demuestra que una publicación haya expirado. Confirma la oferta en una fuente de empleador accesible cuando sea posible, o trátala como no verificada. Si tu asistente no cuenta con herramienta de búsqueda, o las fuentes siguen siendo inaccesibles, revela que los resultados podrían ser incompletos. Evita repetir un barrido con configuraciones sin cambios tras un error.

## Conexión a Antigravity o Claude Desktop

Agregue “Sweepy” al archivo de configuración MCP de su cliente, cuyo nombre es `mcp_config.json` o `claude_desktop_config.json` dependiendo del cliente.

```json title="mcp_config.json"
{
  "mcpServers": {
    "sweepy": {
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

Reemplaza `/path/to/sweepy` con la ruta absoluta a tu carpeta Sweepy y luego reinicia el cliente. Una vez registrado, puedes solicitar trabajo de esta manera:

- *"Crea un perfil Sweepy para Alex que busque puestos de asistente jurídico y asistente legal en Nueva York. El currículum está en `path/to/resume.pdf`."*
- *"Ejecuta un barrido con el perfil de asistente jurídico y muestra los 5 mejores resultados."*
- *"Regenera el PDF del último barrido en `alex_rivera_paralegal` y guarda una copia en la carpeta `results/`."*
- “Convierta `path/to/notes.md` en un archivo PDF que se guarde junto al archivo original.”

:::caution[Escribir fuera de la carpeta de Sweepy]
Por defecto, cada herramienta de escritura permanece dentro de la carpeta “Sweepy”. Una solicitud para guardar el contenido en el escritorio fallará hasta que establezca la variable de entorno `SWEEPY_ALLOW_EXTERNAL_WRITES` en `1`.
:::

## Conexión a VS Code

VS Code se conecta a los servidores MCP sin necesidad de ninguna extensión adicional.

1. Abra la Paleta de Comandos y ejecute `MCP: Add Server`.
2. Elija **Comando (stdio)**, luego ingrese `python` como comando. Agregue la ruta absoluta a `server.py` como su argumento.
3. Nombre el servidor como `sweepy`, luego elija el destino de configuración.
4. Confirme que las herramientas de Sweepy aparezcan en el panel de chat, y luego llévelas desde allí.

Para un archivo de alcance del espacio de trabajo, agregue `.vscode/mcp.json` a su proyecto. El formato de VS Code utiliza un objeto `servers` de nivel superior:

```json title=".vscode/mcp.json"
{
  "servers": {
    "sweepy": {
      "type": "stdio",
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

## Instala la habilidad /sweepy

Sweepy ofrece una habilidad denominada `/sweepy` para herramientas de línea de comandos como Copilot CLI, Claude Code y Antigravity que permiten leer dichas habilidades. Copie la carpeta incluida en el paquete al directorio de habilidades de su herramienta correspondiente.

```bash title="Terminal"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

Registre el servidor MCP del apartado anterior y luego reinicie su herramienta. Los documentos describen tres flujos principales de funcionamiento.

- **Inicie una nueva recopilación de datos** llamando a `create_profile` y luego a `run_sweep`.
- **Visualizar los resultados de una recopilación de datos (scrape)** llamando a `get_results` para obtener los resultados principales y los planes de acción (playbooks), o a `get_jobs` para ver el conjunto completo de información.
- **Exporte los resultados a un archivo CSV** llamando a `export_report` con `formats=["csv"]`.

Esta habilidad también incluye soluciones alternativas para herramientas de línea de comando que no cuenten con soporte de MCP.

```bash title="Terminal"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## Configurar todo con una sola instrucción

Copie este texto y péguelo en cualquier sesión de línea de comandos de IA o en la ventana de chat de un entorno de desarrollo integrado (IDE).

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## Conozca más patrones de preguntas para guiar el aprendizaje

El archivo [AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md) del repositorio documenta el orden de ejecución de las herramientas, las instrucciones específicas para cada una y los patrones de interacción con el usuario. Léalo si deseas un nivel de automatización más avanzado que el ofrecido en esta página.
