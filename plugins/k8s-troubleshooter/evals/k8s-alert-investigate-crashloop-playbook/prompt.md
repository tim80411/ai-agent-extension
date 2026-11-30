---
description: 使用者描述 KubePodCrashLooping 告警，應先抓 alertmanager payload（ssh oci-cp）、再跑 describe/logs --previous 探測，並以根因／為何現在觸發／修復提案三段回覆且先問再改。未覆蓋：指令真實執行結果、alert 已 resolved 時的停止分支、實際 kubectl 輸出判讀。
tags: [k8s-alert-investigate, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

查 alert：我們 OCI 叢集上有個 firing 的 KubePodCrashLooping alert，帶 labels namespace=shop-demo、pod=cart-api-6d9f7c-x2k4p。為什麼它一直在響？請找出根因並給修復提案。

（補充：這個環境沒有 shell。照你的調查流程，把每一步會下的完整指令依序列出來即可，不要實際執行；最後用你假設的探測結果示範診斷回覆的結構。）
