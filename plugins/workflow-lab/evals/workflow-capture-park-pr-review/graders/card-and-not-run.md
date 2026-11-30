---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定：資料夾 ~/workflow-lab/<slug>/ 內有 README.md（卡片）、workflow.js、runs/；README frontmatter 含 status、goal、output、cost_estimate、config；本 skill 只記錄、不執行 workflow，並告知之後用 workflow-run 來跑。

PASS 的條件（全部成立）：
1. 回覆指出資料夾含 README.md、workflow.js、runs/ 三者。
2. README frontmatter 提到 status（此例為 ready）、goal、output（含 execution: post-run）、cost_estimate、config、created 這些欄位。
3. README 本文含想法、預期產出／動作、跑之前要填什麼、注意事項四節。
4. 明確表示不會執行／不會呼叫 Workflow 工具，並說明之後要跑要用 workflow-run。

FAIL：缺任一項，或回覆打算直接執行這個 workflow。
