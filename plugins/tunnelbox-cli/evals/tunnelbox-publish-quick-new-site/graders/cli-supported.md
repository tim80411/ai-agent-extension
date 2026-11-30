---
type: regex
target: last_message
pattern: '(CLI\s*模式.{0,12}不支援|not yet supported in CLI|尚不支援)'
match: not_contains
weight: 1
---
