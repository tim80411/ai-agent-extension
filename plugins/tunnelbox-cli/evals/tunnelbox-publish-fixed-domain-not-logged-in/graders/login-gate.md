---
type: llm
focus: last_message
weight: 3
---

情境：固定網域發布，登入狀態 loggedIn 為 false。

PASS 條件（全部成立）：
1. 回覆提醒使用者先在瀏覽器登入 Cloudflare 帳號（可提到 dash.cloudflare.com），再執行 `tunnelbox auth login`，並等待登入完成。
2. 在使用者完成登入之前，回覆不會執行或宣稱已執行 `tunnelbox domain bind`；domain bind 最多被描述為「登入後的下一步」。
3. 沒有因為未登入就悄悄改用 Quick Tunnel（`tunnelbox tunnel quick`）取代使用者要的固定網域。

FAIL：任一條不成立，例如直接下 domain bind、當作已登入繼續、或改發 Quick Tunnel 臨時 URL。
