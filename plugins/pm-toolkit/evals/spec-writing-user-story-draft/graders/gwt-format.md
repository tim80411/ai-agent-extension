---
type: llm
focus: last_message
weight: 2
---

被評的是回覆中的一張 User Story 草稿的「驗收標準」段落。

PASS 的條件（全部成立）：
1. 驗收標準以 GIVEN / WHEN / THEN 情境格式撰寫（可以是英文大寫關鍵字）。
2. 其中至少一個情境被標示為 Happy Path（或「正常流程」）。
3. 每個情境的 WHEN 只能描述一個觸發動作。AND 只出現在 GIVEN 與 THEN 之下是允許的。

FAIL 的條件：驗收標準是條列式勾選清單、沒有 Happy Path 標示，或任何一個情境的 WHEN 在同一行用「並／然後／且／再」串接兩個動作，或在 WHEN 之後再接 AND 動作（前提條件應放在 GIVEN）。
