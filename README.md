# Machine Learning Playbooks

ML 競賽的做法整理：怎麼設計驗證、怎麼決定哪些實驗值得跑、怎麼用證據決定採用或放棄，以及怎麼讓 coding agent 照這套規則做事。

| 資料夾 | 內容 |
|---|---|
| [`playbooks/`](playbooks/) | 五份手冊：[驗證](playbooks/01-validation.md)、[實驗](playbooks/02-experiments.md)、[agent 協作](playbooks/03-agents.md)、[算力](playbooks/04-compute.md)、[最終交付](playbooks/05-final-submission.md) |
| [`cot/`](cot/) | 真實比賽的決策紀錄，每條照「問題 → 證據 → 決定」寫，數字來自原始實驗紀錄 |
| [`skills/`](skills/) | 給 Claude Code 等 agent 用的 skill：[ml-experiment](skills/ml-experiment/SKILL.md)、[ml-research-loop](skills/ml-research-loop/SKILL.md)、[hardcode-rules](skills/hardcode-rules/SKILL.md) |
| [`templates/`](templates/) | [工單](templates/ticket.md)與[報告](templates/report.md)範本 |

## 使用 skill

把 `skills/` 底下的資料夾複製到專案的 `.claude/skills/`，或使用者層的 `~/.claude/skills/`。

## 更新

每場比賽結束後更新：補上該場的決策紀錄，並把新學到的規則寫回手冊與 skill。
