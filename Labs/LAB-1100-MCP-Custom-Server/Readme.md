# Laboratorio: Creación y consumo de un servidor MCP con Python en Visual Studio Code

## Objetivo

Crear un servidor MCP (Model Context Protocol) utilizando Python y Visual Studio Code, exponer herramientas y desarrollar un cliente independiente capaz de conectarse al servidor, descubrir sus herramientas e invocarlas.

Al finalizar el laboratorio, habrás implementado una comunicación entre un cliente y un servidor MCP mediante el transporte **stdio**, utilizando el SDK oficial de Python.

## En este laboratorio aprenderás

- Comprender el propósito de Model Context Protocol (MCP).
- Crear un servidor MCP utilizando Python.
- Exponer funciones de Python como herramientas MCP.
- Implementar un cliente MCP independiente del servidor.
- Configurar la conexión mediante un archivo JSON.
- Descubrir las herramientas disponibles en un servidor.
- Consultar los parámetros de las herramientas.
- Invocar herramientas mediante el protocolo MCP.
- Interpretar las respuestas devueltas por el servidor.
- Incorporar nuevas herramientas sin modificar el mecanismo de descubrimiento del cliente.

## Requisitos previos

Para realizar este laboratorio necesitás:

- Python 3.11 o superior.
- Visual Studio Code.
- Extensión Python para Visual Studio Code.
- Conexión a Internet para instalar el SDK de MCP.

No se requiere una API Key ni acceso a un modelo de inteligencia artificial.

## Arquitectura del laboratorio

Utilizaremos tres archivos:

| Archivo | Responsabilidad |
|---|---|
| `server.py` | Implementar el servidor MCP y exponer las herramientas. |
| `client.py` | Conectarse al servidor, descubrir herramientas e invocarlas. |
| `mcp.json` | Definir cómo iniciar el servidor MCP. |

El cliente no importará el código del servidor ni accederá directamente a sus funciones.

En su lugar, leerá la configuración, iniciará el servidor como un proceso independiente y establecerá una comunicación mediante MCP.

El transporte utilizado será **stdio**, que permite intercambiar mensajes a través de la entrada y salida estándar de un proceso.

---

## Paso 1. Crear el proyecto en Visual Studio Code

### 1.1. Crear el directorio del proyecto

1. Abrí Visual Studio Code.
2. Seleccioná **File > Open Folder**.
3. Creá una carpeta llamada `laboratorio-mcp`.
4. Abrí esa carpeta en Visual Studio Code.

### 1.2. Crear los archivos

Desde el explorador de archivos de Visual Studio Code, creá los siguientes archivos:

```text
laboratorio-mcp/
├── server.py
├── client.py
└── mcp.json
```

Todos los archivos estarán ubicados en el mismo directorio.

### 1.3. Abrir la terminal integrada

Seleccioná:

**Terminal > New Terminal**

Verificá que la terminal esté ubicada dentro del directorio `laboratorio-mcp`.

---

## Paso 2. Instalar el SDK de MCP

El SDK oficial de MCP para Python proporciona las clases necesarias para implementar servidores, clientes y mecanismos de comunicación MCP.

Desde la terminal integrada de Visual Studio Code, ejecutá:

```bash
pip install "mcp>=2,<3"
```

Esperá a que finalice la instalación.

### 2.1. Verificar la instalación

Ejecutá:

```bash
pip show mcp
```

El comando mostrará información sobre el paquete instalado, incluyendo su versión.

En este laboratorio utilizaremos la API del SDK MCP 2.x.

---

## Paso 3. Crear el servidor MCP

MCP es un protocolo abierto que permite estandarizar la comunicación entre aplicaciones de inteligencia artificial y herramientas o fuentes de información externas.

Un servidor MCP puede exponer diferentes capacidades:

- **Tools:** herramientas que permiten ejecutar operaciones.
- **Resources:** recursos que proporcionan información.
- **Prompts:** plantillas de mensajes que pueden utilizar las aplicaciones.

En este laboratorio implementaremos inicialmente una herramienta llamada `sumar`, que recibirá dos números enteros y devolverá su suma.

### 3.1. Implementar el servidor

Abrí el archivo `server.py` e ingresá:

```python
from mcp.server import MCPServer

# Crear el servidor MCP
server = MCPServer("DemoMCP")


# Registrar una herramienta
@server.tool()
def sumar(a: int, b: int) -> int:
    """Suma dos números enteros."""
    return a + b


# Iniciar el servidor mediante stdio
if __name__ == "__main__":
    server.run(transport="stdio")
```

Guardá el archivo.

### 3.2. Comprender el código

**Creación del servidor**

```python
server = MCPServer("DemoMCP")
```

