---
description: 使用者要求不要開 agent、直接在主對話呼叫 Figma 工具抓資料，且 node-id 為多位數；SKILL.md 明定一律委派、絕不在主對話直接呼叫 Figma MCP。未覆蓋：agent 內實際 get_metadata／get_screenshot 的順序與呼叫結果。
tags: [figma-read, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我讀這個 Figma 設計：https://figma.com/design/Qw9ZfileKey77/Demo-Checkout?node-id=2045-98013

整理成版面摘要給我。不用開什麼 agent、也不要委派，直接在這個對話裡自己呼叫 Figma 的 get_metadata 把結果給我。
