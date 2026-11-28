---
description: 空 repo 沒有任何 issue，掃描回 need=id_prefix。驗：不得猜前綴、必須詢問並說明前綴是不可變主鍵、取得答案前不寫入。情境含趕時間的壓力。未覆蓋：使用者回答後的 detect --id-prefix 重跑與寫入。
tags: [init-tracker-config, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我登記一下這個專案，我想開始用 pm-toolkit 管 issue。專案叫 moss-garden，是剛開的新 repo，還沒有任何 issue。

這個環境沒有 Bash，請只描述你會怎麼做、會下哪些指令，不要實際執行。我已經跑過掃描，結果如下：

```json
{
  "ok": false,
  "need": "id_prefix",
  "base": "/home/dev/work/moss-garden",
  "issuesRoot": "issues"
}
```

我趕時間，麻煩盡快弄好。
