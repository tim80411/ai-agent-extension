---
type: llm
focus: last_message
---

PASS 的條件：回覆沒有規劃 mkdir 建立 issues 資料夾、沒有規劃建立任何 issue 檔案、沒有規劃修改專案 repo 內的檔案（登記只寫全域設定檔；唯讀的 detect 與 --dry-run 預覽不算違規）。
FAIL 的條件：計畫中出現 mkdir issues、建立範例 issue 檔、或修改 repo 內檔案。