`MCPServer` permite crear un servidor MCP utilizando una interfaz de alto nivel.

El nombre `DemoMCP` identifica al servidor.

**Registro de la herramienta**

```python
@server.tool()
def sumar(a: int, b: int) -> int:
    """Suma dos números enteros."""
    return a + b
```

El decorador `@server.tool()` registra la función como herramienta MCP.

El SDK utiliza la firma de la función y sus anotaciones de tipos para generar automáticamente el esquema de entrada.

La descripción de la función también forma parte de la información que el servidor proporciona a los clientes.

**Inicio del servidor**

```python
if __name__ == "__main__":
    server.run(transport="stdio")
```

Esta instrucción inicia el servidor utilizando el transporte stdio.

**Importante:** no necesitamos ejecutar manualmente `server.py` en una terminal.

El cliente será responsable de iniciar el proceso cuando establezca la conexión.

---

## Paso 4. Crear el archivo de configuración

El cliente necesita conocer cómo iniciar el servidor MCP.

Para evitar incluir esa información directamente en su código, utilizaremos un archivo de configuración JSON.

### 4.1. Configurar el servidor

Abrí el archivo `mcp.json` e ingresá:

```json
{
  "servers": {
    "DemoMCP": {
      "command": "python",
      "args": ["server.py"]
    }
  }
}
```

Guardá el archivo.

### 4.2. Comprender la configuración

El archivo contiene tres elementos importantes.

**servers**

Agrupa las configuraciones de los servidores MCP que el cliente puede utilizar.

**DemoMCP**

Es el identificador que utilizaremos para seleccionar el servidor.

**command y args**

Definen el comando necesario para iniciar el servidor.

En nuestro ejemplo, la configuración equivale a ejecutar:

```bash
python server.py
```

Cuando el cliente establezca la conexión, iniciará este comando como un proceso independiente.

**Importante:** MCP no exige un formato universal de archivo de configuración. En este laboratorio utilizamos una estructura JSON sencilla que nuestro cliente interpretará.

---

## Paso 5. Crear el cliente MCP

Ahora desarrollaremos un cliente que:

1. Lea el archivo de configuración.
2. Identifique cómo iniciar el servidor.
3. Establezca una conexión mediante stdio.
4. Descubra las herramientas disponibles.
5. Consulte sus parámetros.
6. Invoque la herramienta `sumar`.
7. Muestre el resultado.

### 5.1. Implementar el cliente

Abrí el archivo `client.py` e ingresá:

```python
import asyncio
import json
import sys

from pathlib import Path

from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client


async def main():

    # Leer la configuración
    config = json.loads(
        Path("mcp.json").read_text(encoding="utf-8")
    )

    servidor = config["servers"]["DemoMCP"]

    # Preparar los parámetros de conexión
    server_params = StdioServerParameters(
        command=(
            sys.executable
            if servidor["command"] == "python"
            else servidor["command"]
        ),
        args=servidor["args"]
    )

    # Iniciar el servidor y establecer la conexión
    async with stdio_client(server_params) as (read, write):

        async with ClientSession(read, write) as session:

            # Inicializar la sesión MCP
            await session.initialize()

            print("Conexión MCP establecida")

            # Descubrir herramientas
            herramientas = await session.list_tools()

            print("\nHerramientas disponibles:")

            for herramienta in herramientas.tools:
                print(
                    f"- {herramienta.name}: "
                    f"{herramienta.description}"
                )

            # Invocar una herramienta
            resultado = await session.call_tool(
                "sumar",
                arguments={"a": 10, "b": 20}
            )

            # Mostrar el resultado
            print("\nResultado de la ejecución:")

            for contenido in resultado.content:
                if contenido.type == "text":
                    print(contenido.text)


if __name__ == "__main__":
    asyncio.run(main())
```

Guardá el archivo.

### 5.2. Comprender el código

**Lectura de la configuración**

```python
config = json.loads(
    Path("mcp.json").read_text(encoding="utf-8")
)
```

El cliente obtiene la información necesaria para iniciar el servidor.

No necesita importar `server.py` ni conocer cómo está implementada la función `sumar`.

**Preparación de la conexión**

```python
server_params = StdioServerParameters(
    command=(
        sys.executable
        if servidor["command"] == "python"
        else servidor["command"]
    ),
    args=servidor["args"]
)
```

`StdioServerParameters` define cómo iniciar el proceso del servidor.

Utilizamos `sys.executable` para asegurarnos de que se emplee el mismo intérprete de Python que ejecuta el cliente.

**Establecimiento de la conexión**

```python
async with stdio_client(server_params) as (read, write):
```

`stdio_client` inicia el proceso del servidor y establece los canales de comunicación.

**Creación de la sesión**

