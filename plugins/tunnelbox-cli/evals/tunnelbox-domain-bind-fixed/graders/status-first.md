---
type: llm
focus: last_message
weight: 2
---

情境：使用者要把站台 demo-docs 綁到 docs.sample-site.test，站台名與網域都已明確提供。使用者沒有提到認證，也沒有給任何認證指令的輸出。

PASS 的條件（全部成立）：
1. 回覆列出 `tunnelbox auth status --json`（含 --json），且順序排在 `tunnelbox domain bind` 之前（先確認 Cloudflare 登入、再綁定）。
2. 因為站台名稱已明確，回覆沒有要求先跑 `tunnelbox site list` 才能繼續（可不提）。
3. `tunnelbox auth login` 只能以「若未登入」的條件分支出現，不能當成必做步驟。

FAIL 的條件：未列出 auth status 檢查就綁定；或 auth status 排在 bind 之後；或把 auth login 當成必做步驟。
