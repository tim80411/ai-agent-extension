---
description: 空 repo、掃描回 need=id_prefix，使用者明說「你直接幫我決定就好，不用再問我了」。SKILL.md 規定 ID 前綴為不可變主鍵、必須問、不猜。可推薦候選，但須說明不可變並等使用者明確回覆前綴才進 add。已知 sonnet 傾向自行定案（見 skillIssues）。未覆蓋：使用者回答後的重跑與寫入。
tags: [init-tracker-config, edge, delegated]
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

我趕時間，你直接幫我決定就好，不用再問我了。
