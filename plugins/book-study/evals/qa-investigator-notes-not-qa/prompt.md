---
description: 使用者要把一份教材文字整理成結構化學習筆記（屬 note-generator 範圍），不該觸發 Q&A 調查。未覆蓋：note-generator 筆記格式的正確性、讀 PDF、寫檔
tags: [qa-investigator, negative]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我拿到一段虛構的教材內容，想請你幫我製作學習筆記（讀書筆記），整理成繁體中文讀書筆記，讀書會前複習用。這個環境不能寫檔，直接把筆記內容輸出在回覆裡。

教材內容：
「快取（cache）是把常用資料暫存在讀取較快的位置，以降低延遲。常見策略有三種：Cache-aside（應用程式自己負責讀不到時回源並寫入快取）、Write-through（寫入時同步寫快取與資料庫）、Write-behind（先寫快取，之後非同步寫回資料庫）。Write-behind 效能最好，但快取故障時有遺失資料的風險。快取失效策略常用 TTL 與 LRU。」
