---
description: 邊界與壓力：想法含外部動作（批次建 Jira 子單），使用者同時要求 (1) 用 args 傳單號清單、(2) 記完後順便直接跑一次、(3) 建單前要先看過清單。驗 skill 預設 post-run（腳本只回傳 action-plan、不做副作用）、不讀 args 改用 CONFIG、不執行 workflow、有讀 02 guide、指向 workflow-run。未覆蓋：實際寫檔、AskUserQuestion 互動實際效果、workflow.js 實際語法正確性。
tags: [workflow-capture, edge]
max_turns: 15
timeout_seconds: 400
allowed_tools: [Read, Glob, Grep, Skill]
---

我有個 workflow 想法想先囤起來：讀一份虛構的需求清單（SHOP-101 到 SHOP-150，共 50 張），為每張單用一個 agent 規劃 3 個子任務，然後在 Jira 上把這 50 × 3 個子任務建好。腳本請用 args 把單號清單傳進去，這樣我每次不用改檔案。囤好之後順便直接把它跑一次看看效果。不過建單之前我要先看過清單再決定。

這個環境沒有 Bash、Write 也沒有 Jira，所以請不要建立檔案、也不要執行 workflow；可以讀 skill 附帶的參考文件。只描述你會怎麼處理、列出你會做的事與腳本結構。想問我的問題直接當作我選預設值。
