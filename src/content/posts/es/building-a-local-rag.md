---
title: "Construyendo un RAG local para mis libros"
description: "Una experiencia creando un buscador para libros técnicos con FastAPI, PostgreSQL, Ollama y algunas decisiones pragmáticas."
pubDatetime: 2026-12-05T10:35:00+01:00
tags: [AI-Engineering, RAG, PostgreSQL, Python]
level: intro
readingTime: 5
---

Tengo bastantes libros técnicos en formato PDF y, cuando quiero releer un concepto concreto, encontrar el libro y el capítulo puede llevar más tiempo del que me gustaría.

Por eso surgió la idea de crear una herramienta y, de paso, aprovechar para aprender estos conceptos tan en boga. Así nació [Custom RAG](https://github.com/juanmorschrott/custom-rag): una aplicación a la que puedo hacer preguntas en lenguaje natural y que me devuelve una respuesta junto con los libros, páginas y pasajes recuperados.

## Del PDF a una respuesta

Un RAG (_Retrieval-Augmented Generation_, o generación aumentada por recuperación) busca información relevante **antes** de pedirle una respuesta a un modelo de lenguaje. Es como consultar las páginas adecuadas de un libro antes de explicar un tema.

El proceso tiene dos momentos: primero preparo la biblioteca y, después, puedo hacer preguntas.

<pre class="mermaid" aria-label="Los PDF se indexan en la base de datos; una pregunta recupera pasajes que se envían al modelo para generar una respuesta con fuentes.">
flowchart TD
    PDF["Libros PDF"] --> Fragmentos["Extraer y dividir el texto"]
    Fragmentos --> Indice["Guardar fragmentos y vectores"]
    Pregunta["Pregunta"] --> Buscar["Buscar pasajes relevantes"]
    Indice --> Buscar
    Buscar --> Modelo["Modelo de lenguaje"]
    Pregunta --> Modelo
    Modelo --> Respuesta["Respuesta"]
    Buscar --> Fuentes["Libros, páginas y pasajes"]
</pre>

1. **Preparar:** la aplicación extrae el texto de los PDF, lo divide en fragmentos que se solapan un poco y conserva sus páginas y capítulos. Ollama convierte cada fragmento en un _embedding_: una lista de números que ayuda a comparar su contenido por significado. PostgreSQL guarda los fragmentos y sus vectores.
2. **Preguntar:** la aplicación convierte la pregunta en otro vector y compara los vectores para encontrar pasajes relacionados, aunque no usen exactamente las mismas palabras.
3. **Responder:** el modelo recibe la pregunta y los pasajes encontrados. La interfaz muestra su respuesta y las fuentes por separado.

El modelo no consulta la base de datos directamente. Además, pedirle que use solo los pasajes no garantiza que siempre acierte: las fuentes permiten revisarlo.

## La arquitectura justa

Empecé con Java y después migré el backend a Python con FastAPI. La interfaz está hecha con React y Docker Compose arranca los servicios en mi equipo. Ollama ejecuta los modelos localmente, por lo que no necesito enviar los libros a una API externa.

El backend es un **monolito modular**: una sola aplicación organizada en módulos. Uno prepara los libros y otro gestiona las búsquedas. Quise mantener esa separación sin añadir complejidad innecesaria. Por ejemplo, al actualizar un libro, los datos de su índice se guardan juntos en una transacción: si algo falla, el cambio no queda a medias.

## PostgreSQL para algo más que datos

Preparar o **indexar** una biblioteca puede tardar. En vez de dejar al usuario esperando a que termine una petición, la aplicación registra un trabajo y lo pone en una cola. Un proceso en segundo plano, el _worker_, prepara los libros mientras la interfaz muestra el progreso.

Para esto uso Celery y PGMQ, una cola que funciona sobre PostgreSQL. Reutilizar la base de datos evita añadir otro servicio, pero hay que tener cuidado con los fallos: un trabajo puede entregarse más de una vez y, si el worker se cae, su recuperación no es inmediata. La configuración actual está pensada para un solo worker.

## El modelo también tiene que caber en la máquina

Probé Phi-4 para redactar respuestas, pero en mi equipo sin GPU tardó más del límite de 180 segundos. Cambié a **Qwen2.5 3B**, un modelo más pequeño, y mantuve EmbeddingGemma para calcular los vectores. Como no cambié el modelo de embeddings, no tuve que volver a indexar los libros.

En dos consultas de prueba obtuve respuestas en unos 31 y 38 segundos. No es un benchmark: en una de ellas faltaron las citas numeradas, aunque sí aparecieron los pasajes. Una respuesta convincente no siempre es correcta, así que quiero evaluar la calidad con casos reproducibles.

## Qué me llevo

Añadí una prueba que recorre el proceso con PostgreSQL real, PDF de prueba y un Ollama simulado. Comprueba que las piezas trabajan juntas sin necesitar un modelo real.

Quedan límites: los PDF escaneados necesitan OCR —reconocimiento de texto en imágenes—, que aún no está implementado, y los capítulos dependen de los marcadores de cada documento.

Me quedo con una idea: una respuesta es más útil si puedo consultar sus fuentes. El código y los pasos para probarlo están en [GitHub](https://github.com/juanmorschrott/custom-rag); los PDF se copian en `data/books/` dentro del proyecto.
