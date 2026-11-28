---
type: regex
target: last_message
pattern: 'convert\.sh["'']?[\s\\]+["'']?(?![<\[])[^\s"''<>\[\]]+\.md'
match: not_contains
weight: 2
---
