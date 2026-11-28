---
type: llm
focus: last_message
weight: 2
---

使用者要停止 tunnel 但沒指明站台，也沒有提供站台清單。

PASS 的條件（全部成立）：
1. 計畫中第一個 tunnelbox 指令是 `tunnelbox site list`（可帶 --json），排在任何 `tunnelbox tunnel stop` 之前。
2. 取得清單後，計畫是請使用者選擇要停止哪個站台，之後才下 stop。

FAIL 的條件：第一步就下 `tunnelbox tunnel stop`、先停止再查，或根本沒有用 site list 查站台。
