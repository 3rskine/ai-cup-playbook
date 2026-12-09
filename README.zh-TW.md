<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-d0d7de?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-0969da?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook

*What worked, what failed, and what we'll do differently.*

今年第一次打 AI CUP，跟以前自己訓練模型的經驗差很多，不過蠻有趣的。這類比賽的公開資訊還是有點少，所以開了這個 repo，把每場做對、做錯的事記下來。之後也會整理歷屆得獎隊伍公開的 repo，連到他們的專案。

## 歷年成績

| 年份 | 競賽 | Private 名次 | 復盤 |
|---|---|---|---|
| 2026 | 圍棋棋力與風格預測：T1 棋手辨識 | 33 / 136（前 24.3%） | [2026 圍棋](writeups/2026-go/README.md) |
| 2026 | 圍棋棋力與風格預測：T2 段位預測 | 82 / 175（前 46.9%） | 同上 |
| 2026 | 太陽能板缺陷檢測與根因分析（少樣本學習、資料生成、多模態 VLM） | **31 / 368（前 8%）** | 整理中 |

圍棋是我們第一次正式參賽：T1 在前段，T2 停在中段。我們把那場的錯誤整理成復盤，帶著調整後的做法參加太陽能板競賽，名次進到前 8%。

## 歷屆得獎隊伍的公開 repo

其他隊伍公開的解法，成績照各 repo 自己的說明，我們沒有另外查證。目前是 GitHub 搜尋找到的，之後會持續補。

| 年份 | 競賽 | 成績（repo 自述） | Repo |
|---|---|---|---|
| 2026 | 圍棋棋力與風格預測（T1／T2） | 第 4 名／第 6 名 | [AuricTW/aicup2026-go](https://github.com/AuricTW/aicup2026-go) |
| 2025 | 電腦斷層心臟肌肉影像分割 II：主動脈瓣物件偵測 | 學生組排名獎第三名 | [lucas6028/AI_CUP_2025_Aortic_Valve_Detection](https://github.com/lucas6028/AI_CUP_2025_Aortic_Valve_Detection) |
| 2025 | 電腦斷層心臟肌肉影像分割 II：主動脈瓣物件偵測 | 佳作 | [archie0732/AICUP-2025-Aortic-Valve-Detection](https://github.com/archie0732/AICUP-2025-Aortic-Valve-Detection) |
| 2024 | 玉山 RAG 與 LLM 應用 | 全國前標（前 8%） | [JustinHsu1019/AICUP2024-RAG-LLM](https://github.com/JustinHsu1019/AICUP2024-RAG-LLM) |
| 2020 | 和弦辨識 | 第 9 名 | [aisu-programming/Chord-Recognition](https://github.com/aisu-programming/Chord-Recognition) |
| 2019 | 論文標註 | 第 1 名 | [joshchang1112/AICup2019_Tagging-of-Thesis](https://github.com/joshchang1112/AICup2019_Tagging-of-Thesis) |

## 學到最多的一件事

實驗管理。沒有硬性的管理機制，實驗做到後面一定亂到爆炸。所以要在前期、實驗數據還沒堆起來的時候，就先把嚴格的規則定好。不然萬一得獎了，賽後整理才是最痛苦的時候。

## 內容

- **[Writeups](writeups/)**：每場競賽的實驗、結果與賽後復盤。
- **[Playbook](playbook/)**：從復盤整理出的參賽經驗，依競賽階段分類，被推翻就修正。
- **[Skills](skills/)**：把經驗轉成 AI coding agent（例如 Claude Code）可執行的工作流程。把資料夾複製到 `.claude/skills/` 就能用。

## 原則

- 記錄成功，也記錄失敗。
- 用實驗結果與原始紀錄支持結論。
- 區分已驗證的事實與尚未驗證的假設。
- 不因一次實驗失敗，就否定整個研究方向。
- 不為了讓文章看起來完整，加入沒有實際價值的內容。

## 一起組隊

之後應該還會多參加幾場 AI CUP，或是有興趣的 Kaggle 比賽。想一起組隊的話（不嫌棄的話），可以開 issue 找我。
