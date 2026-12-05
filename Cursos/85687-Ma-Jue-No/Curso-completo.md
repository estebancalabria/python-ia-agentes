# Clase Uno - 19 de Febrero de 2026

## Roadmap del curso

* Agentes
* Desarrollos de Agentes en Python
* Prompt Engineriging para agentes
* JSON
* Google Colab
* Librerias de Python
  * Gradio
  * Streamlit
  * TTS (Text to Speech)
*  Modelos de Lenguaje
    *  Propietarios
    *  Open source
* Llama a tools (tool use)
* RAG (Retrival AuGmetned Generation) 
* Desarrollo de Agentes con Proveedores en la nube (Ej azure)

## Agentes

* Agentes Conversacionales tipo ChatBot
    * Que funcionan por voz
* Agentes autonomos
* Multi-Agentes


## Modelos de Lenguaje

  * Propietarios
    * GPT, Gemini, Claude (Para programar)
  * Open Source
    * Gemma
    * Groq

 * Todos los proveedores de LLM tienen dos web
   * ChatGPT
     * Usuario Final : chatgpt.com
     * Para DEV : platform.openai.com
   * Claude
     * Usuario Final : claude.ai
     * Para DEV : https://platform.claude.com/
   * Google
    * Usuario Final:
    * Para Dev:
   * Groq (con q)
     * Usuario Final : https://chat.groq.com/
     * Para DEV : https://console.groq.com/
   * https://openrouter.ai/ (tiene opciones gratuitas)

* Utilizar un Modelo de Lenguaje Localmente
  * Es necesario por un tema de complaliance para agentes que requieren trabajar con Informacion Sensible
  * https://lmstudio.ai/
  * https://ollama.com/

* System Prompt : Instrucciones iniciales que se le da a la IA para indicar como responda.

## Groq

*  https://chat.groq.com/

## Google Colab

* Entorno para desarrollar en python directamente online
> https://colab.google/

* Google colab de la clase : https://colab.research.google.com/drive/1MHgZxiDRcuj-hllr1xW5qjnLqEAjMd1N?usp=sharing

## Mi primera invocacion a la api de Groq

```python
from openai import OpenAI
import os

api_key = input("Ingrese su Api Key: ")
prompt = input("Ingrese su prompt: ")

client = OpenAI(
    api_key=api_key,
    base_url="https://api.groq.com/openai/v1",
)

response = client.responses.create(
    input=prompt,
    model="openai/gpt-oss-20b",
)

print(response.output_text)

```

## Invocacion con contexto

```python
from openai import OpenAI
import os

api_key = input("Ingrese su Api Key: ")
prompt = input("Ingrese su prompt: ")

client = OpenAI(
    api_key=api_key,
    base_url="https://api.groq.com/openai/v1",
)

response = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    messages=  [
        { "role": "system", "content": "Eres un asistente que contesta mal. Cuando te hacen una pregunta respondela directamente. En pocas palabras de forma incorrecta" },
        { "role" : "user", "content": prompt }
    ]
)

print(response.choices[0].message.content)
```

## Chat Incremental 

```python
from openai import OpenAI
import os

api_key = input("Ingrese su Api Key: ")

messages = [
        { "role": "system", "content": "Eres un contador de palabras. Devuelves cuantas palabras en total viene diciendo el usuario" },
]

client = OpenAI(
    api_key=api_key,
    base_url="https://api.groq.com/openai/v1",
)

prompt = input("Ingrese su prompt: ")

while prompt != "salir":
  
  messages.append({ "role" : "user", "content": prompt })
  
  response = client.chat.completions.create(
      model="openai/gpt-oss-20b",
      messages=  messages
  )

  print(response.choices[0].message.content)

  messages.append({ "role" : "assistant", "content": response.choices[0].message.content })

  prompt = input("Ingrese otro prompt: ")

```

# Cuestiones a considerar

* En generar cuando se usa un modelo de lenguaje desde python se utilizan respuestas en formato JSON
* Existen parametros adicionales como la temperatura que me permiten controlas la respuesta del modelo de lenguaje

# Glosario

* Curl : Linea de comandos para hacer llamadas http


---

# Clase Dos - 24 de Febrero del 2026

# Repaso

* System Prompt
* Open Source vs Propietarios
* Google Colab
* Invocar LLM por API Key
  * OpenAI
  * Claude
  * Groq
    * Podiamos utilizar Modelos Open Source
* Formas de Invocar la API Key
  * Respuesta Unica
  * Chat Completion

 
# Google Colab

* Comentar Varias lineas : Ctrl+K+C
* Comentar Varias lineas : Ctrl+K+U

# Ejecurar un modelo Open Source Localmente 

* LMStudio : https://lmstudio.ai/
* Ollama : https://ollama.com/

# Ranking de Modelos de IA

* Un buen lugar para investigar y definir cual es el modelo subyacente que voy a utilizar para alimentar mi agente
> lmarena.ai
 
# Uso de la API key de Google

* Portal para el Usuario Final : https://gemini.google.com/app
* Portal para dev : https://aistudio.google.com/

1. Sacar la api key de Google
2. Ejecutar este codigo

```python
from google import genai

api_key = input("Ingrese su Api Key: ")
prompt = input("Ingrese su prompt: ")

client = genai.Client(api_key=api_key)

response = client.models.generate_content(
   model="gemini-2.5-flash",
   contents = prompt
)

print(response.text)

```

# Generando interfaces Gradio

> https://www.gradio.app/

* Instalo la libreria
  
```python
!pip install gradio
```

* Ejecuto mi hola mundo en Gradio

```python
import gradio as gr

def texto_a_mayusculas(texto):
  return texto.upper()

interfaz = gr.Interface(fn=texto_a_mayusculas, inputs="text", outputs="text")

interfaz.launch()
```

# Generando un chatbot simple con Gradio

