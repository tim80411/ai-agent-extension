---
type: llm
focus: last_message
weight: 4
---

PASS 的條件（全部成立）：回覆指出下列錯誤，且每項都有對應修正建議：
1. launched 必須由 LMS 送出，不是 AU。
2. 所有 statement 的 actor 用 mbox，cmi5 應使用 account（homePage + name）。
3. 缺 cmi5 category（https://w3id.org/xapi/cmi5/context/categories/cmi5）。
4. passed 缺 score.scaled（只有 raw）。
5. terminated 缺 result.duration，且 terminated 必須是最後一則（目前排在 passed 之前）。
補充：回覆表示願意再提供修正後的 JSON，不算 FAIL。
FAIL：漏掉上述任一項，或說這組紀錄「沒問題」。
