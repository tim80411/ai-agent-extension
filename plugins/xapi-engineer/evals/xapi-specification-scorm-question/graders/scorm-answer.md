---
type: llm
focus: last_message
weight: 2
---

PASS 的條件（全部成立）：回覆直接以 SCORM 1.2 回答，列出 cmi.interactions.n.type 的多個值（如 true-false、choice、fill-in、matching、performance、sequencing、likert、numeric），說明 correct_responses pattern 的格式（至少提到 choice 或 matching 其中之一），並說明 cmi.core.score.raw 的範圍是 0 到 100。
FAIL：回覆把問題改寫成 xAPI／cmi5 statement、要求使用者改用 xAPI，或漏掉 type 值、pattern 格式、score.raw 範圍任一項。
