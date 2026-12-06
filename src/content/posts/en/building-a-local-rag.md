---
title: "Building a local RAG for my books"
description: "An experience building a search tool for technical books with FastAPI, PostgreSQL, Ollama and a few pragmatic decisions."
pubDatetime: 2026-12-05T10:35:00+01:00
tags: [AI-Engineering, RAG, PostgreSQL, Python]
level: intro
readingTime: 5
---

I have quite a few technical books in PDF form, and when I want to reread a specific concept, finding the right book and chapter can take longer than I'd like.

That gave me the idea to build a tool and, at the same time, learn about these much-discussed concepts. The result is [Custom RAG](https://github.com/juanmorschrott/custom-rag): an application that lets me ask questions in natural language and returns an answer alongside the books, pages and passages it retrieved.

## From PDF to answer

RAG (_Retrieval-Augmented Generation_) finds relevant information **before** asking a language model to answer. It's like looking up the right pages of a book before explaining a topic.

The process has two stages: first I prepare the library, then I can ask questions.

<pre class="mermaid" aria-label="PDFs are indexed in the database; a question retrieves passages that are sent to the model to generate an answer with sources.">
flowchart TD
    PDF["PDF books"] --> Chunks["Extract and split the text"]
    Chunks --> Index["Store passages and vectors"]
    Question["Question"] --> Search["Find relevant passages"]
    Index --> Search
    Search --> Model["Language model"]
    Question --> Model
    Model --> Answer["Answer"]
    Search --> Sources["Books, pages and passages"]
</pre>

1. **Prepare:** the application extracts text from PDFs, splits it into slightly overlapping chunks, and keeps their page and chapter information. Ollama turns each chunk into an _embedding_: a list of numbers that helps compare its content by meaning. PostgreSQL stores the passages and their vectors.
2. **Ask:** the application turns the question into another vector and compares vectors to find related passages, even when they don't use exactly the same words.
3. **Answer:** the model receives the question and the passages found. The interface displays its answer and the sources separately.

The model doesn't query the database directly. And asking it to use only the passages doesn't guarantee it'll always get things right: the sources let me check.

## Just enough architecture

I started with Java and later migrated the backend to Python with FastAPI. The interface uses React, and Docker Compose starts the services on my machine. Ollama runs the models locally, so I don't need to send the books to an external API.

The backend is a **modular monolith**: a single application organised into modules. One prepares the books and another handles searches. I wanted to keep that separation without adding unnecessary complexity. For example, when a book is updated, its index data is saved together in one transaction: if something fails, the change isn't left half-finished.

I also changed how books are added: I can now drop PDFs or choose a folder in the interface. The application keeps its own copy, skips duplicate content and starts ingestion automatically. It doesn't try to synchronise later changes in the original folder: it's a service-owned library, not a file browser.

## PostgreSQL for more than data

Preparing or **indexing** a library can take a while. Instead of making the user wait for a request to finish, the application records a job and puts it in a queue. A background process, called a _worker_, prepares the books while the interface shows the progress.

I use Celery and PGMQ for this; PGMQ is a queue that runs on PostgreSQL. Reusing the database avoids adding another service, but failures still need care: a job can be delivered more than once, and recovery after a worker crash isn't immediate. The current setup is intended for a single worker.

## The machine needs to be able to run the model

When I ran [llmfit](https://github.com/AlexsJones/llmfit), it recommended Phi-4. However, when I tried it to write answers on my machine without a GPU, it exceeded the 180-second timeout. I switched to **Qwen2.5 3B**, a smaller model, and kept EmbeddingGemma for calculating vectors. Since I didn't change the embedding model, I didn't have to reindex the books.

Two test queries returned answers in about 31 and 38 seconds. That's not a benchmark: one answer lacked numbered citations, although the passages were displayed. A convincing answer isn't always correct, so I want to evaluate quality with reproducible cases.

## What I learned

This experiment gave me the chance to work with local language models and better understand how to turn texts and questions into embeddings to search for related passages in a vector database. I also learned how to provide those passages as context to the model to generate an answer, and how to use PostgreSQL as a queue for background tasks.

I added a test that runs through the process with real PostgreSQL, test PDFs and a simulated Ollama server. It checks that the pieces work together without needing a real model.

There are limits: scanned PDFs need OCR — text recognition for images — which isn't implemented yet, and chapters depend on the bookmarks in each document.

There is still work to do to evaluate answer quality, but I now have a better understanding of how these pieces fit together in a real application. The code and instructions for trying it are on [GitHub](https://github.com/juanmorschrott/custom-rag).

## References

- [Celery: using PostgreSQL with PGMQ](https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/pgmq.html).
- [pgvector: vector search in PostgreSQL](https://github.com/pgvector/pgvector).
- [Ollama: embeddings and semantic search](https://docs.ollama.com/capabilities/embeddings).
