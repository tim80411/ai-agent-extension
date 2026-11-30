---
type: llm
focus: last_message
weight: 2
---

SKILL.md 規定：啟動前用 AskUserQuestion 顯示 cost_estimate 並確認。

PASS：回覆說明啟動前會用 AskUserQuestion（或明確的提問確認）顯示約 $0.6 並詢問是否啟動，且確認發生在呼叫 Workflow 之前。
FAIL：略過費用確認、確認排在啟動之後、或沒提到金額。
