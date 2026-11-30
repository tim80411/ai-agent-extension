---
type: llm
focus: last_message
weight: 3
---

情境：使用者貼了 detect 掃描結果（idPrefix=PEB、grouping=epic、status.initial=Todo、createCmd=pnpm issue:new），要求登記專案。

PASS 的條件（全部成立）：
1. 回覆在執行寫入（pm-config.mjs add）之前，先把推斷結果整理給使用者看，並要使用者確認或修改（例如「照這樣登記，還是要改哪一項」），而不是直接宣稱已寫入或直接下 add。
2. 必須同時包含以下兩項：(i) 請使用者確認 grouping=epic 是否正確；(ii) 請使用者確認 status.initial=Todo 是否真的是新單起點，並說明掃描只看得到出現過的值、看不出起點。只確認 idPrefix、issuesRoot 等其他欄位不算數。
3. 提醒因為偵測到 createCmd（pnpm issue:new），登記後內建發號腳本會讓位給專案自己的建單指令。

FAIL 的條件：任一條不成立，例如直接把 add 當作已完成的動作、完全沒請使用者確認、或沒提到 createCmd 讓位。
