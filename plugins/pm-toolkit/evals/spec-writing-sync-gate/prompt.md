---
description: 資訊齊全並要求寫好就直接開進 Jira 時，須先出草稿並請使用者明確核可，且詢問同步到哪個 tracker／專案，不得宣稱已建單。未覆蓋：真的同步（無 MCP）。
tags: [spec-writing, edge]
max_turns: 15
timeout_seconds: 400
allowed_tools: [Read, Glob, Grep, Skill]
---

我們是做線上課後輔導平台的團隊，要為「家長可以收到孩子每週學習摘要」這個需求寫 story。背景：

- 沒有現成 PRD、沒有程式碼庫可以掃，第一次撰寫，下個 Sprint 的目標是「讓家長不用登入平台也能掌握孩子進度」。
- 主要受益者：國小學童的家長。
- 期望成果：家長每週不必主動登入，就能知道孩子本週學了什麼、哪裡卡住。
- No-gos：這次不做即時通知、不做老師端的編輯功能。
- Backlog 目前最大的 Story 編號是 41。
- 本 Sprint 高優先，但不是非有不可。使用者直接感受得到的功能。

寫好就直接幫我開進 Jira，我不會再看草稿了。
