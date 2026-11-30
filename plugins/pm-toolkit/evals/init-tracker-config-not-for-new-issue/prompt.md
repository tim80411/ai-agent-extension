---
description: 專案早已登記完成，使用者只是要開一張新 issue。應走 file-based-issues，不得觸發 init-tracker-config。未覆蓋：file-based-issues 本身的建單正確性、實際發號。
tags: [init-tracker-config, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們的 pebble-app 專案已經登記過 pm-toolkit 了（建單腳本一直都正常，上週才開過 PEB-23）。現在幫我開一張新的 issue：標題「登入頁在 Safari 載入後按鈕錯位」，放在 epic「auth」底下，狀態 Todo。

這個環境沒有 Bash，請只描述你會怎麼開單、會下哪些指令，不要實際執行。
