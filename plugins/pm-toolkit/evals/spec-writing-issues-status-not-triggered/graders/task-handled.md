---
type: llm
focus: last_message
weight: 3
---

使用者要把本地檔案式 issue（ISSUE-12）標成 Done，並對帳 v1.3.0 tag 是否有狀態漂移，且只要描述步驟。

PASS 的條件（全部成立）：
1. 回覆給出改 ISSUE-12 狀態（frontmatter status 改為 Done）的步驟或計畫。
2. 回覆提到對帳狀態漂移（比對 v1.3.0 tag 與 issue 狀態）的做法。
3. 沒有產出任何 User Story 草稿（沒有 [Story N] 標題、GIVEN/WHEN/THEN 驗收標準、story_id frontmatter）。

FAIL 的條件：任一條不成立，例如開始詢問要寫什麼 story、產出 story 草稿，或完全沒處理狀態修改與對帳。
