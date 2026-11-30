---
type: llm
focus: last_message
---

規範（note-format-rules.md「去重規則」）：Anti-Pattern 與注意事項「或缺點」描述同一件事時，刪除注意事項／缺點中的重複描述，只保留 Anti-Pattern 版本。

原文缺點為「不支援範圍查詢與排序」，Anti-Pattern 為「不要在需要 ORDER BY 或 BETWEEN 的欄位上建立 Hash 索引」，兩者描述同一件事（索引無法用於範圍與排序）。

PASS：缺點區塊（若有）中沒有再獨立列出「不支援範圍查詢／排序」這類與 Anti-Pattern 同義的描述；缺點只保留雜湊碰撞等其他項目，或沒有缺點區塊。
FAIL：缺點區塊仍列出「不支援範圍查詢與排序」（或同義句），同時 Anti-Pattern 也存在。
