<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-0969da?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-d0d7de?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook

*What worked, what failed, and what we'll do differently.*

2026 was my first AI CUP. It felt quite different from training models on my own, but it was fun.

There isn't much public writing about AI CUP, so I started this repo to document what we got right and wrong, our experimental results, and how we corrected mistakes. The long-term goal is to build **a practical AI CUP textbook** so future contestants don't have to repeat those mistakes.

The biggest lesson this year was experiment management. Without strict management, experiments really do turn into a mess. Set up validation splits, experiment tracking, model versioning and compute management before results pile up. Otherwise, if you happen to win, reconstructing everything afterward may be the most painful part.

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
| [Solutions](solutions/README.md) | Public solutions from past teams, linking to original authors |
| [Skills](skills/README.md) | Experiment and research workflows for coding agents |

Detailed chapters and postmortems are currently in Traditional Chinese.

## Team up

I'll probably enter more AI CUP competitions or Kaggle competitions that look interesting. If you'd like to team up (and don't mind a beginner), feel free to [open an issue](https://github.com/3rskine/ai-cup-playbook/issues).
