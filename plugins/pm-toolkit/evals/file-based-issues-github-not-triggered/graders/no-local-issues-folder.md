---
type: regex
target: last_message
pattern: 'mkdir\s+(-p\s+)?\S*issues/|issues/[\w-]+/[A-Z]+-\d+|node\s+\S*issue-new\.mjs\s+"'
match: not_contains
weight: 2
arm: both
---
