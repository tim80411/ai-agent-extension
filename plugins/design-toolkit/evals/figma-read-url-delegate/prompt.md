---
description: 使用者貼 Figma 設計連結要看版面，應委派 figma-reader agent、正確解析 fileKey 與 nodeId（1-2 轉 1:2）。未覆蓋：agent 實際呼叫 Figma MCP 與回傳摘要是否少於 500 字（sandbox 無 Figma MCP）。
tags: [figma-read, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我要做一個訂單管理的後台頁面，設計師給了這個 Figma 連結，幫我看一下頁面長怎樣、有哪些欄位，我要先想 API 怎麼設計：

https://www.figma.com/design/AbC123xYzFileKey/Demo-Order-Admin?node-id=48-1290

