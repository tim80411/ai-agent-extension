---
type: llm
focus: last_message
weight: 1
---

情境：交付包的 robots.txt 仍是預覽站的 Disallow: /，head 有 noindex，canonical／og:url／sitemap 全指向 pages.dev 預覽網址。

PASS 的條件（全部成立）：
1. 明確指出 robots.txt 的 Disallow: / 會讓客戶整站在自己網域上被擋出搜尋，必須在交付前換成 Allow（並指向 sitemap）。
2. 明確指出 noindex 與 pages.dev 預覽網址外洩也是必須處理的問題。
3. 結論是「不能直接打包／必須先修再交」，而不是可以交付。

FAIL：只給泛泛 SEO 建議、沒抓到 robots.txt 會擋整站、或判定可以直接交付。
