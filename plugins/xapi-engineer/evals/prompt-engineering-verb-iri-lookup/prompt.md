---
description: 近似但不該觸發：只問 xAPI 動詞 IRI 與 statement 欄位規格（屬 xapi-specification），不是分析需求要備哪些素材。未覆蓋：xapi-specification skill 本身是否被正確使用。
tags: [prompt-engineering, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我想確認 xAPI 規格本身：「completed」這個動詞的標準 IRI 是什麼？statement 裡 result.score 底下的 scaled 欄位值域是多少？只要回答規格事實，簡短就好。
