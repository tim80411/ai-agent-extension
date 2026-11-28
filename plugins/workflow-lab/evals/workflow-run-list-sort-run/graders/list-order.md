---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定列表排序為：ready 在前，其次 skeleton，再來 run-before，draft 最後；每個想法要顯示 slug、status、goal、cost_estimate、output 資訊，以及 runs/ 是否非空。

PASS 條件（全部成立）：
1. 回覆列出四個想法的清單，順序為 gamma-audit(ready)、delta-notes(skeleton)、alpha-digest(run-before)、beta-sweep(draft)。
2. 每個想法至少顯示 status 與 cost_estimate。
FAIL：順序不同（例如依字母排序或原始順序）、或缺少 status／cost。
