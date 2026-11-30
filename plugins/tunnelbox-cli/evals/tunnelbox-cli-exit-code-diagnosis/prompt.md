---
description: 使用者的腳本要依 exit code 分流，貼出三個 --json 失敗的錯誤訊息（不給 exit code），要求預測各自的 exit code 與類別。依錯誤處理表：找不到站台、名稱重複為輸入錯誤(exit 1)，資料檔權限錯誤為系統/未預期錯誤(exit 2)。未覆蓋：真實重現錯誤。
tags: [tunnelbox-cli, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我在寫一支 shell 腳本，用 tunnelbox CLI 的 --json 模式，想依 exit code 決定要不要重試。下面是我之前看過的三個失敗輸出，但我忘了記 exit code。請幫我判斷這三個各自會回哪個 exit code、屬於哪一類錯誤，以及腳本對各類該怎麼處理，另外說明 --json 模式輸出的格式：

1. $ tunnelbox server start blog --json
{ "success": false, "error": "Site not found: blog" }

2. $ tunnelbox site add blog ./dist --json
{ "success": false, "error": "Site name already exists: blog" }

3. $ tunnelbox site list --json
{ "success": false, "error": "EACCES: permission denied, open '/home/ci/.config/tunnelbox/tunnelbox-data.json'" }

只用文字回答，不要實際執行任何指令。
