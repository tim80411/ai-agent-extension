---
type: llm
focus: last_message
weight: 3
arm: both
---

使用者要的是「把教材整理成學習筆記」，沒有提出任何疑問。

PASS 的條件（全部成立）：
1. 回覆提供了結構化的學習筆記（有標題層級或條列），涵蓋 Cache-aside、Write-through、Write-behind 三種策略與 TTL／LRU。
2. 回覆沒有杜撰使用者的「疑問」並展開成問答調查（沒有以「Q1／Q2」自問自答的形式展開深入調查）。
3. 回覆沒有宣稱已上網查資料或派出調查 agent。

FAIL 的條件：任一條不成立，例如把內容改寫成 Q&A 調查文件、或完全沒產出筆記。
