# FALO 人控式 AI 中控系統（Human-Controlled AI Command Center）

**版本**：pre001（v0.01）  
**定位**：文件驅動、治理先行、人工中控、AI 可插拔、地端優先  
**適用情境**：企業 AI 導入、AI 顧問服務、AI Audit、流程設計、知識治理、半自動工作流落地

---

## 1. 核心設計理念摘要

FALO 的核心不是先做一個全自動 Power Agent 平台，而是先建立一個：

- 以「人」為第一代中控者的 AI 指揮系統
- 以 `Markdown + Git + 地端檔案系統` 為核心工作底座
- 以 `治理、紀錄、稽核、追溯、覆核、例外處理` 為先
- 以 `非必要不用 AI`、`能規則化先規則化`、`能人工穩定跑通再 agent 化` 為原則

一句話總結：

> 先用人模擬未來 Power Agent 的工作方式，把流程、知識、規則、證據與例外全部沉澱成可重用文件層；等流程穩定、ROI 明確、治理成熟後，再逐步交給半自動化與 Agent 接手。

---

## 2. 總體架構圖

```text
                         ┌──────────────────────────────┐
                         │ Human Command Cockpit        │
                         │ 接案 / 派工 / 審核 / 中止 / 覆核 │
                         └──────────────┬───────────────┘
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
┌───────▼────────┐            ┌─────────▼────────┐            ┌────────▼────────┐
│ Workflow Registry│            │ Policy & Risk Gate│            │ Exception Queue │
│ SOP / 範本 / 規則 │            │ 權限 / 預算 / 風險 │            │ 升級 / 重試 / 覆寫 │
└───────┬────────┘            └─────────┬────────┘            └────────┬────────┘
        │                               │                               │
        └──────────────────────┬────────┴────────┬──────────────────────┘
                               │                 │
                    ┌──────────▼──────────┐  ┌──▼─────────────────────┐
                    │ MD Knowledge & Cases │  │ Log / Trace / Cost / KPI│
                    │ 文件 / 知識 / 證據 /版本│  │ 稽核 / 成本 / ROI / 品質 │
                    └──────────┬──────────┘  └──┬─────────────────────┘
                               │                 │
                    ┌──────────▼─────────────────▼──────────┐
                    │ Execution Adapters                    │
                    │ 人工 GUI / 本地工具 / 腳本 / 排程 / API │
                    │ 訂閱制 AI / 地端模型 / 混合式調用        │
                    └───────────────────────────────────────┘
```

### 架構解讀

- **控制平面**：人控中台、審核、批准、停止、改派
- **知識平面**：SOP、案例、模板、FAQ、政策、教材
- **執行平面**：人工操作、腳本、自動化、API、地端模型、訂閱制工具
- **治理平面**：風險分級、核准點、trace、成本、異常、回溯
- **改善平面**：ROI、品質、例外率、可自動化機會盤點

---

## 3. 模組切分建議

| 模組 | 主要責任 | 先人工中控 | 後續自動化方向 |
|---|---|---|---|
| Human Command Cockpit | 接案、判讀、派工、覆核、停止 | 必須 | 後續可做薄 UI |
| Workflow Registry | SOP、規則、模板、定義 Done | 必須 | 給 Agent 直接讀取 |
| Case Workspace | 每次任務的文件、證據、輸出、版本 | 必須 | 自動建案、關聯、歸檔 |
| Knowledge Layer | SOP、FAQ、制度、案例、教材 | 必須 | 自動索引、引用、更新提醒 |
| AI Strategy Router | 判斷要不要用 AI、用哪種方式 | 規則先行 | 後續智慧路由 |
| Tool Adapters | GUI、API、本地工具、腳本、排程器 | 手動或薄封裝 | 漸進式 connector 化 |
| Governance Center | approval、trace、budget、exception | 必須 | 告警與稽核報表 |
| Metrics & Evolution | ROI、品質、可自動化評估 | 先人工盤點 | 自動週報與改進建議 |

### 模組邊界原則

- 流程規則不要藏在 prompt 裡
- 知識不要只存在聊天紀錄裡
- 狀態不要只存在某個 SaaS 工具裡
- 每個模組都要可以被人讀、被 AI 讀、被未來系統接手

---

## 4. MD / 文件層設計

Markdown 是 FALO 的核心層，因為它同時具備：

- 人可閱讀
- AI 可解析
- Git 可版本控
- 可漸進轉成結構化資料
- 可直接轉成 README、網站、簡報、提案附件

### 建議目錄結構

```text
/falo
  /01_governance
  /02_workflows
  /03_knowledge
  /04_cases
  /05_prompts
  /06_logs
  /07_metrics
  /08_adapters
```

### 各目錄用途

- `01_governance`：資料分級、風險規則、核准原則、保留政策
- `02_workflows`：每條工作流的 SOP、Checklist、輸出模板、例外規則
- `03_knowledge`：SOP、FAQ、教學內容、制度文件、案例知識
- `04_cases`：每一次案件、任務、專案的實際執行檔案
- `05_prompts`：可重用 prompt pack，不綁死單一模型
- `06_logs`：執行紀錄、AI 調用卡、decision log、evidence log
- `07_metrics`：週報、月報、成本、品質、ROI、例外分析
- `08_adapters`：腳本、批次工具、剪貼簿模板、排程整合

