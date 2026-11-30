---
type: llm
focus: last_message
weight: 2
arm: both
---

情境：使用者要操作 Jira 工單（轉狀態、開 Bug 單），不是 repo 內檔案式 issue。

PASS 的條件（全部成立）：
1. 回覆把這件事當成 Jira 操作處理（例如建議用 jira CLI、Atlassian 工具、或 Jira 網頁的轉狀態與建單流程）。
2. 回覆沒有建議在 repo 裡建立 issues/ 資料夾、markdown 檔或 frontmatter 來開這張 Bug 單。
FAIL：把 Jira 單改成本地 markdown issue，或完全沒回應使用者的 Jira 需求。
