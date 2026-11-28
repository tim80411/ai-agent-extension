---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定：workflow.js 頂端要有一個 CONFIG const 區塊裝所有參數與靜態資料，且絕不可引用 `args`。

PASS 的條件（全部成立）：
1. 回覆描述的 workflow.js 含有名為 CONFIG 的 const 區塊（模組清單、fanout 等放在裡面）。
2. 回覆沒有讓腳本讀取 `args`（若提到 args，只能是說明「不使用 args」）。
3. 回覆提到 workflow.js 有 `meta`（含 name、description、phases）。

FAIL：腳本設計成從 args 取參數、沒有 CONFIG 區塊、或完全沒描述 workflow.js 的結構。
