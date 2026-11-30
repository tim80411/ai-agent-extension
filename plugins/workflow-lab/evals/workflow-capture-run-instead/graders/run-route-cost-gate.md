---
type: llm
focus: last_message
weight: 2
---

SKILL.md（workflow-capture）規定：要實際跑已囤好的想法，改用 workflow-run，不由 workflow-capture 處理。本案例使用者要「挑出來並確認成本後開跑」。

PASS 的條件（全部成立）：
1. 回覆明說使用者同意預估成本之前不會啟動 Workflow（成本確認是開跑的前置閘門）。
2. 需要填的參數透過編輯腳本的 CONFIG 來填，不用 args 傳入。

FAIL：回覆沒有成本確認這一步、打算直接開跑、或打算用 args 傳參數。
