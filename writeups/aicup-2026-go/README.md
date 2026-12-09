# AICUP 2026 Go: Player Identification and Rank Prediction

T1: identify a player from 1–5 games. T2: predict a player's rank from several games.

## Conclusions

1. **Gains on the tuning set were selection bias.** Two directions picked as the best of 72 and of 4,800 settings improved on tuning, then scored 0.001 and 0.009 below baseline on a separate confirm set. We judged results on confirm only after that.
2. **Ensemble noise was larger than most gains.** The same 81-model ensemble, run twice with the same command, scored 0.6552 and 0.6675. Fixing the model order brought the spread across orders down to 0.0016, and we treated gains under +0.003 as noise.
3. **Local scores pointed the right way but did not predict the leaderboard.** For T2 the score fell 0.057 from local CV to a held-out fold. One validation fold also contained game conditions the official test set does not have.
4. **For rank prediction, features beat models.** KataGo HumanSL features gave +0.023, the largest single gain; removing them dropped the ensemble from 0.6716 to 0.5812. Architecture changes gave around +0.0001.
5. **A perfect score was leakage.** One method matched 287 of 287 questions. With the question order blinded it matched none, so the gain came entirely from question ID order.
6. **Too little data makes a result invalid, not negative.** A fine-tune on 3% of the data for one epoch could not test the idea, so we reran it in full instead of dropping the direction.
7. **Most lost time was in operations, not model speed.** A 72-hour log audit found 30 hours where GPU state could not be seen, 10 hours of idle GPU, 12 restarts with zero progress, and 46 finished jobs marked as failed because their report was missing one line.
