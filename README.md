# 🧬 Bioinformatics AI Peer-Review Workflow (Antigravity IDE)

本指南說明如何在 **Antigravity IDE** 中，結合 **Node.js (`degit`)** 快速建置並執行四套開源的生物資訊與機器學習審稿工具，協助論文在投稿至 *Bioinformatics*、*Nucleic Acids Research (NAR)*、*Briefings in Bioinformatics* 等期刊前完成嚴格的預審（Pre-Review）。

---

## 🛠️ 工具總覽

| 工具名稱 | 定位與特色 | 需要額外 API Key？ | 在 Antigravity IDE 的執行方式 |
| :--- | :--- | :---: | :--- |
| **[K-Dense-AI `scientific-agent-skills`](https://github.com/K-Dense-AI/scientific-agent-skills)** | 原生 `SKILL.md` 技能包，自動查核 PubMed/bioRxiv 文獻與統計嚴謹度 | ❌ 否 | 載入 `peer-review` 技能，由 Agent 直接執行 |
| **[ELIXIR `dome-ml`](https://github.com/MachineLearning-ELIXIR/dome-ml)** | *Nature Methods* 採用的生資 ML 標準（Data, Optimization, Model, Evaluation） | ❌ 否 | 讀取 `data/DOME.yaml`，逐條稽核並產出合規表 |
| **[`veg/BARS`](https://github.com/veg/BARS)** | 定量生物學 7 大支柱審稿協議，強制去除 AI 客套話（Anti-LLM Trope） | ❌ 否 | 讀取專案內的審稿模板與規範執行盲審 |
| **[`allenai/marg-reviewer`](https://github.com/allenai/marg-reviewer)** | 多專家代理人圓桌辯論系統（方法學、文獻、表達） | ⚠️ 原生版需要 | 建議在 IDE 內模擬 3 位專家圓桌審稿，或用 Docker 跑原生版 |

---

## 📋 前置需求

* **Antigravity IDE**
* **Node.js**（內建 `npx`，用於秒速下載指定檔案，無須下載整個 Git 歷史紀錄）
* 欲審閱的論文 PDF 檔案（以下範例以 `manuscript.pdf` 代表）

---

## 🚀 步驟零：快速建置審稿工作區

1. 建立一個新的專案資料夾，將你的論文 PDF（例如 `manuscript.pdf`）放入根目錄，並使用 **Antigravity IDE** 開啟該資料夾。
2. 如果有 Node.js，開啟內建終端機（Terminal），執行以下指令快速下載所需工具與技能檔：

```bash
npx -y degit K-Dense-AI/scientific-agent-skills/skills/peer-review .agent/skills/peer-review
npx -y degit MachineLearning-ELIXIR/dome-ml tools/dome-ml
npx -y degit veg/BARS tools/BARS
```

> **💡 備用方案（若網路環境限制 `npx` 連線）：** 可改用 `git clone --depth 1` 僅下載最新版本以節省時間：
>
> ```bash
> mkdir -p tools .agent/skills
> git clone --depth 1 https://github.com/K-Dense-AI/scientific-agent-skills.git tools/scientific-agent-skills
> cp -r tools/scientific-agent-skills/skills/peer-review .agent/skills/
> git clone --depth 1 https://github.com/MachineLearning-ELIXIR/dome-ml.git tools/dome-ml
> git clone --depth 1 https://github.com/veg/BARS.git tools/BARS
> ```

完成後，你的資料夾結構應如下所示：

```text
your-review-workspace/
├── manuscript.pdf                # 你的論文 PDF
├── .agent/
│   └── skills/
│       └── peer-review/          # K-Dense-AI 審稿技能 (SKILL.md)
└── tools/
    ├── dome-ml/                  # ELIXIR DOME 標準 (data/DOME.yaml)
    └── BARS/                     # veg/BARS 審稿模板與協議
```

---

## 🔍 審稿執行步驟

請在 **Antigravity IDE 的 Chat 視窗** 中，依序輸入以下指令（使用 `@` 標記對應的檔案）：

### 步驟一：K-Dense-AI `peer-review`（文獻與生醫控制組查核）

```text
請嚴格依照 @.agent/skills/peer-review/SKILL.md 的流程，審閱 @manuscript.pdf。
請使用內建搜尋工具查核論文引用的關鍵文獻與最新基準方法，評估實驗對照組、統計檢定與圖表清晰度，最後將完整的審稿報告存成 review_kdense.md。
```

### 步驟二：ELIXIR `dome-ml`（生資 ML 方法學與資料洩漏稽核）

```text
請讀取 @tools/dome-ml/data/DOME.yaml 裡的所有檢查項目，逐條稽核 @manuscript.pdf。
請特別檢查：
1. 資料切分與同源洩漏（序列相似度過濾、Case Study 與訓練集的重疊程度）
2. 驗證集是否被重複用於超參數選擇或決策閾值（Decision Threshold）調整
3. 模型參數量與資料集規模的過擬合風險，以及是否缺乏輕量級 Baseline 比較
4. 類別不平衡指標（AUPRC, MCC）與隨機種子（Random Seed）固定與否對信賴區間的影響
請產出一份 Markdown 格式的 DOME 稽核表（標註 Pass / Warning / Fail）與具體修改建議，存成 review_dome.md。
```

### 步驟三：`veg/BARS`（定量生物學嚴格盲審）

```text
請先閱讀 @tools/BARS/README.md 以及該目錄下的審稿模板（如 REVIEW_TEMPLATE.md 或相關 prompt 規範）。
完全套用 BARS 的 7 大支柱評分標準與 Anti-LLM Trope Mandate（禁止空泛稱讚），對 @manuscript.pdf 進行嚴格盲審，並將報告存成 review_bars.md。
```

### 步驟四：`allenai/marg-reviewer`（多專家圓桌辯論）

#### 方式 A：在 Antigravity 內模擬執行（免 Docker、免 API Key，推薦）

```text
請模擬 AllenAI MARG (Multi-Agent Review Generation) 的圓桌審稿機制來審查 @manuscript.pdf：
1. 分別扮演三位專家：A（深度學習與方法學專家）、B（生物資訊與文獻查核專家）、C（論文結構與圖表清晰度專家），各自列出獨立意見。
2. 進行一輪內部交叉質疑，過濾掉吹毛求疵的小問題，保留 3–5 個最影響投稿頂級生資期刊的核心弱點。
3. 由主編（Leader）彙整最終報告，存成 review_marg.md。
```

#### 方式 B：執行官方原生程式（需 Docker 與 OpenAI API Key）

若需執行官方原始碼，請於終端機執行：

```bash
git clone --depth 1 https://github.com/allenai/marg-reviewer.git tools/marg-reviewer
cd tools/marg-reviewer
```

接著於 `tools/marg-reviewer/` 建立 `.env` 檔案並填入 `OPENAI_API_KEY=your_api_key`，再依該專案 `README.md` 透過 Docker 啟動執行。

---

## 📊 步驟五：彙整最終修改待辦清單（Action Plan）

完成上述四份報告後，在 Antigravity Chat 中輸入以下指令，將所有意見去重並排定優先順序，方便與指導教授討論：

```text
請綜合分析 @review_kdense.md、@review_dome.md、@review_bars.md 與 @review_marg.md 這四份審稿報告。
請去除重複的意見，並依照「致命傷（Major / 必補實驗或重跑分析）」、「次要修改（Minor / 文字與圖表補強）」與「討論限制（Limitations / 可透過文字誠實揭露解決）」三個層級，整理成一份具體的論文修改待辦清單，存成 revision_action_plan.md。
```

---

## 📚 參考資源

* [veg/BARS](https://github.com/veg/BARS) — Blinded AI Review System (Kosakovsky Pond Lab)
* [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — Scientific Agent Skills (`peer-review`)
* [MachineLearning-ELIXIR/dome-ml](https://github.com/MachineLearning-ELIXIR/dome-ml) — ELIXIR DOME-ML Standard
* [allenai/marg-reviewer](https://github.com/allenai/marg-reviewer) — Multi-Agent Review Generation (AI2)