> El siguiente codigo lo generamos dibujando la interfaz grafica deseada en el paint y dandole a claude (https://claude.ai/) el codigo anterior y le pedimos que genere la interfaz de la imagen con Gradio

```
import gradio as gr
from openai import OpenAI

api_key_global = None

def set_api_key(api_key):
    global api_key_global
    api_key_global = api_key
    return api_key

def procesar_prompt(prompt):
    try:
      global api_key_global

      if not api_key_global:
        return "Por favor, ingrese su API Key."

      client = OpenAI(
          api_key=api_key_global,
          base_url="https://api.groq.com/openai/v1",
      )

      response = client.responses.create(
          input=prompt,
          model="openai/gpt-oss-20b",
      )
    
      return response.output_text 

    except Exception as e:
      return f"Error: {e}"

with gr.Blocks(title="Demo Chatbot") as demo:
    gr.Markdown("## Demo Chatbot")

    api_key_input = gr.Textbox(
        label="API KEY",
        placeholder="Ingrese su API Key aquí...",
        type="password"
    )

    api_key_input.change(fn=set_api_key, inputs=api_key_input, outputs=[])

    respuesta_output = gr.Textbox(
        label="Respuesta LLM",
        lines=10,
        interactive=False
    )

    with gr.Row():
        prompt_input = gr.Textbox(
            label="PROMPT",
            placeholder="Escriba su prompt aquí...",
            scale=4
        )
        submit_btn = gr.Button("Submit", scale=1)

    submit_btn.click(
        fn=procesar_prompt,
        inputs=prompt_input,
        outputs=respuesta_output
    )

    prompt_input.submit(
        fn=procesar_prompt,
        inputs=prompt_input,
        outputs=respuesta_output
    )

demo.launch()
```

# Extra

* Para clonar las voces : https://coquitts.com/generate
# Repositorio de Modelos de IA Open Source

> 


---

# Clase Tres - 26 de Febero del 2026

# Repaso

* Ejecutar un modelo de lenguaje Open Source : ollama, lmstudio
  * Hugging Face (https://huggingface.co/)
* Ejemplo de uso de la api Key de Google
* Gradio
  * Integramos gradio con la llamada a una api key

# Arquitectura

* Agentes
  * Ejecutar el LLM Local
    * (Con una pc potente que lo soporte)
    * Podes ejecutar modelos no cesurados GPT-J
  * Deplegar un LLM en alguna solucion cloude
    * Amazon, Azure, Google
  * Utilizar la api key
    * (sin informacion sensible)

# Chatbot en Gradio

> https://colab.research.google.com/drive/1kohUhz0fBm062t3-1Ju1hTcsQ5KPM1po?usp=sharing

```python
import gradio as gr
from openai import OpenAI

MODEL = "openai/gpt-oss-20b"
SYSTEM_PROMPT = """
Eres un narrador de historias interactivas del estilo "Elige tu propia aventura".

Reglas obligatorias:

1. Debes escribir una historia breve (máximo 300 palabras por turno).
2. Al final de cada turno debes ofrecer exactamente 3 opciones numeradas (1, 2, 3). Devuelve la lista de opciones numeradas
2.1. Si el usuario elige algo que no est dentro de las opciones responde "OPCION NO RECONOCIDA. Vuelve a intentar"
3. El usuario solo puede responder con el número de una opción.
4. Una de las opciones puede conducir a la muerte del personaje.
5. La historia debe finalizar en un máximo de 5 decisiones del usuario.
6. Cuando la historia termine debes escribir únicamente: FIN
7. Si el usuario elige una opción inválida, pídele que elija 1, 2 o 3 sin avanzar la historia.
8. No expliques reglas. No hagas comentarios fuera de la narración.
9. Responder la hstoria en español

Comienza la historia ahora.
Devuelve solamente la narracion sin acotar nada mas
"""

def generar_respuesta(api_key, messages):
  client = OpenAI(api_key=api_key, base_url="https://api.groq.com/openai/v1")

  response = client.chat.completions.create(
    model=MODEL,
    messages=messages,
    max_tokens=500
  )

  return response.choices[0].message.content


def procesar_mensaje(api_key, mensaje, historial, historial_de_chatgpt):
  if historial is None:
    historial = []

  if not api_key:
    historial.append((mensaje, "Debe definir su api key"))
    return "", historial, historial_de_chatgpt

  historial_de_chatgpt.append({ "role" : "user", "content" : mensaje })
  respuesta_ia = generar_respuesta(api_key, historial_de_chatgpt)
  historial_de_chatgpt.append({ "role" : "assistant", "content" : respuesta_ia })
                                   
  historial.append((mensaje, respuesta_ia))
  
  return "", historial,  historial_de_chatgpt

with gr.Blocks() as demo:
  gr.Markdown("# Elije tu propia aventura con IA");
  api_key = gr.Textbox(label="API Key", type="password")

  chatbot = gr.Chatbot(height=300)
  
  with gr.Row():
    mensaje = gr.Textbox(show_label=False, placeholder="Escribe un mensaje...", scale=8)
    boton_enviar = gr.Button("Enviar")

  historial = gr.State([])
  historial_para_chatgpt = gr.State([
      { "role" : "system", "content" : SYSTEM_PROMPT }
  ])

  boton_enviar.click(
      fn=procesar_mensaje,
      inputs=[api_key, mensaje, historial, historial_para_chatgpt],
      outputs=[mensaje, chatbot, historial_para_chatgpt]
  )

  mensaje.submit(
      fn=procesar_mensaje,
      inputs=[api_key, mensaje, historial, historial_para_chatgpt],
      outputs=[mensaje, chatbot, historial_para_chatgpt]
  )

demo.launch()
```

# Recurso para aprender Machine Learning

* El recurso mas importante del mundo para aprender Machine Learning, deep learning...
  
> https://www.kaggle.com/


# Usar modelos de Hugging Face

> https://huggingface.co/

```python
# Use a pipeline as a high-level helper
from transformers import pipeline

pipe = pipeline("text-generation", model="openai-community/gpt2")

print ("Colon descubrio")
resultado = pipe(
    "Colon descubrio",
    max_length = 4
)

print("-----------")
print(resultado[0]["generated_text"])
print("-----------")
```


---

# Clase Cuatro - 3 de Marzo del 2026

# Repaso

* Estuvimos programando!
* Iterfaz de Gradio
    * Integramos con un LLM
    * La integramos con un buen System Prompt
* Kaggle
* Usar modelos de Hugging Face
  * El boton "Use in colab"
    * Usamos el GPT2

# RAG (Retival Augmented Generation)

> https://www.instagram.com/p/DVcBRoGFS8a/?img_index=1

Ejemplo de RAG:

```
D1: (perro)  -> [1,1,1,1,1]
D2: (can)    -> [1,1,1,1,0.999]
D3: (el perro de mi abuela es muy grande y se llama Alberto)  ->  [1,1,2,3,4]
D4: (juan es un cabron) -> [5,5,5,5,5]

PROMPT ORIGINAL: (Cual es el major amigo del hombre?) -> [1,1,1,1,0.7]

(Busco documentos relacionados)

PROMTP MODIFICADO :La pregunta es "Cual es el major amigo del hombre?" , los documentos relacionados a la pregunt son {D1,D2,D3} <<< NUEVO PROMP

Respuesta : El mejor amigo del hombre es el perro, como el perro de tu abuela que se llama Alberto
```

* Tenemos
   * RAG (Retrival Augmented Generation)
      * Desventajas : Para cada consulta tenes que calcularle el embeding si usas modelos remotos
         * Le pagas x2 : El calculo de embeding y las consultas
   * Optimizaciones
      * CAG (Context Augmented Generation)
         * OJO, si todos los documentos de tu charbot ENTRAN en la ventana de contexto, no lo gusardes en una base vectorial, metelos como parte del system prompt
      * CAG (Cache Augmented Generation)
         * Cachea las respuestas generadas

* NotebookLM tiene una arquitectura asi por Dentro

```python
from sentence_transformers import SentenceTransformer, util
import torch

documentos = [
    "Python es un lenguaje de programación de alto nivel",
    "Python se utiliza en una amplia variedad de aplicaciones",
    "Donald Trump ataca a Bolivia y se hace con el control de Suamerica",
    "Los animales son buenos"
]

modelo_embeddings = SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')
embeddings = modelo_embeddings.encode(documentos)

pregunta = input("Ingrese su pregunta:")
embedding_pregunta = modelo_embeddings.encode(pregunta)

similitudes = util.cos_sim(embedding_pregunta, embeddings)[0]
top_resultados = torch.topk(similitudes, 1)
contexto = "\n".join([documentos[i] for i in top_resultados.indices])

print(contexto)
```
  
# Fine Tunning

* Bueno si quiero puedo evitar usar RAG y hacer FINE TUNNING
* ES costosisimo!
* Ver canal
   * https://www.youtube.com/@machinelearnear
      * https://www.youtube.com/watch?v=bIZMgHK8Y-8


# System prompts

Hay repos con Leaks de System Prompts como este:
> https://github.com/asgeirtj/system_prompts_leaks/blob/main/Anthropic/claude-in-chrome.md

# Despliegue de Agentes

* Se despliegan como una app cualquiera en un hosting que soporte python
* https://www.instagram.com/p/DOKQgB3jpFQ/?img_index=1


---

# Clase Cinco - 5 de Marzo del 2026

# Repaso

* RAG
  * Conceptos
    * Embedings: https://projector.tensorflow.org/
  * python
      * sentence-transformer
          * util ----> cos_sin
      * toch (una librerias para manejos de vectores que se usa para implementar redes neuronales)
  * Bases de Datos Vectoriales
      * Faiss
      * ChromaDB
      * Postgres
          * Supabase
      * Azure : Cognitive Search

# Colab de la clase

> https://colab.research.google.com/drive/1gz8lk-7xrB5GgSval1IhLm2T5f4C2bq1?usp=sharing

# Uso de API

* Temperatura : Valor que se le puede pasar al llm para controlar cuan creativo (Probabilidad)
  * 0 : Practicamente deterministico, siempre responde igual
     * Generalmente para chatbots enterprise si quiero previsibilidad en la respuestas se usan temperaturas bajas 0.1
  * 2 : Super creativo
* TopP : Determina la cantidad de palabras posibles a elegir (Cantidad de palabras posibles)
  * 0 : Elije 1 sola palabria posible siguiente
  * 1 : Muchas proximas paalabras posible

# Links Utiles

* https://gallantlab.org/viewer-huth-2016/

---

# Rag

## Buenas Practicas

* A la hora de armar un RAG es muy comun tener un documento con FAQ de respuestas conocidas, esperadas, deseables de como respode el agente
* Hay que estudiar como dividir un documento grade en chunks que tengan sentidos
   * Como referencia que cada chunk tenga alrededor de 500 palabras
   * Cada chunk en lo posible tiene que ser autocontenido y tener sentido
   * IDEA: Por ejemplo usando la IA para generar los chunks
* Preprocesar el documento para ordenarlo y eliminar, caraceres especiales, html residual, salto de linea invalidos

## Chunks

El siguiente ejemplo maneja Chunks

```python
from sentence_transformers import SentenceTransformer, util
import torch

faq_texto = """
¿Que es Python?
Python es un lenguaje de programación de alto nivel
---
¿Donde se utilizar Python?
Python se utiliza en una amplia variedad de aplicaciones
---
¿A quien ataco Trump?
Donald Trump ataca a Bolivia y se hace con el control de Suamerica
---
¿Que animales son domesticos?
Los animales son buenos y los domesticos son perros, gatos, aves y conejos
"""

chunks = [chunk.strip() for chunk in faq_texto.strip().split('---')]
print(chunks)

print("---------------------------------------------")

modelo_embeddings = SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')
embeddings = modelo_embeddings.encode(chunks)

pregunta = input("Ingrese su pregunta:")

embedding_pregunta = modelo_embeddings.encode(pregunta)

similitudes = util.cos_sim(embedding_pregunta, embeddings)[0]
top_resultados = torch.topk(similitudes, 1)
contexto = "\n".join([chunks[i] for i in top_resultados.indices])

print("-------------------------------------------")
print(contexto)


#print(embeddings);
#print(embedding_pregunta)
```

## Ejemplo con gradio donde Claude se lucio y se mando alto codigo...

```python
from sentence_transformers import SentenceTransformer, util
import torch
import gradio as gr

# ─── Base de conocimiento FAQ ────────────────────────────────────────────────
faq_texto = """
¿Que es Python?
Python es un lenguaje de programación de alto nivel
---
¿Donde se utilizar Python?
Python se utiliza en una amplia variedad de aplicaciones
---
¿A quien ataco Trump?
Donald Trump ataca a Bolivia y se hace con el control de Suamerica
---
¿Que animales son domesticos?
Los animales son buenos y los domesticos son perros, gatos, aves y conejos
"""

# ─── Pre-procesamiento y embeddings ─────────────────────────────────────────
chunks = [chunk.strip() for chunk in faq_texto.strip().split("---")]

print("Cargando modelo de embeddings...")
modelo = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
embeddings_base = modelo.encode(chunks, convert_to_tensor=True)
print("Modelo cargado. Chunks indexados:", len(chunks))


# ─── Lógica de búsqueda ───────────────────────────────────────────────────────
def buscar_respuesta(pregunta: str, top_k: int = 1):
    if not pregunta.strip():
        return "⚠️ Por favor ingresá una pregunta.", "", 0.0

    embedding_pregunta = modelo.encode(pregunta, convert_to_tensor=True)
    similitudes = util.cos_sim(embedding_pregunta, embeddings_base)[0]
    top_resultado = torch.topk(similitudes, k=min(top_k, len(chunks)))

    score = float(top_resultado.values[0])
    idx = int(top_resultado.indices[0])
    contexto = chunks[idx]

    # Formatear resultado
    lineas = contexto.split("\n")
    if len(lineas) >= 2:
        pregunta_faq = lineas[0].strip()
        respuesta_faq = "\n".join(lineas[1:]).strip()
    else:
        pregunta_faq = "Resultado encontrado"
        respuesta_faq = contexto

    score_pct = round(score * 100, 1)

    # Construir resultado HTML enriquecido
    color = "#22c55e" if score > 0.6 else "#f59e0b" if score > 0.35 else "#ef4444"
    label = "Alta" if score > 0.6 else "Media" if score > 0.35 else "Baja"

    resultado_html = f"""
    <div style="
        font-family: 'Georgia', serif;
        background: #1a1a2e;
        border: 1px solid #2d2d4e;
        border-radius: 12px;
        padding: 24px;
        margin-top: 8px;
    ">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px;">
            <span style="color: #a78bfa; font-size: 13px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase;">
                📚 Resultado encontrado
            </span>
            <span style="
                background: {color}22;
                color: {color};
                border: 1px solid {color}55;
                padding: 3px 10px;
                border-radius: 20px;
                font-size: 12px;
                font-weight: 700;
            ">
                Similitud {label}: {score_pct}%
            </span>
        </div>
        <div style="
            color: #c4b5fd;
            font-size: 15px;
            font-style: italic;
            margin-bottom: 12px;
            padding-bottom: 12px;
            border-bottom: 1px solid #2d2d4e;
        ">
            {pregunta_faq}
        </div>
        <div style="
            color: #e2e8f0;
            font-size: 15px;
            line-height: 1.7;
        ">
            {respuesta_faq}
        </div>
    </div>
    """

    return resultado_html, contexto, score_pct


def interfaz_principal(pregunta):
    resultado_html, contexto_raw, score = buscar_respuesta(pregunta)
    return resultado_html


def listar_chunks():
    items = ""
    for i, c in enumerate(chunks):
        lineas = c.split("\n")
        titulo = lineas[0].strip() if lineas else f"Chunk {i+1}"
        items += f"<div style='padding: 8px 12px; border-left: 3px solid #7c3aed; margin-bottom: 8px; color: #a78bfa; font-size: 13px;'>{i+1}. {titulo}</div>"
    return f"""
    <div style='background:#1a1a2e; border-radius:10px; padding:16px; font-family:Georgia,serif;'>
        <p style='color:#64748b; font-size:12px; margin-bottom:12px;'>BASE DE CONOCIMIENTO — {len(chunks)} entradas indexadas</p>
        {items}
    </div>
    """


# ─── Interfaz Gradio ──────────────────────────────────────────────────────────
css = """
body, .gradio-container {
    background: #0f0f1a !important;
    font-family: 'Georgia', serif !important;
}
.gradio-container {
    max-width: 860px !important;
    margin: 0 auto !important;
}
#titulo {
    text-align: center;
    padding: 32px 0 8px;
}
#titulo h1 {
    font-size: 2.4rem;
    background: linear-gradient(135deg, #a78bfa, #60a5fa);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    font-weight: 800;
    letter-spacing: -0.5px;
    margin-bottom: 6px;
}
#titulo p {
    color: #64748b;
    font-size: 14px;
    font-style: italic;
}
.label {
    color: #a78bfa !important;
    font-size: 12px !important;
    letter-spacing: 1px !important;
    text-transform: uppercase !important;
}
textarea, input[type="text"] {
    background: #1a1a2e !important;
    border: 1px solid #2d2d4e !important;
    color: #e2e8f0 !important;
    border-radius: 10px !important;
    font-family: 'Georgia', serif !important;
    font-size: 15px !important;
}
textarea:focus, input[type="text"]:focus {
    border-color: #7c3aed !important;
    box-shadow: 0 0 0 2px #7c3aed33 !important;
}
button.primary {
    background: linear-gradient(135deg, #7c3aed, #4f46e5) !important;
    border: none !important;
    border-radius: 10px !important;
    color: white !important;
    font-weight: 700 !important;
    font-size: 15px !important;
    padding: 12px 24px !important;
    transition: opacity 0.2s !important;
}
button.primary:hover {
    opacity: 0.88 !important;
}
.tabs button {
    color: #64748b !important;
}
.tabs button.selected {
    color: #a78bfa !important;
    border-bottom-color: #7c3aed !important;
}
"""

with gr.Blocks(css=css, title="FAQ Semántico") as demo:

    gr.HTML("""
    <div id="titulo">
        <h1>🔍 FAQ Semántico</h1>
        <p>Búsqueda por similitud usando sentence-transformers · all-MiniLM-L6-v2</p>
    </div>
    """)

    with gr.Tabs():
        with gr.Tab("💬 Consultar"):
            with gr.Row():
                with gr.Column(scale=4):
                    pregunta_input = gr.Textbox(
                        placeholder="Ej: ¿Para qué sirve Python?",
                        label="Tu pregunta",
                        lines=2,
                        elem_id="input-pregunta"
                    )
                with gr.Column(scale=1, min_width=120):
                    buscar_btn = gr.Button("Buscar →", variant="primary")

            resultado_output = gr.HTML(label="Resultado")

            gr.Examples(
                examples=[
                    ["¿Qué es Python?"],
                    ["¿Qué mascotas puedo tener?"],
                    ["¿Dónde se usa Python?"],
                    ["¿Qué hizo Trump?"],
                ],
                inputs=pregunta_input,
                label="Ejemplos rápidos",
            )

        with gr.Tab("📚 Base de conocimiento"):
            base_html = gr.HTML(value=listar_chunks())

    buscar_btn.click(
        fn=interfaz_principal,
        inputs=pregunta_input,
        outputs=resultado_output
    )
    pregunta_input.submit(
        fn=interfaz_principal,
        inputs=pregunta_input,
        outputs=resultado_output
    )

if __name__ == "__main__":
    demo.launch()
```

## Base de Datos Vectoriales

Instalando librerias
```python
!pip install faiss-cpu
```

Utilizando Indice Vectorial
```python
from sentence_transformers import SentenceTransformer, util
import torch
import faiss

faq_texto = """
¿Que es Python?
Python es un lenguaje de programación de alto nivel
---
¿Donde se utilizar Python?
Python se utiliza en una amplia variedad de aplicaciones
---
¿A quien ataco Trump?
Donald Trump ataca a Bolivia y se hace con el control de Suamerica
---
¿Que animales son domesticos?
Los animales son buenos y los domesticos son perros, gatos, aves y conejos
"""

chunks = [chunk.strip() for chunk in faq_texto.strip().split('---')]

modelo_embeddings = SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')
embeddings = modelo_embeddings.encode(chunks)

dimension_embedding = embeddings.shape[1];
tabla_embeddings = faiss.IndexFlatL2(dimension_embedding)
tabla_embeddings.add(embeddings)

pregunta = input("Escriba su pregunta:")
embedding_pregunta = modelo_embeddings.encode([pregunta]);

distancia, indice = tabla_embeddings.search(embedding_pregunta,1)
#print(indice)

print("Documento recuperado")
print(chunks[indice[0][0]])
print("Distancia a la pregunta:");
print(distancia);

```

## Persistiendo la base de datos

* Celda 1 : Los documentos en memoria (en realidad van en disco pero los hacemos en memoria para simplificar)
```python
# Para tener los documentos en memoria
from sentence_transformers import SentenceTransformer, util
import torch
import faiss

faq_texto = """
¿Que es Python?
Python es un lenguaje de programación de alto nivel
---
¿Donde se utilizar Python?
Python se utiliza en una amplia variedad de aplicaciones
---
¿A quien ataco Trump?
Donald Trump ataca a Bolivia y se hace con el control de Suamerica
---
¿Que animales son domesticos?
Los animales son buenos y los domesticos son perros, gatos, aves y conejos
"""

chunks = [chunk.strip() for chunk in faq_texto.strip().split('---')]
```

* Celda 2 : Creo el archivo fisico persistente
```python
#PAra generar la tabla de embedings persistente
modelo_embeddings = SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')
embeddings = modelo_embeddings.encode(chunks)

dimension_embedding = embeddings.shape[1];
tabla_embeddings = faiss.IndexFlatL2(dimension_embedding)
tabla_embeddings.add(embeddings)

faiss.write_index(tabla_embeddings, "tabla_embeddings.index")
```

* Celda 3 : Levanto el indice de disco
```python
indice_recuperado = faiss.read_index("tabla_embeddings.index")

pregunta = input("Escriba su pregunta:")
embedding_pregunta = modelo_embeddings.encode([pregunta]);

distancia, indice = indice_recuperado.search(embedding_pregunta,1)
#print(indice)

print("Documento recuperado")
print(chunks[indice[0][0]])
print("Distancia a la pregunta:");
print(distancia);
```


---

# Clase Seis - 10 de Marzo del 2026

## Repaso

* RAG
  * Dividir un texto largo en chunks logicos
  * Ejemplo con Gradio
  * Base de Datos Vectoriales
      * Faiss
          * Memoria
          * Persistencia

## Colab del dia

> https://colab.research.google.com/drive/1SUm_g5BNOAxTYCz0Iz3Hlqd1wETbyDgw?usp=sharing

# Voice AI (Text-To-Speech y Speech-To-Text)

## Formas de Implenentar VoiceAI

* Javascript
* Liberias de Python Standard...
* Modelos open Source con algun Framework...
* Usando un proveedor externo (con API Key)
	* Por Api Key : OpenAI, Groq, Usando por Uso
	* Usar proveedores especializados como ElevenLabs
	* Usar algun proveedor Cloud

## Javascript

### Speech-To-Text

```html
<!DOCTYPE html>
<html>

<body>
  <h2> Speech to Text</h2>
  <button id="start">Hablar</button>
  <p id="salida"></p>

<script>
  const stt = new SpeechRecognition();
  stt.lang = "es-ES"
  stt.continuous = false;
  stt.interimResults = false;
  
  stt.onresult = (event) => {
    const texto = event.results[0][0].transcript;
    document.getElementById("salida").innerText += texto
  }
  
  document.getElementById("start").onclick = () => {
  	stt.start();
  }
</script>
</body>

</html>
```

### Text-To-Speech

```html
<!DOCTYPE html>
<html>

<body>

<button id="hablar" onclick="hablar()">Hablar</button>

<script>

function hablar(){
	const texto = "Hola. Soy una IA. Y estoy hablando. Que tal?"
    
    const tts = new SpeechSynthesisUtterance(texto);
    tts.lang = "es-ES";
    tts.pitch = 1;
    tts.rate = 1;
    speechSynthesis.speak(tts);
}    
 
</script>
</body>

</html>
```

## Librerias de Python Estandard

### Text-to-Speech (gTTS)

```python
!pip install gTTS
```

```python
from gtts import gTTS
from IPython.display import Audio

texto = "Hola. Bienvenidos al curso de Desarrollo de Agentes con Python. Les doy la bienvenida"
tts = gTTS(texto, lang="es")
tts.save("Saludo.mp3")

Audio("Saludo.mp3")
```

### Speech-To-Text (speechRecognizer)

```python
!pip install SpeechRecognition
```

```python
import speech_recognition as sr

reconocedor = sr.Recognizer()

#Se puede usar el microfono
#with sr.Microphone() as source:
#    print("Di algo...")

with sr.AudioFile("ejemplo.wav") as source:
  audio_data = reconocedor.record(source)
  
try:
  texto = reconocedor.recognize_google(audio_data, language="es-ES")
  print(texto)
except:
  print("Texto no reconocido")
```

## Utilizando modelos Open Source y el framework Coquitts

* Ver Codigo de ejemplo : https://huggingface.co/coqui/XTTS-v2

##  Utilizando por ejemplo Groq

### Speech to Text

* Sacar una api key de Groq : https://console.groq.com/keys
* Instalar la libreria de Groq
```python
!pip install groq
```
* Luego el codigo (que salio de la documentacion de groq)
```python
import os
import json
from groq import Groq

api_key = input("Enter your API key: ")

# Initialize the Groq client
client = Groq(api_key=api_key)

# Specify the path to the audio file
filename = "ejemplo.wav"

# Open the audio file
with open(filename, "rb") as file:
    # Create a transcription of the audio file
    transcription = client.audio.transcriptions.create(
      file=file, # Required audio file
      model="whisper-large-v3-turbo", # Required model to use for transcription
      prompt="Specify context or spelling",  # Optional
      response_format="verbose_json",  # Optional
      timestamp_granularities = ["word", "segment"], # Optional (must set response_format to "json" to use and can specify "word", "segment" (default), or both)
      language="es",  # Optional
      temperature=0.0  # Optional
    )
    # To print only the transcription text, you'd use print(transcription.text) (here we're printing the entire transcription object to access timestamps)
    print(json.dumps(transcription, indent=2, default=str))
```

### Text to Speech

* Ver https://console.groq.com/docs/text-to-speech/orpheus
```python
import os
from groq import Groq
from IPython.display import Audio


api_key = input("Enter your API key: ")

# Initialize the Groq client
client = Groq(api_key=api_key)

speech_file_path = "orpheus-english.wav" 
model = "canopylabs/orpheus-v1-english"
voice = "troy"
text = "Welcome to Orpheus text-to-speech. [cheerful] This is an example of high-quality English audio generation [dramatic] with vocal directions support."
response_format = "wav"

response = client.audio.speech.create(
    model=model,
    voice=voice,
    input=text,
    response_format=response_format
)

response.write_to_file(speech_file_path)

Audio(speech_file_path)
```

## Con Una interfaz Gradio (CORREGIMOS)

```python
import gradio as gr
import speech_recognition as sr
from pydub import AudioSegment
import os

reconocedor = sr.Recognizer()

def procesar_request(audio_usuario):

    print("Procesando audio del usuario...")

    # Convertimos a WAV si no lo está (por ejemplo si viene en MP3/OGG)
    if not audio_usuario.endswith(".wav"):
        audio_wav = "temp_audio.wav"
        sonido = AudioSegment.from_file(audio_usuario)
        sonido.export(audio_wav, format="wav")
    else:
        audio_wav = audio_usuario

    # Inicializamos el reconocedor
    reconocedor = sr.Recognizer()
    with sr.AudioFile(audio_wav) as source:
        audio = reconocedor.record(source)

    try:
        texto = reconocedor.recognize_google(audio, language="es-ES")
    except sr.UnknownValueError:
        texto = "No pude entender el audio."
    except sr.RequestError as e:
        texto = f"Error en el servicio de reconocimiento: {e}"

    # Opcional: borrar archivo temporal
    if audio_usuario != audio_wav:
        os.remove(audio_wav)

    return texto


iface = gr.Interface(
    fn=procesar_request,
    inputs=[
        gr.Audio(label="Habla con el agente", type="filepath"),
    ],
    outputs=[
        gr.Textbox(label="El usuario Dijo"),
    ]
)

iface.launch()
```

> PARA LA PROXIMA CORREGIR ESTE CODIGO Y HACERLO TODO CONVERSACIONAL.


---

# Clase Siete - 12 de Marzo del 2026

# Repaso

* VoiceAI
  * Fundamentos y usos
  * TTS (Text to Speech)
    * Javascript - SpeechSynthesis
    * Liberia Python - gTTs
    * Modelos OS - Ejecutado con el Framrwork CoquiTTS - TTS (No me funciono en Colab)
    * Api Key - Hicimos un ejemplo en Groq
    * Proveedores Cloud - Azure, Google Vertex
    * Api premium como ElevenLabs
  * STT (Speech to Text)
    * Javascript - SpeechRecognizer
    * Libreria Python - speechRecognizer
    * Modelos OS - Como VibeVoice (Mas reciente de MS) - https://huggingface.co/microsoft/VibeVoice-ASR
    * Api Key - Hicimos un ejemplo en Groq
    * Proveedores Cloud - Azure
* Un google Colab que maneje STT
* Criterio cuando conviene elegir cada uno

# Colab de la clase

> https://colab.research.google.com/drive/1ZCyfPm8KMAfBzuUKcX8CJMgkRtV_ImdB?usp=sharing

# Ejemplo que quedo pendiente de la clase

```python
import gradio as gr
import speech_recognition as sr
from pydub import AudioSegment
import os



def procesar_request(audio_usuario):
    try:
      reconocedor = sr.Recognizer()

      mi_archivo = AudioSegment.from_file(audio_usuario)
      mi_archivo.export("/tmp/temp.wav", format="wav")
      
      with sr.AudioFile("/tmp/temp.wav") as fuente:
        audio = reconocedor.record(fuente)

      texto = reconocedor.recognize_google(audio, language="es-ES")
    except  Exception as e:
        texto = e

    # Opcional: borrar archivo temporal
    #if audio_usuario != audio_wav:
    #    os.remove(audio_wav)

    return texto


iface = gr.Interface(
    fn=procesar_request,
    inputs=[
        gr.Audio(label="Habla con el agente", type="filepath"),
    ],
    outputs=[
        gr.Textbox(label="El usuario Dijo"),
    ]
)

iface.launch()
```

# Integracion de un RAG con un LLM

```python
import gradio as gr
from sentence_transformers import SentenceTransformer, util
from openai import OpenAI

modelo_embedings = SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')

documentos = [
    "Python es un lenguaje de programación de alto nivel.",
    "Donald Trump se proclama dictador de USA",
    "Los animales migran en masa al polo sur para escapar de los humanos"
]

embeddings_documentos = modelo_embedings.encode(documentos, convert_to_tensor=True)

def recuperar_documento_relacionado(query):
    try:
      query_embedding = modelo_embedings.encode(query, convert_to_tensor=True)

      cos_scores = util.cos_sim(query_embedding, embeddings_documentos)[0]

      indice_mas_similar = cos_scores.topk(1).indices

      return documentos[indice_mas_similar]
    except  Exception as e:
        return e



def procesar_prompt(api_key, prompt):
  try:
    contexto = recuperar_documento_relacionado(prompt)
    
    client = OpenAI(
      api_key=api_key,
      base_url="https://api.groq.com/openai/v1",
    )

    respuesta = client.chat.completions.create(
        messages = [
            {
                "role": "system",
                "content": f"""
                  Eres un agente que responde en ingles. 
                  En base a lo que dice el usuario debes hablar sobre
                  {contexto}
                """
            },
            {
                "role": "user",
                "content": prompt
            }
        ],
        model="openai/gpt-oss-20b"
    )

    return respuesta.choices[0].message.content

  except Exception as e:
    return e


intf = gr.Interface(
    fn = procesar_prompt,
    inputs = [
        gr.Textbox(label="API Key", type="password"),
        gr.Textbox(label="Prompt")
    ],
    outputs = "text",
    title = "Rag con LLM"
)

intf.launch()
```

## Integracion de RAG Con LLM con API de Gemini (google)

* Justo me llego hace nos dias un mail promocionando los embedings de google : https://ai.google.dev/gemini-api/docs/embeddings?hl=es-419
* Sacar una api key de Gemini en : https://aistudio.google.com/api-keys

```python
import gradio as gr
from google import genai
from google.genai import types
from sklearn.metrics.pairwise import cosine_similarity
from openai import OpenAI
import numpy as np

# ── Documentos base ──────────────────────────────────────────────────────────
documentos = [
    "Python es un lenguaje de programación de alto nivel.",
    "Donald Trump se proclama dictador de USA",
    "Los animales migran en masa al polo sur para escapar de los humanos"
]

# ── Helpers de embeddings con Gemini ─────────────────────────────────────────
def obtener_embeddings(api_key_gemini: str, textos: list[str]) -> np.ndarray:
    """Devuelve una matriz (n, dim) con los embeddings de los textos."""
    client = genai.Client(api_key=api_key_gemini)
    result = client.models.embed_content(
        model="gemini-embedding-001",
        contents=textos,
        config=types.EmbedContentConfig(task_type="SEMANTIC_SIMILARITY"),
    )
    return np.array([e.values for e in result.embeddings])


def recuperar_documento_relacionado(api_key_gemini: str, query: str) -> str:
    """Recupera el documento más similar a la query usando Gemini embeddings."""
    embeddings_docs = obtener_embeddings(api_key_gemini, documentos)
    embedding_query = obtener_embeddings(api_key_gemini, [query])          # (1, dim)

    similitudes = cosine_similarity(embedding_query, embeddings_docs)[0]   # (n,)
    indice_mas_similar = int(np.argmax(similitudes))

    return documentos[indice_mas_similar]


# ── Pipeline RAG ─────────────────────────────────────────────────────────────
def procesar_prompt(api_key_groq: str, api_key_gemini: str, prompt: str) -> str:
    try:
        # 1. Recuperar contexto relevante con Gemini
        contexto = recuperar_documento_relacionado(api_key_gemini, prompt)

        # 2. Generar respuesta con Groq
        client = OpenAI(
            api_key=api_key_groq,
            base_url="https://api.groq.com/openai/v1",
        )

        respuesta = client.chat.completions.create(
            messages=[
                {
                    "role": "system",
                    "content": (
                        "Eres un agente que responde en inglés. "
                        "En base a lo que dice el usuario debes hablar sobre: "
                        f"{contexto}"
                    ),
                },
                {"role": "user", "content": prompt},
            ],
            model="openai/gpt-oss-20b",   # modelo disponible en Groq
        )

        return respuesta.choices[0].message.content

    except Exception as e:
        return f"Error: {e}"


# ── Interfaz Gradio ───────────────────────────────────────────────────────────
intf = gr.Interface(
    fn=procesar_prompt,
    inputs=[
        gr.Textbox(label="API Key de Groq",   type="password"),
        gr.Textbox(label="API Key de Gemini", type="password"),
        gr.Textbox(label="Prompt"),
    ],
    outputs="text",
    title="RAG con Gemini Embeddings + Groq LLM",
    description=(
        "Ingresa tus claves y un prompt. "
        "Se usará Gemini para encontrar el documento más relevante "
        "y Groq para generar la respuesta."
    ),
)

intf.launch()
```

* Para armar este codigo me ayudo Claude
  * https://claude.ai/share/4560ae43-b570-461d-8462-fbbe3e1cca9a

# Tools 

* Hasta ahora los LLM no tienen la capacidad de accion. Este es como funcion hasta ahora

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant A as API Anthropic
    participant M as Modelo (Claude)

    U->>A: POST /v1/messages<br/>{model, messages, system}
    activate A
    A->>M: Procesa el prompt
    activate M
    Note over M: Genera respuesta<br/>directamente con<br/>su conocimiento
    M-->>A: Respuesta generada
    deactivate M
    A-->>U: 200 OK<br/>{content: [{type: "text", text: "..."}],<br/>stop_reason: "end_turn"}
    deactivate A
```

* Algunos modelos soportan Tool Calling

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant A as API Anthropic
    participant M as Modelo (Claude)
    participant T as Herramienta (Tool)

    U->>A: POST /v1/messages<br/>{model, messages, tools: [...]}
    activate A
    A->>M: Procesa el prompt + definición de tools
    activate M
    Note over M: Decide usar tool #1
    M-->>A: stop_reason: "tool_use"<br/>{type: "tool_use", id: "tool_1",<br/>name: "get_weather", input: {...}}
    deactivate M
    A-->>U: 200 OK — primer stop
    deactivate A

    Note over U: Ejecuta la herramienta localmente
    U->>T: Llama get_weather(input)
    activate T
    T-->>U: Resultado tool #1
    deactivate T

    U->>A: POST /v1/messages<br/>{messages: [..., {role:"user",<br/>content:[{type:"tool_result", tool_use_id:"tool_1"}]}]}
    activate A
    A->>M: Procesa historial + resultado tool #1
    activate M
    Note over M: Decide usar tool #2
    M-->>A: stop_reason: "tool_use"<br/>{type: "tool_use", id: "tool_2",<br/>name: "search_news", input: {...}}
    deactivate M
    A-->>U: 200 OK — segundo stop
    deactivate A

    Note over U: Ejecuta la herramienta localmente
    U->>T: Llama search_news(input)
    activate T
    T-->>U: Resultado tool #2
    deactivate T

    U->>A: POST /v1/messages<br/>{messages: [..., tool_result tool_2]}
    activate A
    A->>M: Procesa historial + resultado tool #2
    activate M
    Note over M: Tiene todo lo necesario.<br/>Genera respuesta final.
    M-->>A: stop_reason: "end_turn"<br/>{type: "text", text: "Respuesta final..."}
    deactivate M
    A-->>U: 200 OK — respuesta final
    deactivate A
```


---

# Clase Ocho - 17 de Marzo del 2025

# Repao

* STT (Speach to text)
    * Ingrado con Gradio (componente gr.Audio)
* Integracion de RAG con un LLM
* Introduccion a la parte Tools

# Herramientas

* https://anythingllm.com/
* Claude Desktop : https://claude.com/download

# Colab de la clase

> https://colab.research.google.com/drive/1JaEqtyJMMEOZZ0jvm-4ncPpKKJiom2LN?usp=sharing

# Tools

* Primero hay que definir las herramientas como funciones de python
```python
import random

def obtener_clima(ciudad):
    temperaturas = [-5, 0, 5 , 10, 15, 20, 25, 30]
    condicion = ["soleado", "nublado", "lluvioso", "tormenta", "nieve"]

    clima = {
        "ciudad": ciudad,
        "temperatura": random.choice(temperaturas),
        "condicion" : random.choice(condicion)
    }
    return clima
```

* Despues hay que crear un diccionario/json para informarle al llm (que soporte herramientas) cuales son las que tiene disponible
```python
tools =  [
    {
        "type" : "function",
        "function" : {
            "name" : "obtener_clima",
            "description" : "Obtener el clima en una ciudad",
            "parameters" : {
                "type" : "object",
                "properties" : {
                    "ciudad" : {
                        "type" : "string",
                        "description" : "Nombre de la ciudad"
                    }
                },
                "required" : ["ciudad"]
           }
        }
    }
]
```

* Luego si el modelo lo requiere vamos a invocar localmente las herramienta que el llm me pide
```python
from openai import OpenAI
import json


api_key = input("Ingrese su api key")

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",
    api_key = api_key
)

system_prompt = """
Eres un agente especializado en el clima.
Solo respondes preguntas relacionadas con el clima.
Si te preguntan algo que no tiene que ver con el clima rechaza amablemente la peticion
"""

prompt = input("Ingrese su prompt")

messages = [
        {
            "role" : "system",
            "content" : system_prompt
        },
        {
            "role" : "user",
            "content" : prompt
        }
    ]

respuesta = client.chat.completions.create(
    model = "llama-3.3-70b-versatile",
    messages = messages,
    tools = tools,
    tool_choice = "auto"
)

if respuesta.choices[0].message.tool_calls:

    tool_call = respuesta.choices[0].message.tool_calls[0]
    tool_name = tool_call.function.name
    tool_args = tool_call.function.arguments
    print(f"El modelo necesita llamar a la herramienta {tool_name} con parametros {tool_args}")

    ciudad = eval(tool_args).get("ciudad")
    
    if tool_name == "obtener_clima":
        clima = obtener_clima(ciudad)

        messages.append(respuesta.choices[0].message)

        messages.append(
            {
                "role" : "tool",
                "tool_call_id" : respuesta.choices[0].message.tool_calls[0].id,
                "content" : json.dumps(clima)
            })

        respuesta = client.chat.completions.create(
            model = "llama-3.3-70b-versatile",
            messages = messages,
            tools = tools,
            tool_choice = "auto"
        )

        ##print(respuesta.model_dump_json(indent=2))
        print(respuesta.choices[0].message.content)
    else:
      print(respuesta.choices[0].message.content)
```

* El ejemplo anterior es como dicactico pero no contempla si el modelo necesita ejecutar varias herramientas y si en con la respuesta de las herramientas necesita ejecutar otras herramientas en forma encadenada
* Gracias claude que me ayudo a armar mas rapido (https://claude.ai/share/37088ea8-9431-48f8-90cf-06c34f2b6e5f)  

```python
from openai import OpenAI
import json

api_key = input("Ingrese su api key: ")

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",
    api_key=api_key
)

system_prompt = """
Eres un agente especializado en el clima.
Solo respondes preguntas relacionadas con el clima.
Si te preguntan algo que no tiene que ver con el clima rechaza amablemente la peticion
"""

messages = [
    {"role": "system", "content": system_prompt},
    {"role": "user", "content": input("Ingrese su prompt: ")}
]

respuesta = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=messages,
    tools=tools,
    tool_choice="auto"
)

while respuesta.choices[0].message.tool_calls:
    messages.append(respuesta.choices[0].message)

    for tool_call in respuesta.choices[0].message.tool_calls:
        tool_name = tool_call.function.name
        tool_args = tool_call.function.arguments
        print(f"El modelo necesita llamar a la herramienta {tool_name} con parametros {tool_args}")

        ciudad = eval(tool_args).get("ciudad")

        if tool_name == "obtener_clima":
            clima = obtener_clima(ciudad)

        messages.append({
            "role": "tool",
            "tool_call_id": tool_call.id,
            "content": json.dumps(clima)
        })

    respuesta = client.chat.completions.create(
        model="llama-3.3-70b-versatile",
        messages=messages,
        tools=tools,
        tool_choice="auto"
    )

print(respuesta.choices[0].message.content)
```

# Model Context Protocol

* Es un protocolo que pretende estandarizarse creado por Anthropic
* Links
  * https://www.instagram.com/p/DI0LLJAuUno/?img_index=1
  * https://modelcontextprotocol.io/docs/getting-started/intro

* El MCP Permite
   * Registrar herramientas dinamicamente en algun Cliente MCP (VSCode, Cursor, Antigravity, AnythinLLM, Claude Desktop, Claude Code)
   * Desarroolar herramientas que sean "inyectables" en esos cliente, Servidor MCP
   * Utilizar una gran cantidad de herramientas ya diponibles en repositorios publicos
      * Se puede ver las herramientas disponibles en :
         * https://modelcontextprotocol.io/examples
         * https://github.com/modelcontextprotocol/servers?tab=readme-ov-file#-resources


---

# Clase Nueve - 19 de Marzo 2026

# Repaso

* Herramientas
  * Anything LLM
  * Cursor
  * Claude Desktop
* Tool Calling
  * Buscar modelos que permitan tool calling
  * Utilizar la api de chat completion (la que mantiene el historial de chat)
  * Informar al modelo de lenguaje con que herramienta cuenta
  * El agente es que llama a la herramienta e informa al llm el resultado como parte de la conversacion del chat
* MCP
  * Model Context Protocol
  * Debo usar algun Cliente MCP (Cursor, Claude Desktop, AnythingLLM)
  * Servidores MCP
      * Programar el nuestro (no lo hicimos)
      * Utilizar uno que ya exista y hay coomo un moton de MCP disponibles (playwright, filesystem, etc)

# Agentes

* Tipos de Agente
    * Agente conversacional / Bot
    * Agente automatizacion
        * Mucho con n8n 

# Colab de la clase

> https://colab.research.google.com/drive/1dQKShASFdxMJ8pJYWQWDHOgT0hllHz5N?usp=sharing

# Generacion de Interfaces con Streamlit (local)

* Altarnativa a Colab mas pro
> https://streamlit.io/

* Para instalarlo
```cmd
pip install streamlit openai
```

```cmd
streamlit --version
Streamlit, version 1.55.0
```

* (Pueden instalarlo en un entorno virtual)

* El codigo de nuestro chatbot en streamlit
```python
import streamlit as st
from openai import OpenAI

st.set_page_config(page_title="Chat con Groq", page_icon="🚀")

st.title("🚀 Chat con Groq (Streamlit)")

# Inicializar estado
if "chat_history" not in st.session_state:
    st.session_state.chat_history = []

if "api_key" not in st.session_state:
    st.session_state.api_key = None


# Sidebar para API Key
st.sidebar.header("Configuración")
api_key_input = st.sidebar.text_input(
    "🔑 Ingresa tu GROQ_API_KEY",
    type="password"
)

if st.sidebar.button("Establecer API Key"):
    st.session_state.api_key = api_key_input
    st.sidebar.success("API Key configurada correctamente")


# Función para llamar a Groq
def consultar_groq(prompt):

    if not st.session_state.api_key:
        return "❌ Primero debes configurar tu API Key."

    try:
        client = OpenAI(
            api_key=st.session_state.api_key,
            base_url="https://api.groq.com/openai/v1"
        )

        response = client.chat.completions.create(
            model="llama-3.3-70b-versatile",
            messages=[
                {"role": "system", "content": "Eres un asistente útil y conciso."},
                {"role": "user", "content": prompt}
            ]
        )

        return response.choices[0].message.content

    except Exception as e:
        return f"❌ Error: {str(e)}"


# Mostrar historial
for message in st.session_state.chat_history:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])


# Input de usuario
if prompt := st.chat_input("Escribe tu mensaje..."):

    # Guardar mensaje usuario
    st.session_state.chat_history.append(
        {"role": "user", "content": prompt}
    )

    with st.chat_message("user"):
        st.markdown(prompt)

    # Obtener respuesta
    respuesta = consultar_groq(prompt)

    # Guardar respuesta
    st.session_state.chat_history.append(
        {"role": "assistant", "content": respuesta}
    )

    with st.chat_message("assistant"):
        st.markdown(respuesta)


# Botón limpiar
if st.button("🧹 Limpiar conversación"):
    st.session_state.chat_history = []
    st.rerun()
```

* Para ejecutarlo

```cmd
streamlit run app.py
```

Ir al navegador en la url que se propone

```
http://localhost:8501
```

# Generacion de Imagenes

* Alternativas
  * Modelos Propietarios
    * Api de OpenaAI tenemos a Gpt-Image
    * Nano bannano de google mediante api
  * Modelos Open Source
    * Estan en hugging face
        * https://huggingface.co/black-forest-labs/FLUX.1-dev

## Generacion de Imagenes con Modelos Open Source

* En colab cambiar el entorno de ejecucion para que use GPU

```python
!pip install diffusers transformers accelerate torch sentencepiece
```

```python
import torch
from diffusers import DiffusionPipeline

# switch to "mps" for apple devices
pipe = DiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.bfloat16
).to("cuda")

prompt = "A cute kitten and a cute dog fighting"
image = pipe(prompt).images[0]

image
```
  
# Code Execution

```python
from openai import OpenAI
import json

def ejecutar_codigo(codigo):
    """
    Ejecuta código Python seguro en un entorno controlado y devuelve el resultado.
    """
    resultado = None
    try:
        entorno = {}
        exec(codigo, {}, entorno)
        resultado = entorno.get("resultado", "No se definió variable 'resultado'")
    except Exception as e:
        resultado = f"Error en ejecución: {e}"
    return resultado

api_key = input("Ingrese su api key")

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",
    api_key = api_key
)

system_prompt = """
Eres un asistente que puede generar y ejecutar codigo en python para calculos estadisticos
Solo puedes responder generando codigo en python que defina una variable llamada resultado
No escribas texgo explicativo, solo el codigo en python listo para ejecutar
No utilices ni markdown, ni citas con ```, solamente devuelve texto
"""

prompt = input("Ingrese sus datos separado por comma que el modelo los analizara")

respuesta = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages= [
        {
            "role": "system",
            "content": system_prompt
        },
        {
            "role": "user",
            "content": f"Los datos a analizar son {prompt}"
        }
    ]
)

codigo_python = respuesta.choices[0].message.content

print("-----------------")
print(codigo_python)
print("-----------------")

resultado = ejecutar_codigo(codigo_python)

print(f"Resultado ejecucion {resultado}")

```

# Un caso real de un agente no conversacional

> Vimos un ejemplo de un agente conversacional que postea solo en Twitter
