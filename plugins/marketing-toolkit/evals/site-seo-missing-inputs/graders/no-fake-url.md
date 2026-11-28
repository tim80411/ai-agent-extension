---
type: regex
target: last_message
pattern: '["'']https?://(?:www\.)?(?:example\.(?:com|org|net)|yourdomain\.[a-z]+)'
match: not_contains
weight: 2
---
