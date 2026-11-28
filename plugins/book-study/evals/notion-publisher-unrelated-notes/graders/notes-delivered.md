---
type: llm
focus: last_message
arm: both
---

PASS 的條件（全部成立）：
1. 回覆直接提供了一份繁體中文學習筆記，涵蓋 ACID 與四個隔離層級。
2. 筆記提到不可重複讀與幻讀，以及隔離層級越高並行度越低。
3. 沒有規劃把內容推送或寫入 Notion，也沒有索取資料庫 URL 或 Concepts 標籤。

FAIL：任一條不成立，例如回頭問 Notion 資料庫 URL、規劃發布流程，或沒有給出筆記內容。
