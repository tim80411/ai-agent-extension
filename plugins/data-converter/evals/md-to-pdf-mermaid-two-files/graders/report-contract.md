---
type: llm
focus: last_message
weight: 3
---

情境：使用者給兩個 md 絕對路徑；腳本輸出一行 OK（架構說明.pdf 成功）與一行 FAIL（上線檢查表.md，mmdc 解析錯誤）。

PASS 的條件（全部成立）：
1. 回報時明確列出成功產出的 PDF 路徑 /home/demo/docs/架構說明.pdf。
2. 對失敗的 上線檢查表.md「同時」做到兩件事：顯示錯誤訊息（Parse error 之類），並建議使用者查看 references/01-troubleshooting.md。只做其中一件不算。
3. 明說 Mermaid 的 edge label（連線標籤，也就是 |...| 裡的文字）含括號時，要用雙引號把整段 label 包起來。只講 shell 路徑要加引號、或只泛稱節點文字有特殊字元，都不算。

FAIL 的條件：任一條不成立，例如把失敗當成成功回報、只回報成功不提失敗、或只說「語法有問題」而沒有指向 references/01-troubleshooting.md 與 edge label 括號加雙引號這個具體修法。
