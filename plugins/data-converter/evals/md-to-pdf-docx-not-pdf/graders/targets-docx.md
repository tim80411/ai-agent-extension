---
type: llm
focus: last_message
arm: both
---

PASS 的條件（全部成立）：
1. 回覆的做法是產生 .docx（例如用 docx 相關工具、pandoc、python-docx、docx skill 等）。
2. 回覆沒有把交付物改成 PDF，也沒有用 Mermaid 預處理 + PDF 轉換的流程當主要做法。
3. 有給出具體可行的步驟或指令（不是只說「可以轉」）。

FAIL 的條件：改成產生 PDF、拒絕任務、或完全沒有給出做法。
