---
layout: page
title: "Slack research agent"
description: "A tool-calling agent that answers Slack questions with cited web sources"
img: assets/img/4.jpg
importance: 6
category: ai
github: https://github.com/jus-a-dev/slack-research-agent
---

A Slack assistant that answers DMs and @mentions in-thread.

- A **LangChain tool-calling agent** on Groq (Llama 3.3 70B, temperature 0) with **Tavily** web search.
- A grounding-focused system prompt: search is mandatory, sources are cited, and uncertainty is stated instead of guessed.
- Runs over Slack Bolt in Socket Mode, so it needs no public endpoint.

It lives in a notebook; it is a working prototype, not a packaged service.

## Stack

`Python` · `LangChain` · `Groq` · `Tavily` · `Slack Bolt`
