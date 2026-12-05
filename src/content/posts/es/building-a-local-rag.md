---
title: "Construyendo un RAG local para mis libros"
description: "Una experiencia creando un buscador para libros técnicos con FastAPI, PostgreSQL, Ollama y algunas decisiones pragmáticas."
pubDatetime: 2026-12-05T10:35:00+01:00
tags: [AI-Engineering, RAG, PostgreSQL, Python]
level: intro
readingTime: 5
---

Tengo bastantes libros técnicos en PDF y, cuando quiero recordar cómo explicaba uno de ellos un concepto, encontrar la página adecuada puede llevar más tiempo del que me gustaría.

Así surgió la idea de crear [Custom RAG](https://github.com/juanmorschrott/custom-rag): un pequeño proyecto para hacer preguntas a mi biblioteca y obtener no solo una respuesta, sino también los pasajes, libros y páginas que puedo consultar. Quería aprender en que consiste un RAG construyéndolo, experimentar con modelos de lenguaje locales, y, aplicarlo a un contexto claro.

## Del PDF a una respuesta

La idea de un RAG (_Retrieval-Augmented Generation_) es recuperar información relevante antes de pedirle una respuesta al modelo. En este caso, el recorrido es bastante sencillo:

1. La aplicación extrae el texto de los PDF, lo divide en fragmentos con cierto solapamiento y conserva sus páginas y capítulos.
2. Ollama genera un vector —o _embedding_— para cada fragmento, que se guarda en PostgreSQL con pgvector.
3. Al hacer una pregunta, la aplicación genera otro vector y busca los fragmentos más parecidos.
4. El modelo recibe la pregunta y esos pasajes; la interfaz muestra la respuesta y las fuentes por separado.

El modelo no consulta directamente la base de datos. Y eso de pedirle que responda solo con las fuentes no significa que siempre lo haga bien: los pasajes están ahí precisamente para poder comprobarlo.

## La arquitectura justa

Empecé con Java, pero decidí migrar el backend a Python con FastAPI y uv, ya que es con lo que estoy trabajando últimamente. El frontend sigue siendo React y todo se ejecuta con Docker Compose. Los PDF permanecen en mi equipo; no necesito enviar los libros a una API externa. Si quieres probarlo copia tus libros en formato .pdf en `/data/books`.

Para organizar el backend elegí un **monolito modular**, con un módulo de ingesta y otro de búsqueda. El segundo pide los pasajes al servicio público del primero, sin acceder directamente a sus tablas. Dentro de cada módulo sigo la separación habitual entre rutas, servicios y repositorios.

No quería añadir abstracciones solo por completar un catálogo de patrones. Probé una _unit of work_, pero para este proyecto la sesión y las transacciones de SQLModel ya eran suficientes. La quité y mantuve lo importante: al reemplazar un índice, capítulos, fragmentos, vectores y estado se guardan en una única transacción.

## PostgreSQL para algo más que datos

Indexar una biblioteca puede tardar, así que no quería mantener una petición HTTP esperando a que terminara. Decidí usar Celery con PGMQ sobre PostgreSQL: la API registra el trabajo, un proceso lo envía a la cola y un worker procesa los libros mientras la interfaz consulta el progreso.

Me atraía la idea de «usar PostgreSQL» antes de añadir otro servicio solo para la cola. Aun así, menos infraestructura no significa menos decisiones: un trabajo puede entregarse más de una vez y, si un worker se cae, su recuperación depende del tiempo de visibilidad del mensaje. La configuración actual está pensada para un único worker, no para prometer ejecución exactamente una vez.

## El modelo también tiene que caber en la máquina

Tras probar unos benchmarch en mi equipo, el modelo de lenguaje más potente recomendado era Phi-4, pero al probarlo comprobé que se ejecutaba extremadamente lento. Con Phi-4 ejecutándose en CPU, la generación superó el timeout de 180 segundos. Cambié el modelo de respuesta a **Qwen2.5 3B** y mantuve EmbeddingGemma para los vectores, así que no tuve que reindexar los libros.

En mi equipo (y no tengo GPU :P), dos consultas de prueba respondieron en unos 31 y 38 segundos. Es una mejora práctica, no un benchmark: en una de ellas el modelo no incluyó citas numeradas, aunque sí se devolvieron los pasajes. El siguiente paso es evaluar la calidad con casos reproducibles, no darla por buena porque una respuesta suene convincente.

## Qué me llevo

Añadí una prueba de extremo a extremo con PostgreSQL real, PDF sintéticos y un servidor de Ollama simulado. Sirve para comprobar el flujo de ingesta, búsqueda y recuperación del worker sin depender de un modelo real.

También quedan límites claros: los PDF escaneados necesitan OCR, que todavía no está implementado, y los capítulos dependen de los marcadores disponibles en cada documento.

Para mí, la lección ha sido combinar una idea sencilla con decisiones ajustadas al uso real: fuentes que pueda verificar, componentes que pueda ejecutar y pruebas que me ayuden a cambiar el proyecto sin romperlo. El código y las instrucciones para probarlo están en [GitHub](https://github.com/juanmorschrott/custom-rag).
