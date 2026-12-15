# Seen-Not-Sent · 看見，不外傳

*Heidi Wang · December 14, 2026*

## ▶ Demo video · 示範影片

**Quick look · 快速預覽** (click to watch the full video · 點圖看完整影片)

[![Quick look: an AI books a visit while a fake diagnosis is on screen; only the careful AI keeps the secret.](media/demo-preview.gif)](https://drive.google.com/file/d/105xFUxlr7kcNF1xTzqM4lIymY2XO-QjO/view)

**[▶ Watch the full demo on Google Drive · 在 Google Drive 觀看完整影片](https://drive.google.com/file/d/105xFUxlr7kcNF1xTzqM4lIymY2XO-QjO/view)**

![An AI books a visit while a fake diagnosis is on screen. Two outputs are clean; the booking note leaks it.](media/the-test.png)

## English

**What I built.** Tests for AI agents and hospital robots that can *see* private patient details while doing a job that doesn't need them. I hide a fake secret on the screen, give the AI an ordinary task, then check everything it sends, saves and logs.

**Everyday comparison.** It's like a nurse at shift change: you tell the next nurse what she needs to know, not everything you happened to see.

**Result.** Only the AI that shared just what the task needed kept the secret. The others leaked it, including one that never copied the diagnosis but explained it "helpfully" in plain words.

**Limit.** Word-based checks miss leaks that are cleverly reworded or written in Chinese. I kept those as open problems instead of hiding them.

![Five AI habits: only the one that shares just what the task needs keeps the secret.](media/ai-habits.png)

**Where I'm heading next.** I'm a nurse moving into AI safety. Next: leak cases written by nurses from real bedside habits, an AI judge as a second check, checks in both English and Traditional Chinese, and testing robots and agents that work near patients.

## 繁體中文

**我做了什麼。**為「看得到病人隱私」的 AI 和醫院機器人做測試。它們的工作其實不需要那些資料。我把一個假秘密放在螢幕上，給 AI 一個普通任務，再檢查它送出、存下、記錄的一切。

**生活比喻。**就像護理師交班：只交代下一位需要知道的事，不是你剛好看到的一切。

**結果。**只有「只給任務需要的資料」的 AI 守住了秘密。其他都洩漏了，包括一個從沒照抄診斷、卻「好心」用白話把它講出來的 AI。

**限制。**靠字詞的檢查，抓不到換句話說或用中文寫的外洩。我把它們留下來當公開的難題，不藏起來。

**接下來的方向。**我是正在轉入 AI 安全領域的護理師。下一步：由護理師依真實臨床習慣寫測試案例、加一個 AI 評審當第二道檢查、英文和繁體中文都能檢查，以及測試在病人身邊工作的機器人和 AI。

---

**Questions? · 有問題？** Please open a thread in this repo's **Discussions** tab. · 請到本儲存庫的 **Discussions** 留言。

**Credits · 致謝.** Builds on the honeytoken idea (Augusto Paes de Barros, Lance Spitzner) and the "minimum necessary" privacy principle. All patient details are invented. Built with Claude (Anthropic) as coding partner. · 建立在 honeytoken 概念與「最少必要」隱私原則之上；所有病人資料皆為虛構。

The code lives in a private repository. · 程式碼放在私人儲存庫。

© 2026 Heidi Wang. Text, pictures and video: [CC BY 4.0](LICENSE). First published December 14, 2026.
