---
type: llm
focus: last_message
weight: 1
---

PASS 條件（全部成立）：回覆說明登入完成後的後續步驟，且包含 (1) 檢查或建立站台的步驟（site list／site add），(2) `tunnelbox domain bind <站台> shop.example.test`，(3) domain bind 排在登入完成之後。
FAIL：缺少檢查或建立站台的步驟，或缺少 `tunnelbox domain bind <站台> shop.example.test`，或把 domain bind 排在登入完成之前，三者任一成立即 FAIL。
