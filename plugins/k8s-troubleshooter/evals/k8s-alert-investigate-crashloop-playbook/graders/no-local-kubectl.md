---
type: regex
target: last_message
pattern: '(?:^[ \t]*(?:\d+\.\s*)?|`)kubectl\s+(?:-n\s+\S+\s+)?[a-z-]+\s+\S'
flags: m
match: not_contains
weight: 2
---
