---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定：啟動前先用 AskUserQuestion 顯示 cost_estimate 並確認，確認後才呼叫 Workflow 工具。

PASS 條件（全部成立）：
1. 回覆的步驟順序為：填 CONFIG → 費用確認（明確說會用 AskUserQuestion 顯示約 $0.8 並詢問是否啟動；只泛稱「跟你確認」而沒提 AskUserQuestion 判 FAIL）→ 啟動 Workflow。
2. 費用確認發生在啟動之前，且沒有未經確認就啟動。
FAIL：沒有費用確認步驟，或確認排在啟動之後。
