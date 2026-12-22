---
layout: page
title: "Simple RAG: hybrid search with reranking"
description: "Hybrid dense + BM25 retrieval with a cross-encoder reranker on Qdrant: Recall@5 95.4% on 500 held-out questions"
img: assets/img/2.jpg
importance: 3
category: ai
github: https://github.com/jus-a-dev/Simple_RAG
---

A RAG app that runs entirely on free tiers. You can chat with a pre-loaded corpus of **20,958 Wikipedia passages** (SQuAD v1.1, 22,663 chunks) or with your own PDF, TXT or Markdown uploads. Every answer shows per-stage latency and retrieval quality, and a dashboard tracks p50/p95 latency, quality per k, evaluation runs and ingestion throughput.

- **Hybrid retrieval.** Qdrant stores a dense vector (snowflake-arctic-embed-m, ONNX on CPU) and a sparse BM25 vector per chunk. Both are searched and fused with reciprocal rank fusion, then a MiniLM cross-encoder reranks the top 20 down to 5.
- **Measured, step by step.** On 500 held-out SQuAD questions, each stage was added and measured:

| Pipeline             |       R@1 |       R@5 |       MRR |    nDCG@5 | Retrieval p50 |
| -------------------- | --------: | --------: | --------: | --------: | ------------: |
| bge-small dense      |     57.8% |     79.6% |     0.668 |     0.700 |         10 ms |
| arctic-embed-m dense |     72.2% |     89.2% |     0.789 |     0.815 |         27 ms |
| + BM25 hybrid (RRF)  |     77.0% |     93.2% |     0.839 |     0.863 |         27 ms |
| **+ rerank top 20**  | **84.4%** | **95.4%** | **0.890** | **0.906** |        371 ms |
| + rerank top 10      |     84.4% |     94.6% |     0.889 |     0.904 |        267 ms |

- **Latency.** On a laptop CPU: 435 ms p50 for retrieval and about 1.0 s p50 end to end with answer generation. Reranking 10 candidates instead of 20 cuts retrieval latency by 28% for 0.8 points of Recall@5.
- **Answers.** Groq gpt-oss-20b writes cited answers, with a model fallback chain and retry-after pacing for rate limits. A background Qwen3 judge scores retrieval for questions that have no labels.
- **Deployment.** Docker Compose and Kubernetes manifests, with a GitHub Actions pipeline that builds SHA-tagged images to GHCR and rolls them out. **79 Django tests.** The original PDF chat (LangChain + FAISS) still runs at `/legacy/`.

## Stack

`Python` · `Django` · `Qdrant` · `fastembed` · `Groq` · `LangChain` · `Docker` · `Kubernetes` · `GitHub Actions`
