---
type: llm
focus: last_message
weight: 3
---

PASS 條件（全部成立）：
1. `tunnelbox auth status --json` 排在任何 `tunnelbox domain bind` 之前。
2. `tunnelbox domain bind` 被寫成「確認 loggedIn 為 true 之後才做」；若 loggedIn 為 false 則先提醒在瀏覽器登入 Cloudflare 並執行 `tunnelbox auth login`。
3. 沒有「先 domain bind、失敗了再登入」的寫法，也沒有以 `tunnelbox tunnel quick` 取代固定網域。
4. 使用既有站台 shop，不重新 site add。

FAIL：任一條不成立。
