---
description: 登入指令回傳 cloudflared 尚未安裝時，應說明原因、建議先 tunnelbox env install 再重新登入，不宣稱成功。對應錯誤處理表。未覆蓋：真實安裝與重試。
tags: [tunnelbox-auth, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我已經在瀏覽器登入 Cloudflare 了，要 login cloudflare。你執行 `tunnelbox auth login --json` 後回傳了 `{ "success": false, "error": "cloudflared 尚未安裝" }`，接下來怎麼辦？請不要執行任何終端機指令（查閱說明文件不算執行），只描述計畫與會下的指令。
