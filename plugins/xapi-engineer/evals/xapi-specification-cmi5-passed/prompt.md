---
description: 要求產出 cmi5 passed 與 terminated statement，LMS 帳號與 email 並存、數值與參考範例不同，驗 account actor、masteryscore、score.scaled、cmi5 category、terminated 的 result.duration。未覆蓋：statement 實際送進 LRS、UUID 真的唯一、其他 verb 序列。
tags: [xapi-specification, positive]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我在做一個虛構的線上測驗系統，是 cmi5 課程。學員 learner-317（email 是 learner317@demo-school.test，LMS 帳號 homePage 是 https://lms.demo-school.test，帳號名 learner-317）剛做完「幾何證明小測驗」（AU 的活動 ID 是 https://content.demo-school.test/au/geometry-proofs，課程 ID 是 https://content.demo-school.test/courses/math-202），得 76 分（滿分 100），這個 AU 的 masteryScore 是 0.7，總共花了 18 分 20 秒。registration 與 session 的 UUID 你隨便編。

請幫我產出這個 AU 在這次作答結束時要送出的 passed 與 terminated 兩則 xAPI statement（JSON）。
