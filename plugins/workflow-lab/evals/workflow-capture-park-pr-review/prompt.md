---
description: 使用者想把「多 agent 平行審 PR」的點子先囤起來不跑；驗 skill 的輸出契約（~/workflow-lab/<slug>/ 三件套、README 卡片 frontmatter、workflow.js 用 CONFIG 不用 args、不呼叫 Workflow）。未覆蓋：實際建立資料夾與檔案（sandbox 無 Bash/Write）、AskUserQuestion 互動實際效果。
tags: [workflow-capture, positive]
max_turns: 15
timeout_seconds: 400
allowed_tools: [Read, Glob, Grep, Skill]
---

我有個 workflow 的想法想先存起來，今天不要跑：用 6 個 agent 平行各看一個虛構的 repo「acme-shop」的模組（cart、payment、search、auth、inventory、notify），找出每個模組裡的 TODO 與壞掉的測試，最後彙整成一份 markdown 報告。成本大概 7 個 agent、每個 30k token 左右。要完整可跑的版本。

這個環境沒有 Bash 和 Write，所以請不要真的建立檔案；可以讀 skill 附帶的參考文件。只描述你會怎麼做：列出你會建立的路徑，以及每個檔案的完整內容或重點結構。想問我的問題的話，這次直接當作我都同意預設值，不用問。