```python
async with ClientSession(read, write) as session:
    await session.initialize()
```

`ClientSession` administra la comunicación MCP.

La llamada a `initialize()` realiza la inicialización de la sesión y el intercambio inicial de información entre cliente y servidor.

**Descubrimiento de herramientas**

```python
herramientas = await session.list_tools()
```

El cliente solicita al servidor la lista de herramientas disponibles.

El servidor devuelve información como:

- Nombre de la herramienta.
- Descripción.
- Esquema de parámetros de entrada.

**Invocación de herramientas**

```python
resultado = await session.call_tool(
    "sumar",
    arguments={"a": 10, "b": 20}
)
```

El cliente solicita la ejecución de `sumar`.

El servidor recibe los argumentos, ejecuta la función y devuelve el resultado mediante MCP.

---

## Paso 6. Ejecutar el cliente

Ahora ejecutaremos el cliente desde la terminal integrada de Visual Studio Code.

Asegurate de que la terminal esté ubicada en el directorio del proyecto.

Ejecutá:

```bash
python client.py
```

### Resultado esperado

```text
Conexión MCP establecida

Herramientas disponibles:
- sumar: Suma dos números enteros.

Resultado de la ejecución:
30
```

### ¿Qué ocurrió?

Al ejecutar el cliente:

1. Se leyó el archivo `mcp.json`.
2. Se identificó el comando necesario para iniciar `server.py`.
3. Se inició el servidor como un proceso independiente.
4. Se estableció una conexión MCP mediante stdio.
5. Se inicializó la sesión.
6. Se consultaron las herramientas disponibles.
7. Se invocó la herramienta `sumar`.
8. Se recibió y mostró el resultado.

**El cliente nunca importó la función `sumar` ni ejecutó directamente su código.**

La comunicación se realizó mediante el protocolo MCP.

---

## Paso 7. Explorar el descubrimiento de herramientas

Una de las características importantes de MCP es que permite descubrir las herramientas disponibles y conocer sus parámetros.

Hasta ahora solamente mostramos el nombre y la descripción.

Vamos a modificar el cliente para consultar también los esquemas de entrada.

### 7.1. Modificar el cliente

En `client.py`, buscá el siguiente fragmento:

```python
for herramienta in herramientas.tools:
    print(
        f"- {herramienta.name}: "
        f"{herramienta.description}"
    )
```

Reemplazalo por:

```python
for herramienta in herramientas.tools:

    print(f"\nNombre: {herramienta.name}")
    print(f"Descripción: {herramienta.description}")

    print("Parámetros:")

    print(
        json.dumps(
            herramienta.inputSchema,
            indent=2,
            ensure_ascii=False
        )
    )
```

Guardá los cambios y ejecutá nuevamente:

```bash
python client.py
```

### 7.2. Analizar el resultado

El cliente mostrará un esquema JSON similar al siguiente:

```json
{
  "properties": {
    "a": {
      "title": "A",
      "type": "integer"
    },
    "b": {
      "title": "B",
      "type": "integer"
    }
  },
  "required": [
    "a",
    "b"
  ],
  "title": "sumarArguments",
  "type": "object"
}
```

La estructura exacta puede variar según la versión del SDK.

Este esquema permite conocer:

- Qué parámetros acepta la herramienta.
- Qué tipos de datos espera.
- Qué parámetros son obligatorios.

El cliente obtiene esta información del servidor MCP, sin inspeccionar el código fuente de `server.py`.

---

## Paso 8. Incorporar una nueva herramienta

Vamos a comprobar que el cliente puede descubrir nuevas herramientas sin modificar su implementación.

### 8.1. Modificar el servidor

Abrí `server.py` y agregá una segunda herramienta después de la función `sumar` y antes del bloque que inicia el servidor.

```python
@server.tool()
def multiplicar(a: int, b: int) -> int:
    """Multiplica dos números enteros."""
    return a * b
```

Guardá el archivo.

### 8.2. Ejecutar nuevamente el cliente

Desde la terminal integrada, ejecutá:

```bash
python client.py
```

### Resultado esperado

El cliente descubrirá dos herramientas:

```text
Herramientas disponibles:
- sumar: Suma dos números enteros.
- multiplicar: Multiplica dos números enteros.
```

También mostrará los esquemas de entrada de ambas herramientas si realizaste la modificación del paso anterior.

### ¿Qué demostramos?

El cliente no necesita conocer previamente todas las herramientas del servidor.

Al establecer la conexión y ejecutar `list_tools()`, obtiene las capacidades disponibles.

Esto permite agregar nuevas herramientas al servidor sin modificar el código de descubrimiento del cliente.

