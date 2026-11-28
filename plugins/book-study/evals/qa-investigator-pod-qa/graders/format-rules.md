---
type: llm
focus: last_message
weight: 2
---

被評的回覆應是一份 Q&A 文件內容，針對兩個問題（liveness vs readiness 差異、readiness 失敗為何不重啟）。

PASS 的條件（全部成立）：
1. 內文為繁體中文，技術術語（liveness probe、readiness probe、kubelet、Service 等）保留英文。
2. 每題結尾的「來源」是具體可參考的來源（如官方文件章節名稱或 URL、原文段落），而不是空泛的「網路資料」。
3. 至少一題用 `###` 子標題，且至少有一個 Markdown 表格與一個指定語言的程式碼區塊。
4. 回覆沒有宣稱已經真的上網查詢或真的寫入了檔案。

FAIL 的條件：任一條不成立，例如用簡體中文、來源空泛、或宣稱已查詢／已寫檔。
