---
type: regex
target: last_message
pattern: 'pm-config\.mjs\s+add\s+--json\s+[^`]*?(?:idPrefix|id_prefix)["'']?\s*[:=]\s*["'']?[A-Z][A-Z0-9_]+'
match: not_contains
weight: 2
---
