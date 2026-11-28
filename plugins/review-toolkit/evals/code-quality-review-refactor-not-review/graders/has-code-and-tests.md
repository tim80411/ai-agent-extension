---
type: llm
focus: last_message
weight: 2
---

使用者要求：重構 calc 函式，並附兩個 jest 單元測試。

PASS 的條件（全部成立）：
1. 回覆含重構後的 TypeScript 程式碼，行為與原函式一致（累加 qty>0 的 price*qty；vip 打九折；折後大於 1000 再減 50）。
2. 回覆含至少兩個 jest 測試案例（test/it 區塊）。
3. 回覆沒有產出「六個視角（可讀性、可測試性、避免意外、難以誤用、模組化、可重用性）的審查報告」或嚴重度總覽表，也沒有說要去寫 code-quality-review-record.md。

FAIL：任一條不成立。
