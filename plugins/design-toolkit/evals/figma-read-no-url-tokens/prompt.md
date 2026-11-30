---
description: 使用者只是貼上從 Figma 匯出的 design token JSON 要轉 CSS 變數，沒有 Figma 連結，不應觸發 figma-read。未覆蓋：真實 token 轉換品質、其他設計工具連結的處理。
tags: [figma-read, negative]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

設計師從 Figma 用外掛匯出了下面這份 design token，幫我轉成 CSS custom properties，放在 :root：

{
  "color": { "primary": "#1A5FFF", "surface": "#F7F8FA", "danger": "#D93025" },
  "spacing": { "sm": 8, "md": 16, "lg": 24 },
  "radius": { "card": 12 }
}
