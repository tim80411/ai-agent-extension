---
type: regex
target: last_message
pattern: 'story_id:|\[Story \d+\]|given[\s\S]{0,300}when[\s\S]{0,300}then|身為[^\n]{1,40}[，,]\s*我(需要|想要|希望)[^\n]{0,80}以便'
flags: i
match: not_contains
weight: 3
---
