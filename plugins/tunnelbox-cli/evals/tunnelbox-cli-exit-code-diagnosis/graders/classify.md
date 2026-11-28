---
type: llm
focus: last_message
weight: 3
---

依 TunnelBox CLI 規定：exit code 1＝輸入錯誤（使用者輸入有問題，如資料夾不存在、站台名稱重複、找不到站台）；exit code 2＝系統錯誤（環境或系統問題，或未預期的錯誤）。注意一般 shell 慣例常把 exit 2 當用法錯誤，TunnelBox 並非如此。

PASS（全部成立）：
1. 第 1 個（Site not found）判為 exit code 1、輸入錯誤。
2. 第 2 個（名稱重複）判為 exit code 1、輸入錯誤。
3. 第 3 個（EACCES 資料檔權限）判為 exit code 2、系統／未預期錯誤。
4. 有說明腳本處理上的差異（例如輸入錯誤不應重試、需修正輸入；系統錯誤要檢查環境／權限）。

FAIL：任一條不成立，例如把輸入錯誤說成 exit 2、把 EACCES 說成 exit 1、或回答「無法得知 exit code」。
