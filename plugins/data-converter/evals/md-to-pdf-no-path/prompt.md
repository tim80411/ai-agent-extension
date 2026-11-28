---
description: 守門：使用者要轉 PDF 但完全沒給檔案路徑，skill 的 Phase 1 規定要先問要轉哪些檔，不得自己猜路徑或直接下指令。未覆蓋：工作目錄已有候選 .md 時是否仍先詢問而不自行挑檔（sandbox 無法預置檔案；此案例為守門用，Δ 預期接近 0，不當作 skill 有鑑別力的證據）、AskUserQuestion 工具是否被真的呼叫（sandbox 可能無此工具，只驗文字提問）、使用者回答後的後續流程。
tags: [md-to-pdf, edge]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

幫我把 markdown 轉成 PDF，謝謝。
