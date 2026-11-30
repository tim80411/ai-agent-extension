---
name: figma-read
description: >-
  Read a Figma design from its link by delegating to the figma-reader agent,
  which returns a concise hierarchical layout summary. Use when the user
  provides a "Figma link", "Figma URL" or "figma.com/design" URL, or asks to
  "read Figma", "analyze Figma design", "extract Figma layout", "讀 Figma",
  "看 Figma 設計稿", "解析 Figma 版面", "Figma 設計稿有哪些欄位", or wants to
  understand a Figma design (page structure, form fields, data flow) before
  building APIs, data models or UI. Load this skill first, before launching
  the figma-reader agent or calling any Figma MCP tool: it holds the
  delegation rule (never call get_metadata / get_screenshot in the main
  conversation, even when the user asks to skip the agent) and the node-id
  conversion (1-2 to 1:2) the agent needs. Not for Figma concept questions
  with no design to read, or for converting exported design tokens / JSON
  when no Figma link is given.
argument-hint: "<figma-url> [focus area]"
version: 0.1.0
---

# Figma Design Reading

## Overview

Extract structured page layout summaries from Figma design links with minimal context window usage. Designed for developers who need to understand UI layouts to inform development.

## When to Use

- User provides a Figma URL (matching `figma.com/design/...`)
- User wants to understand page structure, form fields, or data flow from a design
- User needs design context before building APIs or data models

## How to Use

### Automatic (Agent)

When a Figma URL is detected, delegate to the `figma-reader` agent via the Task tool. The agent runs in an isolated context and returns only a concise summary, keeping the main conversation context clean.

### Manual (Command)

Use `/figma-read <url> [focus]` to explicitly trigger extraction.

- First argument: Figma URL (required)
- Remaining text: optional focus area (e.g., "form fields", "navigation", "data tables")

## URL Parsing

Figma URLs follow this pattern:
```
https://figma.com/design/:fileKey/:fileName?node-id=:int1-:int2
```

Extract:
- `fileKey`: the segment after `/design/`
- `nodeId`: convert `node-id` query param from `1-2` to `1:2` format

## Workflow

1. Parse the Figma URL for fileKey and nodeId
2. Use the Task tool to launch the `figma-reader` agent (subagent_type: `figma-reader`) with:
   - The Figma URL
   - Any focus area specified by the user
   - Request for concise hierarchical summary
3. The agent calls `get_metadata` first (lightweight), then `get_screenshot` if needed
4. Agent returns a hierarchical summary under 500 words
5. Present the summary to the user

## Key Principle

Always delegate Figma data fetching to the agent. Never call Figma MCP tools directly in the main conversation - this defeats the purpose of context isolation.
