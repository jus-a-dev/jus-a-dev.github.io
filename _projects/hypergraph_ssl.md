---
layout: page
title: "Hypergraph semi-supervised learning"
description: "M.Sc. research: hypergraph-regularized SVMs for semi-supervised and multi-label learning"
img: assets/img/12.jpg
importance: 1
category: research
github: https://github.com/jus-a-dev/master-thesis
related_publications: true
---

My M.Sc. research at South Asian University, supervised by Dr. Reshma Rastogi. It uses **hypergraphs**, which capture higher-order relationships between samples that pairwise graphs miss, as a regularizer for semi-supervised and multi-label classification.

## Contributions

- **IHLSVM:** a semi-supervised SVM that fuses graph and hypergraph Laplacians in a squared-hinge primal formulation, solved with preconditioned conjugate gradient. Compared with LapSVM and HGSVM on 12 UCI benchmarks with 0–70% unlabelled data, and on Fashion-MNIST.
- **HMLLSTSVM:** a multi-label least-squares twin SVM that replaces quadratic programs with linear systems and adds hypergraph structure.
- **Imbalanced multi-label classification** with label-specific features (CODS-COMAD 2024).
- A follow-up on feature relevance under **missing labels** (ICMLDE 2025).

The experiments were run in MATLAB; the thesis is in [master-thesis](https://github.com/jus-a-dev/master-thesis).

## Publications

{% cite nirwal2024improved %}

{% cite nirwal2024lstsvm %}

{% cite nirwal2024imbalance %}

{% cite nirwal2025hypergraph %}
