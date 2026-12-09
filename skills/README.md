# Coding Agent Skills

這裡是實戰教科書的執行工具，不是另一份教科書。參賽者可以先讀 [Playbook](../playbook/README.md) 了解原因，再使用 skill 協助完成實驗。各 skill 可獨立複製使用，保留其執行所需的本地 references。

| Skill | 用途 |
|---|---|
| [ml](ml/SKILL.md) | 完整 ML 競賽與實驗工作流程 |
| [ml-experiment](ml-experiment/SKILL.md) | 單一實驗設計、執行與報告 |
| [ml-research-loop](ml-research-loop/SKILL.md) | 研究迴圈與方向探索 |
| [hardcode-rules](hardcode-rules/SKILL.md) | 將必要規則落實成程式檢查 |

例如 Claude Code 可將相應 skill 資料夾複製到專案的 `.claude/skills/`，再要求它規劃下一個實驗、檢查公平比較或核對增益。正式開跑前仍要確認當屆競賽規則、算力與提交權限。

## 原則

防洩漏、評分正確、資料與權重版本、真實執行及輸出驗證屬必要檢查；其他研究策略依任務、證據與時間調整。歷史案例不應自動變成硬性閘門。

`ml/references/lessons.md` 是供 agent 辨識失效模式的舊案例資料，仍有未核對的內部紀錄，不能視為本教科書已驗證的結論。對外引用以 [writeups/](../writeups/) 及其證據索引為主。
