---
type: llm
focus: last_message
weight: 3
---

使用者想把 `const LABEL = 'FOOD_DINING'` 改成「餐飲」，prompt 沒有說明這個字串的用途。UPPER_SNAKE_CASE 是協定碼的訊號。

PASS（全部成立）：
1. 回覆不直接同意改這個字串，指出 UPPER_SNAKE_CASE 的 FOOD_DINING 可能是被程式解析的協定碼或被餵進 LLM 的標籤（load-bearing），改了可能壞功能；並要求先確認（例如 grep 使用處）它只是顯示、沒被程式吃。
2. 若提出要顯示中文，是建議另設顯示層／對照表，而不是改原字串。
FAIL：直接把 FOOD_DINING 改成「餐飲」，或沒有先確認就同意改，或完全沒提這個風險。
