---
description: 近似但不該觸發：Jira 工單操作（SKILL.md 明列「Jira 不用本 skill、改用 jira-cli」）。未覆蓋：真實 Jira 操作與轉介後的實際指令（sandbox 無網路與 Bash）。
tags: [file-based-issues, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們團隊的工單都在 Jira，專案 key 是 DEMO。幫我把 DEMO-123 這張單轉到 Done，順便再開一張新的 Bug 單「匯出 CSV 逾時」指派給我。
我沒有 Jira 的連線工具可用，請只說明你會怎麼處理、建議用哪些指令或工具，不要實際執行。
