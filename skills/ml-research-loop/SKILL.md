---
name: ml-research-loop
description: Find the next ML competition direction from the current model's errors, then search papers and other fields for methods that target them. Use after an experiment result comes in, when an error block stops improving, or when asked "what should we try next".
---

# ml-research-loop：誤差驅動的研究迴圈

## 什麼時候開一輪

只在以下情況開，不靠排程：

1. 任一實驗出結果（PASS、NEGATIVE 或作廢）。
2. 某個誤差區塊連續兩輪沒有改善。

## 一、起點

1. 寫出目標的目標：排行榜目標、目前最佳、差距。
2. 從保存的逐題預測重算誤差表，依題目形式與類別分層。記下檔案路徑，不抄上一輪的摘要數字。
3. 找出最大的誤差區塊。

## 二、搜尋

1. **文獻追蹤**：從目前最相關的論文出發，往回看它引用的方法，往前看近一年引用它的工作。已讀過的不重讀。
2. **比賽解法**：同類型競賽的前幾名解法，每輪至少一個角度。
3. **跨領域**：每輪至少一個非本領域的角度，寫明它對應哪個誤差。例如少樣本身分辨識看語者辨識與作者歸屬，能力分級看 IRT、Elo。
4. 搜尋結果在打開原文、核對數字之前，一律標「未核對」。

## 三、產出

每一輪交出三項：

1. **文獻對照表更新**：每一列有網址、核對過的數字、判定。標為「候選」的列只能變成三種結果之一：開工單、不適用（寫理由）、待資源（寫缺什麼）。
2. **工單草稿**：最多 3 張，每張都要過 `ml-experiment` 的 A 節。
3. **本輪摘要**：目標的目標、誤差表路徑、新方向與誤差的對應。

## 禁止

- 只換 seed、只重跑、在雜訊範圍內調參，不算新方向。
- 用期末考層或封存層選方向。
- 跳過誤差診斷，直接因為想法「看起來有效」就開工。
