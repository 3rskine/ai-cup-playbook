# AICUP 2026 Go: Player Identification and Rank Prediction

- **Type:** sequence data (Go game records); few-shot identification (T1) and ordinal classification (T2)
- **Evaluation:** T1 top-5 with exponential decay; T2 exact rank = 1, adjacent rank = e⁻¹, else 0
- **Data:** official game records, plus external games from Fox, OGS and NNGS
- **Code:** [AICUP-2026-Go](https://github.com/3rskine/AICUP-2026-Go)

Each item opens with a one-line summary, says whether we got it right or wrong, gives the evidence from our logs, then what to do next time. IDs such as T1-07 refer to our experiment log.

## Validation

**1. Gains on a tuning set can be selection bias. Judge on a set you did not tune on.** *(wrong first, then fixed)*
- Two T1 directions picked as the best of 72 and of 4,800 settings improved on tuning, then scored 0.001 and 0.009 below baseline on a separate confirm set (T1-07, T1-08).
- Next time: split tuning and confirm from day one and score confirm once per candidate. The [Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook#determining-whether-to-adopt-a-training-pipeline-change-or-hyperparameter-configuration) calls this *study variance*: variation caused by the selection procedure itself.

**2. Measure the noise of your own pipeline before trusting a gain.** *(right)*
- The same 81-model ensemble, run twice with one command, scored 0.6552 and 0.6675. Fixing the model order cut the spread across orders to 0.0016. We then set +0.003 as the minimum gain and judged with the paired difference on the same questions.
- Next time: do this before the first experiment. The tuning playbook recommends rerunning the best trial N times to measure *trial variance* before adopting a change.

**3. A threshold is only useful if you apply the one you wrote down.** *(wrong)*
- One T1 candidate scored 0.5578 on confirm. The pre-registered bar was baseline + 0.01 = 0.5624, so it failed. Our scoring record compared it against +0.005 instead; we caught it and corrected the verdict to NEGATIVE.
- Next time: put the threshold in code that outputs PASS or FAIL. Do not compare by eye.

**4. Local scores pointed the right way but did not predict the leaderboard.** *(wrong)*
- T2 lost 0.057 going from local CV to a held-out fold. For T1, our local simulation of the new question type gave 0.55; the public score implies about 0.72 on that type (an estimate). One validation fold also contained handicap ≥ 2 games, which the official test set does not have.
- Next time: compare the official test structure with local validation in week one. [The Kaggle Book](https://github.com/PacktPublishing/The-Kaggle-Book) (ch. 6, *Designing Good Validation*) uses adversarial validation for this: train a classifier to tell train rows from test rows, and if it succeeds, your validation does not match the test.

## Modeling

**5. For rank prediction, features beat models.** *(right, found late)*
- KataGo HumanSL features gave +0.023, our largest single gain (T2-02). Removing them dropped the ensemble from 0.6716 to 0.5812. ResNet with D4 symmetry gave +0.0001 (T2-10). Adding more HumanSL training data saturated: +0.011, +0.006, +0.0025, +0.0003 (T2-03).
- Next time: try a strong domain model's outputs as features before spending GPU time on architectures.

**6. For few-shot identification, simple distances stacked well with metric learning.** *(right)*
- T1 new-type confirm scores: CSLS decoding 0.257 → + compression distance (NCD) 0.3052 → + PLDA 0.3291 → ArcFace fused with statistical features 0.4339 → 64 players × 8 games per batch 0.4804 → 50 epochs + fixed NCD 0.5524.
- Next time: start with the cheap distances. They stayed useful inside the final fusion.

**7. Caruana selection over many diverse models was enough; stacking added nothing.** *(right)*
- Caruana over 81 models gave +0.045 (T2-04). LGBM and Ridge stacking were within noise of it (T2-11). Temperature calibration made probabilities better calibrated but lowered the score (T2-13). Pseudo-labels cost 0.002 to 0.004 (T2-15).

## Data integrity

**8. If a result looks perfect, run a control that removes only the suspect signal.** *(right)*
- Same-player matching was correct on 287 of 287 questions (T2-33). With question order blinded, it matched none (T2-34). The gain came entirely from question ID order, so we dropped it.

**9. Too little data makes a result invalid, not negative.** *(right)*
- A HumanSL fine-tune on 3.19% of the data for one epoch could not test the idea. We marked it INVALID and reran it in full (T2-20, T2-20b), instead of recording the direction as a failure.

## Operations

**10. Most lost time was in scheduling and failure handling, not model speed.** *(wrong)*
- A 72-hour audit, from logs only, found:
  - 30.3 h where local GPU state could not be seen, and about 10 h of idle GPU;
  - a known input defect left unfixed for 54.9 h, during which three runs finished on the wrong input;
  - 12 restarts with zero progress, 7 of them because the restart command repeated the same argument;
  - 46 finished jobs marked failed over one missing report line.
- Next time: check inputs before launch, keep one stored restart command per job, use a scheduler heartbeat, resume per shard, and record the exception for every failure.

**11. Coding agents repeat process mistakes unless a check in code stops them. Too many checks also slow you down.** *(both)*
- We enforced 79 rules in CI and job-launch gates, for example rejecting tickets with no numeric threshold and refusing backprop jobs on CPU. Late in the competition, launches passed through so many gates that they slowed us down.
- Next time: add a check only for a mistake that has actually happened.

## Final submission

**12. Refit on all data only after every choice is frozen.** *(right)*
- We froze methods and epochs on the selection folds, then refit on all folds with no further selection. The tuning playbook notes that folding validation into training is only appropriate for a one-time workload, such as a competition.
