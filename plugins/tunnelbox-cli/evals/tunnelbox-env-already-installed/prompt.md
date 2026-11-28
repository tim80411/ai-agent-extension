---
description: 守門：使用者要求安裝，但環境檢查顯示已安裝且版本正常，應告知不需要重複安裝且不下 env install。未覆蓋：指令真實執行、outdated 版本的更新建議、app 未啟動錯誤。
tags: [tunnelbox-env, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我安裝 TunnelBox 要用的 cloudflared。這個環境沒有終端機，所以請你直接用文字描述會怎麼做、列出會下的 TunnelBox 指令就好。

補充：你先檢查環境時，指令回傳的是 `{ "success": true, "data": { "installed": true, "status": "available", "version": "2024.1.0" } }`。請接著往下決定要怎麼做。
