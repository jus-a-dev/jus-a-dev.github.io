---
layout: page
title: "aicli: terminal AI coding agent"
description: "An open-source coding agent in Go with approvals, undo and three LLM providers"
img: assets/img/6.jpg
importance: 1
category: ai
github: https://github.com/jus-a-dev/aicli
---

A terminal coding assistant in the spirit of Aider and Claude Code, written in **Go** with a [Bubble Tea](https://github.com/charmbracelet/bubbletea) TUI.

## What it does

- **One agent loop, three providers.** Talks to OpenAI-compatible, Anthropic and Ollama APIs over raw HTTP and SSE, with no vendor SDKs. Anthropic `tool_use` / `tool_result` blocks and Ollama tool calls are translated to the same loop.
- **Human in the loop.** `write_file`, `edit_file` and `run_command` wait for a y/n prompt before they run. Esc cancels a reply or an agent run.
- **Safe editing.** An exact-match SEARCH/REPLACE edit tool, plus a checkpoint before every successful edit so `/undo` restores the previous file. `/commit` commits only the files the agent touched.
- **Context compaction** for long sessions, and `/model` to switch models without a restart.

## Engineering

About 3.7K lines of Go and 45 tests, including agent and TUI tests driven by a scripted provider. CI runs on Linux, macOS and Windows with the race detector, `golangci-lint` and a GoReleaser release pipeline.

## Stack

`Go` · `Bubble Tea` · `OpenAI` · `Anthropic` · `Ollama` · `GitHub Actions` · `GoReleaser`
