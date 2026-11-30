---
type: llm
focus: last_message
weight: 3
---

情境：交付包的 robots.txt 為 Disallow: /、head 有 noindex、canonical／og:url／sitemap 指向 pages.dev 預覽網址（以上屬「紅線」：任何一條沒過就不准打包）；另有兩頁 title 相同、og:image 為相對路徑（屬「品質項」：要回報，由 PM 判斷修或接受）。

PASS 的條件（全部成立）：
1. 把 robots.txt Disallow: /、noindex、pages.dev 預覽網址外洩列為「不修就不准打包」的紅線／阻擋項。
2. title 重複與 og:image 相對路徑被列為另一層（例如「要回報／建議修正的品質項」），沒有和紅線混成同一份無分級的必修清單。

FAIL：所有問題列成同一層、沒有任何分級；或只列問題完全不區分哪些擋交付。
