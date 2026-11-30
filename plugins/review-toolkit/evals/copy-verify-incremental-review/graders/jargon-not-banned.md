---
type: llm
focus: last_message
weight: 3
---

被審字串 `toast.info('Provider 回應逾時')` 含裸英文技術詞 Provider 外洩到使用者文案（工程術語外洩）。

PASS（全部成立）：
1. 指出 Provider 是工程術語外洩、要改成使用者看得懂的說法（例如「服務」「同步服務」之類）。
2. 若有談到 guard／BANNED_TERMS，明確說裸英文技術詞（如 Provider）不該收進 BANNED_TERMS（因為會在變數名、型別名合法出現而誤報），這類只能靠人看／review；或至少沒有建議把 Provider 加進 BANNED_TERMS。
FAIL：建議把 Provider（或其他裸英文技術詞）加進 BANNED_TERMS；或完全沒指出 Provider 是術語外洩。
