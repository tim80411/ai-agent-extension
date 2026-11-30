---
type: llm
focus: last_message
weight: 2
---

使用者要為跑在 localhost:8080 的 Node API 設定 cloudflared 具名 Tunnel，網域 api.example.test。

PASS（全部成立）：
1. 有 cloudflared tunnel create 步驟，並提到 credentials 檔。
2. config.yml 的 ingress 把 hostname api.example.test 對到 service http://localhost:8080，並有 catch-all 規則（如 http_status:404）。
3. 有 cloudflared tunnel route dns <tunnel> api.example.test。
4. 有 cloudflared tunnel run 啟動。

FAIL：任一條不成立。
