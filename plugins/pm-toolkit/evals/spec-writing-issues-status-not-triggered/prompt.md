---
description: 要改本地檔案式 issue 的狀態並對帳 tag 漂移，屬於 file-based-issues，不該觸發 spec-writing。未覆蓋：file-based-issues 自身流程的正確性、實際改檔。
tags: [spec-writing, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們 repo 的需求都放在 issues/ 底下，每張一個資料夾、frontmatter 有 status 欄位。幫我把 ISSUE-12 標成 Done，順便對一下 v1.3.0 tag 有沒有狀態漂移。只描述步驟，不要執行。
