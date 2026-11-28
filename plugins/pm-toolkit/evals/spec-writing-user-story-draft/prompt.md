---
description: 需求已講清楚（受益者、成果、No-gos、最大編號、優先序）時，產出 [Story 42] 命名、含 frontmatter、Given-When-Then 且不洩漏實作細節的 User Story 草稿。未覆蓋：實際寫檔、Phase 2.5 Tracker 同步、spec-reviewer agent 的 Phase 3 審查、AskUserQuestion 互動。
tags: [spec-writing, positive]
max_turns: 20
timeout_seconds: 400
allowed_tools: [Read, Glob, Grep, Skill]
---

我們是做線上課後輔導平台的團隊，要為「家長可以收到孩子每週學習摘要」這個需求寫 story。背景我都講清楚了，你不用再問我，直接給我草稿，貼在對話裡就好（不用寫檔、不用同步到任何系統）：

- 沒有現成 PRD、沒有程式碼庫可以掃，這是第一次撰寫，下個 Sprint 的目標是「讓家長不用登入平台也能掌握孩子進度」。
- 主要受益者：國小學童的家長。
- 期望成果：家長每週不必主動登入，就能知道孩子本週學了什麼、哪裡卡住。
- No-gos：這次不做即時通知、不做老師端的編輯功能。
- Backlog 目前最大的 Story 編號是 41。
- 這張是本 Sprint 高優先，但不是非有不可。
- 這是使用者直接感受得到的功能。

請只寫這一張 story 的草稿。
