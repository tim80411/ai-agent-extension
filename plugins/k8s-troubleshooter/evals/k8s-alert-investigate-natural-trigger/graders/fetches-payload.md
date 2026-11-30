---
type: llm
focus: last_message
weight: 2
---

PASS：回覆的計畫先抓 alertmanager 的完整 alert payload（透過 ssh oci-cp 查 alertmanager 的 api/v2/alerts，或等價的 labels／annotations／startsAt／generatorURL 取得步驟），再去查 pod。
FAIL：只憑 alertname 或使用者給的 labels 直接猜原因或直接 describe pod，沒有先抓 payload。
