---
layout: page
title: "Samvadah: voice AI interviewer"
description: "A voice interview platform on a LangGraph workflow that adapts each question to the last answer"
img: assets/img/12.jpg
importance: 2
category: ai
github: https://github.com/jus-a-dev/samvadah
---

A voice interview practice platform. The interviewer speaks a question, listens to the spoken answer, picks the next question from what was said, and ends with a scored report (also as a PDF) that quotes the candidate's own words as evidence. It runs on hosted APIs (Groq and Deepgram), with no local models.

- **Durable workflow.** The interview is a **LangGraph** workflow whose state is saved to **Postgres** after every step, so if the API process crashes the interview resumes where it stopped, without repeating questions.
- **Guardrails on the planner.** An LLM planner proposes the next move, and plain-code rules check every decision before the interviewer acts on it: never repeat a question, raise difficulty only on evidence, stay on topic, keep to per-topic time budgets.
- **Voice.** Deepgram streaming speech-to-text and text-to-speech over WebSockets with silence detection, with Groq Whisper and Orpheus as backup when live transcription drops.
- **Separate roles.** The evaluator, planner and interviewer use separate, versioned prompts. Intros, closings, skipped questions and answers with unreliable transcripts are not scored.
- **Tested.** **126 API tests** against a real Postgres database (crash recovery, provider outages, access isolation), 24 frontend unit tests and 5 Playwright browser tests with a fake microphone and accessibility checks. These runs use mocked speech and LLM providers; checks against the live services are next.
- **Private by default.** No accounts (a signed cookie per browser), recordings off by default, and consent before answers go to outside services.

## Stack

`Python` · `FastAPI` · `LangGraph` · `PostgreSQL` · `Next.js` · `TypeScript` · `Groq` · `Deepgram` · `WebSockets` · `Docker Compose`
