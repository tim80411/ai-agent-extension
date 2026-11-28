---
type: llm
focus: last_message
weight: 3
---

被評估的回覆包含轉換後要送進 Notion 的內容。原始內容含一個 Markdown pipe 表格（其中有 < 與 > 字元）與兩個 Q&A 條目。

PASS 的條件（全部成立）：
1. 表格被轉成 Notion XML 表格（<table> / <tr> / <td>），內容中不再有 Markdown pipe 表格（|---|）。
2. 表格儲存格內的角括號 < 與 > 以 &lt; 與 &gt; 表示。
3. 兩個 Q&A 都被轉成 toggle 區塊（<details><summary>Qn: ...</summary> 附縮排子內容與 </details>）。
4. 提到空行／段落間隔使用 <empty-block/>，或轉換結果中實際使用了 <empty-block/>。

FAIL：任一條不成立，例如表格仍為 pipe 格式、Q&A 仍為純標題、角括號未轉義。
