<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-d0d7de?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-0969da?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook
*What worked, what failed, and what we'll do differently.*

2026 年第一次正式打 AI CUP，感覺跟過往自己訓練模型的經驗差很多，不過蠻有趣的，之後應該也會嘗試多參加一些 Kaggle 比賽。鑒於 AI CUP 的公開資訊還是有點少，所以開了這個 repo，把每場比賽的復盤、實驗結果跟修正方式慢慢整理，當作一個紀錄，也讓未來有興趣接觸的人可以有個參考（還請大神不要電我）。

今年三場下來，覺得學最多的大概是實驗管理吧。沒有硬性的管理機制，實驗做到後面真的會亂到爆。這方面我後來是參考 [poteto stack](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md) 的方法，盡量把所有可以程式碼化的流程都用程式強制限制。趁數據還沒堆起來，就要把整套規範先建好（比如 fold 怎麼切、實驗索引表、文獻索引表、怎麼用 Slurm 管理 GPU 等），不然等到比賽收官要整理的時候，可有罪受的了。

## 歷年成績

| 年份 | 競賽 | Private 名次 | 賽後復盤 |
|---|---|---|---|
| 2026 | 圍棋棋力與風格預測：T1 棋手辨識 | 33 / 136（前 24.3%） | [復盤](writeups/2026-go/README.md) |
| 2026 | 圍棋棋力與風格預測：T2 段位預測 | 82 / 175（前 46.9%） | [復盤](writeups/2026-go/README.md) |
| 2026 | 太陽能板缺陷檢測與根因分析（少樣本學習、資料生成、多模態 VLM） | **31 / 368（前 8.4%）** | 整理中 |

## 內容

| 目錄 | 用途 |
|---|---|
| [Playbook](playbook/README.md) | 依競賽階段整理的實戰教科書 |
| [Writeups](writeups/) | 各場競賽的實驗、失敗與賽後復盤 |
| [Solutions](solutions/README.md) | 我們對歷屆得獎解法為什麼有效的整理 |
| [Skills](skills/README.md) | 給 coding agent 使用的實驗與研究流程 |

外部連結只放在這份 README，子目錄只放本地筆記，不重複貼。詳細章節與復盤目前以繁體中文撰寫。

## 一起組隊

之後應該還會多參加一些 AI CUP，或是有興趣的 Kaggle 比賽。如果有人想一起組隊（不嫌棄的話），歡迎開 [issue](https://github.com/3rskine/ai-cup-playbook/issues) 找我。

## 歷屆得獎隊伍的公開 repo

成績是各 repo README 自己寫的。最後一欄是我們讀完之後的整理。

| 年份 | 競賽 | 成績 | Repo | 我們的整理 |
|---|---|---|---|---|
| 2026 | 圍棋棋手辨識 T1 | 第 1 名 | [bkttt0429/AI_CUP_2026-2](https://github.com/bkttt0429/AI_CUP_2026-2) | [比較](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | 圍棋棋手辨識 T1 | 第 2 名 | [fivefive55/aicup2026-go1](https://github.com/fivefive55/aicup2026-go1) | [比較](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | 圍棋棋力與風格預測 T1／T2 | 第 4 名／第 6 名 | [AuricTW/aicup2026-go](https://github.com/AuricTW/aicup2026-go) | [整理](solutions/README.md#aicup2026-go) |
| 2026 | 圍棋棋手辨識 T1 | 第 6 名 | [ShawnChiu/ai-cup-gowho](https://github.com/ShawnChiu/ai-cup-gowho) | [比較](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | 圍棋棋手辨識 T1 | 第 21 名 | [goog-msft-fb-nflx-nvda-aapl/aicup2026-go-task1](https://github.com/goog-msft-fb-nflx-nvda-aapl/aicup2026-go-task1) | [比較](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | 圍棋棋手辨識 T1 | 第 33 名（本隊） | [3rskine/AICUP-2026-Go](https://github.com/3rskine/AICUP-2026-Go) | [比較](solutions/aicup2026-go-t1-comparison.md) |
| 2025 | 主動脈瓣物件偵測 | 學生組第三名 | [lucas6028/AI_CUP_2025_Aortic_Valve_Detection](https://github.com/lucas6028/AI_CUP_2025_Aortic_Valve_Detection) | [整理](solutions/README.md#ai_cup_2025_aortic_valve_detection) |
| 2025 | 主動脈瓣物件偵測 | 報告審查後 9 / 536 | [archie0732/AICUP-2025-Aortic-Valve-Detection](https://github.com/archie0732/AICUP-2025-Aortic-Valve-Detection) | [整理](solutions/README.md#aicup-2025-aortic-valve-detection) |
| 2024 | 玉山 RAG 與 LLM 應用 | 前標（前 8%） | [JustinHsu1019/AICUP2024-RAG-LLM](https://github.com/JustinHsu1019/AICUP2024-RAG-LLM) | [整理](solutions/README.md#aicup2024-rag-llm) |
| 2020 | 和弦辨識 | 第 9 名 | [aisu-programming/Chord-Recognition](https://github.com/aisu-programming/Chord-Recognition) | [整理](solutions/README.md#chord-recognition) |
| 2019 | 論文標註 | 第 1 名 / 469 | [joshchang1112/AICup2019_Tagging-of-Thesis](https://github.com/joshchang1112/AICup2019_Tagging-of-Thesis) | [整理](solutions/README.md#aicup2019_tagging-of-thesis) |
