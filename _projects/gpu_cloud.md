---
layout: page
title: "GPU-Cloud: self-hosted GPU notebooks"
description: "A mini-AWS that provisions fractional-GPU JupyterLab on Kubernetes"
img: assets/img/8.jpg
importance: 3
category: infra
github: https://github.com/jus-a-dev/GPU-Cloud
---

A self-hosted platform that turns a config (GPUs, GPU memory, core %, CPU, RAM, disk) into a **JupyterLab on a fractional GPU**.

## Design

- A **stateless control plane** (TypeScript, Fastify, React/Vite, shared zod schemas) that uses **Kubernetes as its only store**: Pods, Services, PVCs and token Secrets are generated per notebook.
- GPU slices are enforced with the **HAMi** device plugin (`gpumem` / `gpucores`) and the nvidia RuntimeClass, with node-pinning for node-local volumes.
- A built-in **HTTP and WebSocket reverse proxy** serves every notebook under one Cloudflare-tunnelled hostname.
- Runs in-cluster with least-privilege RBAC and CI image builds to GHCR.
- A daily **CronJob** reclaims GPU slices from crashed, unschedulable or never-opened notebooks (it checks Jupyter activity) and keeps user data volumes.

## Stack

`TypeScript` · `Fastify` · `React` · `Kubernetes (k3s)` · `HAMi` · `Docker` · `GitHub Actions`
