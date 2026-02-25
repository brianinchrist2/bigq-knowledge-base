# BigQ 開發流程與規範手冊 (Development Protocol)

**版本**: v1.0.0
**負責人**: BigQ ⚡ (CTO)
**日期**: 2026-02-25

---

## 目錄
1. [並行開發流程](#1-並行開發流程)
2. [Git 版本管理與老虎機模式](#2-git-版本管理與老虎機模式)
3. [單元測試與 Eval 規範 (EDD)](#3-單元測試與-eval-規範-edd)
4. [目錄結構與命名規範](#4-目錄結構與命名規範)
5. [跨 Agent 溝通機制](#5-跨-agent-溝通機制)

---

## 1. 並行開發流程

### 1.1 角色分工

| 角色 | 代號 | 模型 | 職責邊界 |
| :--- | :--- | :--- | :--- |
| **調度中樞** | BigQ ⚡ | Opus | 任務拆解、派發、最終決策 |
| **主力開發** | Constructor 🔨 | Flash | 代碼編寫，遵循 EVALS.md [D1-D4] |
| **架構重構** | Foreman 🏗️ | Sonnet | 高難度 Eval 設計、Code Review、長期規劃 |
| **代碼審核** | Expert 🐲 | MiniMax | 質量審核、中文邏輯優化 |
| **知識採集** | Librarian 📖 | Flash | 外部調研歸檔，遵循 EVALS.md [C1-C4] |
| **系統監控** | Sentry 🛰️ | Flash | Eval 指標監測與告警 |
| **頂層決策** | Architect 🏛️ | Opus | 關鍵 Eval 審核 |
| **分析研究** | Scholar 📚 | Pro | 失敗案例 RCA 分析 |

### 1.2 任務派發協議

BigQ 通過 `sessions_spawn` 啟動子代理。每次派發**必須包含**：

```
1. 參考文件路徑（/home/knowledge_base/ 或項目 docs/）
2. 明確的目標輸出文件
3. 完成標準（必須通過的 Eval 指標或測試）
```

### 1.3 並行協作模式

```
BigQ ⚡ (Dispatch)
  ├── Constructor 🔨 ──→ 編寫功能代碼
  │     (完成後自動觸發 Review)
  ├── Expert 🐲 ────────→ 並行代碼審查 (安全 + 邏輯)
  ├── Sentry 🛰️ ────────→ 並行 Eval 驗證 (pytest + 指標)
  └── Librarian 📖 ─────→ 獨立知識採集（不阻塞開發）
```

**關鍵規則**：
- 子代理擁有獨立 Session 和 Context（僅注入 `AGENTS.md` + `TOOLS.md`）
- 子代理**只讀** `knowledge_base`，嚴禁直接修改
- 每個子代理只負責其分配的文件（原子化提交）
- 任務完成後自動發送 Announce（Status / Files Modified / Test Summary）

### 1.4 Review Loop 閉環

採用「AI 寫 + AI 審」的自動化閉環，靈感來自 Claude Review Loop：

```
Constructor 🔨 (開發)
       ↓
Expert 🐲 + Sentry 🛰️ (並行審查：邏輯 + 安全 + Eval)
       ↓
  ┌─ PASS → 合併至 src/，BigQ 記錄 Memory
  └─ FAIL → 反饋 Constructor，進入修復循環或觸發老虎機模式
```

**Stop Hook**：若代碼未通過 Eval 指標，Constructor 不得宣稱任務完成。

---

## 2. Git 版本管理與老虎機模式

### 2.1 基本 Git 規範

```bash
# 分支命名
feature/<agent>-<task-id>    # 例: feature/constructor-dts-api
fix/<agent>-<issue-id>       # 例: fix/expert-mt5-encoding
```

### 2.2 檢查點機制 (Checkpoint)

在以下時機**必須**建立 Git 檢查點：

| 時機 | 命令 |
| :--- | :--- |
| 重大代碼修改前 | `git add -A && git commit -m "checkpoint: before <task>"` |
| Eval 通過後 | `git add -A && git commit -m "eval-pass: <eval-id>"` |
| 每日收工 | `git add -A && git commit -m "daily: YYYY-MM-DD"` |

### 2.3 老虎機模式 (Slot Machine Mode)

**核心理念**：重來比修復更高效。AI 的上下文窗口有限，一次錯誤會產生「上下文污染」。試圖修補錯誤代碼會浪費 Token 和窗口空間。

**觸發條件**：
1. Constructor 產出的代碼連續 **2 次** 未通過 Eval
2. Review 發現結構性問題（非小修能解決）
3. 上下文窗口已顯著污染（對話過長、方向偏離）

**執行步驟**：

```bash
# Step 1: 回滾至最近的乾淨檢查點
git reset --hard <checkpoint-hash>

# Step 2: 清理工作區
git clean -fd

# Step 3: 重新派發任務（全新 Session，乾淨上下文）
# BigQ 重新 spawn Constructor，附帶：
#   - 原始需求文檔
#   - 失敗的 Eval 結果（作為反面參考）
#   - 明確的避坑指令
```

**決策流程**：

```
Eval 失敗
  ├── 第 1 次 → Constructor 自行修復
  ├── 第 2 次 → Foreman 介入分析
  └── 第 3 次 → 觸發老虎機模式（回滾 + 全新 Session）
```

---

## 3. 單元測試與 Eval 規範 (EDD)

### 3.1 EDD 生命週期

遵循評估驅動開發 (Evaluation Driven Development) 的 11 步模板：

| 階段 | 步驟 | BigQ 對應動作 |
| :--- | :--- | :--- |
| 定義 | 1. 定義問題 | BigQ 撰寫需求文檔 |
| 定義 | 2. 構建原型 | Constructor 快速 PoC |
| 定義 | 3. 定義性能指標 | BigQ 寫入 `EVALS.md` |
| 定義 | 4. 定義 Evals | Foreman 設計可自動化的評估腳本 |
| 實施 | 5. 構建 PoC | Constructor 實現 |
| 實施 | 6. 插樁 (Instrumentation) | Sentry 配置 Traces + 告警 |
| 迭代 | 7. 運行 Evals | Sentry 自動執行 `pytest` |
| 迭代 | 8. 分析失敗 | Scholar 進行 RCA 分析 |
| 迭代 | 9. 優化系統 | Constructor / Foreman 修復 |
| 迭代 | 10. 部署改進版 | BigQ 合併並記錄 |
| 監控 | 11. 生產環境監控 | Sentry 持續監控 |

### 3.2 測試規範

```
項目根目錄/
  └── tests/
        ├── test_<module>.py      # 單元測試（對應 src/ 中的模組）
        ├── test_integration.py   # 集成測試
        └── conftest.py           # 共用 fixtures
```

**強制規則**：
- 所有合併至 `src/` 的代碼必須通過 `pytest` 掃描
- Eval 指標存儲於 `EVALS.md`，區分 [D1-D4]（開發指標）和 [C1-C4]（採集指標）
- 失敗的 Eval 結果必須記錄至 `GLOBAL_LOG.md` 並觸發 RCA 流程

### 3.3 質量門禁 (Quality Gate)

```
代碼提交
  → pytest 全量通過
  → Expert 🐲 審核通過
  → Eval 指標達標
  → 合併
```

任何一關未過，代碼不得合併。連續失敗則觸發[老虎機模式](#23-老虎機模式-slot-machine-mode)。

---

## 4. 目錄結構與命名規範

### 4.1 項目目錄結構

對齊 `workflow_dev.md` 規範：

```
/home/dts-project/<project_name>/
  ├── src/                  # 源代碼
  │     ├── core/           # 核心業務邏輯
  │     ├── utils/          # 工具函數
  │     └── api/            # 對外接口
  ├── docs/                 # 設計文檔與 API 規範
  ├── tests/                # 測試腳本
  ├── build/                # 編譯產物（Agent 調試用）
  ├── temp/                 # 臨時文件（環境隔離）
  ├── TODO.md               # 任務追蹤清單
  ├── EVALS.md              # Eval 指標定義
  └── CHANGELOG.md          # 版本變更記錄
```

### 4.2 知識庫目錄結構

```
/home/knowledge_base/
  ├── workflow_dev.md                    # 協作開發流程規範
  ├── openclaw_standards.md              # OpenClaw 官方標準
  ├── system_architecture.md             # 系統架構說明
  ├── tech_notes.md                      # 技術筆記
  ├── BIGQ_DEVELOPMENT_PROTOCOL.md       # 本文件
  ├── tech_research/                     # 技術調研報告
  │     ├── openviking_study/
  │     ├── agentic_systems_edd/
  │     ├── review_loop_study/
  │     └── ai_workflow_reshaping/
  └── projects/                          # 項目專屬知識
        └── <project_name>/
```

### 4.3 工作區標準文件

對齊 OpenClaw 官方標準：

| 文件 | 用途 |
| :--- | :--- |
| `AGENTS.md` | 核心指令與 Agent 名冊 |
| `SOUL.md` | 角色定位與邊界 |
| `USER.md` | 用戶畫像與偏好 |
| `IDENTITY.md` | 代理身份標識 |
| `TOOLS.md` | 工具使用指南 |
| `EVALS.md` | Eval 指標定義 |
| `memory/GLOBAL_LOG.md` | 全域實時動態通報 |
| `memory/YYYY-MM-DD.md` | 每日記憶日誌 |

### 4.4 命名規範

| 類型 | 規範 | 示例 |
| :--- | :--- | :--- |
| 源代碼文件 | `snake_case.py` | `mt5_connector.py` |
| 測試文件 | `test_<module>.py` | `test_mt5_connector.py` |
| 技術報告 | `<Topic>_Report.md` | `MT5_Status_Report_20260225.md` |
| 分支名 | `<type>/<agent>-<task>` | `feature/constructor-dts-api` |
| Commit | `<type>: <description>` | `checkpoint: before dts refactor` |

---

## 5. 跨 Agent 溝通機制

### 5.1 記憶分層架構 (OpenViking 思想)

採用「取其神，棄其形」的輕量化實現：

| 層級 | 名稱 | 內容 | Token 消耗 |
| :--- | :--- | :--- | :--- |
| **L0 (Index)** | 記憶索引 | `GLOBAL_LOG.md` 最新條目 | 極低 |
| **L1 (Summary)** | 語義摘要 | 各文件的 `.abstract` 摘要 | 低 |
| **L2 (Full-text)** | 原始詳情 | 完整代碼/報告全文 | 高（按需加載） |

**加載順序**：Agent 啟動時先讀 L0 → 根據任務需要選擇性讀 L1 → 僅在確認匹配時讀 L2。

### 5.2 記憶生命週期

| 優先級 | 名稱 | 內容 | 處理方式 |
| :--- | :--- | :--- | :--- |
| **P0** | 永恆記憶 | 用戶偏好、核心決策、架構定義 | 永久保留 |
| **P1** | 歸檔記憶 | 已完成的項目、過期計劃 | 移入冷存儲 |
| **P2** | 可清理記憶 | 調試日誌、臨時中間狀態 | 定期銷毀 |

### 5.3 GLOBAL_LOG.md 使用規範

`GLOBAL_LOG.md` 是所有 Agent 的**實時動態通報板**，位於 `memory/` 目錄下。

**寫入格式**：

```markdown
## [YYYY-MM-DD HH:MM] <Agent Emoji> <Agent Name>
- **Action**: <動作描述>
- **Status**: Success | Error | In-Progress
- **Files**: <涉及的文件列表>
- **Notes**: <補充說明>
```

**行為閉環**：每個 Agent 在 Action 循環中執行：

```
1. 讀 GLOBAL_LOG.md（了解最新動態）
2. 執行任務
3. 寫 GLOBAL_LOG.md（記錄結果）
```

### 5.4 跨 Agent 信息傳遞模式

| 場景 | 機制 | 示例 |
| :--- | :--- | :--- |
| 任務派發 | `sessions_spawn` + 指令注入 | BigQ → Constructor |
| 結果回報 | Announce 自動回傳 | Constructor → BigQ |
| 狀態同步 | GLOBAL_LOG.md | 所有 Agent 可見 |
| 知識沉澱 | `knowledge_base/tech_notes.md` | Librarian 維護 |
| 架構變更 | `knowledge_base/system_architecture.md` | BigQ 審批後更新 |
| 緊急告警 | Sentry 直接通報 BigQ | Eval 連續失敗 |

### 5.5 溝通反模式（禁止事項）

1. ❌ 子代理之間直接通訊（必須經由 BigQ 中轉或透過 GLOBAL_LOG）
2. ❌ 子代理修改 `knowledge_base` 下的文件（只讀）
3. ❌ 在單一 Agent 中處理衝突目標（應拆分為多個專職 Agent）
4. ❌ 跳過 Eval 直接合併代碼

---

## 附錄 A：完整開發流程圖

```
需求 → BigQ 拆解任務 → 寫入 EVALS.md
                ↓
        並行派發子代理
    ┌────────┼────────┐
    ↓        ↓        ↓
Constructor Librarian Sentry
  (開發)    (調研)   (監控)
    ↓
  代碼完成
    ↓
  並行審查 ←── Expert + Sentry
    ↓
  ┌─ PASS → git commit (eval-pass) → 合併 → 記錄 GLOBAL_LOG
  └─ FAIL → 修復循環 (max 2次) → 老虎機模式 → 回滾 + 重新 spawn
```

## 附錄 B：快速參考卡

| 我要... | 執行... |
| :--- | :--- |
| 開始新功能 | `git checkpoint` → 派發 Constructor |
| 代碼審查 | 並行 spawn Expert + Sentry |
| Eval 失敗 | 查 GLOBAL_LOG → Scholar RCA → 決定修復或老虎機 |
| 記錄知識 | Librarian → `knowledge_base/tech_notes.md` |
| 架構變更 | Foreman 設計 → BigQ 審批 → 更新 `system_architecture.md` |

---

*本手冊由 BigQ ⚡ 制定，基於 OpenViking、EDD、Review Loop 及 OpenClaw 官方標準。隨項目演進持續迭代。*
