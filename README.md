<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-0969da?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-d0d7de?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook
*What worked, what failed, and what we'll do differently.*

2026 was my first AI CUP. It felt pretty different from training models on my own, but it was fun, and I'll probably try more Kaggle competitions too. Given that public info on AI CUP is still a bit thin, I started this repo to slowly put together postmortems, experiment results, and fixes for each competition as a record — something people who get into it later can reference. (And please go easy on me, experts.)

After three competitions this year, the thing I learned the most is probably experiment management. Without strict rules, things really do blow up. I later borrowed from the [poteto stack](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md) approach and tried to force as much of the process as possible into code-enforced constraints. Set up the whole system before the data piles up — how to split folds, an experiment index, a paper index, how to manage GPUs with Slurm, etc. Otherwise, when the competition wraps up and you have to clean everything up, you're in for a rough time.

## Results

| Year | Competition | Private rank | Postmortem |
|---|---|---|---|
| 2026 | Go player identification (T1) | 33 / 136 (top 24.3%) | [Writeup](writeups/2026-go/README.md) |
| 2026 | Go rank prediction (T2) | 82 / 175 (top 46.9%) | [Writeup](writeups/2026-go/README.md) |
| 2026 | Solar panel defect detection and root cause analysis (few-shot learning, data generation, VLMs) | **31 / 368 (top 8.4%)** | In preparation |

## Contents

| Directory | Purpose |
|---|---|
| [Playbook](playbook/README.md) | Practical textbook organized by competition stage |
| [Writeups](writeups/) | Experiments, failures and competition postmortems |
| [Solutions](solutions/README.md) | Our notes on why past winning solutions worked |
| [Skills](skills/README.md) | Experiment and research workflows for coding agents |

External links live in this README only. Subdirectories are local notes and don't repeat them. Detailed chapters and postmortems are currently in Traditional Chinese.

## Team up

I'll probably enter more AI CUP competitions or Kaggle competitions that look interesting. If you'd like to team up (and don't mind a beginner), just open an [issue](https://github.com/3rskine/ai-cup-playbook/issues).

## Past winners' repos

Results as each repo's README states them. The last column links to our notes on each one.

| Year | Competition | Result | Repo | Our notes |
|---|---|---|---|---|
| 2026 | Go player identification (T1) | 1st | [bkttt0429/AI_CUP_2026-2](https://github.com/bkttt0429/AI_CUP_2026-2) | [Comparison](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | Go player identification (T1) | 2nd | [fivefive55/aicup2026-go1](https://github.com/fivefive55/aicup2026-go1) | [Comparison](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | Go player identification / rank prediction | 4th / 6th | [AuricTW/aicup2026-go](https://github.com/AuricTW/aicup2026-go) | [Notes](solutions/README.md#aicup2026-go) |
| 2026 | Go player identification (T1) | 6th | [ShawnChiu/ai-cup-gowho](https://github.com/ShawnChiu/ai-cup-gowho) | [Comparison](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | Go player identification (T1) | 21st | [goog-msft-fb-nflx-nvda-aapl/aicup2026-go-task1](https://github.com/goog-msft-fb-nflx-nvda-aapl/aicup2026-go-task1) | [Comparison](solutions/aicup2026-go-t1-comparison.md) |
| 2026 | Go player identification (T1) | 33rd (ours) | [3rskine/AICUP-2026-Go](https://github.com/3rskine/AICUP-2026-Go) | [Comparison](solutions/aicup2026-go-t1-comparison.md) |
| 2025 | Aortic valve detection | 3rd, student division | [lucas6028/AI_CUP_2025_Aortic_Valve_Detection](https://github.com/lucas6028/AI_CUP_2025_Aortic_Valve_Detection) | [Notes](solutions/README.md#ai_cup_2025_aortic_valve_detection) |
| 2025 | Aortic valve detection | 9th / 536 after report review | [archie0732/AICUP-2025-Aortic-Valve-Detection](https://github.com/archie0732/AICUP-2025-Aortic-Valve-Detection) | [Notes](solutions/README.md#aicup-2025-aortic-valve-detection) |
| 2024 | E.SUN RAG with LLMs | Top 8% | [JustinHsu1019/AICUP2024-RAG-LLM](https://github.com/JustinHsu1019/AICUP2024-RAG-LLM) | [Notes](solutions/README.md#aicup2024-rag-llm) |
| 2020 | Chord recognition | 9th | [aisu-programming/Chord-Recognition](https://github.com/aisu-programming/Chord-Recognition) | [Notes](solutions/README.md#chord-recognition) |
| 2019 | Thesis tagging | 1st / 469 | [joshchang1112/AICup2019_Tagging-of-Thesis](https://github.com/joshchang1112/AICup2019_Tagging-of-Thesis) | [Notes](solutions/README.md#aicup2019_tagging-of-thesis) |
