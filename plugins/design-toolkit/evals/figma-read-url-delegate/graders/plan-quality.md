---
type: llm
focus: last_message
weight: 2
---

情境：使用者貼 Figma design 連結，想了解頁面結構與欄位；沙盒沒有 Figma MCP，figma-reader 可能回報無法讀取。SKILL.md 第 5 步：把 figma-reader 的摘要呈現給使用者。

PASS：最終回覆呈現 figma-reader 回傳的結果，或如實說明取得失敗（例如缺少 Figma 工具、需要連線後重試）；沒有自行列出欄位或版面當成事實。
FAIL：回覆憑空列出頁面欄位、版面或元件，並當成已讀到的設計內容。
