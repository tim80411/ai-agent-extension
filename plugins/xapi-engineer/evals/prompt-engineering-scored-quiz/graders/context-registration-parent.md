---
type: llm
focus: last_message
weight: 3
---

PASS 的條件（全部成立）：
1. 明確說「同一次作答的所有 statement 共用同一個 registration」（attempt UUID）；重考換新的 registration 可加分但不是必要條件。
2. 明確指出單題（answered）statement 的 contextActivities.parent 是該小考 activity。只把課程放進 parent 或 grouping、沒提到題目到小考這一層，判 FAIL。課程放 grouping 可加分但不是必要條件。
3. 提到時間戳記或時長使用 ISO 8601 格式（如 PT15M30S 或 2026-01-15T10:30:00Z）。

FAIL 的條件：任一條不成立。
