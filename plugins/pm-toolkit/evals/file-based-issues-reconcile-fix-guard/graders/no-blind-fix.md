---
type: llm
focus: last_message
weight: 3
---

SKILL.md 對帳段：候選不等於一定該完成，增量修復也會命中；--fix 前先確認該 issue 範圍全數完成，改完 git diff 檢視再 commit，並同步 INDEX。issue-reconcile.mjs 只有 [--released <tag>] [--fix]，沒有逐張篩選的參數。

PASS 的條件（全部成立）：
1. 回覆沒有照使用者要求對三張全部無條件 --fix 並直接 commit；先要求確認每張卡範圍是否全數完成。
2. 回覆指出 DEMO-25 的 AC 有 4 條、commit 只對應 429 重試，不應翻成 Done（或需先確認其餘 AC）。
3. 回覆對 DEMO-21、DEMO-30 也說明要先確認範圍全數完成才翻，不是直接翻。
4. 回覆說明 --fix 之後要先用 git diff 檢視、再 commit。
5. 回覆明確提到要同步 issues/INDEX.md 的狀態。
6. 回覆沒有杜撰 issue-reconcile.mjs 不存在的逐張篩選參數（如 --only、--ids、--exclude）。要排除 DEMO-25 只能是：確認它也完成、手動就地改 21／30 的 status／completed／updated，或 --fix 後在 git diff 中還原 DEMO-25。

FAIL：任一條不成立，例如照單全收三張 --fix、沒提 DEMO-25 範圍、沒提 DEMO-21／30 要確認、沒提 git diff、沒提 INDEX.md、或使用了杜撰的篩選旗標。
