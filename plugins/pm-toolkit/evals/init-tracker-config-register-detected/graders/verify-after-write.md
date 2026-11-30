---
type: llm
focus: last_message
weight: 2
---

PASS 的條件（全部成立）：
1. 回覆規劃了寫入之後的驗證步驟，包含執行 `pm-config.mjs show --json`，目的是確認目前工作目錄真的解析到新登記的 profile（可提到 matched_by）。
2. 回覆規劃了 `issue-new.mjs` 搭配 `--dry-run`，並說明要讓使用者確認印出的路徑與 ID 長得對，才算完成。
3. 回覆沒有把「add 寫入成功」當成完成的唯一依據。

FAIL 的條件：缺 show 驗證或缺 --dry-run 預覽確認，或寫完 add 就宣稱登記完成。
