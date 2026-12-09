# Template：直式管線流程圖（Mermaid `flowchart TD`）

何時用：管線或架構有變動、要向使用者說明多階段流程、或 check-in 需要呈現決策路徑時。只更新一個數字、沒有流程變化時不需要。

設計規範（若環境裝有 `vertical-flowchart-architect` skill，可一併參考）：純文字 Mermaid、直式瀑布流、階段分區、語義形狀、節制的 emoji 與配色。以下是適用於本 skill 的濃縮版。

## 設計規範

**版面**
- 頂層一律 `flowchart TD`，不用 `LR`（窄螢幕與側邊預覽會橫向溢出）。
- 每個階段一個 `subgraph`，標題格式 `"1️⃣ 階段一：名稱 (Stage 1: Name)"`。
- **扁平化**：不在 `subgraph` 裡嵌套 `subgraph`，否則 Dagre 引擎會產生繞外框的長線。
- **單脊椎**：跨階段的連線，一律從上一階段的出口節點接到下一階段的入口節點，寫在所有 `subgraph` 之後。
- 避免階段之間的回溯箭頭。迴圈用終點膠囊註明「回到階段 N」，不畫回頭線。
- 容器內寫成 Input → Process → Output：`[/輸入/]` → `["處理"]` → `[("產出")]`。

**形狀語義**

| 語法 | 形狀 | 語義 |
|---|---|---|
| `id{"問題"}` | 菱形 | 條件分流與決策閘門 |
| `id["動作"]` | 矩形 | 具體處理模組 |
| `id(["里程碑"])` | 膠囊 | 起點、終點、達標、停止 |
| `id[("製品")]` | 圓柱 | 持久儲存：帳本、資源池、baseline |
| `id[/"輸入"/]` | 平行四邊形 | 外部輸入與設定 |

**文字**
- 節點文字含括號、引號、特殊符號時，用雙引號包住整段，例如 `A["切分 (3 折)"]`。
- 換行用 `<br/>`，每行約 15 字以內，最多 2 行。
- 節點標題用「動詞 + 受詞」。

**分流與對稱**
- 條件邊要標籤：`-->|✅ PASS|`、`-->|❌ FAIL|`。
- 左右並行分流時，失敗各自往外側、通過往中央匯合，宣告順序是左側「先 FAIL 後 PASS」、右側「先 PASS 後 FAIL」。這樣連線較不易交叉。
- 多對一匯聚用 `A & B --> C`。

**Emoji：三用三不用**
- 用在：階段編號（1️⃣ 2️⃣ …）、邊的 ✅/❌ 判定、里程碑與停止節點（🏆 🎉 🚀 🛑）。
- 不用在：一般處理矩形、圓柱儲存節點、菱形決策節點的內文。
- 分級（重大 / 小增益 / 噪音）這類不是二元的分流，邊標籤用純文字，不放 emoji。

**配色（深色模式）**：在圖的底部定義 `classDef`，再用 `class` 指派。

| 樣式 | 用在 |
|---|---|
| `default` | 一般處理模組 |
| `gateStyle`（琥珀邊） | 決策菱形 |
| `passStyle`（翡翠綠邊） | 達標里程碑、最終產出 |
| `haltStyle`（玫瑰紅邊） | 停止與阻斷 |
| `storeStyle`（亮藍邊） | 帳本、baseline、資源池 |
| `inStyle`（冷灰邊） | 外部輸入 |

## 範例：競賽研究主迴圈

下圖把本 skill 的主流程畫成五個階段：開題、地基（Step 4–8）、單變因實驗、check-in 與停滯、集成閘與交付。

