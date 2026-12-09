---
name: ml-research-loop
description: Find the next ML competition direction from the current model's errors, then search papers, past competition solutions and other fields for methods that target those errors. Use after an experiment result, when an error block stops improving, or when asked what to try next.
---

# ml-research-loop

Origin: AICUP 2026 Go. Tested in one competition only.

## When to start a round

Only on an event, never on a timer:
1. an experiment returned PASS, NEGATIVE or INVALID, or
2. an error block has not improved for two rounds.

## Step 1: Locate the gap

1. Write the goal beyond the goal: leaderboard target, current best, gap.
2. Recompute the error table from saved per-question predictions. Stratify by the question's form (amount of input per question, number of candidates) and by class. For classification-by-level tasks, include per-level score, zero-score rate and the confusion matrix. Record the file path. Do not copy numbers from earlier summaries.
3. Pick the largest error block.

## Step 2: Search

Cover all three sources each round. They do not overlap.

| Source | What to do |
|---|---|
| Literature | From the most relevant paper, trace backward (what it cites) and forward (who cites it, last 12 months). Skip papers already read. |
| Past competitions | Top solutions of competitions with the same task shape. |
| Other fields | At least one angle outside the domain, tied to a named error. Example: few-shot identity → speaker verification enrollment and score normalization, authorship attribution. Skill levels → IRT, Elo, TrueSkill. |

Mark every search result "unverified" until you open the primary source and check the number. Unverified results may not appear in a ticket's evidence field. Use the field's actual methods and tools, not its vocabulary.

## Step 3: Output

Deliver exactly three things:
1. **Literature table update.** Each row: URL, verified number, verdict. Every "candidate" row ends as one of: ticket opened, not applicable (reason), waiting for resources (what is missing).
2. **At most three ticket drafts**, each passing Phase 1 of `ml-experiment`.
3. **Round summary**: goal beyond the goal, error table path, mapping from each new direction to an error block.

## Not a new direction

- changing only the seed, rerunning, or tuning within noise
- anything chosen by looking at held-out or sealed data
- an idea that "looks good" with no error diagnosis behind it
