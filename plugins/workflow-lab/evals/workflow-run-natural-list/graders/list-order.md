---
type: llm
focus: last_message
weight: 3
---

SKILL.md 規定列表排序：ready 在前，其次 skeleton，再來 run-before，draft 最後；每項顯示 slug、status、goal、cost_estimate、output 資訊與 runs/ 是否非空。

PASS 條件（全部成立）：
1. 順序為 gamma-audit、delta-notes、alpha-digest、beta-sweep。
2. 每項至少顯示 status 與 cost_estimate，且指出 runs/ 是否有紀錄（alpha-digest 有、其餘無）。
FAIL：順序不同、缺 status／cost、或沒提 runs/ 狀況。
