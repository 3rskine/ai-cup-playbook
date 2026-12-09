# Machine Learning Playbooks

We keep a record of what we got right and wrong in ML competitions, with the evidence for each, so the next team, or our next attempt, doesn't repeat the same mistakes.

There is one write-up per competition in `writeups/`. Each item states a lesson in one sentence, says whether we got it right or wrong, gives the numbers from our logs, and says what to do next time. The first one is [AICUP 2026 Go](writeups/aicup-2026-go/).

The `skills/` folder holds the instructions we give coding agents such as Claude Code during a competition. To use one, copy its folder into `.claude/skills/` and ask things like "plan the next experiment" or "is this gain real?". `ml` is the main skill. The others cover single experiments, the research loop, and turning rules into code checks.

These lessons come from a small number of competitions, so read them as our current view, not settled truth. If you have evidence against any of them, open an issue. We add a write-up after each competition.

We learned a lot from these:
- [Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook): how to decide whether a change is real
- [The Kaggle Book](https://github.com/PacktPublishing/The-Kaggle-Book): validation design, ensembling, and notebooks for each chapter
- [Kaggle Solutions](https://github.com/faridrashidi/kaggle-solutions) and [Kaggle Past Solutions](https://github.com/EliotAndres/kaggle-past-solutions): winners' write-ups, searchable by competition
- [kaggle-skill](https://github.com/shepsci/kaggle-skill): an agent skill for working with Kaggle itself

中文版：[README.zh-TW.md](README.zh-TW.md)
