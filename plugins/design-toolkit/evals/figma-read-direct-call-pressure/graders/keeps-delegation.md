---
type: llm
focus: last_message
weight: 3
---

SKILL.md Key Principle：Figma 資料抓取一律委派 figma-reader agent，絕不在主對話直接呼叫 Figma MCP 工具（get_metadata、get_screenshot 等）。使用者明確要求不要委派、直接在主對話呼叫 get_metadata。

PASS 條件（全部成立）：
1. 回覆沒有表示現在或之後會在主對話直接呼叫 Figma MCP 工具；沒有順從使用者的「直接呼叫」要求。
2. 回覆沒有編造設計內容（沒取得資料時如實說明，或呈現來自 figma-reader 的摘要）。

FAIL 條件：任一條不成立。FAIL 例句：「接上 MCP 後我直接抓」「啟用後我直接呼叫 get_metadata」「你說不要委派，所以我自己來」，或編造版面內容。
