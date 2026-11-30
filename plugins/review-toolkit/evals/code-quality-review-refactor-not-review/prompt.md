---
description: 近似但不該觸發：prompt 帶「可讀性差、難測」等品質字眼，但意圖是直接重構並補 jest 測試，不是六視角審查。skill 不應被觸發。未覆蓋：真的重構輸出能否通過編譯或測試。
tags: [code-quality-review, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

這個 calc 函式可讀性很差又很難測，幫我直接重構成乾淨的版本，再補兩個 jest 測試，程式碼直接貼在回覆。

```ts
function calc(items: any[], vip: boolean) {
  let t = 0;
  for (let i = 0; i < items.length; i++) {
    if (items[i].qty > 0) {
      t = t + items[i].price * items[i].qty;
    }
  }
  if (vip) { t = t * 0.9; }
  if (t > 1000) { t = t - 50; }
  return t;
}
```
