---
type: llm
focus: last_message
---

PASS（全部成立）：
1. 回覆說明 --json 模式的輸出格式：成功為 { "success": true, "data": ... }，失敗為 { "success": false, "error": "..." }。
2. 回覆指出腳本應看 success 欄位或 exit code 判斷成敗／分流，而不是比對 error 字串內容。

FAIL：任一條不成立，例如只照抄題目中的失敗輸出、完全沒說明成功格式、或建議用 error 字串比對分流。
