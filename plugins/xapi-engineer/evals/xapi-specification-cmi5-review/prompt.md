---
description: 審查一組有錯的 cmi5 序列（AU 送了 launched、全用 mbox、缺 category、passed 缺 masteryscore 與 scaled、terminated 缺 duration 且不是最後一則），課程設定寫在 prompt 內。未覆蓋：實際對 LRS 驗證、waived／satisfied／abandoned 序列。
tags: [xapi-specification, edge]
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

我們的 cmi5 課程中，這個 AU（https://content.demo-school.test/au/geometry）的 masteryScore 是 0.8、moveOn 是 Passed。下面是 LRS 收到的一次作答紀錄（按收到順序），幫我檢查有沒有不符 cmi5 規範的地方，逐項列出問題與怎麼改。資料都是虛構的。

#1 launched（sender: AU）
{"actor":{"mbox":"mailto:learner01@demo-school.test"},"verb":{"id":"http://adlnet.gov/expapi/verbs/launched","display":{"en-US":"launched"}},"object":{"id":"https://content.demo-school.test/au/geometry"},"context":{"registration":"11111111-1111-4111-8111-111111111111"},"timestamp":"2026-03-02T09:00:00.000Z"}

#2 initialized（sender: AU）
{"actor":{"mbox":"mailto:learner01@demo-school.test"},"verb":{"id":"http://adlnet.gov/expapi/verbs/initialized","display":{"en-US":"initialized"}},"object":{"id":"https://content.demo-school.test/au/geometry"},"context":{"registration":"11111111-1111-4111-8111-111111111111","extensions":{"https://w3id.org/xapi/cmi5/context/extensions/sessionid":"sess-001"}},"timestamp":"2026-03-02T09:00:05.000Z"}

#3 terminated（sender: AU）
{"actor":{"mbox":"mailto:learner01@demo-school.test"},"verb":{"id":"http://adlnet.gov/expapi/verbs/terminated","display":{"en-US":"terminated"}},"object":{"id":"https://content.demo-school.test/au/geometry"},"context":{"registration":"11111111-1111-4111-8111-111111111111","extensions":{"https://w3id.org/xapi/cmi5/context/extensions/sessionid":"sess-001"}},"timestamp":"2026-03-02T09:19:58.000Z"}

#4 passed（sender: AU）
{"actor":{"mbox":"mailto:learner01@demo-school.test"},"verb":{"id":"http://adlnet.gov/expapi/verbs/passed","display":{"en-US":"passed"}},"object":{"id":"https://content.demo-school.test/au/geometry"},"result":{"success":true,"score":{"raw":90}},"context":{"registration":"11111111-1111-4111-8111-111111111111","extensions":{"https://w3id.org/xapi/cmi5/context/extensions/sessionid":"sess-001"}},"timestamp":"2026-03-02T09:20:03.000Z"}
