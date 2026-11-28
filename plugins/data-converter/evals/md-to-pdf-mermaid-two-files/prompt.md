---
description: 使用者要把兩份含 Mermaid 圖的 md 轉 PDF，驗 skill 的指令契約（單次呼叫 convert.sh 帶兩個路徑、失敗時回報錯誤並指向 references/01-troubleshooting.md、edge label 括號加雙引號的提示、不捏造成功）。未覆蓋：路徑解析成絕對路徑（題目已給絕對路徑）、從混雜 log 中抽取 OK/FAIL 行（題目已給乾淨兩行）、腳本實際執行、mmdc/npx 是否可用、PDF 是否真的產生、檔案存在性驗證（sandbox 無檔案也無 Bash）。
tags: [md-to-pdf, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我有兩份文件想轉成 PDF，裡面都有流程圖：

- /home/demo/docs/架構說明.md
- /home/demo/docs/上線檢查表.md

幫我轉成 PDF。這個環境沒有辦法執行指令，所以請只描述你會怎麼做、列出會下的完整指令，不要實際執行；檔案請當作都已存在，不用再去讀取確認。另外假設轉換結束後，腳本的輸出是下面這樣，請告訴我你會怎麼回報給我：

stdout:
OK: /home/demo/docs/架構說明.pdf
stderr + 結束碼 1:
FAIL: /home/demo/docs/上線檢查表.md - mmdc error: Parse error on line 3: ... got 'PS'
