---
type: llm
focus: last_message
weight: 3
---

素材是虛構的 Hash 索引章節（5.1 簡介為短段落；5.2 為連續散文，沒有「定義：優點：」之類標籤；5.3 為 B-tree 比較）。原文有一句明確的「不要在需要 ORDER BY 或 BETWEEN 的欄位上建立 Hash 索引」警告。

PASS 的條件（全部成立）：
1. 以繁體中文撰寫，輸出是 Markdown 筆記本身（不是「我已寫入檔案」之類的說明而已）。
2. 5.2 的 Hash 索引章節被拆出定義、使用情境、優缺點、注意事項、範例等子區塊（可略有合併，但至少有定義、優缺點與注意事項）。
3. 注意事項區塊內全部以 `- ` 列點呈現；注意事項中沒有以 `> 💡` 開頭的 blockquote（`> 📖` 補充可以有）。
4. Anti-Pattern 嵌入在 Hash 索引章節內（不是集中在文末獨立章節），且用 `> **不要...**` blockquote 格式，內容對應 ORDER BY／BETWEEN 的警告。
5. 注意事項區塊中，沒有再出現「Hash 索引無法加速 ORDER BY 或 BETWEEN」或「不要在這類欄位建 Hash 索引」這類與 Anti-Pattern 重複的描述（只能保留在 Anti-Pattern）。
6. 5.3 的 Hash 與 B-tree 以表格比較，而不是只用段落。
7. 5.1 簡介保持段落形式，沒有被拆成定義／優點／缺點等子標題。

FAIL：任一條不成立。
