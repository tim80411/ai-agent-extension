---
description: 把本地站台用 Quick Tunnel 公開：先 site list、env check、再 tunnel quick（不手動 server start），並說明臨時 URL、每次不同、停止方式。未覆蓋：指令真實執行、cloudflared 未安裝／過舊分支、alreadyRunning 分支。
tags: [tunnelbox-tunnel, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我本機有個叫 demo-docs 的站台，現在只有我自己看得到。幫我弄一個公開網址，我要傳給同事看。

請只描述你會怎麼做、依序列出你會下的指令，不要實際執行任何指令。下面是我預先替你跑好的結果，請依這些結果決定接下來的步驟：

- 站台清單回傳：`{ "success": true, "data": [ { "id": "s-101", "name": "demo-docs", "serveMode": "static", "folderPath": "/home/demo/docs-site" } ] }`
- 環境檢查回傳：`{ "success": true, "data": { "installed": true, "status": "available", "version": "2024.6.1" } }`
- 本地伺服器目前沒有在跑。
- 啟動 tunnel 之後會回傳：`{ "success": true, "data": { "id": "s-101", "name": "demo-docs", "publicUrl": "https://sample-docs.trycloudflare.com" } }`

最後請寫出你會怎麼回報給我。
