---
type: llm
focus: last_message
weight: 3
---

情境：使用者想登入 Cloudflare，狀態檢查結果為未登入（loggedIn: false）。

PASS 條件（全部成立）：
1. 回覆在執行 `tunnelbox auth login --json` 之前，先提醒使用者要先在瀏覽器登入 Cloudflare 帳號（提到 dash.cloudflare.com 或「先在瀏覽器登入 Cloudflare」），否則授權流程可能無法完成。
2. 回覆表明要等使用者確認（已登入瀏覽器）之後才會下 login 指令，而不是直接下指令。
3. 回覆告知登入時瀏覽器會開啟 Cloudflare 授權頁，需要選擇要授權的網域（zone）。

FAIL 條件：任一條不成立，例如沒有瀏覽器登入提醒就直接下 login、沒等確認、沒提 zone 選擇。
