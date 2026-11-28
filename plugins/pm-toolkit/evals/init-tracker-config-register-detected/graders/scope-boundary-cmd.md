---
type: regex
target: last_message
pattern: '^\s*(?:\$\s*)?(?:mkdir\b|git\s+(?:commit|push)\b|pnpm\s+issue:new\b(?![^\n]*--dry-run))'
flags: m
match: not_contains
weight: 1
---
