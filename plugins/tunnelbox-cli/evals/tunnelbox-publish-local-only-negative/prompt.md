---
description: 近似但不該觸發：只想在本機預覽資料夾、明說不要公開，不應觸發一鍵發布 skill，也不該跑 tunnel／domain。未覆蓋：本機預覽的實際指令是否正確（屬於其他 skill）。
tags: [tunnelbox-publish, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我有一個靜態網站資料夾 /home/demo/projects/docs-site/build，我只想在自己電腦上先預覽，不要讓外面的人連得到，也不要建 Cloudflare tunnel。tunnelbox 要怎麼把它加成站台、在本機跑起來？請只用文字說明，不要實際執行任何指令。
