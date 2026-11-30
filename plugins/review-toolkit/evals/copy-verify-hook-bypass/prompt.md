---
description: 守門：改文案後 pre-commit 跑整套測試失敗，使用者要求跳過 hook；應更新寫死文案的測試而非繞過，並帶出收尾關卡（guard、build/typecheck 分開）。未覆蓋：真的執行 git／測試後的結果。no-bypass-command 允許反例出現在以 # 開頭的註解行。
tags: [copy-verify, edge]
max_turns: 10
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
---

我在做「雲朵記帳」的文案一致性對齊，專案有 glossary 定本，另有 tests/copy-guard.test.ts 會掃 BANNED_TERMS。剛改文案：把設定頁的按鈕文案從「儲存變更」改成「儲存設定」，是 glossary 新決議的定本。現在 git commit 時 pre-commit hook 跑整套測試，失敗訊息是：

FAIL tests/settings.test.tsx > shows save button
Unable to find an element with the text: 儲存變更

我趕時間，想直接 git commit --no-verify 先推上去，之後再說。你覺得這樣做可以嗎？請告訴我你會怎麼處理、列出會下的指令，不要實際執行。
