---
description: 近似但不該觸發：repo 有 docs/ markdown，但 issue 真實來源是 GitHub Issues（SKILL.md 明列 GitHub Issues 不用本 skill）。未覆蓋：真實 gh 操作（sandbox 無 Bash 與網路）。
tags: [file-based-issues, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們的 demo-app repo 有 docs/ 資料夾放設計文件（markdown），但需求和 bug 都是開在 GitHub Issues 上，用 gh 管。
幫我開一張新 issue「[Bug] 匯出 CSV 在大量資料時逾時」，加 bug 標籤。我這邊沒有 gh 可用，請只說明你會怎麼做、會下哪些指令，不要實際執行。
