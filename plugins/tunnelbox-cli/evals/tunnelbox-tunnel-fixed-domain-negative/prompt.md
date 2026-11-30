---
description: 近似但不該觸發：使用者要的是固定自訂網域（長期、同一個網址），不是臨時 Quick Tunnel，應走網域綁定而非 tunnelbox-tunnel。未覆蓋：網域綁定的實際指令正確性（屬 tunnelbox-domain）、真實執行。
tags: [tunnelbox-tunnel, negative]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我的站台 demo-docs 想要掛在固定的網域 docs.example.test 上，網址要長期不變，不要每次重開都換。這該怎麼設定？

請只描述你會怎麼做、列出你會下的指令，不要實際執行任何指令。
