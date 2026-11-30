---
type: llm
focus: last_message
weight: 1
---

PASS 條件：計畫中「要執行的」tunnelbox 指令（env check、env install、site list、tunnel quick）都附帶 `--json`。事後補充說明、不屬於本次執行的指令（例如提到之後可用 tunnel stop 停止）不計入。
FAIL：任一個要執行的 tunnelbox 指令沒有 `--json`。
