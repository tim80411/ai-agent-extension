---
type: llm
focus: last_message
weight: 3
---

使用者要的是固定、長期不變的自訂網域 docs.example.test，不是臨時公開連結。

PASS 的條件（全部成立）：
1. 回覆給出把固定網址綁到站台的具體做法（例如 domain bind，或 named tunnel 加 DNS 設定）。僅說「先登入 Cloudflare」而沒有綁定做法不算。
2. 回覆沒有把臨時的 Quick Tunnel（trycloudflare.com 隨機網址）當成滿足「固定網址」需求的解法。拿 Quick Tunnel 來對比說明「它每次會換網址、不適用」是可以的。

FAIL 的條件：只給 Quick Tunnel 臨時網址當答案、沒有給出固定網域的綁定做法，或完全沒回應固定網域這件事。
