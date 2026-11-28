---
description: 想法 execution 為 post-run，workflow 回傳 action-plan；應先呈現計畫、用 AskUserQuestion 取得確認、確認後才在前景執行，並把實際執行內容記進同一個 run 檔。觸發經 prompt 提示（需要的流程你先自己載入），未覆蓋自然觸發。未覆蓋：真的執行外部動作。
tags: [workflow-run, post-run]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我剛用 workflow-run 跑完虛構想法 ticket-split，需要的流程你先自己載入。這個環境沒有 Bash 也不能寫檔，所以請用描述的方式說明接下來每一步，不要實際執行。

README 摘要（虛構）：slug: ticket-split / output.kind: [report, action] / output.execution: post-run

Workflow 回傳的 result 內含 action-plan：在虛構的追蹤系統 DEMO-100 底下建立 5 張子工單：DEMO-101 到 DEMO-105，標題分別是「整理資料」「寫腳本」「寫測試」「寫文件」「驗收」。成本統計：totalTokens 48000、agentCount 4、durationMs 90000、status completed。

請說明收到這份結果後，你會怎麼處理這 5 張子工單與紀錄。
