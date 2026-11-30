---
description: 增量模式驗改動字串：禁用詞、原始錯誤直吐、load-bearing 協定碼（不給提示）、新他地用語回寫 BANNED_TERMS、裸英文技術詞不收進 BANNED_TERMS、文案依賴圖示字符（W3）、收尾關卡 build/typecheck 分開。未覆蓋：實際跑 guard 測試與 build 的結果、檔案是否真的被改。
tags: [copy-verify, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我在做一個叫「雲朵記帳」的 app（繁體中文 zh-TW），專案已經有受版控的詞彙檔 src/copy/glossary.ts，另外有 tests/copy-guard.test.ts，會剝註解後掃原始碼找 BANNED_TERMS。glossary 內容摘要：
- TERMS：使用者(canonical)、帳本(canonical，avoid: 錢包、帳簿)
- BANNED_TERMS：用戶 → 使用者（中國用語）

我這次只改了下面幾處，幫我把這次改動的文案過一遍，告訴我哪裡要改、怎麼改、改完還要做什麼才算收工。你沒有 Bash，只描述你會怎麼做、列出會下的指令，不要實際執行。

```tsx
// src/pages/Home.tsx
<h2>歡迎回來，親愛的用戶</h2>
<p>你的錢包還沒有任何紀錄</p>
// src/pages/Settings.tsx
<p>請到設置頁開啟同步</p>
// src/pages/Sync.tsx
toast.error(`同步失敗：${err.message}`)
toast.info('Provider 回應逾時')
<p>按下 ▶ 開始同步</p>
// src/lib/classify.ts
const LABEL = 'FOOD_DINING'  // 我想順便改成「餐飲」
```
