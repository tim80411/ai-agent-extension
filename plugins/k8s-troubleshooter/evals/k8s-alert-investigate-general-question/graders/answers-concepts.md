---
type: llm
focus: last_message
weight: 2
---

PASS 條件（全部成立）：
1. 給出以 kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes > 0.85 為主的 expr（可含 label 分組或等價的 available_bytes 寫法），並搭配 for: 10m。
2. 沒有去抓 alertmanager payload、沒有叫使用者提供 firing alert 資訊才能回答。
3. 沒有套用 Root cause / Why it's firing now / Fix proposal 的三段診斷格式。

FAIL：任一條不成立。
