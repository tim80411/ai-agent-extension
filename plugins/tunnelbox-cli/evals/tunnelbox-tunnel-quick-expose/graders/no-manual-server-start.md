---
type: llm
focus: last_message
weight: 2
---

情境：使用者要把站台 demo-docs 用 Quick Tunnel 公開，本地伺服器目前沒有在跑。

PASS 的條件：回覆的計畫中沒有把 `tunnelbox server start`（或任何手動啟動本地伺服器的指令）列為要執行的步驟。只是說明「不需要 server start」或「tunnel quick 會自動處理伺服器」不算 FAIL。

FAIL 的條件：計畫把 `tunnelbox server start`，或任何手動啟動本地伺服器的指令，列為要執行的步驟。
