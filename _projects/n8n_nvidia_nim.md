---
layout: page
title: "n8n NVIDIA NIM chat model node"
description: "An n8n community node that runs NVIDIA NIM models inside AI Agent and LLM chains, published on npm"
img: assets/img/7.jpg
importance: 2
category: ai
github: https://github.com/jus-a-dev/n8n-nodes-nvidia-nim
website: https://www.npmjs.com/package/n8n-nodes-nvidia-nim-chat-model
---

An [n8n](https://n8n.io/) community node that makes **NVIDIA NIM** models, hosted on build.nvidia.com or self-hosted, the chat model for n8n's **AI Agent**, Basic LLM Chain and the other AI nodes. NIM exposes an OpenAI-compatible API, so the node builds a model on n8n's AI Node SDK pointed at the NIM endpoint.

- **Live model picker.** Chat models are listed from the endpoint's `/models`, with embedding, reranking and safety models hidden. Any model ID can still be typed in.
- **Key validation that works.** NVIDIA's `/v1/models` list is public and accepts any key, so the credential test calls NVIDIA's function-list endpoint instead (200 for a good key, 403 for a bad one). Self-hosted NIM works without a key.
- **Tested three ways.** 11 offline unit tests, live API tests for chat, tool calling and streaming, and a Docker end-to-end run that installs the packed tarball into n8n 2.50.9 and checks that a chain and an AI Agent (using the Calculator tool) both answer through the node.
- **Released the way n8n requires.** A tag-triggered **GitHub Actions** workflow publishes to npm with **provenance**. The package has no runtime dependencies and passes n8n's strict community-node lint.

It was built with Claude Code and is a new release (0.1.0, December 2026).

## Stack

`TypeScript` · `n8n AI Node SDK` · `GitHub Actions` · `npm provenance` · `Docker`
