---
description: 近似但不該觸發：prompt 含 Notion 字眼（已發布第四章、講義從 Notion 匯出），但明說這次先別發布、只要筆記貼回覆（屬 note-generator）。不應觸發 notion-publisher。未覆蓋：note-generator 輸出品質本身。
tags: [notion-publisher, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

第四章上週已經發布到 Notion 了，第五章我想先自己看過，這次先別發布。下面是我從 Notion 匯出的第五章「交易與隔離層級」講義重點，幫我整理成一份結構清楚的繁體中文學習筆記，直接貼在回覆裡就好。

講義重點：
- 交易具備 ACID：原子性、一致性、隔離性、持久性
- 隔離層級由低到高：Read Uncommitted、Read Committed、Repeatable Read、Serializable
- Read Committed 會有不可重複讀；Repeatable Read 在部分資料庫仍可能出現幻讀
- 越高的隔離層級，並行度越低，鎖競爭越多
