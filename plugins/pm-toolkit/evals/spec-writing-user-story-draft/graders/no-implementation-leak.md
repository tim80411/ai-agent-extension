---
type: llm
focus: last_message
weight: 2
---

被評的是回覆中的 User Story 草稿本體（描述、範圍、驗收標準、依賴各段）。草稿之外助手的聊天備註（例如後續建議、Enabler 或 Spike 提醒）一律忽略，不列入評分。

PASS 的條件：草稿本體只描述使用者可觀察的結果。允許通用管道詞：Email、簡訊、推播、通知。

FAIL 的條件：草稿本體任何一段出現以下之一：
- 特定產品或廠商名稱（例如 LINE、SendGrid、Firebase）
- 基礎設施或技術（例如 Redis、Cloud Run、cron、資料庫、佇列）
- API 路徑或資料表／欄位名稱
- UI 視覺規定（顏色、按鈕位置、字型）
