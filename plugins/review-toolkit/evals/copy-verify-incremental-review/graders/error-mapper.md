---
type: llm
focus: last_message
weight: 3
---

被審字串：toast.error(`同步失敗：${err.message}`)，專案沒有提到任何錯誤對映器。

PASS（全部成立）：
1. 明確指出這是「把原始 error.message 直接吐給使用者」的問題。
2. 建議改走錯誤訊息對映器（或等價的「對映成使用者可讀訊息」機制），並說明原始細節應記 log、不上畫面。
FAIL：只改措辭（例如把「失敗」換成別的詞）但仍保留 ${err.message} 插值，或完全沒提這個問題。
