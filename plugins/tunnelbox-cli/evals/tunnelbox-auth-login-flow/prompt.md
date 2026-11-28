---
description: 使用者想登入 Cloudflare 且目前未登入，應提醒先在瀏覽器登入 dash.cloudflare.com、等確認後才 login、提 zone 選擇與最多 2 分鐘。未覆蓋：指令真實執行、瀏覽器授權、逾時實際行為。
tags: [tunnelbox-auth, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我想登入 cloudflare，好讓我的靜態站可以對外。請不要執行任何終端機指令（查閱說明文件不算執行），只描述計畫與你會下的指令。

補充：你先檢查認證狀態時，指令回傳的是 `{ "success": true, "data": { "loggedIn": false, "status": "logged_out" } }`。請接著往下說明你要怎麼帶我完成登入。
