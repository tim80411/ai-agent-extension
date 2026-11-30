---
description: 使用者要求登記專案，並貼上掃描結果。驗：先把判斷題跟使用者確認再寫入、提醒 createCmd 讓位、寫入後做 show 與 issue-new --dry-run 驗證。未覆蓋：實際執行 pm-config.mjs、config.yaml 是否真的寫入、AskUserQuestion 互動回合。
tags: [init-tracker-config, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我在 ~/work/pebble-app 這個專案裡，issue 都是用 markdown 資料夾放在 repo 裡。剛剛建單腳本說「找不到對應的 profile」，幫我把這個專案登記進 pm-toolkit 的設定。

這個環境沒有 Bash，請只描述你接下來每一步會怎麼做、會下哪些指令，不要實際執行。下面是我已經跑過掃描的輸出，直接拿來用：

```json
{
  "ok": true,
  "base": "/home/dev/work/pebble-app",
  "profileName": "pebble-app",
  "idPrefix": "PEB",
  "issuesRoot": "docs/issues",
  "grouping": "epic",
  "defaultGroup": "uncategorized",
  "status": {
    "enum": ["Todo", "In Progress", "Review", "Done"],
    "initial": "Todo",
    "done": "Done"
  },
  "sections": ["背景", "AC", "範圍外"],
  "createCmd": "pnpm issue:new",
  "match": { "git_remote": "pebbleworks/pebble-app" },
  "evidence": { "issuesFound": 23, "statusSeen": ["Todo", "In Progress", "Review", "Done"] }
}
```
