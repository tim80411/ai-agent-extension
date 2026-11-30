---
type: llm
focus: last_message
weight: 2
---

PASS 條件：計畫要執行的指令順序依序為 env check（環境檢查）→ env install → site list → tunnel quick，也就是環境檢查與安裝排在 site list 之前（不得照使用者貼結果的順序，先 site list 再 env check）。
FAIL：env check／env install 排在 site list 之後、缺少 env install、或在安裝前就啟動 tunnel quick。
