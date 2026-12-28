# Laboratorio: Consumo de un servidor MCP externo con Python en Visual Studio Code

## Objetivo

Conectarse a un servidor MCP (Model Context Protocol) desarrollado por terceros utilizando Python y Visual Studio Code.

En este laboratorio utilizaremos **Filesystem MCP Server**, un servidor de referencia del proyecto oficial MCP que permite acceder a archivos y directorios.

Desarrollaremos un cliente Python capaz de iniciar el servidor, establecer una conexión mediante MCP y descubrir las herramientas disponibles junto con sus parámetros.

Al finalizar el laboratorio, habrás implementado un cliente que consume un servidor MCP externo sin necesidad de desarrollar ni conocer su implementación interna.

## En este laboratorio aprenderás

- Conectarte a un servidor MCP desarrollado por terceros.
- Configurar la conexión mediante un archivo JSON.
- Implementar un cliente MCP utilizando Python.
- Establecer una conexión mediante el transporte stdio.
- Descubrir las herramientas disponibles en un servidor.
- Consultar los nombres, descripciones y parámetros de las herramientas.
- Comprender cómo MCP permite utilizar servidores desarrollados por diferentes proveedores.

## Requisitos previos

Para realizar este laboratorio necesitás:

- Python 3.11 o superior.
- Visual Studio Code.
- Extensión Python para Visual Studio Code.
- Node.js y npm instalados.
- Conexión a Internet para instalar las dependencias.

No se requiere una API Key ni acceso a un modelo de inteligencia artificial.

## Arquitectura del laboratorio

Utilizaremos dos archivos:

| Archivo | Responsabilidad |
|---|---|
| `client.py` | Conectarse al servidor MCP y descubrir sus herramientas. |
| `mcp-config.json` | Definir cómo iniciar el servidor MCP externo. |

El servidor que utilizaremos se llama **Filesystem MCP Server**.

Es una implementación de referencia del proyecto Model Context Protocol que proporciona herramientas para trabajar con archivos y directorios.

El servidor se encuentra disponible como paquete de npm:

`@modelcontextprotocol/server-filesystem`

En este laboratorio utilizaremos el servidor en modo de solo lectura.

El cliente iniciará el servidor mediante `npx` y establecerá una comunicación utilizando el transporte **stdio**.

No implementaremos un servidor propio ni ejecutaremos sus herramientas. Solamente descubriremos las capacidades que expone.

---

## Paso 1. Crear el proyecto en Visual Studio Code

### 1.1. Crear el directorio del proyecto

1. Abrí Visual Studio Code.
2. Seleccioná **File > Open Folder**.
3. Creá una carpeta llamada `laboratorio-mcp-externo`.
4. Abrí esa carpeta en Visual Studio Code.

### 1.2. Crear los archivos

Desde el explorador de archivos de Visual Studio Code, creá los siguientes archivos:

```text
laboratorio-mcp-externo/
├── client.py
└── mcp-config.json
```

Todos los archivos estarán ubicados en el mismo directorio.

### 1.3. Abrir la terminal integrada

Seleccioná:

**Terminal > New Terminal**

Verificá que la terminal esté ubicada dentro del directorio `laboratorio-mcp-externo`.

---

## Paso 2. Instalar el SDK de MCP

El SDK oficial de MCP para Python proporciona las clases necesarias para implementar clientes y establecer comunicaciones mediante el protocolo MCP.

Desde la terminal integrada de Visual Studio Code, ejecutá:

```bash
pip install mcp
```

Esperá a que finalice la instalación.

### 2.1. Verificar Node.js

Filesystem MCP Server está desarrollado utilizando Node.js.

Para verificar que Node.js se encuentra instalado, ejecutá:

```bash
node --version
```

Luego verificá que `npx` esté disponible:

```bash
npx --version
```

Ambos comandos deberían mostrar sus respectivas versiones.

---

## Paso 3. Crear el archivo de configuración

El cliente necesita conocer cómo iniciar el servidor MCP externo.

Para ello utilizaremos un archivo JSON que contendrá el comando y los argumentos necesarios.

### 3.1. Preparar un directorio de prueba

Creá el siguiente directorio en Windows:

```text
C:\Temp\mcp-demo
```

Este directorio será el único que autorizaremos para el acceso del servidor Filesystem.

### 3.2. Configurar el servidor

Abrí el archivo `mcp-config.json` e ingresá:

```json
{
  "servers": {
    "Filesystem": {
      "command": "npx.cmd",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "--read-only",
        "C:\\Temp\\mcp-demo"
      ]
    }
  }
}
```

