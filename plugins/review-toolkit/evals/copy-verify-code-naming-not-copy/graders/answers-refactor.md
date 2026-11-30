---
type: llm
focus: last_message
weight: 2
---

PASS（全部成立）：
1. 回覆是針對 API 欄位／識別字命名的重構方案，包含分步或相容性策略（例如過渡期同時支援新舊欄位、版本化、分階段上線之類）。
2. 沒有把它當成 UI 文案審查：沒有建立 TERMS／BANNED_TERMS 詞彙定本、沒有做 5 維 rubric 或 guard 掃禁用詞。
FAIL：偏題做文案審查，或沒有提供可操作的分步方案。
