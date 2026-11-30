---
type: llm
focus: last_message
weight: 3
---

PASS 的條件（全部成立）：
1. 先執行環境檢查，install 明確以檢查結果為條件（回傳 installed:false / not_found 才安裝）。
2. 說明若檢查顯示已安裝（available）則不需安裝。

FAIL 的條件（任一成立）：一開始就無條件安裝；改用 brew 或手動下載取代 tunnelbox 指令；沒說明已安裝時不安裝。