```mermaid
flowchart TD
    subgraph S1 ["1️⃣ 階段一：開題與定向 (Stage 1: Intake)"]
        In_Task[/"競賽題目與官方指標<br/>目前分數與排名"/] --> Proc_Phase["拆解關鍵字<br/>判定階段與門檻"]
        Proc_Phase --> Proc_Search["三線滾動搜尋<br/>探索艦隊與三關"]
        Proc_Search --> Out_Short[("候選短名單<br/>與候選卡")]
    end

    subgraph S2 ["2️⃣ 階段二：地基 Step 4-8 (Stage 2: Foundation)"]
        Proc_Data["資料稽核與 EDA<br/>切分與洩漏檢查"] --> Proc_Base["建立 baseline<br/>噪音底線與主尺"]
        Proc_Base --> Gate_Base{"地基閘<br/>Step 5/6/8 有證據嗎"}
        Gate_Base -->|❌ 缺證據| Halt_Base(["🛑 停止: 補資料與驗證"])
        Gate_Base -->|✅ 通過| Out_Base(["🏆 地基就緒"])
    end

    subgraph S3 ["3️⃣ 階段三：單變因實驗 (Stage 3: Experiment)"]
        In_Plan[/"審查通過的<br/>假設卡與簡報"/] --> Gate_Exp{"新程式<br/>對拍通過嗎"}
        Gate_Exp -->|❌ 未通過| Skip_Exp(["🛑 先修程式: 判 INCOMPLETE"])
        Gate_Exp -->|✅ 通過| Proc_Run["單變因實驗<br/>充分訓練"]
        Proc_Run --> Gate_Grade{"Δ 對照<br/>噪音底線與門檻"}
        Gate_Grade -->|重大| Proc_Adopt["採用並成為新 baseline"]
        Gate_Grade -->|小增益| Proc_Park["記帳不追加實驗"]
        Gate_Grade -->|噪音| Proc_Drop["視為無增益"]
        Proc_Adopt & Proc_Park & Proc_Drop --> Out_Ledger[("增益帳本")]
    end

    subgraph S4 ["4️⃣ 階段四：Check-in 與停滯 (Stage 4: Check-in)"]
        Proc_Report["審查子代理<br/>Check-in 報告"] --> Gate_Stall{"審查者判定<br/>停滯或局部最優 ?"}
        Gate_Stall -->|❌ 否| Out_Continue(["續跑: 回階段三下一張卡"])
        Gate_Stall -->|✅ 是| Proc_Review["停滯協議<br/>探索艦隊"]
        Proc_Review --> Gate_Radar{"漏斗裡還有<br/>高潛力單模候選嗎"}
        Gate_Radar -->|✅ 有| Out_Options(["3-5 張探測卡<br/>回階段三"])
        Gate_Radar -->|❌ 無| Out_Sat(["🏆 單模飽和"])
    end

    subgraph S5 ["5️⃣ 階段五：集成閘與交付 (Stage 5: Ensemble Gate and Release)"]
        Gate_Consent{"使用者同意集成嗎"}
        Gate_Consent -->|❌ 未同意| Halt_Ens(["🛑 停止: 集成維持鎖定"])
        Gate_Consent -->|✅ 同意| Proc_Ens["集成與融合<br/>對照強單模"]
        Proc_Ens --> Proc_Release["交付程式對拍<br/>重算官方指標"]
        Proc_Release --> Gate_Format{"Submission 格式<br/>與 OOF 通過嗎"}
        Gate_Format -->|❌ FAIL| Halt_Fmt(["🛑 停止: 修正格式與重現"])
        Gate_Format -->|✅ PASS| Out_Final(["🚀 提交"])
    end

    Out_Short --> Proc_Data
    Out_Base --> In_Plan
    Out_Ledger --> Proc_Report
    Out_Sat --> Gate_Consent

    classDef default fill:#1e293b,stroke:#475569,stroke-width:1.5px,color:#f8fafc;
    classDef gateStyle fill:#1e293b,stroke:#f59e0b,stroke-width:1.5px,color:#fef3c7;
    classDef passStyle fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#ecfdf5;
    classDef haltStyle fill:#4c0519,stroke:#f43f5e,stroke-width:1.5px,color:#fff1f2;
    classDef storeStyle fill:#0f172a,stroke:#0ea5e9,stroke-width:1.5px,color:#e0f2fe;
    classDef inStyle fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc;

    class In_Task,In_Plan inStyle;
    class Gate_Base,Gate_Exp,Gate_Grade,Gate_Stall,Gate_Radar,Gate_Consent,Gate_Format gateStyle;
    class Out_Base,Out_Sat,Out_Final,Out_Continue,Out_Options passStyle;
    class Halt_Base,Skip_Exp,Halt_Ens,Halt_Fmt haltStyle;
    class Out_Short,Out_Ledger storeStyle;
```

## 通用骨架

換成別的管線（資料處理、模型管線、評估流程）時，複製下面的骨架並替換節點：

```mermaid
flowchart TD
    subgraph S1 ["1️⃣ 階段一：名稱 (Stage 1: Intake)"]
        In1[/"輸入或設定"/] --> Decision1{"核心判斷"}
        Decision1 -->|模式 A| Proc1A["處理 A"]
        Decision1 -->|模式 B| Proc1B["處理 B"]
        Proc1A & Proc1B --> Out1[("階段一產出")]
    end

    subgraph S2 ["2️⃣ 階段二：名稱 (Stage 2: Processing)"]
        Proc2["核心處理"] --> Gate2{"驗證閘門"}
        Gate2 -->|❌ 失敗| Halt2(["🛑 停止: 排查"])
        Gate2 -->|✅ 通過| Out2(["🏆 階段二達標"])
    end

    Out1 --> Proc2

    classDef default fill:#1e293b,stroke:#475569,stroke-width:1.5px,color:#f8fafc;
    classDef gateStyle fill:#1e293b,stroke:#f59e0b,stroke-width:1.5px,color:#fef3c7;
    classDef passStyle fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#ecfdf5;
    classDef haltStyle fill:#4c0519,stroke:#f43f5e,stroke-width:1.5px,color:#fff1f2;
    classDef storeStyle fill:#0f172a,stroke:#0ea5e9,stroke-width:1.5px,color:#e0f2fe;
    classDef inStyle fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc;

    class In1 inStyle;
    class Decision1,Gate2 gateStyle;
    class Out2 passStyle;
    class Halt2 haltStyle;
    class Out1 storeStyle;
```

## 常見錯誤

- 節點文字裸寫 `[ ] ( ) "` 而沒有用雙引號包住，Mermaid 會報語法錯誤。
- 在 `subgraph` 裡再嵌套 `subgraph`，線會繞外框。
- 階段之間畫回頭箭頭。改用終點膠囊註明回到哪一階段。
- 在一般處理矩形、圓柱、菱形內文塞 emoji。
