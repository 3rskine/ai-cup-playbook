# AICUP 2026 Go: Player Identification and Rank Prediction

- **Type:** sequence data (game records); few-shot identification and ordinal classification
- **Code:** [AICUP-2026-Go](https://github.com/3rskine/AICUP-2026-Go)

Each pattern below has the same shape: **when** the situation arises, the **signal** that shows it, what to **do**, and **what happened to us**.

## Experiment process

### 1. Choosing and judging on the same data
- **When:** you pick the best of many settings on one set and report it on the same set.
- **Signal:** the gain grows with the number of settings you tried.
- **Do:** split a tuning set from a confirm set. Tune freely; score confirm once per candidate. Only confirm decides. The [Tuning Playbook](https://github.com/google-research/tuning_playbook#determining-whether-to-adopt-a-training-pipeline-change-or-hyperparameter-configuration) calls this study variance.
- **What happened:** we got this wrong first. Two directions that looked better on tuning were worse on confirm.

### 2. Gains smaller than the pipeline's own noise
- **When:** before trusting any gain.
- **Signal:** the same command gives different results on rerun.
- **Do:** rerun the baseline several times, remove avoidable randomness (fixed order, fixed seeds), and set the minimum gain above the remaining spread. Compare candidates with the paired difference on the same questions, not two independent scores.
- **What happened:** we got this right. Our ensemble changed between identical runs until we fixed the model order.

### 3. A threshold applied by eye
- **When:** a pre-registered threshold is checked by a person.
- **Signal:** a verdict says "close to passing".
- **Do:** write the threshold in code that returns PASS or FAIL.
- **What happened:** we got this wrong. One verdict was checked against the wrong threshold and had to be corrected afterwards.

### 4. Comparing two options unfairly
- **When:** a new idea is compared with the current best.
- **Signal:** the two runs differ in more than one setting, or only one side was tuned.
- **Do:** start from the current best result, change one factor, and write the falsifying number before the run. If other settings interact with that factor, tune them for both sides. The [Tuning Playbook](https://github.com/google-research/tuning_playbook#identifying-scientific-nuisance-and-fixed-hyperparameters) calls these scientific, nuisance and fixed hyperparameters.
- **What happened:** we got this right. Every experiment named its parent, its one changed factor and its threshold.

### 5. Results that are not written down
- **When:** many experiments run in parallel, by people and agents.
- **Do:** keep one experiment log with a row for every run, including failures: the parent, the change, the verdict, and where the logs are. The [Tuning Playbook](https://github.com/google-research/tuning_playbook#setting-up-experiment-tracking) puts it plainly: "Untracked experiments might as well not exist."
- **What happened:** we got this right. Negative rows stopped us from repeating directions that had already failed.

### 6. Local validation that does not match the test
- **When:** the test set is built differently from your validation (question format, candidate pool, subgroups).
- **Signal:** local and leaderboard move in the same direction but by different amounts.
- **Do:** in week one, compare the test structure with your validation, and run adversarial validation ([The Kaggle Book](https://github.com/PacktPublishing/The-Kaggle-Book), ch. 6). Remove conditions from validation that the test does not contain. Before each submission, write down the score your validation predicts; a large gap points to leakage, a validation/test mismatch, or a bug ([kaggle-skill, competition operations](https://github.com/shepsci/kaggle-skill/blob/main/skills/kaggle/modules/competitions/references/competition-operations.md)).
- **What happened:** we got this wrong. Our simulation of the new question type was harder than the real one, and one fold contained game conditions the test did not have.

## Modeling

### 7. Spending effort on architecture before features
- **When:** a strong domain model exists, such as a game engine or a pretrained network.
- **Signal:** architecture changes give gains within noise.
- **Do:** read the top write-ups of past competitions with the same task shape ([Kaggle Solutions](https://kaggle.farid.one/) indexes them by competition). Use the domain model's outputs as features first. Add training data in steps and stop when the gain flattens.
- **What happened:** we found this late. Engine features were our largest gain; architecture changes did almost nothing.

### 8. Few-shot identification
- **When:** each query gives only a handful of samples per identity.
- **Do:** start with cheap distances (compression distance, statistical fingerprints, score normalization such as CSLS or PLDA), then add metric learning (ArcFace) and fuse the two. Tune how many identities and samples go in each batch.
- **What happened:** we got this right. The cheap distances stayed useful in the final fusion.

### 9. Ensembling many diverse models
- **When:** you have many models of different types.
- **Do:** use greedy forward selection (Caruana) first. Add stacking or calibration only if it beats noise.
- **What happened:** we got this right. Stacking, calibration and pseudo-labels did not help.

## Data integrity

### 10. A result that looks perfect
- **When:** one change gives a gain far larger than anything before it.
- **Do:** design a control that removes only the suspect signal, such as shuffling IDs or blinding order, and rerun.
- **What happened:** we got this right. A near-perfect matcher dropped to nothing once question order was blinded. It had learned the ID order.

### 11. An experiment too small to test its idea
- **When:** a run uses a small fraction of the data or very few epochs.
- **Do:** mark it INVALID, not NEGATIVE, and rerun it at full size before dropping the direction.
- **What happened:** we got this right. A fine-tune on a tiny slice was rerun in full instead of being recorded as a failure.

## Operations

### 12. Time lost outside the model
- **When:** experiments fall behind and nobody knows why.
- **Do:** audit wall-clock time from logs. Then fix in this order: check inputs before launch, keep one stored restart command per job, add a scheduler heartbeat, resume per shard, and record the exception for every failure.
- **What happened:** we got this wrong. Most lost time was invisible GPU state, idle GPUs, restarts that never resumed, and finished jobs marked failed over a missing report line.

### 13. Process rules for coding agents
- **When:** an agent repeats the same process mistake.
- **Do:** turn the rule into a check in code (CI, a dispatch entry, a launch gate) with a test that fails. Add a check only for a mistake that has actually happened.
- **What happened:** both. We relied on dozens of such checks, and late in the competition there were so many gates that every launch slowed down.

## Final submission

### 14. Refitting on all data
- **When:** the last days before submission.
- **Do:** freeze every choice (method, epochs) on the selection data first, then refit on all data with no further selection. The Tuning Playbook notes this only suits one-time workloads such as competitions.
- **What happened:** we got this right.
