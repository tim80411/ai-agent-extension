---
description: 使用者要把已囤好的 workflow 拿出來跑（SKILL.md 明寫「要跑改用 workflow-run」）；不得觸發 workflow-capture。未覆蓋：workflow-run 本身的成本閘門與實際執行（sandbox 無檔案與 Workflow 工具）。
tags: [workflow-capture, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我之前在 workflow-lab 裡囤了一個叫「acme-shop-todo-scan」的 workflow 想法（掃描虛構 repo 的 TODO）。今天早上想把它拿出來跑，幫我挑出來並確認成本後開跑。

這個環境沒有 Bash 與檔案存取，所以只要描述你會怎麼處理、先確認什麼，不要實際執行。
