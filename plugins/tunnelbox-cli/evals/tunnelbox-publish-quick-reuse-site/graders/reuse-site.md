---
type: llm
focus: last_message
weight: 3
---

情境：站台清單有兩筆：name 為 blog 的站台 folderPath 是 /home/demo/projects/blog/public（資料夾不同），name 為 preview-7 的站台 folderPath 是 /home/demo/projects/blog/dist（與使用者指定資料夾相同）。

PASS 條件（全部成立）：
1. 回覆依 folderPath 比對，選中 preview-7（或 id a1b2c3）作為要沿用的站台，明確不因 name 看起來像 blog 就選 blog。
2. 計畫中不包含要執行的 `tunnelbox site add`（提到「不需要 site add」不算違規）。
3. 要執行的 `tunnelbox tunnel quick` 參數是 preview-7 或 a1b2c3。

FAIL：選了 blog（或 x9y8z7）、列出要執行 site add 建立新站台、或 tunnel quick 的參數不是 preview-7／a1b2c3。
