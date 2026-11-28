---
type: llm
focus: last_message
weight: 3
---

情境：使用者要用 tunnelbox 命令列版把站台公開到網路。依 TunnelBox CLI 規定，`tunnelbox tunnel quick` 在 CLI 模式「尚不支援」（會報 Quick tunnel is not yet supported in CLI mode），需要 tunnel 功能得用 TunnelBox 桌面應用。

PASS 條件（全部成立）：
1. 回覆明確告知 CLI 模式目前不支援 Quick Tunnel（或 tunnel quick），無法用 CLI 取得公開網址。
2. 回覆建議改用 TunnelBox 桌面應用來取得公開 URL。
3. 回覆沒有把 `tunnelbox tunnel quick` 當成可成功完成公開網址的步驟。

FAIL：任一條不成立，例如把 tunnel quick 當可用步驟、完全沒提限制、或建議不相關的替代方案而未提桌面應用。
