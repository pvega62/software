# Ejecutar Sweepy desde un asistente de IA con MCP

> Conecte el servidor MCP integrado en Sweepy con Antigravity, Claude Desktop o VS Code y ejecute las operaciones de limpieza („sweeps“) directamente desde una conversación.

Un asistente de IA puede ejecutar Sweepy por ti. Describe el puesto que buscas; el asistente activa Sweepy en tu nombre, sin pedirte que escribas comandos en la terminal.

Esa conexión utiliza el **Model Context Protocol (MCP)**. El MCP es un lenguaje compartido que conecta a un asistente de IA con las herramientas instaladas en su ordenador. Sweepy incluye un servidor MCP integrado en `server.py`. Funciona a través del transporte `stdio`, por lo que comunica localmente con su dispositivo sin abrir puertos de red.

:::note
El uso de MCP es opcional. Sweepy funciona completamente a través de comandos de terminal, sin la necesidad de ningún asistente de inteligencia artificial. El servidor añade una capa de interacción conversacional sobre el mismo motor; además, permite que tu asistente evalúe cada candidato y registre las razones por las que este es adecuado para el puesto.
:::

## Antes de conectarte

- Complete la [instalación](https://pvega62.github.io/software/es/docs/sweepy/installation.md) para que Python y las dependencias de Sweepy estén listas. Los paquetes `mcp` y `anyio` llegan junto con `requirements.txt`.
- Tenga en cuenta la ruta absoluta de `server.py`. Péguela en la configuración de su cliente.
- Reinicie su cliente de IA después de cambiar su configuración MCP.

## Herramientas disponibles

Sweepy pone a disposición de tu asistente dieciocho herramientas. Cada una de ellas devuelve un contenido en formato JSON y especifica cuatro características: solo lectura (read-only), destructiva (destructive), idéntica si se ejecuta varias veces (idempotent) y compatible con entornos de tipo “mundo abierto” (open-world).

| Herramienta | Para qué sirve |
| :--- | :--- |
| `engine_catalog` | Informa el número de motores, tableros y semillas para cada lugar, así como los tableros nacionales que lo sirven. |
| `configure_engines` | Aplica la selección de motor y plataforma a un perfil guardado. |
| `create_profile` | Construye, valida y guarda un perfil (YAML) a partir de un PDF o un currículo (DOCX). |
| `profile_interview_questions` | Devuelve las preguntas del asistente para que un otro pueda realizar la misma entrevista. |
| `create_profile_from_interview` | Construye un perfil a partir de las respuestas a las preguntas, identificadas por su ID. |
| `set_portfolio` | Permite adjuntar una URL de portafolio, un archivo o una lista de elementos a un perfil ya guardado. |
| `run_sweep` | Ejecuta el proceso en cinco etapas en segundo plano y almacena los resultados obtenidos. |
| `get_sweep_status` | Espera a que se realice una limpieza en curso y informa sobre su progreso. |
| `get_jobs` | Muestra las cartas que se encuentran en la sesión actual, ordenadas por puntuación. |
| `submit_judgments` | Reemplaza los campos determinísticos de una tarjeta con el juicio de tu asistente. |
| `import_jobs` | Agrega los empleos que tu asistente ha verificado en otros lugares. |
| `site_search` | Ejecuta la búsqueda `site:` de los portales en los hosts de los ATS y devuelve las ofertas que encuentra. |
| `render_report` | Renderiza las tarjetas en formato PDF de la sesión actual. |
| `get_results` | Lee el resultado más reciente del análisis de datos del disco. |
| `export_report` | Reconstruye archivos PDF, PNG, CSV o JSON a partir de un análisis (sweep) existente. |
| `clear_history` | Olvida las publicaciones reportadas para un perfil. |
| `convert_document` | Convierte un documento compatible en PDF. |
| `convert_docx` | Convierte un currículo (DOCX) en un archivo PDF. |

Consulte la [referencia del herramienta MCP](https://pvega62.github.io/software/es/docs/sweepy/reference/mcp-tool-reference.md). Allí se enumeran todos los parámetros, los valores por defecto, el contenido del payload y las sugerencias de uso.

## Elegir motores de búsqueda de empleo

El asistente comienza con `engine_catalog`. Esa herramienta informa sobre el estado de instalación, la disponibilidad de las credenciales, la cobertura geográfica, el número de datos disponibles para el país del perfil, y qué organismos nacionales prestan servicio en esa región. El asistente analiza estos datos antes de tomar una decisión.

`configure_engines` escribe la selección realizada en un perfil ya guardado. Recibe los valores de `engines`, `boards` y `locale_sites`; cada adaptador realiza su comprobación previa antes de que el archivo sea modificado. Un `dry_run` informa del plan seleccionado, pero no lo guarda en el archivo.

Cuando se omite `sources_config`, `create_profile` activa JobSpy y el motor ATS sin activar las listas de empleadores predefinidas. Sweepy añade tablas de empleos nacionales correspondientes al país del perfil. También activa motores opcionales que están instalados y configurados correctamente. La herramienta muestra `enabled_engines` y `engines_not_enabled` para indicar qué motores están funcionando y cuáles aún necesitan configuración.

OpenRoles requiere que indiques las empresas. Activa `sources.seed_lists.enabled: true` para usar la lista de empleadores seleccionados; también puedes indicar las empresas directamente. `engine_catalog` muestra los valores de `seeded_boards`, pero Sweepy no usa esa lista a menos que la actives. Sweepy no instala paquetes opcionales automáticamente. Elige explícitamente los motores que requieran configuración, credenciales o límites de búsqueda.

Se debe introducir `sources_config` cuando se eligen motores de forma explícita; en ese caso, Sweepy mantendrá esa selección y no añadirá otros motores. El valor JSON selecciona dos motores.

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## Realizar una búsqueda fuera de los Estados Unidos

El asistente proporciona la información sobre el lugar, y Sweepy determina el país correspondiente basándose en dicha información.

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

- Una junta nacional debe encargarse de ello. `locale_sites` acepta la opción `reed` para el Reino Unido, pero rechaza la opción `mcf` para la búsqueda en Londres, ya que dicha junta presta servicios a Singapur.
- La entrada `search.country` anula la configuración previa. Un perfil que incluya la entrada `GB` mantendrá esa ruta incluso cuando la cadena de ubicación sea ambigua.
- El idioma del título sigue el país de origen de la búsqueda. Una búsqueda en el sector español envía los títulos en español dentro del rango de presupuesto indicado por `max_locale_queries`.

El analizador de salarios y los filtros que solo funcionan en inglés restringen las búsquedas en otros mercados. Las [advertencias relativas al entorno local](https://pvega62.github.io/software/es/docs/sweepy/locale-caveats.md) detallan todas las diferencias.

## Flujos de herramientas de uso único e híbridos

Sweepy funciona en dos modos. Elige el que se adecúe a cuán autónoma quieres que sea la asistencia en tomar decisiones.

**Flujo de uso único.** Tu asistente configura y ejecuta todo el proceso, y el motor evalúa cada rol basándose en la coincidencia de palabras clave de los currículos.

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

**Flujo híbrido y con estado:** Tu asistente revisa cada elemento de la lista y emite su propio juicio antes de que se genere el informe.

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

Un proceso de limpieza en tiempo real (live sweep) puede continuar ejecutándose incluso después de que el cliente agote su tiempo de espera. Cuando `run_sweep` devuelva el valor `sweep_status: "running"`, llame a `get_sweep_status` con el valor `job_id` recibido, y espere hasta que este último informe el resultado `completed`. Luego, continúe con la ejecución de `get_jobs`.

:::tip
No se necesita un modelo de lenguaje grande (LLM) para elaborar un informe funcional. El herramienta `run_sweep` por sí sola genera los PDF completos a partir de campos determinísticos, lo que corresponde exactamente a lo que produce una exploración en la terminal.
:::

Cada tarjeta muestra una de las dos etiquetas de puntuación:

- `NN% KEYWORD OVERLAP` proviene del motor determinístico. Este compara el texto de su currículo con cada anuncio publicado.
- `NN% MATCH` proviene de tu asistente. Aparece cuando llamas a `submit_judgments` con un valor de `match_pct`.

`get_jobs` devuelve `resume_documents`, el texto analizado de cada sección del currículo, junto a las tarjetas correspondientes. Tu asistente evalúa ese texto de la misma manera en que lo hace el sistema de gestión de solicitudes (ATS) utilizado por el empleador, y luego registra lo que un analizador convencional perdería al procesar el mismo texto en `concerns`.

## Verificar y complementar los resultados de la limpieza

Trata cada resultado del análisis como un conjunto inicial de datos, y luego verifica cada coincidencia con los requisitos especificados en el anuncio. Después de `run_sweep`, examina `skipped_sources` e informa sobre cualquier error en la fuente de los datos. Revisa los puestos de trabajo con `get_jobs`, y compara cada anuncio con tu currículo y tus preferencias personales antes de que tu asistente envíe el juicio generado por el modelo LLM.

Cuando tu asistente cuente con herramientas web o de búsqueda, pídele que verifique los puestos de trabajo prometedores en las páginas profesionales de los empleadores o en sus sistemas de gestión de candidatos (ATS). También puede buscar puestos relevantes que Sweepy haya omitido. Agrega los anuncios verificados y no duplicados mediante `import_jobs`, y luego inclúyelos en el informe con `render_report`. Tu asistente no debe inventar anuncios ni completar detalles laborales faltantes con conjeturas.

El comprobador de URL de Sweepy mantiene algunos enlaces como no verificados cuando el servidor bloquea el acceso, se aplican límites de frecuencia o se agota el tiempo de espera. Un código de error 403 o 429 no demuestra que el contenido haya expirado. Confirme la información en una fuente fiable del empleador, si es posible; de lo contrario, trátelo como no verificado. Si su asistente no dispone de herramienta de búsqueda o las fuentes están inaccesibles, indique que los resultados pueden ser incompletos. Evite repetir la búsqueda con los mismos parámetros después de un error.

## Conectarse a Antigravity o Claude Desktop

Agrega “Sweepy” al archivo de configuración MCP de tu cliente, con el nombre `mcp_config.json` o `claude_desktop_config.json` según corresponda.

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

Reemplace `/path/to/sweepy` con la ruta absoluta a su carpeta Sweepy y luego reinicie el cliente. Una vez registrado, puede solicitar trabajo de la siguiente manera:

- “Crea un perfil en Sweepy para Alex que busque puestos de Asistente Legal y Asistente Paralegal en Nueva York. El currículo se encuentra en `path/to/resume.pdf`.”
- “Ejecuta una búsqueda utilizando el perfil del asistente legal y muestra los 5 resultados más relevantes.”
- “Regenera el PDF a partir de la última operación de limpieza indicada por `alex_rivera_paralegal` y guarda una copia en la carpeta `results/`.”
- “Convierta `path/to/notes.md` en un archivo PDF que se encuentre junto al archivo original.”

:::caution[Escribir fuera de la carpeta Sweepy]
Por defecto, todos los herramientas de escritura permanecen dentro de la carpeta “Sweepy”. Una solicitud para guardarlos en el escritorio fallará hasta que establezca la variable de entorno `SWEEPY_ALLOW_EXTERNAL_WRITES` en `1`.
:::

## Conexión a VS Code

VS Code se conecta a los servidores MCP sin necesidad de ninguna extensión adicional.

1. Abra la Paleta de Comandos y ejecute `MCP: Add Server`.
2. Elija **Comando (stdio)** y luego introduzca `python` como comando. Agregue la ruta absoluta a `server.py` como su argumento.
3. Den nombre al servidor `sweepy` y luego elige el destino de configuración.
4. Confirme que las herramientas de Sweepy aparecen en el panel de chat y luego llévelas a cabo desde allí.

Para un archivo de ámbito de espacio de trabajo, añada `.vscode/mcp.json` a su proyecto. El formato de VS Code utiliza un objeto de nivel superior `servers`:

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

## Instala la habilidad “/sweepy”

Sweepy ofrece una habilidad denominada `/sweepy` para herramientas de línea de comandos como Copilot CLI, Claude Code y Antigravity, que permiten leer información sobre las habilidades de los usuarios. Copie la carpeta incluida en el paquete al directorio de habilidades de su herramienta correspondiente.

```bash title="Terminal"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

Registre el servidor MCP de la sección anterior y luego reinicie su herramienta. La documentación describe tres flujos principales de funcionamiento:

- **Inicie una nueva recopilación de datos** llamando a `create_profile` y luego a `run_sweep`.
- **Visualice los resultados de la recopilación** llamando a `get_results` para obtener los resultados más relevantes o a `get_jobs` para ver el conjunto completo de información.
- **Exporte los resultados a un archivo CSV** llamando a `export_report` junto con `formats=["csv"]`.

La documentación también abarca las opciones alternativas para herramientas de línea de comando que no cuenten con soporte para MCP.

```bash title="Terminal"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## Configure todo con una sola instrucción

Copie esta instrucción y pegúela en cualquier sesión de línea de comando o chat de entorno de desarrollo integrado (IDE).

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## Aprenda más sobre patrones de interacción con la herramienta

El archivo [AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md) del repositorio detalla el orden de ejecución de las herramientas, las instrucciones específicas para cada una y los patrones de interacción. Léalo si desea una automatización más avanzada que la ofrecida en esta página.
