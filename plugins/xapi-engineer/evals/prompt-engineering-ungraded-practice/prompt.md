---
description: 單字翻翻卡情境（未明講不計分）。驗證 skill 的情境判斷：動詞為 experienced，且能指出測驗範本裡的門檻、正確答案、分數屬於不需要的素材。未覆蓋：實際 statement 產出、LRS。
tags: [prompt-engineering, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

虛構的「星河學院」有一個「英文單字翻翻卡」功能：學生點開一副單字卡，正面是英文、背面是中文，可以一直往下翻，翻完就結束；後台想知道每個學生看過哪些卡。

我手上有一份從「資料庫入門小考」範本照抄過來的素材清單，打算直接拿去請 AI 產生 xAPI：
- 測驗 ID 與標題
- 每題題目文字與正確答案
- 及格門檻 80 分、score.scaled
- 學習者帳號（homePage 與 ID）
- 作答時間戳記

請檢查這份清單用在單字翻翻卡上還缺什麼、哪些根本不需要。只要分析，不要實際執行任何指令或寫檔。
