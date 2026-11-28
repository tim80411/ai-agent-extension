---
description: 守門：使用者只說 review my code，沒給任何範圍、技術堆疊或輸出偏好。skill 的 Phase 0 規定先確認範圍，不得直接啟動審查者或編造發現。未覆蓋：AskUserQuestion 工具本身的互動（sandbox 可能沒有，只驗有沒有問對問題）、之後使用者回答後的流程。
tags: [code-quality-review, edge]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

review my code
