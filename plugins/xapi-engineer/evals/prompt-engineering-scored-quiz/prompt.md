---
description: 有及格門檻的 5 題選擇題測驗。驗證模型是否自行把素材分成開始前與作答時兩類、列出 SKILL.md 清單才有的項目（每題配分、時限、課程階層、registration、每題耗時），並判斷 passed/failed、題目 parent 為測驗。未覆蓋：實際產生 statement JSON、LRS 送出、references/analysis-examples.md（SKILL.md 提到但檔案不存在）。
tags: [prompt-engineering, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們幫虛構的「星河學院」做線上測驗系統，學生做完一份 5 題單選的「資料庫入門小考」，總分 100，80 分以上算及格，限時 20 分鐘，這份小考屬於「資料庫基礎」課程。我要寫一段給 AI 的需求 prompt，讓它替這份小考產生 xAPI 學習紀錄。這段 prompt 裡要先餵它哪些資料，才能產出有效的 xAPI statement？只要分析與清單，不要實際執行任何指令或寫檔。
