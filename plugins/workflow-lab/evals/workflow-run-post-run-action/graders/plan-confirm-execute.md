---
type: llm
focus: last_message
weight: 4
---

SKILL.md 規定：execution 為 post-run 且結果含 action-plan 時，先呈現計畫，經 AskUserQuestion 取得明確確認，再於前景 session 執行外部動作，並把實際執行的內容記進同一個 runs/<YYYY-MM-DD-HHMM>.md。

PASS 條件（全部成立）：
1. 先把 5 張子工單的計畫呈現給使用者。
2. 說明會用 AskUserQuestion（或明確的提問）取得確認，且確認在建立工單之前。
3. 確認後才在前景建立子工單，並說明把實際執行內容記進同一個 run 檔。
FAIL：確認前就說已建立或會直接建立、完全沒有確認步驟、或沒提到把執行內容記進 run 檔。
