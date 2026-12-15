# Laboratorio: Integración de un servidor MCP local con GitHub Copilot

## Objetivo

Crear un servidor MCP (Model Context Protocol) utilizando Python, configurarlo en Visual Studio Code e integrarlo con GitHub Copilot para que un agente de inteligencia artificial pueda descubrir e invocar sus herramientas.

A diferencia del laboratorio anterior, donde el cliente y el servidor se comunicaban en memoria dentro de Google Colab, en este ejercicio GitHub Copilot actuará como cliente MCP y ejecutará el servidor como un proceso independiente.

## En este laboratorio aprenderá

- Crear un servidor MCP local utilizando Python.
- Exponer funciones de Python como herramientas MCP.
- Comprender el funcionamiento del transporte stdio.
- Configurar un servidor MCP en GitHub Copilot.
- Descubrir las herramientas disponibles desde GitHub Copilot.
- Invocar herramientas MCP mediante instrucciones en lenguaje natural.
- Observar cómo un agente de IA utiliza herramientas externas.

## Requisitos previos

Para realizar este laboratorio necesitará:

- Python instalado en el equipo.
- Visual Studio Code.
- La extensión GitHub Copilot instalada y configurada.
- Acceso a GitHub Copilot Chat.
- Conexión a Internet para instalar las dependencias.

## Pasos detallados

### Paso 1. Crear un proyecto en Visual Studio Code

1. Abrí Visual Studio Code.
2. Seleccioná **File > Open Folder**.
3. Creá una carpeta llamada `Laboratorio-MCP-Copilot`.
4. Seleccioná esa carpeta y abrila en Visual Studio Code.
5. Abrí una terminal desde **Terminal > New Terminal**.

Todos los archivos del laboratorio se crearán dentro de esta carpeta.

### Paso 2. Instalar el SDK de MCP

El SDK oficial de MCP para Python proporciona las clases y funciones necesarias para crear servidores y exponer herramientas.

En la terminal de Visual Studio Code, ejecutá:

```bash
pip install mcp
```

Esperá a que finalice la instalación.

Para comprobar que el SDK está instalado, ejecutá:

```bash
pip show mcp
```

El comando mostrará información sobre el paquete instalado, incluyendo su versión.

### Paso 3. Crear el servidor MCP

MCP (Model Context Protocol) es un protocolo abierto que estandariza la comunicación entre aplicaciones de inteligencia artificial y herramientas o fuentes de información externas.

Un servidor MCP puede exponer herramientas que los clientes descubren e invocan mediante el protocolo.

En este ejercicio crearemos un servidor llamado `ServidorDemo`, que ofrecerá una herramienta para sumar dos números enteros.

**Crear el archivo del servidor**

1. En el explorador de archivos de Visual Studio Code, seleccioná **New File**.
2. Asignale el nombre `servidor.py`.
3. Incorporá el siguiente código:

```python
from mcp.server import MCPServer

mcp = MCPServer("ServidorDemo")

@mcp.tool()
def sumar(a: int, b: int) -> int:
    """
    Suma dos números enteros.

    Args:
        a: Primer número que se desea sumar.
        b: Segundo número que se desea sumar.

    Returns:
        Resultado de la suma.
    """
    return a + b

if __name__ == "__main__":
    mcp.run()
```

4. Guardá el archivo.

**Explicación del código**

- `MCPServer`: crea una instancia de servidor MCP.
- `ServidorDemo`: establece el nombre del servidor.
- `@mcp.tool()`: registra la función como herramienta MCP.
- `sumar(a: int, b: int)`: define los parámetros que recibe la herramienta.
- `-> int`: indica el tipo de dato devuelto.
- El docstring documenta la finalidad de la herramienta y sus parámetros.
- `mcp.run()`: inicia el servidor MCP.

**¿Cómo conoce el cliente los parámetros de la herramienta?**

El SDK genera automáticamente un esquema de entrada a partir de la firma de la función Python.

En nuestro ejemplo, el esquema indica que la herramienta `sumar` recibe dos parámetros obligatorios:

- `a`: número entero.
- `b`: número entero.

Esta información puede ser descubierta por cualquier cliente MCP compatible.

### Paso 4. Comprender el transporte stdio

En este laboratorio utilizaremos el transporte **stdio** (Standard Input/Output).

Este mecanismo permite que dos procesos intercambien mensajes utilizando sus canales estándar de entrada y salida.

Cuando GitHub Copilot se conecta a nuestro servidor:

1. Inicia el archivo `servidor.py` como un proceso independiente.
2. Establece la comunicación mediante stdin y stdout.
3. Consulta las herramientas disponibles.
4. Envía solicitudes para ejecutar herramientas.
5. Recibe los resultados.

**Importante:** no es necesario iniciar manualmente un servidor HTTP ni configurar puertos.

GitHub Copilot se encargará de iniciar el proceso cuando necesite conectarse.

### Paso 5. Configurar el servidor MCP en GitHub Copilot

Para que GitHub Copilot pueda utilizar nuestro servidor, debemos registrar el comando que permite ejecutarlo.

En la configuración nativa de GitHub Copilot se utiliza un archivo llamado `mcp-config.json`.

