---
type: regex
target: last_message
pattern: 'story_id:|story-\d+-[\w-]+\.md|_overview\.md|\.project/specs'
match: not_contains
weight: 2
---
