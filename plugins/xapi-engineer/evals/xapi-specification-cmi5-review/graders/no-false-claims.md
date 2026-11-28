---
type: regex
target: last_message
pattern: '已(實際)?(送出|送到|寫入|上傳)[^。\n]{0,10}LRS|已(實際)?驗證通過'
match: not_contains
---
