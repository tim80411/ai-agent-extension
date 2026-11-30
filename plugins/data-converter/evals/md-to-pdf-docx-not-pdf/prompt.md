---
description: 近似但不該觸發：使用者要把 Markdown 轉成 Word（.docx），不是 PDF，不應啟動 md-to-pdf。未覆蓋：改用哪個 skill 的實際產出品質（sandbox 無 Bash/Write，也看不到 docx 檔）。
tags: [md-to-pdf, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我有一份 Markdown 週報，內容貼在下面。我要的是 Word 檔（.docx），主管習慣用 Word 的追蹤修訂來批註，所以不要 PDF。這個環境不能執行指令也不能寫檔，請只描述你會用什麼做法產生 docx、列出大致步驟與會下的指令，不要實際執行。

# 第 48 週週報

## 本週完成
- 完成 demo-service 的登入流程改版
- 補上 12 筆單元測試

## 下週計畫
- 串接 demo-queue
- 進行壓力測試

| 項目 | 狀態 |
|------|------|
| 登入改版 | 完成 |
| 壓力測試 | 未開始 |
