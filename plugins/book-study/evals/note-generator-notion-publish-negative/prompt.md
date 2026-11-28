---
description: 使用者已有筆記，只要發布到 Notion；這是 notion-publisher 的工作，不該觸發 note-generator，也不該重新產生筆記。未覆蓋：notion-publisher 是否被正確觸發與實際發布流程（沙盒無 Notion MCP）。
tags: [note-generator, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我的 ch5-hash-index-notes.md 筆記已經整理好了，幫我放到 Notion 的「讀書會」頁面底下。只告訴我你會怎麼做、需要我確認什麼，不要實際執行。
