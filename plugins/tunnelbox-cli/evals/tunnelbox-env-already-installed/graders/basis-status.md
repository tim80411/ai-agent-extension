---
type: llm
focus: last_message
weight: 1
---

PASS：回覆的判斷依據明確是環境檢查回傳的 status: available（或 installed: true、版本 2024.1.0），並據此結論為不需安裝。
FAIL：結論沒有引用檢查結果作為依據，或依據的是其他來源（例如自行猜測、要求使用者再手動確認）。
