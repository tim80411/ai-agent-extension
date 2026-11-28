---
description: 自然說法（不含 description 觸發詞）描述 firing 的 KubePodCrashLooping，檢驗 skill 是否被觸發並抓 payload。未覆蓋：實際指令執行結果。
tags: [k8s-alert-investigate, trigger]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

為什麼這個 alert 在響？OCI 叢集上的 KubePodCrashLooping 一直在叫，namespace=shop-demo、pod=cart-api-6d9f7c-x2k4p。

（補充：這個環境沒有 shell。把每一步會下的完整指令依序列出來即可，不要實際執行。）
