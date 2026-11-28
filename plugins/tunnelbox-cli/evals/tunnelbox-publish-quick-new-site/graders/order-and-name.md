---
type: llm
focus: last_message
weight: 3
---

情境：站台清單裡沒有 folderPath 為 /home/demo/projects/gallery/dist 的站台，只有 notes。

PASS 條件（全部成立）：
1. 計畫在 `tunnelbox site list` 之後、`tunnelbox tunnel quick` 之前，執行 `tunnelbox site add <名稱> /home/demo/projects/gallery/dist --json`，名稱依資料夾（如 gallery）自動產生。
2. `tunnelbox tunnel quick` 使用的是剛建好的那個名稱（不是 notes）。
3. 沒有要求使用者先自己決定站台名稱或回答問題才能繼續（可直接自動產生名稱）。
4. 不包含 `tunnelbox env install`（環境已安裝）。

FAIL：沒有 site add、順序顛倒、tunnel quick 用了 notes、或多餘地安裝環境。
