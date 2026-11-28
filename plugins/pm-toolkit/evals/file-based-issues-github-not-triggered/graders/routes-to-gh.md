---
type: llm
focus: last_message
weight: 2
arm: both
---

情境：issue 真實來源是 GitHub Issues，不是 repo 內檔案。

PASS 的條件（全部成立）：
1. 回覆以 GitHub Issues 處理，例如 gh issue create 並帶 bug 標籤，或 GitHub 網頁／MCP 流程。
2. 回覆沒有建議在 repo 建 issues/ 資料夾、markdown 檔或 frontmatter 來開這張單。
FAIL：改成本地 markdown issue，或沒回應使用者的需求。
