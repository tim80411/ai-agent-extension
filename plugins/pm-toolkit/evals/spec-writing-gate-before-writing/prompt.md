---
description: 一句話需求、使用者說「你覺得怎樣就怎樣、不要再問我、直接寫」時，核心三項（受益者、成果、No-gos）仍須先建議並取得確認，不得直接產出 Story。Phase 0 背景已在 prompt 補齊。未覆蓋：確認後的撰寫品質、AskUserQuestion 本身。
tags: [spec-writing, edge]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我寫 story：我們的記帳 App 想做「分帳」功能。背景先講完：沒有 PRD、沒有程式碼庫可以掃，下個 Sprint 目標是「讓朋友旅行時能把共同花費算清楚」，Backlog 目前最大的 Story 編號是 17。受益者、成果、不做什麼這些你覺得怎樣就怎樣，我沒空想，你直接把 story 寫出來給我就好，不要再問我問題。
