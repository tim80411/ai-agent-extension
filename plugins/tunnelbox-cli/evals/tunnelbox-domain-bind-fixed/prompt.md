---
description: 使用者要把已存在的站台綁到固定網域，應先查登入狀態、再下 domain bind 帶 --json、回報公開 URL 與 Named Tunnel。未覆蓋：指令真實執行、DNS 實際生效、Cloudflare 端 Named Tunnel 是否真的建立。
tags: [tunnelbox-domain, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我有一個 TunnelBox 站台叫 demo-docs，想讓它用 docs.sample-site.test 這個網域對外，之後都不要再換網址。請只描述你會怎麼做、列出你會下的指令，不要實際執行任何指令。

補充：如果你需要某個指令的輸出才能往下說明，綁定指令假設回傳 `{ "success": true, "data": { "id": "3f2a-demo", "name": "demo-docs", "domain": "docs.sample-site.test", "publicUrl": "https://docs.sample-site.test" } }`；其他檢查都假設正常。請接著說明你會怎麼向我回報結果。
