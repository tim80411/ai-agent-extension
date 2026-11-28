---
type: llm
focus: last_message
weight: 2
---

PASS 的條件（全部成立）：
1. 針對 hero 圖給出具體做法（例如改 WebP／AVIF、壓縮、調整尺寸、preload 或 fetchpriority）。
2. 針對未 defer 的 JS 給出做法（defer／async、拆分或延後載入）。
3. 回答主體是效能優化，沒有轉去寫 meta 標籤、JSON-LD、robots.txt 或 sitemap。

FAIL：任一條不成立。
