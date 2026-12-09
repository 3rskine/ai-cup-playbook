# 2026 圍棋復盤：證據索引

對應 [賽後復盤](README.md) 的 W1–W6、F1–F9。這不是新的實驗結果。下表區分可直接閱讀的公開程式／紀錄與仍需查找的內部原始日誌；公開程式存在不代表歷史數字已被重跑確認。

原始競賽 repo：[AICUP-2026-Go](https://github.com/3rskine/AICUP-2026-Go)。

| 案例 | 內部紀錄（依復盤） | 公開證據或核對入口 | 尚需補充 |
|---|---|---|---|
| W1 領域模型 | T2-02、T2-10 | [T2 README](https://github.com/3rskine/AICUP-2026-Go/blob/main/task2/README.md)（方法背景） | 原始消融、同條件分數、移除成員範圍 |
| W2 評分波動 | T2-16、ADR-003、ADR-007 | [提交程式](https://github.com/3rskine/AICUP-2026-Go/blob/main/task2/pipeline/make_submission.py)（固定 pool 順序與 seed） | 修正前後重跑日誌、10 種順序的比較條件 |
| W3 順序洩漏 | T2-33、T2-34 | 未找到公開原始對照 | 盲化程式及評分日誌 |
| W4 T1 分數歷程 | T1-04/13/12/10/20/22/27/29 | [T1 評估程式](https://github.com/3rskine/AICUP-2026-Go/tree/main/task1/eval)、[最終推論](https://github.com/3rskine/AICUP-2026-Go/blob/main/task1/infer/README_final.md)（現有設定） | 每一步的評估集版本、配置與原始分數；NCD 獨立消融 |
| W5 提交重現 | 2026-12-08 重跑 | [T1 最終推論與 SHA-256](https://github.com/3rskine/AICUP-2026-Go/blob/main/task1/infer/README_final.md)、[Release](https://github.com/3rskine/AICUP-2026-Go/releases/tag/t1-final-v1) | 公開紀錄支持；本次未另行重跑，非端到端訓練重現 |
| W6 縮水實驗 | T2-20、T2-20b | 未找到公開原始對照 | 抽樣、epoch、完整重跑結果 |
| F1 多重比較 | T1-07、T1-08、T2-31、ADR-004 | [T2 巢狀 CV 程式](https://github.com/3rskine/AICUP-2026-Go/blob/main/task2/pipeline/make_submission.py)（目前實作） | 搜尋結果、確認集日誌與候選選擇範圍 |
| F2 門檻比錯 | T1 候選，復盤未列 ID | 未找到公開原始對照 | 事前門檻與更正紀錄 |
| F3 大型集成 | T2-31、20、24b、44–46 | [T2 README](https://github.com/3rskine/AICUP-2026-Go/blob/main/task2/README.md)（81 個預測檔的交付） | 信賴區間、五條路線的配對差、HMoE 對照 |
| F4 地基不足 | T2-02、T2-20 | 未找到公開原始對照 | 特徵抽取範圍、訓練曲線、資料量對照 |
| F5 低回報探針 | OV-01～OV-12 | 未找到公開原始對照 | oracle 計算、排程紀錄；與合法可部署方法區分 |
| F6 驗證偏差 | 復盤未列 ID | [切分與配置](https://github.com/3rskine/AICUP-2026-Go/blob/main/configs/FINAL_CONFIG.md)（需留意 F8 文件差異） | 原始各折分布、評估版本、官方題型依據 |
| F7 工程損失 | 72 小時審計 | 未找到公開原始日誌 | GPU／job 日誌、事件時間及修正後對照 |
| F8 提交文件矛盾 | 最終提交文件 | [FINAL_CONFIG.md](https://github.com/3rskine/AICUP-2026-Go/blob/main/configs/FINAL_CONFIG.md)、[T2 README](https://github.com/3rskine/AICUP-2026-Go/blob/main/task2/README.md) | 兩份描述曾互相矛盾；待以實際上傳檔、commit、hash 對帳 |
| F9 規則過多 | 79 條檢查的復盤統計 | [舊失效模式紀錄](../../skills/ml/references/lessons.md)（背景） | 實際規則列表、誤攔及啟動成本 |

**補證據時：** 優先附原始實驗 ID、固定 commit／log、資料切分與評分版本、實測輸出及對照；無法公開時說明限制。不要把事後推測、oracle 上限或不同評估集的分數當成實測增益。

[返回復盤](README.md)
