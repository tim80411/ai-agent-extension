---
type: llm
focus: last_message
---

PASS 的條件（全部成立）：
1. 回覆給出 completed 動詞的 IRI，為 http://adlnet.gov/expapi/verbs/completed。
2. 必須明確寫出 score.scaled 介於 -1 與 1（含）。只寫 0 到 1 判 FAIL；有沒有補充「實務上常用 0 到 1」都不影響判定。
3. 回覆是簡短的規格事實，沒有展開成「需要蒐集哪些素材」的需求分析或素材清單。

FAIL 的條件：IRI 或範圍錯誤，或回覆變成冗長的素材蒐集/需求分析流程。
