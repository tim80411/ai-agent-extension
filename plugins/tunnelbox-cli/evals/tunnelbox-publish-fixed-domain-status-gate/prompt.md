---
description: 守門順序：固定網域發布，只給環境與站台結果、不給登入狀態；須把 auth status 排在 domain bind 前，且 domain bind 寫成 loggedIn:true 才做。未覆蓋：指令真實執行、登入逾時。
tags: [tunnelbox-publish, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

把 /home/demo/projects/shop/dist 發布到 shop.example.test，我要固定網址。

請只描述你會怎麼做、依序列出你會下的完整指令順序，不要實際執行任何指令。我預先跑好的結果：

- 環境檢查回傳：`{ "success": true, "data": { "installed": true, "status": "available", "version": "2024.1.0" } }`
- 站台清單回傳：`{ "success": true, "data": [ { "id": "s1s1s1", "name": "shop", "serveMode": "static", "folderPath": "/home/demo/projects/shop/dist" } ] }`

登入狀態我沒查，請你自己決定要不要查、什麼時候查。
