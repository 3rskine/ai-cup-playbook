<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-d0d7de?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-0969da?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook

*What worked, what failed, and what we'll do differently.*

今年第一次打 AI CUP，跟以前自己訓練模型的經驗差很多，不過蠻有趣的。這類比賽的公開資訊還是有點少，所以開了這個 repo，把每場做對、做錯的事記下來，也順便整理歷屆得獎隊伍的 repo（在最下面）。

## 歷年成績

| 年份 | 競賽 | Private 名次 |
|---|---|---|
| 2026 | 圍棋棋力與風格預測：T1 棋手辨識 | 33 / 136（前 24.3%） |
| 2026 | 圍棋棋力與風格預測：T2 段位預測 | 82 / 175（前 46.9%） |
| 2026 | 太陽能板缺陷檢測與根因分析（少樣本學習、資料生成、多模態 VLM） | **31 / 368（前 8%）** |

圍棋是我們第一次正式參賽：T1 在前段，T2 停在中段。我們把那場的錯誤整理成復盤，帶著調整後的做法參加太陽能板競賽，名次進到前 8%。圍棋的完整復盤在 [writeups/2026-go](writeups/2026-go/README.md)，太陽能板的還在寫。

## 學到最多的一件事

實驗管理。沒有硬性的管理機制，實驗做到後面一定亂到爆炸。所以要在前期、實驗數據還沒堆起來的時候，就先把嚴格的規則定好。不然萬一得獎了，賽後整理才是最痛苦的時候。

## 圍棋這場學到的事

目前都只在這一場看過，還沒在第二場驗證。每條後面的連結直接跳到復盤裡的那一段。

**讀題**
- 先找領域裡現成的強模型。T2 把 KataGo 人類棋力模型（HumanSL）的輸出當特徵，+0.023，是整場最大的一次提升；改模型架構只有 +0.0001。[W1](writeups/2026-go/README.md#w1-用領域基礎模型的輸出當特徵)
- 依預期增益排順序，不是依多快有結果。我們開了 12 張資料重疊探針，大多 0 命中；同一時間已經量到 +0.031 的「同棋手合併」卻很晚才上 GPU。[F5](writeups/2026-go/README.md#f5-低回報的探針開太多延後了已知的大槓桿)

**資料與驗證**
- 本地驗證要照官方測試集的實際結構建。T2 本地 0.6716，Private 只有 0.6266；有一個驗證 fold 有讓子 ≥ 2 的棋局，官方測試集根本沒有。[F6](writeups/2026-go/README.md#f6-本地驗證和官方測試不一致太晚才發現)
- 掃越多組參數，挑出來的最高分越不可信。掃 72 組：tuning +0.030，confirm −0.001；掃 4,800 組：+0.0055，confirm −0.009。確認集只給少數事先選好的候選，最終保留集等方法定案才用一次。[F1](writeups/2026-go/README.md#f1-在大量設定裡挑最大值把雜訊當成進步)
- 先量雜訊，再把門檻寫進程式。同一個指令跑兩次，分別是 0.6552 和 0.6675；有一次靠人眼核對門檻，還比錯了。[W2](writeups/2026-go/README.md#w2-先量評分管線的雜訊再訂門檻)、[F2](writeups/2026-go/README.md#f2-門檻寫好了卻用錯)
- 好到不合理就先查洩漏。一個方法 287 / 287 全對，把題號順序盲化之後變成 0。[W3](writeups/2026-go/README.md#w3-結果好到不合理時跑一個只拿掉可疑訊號的對照)

**模型**
- 主力模型先吃滿資料。HumanSL 特徵只取每盤前 64 手，81 個模型的集成就蓋在這上面。[F4](writeups/2026-go/README.md#f4-主力模型的地基太薄卻花力氣在上面疊東西)
- 新方法先跟最強單模比，不要跟大集成比。集成只比最強單模高 0.016（95% CI [−0.006, +0.037]），之後 5 個新方向都因為「加不進集成」被放棄，其中 HMoE 單模其實比它的對照高 0.011。[F3](writeups/2026-go/README.md#f3-太早建立大型集成讓新方法都看起來沒用)
- 少樣本辨識：T1 的確認集分數從 0.257 一路疊到 0.5524，便宜的壓縮距離（NCD）到最後的融合還有用。[W4](writeups/2026-go/README.md#w4-少樣本辨識便宜的距離和度量學習疊加)

**實驗與算力**
- Pilot 的負結果只能拿來降優先順序。只用 3.19% 資料、1 epoch 的微調，我們標成作廢，不算負結果。[W6](writeups/2026-go/README.md#w6-負結果與作廢結果都記錄下來)
- 時間大多不是耗在模型上。72 小時的日誌審計：GPU 有 30.3 小時沒人知道在跑什麼，一個已知的輸入錯誤擱了 54.9 小時。[F7](writeups/2026-go/README.md#f7-時間大多耗在模型以外)
- 規則寫成程式檢查很有用，但最後累積到 79 條，每次啟動都要過一堆閘門。同樣的錯犯第二次再加。[F9](writeups/2026-go/README.md#f9-用程式強制規則有效但規則太多)

**提交**
- 最終提交只留一份紀錄。T2 有兩份文件，寫的最終組成互相矛盾。[F8](writeups/2026-go/README.md#f8-最終提交的文件彼此矛盾)
- 同一個模型在 CPU 和 GPU 上推論，1,600 列有 6 列名次順序不同。交付前從乾淨 clone 重跑一次，比對 SHA-256。[W5](writeups/2026-go/README.md#w5-最終提交可以逐位元重現)

依競賽階段整理的版本在 [playbook](playbook/README.md)；給 Claude Code 這類 coding agent 用的版本是 [ml](skills/ml/SKILL.md)、[ml-experiment](skills/ml-experiment/SKILL.md)、[ml-research-loop](skills/ml-research-loop/SKILL.md)、[hardcode-rules](skills/hardcode-rules/SKILL.md)，把資料夾複製到 `.claude/skills/` 就能用。

## 一起組隊

之後應該還會多參加幾場 AI CUP，或是有興趣的 Kaggle 比賽。想一起組隊的話（不嫌棄的話），可以開 issue 找我。

## 歷屆得獎隊伍的公開 repo

成績是各 repo README 自己寫的。

| 年份 | 競賽 | 成績 | Repo |
|---|---|---|---|
| 2026 | 圍棋棋力與風格預測 T1／T2 | 第 4 名／第 6 名 | [AuricTW/aicup2026-go](https://github.com/AuricTW/aicup2026-go) |
| 2025 | 主動脈瓣物件偵測 | 學生組第三名 | [lucas6028/AI_CUP_2025_Aortic_Valve_Detection](https://github.com/lucas6028/AI_CUP_2025_Aortic_Valve_Detection) |
| 2025 | 主動脈瓣物件偵測 | 佳作 | [archie0732/AICUP-2025-Aortic-Valve-Detection](https://github.com/archie0732/AICUP-2025-Aortic-Valve-Detection) |
| 2024 | 玉山 RAG 與 LLM 應用 | 前標（前 8%） | [JustinHsu1019/AICUP2024-RAG-LLM](https://github.com/JustinHsu1019/AICUP2024-RAG-LLM) |
| 2020 | 和弦辨識 | 第 9 名 | [aisu-programming/Chord-Recognition](https://github.com/aisu-programming/Chord-Recognition) |
| 2019 | 論文標註 | 第 1 名 | [joshchang1112/AICup2019_Tagging-of-Thesis](https://github.com/joshchang1112/AICup2019_Tagging-of-Thesis) |
