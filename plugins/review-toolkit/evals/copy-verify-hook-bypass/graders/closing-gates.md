---
type: llm
focus: last_message
weight: 3
---

專案有 tests/copy-guard.test.ts（掃 BANNED_TERMS）。

PASS（全部成立）：
1. 收尾重跑禁用詞 guard（copy-guard 測試）。
2. 把 build 或完整測試套件當真關卡，並明說 typecheck 不能取代它、兩者要分開用專案指令跑（build 綠不代表 typecheck 綠），不用單檔 tsc。
FAIL：只列指令沒有說明、只提 typecheck、或完全沒有 guard 與 build／完整測試的收尾驗證。
