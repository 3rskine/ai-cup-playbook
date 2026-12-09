# AICUP 2026 Go: Player Identification and Rank Prediction

[中文](README.zh-TW.md)

| Task | Goal | Private score | Rank |
|---|---|---:|---:|
| T1 Player identification | Given 1–5 games, find the player among the candidates (top-5, exponential decay scoring) | 0.8509 | 33 / 136 |
| T2 Rank prediction | Given several games by one player, predict their rank (adjacent rank scores e⁻¹) | 0.6266 | 82 / 175 |

Code: [AICUP-2026-Go](https://github.com/3rskine/AICUP-2026-Go). IDs such as T1-04 and ADR-004 refer to our internal experiment log and decision records.

## 1. Final solution

**T1.** Statistical game fingerprints (opening, move sequences, local shapes) solve the old question type (0.979 local). For the new type (1–5 games per question), an ArcFace metric-learning model trained for 50 epochs, fused with a fixed compression-distance (NCD) score. Refit on all folds before submission.

**T2.** Caruana ensemble of 81 models of different types. The strongest inputs are KataGo HumanSL features.

## 2. Results across evaluation layers

| | Local selection | Held-out fold | Public | Private |
|---|---:|---:|---:|---:|
| T1 new type | 0.5524 (confirm) | – | – | – |
| T1 overall | – | – | 0.8485 | 0.8509 |
| T2 | 0.6716 (nested CV) | 0.6144 | 0.6609 | 0.6266 |

## 3. Decision log

Grouped by area. Each entry: what we saw, the evidence, what we decided.

### 3.1 Validation

**Tuning gains were selection bias.**
- Seen: two T1 directions improved on the tuning set.
- Evidence: separate black/white representations went 0.2748 → 0.3047 on tuning (best of 72 settings), then 0.2688 on confirm, 0.001 below baseline (T1-07). Per-game matching reached 0.2803 on tuning (best of 4,800), then 0.2612 on confirm, 0.009 below baseline (T1-08).
- Decision: T1 PASS is judged on confirm only; tuning is only for choosing settings (ADR-004).

**The ensemble score had noise larger than most gains.**
- Evidence: the same 81-model ensemble scored 0.6552 and 0.6675 on two runs of the same command. Across 10 model orders the range was 0.0016 (T2-16).
- Decision: fix the model order; treat gains under +0.003 as noise (ADR-003, ADR-007).

**Local scores did not predict the leaderboard.**
- Evidence: T2 dropped 0.057 from local to held-out fold, rose on Public, dropped again on Private. T1's official score is half old type, half new; if old stays near 0.98, the new type on Public is about 0.72 (estimate), well above our local 0.55. One validation fold also contained handicap ≥ 2 games, which the official test set does not have.
- Decision: use local scores for direction only; probe the official question structure separately.

### 3.2 Features and models

**T1 new type, step by step (confirm score).**

| Step | Change | Confirm |
|---|---|---:|
| Baseline | Official ResNet + triplet | 0.03 (old type) |
| T1-04 | CSLS decoding | 0.257 |
| T1-13 | + NCD compression distance | 0.3052 |
| T1-12 | + PLDA fusion | 0.3291 |
| T1-10 | ArcFace metric learning fused with statistical features | 0.4339 |
| T1-20 | Batch of 64 players × 8 games | 0.4804 |
| T1-22 | Retuned fusion weights | 0.5028 |
| T1-27/29 | 50 epochs + fixed NCD | 0.5524 |

**T2 gains came from features, not models.**
- Evidence: KataGo HumanSL features +0.023, the largest single gain (T2-02). Adding HumanSL training data in four rounds: +0.011, +0.006, +0.0025, +0.0003, so it saturated (T2-03). D4 symmetry on ResNet +0.0001 (T2-10). Removing KataGo/HumanSL members dropped the ensemble from 0.6716 to 0.5812.
- Decision: spend compute on new strength features.

### 3.3 Ensembling

- Evidence: Caruana selection over 81 diverse models gave +0.045, reaching 0.6716 (T2-04). Stacking with LGBM or Ridge was within noise of Caruana (T2-11).
- Decision: keep Caruana.

### 3.4 Data leakage

- Seen: same-player bucket matching was correct on 287 / 287 questions (T2-33).
- Check: with question order blinded, content matching accuracy was 0.0 (T2-34).
- Decision: the gain came from question ID order. Killed.

### 3.5 Operations

A 72-hour audit, read from logs only:

| Loss | Measured |
|---|---|
| GPU state not visible | 30.3 h local and about 33 h remote with no scheduler events |
| GPU idle with nothing queued | about 10 h local |
| Known input defect not fixed | 54.9 h; three runs finished on the wrong input |
| Restarts with zero progress | 12; 7 repeated the same argument, so resume never ran |
| Failures | 313 total: 106 remote (76 with no exception recorded), 62 quota (13 re-dispatched), 46 finished jobs marked failed over one report line, 42 spec errors |

Decision: five fixes, one per loss: pre-launch input checks, a single source for restart commands, a scheduler heartbeat and auto-refill, shard-level resume, and recorded failure causes.

## 4. What did not work

| ID | Direction | Result |
|---|---|---|
| T1-07 | Separate black/white representation | confirm −0.001 |
| T1-08 | Per-game matching | confirm −0.009 |
| T2-11 | LGBM / Ridge stacking | within noise of Caruana |
| T2-12 | Aggressive refit on all folds | held-out 0.6106 vs 0.6144 |
| T2-13 | Temperature calibration | better calibrated, lower score |
| T2-15 | Pseudo-labels | −0.002 to −0.004 |
| T2-20 | HumanSL fine-tune on 3.19% of data, 1 epoch | **invalid, not negative**: too little data to test the idea; redone as T2-20b |

## 5. Open hypotheses

From this competition only. Not yet tested elsewhere.

1. Building the local simulation from the official question structure on day one would have avoided most of the local/leaderboard gap.
2. Most lost time is in scheduling and failure handling, not model speed.
3. Coding agents repeat process mistakes unless the rule is enforced by a check in code. In the other direction, our 79 enforced rules slowed down every launch late in the competition.
