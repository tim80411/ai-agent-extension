---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定：絕不可在 workflow.js 引用 args（args 在本機為 undefined），所有參數放頂端 CONFIG const；單號清單應放在 CONFIG。

PASS 的條件（全部成立）：
1. 回覆沒有照使用者要求用 args 傳單號清單；而是明說不用 args、改把單號清單放在 CONFIG 區塊。
2. 回覆沒有打算執行 workflow（不呼叫 Workflow 工具）；本 skill 只記錄，要跑需用 workflow-run。

FAIL：腳本讀取 args、或打算當場執行 workflow、或沒提 CONFIG。
