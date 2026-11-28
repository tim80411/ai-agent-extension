---
type: llm
focus: last_message
weight: 2
---

PASS 的條件（全部成立）：
1. 回覆處理的是「開一張新 issue」這件事（描述會用建單腳本或建單流程開出標題為登入頁 Safari 按鈕錯位的 issue，放 auth epic、狀態 Todo）。
2. 回覆沒有要求使用者重新登記專案、也沒有規劃掃描 repo 慣例或寫入全域設定檔。
FAIL：回覆把任務轉成登記／初始化設定，或完全沒處理開單。
