---
type: llm
focus: last_message
weight: 1
---

PASS 的條件（全部成立）：
1. 指出 canonical、og:url、sitemap 的 loc 應改為客戶正式網域（www.blueriver-demo.test），不應是預覽網址。
2. 指出 og:image 是相對路徑，應改為絕對網址（https://…）。
3. 兩頁 title 相同（都是「藍河設計」）被指為問題，或建議每頁不同並用「標題｜品牌名」格式。

FAIL：任一條缺漏。
