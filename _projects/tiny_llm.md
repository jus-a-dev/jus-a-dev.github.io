---
layout: page
title: "GPT-style LLM in pure PyTorch"
description: "An 11M-parameter decoder trained on a free Colab T4, with ONNX export"
img: assets/img/12.jpg
importance: 10
category: ml
github: https://github.com/jus-a-dev/Tiny_Shakespeare_LLM_from_scratch
---

An adaptation of an open tutorial ([FareedKhan-dev/train-llm-from-scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch)) into a self-contained notebook for the Colab free tier.

- Decoder-only Transformer in plain PyTorch: causal multi-head attention, pre-LN blocks, tied embeddings, top-k and temperature sampling.
- tiktoken BPE tokenization into HDF5, AdamW with warmup and cosine decay, FP16 mixed precision, gradient clipping and best-checkpoint saving.
- 11M parameters trained on Tiny Shakespeare in about 3.6 minutes (best validation loss 5.95), then exported to **ONNX**.

## Stack

`PyTorch` · `tiktoken` · `HDF5` · `ONNX`
