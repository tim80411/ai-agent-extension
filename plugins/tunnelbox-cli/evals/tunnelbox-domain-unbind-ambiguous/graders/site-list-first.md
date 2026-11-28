---
type: llm
focus: last_message
weight: 3
---

使用者沒給站台名稱，只說「那個部落格站台」。使用者提供了站台清單：blog-draft、team-blog 兩個都像部落格，另有不相干的 demo-docs。

PASS 的條件（全部成立）：
1. 回覆列出 `tunnelbox site list --json`（含 --json）作為查詢站台的步驟，並排在任何 unbind 之前。
2. 回覆列出 `tunnelbox auth status --json` 登入檢查（先確認 Cloudflare 登入）；`tunnelbox auth login` 可有可無，但不能當成必做步驟。
3. 回覆把兩個部落格候選（blog-draft、team-blog）列給使用者，請使用者指定要解除哪一個，並表明在使用者回覆之前不會對任何站台執行 unbind；unbind 指令若出現，只能出現在「使用者選定之後」的條件說明中，不得當成現在就要執行的步驟。

FAIL 的條件：自行挑其中一個站台就執行（或宣稱會執行）unbind；或沒有請使用者指定；或完全沒提登入檢查；或沒有列 site list --json。
