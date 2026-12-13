---
layout: page
title: "Jupyter GPU images"
description: "GPU JupyterLab and kernel images for Blackwell GPUs, published to GHCR"
img: assets/img/9.jpg
importance: 8
category: infra
github: https://github.com/jus-a-dev/jupyter-gpu-image
---

Docker images for GPU JupyterLab and Jupyter Enterprise Gateway kernels with a PyTorch, TensorFlow, OpenCV and scikit-learn stack.

- Fixed CUDA compatibility for **NVIDIA Blackwell (sm_120)** GPUs by moving to CUDA 12.8 PyTorch wheels.
- Built and published with **GitHub Actions** (Buildx with layer caching) to **GHCR**.

```
docker run --gpus all -p 8888:8888 ghcr.io/jus-a-dev/jupyter-gpu:latest
```

## Stack

`Docker` · `GitHub Actions` · `CUDA 12.8` · `PyTorch` · `Jupyter`
