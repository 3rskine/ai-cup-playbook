# Machine Learning Playbooks

[English](README.md)

我們參加過的 ML 競賽紀錄，以及執行比賽時使用的 agent skill。

| 資料夾 | 給誰看 | 內容 |
|---|---|---|
| [`writeups/`](writeups/) | 人 | 每場比賽一份：最終方案、成績、附證據的決策紀錄、沒用的方向、待驗證的假設 |
| [`skills/`](skills/) | coding agent | 執行實驗、找下一個方向、把規則寫成程式檢查的流程 |

## 比賽紀錄

| 比賽 | 年份 | Private 名次 |
|---|---|---|
| [AICUP 2026 圍棋](writeups/aicup-2026-go/README.zh-TW.md) | 2026 | T1 33／136、T2 82／175 |

## Skills

[`ml-experiment`](skills/ml-experiment/SKILL.md) · [`ml-research-loop`](skills/ml-research-loop/SKILL.md) · [`hardcode-rules`](skills/hardcode-rules/SKILL.md)

把 skill 資料夾複製到專案的 `.claude/skills/` 或 `~/.claude/skills/`。

## 狀態

規則只來自一場比賽，在其他比賽證實之前都是假設。每場比賽結束後新增一份紀錄，並依證實或推翻的結果更新 skill。
