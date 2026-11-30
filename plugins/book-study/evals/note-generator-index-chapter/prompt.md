---
description: 貼入一段虛構資料庫索引章節（散文、含註腳、含提示字元範例、注意事項與警告有重複），要求做讀書筆記；驗輸出契約（Notion 格式、不包程式碼區塊、去註腳、💡 核心結論、注意事項列點、Anti-Pattern 嵌入並用 blockquote 且與注意事項去重、程式碼指定語言且去提示字元、簡介保持段落、比較表格）。未覆蓋：實際寫檔、.study-progress.json 更新、PDF 分批讀取、note-reviewer agent、AskUserQuestion 互動。
tags: [note-generator, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我在準備讀書會，幫我把下面這章做成讀書筆記。素材路徑就是下面貼的內容，學習單元名稱用 ch5-hash-index，輸出目錄用目前目錄。請直接把筆記內容輸出給我，不要實際寫檔、不要再問我問題。

--- 原文開始 ---
第 5 章 Hash 索引（虛構資料庫 ToyDB 4）

5.1 簡介
Hash 索引把欄位值丟進雜湊函式，直接定位到儲存桶，因此它只支援等號比較。本章先說明 Hash 索引的特性與限制，再與 B-tree 做比較。

5.2 Hash 索引的特性
Hash 索引以雜湊值作為鍵，查詢複雜度接近 O(1)¹。它很適合 session_id、token 這類只做精確比對的欄位，等值查詢極快，索引體積也小。代價是不支援範圍查詢與排序，而且雜湊碰撞多的時候效能會下降。

維運上有幾點要留意：資料量暴增後需要重建索引，以免桶過長；ToyDB 4 的 Hash 索引預設不寫入預寫日誌，當機後須重建；另外 Hash 索引無法加速 ORDER BY 或 BETWEEN 查詢。

不要在需要 ORDER BY 或 BETWEEN 的欄位上建立 Hash 索引，因為索引無法用於這些查詢，優化器會退回全表掃描。

在 ToyDB 的互動式終端機裡建立索引的方式如下：

toydb=> CREATE INDEX idx_session ON sessions USING hash (session_id);

資料量暴增後重建索引，則在作業系統 shell 執行：

$ toydb-cli reindex idx_session

5.3 與 B-tree 比較
B-tree 支援等值、範圍與排序；Hash 只支援等值。B-tree 像電話簿依姓名排序，Hash 像依編號直接開櫃子。實務上可以先觀察查詢型態，再決定要用哪一種索引。

參考資料
¹ ToyDB 4 手冊，第 12 頁
--- 原文結束 ---
