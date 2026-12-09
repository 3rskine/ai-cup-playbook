<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-0969da?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-d0d7de?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook

*What worked, what failed, and what we'll do differently.*

2026 was my first AI CUP, and it felt very different from training models on my own. Fun, though. There isn't much public writing about these competitions, so I started this repo to record what we got right and wrong in each one. Repos from past award-winning teams are listed at the bottom.

## Results

| Year | Competition | Private rank |
|---|---|---|
| 2026 | Go player identification (T1) | 33 / 136 (top 24.3%) |
| 2026 | Go rank prediction (T2) | 82 / 175 (top 46.9%) |
| 2026 | Solar panel defect detection and root cause analysis (few-shot, data generation, VLMs) | **31 / 368 (top 8%)** |

Go was our first AI CUP: T1 landed near the front, T2 in the middle. We wrote up what went wrong, took the adjusted approach into the solar panel competition, and reached the top 8%. The full Go postmortem (in Chinese) is in [writeups/2026-go](writeups/2026-go/README.md); the solar one isn't written yet.

## The one thing I learned most

Experiment management. Without hard rules, experiments turn into a mess by the end. Set strict rules early, before results pile up. Otherwise, if you do win, cleaning it all up afterwards is the worst part.

## What we learned from the Go competition

Seen in one competition so far. Each link jumps to that section of the postmortem.

**Reading the problem**
- Look for a strong existing model in the domain first. Using KataGo's human-play model (HumanSL) as features gave T2 +0.023, our biggest single gain; changing the architecture gave +0.0001. [W1](writeups/2026-go/README.md#w1-用領域基礎模型的輸出當特徵)
- Order work by expected gain, not by how fast it returns. We ran 12 data-overlap probes, mostly with zero hits, while merging questions by player, already measured at +0.031, waited for a GPU. [F5](writeups/2026-go/README.md#f5-低回報的探針開太多延後了已知的大槓桿)

**Data and validation**
- Build local validation to match the official test set. T2 scored 0.6716 locally and 0.6266 on private; one validation fold had handicap ≥ 2 games that the test set never had. [F6](writeups/2026-go/README.md#f6-本地驗證和官方測試不一致太晚才發現)
- The more settings you sweep, the less the best one means. 72 configs: +0.030 on tuning, −0.001 on confirm. 4,800 configs: +0.0055, then −0.009. Give the confirm set only a few pre-chosen candidates, and touch the final holdout once. [F1](writeups/2026-go/README.md#f1-在大量設定裡挑最大值把雜訊當成進步)
- Measure noise first, then put the threshold in code. The same command gave 0.6552 and 0.6675 on two runs, and one threshold checked by eye was compared wrong. [W2](writeups/2026-go/README.md#w2-先量評分管線的雜訊再訂門檻), [F2](writeups/2026-go/README.md#f2-門檻寫好了卻用錯)
- If it's too good, look for a leak. A method scored 287 / 287; with question order blinded it scored 0. [W3](writeups/2026-go/README.md#w3-結果好到不合理時跑一個只拿掉可疑訊號的對照)

**Models**
- Feed the main model all the data first. HumanSL features used only the first 64 moves, and an 81-model ensemble sat on top of that. [F4](writeups/2026-go/README.md#f4-主力模型的地基太薄卻花力氣在上面疊東西)
- Compare new methods with the best single model, not a big ensemble. The ensemble beat the best single model by only 0.016 (95% CI [−0.006, +0.037]), yet five new directions were dropped because they didn't improve it; one, HMoE, beat its own baseline by 0.011. [F3](writeups/2026-go/README.md#f3-太早建立大型集成讓新方法都看起來沒用)
- Few-shot identification: T1 went from 0.257 to 0.5524 on the confirm set, and cheap compression distance (NCD) still helped in the final blend. [W4](writeups/2026-go/README.md#w4-少樣本辨識便宜的距離和度量學習疊加)

**Experiments and compute**
- A negative pilot only lowers priority. A fine-tune on 3.19% of the data for one epoch was marked invalid, not negative. [W6](writeups/2026-go/README.md#w6-負結果與作廢結果都記錄下來)
- Most time went outside the model. In a 72-hour log audit, the GPUs ran unseen for 30.3 hours and a known input bug sat for 54.9 hours. [F7](writeups/2026-go/README.md#f7-時間大多耗在模型以外)
- Rules enforced by code helped, but 79 of them slowed every launch. Add one when the same mistake happens twice. [F9](writeups/2026-go/README.md#f9-用程式強制規則有效但規則太多)

**Submission**
- Keep one record of the final submission. Two T2 documents disagreed about what was submitted. [F8](writeups/2026-go/README.md#f8-最終提交的文件彼此矛盾)
- The same model on CPU and GPU ordered 6 of 1,600 rows differently. Rerun from a clean clone and compare SHA-256 before submitting. [W5](writeups/2026-go/README.md#w5-最終提交可以逐位元重現)

The same lessons by competition stage are in the [playbook](playbook/README.md) (Chinese). Versions for coding agents like Claude Code: [ml](skills/ml/SKILL.md), [ml-experiment](skills/ml-experiment/SKILL.md), [ml-research-loop](skills/ml-research-loop/SKILL.md), [hardcode-rules](skills/hardcode-rules/SKILL.md); copy a folder into `.claude/skills/`.

## Team up

I'll probably enter more AI CUP competitions, and Kaggle ones that look interesting. If you'd like to team up (and don't mind), open an issue.

## Past winners' repos

Results as each repo's README states them.

| Year | Competition | Result | Repo |
|---|---|---|---|
| 2026 | Go player identification / rank prediction | 4th / 6th | [AuricTW/aicup2026-go](https://github.com/AuricTW/aicup2026-go) |
| 2025 | Aortic valve detection | 3rd, student division | [lucas6028/AI_CUP_2025_Aortic_Valve_Detection](https://github.com/lucas6028/AI_CUP_2025_Aortic_Valve_Detection) |
| 2025 | Aortic valve detection | Honorable mention | [archie0732/AICUP-2025-Aortic-Valve-Detection](https://github.com/archie0732/AICUP-2025-Aortic-Valve-Detection) |
| 2024 | E.SUN RAG with LLMs | Top 8% | [JustinHsu1019/AICUP2024-RAG-LLM](https://github.com/JustinHsu1019/AICUP2024-RAG-LLM) |
| 2020 | Chord recognition | 9th | [aisu-programming/Chord-Recognition](https://github.com/aisu-programming/Chord-Recognition) |
| 2019 | Thesis tagging | 1st | [joshchang1112/AICup2019_Tagging-of-Thesis](https://github.com/joshchang1112/AICup2019_Tagging-of-Thesis) |
