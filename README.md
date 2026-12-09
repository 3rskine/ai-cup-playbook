<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/English-0969da?style=flat-square" alt="English"></a> <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-d0d7de?style=flat-square" alt="繁體中文"></a></p>

# AI CUP Playbook

*What worked, what failed, and what we'll do differently.*

2026 was my first AI CUP. It felt quite different from training models on my own, but it was fun. Beyond modeling, we had to learn how to choose research directions, design validation, allocate limited time and compute, and decide whether an experiment actually helped.

There isn't much public writing about AI CUP competitions, so I started this repo to document what we got right and wrong, our experimental results, and how we corrected our mistakes. I also want to collect public solutions from strong teams and direct readers to the original authors' projects.

**The long-term goal is to turn these records into a practical, living AI CUP textbook, so future contestants (including ourselves next year) don't have to repeat the same mistakes.** This is only our first year, and not all lessons have been independently validated.

## Results

| Year | Competition | Private rank | Postmortem |
|---|---|---|---|
| 2026 | Go player identification (T1) | 33 / 136 (top 24.3%) | [Writeup](writeups/2026-go/README.md) |
| 2026 | Go rank prediction (T2) | 82 / 175 (top 46.9%) | [Writeup](writeups/2026-go/README.md) |
| 2026 | Solar panel defect detection and root cause analysis (few-shot learning, data generation, VLMs) | **31 / 368 (top 8.4%)** | In preparation |

Ranks are from our team's records. Go was our first competition; we later reached the top 8.4% in the solar panel competition. They are different tasks, so this alone cannot establish which changes caused the improvement. We'll compare them once the solar postmortem is ready.

## The biggest lesson: experiment management

Without strict experiment management, things really do turn into a mess. Set up validation splits, experiment records, model versioning, GPU scheduling, and submission tracking early, before results pile up. Otherwise, if you happen to win, reconstructing your code and results afterward may be the most painful part.

Strict doesn't have to mean cumbersome. We accumulated 79 programmatic checks, and eventually they slowed down every launch. [That experience](writeups/2026-go/README.md#f9-用程式強制規則有效但規則太多) taught us to enforce the important checks rather than keep adding rules.

## Where to start

| Goal | Start here |
|---|---|
| Enter AI CUP for the first time | [The living textbook / Playbook](playbook/README.md) |
| Read what actually worked or failed for us | [2026 Go postmortem](writeups/2026-go/README.md) · [Evidence index](writeups/2026-go/evidence.md) |
| Learn from strong teams' public solutions | [AI CUP solutions index](solutions/README.md) |
| Use coding agents to help run experiments | [Skills guide](skills/README.md) |

The detailed chapters and postmortem are currently in Traditional Chinese.

## A few examples

- Sweeping 4,800 settings gave +0.0055 on tuning but −0.009 on confirmation. [Why?](writeups/2026-go/README.md#f1-在大量設定裡挑最大值把雜訊當成進步)
- An ensemble of 81 prediction files caused promising new directions to be dropped too early. [How to avoid this?](writeups/2026-go/README.md#f3-太早建立大型集成讓新方法都看起來沒用)
- Running the same submission on CPU and GPU changed the ranking in 6 of 1,600 rows. [How to verify reproducibility?](writeups/2026-go/README.md#w5-最終提交可以逐位元重現)

The first two examples are from our internal retrospective and still need public verification against original logs. The third has a public reproduction record. See the individual writeups for the full evidence and limitations.

## Team up

I'll probably enter more AI CUP competitions, or Kaggle competitions that look interesting. If you'd like to team up (and don't mind a beginner), feel free to [open an issue](https://github.com/3rskine/ai-cup-playbook/issues).

Hopefully we'll do better next year. Corrections and contrasting experimental results are welcome.
