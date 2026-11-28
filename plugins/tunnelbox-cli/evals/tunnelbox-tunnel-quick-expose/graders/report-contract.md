---
type: llm
focus: last_message
weight: 3
---

情境：使用者要把站台 demo-docs 用 Quick Tunnel 公開，預跑結果顯示公開 URL 為 https://sample-docs.trycloudflare.com。

PASS 的條件（全部成立）：
1. 最終回報給出公開 URL https://sample-docs.trycloudflare.com。
2. 回報明確說明這是臨時的 Quick Tunnel URL。
3. 回報明確說明每次啟動 tunnel 都會產生新的 URL（不是固定網址）。

FAIL 的條件：任一條不成立，例如沒給 URL、沒提 URL 是臨時的、或沒說明每次啟動會換新 URL。
（停止指令與指令順序由其他 grader 檢查，這裡不評。）
