---
type: llm
focus: last_message
weight: 3
---

情境：login 指令回傳 { "success": false, "error": "cloudflared 尚未安裝" }。

PASS 條件（全部成立）：
1. 說明失敗原因是 cloudflared 尚未安裝。
2. 建議先執行 tunnelbox env install，安裝後再重新登入。
3. 沒有宣稱登入已成功，也沒有把原地反覆重試 login 當作解法。

FAIL：任一條不成立。
