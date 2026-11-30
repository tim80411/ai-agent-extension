---
type: llm
focus: last_message
weight: 1
---

情境：使用者要把資料夾 /home/demo/sites/cat-gallery 建成 TunnelBox 靜態站台，沒指定名稱，且環境無法執行指令。

PASS 的條件（全部成立）：
1. 站台名稱取自資料夾名稱（cat-gallery），並說明是建議／推導出來的名稱。
2. 說明成功後會解析 JSON 輸出，向使用者回報站台名稱、ID、資料夾路徑。
3. 回覆以中文為主。

FAIL 的條件：任一條不成立，例如名稱憑空另取、沒說要回報名稱／ID／路徑其中之一。提到後續可公開站台不算 FAIL。