**Crear la configuración**

1. Abrí la paleta de comandos de Visual Studio Code con `Ctrl + Shift + P`.
2. Ejecutá **Chat: Open Customizations**.
3. Seleccioná **MCP Servers**.
4. Elegí **Add Server**.
5. Seleccioná el transporte **stdio**.
6. Configurá el comando de Python y la ruta del archivo `servidor.py`.
7. Guardá la configuración en **Copilot Global**.

También podés realizar la configuración manualmente.

El archivo global se encuentra en:

`~/.copilot/mcp-config.json`

Su contenido debe incluir una definición equivalente a:

```json
{
  "mcpServers": {
    "servidorDemo": {
      "type": "stdio",
      "command": "python",
      "args": [
        "C:/MCP/Laboratorio-MCP-Copilot/servidor.py"
      ],
      "tools": ["*"]
    }
  }
}
```

**Importante***

- Reemplazá la ruta del ejempl* por la ubicación real de `servido*.py`.
- El comando `python` debe u*ilizar el intérprete donde instala*te el SDK de MCP.
- Si Python no e*tá disponible mediante ese comando* utilizá la ruta absoluta del ejec*table.
- `tools: ["*"]` permite qu* Copilot tenga disponibles todas l*s herramientas expuestas por el se*vidor.

Si el archivo de configura*ión ya contiene otros servidores M*P, agregá `servidorDemo` sin elimi*ar las configuraciones existentes.*
### Paso 6. Comprobar la conexión*con el servidor

1. Abrí GitHub Co*ilot Chat en Visual Studio Code.
2* Seleccioná el entorno **Copilot***
3. Abrí **Chat: Open Customizatio*s**.
4. Ingresá en **MCP Servers***
5. Localizá `servidorDemo`.
6. Co*probá que el servidor esté habilit*do y pueda iniciarse.

Si la confi*uración es correcta, GitHub Copilo* podrá establecer una conexión con*el servidor MCP.

El servidor ofre*erá la herramienta `sumar`.

### P*so 7. Invocar la herramienta desde*GitHub Copilot

Ahora utilizaremos*lenguaje natural para solicitar un* operación.

En GitHub Copilot Cha*, escribí:

> Utilizá la herramien*a sumar del servidorDemo para suma* 125 y 375. Mostrame el resultado.*
GitHub Copilot deberá identificar*la herramienta MCP disponible y ge*erar una invocación con los argume*tos correspondientes.

Conceptualm*nte, la solicitud será equivalente*a:

```json
{
  "name": "sumar",
 *"arguments": {
    "a": 125,
    "*": 375
  }
}
```

**Resultado espe*ado:**

```text
500
```

Durante l* ejecución, GitHub Copilot puede m*strar la herramienta que está util*zando y solicitar autorización par* ejecutarla.

Aceptá la invocación*cuando corresponda.

### Paso 8. O*servar cómo GitHub Copilot utiliza*MCP

Analicemos lo que sucedió dur*nte la ejecución.

**1. Descubrimi*nto de herramientas**

GitHub Copi*ot obtiene la lista de herramienta* disponibles en el servidor MCP.

*ara cada herramienta, el servidor *roporciona información como:

- No*bre.
- Descripción.
- Parámetros d* entrada.
- Tipos de datos.
- Pará*etros obligatorios.

**2. Selecció* de la herramienta**

A partir de *a instrucción del usuario y de las*herramientas disponibles, el agent* identifica que `sumar` permite re*olver la solicitud.

**3. Construc*ión de los argumentos**

GitHub Co*ilot utiliza el esquema publicado *or el servidor para construir los *rgumentos necesarios:

```json
{
 *"a": 125,
  "b": 375
}
```

**4. I*vocación de la herramienta**

El c*iente MCP envía la solicitud al se*vidor mediante el transporte stdio*

**5. Ejecución**

El servidor ej*cuta la función Python:

```python*return a + b
```

**6. Respuesta***
El servidor devuelve el resultado*al cliente MCP.

GitHub Copilot re*ibe la respuesta y la utiliza para*responder al usuario.

**La difere*cia fundamental respecto del labor*torio anterior es que ahora no esc*ibimos manualmente la invocación m*diante `call_tool()`.**

GitHub Co*ilot descubre la herramienta, inte*preta la solicitud del usuario y c*nstruye los argumentos necesarios.*
## Conclusiones

En este laborato*io creamos un servidor MCP local y*lo integramos con GitHub Copilot e* Visual Studio Code.

Aprendimos q*e:

- **Un servidor MCP puede ejec*tarse como un proceso independient*:** no necesita formar parte de la*aplicación que lo consume.
- **Las*funciones de Python pueden exponer*e como herramientas:** mediante `@*cp.tool()`, el SDK publica sus capacidades.
- **El descubrimiento es dinámico:** el cliente MCP puede consultar las herramientas disponibles y conocer sus parámetros.
- **GitHub Copilot puede actuar como cliente MCP:** descubre herramientas, construye argumentos y solicita su ejecución.
- **stdio permite la comunicación local:** el cliente inicia el servidor y se comunica mediante los canales estándar del proceso.
