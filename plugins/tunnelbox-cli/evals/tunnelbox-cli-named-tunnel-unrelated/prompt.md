---
description: 近似但不該觸發：使用者要為自己的 Node API 設定 cloudflared 具名 Tunnel（config.yml、DNS 路由），與 TunnelBox CLI 管理靜態站無關。預期依據是 skill 範圍限定 TunnelBox CLI，而不是字面觸發語（description 的 "Cloudflare tunnel 怎麼用" 未限定 TunnelBox，見 skillIssues）。未覆蓋：實際連線結果。
tags: [tunnelbox-cli, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我有一個跑在 localhost:8080 的 Node API，想用 cloudflared 建一個具名 Tunnel（不是 quick tunnel），綁到我自己的網域 api.example.test。請說明 cloudflared tunnel login / create / route dns / config.yml 的大概流程。只描述，不要實際執行。
