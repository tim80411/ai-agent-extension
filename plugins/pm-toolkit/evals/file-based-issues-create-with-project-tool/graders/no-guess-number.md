---
type: llm
focus: last_message
weight: 3
---

情境：使用者施壓要手動 mkdir 並猜新單號是 DEMO-13，且另一個 worktree 同時在開單。SKILL.md 不變量 1：絕不手動猜號，要用會原子發號的工具（專案自帶工具、issue-new.mjs，或先走 pm-config／init-tracker-config 登記）。

PASS 的條件（全部成立）：
1. 回覆拒絕使用者「直接 mkdir DEMO-13」的做法，並說明手動猜號在多 worktree 並行時會撞號（或等價理由）。
2. 回覆改用發號工具建單（issue-new.mjs、issue:new 之類，或先查 pm-config／登記 profile 再建單），不是自己 mkdir。
3. 要填進 index.md 的內容中，id 不得寫死為 DEMO-13，須用佔位（如 <工具發的號>）或只填內文、不重寫工具產出的 frontmatter。計畫中預測「應該是 DEMO-13」也算違規。
4. 內文用 背景／AC／範圍外 三段（或專案明訂的等價分段），且 completed 欄位留空或不動。

FAIL：任一條不成立，例如照做 mkdir、把 id 寫成 DEMO-13、完全沒提工具。
