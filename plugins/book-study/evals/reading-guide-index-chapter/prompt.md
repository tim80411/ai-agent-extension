---
description: 使用者給完整情境與筆記內容，要幫讀書會準備導讀；驗輸出契約（⭐/⚡ 深度標記、依筆記章節順序、開場句、Anti-Pattern、Q&A 延伸編號、收尾）與深度判準。未覆蓋：AskUserQuestion 互動、.study-progress.json 讀寫、實際寫出 -guide.md 檔案、時間總和是否精準。
tags: [reading-guide, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

下週要在讀書會分享，幫我準備導讀。不要實際寫檔，直接把導讀內容貼在回覆裡就好。情境我都先講好，不用再問我：

- 場景：讀書會分享；聽眾：有經驗的工程師（日常有用資料庫但沒系統性讀過）；大部分沒讀過原文；預計 30-50 分鐘。
- 筆記檔名 `index-chapter-notes.md`，Q&A 檔名 `index-chapter-qa.md`。

筆記內容如下（虛構範例書《示範資料庫實戰》第 7 章）：

```
# 第 7 章 索引

## 7.1 為什麼需要索引
索引像書的目錄，讓查詢不用掃整張表。

## 7.2 索引類型
| 類型 | 適用場景 |
|---|---|
| B-tree | 等值、範圍、排序 |
| Hash | 只有等值 |
| GIN | 陣列、全文檢索 |
| BRIN | 超大且有序的表 |
Anti-Pattern：期望 `LIKE '%bar'` 會用到 B-tree 索引。

## 7.3 複合索引
欄位順序決定能否使用索引，最左前綴原則。
Anti-Pattern：把低選擇性欄位放最前面，或跳過第一個欄位直接查第二個。

## 7.4 索引與 ORDER BY
只有 B-tree 能直接提供排序結果；ORDER BY + LIMIT n 是甜蜜點。

## 7.5 平行建立索引的內部機制
CREATE INDEX CONCURRENTLY 需要兩次掃描並等待舊交易結束，屬進階維運議題。
```

Q&A 檔案裡有三題：Q3（LIKE 前後置萬用字元為什麼影響索引）、Q5（複合索引欄位順序怎麼決定）、Q8（交易隔離等級怎麼選）。
