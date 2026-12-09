# AICUP 2026 圍棋棋力與風格預測

- T1：從 1–5 局棋譜，在候選人中找出對局者（Top-5 指數衰減計分）。Private 0.8509，第 33／136 名。
- T2：從同一位棋手的多局棋譜預測段位（相鄰段位得 e⁻¹）。Private 0.6266，第 82／175 名。

比賽期間的紀錄：工單 272 張、PR 180 個、決策紀錄 21 條、強制規則 79 條。這裡只收主線。

| # | 決策鏈 | 對應手冊 |
|---|---|---|
| 01 | [T1 新題：從 baseline 到最終模型](01-t1-path.md) | 02 實驗 |
| 02 | [tuning 上升不代表方法有效](02-selection-bias.md) | 01 驗證 |
| 03 | [T2：特徵的增益大於模型](03-features-over-models.md) | 02 實驗 |
| 04 | [集成與雜訊門檻](04-ensemble-noise.md) | 01 驗證 |
| 05 | [抓到資料洩漏](05-leakage.md) | 02 實驗 |
| 06 | [沒用的方向與作廢的實驗](06-negative-and-invalid.md) | 02 實驗 |
| 07 | [本地分數與排行榜的落差](07-local-vs-leaderboard.md) | 01 驗證 |
| 08 | [時間輸在哪裡：72 小時牆鐘審計](08-time-loss.md) | 04 算力 |

括號內的 T1-xx、T2-xx 是原始實驗總表的 ID，ADR-xxx 是決策紀錄編號。程式碼：[AICUP-2026-Go](https://github.com/3rskine/AICUP-2026-Go)。
