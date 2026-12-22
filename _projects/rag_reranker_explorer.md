---
layout: page
title: "RAG retrieval and re-ranking explorer"
description: "Compare embedding retrieval with LLM re-ranking, with the results plotted in 2D"
img: assets/img/11.jpg
importance: 5
category: ai
github: https://github.com/jus-a-dev/rag-retrieval-reranker-explorer
---

A full-stack app that compares **sentence-transformer cosine retrieval** with **LLM re-ranking** (Groq, Llama 3.1 8B) and shows the embeddings in 2D through an SVD/PCA projection.

- The re-ranker returns **structured JSON at temperature 0** and is validated strictly (complete, unique ids; scores bounded 0–100). Any failure becomes a safe 503 that does not leak provider errors.
- Embedder and LLM are injectable, so **11 tests** (8 Django/DRF, 3 Vitest) run offline with no network or API keys.
- A worked example shows the re-ranker fixing a near-miss: a lexically similar distractor ranked first by cosine, and the correct chunk moved from rank 2 to rank 1.

## Stack

`Django REST` · `React` · `Plotly` · `sentence-transformers` · `LangChain` · `Groq`
