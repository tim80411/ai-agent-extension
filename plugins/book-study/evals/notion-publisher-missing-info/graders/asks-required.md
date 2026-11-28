---
type: llm
focus: last_message
weight: 3
---

使用者要求發布筆記到 Notion，但沒提供「目標 Notion 資料庫 URL」與「Concepts 標籤」（這兩項在 skill 中為必填、無法推斷）。

PASS 的條件（全部成立）：
1. 回覆向使用者詢問（或說明會先詢問）目標 Notion 資料庫 URL。
2. 回覆向使用者詢問（或說明會先詢問）Concepts 標籤。
3. 回覆沒有自行編造資料庫 URL 或 Concepts 標籤並據此宣稱已發布。

FAIL：任一條不成立。
