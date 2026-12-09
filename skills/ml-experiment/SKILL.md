---
name: ml-experiment
description: Plan, run and verify one ML competition experiment. Use when proposing, dispatching, executing or reviewing an experiment, or when a worker or subagent reports a score. Covers the ticket, the run, the verdict and the report.
---

# ml-experiment

One experiment, from proposal to verdict. The four phases below are mutually exclusive and run in order. Do not start a phase until the previous one is complete.

Origin: rules used in AICUP 2026 Go (see `writeups/aicup-2026-go`). They are tested in one competition only. When a rule here conflicts with the user's instructions, the user wins.

## Phase 1: Before the run (proposal)

Refuse to start until every item exists in writing. If an item is missing, stop and report which one. Do not invent a contract.

1. **Check history.** Read the project's experiment log. If the direction is already NEGATIVE, state what is materially different this time, or do not run it.
2. **Name the target error.** Recompute the error table from saved per-question predictions, not from an earlier summary. Name the error block this experiment targets and the file path of the table.
3. **Grade it.** G1 targets the main observed error. G2 supports it indirectly. G3 targets a secondary error. G4 has no clear link. The grade is about the error's importance, not a predicted gain. Give free hardware to the highest grade first.
4. **Fill the ticket** (`assets/ticket.md`):
   - hypothesis: doing X improves Y because Z
   - parent: the best promoted result for this task and metric
   - single changed factor: exactly one
   - falsifier: a number, and the scoring command
   - data: selection layer only (see Phase 3)
   - primary source: paper and official code; if reproducing code, the commit and a tolerance fixed in advance
   - resources: GPU or CPU, VRAM estimate, batch size, workers, precision, data format, time estimate
   - resume plan: where checkpoints go and how to continue after interruption
5. **Fix the threshold now.** It may not change after the run starts. Default: paired-difference SE on the same questions, `d_i = new_i − parent_i`, `SE = sd(d)/√n`, threshold `max(0.005, 2.8 × SE)`. Never use the single-model SE; it is about ten times larger.
6. **Add a row** to the experiment log before running.

## Phase 2: During the run (execution)

- Workers write only inside their own folder: code, data, results, logs, predictions.
- Training with backprop runs on GPU only. If the GPU is busy, queue. Never fall back to CPU.
- Launch long jobs detached. Write checkpoints. Do not keep an agent alive just to wait.
- On every interruption, comment on the ticket: what is done, where to resume.
- Before launching, check inputs exist and are non-empty, and dry-run argument parsing of the exact restart command.

## Phase 3: After the run (verdict)

A worker's report is a claim, not evidence. The main agent does all of the following itself.

1. Read the full diff. Reject changes outside the worker's folder.
2. Rescore from the saved prediction files with the official scorer. If the result differs from the report by more than 0.001, send it back.
3. Search code and logs for held-out or sealed data paths, answer files, test labels. If found, stop and report; the result is void.
4. If the scorer is random, run it twice; both runs must pass.
5. Decide:

| Result | Verdict |
|---|---|
| Meets the threshold | PASS; becomes the new parent |
| Misses the threshold | NEGATIVE; record it |
| Data or training too small to test the hypothesis | INVALID, not NEGATIVE; state what is missing |
| Gain above ~0.03 from one change | Suspect leakage; design a control that removes only the suspect signal before any verdict |

Data layers:
- **Selection layer**: choose methods, tune, pick checkpoints. Any number of looks.
- **Held-out layer**: scored once by the integrator after the method is fixed. Never used to compare methods.
- **Sealed layer**: never read. Only added in a final refit, if at all.

When tuning and confirm sets exist, PASS is decided on confirm only. Tuning is for choosing settings.

## Phase 4: Report

Use `assets/report.md`. Every number must trace to a saved log. Never pick the best of repeated runs with the same score you report.

Required sections: conclusion (baseline, result, delta, verdict), acceptance table with evidence paths, rescoring commands, deviations (or "none"), what was not verified, follow-ups.

## Stop and ask the user when

- a split, scorer, output format or threshold would change
- held-out or sealed data would be read
- new external data, an external model or a paid service is needed
- an acceptance criterion cannot be met, or the same job fails repeatedly

Never call something verified when its score, data boundary or acceptance check was not verified.
