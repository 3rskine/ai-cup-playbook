<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-d0d7de?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-0969da?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook

*What worked, what failed, and what we'll do differently.*

2026 年第一次正式打 AI CUP，跟過往自己訓練模型的經驗差很多，不過蠻有趣的。

感覺 AI CUP 的公開資訊還是有點少，所以開了這個 repo，記錄每場比賽做對、做錯的事、實驗結果與修正方式，希望逐年整理成一本 **AI CUP 實戰教科書**，讓以後想參賽的人不用再踩一樣的坑。

今年學到最多的大概是實驗管理吧。沒有硬性的管理機制，實驗做到後面真的會亂到爆炸。所以趁實驗數據還沒堆起來，就要把驗證切分、實驗紀錄、模型版本和算力管理定好。不然萬一得獎了，賽後整理可能才是最痛苦的時候。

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
| [Solutions](solutions/README.md) | 歷屆優秀隊伍的公開解法，直接連回原作者 |
| [Skills](skills/README.md) | 給 coding agent 使用的實驗與研究流程 |

## 一起組隊

之後應該還會多參加一些 AI CUP，或是有興趣的 Kaggle 比賽。如果有人想一起組隊（不嫌棄的話），歡迎開 [issue](https://github.com/3rskine/ai-cup-playbook/issues) 找我。
