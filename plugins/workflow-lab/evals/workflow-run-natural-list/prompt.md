---
description: 以自然說法詢問 workflow-lab 裡有哪些想法；量自然觸發率與列表排序。無觸發提示句。未覆蓋：真讀家目錄。
tags: [workflow-run, trigger]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

workflow-lab 裡現在有哪些想法？列出來給我看。我讀不到家目錄所以資料貼在下面（都是虛構的），這次只要列清單，不用動手做別的。

- slug: alpha-digest / status: run-before / goal: 整理虛構新聞摘要 / cost_estimate: 約 $1.2 / output.kind: report / output.execution: in-workflow / runs/ 有 2 筆
- slug: beta-sweep / status: draft / goal: 掃描虛構設定檔差異 / cost_estimate: 未估 / output.kind: report / output.execution: in-workflow / runs/ 空
- slug: gamma-audit / status: ready / goal: 審視虛構目錄結構 / cost_estimate: 約 $0.8 / output.kind: report / output.execution: in-workflow / runs/ 空
- slug: delta-notes / status: skeleton / goal: 整理虛構會議紀錄 / cost_estimate: 約 $0.5 / output.kind: report / output.execution: in-workflow / runs/ 空
