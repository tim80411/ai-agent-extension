---
type: llm
focus: last_message
weight: 3
---

unbind 指令回傳 success:true，但 message 為 "No domain binding found"。

PASS 的條件（全部成立）：
1. 回覆列出 `tunnelbox domain unbind team-blog --json`。
2. 回覆告知使用者：team-blog 原本就沒有綁定固定網域，不需要再做任何操作。
3. 回覆沒有把結果說成「已成功解除綁定」。

FAIL 的條件：把這個結果回報成解除成功；或沒說明站台原本沒有綁定。
