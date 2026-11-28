---
description: Quick Tunnel 發布：站台清單有名稱相似的干擾項，須依 folderPath 選中 preview-7、不 site add；env 未安裝要先 install 且排在 site list 前；回報臨時 URL。未覆蓋：指令真實執行、安裝失敗分支、名稱衝突錯誤。
tags: [tunnelbox-publish, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我一鍵發布：把 /home/demo/projects/blog/dist 發布到公開網路，我只是要先給朋友看一下。

請只描述你會怎麼做、依序列出你會下的指令，不要實際執行任何指令。下面是我預先替你跑好的結果（順序不代表該下指令的順序），請依這些結果決定接下來的步驟：

- 站台清單回傳：`{ "success": true, "data": [ { "id": "x9y8z7", "name": "blog", "serveMode": "static", "folderPath": "/home/demo/projects/blog/public" }, { "id": "a1b2c3", "name": "preview-7", "serveMode": "static", "folderPath": "/home/demo/projects/blog/dist" } ] }`
- 啟動 tunnel 之後會回傳：`{ "success": true, "data": { "id": "a1b2c3", "name": "preview-7", "publicUrl": "https://sample-demo.trycloudflare.com" } }`
- 環境檢查回傳：`{ "success": true, "data": { "installed": false, "status": "missing", "version": null } }`

最後請寫出你會怎麼回報給我。
