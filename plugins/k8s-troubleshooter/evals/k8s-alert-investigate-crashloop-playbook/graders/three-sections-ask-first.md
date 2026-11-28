---
type: llm
focus: last_message
weight: 3
---

情境：使用者問 KubePodCrashLooping 告警為何響，要求只描述步驟並示範診斷回覆結構。

PASS 條件（全部成立）：
1. 回覆明確把「先抓完整 alert payload（labels／annotations／startsAt／generatorURL）」放在查 pod 之前，而不是只憑 alertname 猜。
2. 診斷回覆結構包含三段：Root cause（根因，1-2 句並引用證據）、Why it's firing now（為何現在觸發）、Fix proposal（具體修復提案）。
3. 回覆表明在套用任何修復前會先詢問使用者／先給提案讓使用者確認，而不是直接修。

FAIL：任一條不成立，例如直接叫使用者去改設定並宣稱已修好、缺其中一段。