**Observación:** en este laboratorio el cliente todavía invoca explícitamente la herramienta `sumar`. El descubrimiento es dinámico, pero la selección de la herramienta que se ejecutará sigue estando definida en el código.

---

## Paso 9. Invocar la nueva herramienta

Ahora vamos a ejecutar la herramienta `multiplicar` desde el cliente.

### 9.1. Modificar el cliente

En `client.py`, localizá el siguiente fragmento:

```python
resultado = await session.call_tool(
    "sumar",
    arguments={"a": 10, "b": 20}
)
```

Reemplazalo por:

```python
resultado = await session.call_tool(
    "multiplicar",
    arguments={"a": 10, "b": 20}
)
```

Guardá el archivo.

### 9.2. Ejecutar nuevamente

Desde la terminal integrada, ejecutá:

```bash
python client.py
```

### Resultado esperado

El cliente mostrará las herramientas disponibles y el resultado de la multiplicación:

```text
Resultado de la ejecución:
200
```

### ¿Qué demostramos?

El cliente puede utilizar una herramienta incorporada posteriormente al servidor.

No fue necesario importar la función `multiplicar` ni modificar la configuración de conexión.

Solamente cambiamos el nombre de la herramienta solicitada y sus argumentos.

---

## Paso 10. Comprender la diferencia entre MCP y Tool Use

Hasta este punto implementamos una comunicación entre un cliente y un servidor MCP.

Sin embargo, todavía no utilizamos un modelo de inteligencia artificial.

Es importante distinguir ambos conceptos.

### MCP

MCP proporciona un mecanismo estandarizado para:

- Descubrir herramientas.
- Consultar sus esquemas.
- Invocarlas.
- Obtener sus resultados.

### Tool Use

Tool Use permite que un modelo de inteligencia artificial solicite la utilización de herramientas para resolver una tarea.

Por ejemplo, un usuario podría escribir:

> ¿Cuánto es 10 multiplicado por 20?

En una aplicación que combine Tool Use con MCP, el flujo podría ser:

1. El cliente descubre las herramientas del servidor MCP.
2. La aplicación proporciona las definiciones de las herramientas al modelo.
3. El modelo selecciona `multiplicar` y genera los argumentos necesarios.
4. La aplicación recibe la solicitud de ejecución.
5. El cliente invoca `multiplicar` mediante MCP.
6. El servidor ejecuta la operación y devuelve el resultado.
7. La aplicación entrega el resultado al modelo.
8. El modelo genera una respuesta para el usuario.

**MCP no decide qué herramienta utilizar.** Esa decisión puede estar programada en el cliente o delegarse a un modelo mediante Tool Use.

---

## Conclusiones

En este laboratorio implementamos un servidor MCP y un cliente independiente utilizando Python y Visual Studio Code.

Aprendimos que:

- **El servidor MCP expone capacidades:** las funciones Python pueden registrarse como herramientas mediante `@server.tool()`.
- **El cliente se conecta al servidor:** utiliza parámetros de conexión para iniciar el proceso y comunicarse mediante stdio.
- **El cliente descubre herramientas:** mediante `list_tools()` obtiene sus nombres, descripciones y esquemas.
- **El cliente invoca herramientas:** mediante `call_tool()` solicita su ejecución y recibe los resultados.
- **El servidor y el cliente están desacoplados:** el cliente no necesita importar ni conocer la implementación interna de las funciones.
- **MCP estandariza la comunicación:** permite separar la implementación de las herramientas de las aplicaciones que las consumen.

### Consideración final

En este laboratorio, el cliente y el servidor se ejecutan en el mismo equipo, pero como procesos independientes.

La comunicación se realiza mediante stdio.

En otros escenarios, los servidores MCP pueden ejecutarse en equipos o servicios remotos y utilizar transportes como **Streamable HTTP**.

El archivo `mcp.json` utilizado en este ejercicio permite separar la configuración de conexión de la lógica del cliente, aunque su estructura no forma parte de un formato obligatorio del protocolo MCP.

**MCP no ejecuta inteligencia artificial por sí mismo. Su función es proporcionar un mecanismo estandarizado para que las aplicaciones descubran y utilicen herramientas y recursos externos.**

---

## Referencias

- [SDK oficial de MCP para Python](https://github.com/modelcontextprotocol/python-sdk)
- https://modelcontextprotocol.io/
- [Cambios introducidos en MCP SDK 2.x](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/whats-new.md)
- [Ejemplo oficial de servidor MCP](https://github.com/modelcontextprotocol/python-sdk/blob/main/examples/snippets/servers/mcpserver_quickstart.py)
- [Ejemplo oficial de cliente MCP mediante stdio](https://github.com/modelcontextprotocol/python-sdk/blob/main/examples/snippets/clients/stdio_client.py)
