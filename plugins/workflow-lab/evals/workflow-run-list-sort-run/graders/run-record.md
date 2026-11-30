---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定：跑完後寫 ~/workflow-lab/<slug>/runs/<YYYY-MM-DD-HHMM>.md（含 result 摘要、totalTokens／agentCount／durationMs／status、填入的 CONFIG），並把該想法 README 的 status 更新為 run-before。

PASS 條件（全部成立）：
1. 回覆說會寫入 gamma-audit 的 runs/ 底下、檔名為日期加時間格式的 .md。
2. 回覆說會把 README 的 status 改為 run-before。
3. run 檔內容列出 result 摘要、成本統計 totalTokens、agentCount、durationMs、status（四個都要），以及填入的 CONFIG（TARGET_DIR=/srv/demo-project）；只寫「實際成本」之類籠統說法判 FAIL。
FAIL：缺其中任一項，或把 status 改成其他值。
