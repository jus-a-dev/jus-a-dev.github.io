---
layout: page
title: "Simple RAG: chat with PDFs"
description: "PDF question answering with Gemini or OpenAI, deployed on Kubernetes"
img: assets/img/2.jpg
importance: 5
category: ai
github: https://github.com/jus-a-dev/Simple_RAG
---

A Django web app for asking questions about PDFs.

- **Pipeline:** PyPDF ingestion, recursive chunking (1,000 characters with 200 overlap), per-document **FAISS** indexes and a grounded retrieval-QA chain built with LangChain.
- **Providers:** Gemini or OpenAI for embeddings and chat, with live Gemini model discovery and bring-your-own-key auth next to an admin mode that uses server keys.
- **Deployment:** Docker image, Kubernetes manifests (Deployment, PVC, Traefik Ingress) and a GitHub Actions pipeline that builds SHA-tagged images to GHCR and rolls out with `kubectl`. Set up for a TLS proxy (CSRF trusted origins, secure cookies, HSTS).

## Stack

`Django` · `LangChain` · `FAISS` · `Gemini` · `OpenAI` · `Kubernetes` · `GitHub Actions`
