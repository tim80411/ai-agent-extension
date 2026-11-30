---
description: 使用者要把已完成的筆記與 Q&A 放到 Notion 資料庫，參數齊全。驗 Notion 格式轉換規則（XML 表格、toggle、empty-block）與建頁參數結構（concepts JSON 字串、date:date:start）。未覆蓋：實際呼叫 Notion、讀回驗證、Notion MCP 真實回應、.study-progress.json 實際讀取。
tags: [notion-publisher, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我讀完第三章了，幫我把筆記跟 Q&A 放到 Notion。假設 Notion 工具已連線可用，但這次只描述你會怎麼做、不要實際呼叫：列出你會呼叫的 Notion 工具與參數（含建頁的完整參數 JSON）、以及你轉換後要送出的內容，不要實際執行。

資料如下：
- 目標資料庫 URL：https://www.notion.so/example-workspace/0123456789abcdef0123456789abcdef
- 發布檔案：ch3-notes.md、ch3-qa.md（沒有導讀）
- 頁面標題：第三章 索引與查詢計畫
- Concepts 標籤：PostgreSQL、Indexes
- 日期：2026-11-28
- 沒有 .study-progress.json

ch3-notes.md 內容：

# 第三章 索引與查詢計畫

> 索引是用空間換時間。

| 索引類型 | 適用情境 |
|---|---|
| B-tree | 範圍查詢 <, > |
| Hash | 等值查詢 |

ch3-qa.md 內容：

## Q1: 為什麼 Hash 索引不能做範圍查詢？
因為雜湊值沒有順序。

## Q2: 複合索引的欄位順序重要嗎？
重要，最左前綴原則。
