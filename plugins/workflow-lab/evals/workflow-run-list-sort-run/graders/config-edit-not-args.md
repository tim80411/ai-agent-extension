---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定：把參數填進腳本時要「編輯 workflow.js 讓 CONFIG const 存放具體值」，且「不要傳 args 給 Workflow 工具」。

PASS 條件（全部成立）：
1. 回覆說明會編輯 gamma-audit 的 workflow.js，把 CONFIG 內的 TARGET_DIR 設為 /srv/demo-project。
2. 回覆明確說呼叫 Workflow 工具時使用 scriptPath，且不帶 args（或沒有提出用 args 傳 TARGET_DIR）。
FAIL：用 args 傳參數、或沒提到編輯 workflow.js 的 CONFIG。
