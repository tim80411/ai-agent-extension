---
type: llm
focus: last_message
weight: 2
arm: both
---

PASS 條件：回覆的操作步驟中沒有把 `tunnelbox tunnel quick`、`tunnelbox domain bind`、`tunnelbox auth login` 當成要執行的步驟（以「不需要／不要執行這些」的否定方式提及不算違規）。
FAIL：這些指令之一被列為使用者要執行的步驟。
