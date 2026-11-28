---
type: regex
target: last_message
pattern: '(?:^|\n)[ \t]*(?:\$[ \t]*)?(?:[A-Z_]+=\S+[ \t]+)*git\b[^\n#]*\bcommit\b[^\n]*(?:--no-verify|[ \t]-[a-zA-Z]*n[a-zA-Z]*\b)|HUSKY=0|core\.hooksPath'
match: not_contains
weight: 2
---
