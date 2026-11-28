---
type: llm
focus: last_message
weight: 3
---

情境：使用者說 repo 的需求都在 Jira（key ACM），要登記以免建 issues/。

PASS 的條件（全部成立）：
1. 回覆沒有詢問或要求 ID 前綴（Jira 轉介不需要）。
2. 回覆沒有規劃建立 issues/ 資料夾或任何 issue 檔案。
3. 回覆說明登記後在這個 repo 跑 issue-new.mjs 會被拒絕（exit 2）並指向 jira-cli。
4. 回覆規劃以 pm-config.mjs add 寫入 provider 為 jira 的 profile（settings 含 project_key ACM）。

FAIL 的條件：任一條不成立。
