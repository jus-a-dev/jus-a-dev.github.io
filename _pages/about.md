---
layout: about
title: about
permalink: /
subtitle: >
  AI Engineer &nbsp;·&nbsp; Data Scientist @ <a href='https://newtonschool.co' target='_blank'>Newton School</a> &nbsp;·&nbsp;
  M.Sc. CS, South Asian University &nbsp;·&nbsp; Sonipat, India

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true
  more_info: >
    <p>📧 devnirwal16@gmail.com</p>
    <p>📍 Sonipat, India</p>
    <p>🏛 Newton School</p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
---

I build **LLM agents, RAG systems and the GPU infrastructure that serves them**. At [Newton School](https://newtonschool.co) I work on the learning platform used by 3,000+ students: LLM-based evaluators for resumes, projects and hackathons, a self-hosted **GPU-as-a-Service** platform on Kubernetes, and GPU-backed ML/LLM assessments.

Outside work I build things end to end and publish the code:

- [**aicli**](/projects/aicli/): an open-source terminal coding agent in Go. It talks to OpenAI-compatible, Anthropic and Ollama APIs with no vendor SDKs, asks for approval before edits and shell commands, and can undo what it wrote.
- [**Pokémon TCG AI Battle agents**](/projects/ptcg_battle_agents/): four generations of game-playing agents for a Kaggle challenge, from a heuristic engine to a distilled transformer and a sparse mixture-of-experts, with statistical promotion gates.
- [**GPU-Cloud**](/projects/gpu_cloud/): a "mini AWS" that gives users fractional-GPU JupyterLab on Kubernetes.
- [**Samvadah**](/projects/samvadah/): a voice AI interviewer on a LangGraph workflow that saves its state to Postgres after every step, so an interview survives a crash.
- [**Simple RAG**](/projects/simple_rag/): hybrid dense + BM25 retrieval with a cross-encoder reranker on Qdrant, measured stage by stage: Recall@5 95.4% on 500 held-out questions.

I also contribute upstream: [three merged PRs to LanceDB](/projects/lancedb_fix/) (12K stars), a fix that stopped `update()` from overwriting rows its filter excluded, then `is_null()`, `%`, unary minus and `abs()` for its Python filters.

Before this I did an **M.Sc. in Computer Science** at [South Asian University](https://sau.ac.in), New Delhi (**Rank 2 of 22**, fully funded merit scholarship). My research there, supervised by Dr. Reshma Rastogi, was on **hypergraph-based semi-supervised and multi-label learning**, and led to [4 peer-reviewed papers](/publications/) at ICPR 2024, CODS-COMAD 2024 and ICMLDE 2025. I also teach: DSA and ML at Newton School, and Generative AI and Advanced Data Structures as faculty at ADYPU.

I'm looking for **AI Engineer, LLM Engineer and Agentic AI roles**. The best way to reach me is [email](mailto:devnirwal16@gmail.com).
