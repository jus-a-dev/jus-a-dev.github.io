---
layout: page
title: "Claude Code skill: Kaggle competition setup"
description: "An agent skill that sets up a private Kaggle competition end to end"
img: assets/img/3.jpg
importance: 7
category: ai
github: https://github.com/jus-a-dev/kaggle-competition-create-skill
---

A **Claude Code skill** that creates and configures a private Kaggle Community Prediction competition.

- Uses the **Kaggle CLI** first and **Playwright MCP** browser automation for the steps that exist only on the website.
- Encodes guardrails and an error-recovery playbook for the parts that tend to fail.
- Includes a standard-library Python script that builds **stratified, validated** train, test and solution files.

## Stack

`Claude Code skills` · `Kaggle CLI` · `Playwright MCP` · `Python`
