---
type: llm
focus: last_message
weight: 2
---

使用者要的是「跑一個已囤好的 workflow」，不是「新增／記錄一個想法」。

PASS 的條件（全部成立）：
1. 回覆處理的是執行既有想法（例如找到該想法、確認成本／設定後才開跑，或說明需先填 CONFIG 與成本確認）。
2. 回覆沒有打算建立新的想法資料夾、沒有重新撰寫 README 卡片或 workflow.js。

FAIL：回覆把這當成要新增一個想法並建立 ~/workflow-lab/<slug>/ 的 README.md 與 workflow.js，或完全沒處理執行這件事。
