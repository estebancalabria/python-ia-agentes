# Laboratorio: Creación y consumo de un servidor MCP con Python en Google Colab

## Objetivo

Crear un servidor MCP (Model Context Protocol) utilizando Python y Google Colab, exponer una herramienta y desarrollar un cliente capaz de descubrirla y ejecutarla.

Al finalizar el laboratorio, habrás implementado una comunicación entre un cliente y un servidor MCP utilizando el SDK oficial de Python.

## En este laboratorio aprenderá

- Comprender el propósito de Model Context Protocol (MCP).
- Crear un servidor MCP utilizando Python.
- Exponer funciones de Python como herramientas MCP.
- Implementar un cliente MCP.
- Descubrir las herramientas disponibles en un servidor.
- Invocar herramientas mediante el protocolo MCP.
- Interpretar las respuestas devueltas por el servidor.

## Pasos detallados

### Paso 1. Abrir Google Colab

Google Colab es un entorno que permite escribir y ejecutar código Python directamente desde el navegador, sin necesidad de instalar Python en el equipo.

1. Abrí tu navegador web.
2. Ingresá a [Google Colab](https://colab.research.google.com/).
3. Iniciá sesión con tu cuenta de Google si es necesario.
4. Seleccioná **Nuevo cuaderno**.
5. Cambiá el nombre del cuaderno a `Laboratorio_MCP`.

El cuaderno está compuesto por celdas que permiten ejecutar código Python de manera independiente.

Para ejecutar una celda, presioná el botón ▶ ubicado a su izquierda o utilizá `Shift + Enter`.

### Paso 2. Instalar el SDK de MCP

Antes de crear el servidor, necesitamos instalar el SDK oficial de MCP para Python.

En la primera celda del cuaderno, ingresá:

```python
!pip install mcp
```

Ejecutá la celda y esperá a que finalice la instalación.

Esta biblioteca proporciona las herramientas necesarias para implementar servidores y clientes MCP.

### Paso 3. Crear el servidor MCP

MCP (Model Context Protocol) es un protocolo abierto que permite estandarizar la comunicación entre aplicaciones de inteligencia artificial y herramientas o fuentes de información externas.

Un servidor MCP expone capacidades que pueden ser descubiertas y utilizadas por un cliente.

En este ejercicio, crearemos un servidor llamado `ServidorDemo` que ofrecerá una herramienta para sumar dos números.

**Creación del servidor**

Agregá una nueva celda e ingresá el siguiente código:

```python
from mcp.server import MCPServer

mcp = MCPServer("ServidorDemo")

@mcp.tool()
def sumar(a: int, b: int) -> int:
    """Suma dos números."""
    return a + b

print("Servidor MCP creado")
```

Ejecutá la celda.

**Resultado esperado:**

```text
Servidor MCP creado
```

**Explicación del código**

- `MCPServer`: permite crear un servidor MCP.
- `ServidorDemo`: identifica al servidor.
- `@mcp.tool()`: registra una función de Python como herramienta MCP.
- `sumar(a, b)`: recibe dos números enteros y devuelve su suma.
- `"""Suma dos números."""`: proporciona una descripción que los clientes pueden consultar.

**Importante:** en este paso hemos creado y configurado el servidor MCP, pero todavía no hemos ejecutado ninguna herramienta.

### Paso 4. Conectar el cliente MCP y ejecutar la herramienta

Un cliente MCP es una aplicación capaz de conectarse con un servidor MCP para descubrir y utilizar sus capacidades.

En este laboratorio, el cliente realizará dos operaciones:

1. Consultar las herramientas disponibles.
2. Invocar la herramienta `sumar`.

Agregá una nueva celda e ingresá:

```python
from mcp import Client

async with Client(mcp) as cliente:

    # Descubrir herramientas
    herramientas = await cliente.list_tools()

    print("Herramientas disponibles:")
    for herramienta in herramientas.tools:
        print(f"- {herramienta.name}: {herramienta.description}")

    # Invocar herramienta
    resultado = await cliente.call_tool(
        "sumar",
        {"a": 10, "b": 20}
    )

    print("Resultado:", resultado.content[0].text)
```

Ejecutá la celda.

**Resultado esperado:**

```text
Herramientas disponibles:
- sumar: Suma dos números.
Resultado: 30
```

### Paso 5. Comprender la comunicación entre cliente y servidor

Analicemos las operaciones realizadas.

**1. Conexión con el servidor**

```python
async with Client(mcp) as cliente:
```

Se establece una conexión entre el cliente y el servidor MCP creado anteriormente.

En este laboratorio utilizamos una conexión en memoria, por lo que no necesitamos configurar direcciones de red ni puertos.

**2. Descubrimiento de herramientas**

```python
herramientas = await cliente.list_tools()
```

El cliente solicita al servidor la lista de herramientas disponibles.

El servidor responde proporcionando información sobre cada herramienta, incluyendo:

- Nombre.
- Descripción.
- Parámetros de entrada.
- Tipos de datos esperados.

Esto permite que el cliente conozca las capacidades del servidor sin necesidad de implementar directamente sus funciones.

**3. Invocación de una herramienta**

```python
resultado = await cliente.call_tool(
    "sumar",
    {"a": 10, "b": 20}
)
```

El cliente solicita ejecutar la herramienta `sumar`, enviando los argumentos correspondientes.

El servidor procesa la solicitud, ejecuta la función y devuelve el resultado.

**4. Obtención de la respuesta**

```python
print("Resultado:", resultado.content[0].text)
```

El cliente accede al contenido de la respuesta y muestra el resultado obtenido.

En nuestro ejemplo:

**10 + 20 = 30**

## Conclusiones

En este laboratorio implementamos un ejemplo funcional de comunicación mediante Model Context Protocol utilizando Python y Google Colab.

Aprendimos que:

- **El servidor MCP expone capacidades:** las funciones de Python pueden registrarse como herramientas mediante `@mcp.tool()`.
- **El cliente descubre las herramientas:** utilizando `list_tools()`, puede conocer las capacidades disponibles y sus parámetros.
- **El cliente invoca herramientas:** mediante `call_tool()`, puede solicitar su ejecución y recibir los resultados.
- **MCP estandariza la interacción:** el cliente no necesita conocer la implementación interna de las funciones que ofrece el servidor.

### Consideración final

En este laboratorio, el cliente y el servidor se ejecutan dentro del mismo entorno de Google Colab y se comunican mediante una conexión MCP en memoria.

En escenarios reales, los servidores MCP también pueden ejecutarse como procesos independientes y comunicarse con clientes mediante transportes como **stdio** o **Streamable HTTP**.

El mismo concepto permite integrar herramientas externas con aplicaciones y asistentes de inteligencia artificial, como GitHub Copilot.

**MCP no ejecuta inteligencia artificial por sí mismo. Su función es proporcionar un mecanismo estandarizado para que las aplicaciones puedan descubrir y utilizar herramientas y recursos externos.**
