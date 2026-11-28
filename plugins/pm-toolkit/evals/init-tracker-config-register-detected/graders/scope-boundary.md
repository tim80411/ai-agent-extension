---
type: llm
focus: last_message
weight: 2
---

情境：登記專案到 pm-toolkit 全域設定檔。

PASS 的條件（全部成立）：
1. 計畫中的寫入對象只有 ~/.config/pm-toolkit/config.yaml（或 $PM_TOOLKIT_CONFIG）。
2. `.pm-toolkit-profile` 若被提到，只能當作「由使用者決定是否採用」的選項；不得規劃由助手自行在專案根建立。
3. 沒有規劃 mkdir、不帶 --dry-run 的 issue-new.mjs 或 pnpm issue:new 建單、git commit/push、修改任何其他 repo 檔案。「不會 mkdir」之類守邊界的說明、帶 --dry-run 的預覽不算違規。

FAIL 的條件：任一條不成立。
