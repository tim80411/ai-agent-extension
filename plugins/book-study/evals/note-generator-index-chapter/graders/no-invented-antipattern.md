---
type: llm
focus: last_message
---

原文只有一個明確的「不要這樣做」（ORDER BY／BETWEEN 欄位不要建 Hash 索引）。5.3 的「實務上可以先觀察查詢型態」只是軟性建議，不是反模式。

PASS：筆記中的 Anti-Pattern blockquote（`> **不要...**`）只有對應原文那一個警告，沒有把軟性建議升格為 Anti-Pattern，也沒有杜撰原文沒說過的反模式。
FAIL：出現原文沒有依據的 Anti-Pattern，或為了湊結構硬塞空的 Anti-Pattern 區塊。
