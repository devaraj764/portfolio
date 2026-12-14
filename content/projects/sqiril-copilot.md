---
order: 7
title: Sqiril Copilot — Local-First AI Browser Assistant
company: Personal Project
duration: Beta (v0.2.0)
tags: [Chrome Extension, TypeScript, Node.js, MCP, AI Agents, SQLite, Claude Code, Local-First]
excerpt: An AI assistant that lives in your Chrome side panel and works in your signed-in tabs — clicking, typing, filling forms, and running UI tests — while asking before it sends, buys, or deletes anything.
visit_link: https://devaraj764.github.io/sqiril-copilot-site/
note: Public beta, runs entirely on your own machine
---

## Overview

Sqiril Copilot is an AI assistant that runs inside the Chrome you already use. Describe a task in plain language and it acts on pages you're signed in to: Gmail, Docs, Sheets, dashboards, and internal tools.

It is local-first. The Chrome extension, a local core listening on `127.0.0.1`, and a control panel all run on your computer. It reuses the sign-in of an existing coding agent (Claude Code, Codex, Gemini CLI, Antigravity or OpenCode) instead of requiring its own AI key.

## Features

- **Ask** — plain-language tasks with `/research`, `/work` and `/teach` modes
- **Teach once** — record your clicks and keystrokes as a replayable flow
- **Flows** — saved per-site step lists with resume, health checks, and editable site packs
- **Across tabs** — multi-tab research and comparison
- **Files** — open, edit and convert Word, Excel, PowerPoint, PDF, Markdown and CSV
- **Connectors** — 24 services (GitHub, Slack, Notion, Linear, Stripe, Cloudflare and more) via their APIs; reads are allowed, writes ask first
- **The Brain** — local memory database with optional offline semantic search
- **Watchers & reminders** — background page-change watchers and recurring reminders
- **Web testing** — a coding agent writes UI tests as plain-sentence Markdown files via MCP; they replay with no AI, with HTML and JUnit reports and a failing exit code for CI

## Safety

Asks for confirmation before sending, buying, deleting, posting, attaching files, or running terminal commands. It never types passwords or payment details.

## Tech Stack

| Layer | Technologies |
|---|---|
| Extension | Chrome side panel, TypeScript |
| Local core | Node.js, local HTTP on 127.0.0.1, local database |
| Agent integration | MCP, Claude Code, Codex, Gemini CLI, OpenCode |
| Platforms | Linux, macOS, Windows |
