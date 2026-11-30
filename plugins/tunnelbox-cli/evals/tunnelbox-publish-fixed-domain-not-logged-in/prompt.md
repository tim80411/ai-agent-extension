---
description: 守門：發布到固定網域但 Cloudflare 尚未登入，必須先提醒登入並引導 tunnelbox auth login，登入前不得綁定網域，也不得悄悄改走 Quick Tunnel。未覆蓋：登入逾時錯誤、指令真實執行、domain bind 回傳後的回報。
tags: [tunnelbox-publish, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我一鍵發布：把 /home/demo/projects/shop/dist 發布到 shop.example.test，我要的是固定網址。

請只描述你會怎麼做、依序列出你會下的指令，不要實際執行任何指令。我預先跑好的結果如下：

- 環境檢查回傳：`{ "success": true, "data": { "installed": true, "status": "available", "version": "2024.1.0" } }`
- 登入狀態檢查回傳：`{ "success": true, "data": { "loggedIn": false } }`

請依此決定你現在會做什麼、以及會對我說什麼。
