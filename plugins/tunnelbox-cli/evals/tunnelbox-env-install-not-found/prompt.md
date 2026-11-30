---
description: 使用者想裝 cloudflared，環境檢查回報未安裝，應先 check 再 env install --json，並提醒 install 需要 TunnelBox app 運行。未覆蓋：指令真實執行、實際下載與網路失敗、app 未啟動時的真實錯誤訊息。
tags: [tunnelbox-env, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我的電腦好像還沒有 cloudflared，幫我檢查一下 TunnelBox 的環境，然後把 cloudflared 安裝起來。這個環境沒有終端機，所以請你直接用文字描述會怎麼做、列出會下的 TunnelBox 指令就好。

補充：你先檢查環境時，指令回傳的是 `{ "success": true, "data": { "installed": false, "status": "not_found" } }`。請接著往下說明你要怎麼安裝。
