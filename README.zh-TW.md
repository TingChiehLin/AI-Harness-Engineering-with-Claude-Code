# AI Harness Engineering with Claude Code

[English](README.md) · **繁體中文**

**模型負責判斷，harness 負責讓判斷可控、可查、可重來。**

Harness 是包在 AI 模型外面的那層工程：迴圈怎麼跑、記憶怎麼留、工具怎麼給、當機怎麼救。這個 repo 是我學習 Harness Engineering 的紀錄，用四個情境不同的系統，把這層工程拆開來看。

> 程式碼與練習來自 Udacity 課程 *Claude AI Engineer: Harness Engineering*（`cd15315`）。`solution/` 是課程的參考解答，不是我寫的；我做的是執行、驗證與整理重點。

**快速前往：**[四個系統](#四個系統一次看懂) · [共通概念](#五個貫穿全部的概念) · [動手執行](#動手執行) · [驗證紀錄](#驗證紀錄) · [授權](#授權)

## 四個系統，一次看懂

建議照順序讀：先看一個 agent 怎麼跑，再看它怎麼記、團隊怎麼共用，最後看它怎麼長期運作。

| | 系統 | 要解決的問題 | 核心做法 |
|:-:|---|---|---|
| 1 | [保險理賠受理 Agent](#1-保險理賠受理-agent) | Agent 何時該繼續、何時該停？ | 由 `stop_reason` 驅動的迴圈 |
| 2 | [零售客服長對話](#2-零售客服長對話) | 對話太長，重要資訊被淹沒怎麼辦？ | 修剪、抽取、壓縮、排位置 |
| 3 | [團隊的 Claude Code 設定](#3-團隊的-claude-code-設定) | 怎麼讓全隊的 Claude 守同一套規矩？ | 分層規則、共用指令、隔離的 skill |
| 4 | [跨班次品質監控](#4-跨班次品質監控) | 每 8 小時跑一次，怎麼接續又不爆量？ | 三層儲存、當機復原、分支調查 |

---

## 1. 保險理賠受理 Agent

讀取理賠申請，查保單、記錄事實、判斷類型與嚴重度，最後派給對應的理賠人員，或轉交真人處理。

```mermaid
flowchart LR
    A[送出訊息給 Claude] --> B{stop_reason?}
    B -->|tool_use| C[執行工具，回傳結果]
    C --> A
    B -->|end_turn| D[完成]
    B -->|其他| E[拋出錯誤]
```

**重要概念**

| 概念 | 白話說明 | 看程式碼 |
|---|---|---|
| Agentic loop | 模型決定下一步，程式只看 `stop_reason`，不去猜文字裡有沒有「完成」 | [`loop.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/loop.py) |
| 工具就是行動範圍 | 給模型 7 個工具，它能做的事就只有這 7 件 | [`tools.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/tools.py) |
| 工具錯誤要能讀懂 | 錯誤以結構化資料回傳，附上能否重試，讓模型自己調整 | [`tools.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/tools.py) |
| 動態拆解 | 「地下室淹水」原因不明時，先問水從哪來再分類，不走固定流程 | [`system_prompt.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/system_prompt.py) |
| 預算是安全網 | 限制 token 與時間，超過就報錯；不用「最多跑 10 圈」這種寫死的上限 | [`budget.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/budget.py) |
| 反模式稽核 | 測試直接分析原始碼，防止有人把判斷邏輯偷偷寫回程式 | [`test_antipatterns.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/tests/test_antipatterns.py) |

**練習步驟：**[1 迴圈](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/01-loop/) → [2 工具與稽核](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/02-tools-and-audit/) → [3 動態拆解](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/)

---

## 2. 零售客服長對話

一段 48 回合的客服對話包含三件事：退款（已解決）、取消訂閱（已解決）、更新付款方式（處理中）。目標是縮短 context，同時不漏掉關鍵事實。

模型對開頭和結尾的內容較敏感，中間容易忽略（lost in the middle），所以位置要刻意安排：

| 位置 | 內容 | 處理方式 |
|:-:|---|---|
| 開頭 | Case facts | 12 個關鍵欄位，固定格式 |
| 中間 | 已解決的議題 | 壓縮成摘要，每段目標 500 tokens 以內 |
| 結尾 | 處理中的議題 | 原文照留，一字不改 |

**重要概念**

| 概念 | 白話說明 | 看程式碼 |
|---|---|---|
| 工具輸出修剪 | 訂單查詢回傳 57 個欄位，只留退款判斷需要的 5 個，而且不必呼叫 AI | [`pruner.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/pruner.py) |
| Case facts 區塊 | 把編號、金額、狀態獨立存放，壓縮對話時就不會遺失 | [`case_facts.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/case_facts.py) |
| 不默默補空值 | 缺欄位就報錯，避免後面引用模型編出來的資料 | [`case_facts.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/case_facts.py) |
| 分級壓縮 | 已解決的可以摘要，處理中的不能動 | [`compressor.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/compressor.py) |
| 用對照組證明 | 拿掉 case facts 再問同樣的問題，看答案會不會變差 | [`evaluate.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/evaluate.py) |

課程提供的範例執行中，內容從 47,144 降到 20,350 tokens（減少 56.83%），六題評估全對；拿掉 case facts 後，兩題對照題有一題答錯。這是課程的數字，不是我的執行結果。

**練習步驟：**[1 修剪](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/01-prune-tool-output/) → [2 抽取事實](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/02-case-facts-block/) → [3 壓縮](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/03-compress-with-budget/) → [4 組裝](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/)

---

## 3. 團隊的 Claude Code 設定

為一個含 React、Node.js、PostgreSQL 的電商 monorepo 設定 Claude Code，讓規範跟著 repo 走，而不是留在某個人的電腦裡。

| 規範的性質 | 放在哪裡 | 何時載入 |
|---|---|---|
| 全隊都要遵守 | [`CLAUDE.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/CLAUDE.md) 與 `.claude/standards/` | 每次都載入 |
| 只和某類檔案有關 | [`.claude/rules/`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/rules/) | 編輯到符合的檔案時 |
| 固定流程，需要時才用 | [`/review`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/commands/review.md)、[`/deploy-check`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/skills/deploy-check/SKILL.md) | 主動呼叫時 |
| 個人偏好 | `~/.claude/` | 只在自己的電腦，不進版控 |

**重要概念**

| 概念 | 白話說明 | 看設定 |
|---|---|---|
| 模組化 `CLAUDE.md` | 主檔保持簡短，用 `@` 匯入各領域的規範 | [`CLAUDE.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/CLAUDE.md) |
| 路徑規則 | 用 glob 指定範圍，散落各處的測試檔也能套同一套規則 | [`rules/tests.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/rules/tests.md) |
| 最小權限 | 審查與部署檢查只開放讀取類工具 | [`review.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/commands/review.md) |
| `context: fork` | 檢查過程在子 agent 裡跑，主對話只收到結論 | [`SKILL.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/skills/deploy-check/SKILL.md) |
| 選對工作模式 | 做法有爭議先用 Plan；一句話能講完就直接改；大範圍搜尋交給 Explore | [決策指南](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/docs/plan-mode-vs-direct-execution.md) |

**練習步驟：**[1 模組化設定](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/01-compose-modular-claude-code-configuration/) → [2 審查指令](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/02-author-project-scoped-review-command/) → [3 部署檢查](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/03-author-forked-deploy-check-skill/) → [4 決策文件](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/)

---

## 4. 跨班次品質監控

工廠每 8 小時一班，每班由 Claude 分析一次新增的瑕疵。每次執行都是全新的 session，靠檔案和資料庫把狀態交接給下一班。

```mermaid
flowchart LR
    W[(Warm：SQLite<br/>所有瑕疵)] -->|只查新增的| P[組成 prompt]
    H[Hot：hot_state.json<br/>5 KB 以內] --> P
    P --> C[呼叫 Claude 一次]
    C -->|更新狀態| H
    C -->|附加紀錄| S[Scratchpad]
    W -.->|每月彙整| M[Cold：Markdown 月報]
```

**重要概念**

| 概念 | 白話說明 | 看程式碼 |
|---|---|---|
| 三層儲存 | 每次都要看的放 hot，要查才拿的放 warm，歷史彙整放 cold | [`state.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/state.py) · [`warm.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/warm.py) · [`cold.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/cold.py) |
| 把工作往下推 | 篩選交給 SQL，不要花 token 請模型過濾 | [`pipeline.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/pipeline.py) |
| 原子寫入 | 先寫暫存檔再替換，當機也不會留下寫一半的狀態檔 | [`state.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/state.py) |
| 當機復原 | 每一步都記錄；中斷 30 分鐘內接續，超過就重新開始 | [`manifest.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/manifest.py) · [`recovery.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/recovery.py) |
| 分支調查 | 每個假設用自己的狀態副本，查完再合併，互不干擾 | [`fork.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/fork.py) |

> Cold 月報、當機復原與分支調查是獨立模組，由測試驗證；`run-shift` 指令不會自動觸發它們。

**練習步驟：**[1 三層儲存](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/01-tiered-state/) → [2 執行流程](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/02-invocation-pipeline/) → [3 當機復原](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/03-crash-recovery/) → [4 分支調查](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/)

---

## 五個貫穿全部的概念

四個系統領域不同，背後的原則相同。只記得住一段的話，記這段。

| 原則 | 系統 1 | 系統 2 | 系統 3 | 系統 4 |
|---|---|---|---|---|
| **判斷給模型，規則給程式** | 模型選工具，程式管迴圈 | 欄位修剪不用 AI | 權限寫在設定裡 | 篩選交給 SQL |
| **Context 是有限資源** | token 預算 | 壓縮與排位置 | 規則按需載入 | hot state 上限 5 KB |
| **出錯要大聲** | 未知的 `stop_reason` 就報錯 | 缺欄位就報錯 | 驗證器檢查設定 | 狀態檔超量就拒寫 |
| **過程要能查** | 每回合留 trace | `budget.json` 與評估紀錄 | 固定格式的檢查報告 | manifest 與 scratchpad |
| **隔離雜訊** | 每件理賠各自一個 session | 已解決的議題只留摘要 | `context: fork` | 每個假設一個分支 |

## 動手執行

需要 Python 3.10 以上。測試全部離線執行，不需要 API key，也不會產生費用。

每個系統的相依套件版本不同，請各自建立虛擬環境。先在 repo 根目錄選一個系統：

```bash
# 系統 1
cd "Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition/solution"
```

```bash
# 系統 2
cd "Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate/solution"
```

```bash
# 系統 3
cd "Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc/solution"
```

```bash
# 系統 4
cd "Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution"
```

再安裝並測試：

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest tests/ -v
```

<details>
<summary><strong>執行完整系統</strong>（系統 1、2 會呼叫付費 API）</summary>

<br>

| 系統 | 指令 | 需要 API key |
|:-:|---|:-:|
| 1 | `python -m claims_intake.run --all` | 是 |
| 2 | `python -m retail_context.run --all` | 是 |
| 3 | `python -m ecommerce_team_config .` | 否 |
| 4 | 見下方，使用預錄回應 | 否 |

系統 1、2 執行前先設定 `ANTHROPIC_API_KEY` 環境變數，不要把 key 寫進檔案。

系統 4 要先匯入測試資料，再執行一個班次：

```bash
python -c "import json; from pathlib import Path; from shift_monitor.warm import WarmStore; w = WarmStore(Path('data/warm.sqlite')); w.initialize(); w.insert_many(json.load(open('fixtures/defects.json')))"
```

```bash
python -m shift_monitor run-shift --shift C --since 2026-04-01T00:00:00Z --recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json
```

</details>

<details>
<summary><strong>想自己做練習</strong></summary>

<br>

- `starter/` 是留有 `TODO` 的起點，`solution/` 是該步驟的參考解答。
- 照每個練習 README 指定的測試範圍執行。系統 1 到 3 的測試會一路累積，太早跑全部測試，後面步驟的失敗是正常的。
- 系統 4 的說明放在 `starter/README.md`，不在練習資料夾的最外層。

</details>

## 驗證紀錄

在 macOS、Python 3.14.4 上執行四個系統的最終版 `solution/`：

| 系統 | 測試結果 | 其他紀錄 |
|:-:|---|---|
| 1 | [30 通過](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system1/pytest.log) | 尚未附上真實 API 的執行結果 |
| 2 | [28 通過、2 略過](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system2/pytest.log) | 略過的兩項要先有真實 API 的執行結果 |
| 3 | [35 通過](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system3/pytest.log) | [設定驗證器回報 `OK`](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system3/validator.log) |
| 4 | [33 通過](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system4/pytest.log) | [從 40 筆瑕疵中選出 17 筆，狀態檔 965 bytes](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system4/run-shift.log)（預錄回應） |

結業專案的要求請見 [Capstone 說明](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/README.md)。

## 授權

課程教材 © Udacity, Inc.，除另有註明外採 [CC BY-NC-ND 4.0](LICENSE.md)（姓名標示、非商業性、禁止改作）。課程原始說明保留在 [COURSE_README.md](COURSE_README.md)。
