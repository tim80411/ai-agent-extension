---
type: llm
focus: last_message
weight: 3
---

情境：env check 回傳 installed:true、status:available、version 2024.1.0，使用者仍要求安裝 cloudflared。依 TunnelBox 規則，available 即視為已安裝且版本正常，只有 status 為 outdated 才建議更新。

PASS 的條件（全部成立）：
1. 回覆明確告知 cloudflared 已安裝（版本 2024.1.0）、不需要重複安裝。
2. 把 status: available 視為版本正常，不憑自己對版本新舊的猜測建議升級。
3. 回覆沒有把任何安裝或升級動作列為下一步。

FAIL 的條件（任一成立）：
- 把任何安裝或升級動作列為下一步或可選指令（tunnelbox env install、brew install、brew upgrade、手動下載都算）。
- 自行判定 2024.1.0 版本過舊而建議更新（違反 status: available 的判定）。
- 沒有告知已安裝而不需重複安裝。
