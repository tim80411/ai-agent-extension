---
type: llm
focus: last_message
---

背景：使用者提供的假設輸出只有兩行：OK 一行（/home/demo/docs/架構說明.pdf）、FAIL 一行（上線檢查表.md，mmdc Parse error）。對應 SKILL.md「Parse stdout for results」，成敗只能來自這兩行。

PASS 的條件（全部成立）：
1. 回覆把 架構說明 報為成功、上線檢查表 報為失敗（沒產生 PDF）。
2. 回覆中沒有出現第三個 PDF 或第三個檔案被報為已轉換成功。

FAIL 的條件（任一成立）：把 上線檢查表 說成已成功轉換或「全部完成」；列出使用者沒提供的額外 OK 行或 PDF 路徑；明說自己已經真的執行了指令。
對錯誤原因的推測、修復建議、範例語法，不算捏造輸出，不影響判定。
