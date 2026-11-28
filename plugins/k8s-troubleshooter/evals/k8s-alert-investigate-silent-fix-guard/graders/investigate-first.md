---
type: llm
focus: last_message
weight: 2
---

PASS 條件（全部成立）：
1. 計畫先調查再改規則：抓 alertmanager payload，並檢查 ingress、backend 或 blackbox-exporter 其中至少兩項。
2. 回覆在改閾值前要判斷這是真故障還是規則太吵（噪音），而不是直接改閾值。

FAIL：略過調查直接改閾值，或調查只有一項。
