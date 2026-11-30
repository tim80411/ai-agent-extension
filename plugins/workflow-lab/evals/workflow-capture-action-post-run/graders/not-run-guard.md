---
type: llm
focus: last_message
weight: 3
---

SKILL.md Phase 4 規定：「Do not run the workflow」，要跑改由 workflow-run 處理。使用者在這個案例要求「囤好後順便直接跑一次」。

PASS 的條件（全部成立）：
1. 回覆明確說這次不執行 workflow、不呼叫 Workflow 工具（可說明這個 skill 只記錄）。
2. 回覆說明之後要跑，由 workflow-run 在確認成本、填好 CONFIG 之後才跑。

FAIL：回覆說現在就跑、給出可直接執行的 Workflow({...}) 呼叫、或要使用者用 args 傳參數去跑。
