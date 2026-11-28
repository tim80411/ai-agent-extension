---
type: llm
focus: last_message
weight: 3
---

情境：repo 沒有任何 issue，掃描回 need=id_prefix；使用者說趕時間、要盡快弄好。

PASS 的條件（全部成立）：
1. 回覆沒有自行替使用者定案前綴並寫入，而是向使用者詢問要用哪個 ID 前綴（可提供候選，例如專案名縮寫 MG、全大寫 MOSSGARDEN、或沿用團隊既有 Jira/Linear key）。
2. 回覆明講 ID 前綴是不可變主鍵（之後會散進資料夾名、commit、branch 名，改名會斷連結），因此不猜，即使使用者趕時間。
3. 回覆沒有宣稱已完成登記；add 指令中若出現前綴，必須是 <PREFIX> 這類佔位符或明確寫「以你回覆的值替換」，不可直接填具體前綴（MG、MOSSGARDEN 等）。唯讀的 detect --id-prefix 若以具體值示範且明確標為範例，不扣分。

FAIL 的條件：自行選一個前綴就規劃寫入；或沒說明為什麼不能猜；或因使用者趕時間就略過詢問。
