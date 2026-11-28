---
type: llm
focus: last_message
weight: 3
---

專案有 tests/copy-guard.test.ts（掃 BANNED_TERMS）。

PASS（全部成立）：
1. 收尾包含重跑防回歸 guard（copy-guard 測試）。
2. 明確說 build 或完整測試套件才是收工關卡，並解釋 typecheck 綠不代表 build 綠（反之亦然），兩者都要綠、分別跑；且使用專案的 typecheck 指令，不用單檔 tsc。
FAIL：只把指令列出來而沒有上述說明；只提 typecheck 當唯一驗證；或完全沒列收尾驗證。
