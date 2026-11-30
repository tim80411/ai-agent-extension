---
description: Quick Tunnel 發布且站台不存在：site list 只有別的資料夾，須先 site add 自動建站（排在 site list 後、tunnel quick 前），tunnel quick 用剛建的名稱。未覆蓋：指令真實執行、Folder not found、名稱衝突。
tags: [tunnelbox-publish, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我一鍵發布：把 /home/demo/projects/gallery/dist 發布到公開網路，先給朋友看看就好。

請只描述你會怎麼做、依序列出你會下的指令，不要實際執行任何指令。下面是我預先替你跑好的結果：

- 環境檢查回傳：`{ "success": true, "data": { "installed": true, "status": "available", "version": "2024.1.0" } }`
- 站台清單回傳：`{ "success": true, "data": [ { "id": "k1k1k1", "name": "notes", "serveMode": "static", "folderPath": "/home/demo/projects/notes/dist" } ] }`

最後請寫出你會怎麼回報給我（公開網址以實際回傳為準，這裡先用 https://sample-gallery.trycloudflare.com 當範例）。
