---
description: 貼著邊界的負例：後端 REST API 欄位術語統一與欄位 glossary（程式識別字，非 user-facing 文案），不應觸發 copy-verify。未覆蓋：設計稿文案審查等其他邊界。
tags: [copy-verify, negative]
max_turns: 8
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
---

我們想替後端 REST API 的欄位做術語統一，建一份欄位 glossary：同一個概念現在有 user_name、userName、uname 三種寫法，後端 JSON 欄位與 TypeScript 型別都是這樣。

請給我一個方案：glossary 怎麼建、怎麼挑標準寫法、怎麼分步改、怎麼避免前後端同時改壞。只要寫方案，不要實際執行任何東西。
