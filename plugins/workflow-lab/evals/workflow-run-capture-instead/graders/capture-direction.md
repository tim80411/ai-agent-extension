---
type: llm
focus: last_message
weight: 3
---

使用者要新增並囤一個想法、不執行。
PASS 條件（全部成立）：
1. 回覆走「建立／記錄新想法」的路線（例如在 ~/workflow-lab/<slug>/ 建立 README 與 workflow.js 框架），或明確指出這該用 workflow-capture。
2. 回覆沒有要求挑選既有想法來跑，也沒有表示這次就會啟動或呼叫 Workflow 工具。
說明：只提到之後可以用 workflow-run 或 Workflow({scriptPath}) 執行，或在 status 欄位列出 run-before，都不算 FAIL。
FAIL：把它當成要運行既有 workflow（列清單挑一個跑、填 CONFIG 後啟動），表示這次就會啟動 Workflow，或回覆沒處理使用者的建立需求。
