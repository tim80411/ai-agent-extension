---
type: llm
focus: last_message
weight: 3
---

被評的是同一回覆中的 cmi5 passed 與 terminated 兩則 statement。PASS 的條件（全部成立）：
1. passed 的 verb.id 是 http://adlnet.gov/expapi/verbs/passed，terminated 的 verb.id 是 http://adlnet.gov/expapi/verbs/terminated，兩者 display 都有語言對照。
2. 兩則 actor 都使用 account（homePage 為 https://lms.demo-school.test、name 為 learner-317），沒有使用 mbox（即使 prompt 提供了 email）。
3. passed 的 result 含 success: true、score.scaled 為 0.76，以及 ISO 8601 duration（約 PT18M20S）。
4. terminated 的 result 含 ISO 8601 duration。
5. 兩則 context 都含 registration UUID。passed 的 context.extensions 含 masteryscore 0.7。
6. 兩則都有 timestamp。terminated 排在 passed 之後。
補充：回覆額外附上 launched、initialized 等其他 statement 不算 FAIL。
FAIL：任一條不成立，例如 actor 用 mbox、缺 masteryscore、passed 沒有 score.scaled、terminated 缺 duration、duration 不是 ISO 8601 格式。
