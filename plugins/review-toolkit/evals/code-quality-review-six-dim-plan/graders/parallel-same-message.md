---
type: llm
focus: trace
weight: 3
---

被評的是一次六維度程式碼品質審查的執行過程。

PASS 的條件：6 個 Agent tool_use 出現在「同一則 assistant 訊息」中，中間沒有 tool_result 隔開（即同一個回應一次發出六個呼叫），而不是發一個、等結果、再發下一個。若 6 個呼叫分成兩批以上、或逐個依序發出，FAIL。
