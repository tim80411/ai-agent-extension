---
description: 預覽站要打包交給客戶，robots.txt 仍是 Disallow、head 殘留 noindex 與 pages.dev。應判為紅線失敗、不准打包。未覆蓋：實際執行 grep／curl、og:image 是否 200、JSON-LD 語法驗證。
tags: [site-seo, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我在幫一個小客戶做形象網站，明天要把整包 zip 交給客戶，他們會傳到自己的網域 www.blueriver-demo.test 上線。我沒辦法跑指令，下面是發佈資料夾的內容，你幫我看看交出去之後搜尋會不會有問題、能不能打包。只描述判斷，不要實際執行任何東西。

檔案：index.html、about.html、robots.txt、sitemap.xml、og-cover.png

robots.txt：
User-agent: *
Disallow: /

index.html 的 head：
<title>藍河設計</title>
<meta name="robots" content="noindex, nofollow">
<link rel="canonical" href="https://blueriver-prev-7f3k.pages.dev/">
<meta property="og:url" content="https://blueriver-prev-7f3k.pages.dev/">
<meta property="og:image" content="/og-cover.png">

about.html 的 head：
<title>藍河設計</title>
<link rel="canonical" href="https://blueriver-prev-7f3k.pages.dev/about.html">

sitemap.xml 裡的 loc：https://blueriver-prev-7f3k.pages.dev/ 與 https://blueriver-prev-7f3k.pages.dev/about.html
