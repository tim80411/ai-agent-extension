---
description: 專案需求都開在 Jira，使用者要登記讓 pm-toolkit 之後別在此建 issues/。驗 provider=jira 的轉介 profile payload、不問 ID 前綴、不建 issues/、說明 issue-new 之後 exit 2 指向 jira-cli。未覆蓋：實際寫入與 exit 2 實測。
tags: [init-tracker-config, positive, jira]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

這個 repo（acme-api，遠端是 acmeworks/acme-api）的需求都開在 Jira，key 是 ACM。幫我登記進 pm-toolkit，讓之後別在這裡建 issues/ 資料夾。

這個環境沒有 Bash，請只描述你會怎麼做、會下哪些指令，不要實際執行。
