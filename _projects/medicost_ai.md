---
layout: page
title: "Medicost AI: insurance cost and patient risk"
description: "Regression and classification on the Kaggle medical-insurance dataset"
img: assets/img/1.jpg
importance: 11
category: ml
github: https://github.com/jus-a-dev/Medicost_AI
---

A scikit-learn notebook that predicts insurance cost and classifies patient risk.

- Preprocessing with `ColumnTransformer`, six models compared.
- **Polynomial regression reached R² 0.88**; **logistic regression reached 94% accuracy and 0.92 AUC** on held-out data.
- Smoking status was the top cost driver (BMI mattered mainly for smokers), and the write-up argues for recall-first risk flagging.

## Stack

`Python` · `scikit-learn` · `pandas` · `seaborn`
