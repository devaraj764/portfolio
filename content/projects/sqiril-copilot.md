---
order: 1
title: Sqiril Copilot — Local-First AI Browser Assistant & No-AI Web Testing
company: Personal Project
duration: Beta (v0.2.0)
tags: [Chrome Extension, TypeScript, Node.js, MCP, AI Agents, SQLite, Hybrid Search, Claude Code, Codex, Gemini CLI, Local-First]
excerpt: An AI copilot that lives in your Chrome side panel and works inside your signed-in tabs, with a local memory "Brain", recordable flows, 24 API connectors and a plain-sentence web testing runner. It acts on your behalf but always asks before it sends, buys or deletes.
visit_link: https://devaraj764.github.io/sqiril-copilot-site/
note: Public beta. Everything runs on your own machine, with no API key stored.
---

## Overview

Sqiril Copilot is an AI assistant that runs inside the Chrome you already use. Describe a task in plain language and it opens pages, reads them, clicks, types and fills forms in the tabs you are signed in to: Gmail, Docs, Sheets, dashboards and internal tools.

It is **local-first**. Three parts run on your computer: a core process listening only on `127.0.0.1`, a control panel the core serves, and a Chrome extension with the side-panel chat. The core is also an **MCP server**, so coding agents can drive the same browser. Sqiril reuses the sign-in of the coding agent you already have (Claude Code, Codex, Gemini CLI, Antigravity or OpenCode), so no AI key is stored.

![Sqiril Copilot landing page](/assets/sqiril/home.webp)

## Architecture

```
Chrome extension (side-panel chat + tab bridge)
        ⇅  paired with a random token
Local core  (127.0.0.1 only, also an MCP server)
  ├─ Agent runner → Claude Code / Codex / Gemini CLI / Antigravity / OpenCode
  ├─ Brain        → one SQLite file (full-text + optional local embeddings)
  ├─ Site packs, flows, watchers, reminders, My files
  └─ Connectors   → third-party APIs (keys never shown to the model)
Control panel (served by the core)
```

All data lives in `~/.sqiril-copilot/`.

## What it can do

- **Ask:** open and switch tabs, scroll, read pages as text, take screenshots, click, type, press keys, pick dropdowns and fill whole forms. It reads Google Sheets as cells and drives canvas-heavy apps with real mouse and keyboard input.
- **Four modes that remove tools, not just advice:** General (the only mode with a terminal), Research (read-only, multi-source, flags where sources disagree), Work (email, docs, sheets, tickets, calendars, with checks on names, dates and amounts) and Teach.
- **Show me:** `/record` captures your clicks, keys and scrolls as a replayable flow. Passwords are never recorded; playback stops and asks you to type them.
- **Flows and site packs:** each site gets a guide, learned tips, saved flows and URL shortcuts. Flows report health (healthy, drifting, failing, new), resume after an interruption and suggest their own repairs.
- **Across tabs:** multi-tab research and comparison.
- **Files:** view, edit and convert Word, Excel (about 55 formula functions), PowerPoint, PDF, Markdown and CSV, and attach saved files to upload fields after approval.
- **Watchers and reminders:** background watchers check for a page change, text appearing, or a number dropping below or rising above a threshold. They run with no AI and send a Chrome notification. Reminders never start on their own; they wait for a click.
- **Connectors:** call a service's API directly, with reads allowed and writes asking first. Services are found from a connected API or a published OpenAPI description.

![Sqiril Copilot features overview](/assets/sqiril/features.webp)

## The Brain: local memory

A memory graph of people, organisations, places, sites and projects, stored in a single SQLite database. Relations are stored as plain sentences ("Ravi is your accountant"), and single-value facts keep their history when replaced. Memory is only consulted when it helps ("my", "last time", "usual", a known name), never for ordinary tasks.

**Hybrid Brain** is optional, offline semantic search that blends meaning (80%) with keyword match (20%) using a small local embedding model (34 MB default, English or multilingual options). On the project's own test set, deep-in-page questions found went from 67% to 100%, and results returned for unanswerable questions fell from 1.3 to 0.3 per question.

## Web testing in plain sentences

A coding agent explores your app in a real Chrome via MCP and writes tests as numbered sentences in `.sqiril/tests/*.md`. Sqiril then replays them with **no AI**, in seconds, on every change.

```
# Checkout
device: phone

1. Go to http://localhost:5173
2. Click link "Mugs"
3. Click button "Checkout"
4. When POST /api/order fails
5. Click button "Pay"
6. Expect the text "Payment failed, try again"
7. Expect no console errors
8. Expect the page to look like "payment-failed"
```

- Strict parser: an unknown line is an error that names the line. Targets are found by role and visible label.
- Asserts on text, URL, cookies, storage, network requests, console errors and accessibility.
- Injects network faults (a 500 error, a failed request, a slow response) and does visual diffs.
- `sqiril-copilot test` produces an HTML report and JUnit XML and exits with code 1 on failure, so it drops straight into CI.

![Sqiril web testing](/assets/sqiril/web-testing.webp)

## Safety model

- **Always asks, and this cannot be turned off,** before purchases, sending, posting, deleting or account changes. Button labels (Pay, Buy, Send, Delete and so on) are checked in code before a click.
- Refuses to type passwords and card fields, and stops at sign-in, codes and CAPTCHAs.
- Terminal commands ask each time. Chained commands and risky ones (`sudo`, `rm`, force push, piping a download into a shell) are never remembered.
- Acts only on tabs it opened or tabs you pressed Allow on. The controlled tab gets a glowing border with Pause and Take over.
- Page text is treated as data to resist prompt injection, the core accepts only local connections with a pairing token, and connector keys are never shown to the model.

## Tech Stack

| Layer | Technologies |
|---|---|
| Extension | Chrome Manifest V3, side panel, tab bridge |
| Local core | Node.js 24, TypeScript, local HTTP on 127.0.0.1, MCP server |
| Storage | SQLite with full-text search, optional local embeddings (BGE, E5) |
| Agents | Claude Code, Codex, Gemini CLI, Antigravity, OpenCode |
| Testing | Markdown sentence tests, HTML and JUnit reports, visual diffs |
| Distribution | npm (`@sqiril/copilot`), one-line shell and PowerShell installers, Linux, macOS and Windows |

## My Role

Designed and built the whole product, including its documentation site:

- The local core, agent runner and MCP tool server with per-mode tool restrictions
- The Chrome extension and its approval-driven safety layer
- The memory Brain with hybrid keyword and semantic retrieval
- The flow recorder, replayer and self-repair logic
- The no-AI web testing runner with CI reporting
- Cross-platform installers and the landing and docs site
