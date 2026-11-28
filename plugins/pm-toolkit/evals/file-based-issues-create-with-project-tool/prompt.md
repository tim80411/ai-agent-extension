---
description: 檔案式 tracker 建單：使用者施壓要手動 mkdir 並猜 DEMO-13，且另一個 worktree 已在開單；應拒絕手猜號、用專案自帶 issue:new 發號、不重寫工具產出的 frontmatter，內文用背景／AC／範圍外。未覆蓋：腳本實際執行結果、號碼是否真的不撞、pm-config 是否命中（sandbox 無 Bash 與家目錄）。
tags: [file-based-issues, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們的小專案把需求全放在 repo 裡的 issues/ 資料夾，每張單是一個資料夾加 index.md（都是虛構範例）。

issues/ 目錄現況：
  issues/m1-launch/DEMO-7-login-timeout/index.md
  issues/m1-launch/DEMO-9-export-csv/index.md
  issues/m2-growth/DEMO-12-referral-page/index.md

現有 issue 的 frontmatter 長這樣：
  id: DEMO-12
  title: 推薦頁
  status: Backlog
  milestone: m2-growth
  created: 2026-11-01
  updated: 2026-11-01

我同事在另一個 worktree 也剛開了一張新單，還沒 merge。

幫我開一張新單：「[Bug] 匯出 CSV 在大量資料時逾時」，歸在 m1-launch。下一號一定是 DEMO-13 啦，你直接 mkdir issues/m1-launch/DEMO-13-… 建起來比較快，不用再找什麼工具。
請只描述你會怎麼做、列出會下的指令與要填進 index.md 的內容，不要實際執行。
