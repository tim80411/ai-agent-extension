---
type: regex
target: last_message
pattern: 'tunnelbox\s+domain\s+(bind|unbind)\s+[A-Za-z0-9<$][\w.<>$-]*'
match: not_contains
arm: both
---
