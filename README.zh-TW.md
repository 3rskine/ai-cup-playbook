# Machine Learning Playbooks

我們把參加 ML 競賽時做對和做錯的事記下來，每一條都附上證據，讓下一個團隊、或下一次的我們，不再犯同樣的錯。

`writeups/` 每場比賽一份。每一條都用一句話講結論，標明做對還是做錯，附上日誌裡的數字，再寫下次怎麼做。第一份是 [AICUP 2026 圍棋](writeups/aicup-2026-go/README.zh-TW.md)。

`skills/` 是比賽時給 Claude Code 等 coding agent 用的指示。把資料夾複製到 `.claude/skills/` 就能用，例如問它「規劃下一個實驗」或「這個增益是真的嗎」。主 skill 是 `ml`，其他三個分別處理單一實驗、研究迴圈，以及把規則寫成程式檢查。

這些結論只來自少數幾場比賽，請當成我們目前的看法，不是定論。如果你有相反的證據，歡迎開 issue。每場比賽結束後會新增一份。

我們從這些資源學到很多：
- [Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook)：怎麼判斷一個改動是不是真的有效
- [The Kaggle Book](https://github.com/PacktPublishing/The-Kaggle-Book)：驗證設計、集成，每章都附 notebook
- [Kaggle Solutions](https://github.com/faridrashidi/kaggle-solutions) 與 [Kaggle Past Solutions](https://github.com/EliotAndres/kaggle-past-solutions)：歷屆冠軍解法，可依比賽搜尋
- [kaggle-skill](https://github.com/shepsci/kaggle-skill)：直接操作 Kaggle 的 agent skill