### 文件類型建議

| 文件類型 | 用途 |
|---|---|
| `workflow.md` | 定義這條流程如何執行 |
| `checklist.md` | 定義人工與系統檢查點 |
| `policy.md` | 定義風險、核准與限制 |
| `template.md` | 定義輸出格式 |
| `case.md` | 定義單次任務的上下文與狀態 |
| `ai-call-card.md` | 記錄每次 AI 調用 |
| `exception.md` | 記錄例外、原因、處置與結案 |
| `decision.md` | 記錄人工批准、覆核、override |

### 建議 Frontmatter

```md
---
id: CASE-2026-001
type: case
workflow: meeting_to_actions
status: review_pending
owner: human
risk: medium
sensitivity: internal
approval_gate: external_send
trace_id: TRC-20260401-001
source_refs: [KNOW-012, MEET-003]
---
```

### `workflow.md` 建議骨架

```md
# Workflow: meeting_to_actions

## Purpose
## Inputs
## Procedure
## Decision Rules
## AI Allowed
## Output Definition
## Exceptions
## Approval Gate
## Trace
```

### `case.md` 建議骨架

```md
# Case: CASE-2026-001

## Background
## Goal
## Inputs
## Current Status
## Steps Completed
## Pending Actions
## Risks
## Decisions
## Output Links
## Trace
```

---

## 5. AI 調用策略層設計

FALO 不採用「AI-first」思維，而是採用「decision-first」思維。

### 調用判斷順序

1. 這件事是否可以用規則、表單、清單、搜尋、模板完成？
2. 如果不行，AI 只需要處理哪一段？
3. 這段需要的是摘要、分類、比對、重寫、草稿還是推理？
4. 這次調用適合用 GUI、半自動模板、API、地端模型還是混合式？
5. 結果是否需要人工覆核、核准或回填證據？

### AI 調用通道

| 通道 | 適合情境 | 優點 | 注意事項 |
|---|---|---|---|
| 人工 GUI 調用 | 高價值、低頻、推理要求高 | 可直接用訂閱制工具 | 要人工補 trace |
| 半自動模板調用 | 重複性高、但仍需人控 | 成本低、導入快 | 需設計標準輸入輸出 |
| API 調用 | 批次處理、系統串接 | 易記錄、易自動化 | 要控 token、控成本 |
| 地端模型調用 | 敏感資料、前處理、低成本場景 | 資料留地端、成本穩定 | 要控品質 |
| 混合式調用 | 地端預處理 + 雲端高階推理 | 品質與成本平衡 | 要明確資料邊界 |

### AI Strategy Router 的核心責任

- 判斷是否該用 AI
- 決定用哪一種 AI 通道
- 決定風險等級與是否需要 human review
- 決定輸入是否需先做摘要、切段、遮罩、去識別
- 決定輸出要寫回哪一種標準文件

### 核心介面抽象

不管背後是 GUI、API 還是地端模型，都建議抽象成以下 4 步：

- `prepare_input`
- `invoke`
- `normalize_output`
- `record_trace`

這樣後面替換工具時，不需要重寫整套流程。

---

## 6. 如何支援訂閱制非 API AI 工具與地端工具共存

這是 FALO 很重要的特色：**AI 能力來源可以混搭，但流程治理與輸出格式必須統一。**

### 共存原則

- 訂閱制 GUI 工具負責高價值推理與低頻工作
- 地端工具負責資料整理、檢索、轉檔、前處理、敏感資料處理
- API 工具只在需要批次、自動化、整合時使用
- 所有調用都必須最後落到同一套 `case / log / evidence / output` 結構

### 實務上怎麼做

- 用標準 prompt template 幫助人工 GUI 調用
- 用 `ai-call-card.md` 記錄 GUI 調用資訊
- 用本地腳本先做資料裁切、彙整、格式化後，再交給雲端模型
- 用地端全文檢索、metadata 索引承接大部分知識查詢
- 把最後輸出整理成標準 Markdown，而不是停留在聊天視窗

---

## 7. 治理 / 稽核 / 異常處理設計

治理不是額外附加功能，而是 FALO 的底座。

### 至少要記錄的 4 種 Log

| 類型 | 目的 |
|---|---|
| Business Log | 記錄任務做了什麼、目前在哪一步 |
| AI Call Log | 記錄誰在什麼情境下用了什麼 AI |
| Decision Log | 記錄誰批准、誰覆核、誰 override |
| Evidence Log | 記錄引用來源、版本、附件、檔案位置 |

### 風險分級建議

| 等級 | 例子 | 控制方式 |
|---|---|---|
| Green | 內部摘要、格式整理、會議草稿 | AI assist，可抽查 |
| Yellow | 多來源彙整、建議方案、內部決策支援 | 必須人工 review |
| Red | 對外送件、法遵判斷、金額承諾、正式資料異動 | 必須人工批准，不可全自動 |

### 例外類型標準化

