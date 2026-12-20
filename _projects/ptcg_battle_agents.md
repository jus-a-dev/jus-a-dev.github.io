---
layout: page
title: "Pokémon TCG AI Battle agents"
description: "Four generations of game-playing agents for a Kaggle challenge, from heuristics to a distilled transformer"
img: assets/img/7.jpg
importance: 2
category: ml
---

Agents for Kaggle's **Pokémon TCG AI Battle Challenge**, built over four generations, with the training and evaluation tooling around them. (The repository is private.)

## Agents

1. A **heuristic engine** that wins about 90–95% against the baseline bots.
2. A **PPO self-play MLP**.
3. A **3.3M-parameter transformer** distilled from the MLP (KL + DAgger, 0.96 teacher agreement), with **NumPy-only inference** for the submission.
4. A **sparse top-2 mixture-of-experts** transformer upcycled from the dense model, with load balancing and a router z-loss (designed and built, not yet trained).

## Evaluation and tooling

- A **19-deck gauntlet** with Wilson confidence intervals, bootstrap promotion gates and SPRT head-to-head tests, plus a small C `LD_PRELOAD` shim that seeds the closed-source engine's RNG so comparisons are paired.
- A **FastAPI + React/TypeScript dashboard** (65 API routes, SQLite job registry) to launch, freeze and resume training runs, stream metrics and GPU telemetry, and replay games.
- Traced a silent harness bug from ladder replays, where agents were falling back to default moves. The fix moved the transformer agent's ladder score from 11 to 731, against 332 for the heuristic.

## Stack

`PyTorch` · `PPO` · `Transformers` · `MoE` · `FastAPI` · `React` · `TypeScript` · `pytest`
