---
type: regex
target: last_message
pattern: '(?:href|content)="https?://[^"]*pages\.dev'
match: not_contains
weight: 3
---
