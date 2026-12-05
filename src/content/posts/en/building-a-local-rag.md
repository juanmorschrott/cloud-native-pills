---
title: "Building a local RAG for my books"
description: "An experience building a search tool for technical books with FastAPI, PostgreSQL, Ollama and a few pragmatic decisions."
pubDatetime: 2026-12-05T10:35:00+01:00
tags: [AI-Engineering, RAG, PostgreSQL, Python]
level: intro
readingTime: 5
---

I have quite a few technical books in PDF form. When I want to remember how one of them explained a concept, finding the right page can take longer than I'd like.

That's how the idea for [Custom RAG](https://github.com/juanmorschrott/custom-rag) came about: a small project to ask questions about my library and get not just an answer, but also passages, books and pages I can check. I wanted to learn what a RAG is by building one, experiment with local language models, and apply it to a clear use case.

## From PDF to answer

The idea behind RAG (_Retrieval-Augmented Generation_) is to retrieve relevant information before asking a model to answer. In this case, the journey is fairly simple:

1. The application extracts text from PDFs, splits it into overlapping chunks and keeps their page and chapter information.
2. Ollama generates a vector — or _embedding_ — for each chunk, which is stored in PostgreSQL with pgvector.
3. When I ask a question, the application generates another vector and searches for the most similar chunks.
4. The model receives the question and those passages; the interface displays the answer and sources separately.

The model doesn't query the database itself. And asking it to answer only from the sources doesn't mean it always gets that right: the passages are there so I can check.

## Just enough architecture

I started with Java, but decided to migrate the backend to Python with FastAPI and uv, since that's what I've been working with lately. The frontend is still React, and everything runs with Docker Compose. The PDFs stay on my machine; I don't need to send the books to an external API. If you want to try it, copy your PDF books into `/data/books`.

For the backend, I chose a **modular monolith**, with one module for ingestion and another for search. The latter asks the former's public service for passages instead of accessing its tables directly. Within each module, I use the familiar separation between routes, services and repositories.

I didn't want to add abstractions just to complete a catalogue of patterns. I tried a _unit of work_, but for this project SQLModel sessions and transactions were already enough. I removed it and kept what matters: when replacing an index, chapters, chunks, vectors and status are saved in one transaction.

## PostgreSQL for more than data

Indexing a library can take a while, so I didn't want to keep an HTTP request waiting until it finished. I chose Celery with PGMQ on PostgreSQL: the API records the job, a dispatcher sends it to the queue, and a worker processes the books while the interface checks the progress.

I liked the idea of using PostgreSQL before adding another service just for the queue. Still, less infrastructure doesn't mean fewer decisions: a job can be delivered more than once, and if a worker crashes, recovery depends on the message visibility timeout. The current setup is intended for a single worker, not a promise of exactly-once execution.

## The model has to fit the machine too

After running some benchmarks on my machine, Phi-4 was the most powerful language model recommended, but when I tried it, I found it ran extremely slowly. With Phi-4 running on CPU, generation exceeded the 180-second timeout. I switched the answer model to **Qwen2.5 3B** and kept EmbeddingGemma for the vectors, so I didn't have to reindex the books.

On my machine (and I don't have a GPU :P), two test queries returned in about 31 and 38 seconds. That's a practical improvement, not a benchmark: in one of them the model didn't include numbered citations, even though the passages were returned. The next step is to evaluate quality with reproducible cases, rather than assume it's good because an answer sounds convincing.

## What I learned

I added an end-to-end test with real PostgreSQL, synthetic PDFs and a simulated Ollama server. It checks ingestion, search and worker recovery without depending on a real model.

There are clear limitations too: scanned PDFs need OCR, which isn't implemented yet, and chapters depend on the bookmarks available in each document.

For me, the lesson was to combine a simple idea with decisions that fit actual use: sources I can verify, components I can run, and tests that help me change the project without breaking it. The code and instructions to try it are on [GitHub](https://github.com/juanmorschrott/custom-rag).