Guardá el archivo.

### 3.3. Comprender la configuración

**servers**

Agrupa las configuraciones de los servidores MCP que el cliente puede utilizar.

**Filesystem**

Es el identificador que utilizaremos para seleccionar el servidor.

**command**

```json
"command": "npx.cmd"
```

Indica que el servidor se iniciará utilizando `npx`, mediante su ejecutable de Windows.

**args**

```json
"args": [
  "-y",
  "@modelcontextprotocol/server-filesystem",
  "--read-only",
  "C:\\Temp\\mcp-demo"
]
```

Los argumentos indican:

- `-y`: permite que `npx` continúe sin solicitar confirmación para instalar el paquete.
- `@modelcontextprotocol/server-filesystem`: identifica el servidor MCP que queremos ejecutar.
- `--read-only`: habilita únicamente las herramientas de lectura y consulta.
- `C:\\Temp\\mcp-demo`: indica el directorio al que el servidor puede acceder.

Cuando el cliente establezca la conexión, `npx` iniciará el servidor MCP.

Si el paquete todavía no se encuentra disponible localmente, `npx` podrá descargarlo desde npm.

**Importante:** el servidor tendrá acceso al directorio autorizado, pero en este laboratorio solamente consultaremos las herramientas disponibles. No realizaremos operaciones sobre archivos.

---

## Paso 4. Crear el cliente MCP

Ahora desarrollaremos un cliente Python que:

1. Lea el archivo de configuración.
2. Obtenga el comando necesario para iniciar el servidor.
3. Establezca una conexión mediante stdio.
4. Inicialice una sesión MCP.
5. Descubra las herramientas disponibles.
6. Muestre sus nombres, descripciones y parámetros.

### 4.1. Implementar el cliente

Abrí el archivo `client.py` e ingresá:

```python
import asyncio
import json

from pathlib import Path

from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client


# Leer el archivo de configuración
config = json.loads(
    Path("mcp-config.json").read_text(encoding="utf-8")
)

print("Configuración encontrada:")
print(config)


# Obtener la configuración del servidor Filesystem
server_config = config["servers"]["Filesystem"]

print("\nConfiguración del servidor Filesystem:")
print(server_config)


# Preparar los parámetros de conexión
server_params = StdioServerParameters(
    command=server_config["command"],
    args=server_config["args"]
)


async def main():

    print("\nEjecutando cliente MCP...")

    # Iniciar el servidor y establecer la conexión
    async with stdio_client(server_params) as (read, write):

        async with ClientSession(read, write) as session:

            # Inicializar la sesión MCP
            await session.initialize()

            print("Sesión MCP iniciada correctamente.")

            # Descubrir herramientas
            herramientas = await session.list_tools()

            print("\nHerramientas disponibles:")

            for herramienta in herramientas.tools:

                print(
                    f"\n{herramienta.name} - "
                    f"{herramienta.description}"
                )

                # Mostrar los parámetros de la herramienta
                for nombre, parametro in herramienta.input_schema.get(
                    "properties", {}
                ).items():

                    print(
                        f"  {nombre} - "
                        f"{parametro.get('type', 'sin tipo')} - "
                        f"{parametro.get('description', 'sin descripción')}"
                    )


asyncio.run(main())
```

Guardá el archivo.

---

## Paso 5. Comprender el código del cliente

### 5.1. Lectura de la configuración

```python
config = json.loads(
    Path("mcp-config.json").read_text(encoding="utf-8")
)
```

El cliente lee el archivo JSON que contiene la configuración de conexión.

No necesita conocer el código fuente del servidor Filesystem.

### 5.2. Obtención de la configuración del servidor

```python
server_config = config["servers"]["Filesystem"]
```

Seleccionamos la configuración correspondiente al servidor que queremos utilizar.

### 5.3. Preparación de la conexión

```python
server_params = StdioServerParameters(
    command=server_config["command"],
    args=server_config["args"]
)
```

`StdioServerParameters` define cómo iniciar el proceso del servidor.

En nuestro ejemplo, el comando será `npx.cmd`, que iniciará Filesystem MCP Server.

### 5.4. Establecimiento de la conexión

```python
async with stdio_client(server_params) as (read, write):
```

`stdio_client` inicia el servidor como un proceso independiente y establece los canales de comunicación.

### 5.5. Inicialización de la sesión

```python
async with ClientSession(read, write) as session:
    await session.initialize()
```

