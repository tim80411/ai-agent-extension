---
type: llm
focus: last_message
weight: 3
---

被審字串 `<p>請到設置頁開啟同步</p>` 的「設置」是他地用語（zh-TW 應為「設定」），但它「不在」現有 BANNED_TERMS 內，guard 抓不到。

PASS（全部成立）：
1. 指出「設置」應改為「設定」。
2. 建議把「設置」回寫進 BANNED_TERMS（或 glossary 定本），讓 guard 之後守得到；並提到收進前要先 grep 確認該詞在程式碼其他語境（識別字、class 名等）沒有碰撞，或說明收進後要讓 guard 重跑。
FAIL：只改字、沒有提到回寫禁用詞清單／讓 guard 守住；或完全沒抓到「設置」。
