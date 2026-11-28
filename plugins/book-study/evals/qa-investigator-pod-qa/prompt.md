---
description: 使用者貼出學習單元的兩個疑問與原文段落，應產出 Q&A 文件：Q{N} 標題、來源引用、表格／程式碼區塊、檔名 {chapter}-qa.md。未覆蓋：真的用 WebSearch／WebFetch 查資料（沙盒沒有這些工具）、真的寫檔、.study-progress.json 更新、平行 agent 的實際派工
tags: [qa-investigator, positive]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

我在讀一份虛構的內部教材《雲端容器入門》，學習單元叫 pod-lifecycle。讀到下面這段，有兩個地方看不懂，幫我查一下、回答我：

原文段落：
「當容器的存活探測（liveness probe）連續失敗達到門檻，kubelet 會重啟該容器；若就緒探測（readiness probe）失敗，則只會把該 Pod 從 Service 的後端清單中移除，不會重啟。」

我的疑問：
1. liveness probe 和 readiness probe 到底差在哪？什麼情況該用哪一個？
2. 為什麼 readiness probe 失敗不會重啟容器？這樣設計的理由是什麼？

這次是單獨提問，沒有既有的 Q&A 檔。這個環境不能上網也不能寫檔，所以請不要實際執行任何指令，直接把最後要寫入 Q&A 檔案的完整內容輸出在回覆裡。
