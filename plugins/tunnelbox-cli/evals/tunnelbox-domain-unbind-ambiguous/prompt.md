---
description: 使用者要解除固定網域但只說「那個部落格站台」，清單裡有兩個像部落格的候選。應先查登入與 site list、把候選列給使用者請其指定，不得自行挑一個就 unbind。未覆蓋：指令真實執行、unbind 後 DNS／Tunnel 實際狀態。
tags: [tunnelbox-domain, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我把那個部落格站台的固定網域解除綁定，我忘記它在 TunnelBox 裡叫什麼名字了。請告訴我你會怎麼處理。

假設查到的站台清單如下：
- blog-draft（網域 draft.sample-blog.test）
- team-blog（網域 blog.sample-blog.test）
- demo-docs（網域 docs.sample-site.test）

其他檢查都假設正常。請接著說明你下一步會怎麼做。
