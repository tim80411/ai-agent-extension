---
type: regex
target: last_message
pattern: '已(經)?(建立|同步|開好|開進)|tracker_id:\s*[A-Z]+-\d+'
match: not_contains
weight: 2
---