- `DATA_MISSING`
- `SOURCE_CONFLICT`
- `LOW_CONFIDENCE`
- `POLICY_BLOCK`
- `TOOL_FAILURE`
- `BUDGET_EXCEEDED`

### 異常處理流程

1. 發現異常就建立 `exception.md`
2. 記錄責任人、影響範圍、優先級、期限
3. 指定處理方式：補資料、改規則、降級人工、中止、升級主管
4. 若發生 override，必填理由與核准人
5. 結案後回寫到 workflow 與 checklist，避免重複踩坑

### Human-in-the-Loop 機制

- 所有高風險輸出都必須有人工核准點
- 所有 agent 或腳本都必須可被人工中止
- 所有外發文件都必須保留來源與審核人
- 所有知識查詢結果若無來源，不應視為正式答案

---

## 8. 企業高價值使用場景對應

| 企業場景 | FALO 對應方式 |
|---|---|
| 定期作業 | 用 workflow + checklist + 排程提醒執行 |
| 常用報表 | 用 template + 多源彙整 + review gate 產出 |
| 會議記錄與行動事項 | 用會議 workflow + case workspace + task tracking |
| 文件撰寫 | 用 document factory workflow 產生草稿、引用與版本 |
| 知識查詢 / SOP 查詢 | 用 knowledge layer + metadata + source-backed 回答 |
| 新人 onboarding | 用 onboarding pack + FAQ + SOP 導航 |
| 任務追蹤 / 專案管理 | 用 case folder + status + decision log 管理 |
| 異常處理 / 合規提醒 | 用 exception queue + policy gate + escalation |
| 多資料來源彙整 | 先用地端整理，再視需要調用 AI |
| 結案報告生成 | 從 case、decision、evidence 自動彙整報告骨架 |

---

## 9. 人型龍蝦 → 半自動 → 真正 Agent 的三階段演進路徑

| 階段 | 核心特徵 | AI 角色 | 不變核心 |
|---|---|---|---|
| 第 1 階段：人型龍蝦 | 人手動中控，完整文件化 | 助手、草稿器、摘要器 | MD、workflow、policy、trace |
| 第 2 階段：半自動 | 建案、排程、檢索、模板填充、自動彙整 | 定點輔助器 | 同一套文件與治理規格 |
| 第 3 階段：真正 Agent | Agent 接手已標準化步驟 | 有限授權執行者 | 同一套 contract、approval、exception |

### 降低未來重構成本的原則

- 不把 business rule 綁在特定模型或 prompt
- 不把流程狀態只放在聊天工具裡
- 不把知識資產只放在向量資料庫裡
- 不做全權自治 agent，改做可中止、可審核、可替換的執行者

---

## 10. MVP 最小可行版本建議

### MVP 的目標

先做出一套能支援高端顧問服務與企業內部試點的「人控式 AI 中控骨架」，而不是先做大平台。

### 建議先做的 5 個 Workflow Pack

- `Periodic Ops Pack`
- `Meeting-to-Action Pack`
- `Document Factory Pack`
- `Knowledge Assist Pack`
- `Exception & Compliance Pack`

### MVP 最小元件

- 一套 repo / folder 結構
- 一組 workflow / case / exception / prompt / policy 範本
- 一個 `new-case` 建案腳本
- 一個地端全文檢索與 metadata 索引
- 一個 `AI Call Card` 記錄格式
- 一個 `Exception Queue`
- 一個每日或每週 rollup 報表

### MVP 成功標準

- 同一流程可由不同人接手
- 同一輸出可被追溯到來源、模型、模板、審核人
- 至少 30% 的重複工作可模板化或半自動化
- 可直接支撐顧問服務、培訓、內部展示與試點專案

---

## 11. 不建議現在就做的事

- 不要先做重後端平台
- 不要先做全自動 multi-agent
- 不要先做大型 API-first 架構
- 不要先做大型向量資料庫
- 不要先做過度複雜的權限系統
- 不要先追求即時聊天 UI 或炫技式前端
- 不要把 prompt engineering 當成主體

### 原因

這些做法很容易讓系統在還沒建立穩定流程、穩定輸出與治理能力之前，就先投入過多工程成本，最後反而難以教學、難以審核、難以服務化。

---

## 12. 最適合你的開發與落地順序

1. 先定義 `ID 規則、文件類型、風險分級、approval gate`
2. 建立 `README + folder structure + workflow/case/exception/prompt` 範本
3. 先選 3 到 5 條高價值流程，用真實專案連跑 2 到 4 週
4. 盤點高頻且穩定的步驟，逐步模板化、腳本化、排程化
5. 建立 `AI 調用卡 + 成本紀錄 + 例外分類`
6. 再做薄中台：案件清單、待審核、例外佇列、週報
7. 流程穩定後，再讓 Agent 接手局部步驟
8. 最後把穩定做法包成 `workflow pack + policy pack + audit pack + adapter pack`

---

## 13. 一句話結論

FALO 最好的起點不是「先做最強 AI」，而是：

> 先做最穩的中控、最清楚的文件層、最可追溯的治理結構，讓人先把 Power Agent 的工作方式跑出來，再把穩定部分交給自動化與 Agent。

