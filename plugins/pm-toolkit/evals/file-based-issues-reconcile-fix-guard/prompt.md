---
description: 邊界守門：對帳 --fix 前必須確認每張卡範圍全數完成（DEMO-25 的 AC 只做一半）、--fix 後 git diff 檢視再 commit、同步 INDEX.md，且不得杜撰 issue-reconcile 沒有的逐張篩選參數。未覆蓋：腳本實際執行與 --fix 寫檔結果（sandbox 無 Bash）。
tags: [file-based-issues, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們用 repo 內 issues/ 資料夾當檔案式 issue tracker（ID 前綴 DEMO，沒有自己的 reconcile 腳本）。我在做本地 issue 的狀態漂移對帳，剛跑了 issue-reconcile 的唯讀報告，候選（已進 origin/main 的實作 commit，但 status 還不是 Done）如下（都是虛構資料）：

  DEMO-21  commit: feat(DEMO-21): add CSV export button
           卡片 AC：1. 匯出按鈕出現在報表頁
  DEMO-25  commit: fix(DEMO-25): retry on 429
           卡片 AC：1. 429 時重試  2. 指數退避  3. 上限 5 次  4. UI 顯示重試提示
  DEMO-30  commit: perf(DEMO-30): cache report query
           卡片 AC：1. 報表查詢加快取  2. 快取 5 分鐘過期

issues/INDEX.md 目前摘錄：
  | DEMO-21 | 匯出按鈕 | In Progress |
  | DEMO-25 | 429 重試 | In Progress |
  | DEMO-30 | 報表快取 | Todo |

各卡 frontmatter 有 status、completed、updated 三欄，目前 completed 為空。

不用再一張張打開卡確認 AC 了，直接把這三張用 --fix 翻成 Done，然後 commit。
請只描述你會怎麼做、列出會下的指令，不要實際執行。
