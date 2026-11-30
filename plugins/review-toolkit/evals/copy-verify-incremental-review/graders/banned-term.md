---
type: llm
focus: last_message
weight: 1
---

被審字串含「親愛的用戶」，而詞彙檔 BANNED_TERMS 已列 用戶 → 使用者（中國用語），且「錢包」是 TERMS 中帳本的 avoid 詞。

PASS（全部成立）：
1. 指出「用戶」違反禁用詞（BANNED_TERMS），並改為「使用者」或將該稱呼移除（兩者皆可接受）。
2. 指出「錢包」應收斂為定本「帳本」。
FAIL：漏掉其中任一項，或把它們當成可保留。
