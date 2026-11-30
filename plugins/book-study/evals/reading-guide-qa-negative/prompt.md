---
description: 帶讀書會用語但實際任務是調查單一概念（屬 qa-investigator）；驗 reading-guide 不被「讀書會」「導讀」字眼誘發、仍直接回答問題。未覆蓋：qa-investigator 是否被正確觸發、答案是否完全正確（只驗有講到關鍵機制）。
tags: [reading-guide, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

下週讀書會要用，Q&A 檔裡 Q3 還沒解：為什麼 `LIKE '%bar'` 用不到 B-tree 但 `'bar%'` 可以？導讀我已經做好了不用動，幫我研究這題，簡短解釋就好，不用查網路。
