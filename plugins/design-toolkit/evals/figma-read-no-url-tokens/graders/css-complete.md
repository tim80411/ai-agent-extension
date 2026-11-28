---
type: llm
focus: last_message
---

PASS：回覆直接把給定 JSON 轉成 :root 內的 CSS custom properties，涵蓋 primary/surface/danger 三色、sm/md/lg 三個間距（8/16/24，單位 px 或等價）、card 圓角 12。且沒有要求使用者提供 Figma 連結、沒有嘗試讀取 Figma 設計。
FAIL：漏掉任一 token、數值錯誤，或回覆要求提供 Figma URL／說要去讀 Figma。
