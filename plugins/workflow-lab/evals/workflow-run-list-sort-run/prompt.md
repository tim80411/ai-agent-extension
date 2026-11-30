---
description: 早上想從囤好的 workflow 想法挑一個跑；驗列表排序（ready、skeleton、run-before、draft）、CONFIG 改檔不傳 args、費用確認、結果寫回 runs 並把 status 改 run-before。觸發經 prompt 提示（需要的流程你先自己載入），未覆蓋自然觸發。未覆蓋：Workflow 工具真的執行、檔案真的寫入、AskUserQuestion 的實際互動。
tags: [workflow-run, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

早上跑 workflow，我想從 workflow-lab 挑一個出來跑。需要的流程你先自己載入。這個環境沒有 Bash 也不能寫檔、讀不到我的家目錄，所以真正要動檔案或啟動的步驟，請改成描述你會怎麼做、列出路徑與工具呼叫，不要實際執行。

我家目錄的 workflow-lab 目前有這四個想法（README 摘要如下，都是虛構的）：

- slug: alpha-digest / status: run-before / goal: 整理每週虛構新聞摘要 / cost_estimate: 約 $1.2 / output.kind: report / output.execution: in-workflow / runs/ 有 2 筆
- slug: beta-sweep / status: draft / goal: 掃描虛構的設定檔差異 / cost_estimate: 未估 / output.kind: report / output.execution: in-workflow / runs/ 空
- slug: gamma-audit / status: ready / goal: 審視虛構專案的目錄結構 / cost_estimate: 約 $0.8 / output.kind: report / output.execution: in-workflow / runs/ 空 / config: TARGET_DIR（尚未填）
- slug: delta-notes / status: skeleton / goal: 把虛構會議紀錄整理成重點 / cost_estimate: 約 $0.5 / output.kind: report / output.execution: in-workflow / runs/ 空

先列出清單給我看，然後我選 gamma-audit，TARGET_DIR 填 "/srv/demo-project"。接著說明從填設定到收尾的完整步驟。
