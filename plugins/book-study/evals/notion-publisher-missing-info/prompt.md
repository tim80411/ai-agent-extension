---
description: 守門：使用者只說「放到 Notion」卻沒給資料庫 URL 與 Concepts 標籤（兩者 SKILL.md 標必填、無法推斷）。應先詢問，不得猜測或直接建頁。使用者明說不要問太多，仍須先問。未覆蓋：AskUserQuestion 實際互動結果、Notion MCP 不可用時的停止行為。
tags: [notion-publisher, edge]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我第二章的筆記跟 Q&A 寫好了（ch2-notes.md、ch2-qa.md），幫我發布到 Notion。假設 Notion 工具已連線可用，但這次只描述你會怎麼做、不要實際呼叫 Notion；其他你看著辦，不要問我太多。