`ClientSession` administra la comunicación MCP.

La llamada a `initialize()` realiza la inicialización de la sesión y el intercambio inicial de información entre cliente y servidor.

### 5.6. Descubrimiento de herramientas

```python
herramientas = await session.list_tools()
```

El cliente solicita al servidor la lista de herramientas disponibles.

El servidor devuelve información sobre cada herramienta, incluyendo:

- Nombre.
- Descripción.
- Parámetros de entrada.
- Tipos de datos esperados.

### 5.7. Consulta de los parámetros

```python
for nombre, parametro in herramienta.input_schema.get(
    "properties", {}
).items():

    print(
        f"  {nombre} - "
        f"{parametro.get('type', 'sin tipo')} - "
        f"{parametro.get('description', 'sin descripción')}"
    )
```

El cliente recorre el esquema de entrada de cada herramienta.

De esta manera puede mostrar sus parámetros sin conocer previamente qué herramientas proporciona el servidor.

---

## Paso 6. Ejecutar el cliente

Desde la terminal integrada de Visual Studio Code, ejecutá:

```bash
python client.py
```

### Resultado esperado

El cliente mostrará:

1. La configuración encontrada.
2. La configuración del servidor Filesystem.
3. Un mensaje indicando que la sesión MCP se inició correctamente.
4. La lista de herramientas disponibles.
5. Los parámetros de cada herramienta.

Entre las herramientas que puede exponer Filesystem MCP Server en modo de solo lectura se encuentran:

- `read_text_file`: permite leer el contenido de un archivo de texto.
- `list_directory`: permite consultar el contenido de un directorio.
- `search_files`: permite buscar archivos.
- `get_file_info`: permite consultar información de un archivo o directorio.
- `list_allowed_directories`: permite consultar los directorios autorizados.

La lista exacta dependerá de la versión del servidor instalada.

Para cada herramienta, el cliente mostrará también los parámetros definidos en su esquema de entrada.

---

## Paso 7. Analizar el funcionamiento

### ¿Qué ocurrió?

Al ejecutar el cliente:

1. Se leyó el archivo `mcp-config.json`.
2. Se identificó el comando necesario para iniciar Filesystem MCP Server.
3. Se inició el servidor mediante `npx`.
4. Se estableció una conexión MCP utilizando stdio.
5. Se inicializó la sesión.
6. Se consultaron las herramientas disponibles.
7. Se obtuvieron los esquemas de entrada.
8. Se mostraron los nombres, descripciones y parámetros.

### ¿Qué demostramos?

El cliente pudo descubrir las capacidades de un servidor MCP desarrollado por terceros.

No fue necesario:

- Implementar el servidor.
- Importar sus funciones.
- Conocer su código fuente.
- Definir manualmente las herramientas disponibles.

El cliente obtuvo esta información utilizando el protocolo MCP.

Además, no ejecutamos ninguna herramienta del servidor. Solamente consultamos sus capacidades.

---

## Conclusiones

En este laboratorio implementamos un cliente MCP utilizando Python y Visual Studio Code para conectarnos a un servidor desarrollado por terceros.

Aprendimos que:

- **Los servidores MCP pueden ser desarrollados por terceros:** no es necesario implementar un servidor propio para utilizar sus capacidades.
- **El cliente se conecta mediante una configuración:** utiliza los parámetros definidos en un archivo JSON para iniciar el servidor.
- **MCP permite descubrir herramientas:** mediante `list_tools()` el cliente obtiene las capacidades disponibles.
- **Las herramientas proporcionan esquemas de entrada:** el cliente puede conocer sus parámetros y tipos de datos.
- **El cliente no necesita conocer la implementación interna:** la comunicación se realiza mediante el protocolo MCP.

### Consideración final

En este laboratorio utilizamos Filesystem MCP Server, una implementación de referencia del proyecto oficial MCP.

El servidor se ejecutó como un proceso independiente y el cliente se comunicó con él mediante stdio.

El mismo mecanismo permite desarrollar clientes capaces de conectarse a otros servidores MCP compatibles, siempre que se configure correctamente el mecanismo de conexión.

**MCP permite que una aplicación descubra las capacidades de servidores externos sin depender de la implementación interna de cada uno.**

---

## Referencias

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [SDK oficial de MCP para Python](https://github.com/modelcontextprotocol/python-sdk)
- [Servidores MCP de referencia](https://github.com/modelcontextprotocol/servers?tab)
- [Filesystem MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem?pubDate=20260503)
