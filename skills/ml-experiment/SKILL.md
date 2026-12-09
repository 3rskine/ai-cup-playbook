---
name: ml-experiment
description: Plan, run and verify one ML competition experiment as a ticket with a hypothesis, parent, single changed factor and a numeric threshold fixed before the run. Use when proposing, dispatching, executing or reviewing an experiment, or when a worker reports a score.
---

# ml-experiment：一個實驗從開票到驗收

完整理由見 `playbooks/01-validation.md`、`02-experiments.md`、`03-agents.md`。

## A. 開票前

1. 讀實驗總表。方向已經 NEGATIVE 時，寫不出「這次哪裡實質不同」就不開。
2. 從保存的逐題預測重算誤差表，指出這個實驗針對哪個誤差區塊，給 G1–G4。
3. 照 `templates/ticket.md` 填完每一欄。以下任一欄缺漏，就停下來回報，不要自己補一個合約：
   - 假說、針對的誤差與診斷來源
   - parent（目前最佳、已晉升的結果）
   - 唯一變因（只能一個）
   - 否證門檻（數字）、評分指令
   - 使用資料（只能是選擇層）
   - 資源計畫、續跑方式
4. 在總表新增一列，再開跑。門檻開跑後不准改。

## B. 執行

1. worker 只在自己的資料夾工作，存下指令、log、預測檔。
2. 需要反向傳播的訓練只在 GPU 上跑。
3. 長時間計算脫離 session 啟動，寫 checkpoint，可中斷續跑。
4. 每次中斷都在工單留言：做到哪、從哪裡接。

## C. 驗收（主代理親自做）

1. 讀完整 diff，確認沒改到範圍外的檔案。
2. 從 worker 存下的預測檔，用官方評分程式重算；和回報差超過 0.001 就退回。
3. 搜尋程式碼與 log，確認沒有讀到期末考層、封存層或答案檔。
4. 依門檻判定：

| 結果 | 判定 |
|---|---|
| 達到門檻（評分有隨機性時，兩次都達到） | PASS，成為新的 parent |
| 沒達到 | NEGATIVE，寫進總表 |
| 資料量或訓練量不足以檢驗假說 | 作廢，寫明缺什麼 |
| 單一實驗提升超過約 0.03 | 先查洩漏，再判定 |

5. 照 `templates/report.md` 寫報告。每個數字都要對到一個保存的 log。

## D. 一定要停下來問人的情況

- 要改切分、評分程式、輸出格式或門檻。
- 要讀期末考層或封存層。
- 要用新的外部資料、外部模型或付費服務。
- 驗收標準達不到，或同一個 job 反覆失敗。

不准把沒有驗證到的分數、資料邊界或驗收項目寫成已驗證。
