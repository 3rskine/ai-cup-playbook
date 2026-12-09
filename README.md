<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-0969da?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-d0d7de?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook

*What worked, what failed, and what we'll do differently.*

2026 was my first AI CUP, and it felt very different from training models on my own. It was a lot of fun, though. There still isn't much public writing about these competitions, so this repo records what we got right and wrong in each one. I'm also collecting public repos from past award-winning teams so they're easier to find.

## Results

| Year | Competition | Private rank | Write-up |
|---|---|---|---|
| 2026 | Go player identification (T1) | 33 / 136 (top 24.3%) | [2026 Go](writeups/2026-go/README.md) |
| 2026 | Go rank prediction (T2) | 82 / 175 (top 46.9%) | same |
| 2026 | Solar panel defect detection and root cause analysis (few-shot, data generation, VLMs) | **31 / 368 (top 8%)** | in progress |

Go was our first AI CUP: T1 landed near the front, T2 in the middle. We wrote a postmortem of what went wrong, took the adjusted approach into the solar panel competition, and reached the top 8%.

## Past winners' repos

Solutions published by other teams. Results are as each repo states them; we haven't verified them. Found by GitHub search so far, more to come.

| Year | Competition | Result (as stated in the repo) | Repo |
|---|---|---|---|
| 2026 | Go player identification / rank prediction | 4th / 6th | [AuricTW/aicup2026-go](https://github.com/AuricTW/aicup2026-go) |
| 2025 | Aortic valve detection in cardiac CT | 3rd place, student ranking award | [lucas6028/AI_CUP_2025_Aortic_Valve_Detection](https://github.com/lucas6028/AI_CUP_2025_Aortic_Valve_Detection) |
| 2025 | Aortic valve detection in cardiac CT | Honorable mention | [archie0732/AICUP-2025-Aortic-Valve-Detection](https://github.com/archie0732/AICUP-2025-Aortic-Valve-Detection) |
| 2024 | E.SUN RAG with LLMs | Top 8% award | [JustinHsu1019/AICUP2024-RAG-LLM](https://github.com/JustinHsu1019/AICUP2024-RAG-LLM) |
| 2020 | Chord recognition | 9th | [aisu-programming/Chord-Recognition](https://github.com/aisu-programming/Chord-Recognition) |
| 2019 | Tagging of thesis | 1st | [joshchang1112/AICup2019_Tagging-of-Thesis](https://github.com/joshchang1112/AICup2019_Tagging-of-Thesis) |

## The one thing I learned most

Experiment management. Without hard rules, experiments turn into a mess by the end. Set strict rules early, before results pile up. Otherwise, if you do win, cleaning it all up afterwards is the most painful part.

## Contents

- **[Writeups](writeups/)**: experiments, results and the postmortem for each competition
- **[Playbook](playbook/)**: lessons from the postmortems, grouped by competition stage, revised when later evidence overturns them
- **[Skills](skills/)**: the same lessons as workflows for coding agents such as Claude Code; copy a folder into `.claude/skills/`

The write-ups and playbook are in Traditional Chinese.

## Team up

I'll probably enter more AI CUP competitions, and Kaggle ones that look interesting. If you'd like to team up (and don't mind), open an issue.
