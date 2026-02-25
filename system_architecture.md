# BigQ 系統架構說明書 (System Architecture)

**版本**: v1.0.0
**負責人**: BigQ ⚡ (CTO)
**日期**: 2026-02-25

---

## 1. 核心拓撲 (Sub-agent Roster)
系統採用「主從式」架構，由 BigQ 進行高層調度，專職子 Agent 負責執行。

| 角色 | 代號 | 模型 | 職責 |
| :--- | :--- | :--- | :--- |
| **總工程師** | `Constructor` 🔨 | Flash | 主力代碼編寫與功能實現。 |
| **安全/審核** | `Expert` 🐲 | MiniMax | 代碼質量審核與中文邏輯優化。 |
| **架構師** | `Foreman` 🏗️ | Sonnet | 複雜系統重構與長期規劃。 |
| **研究員** | `Librarian` 📖 | Flash | 外部知識採集與調研歸檔。 |
| **監控員** | `Sentry` 🛰️ | Flash | 系統健康度與 Eval 指標監測。 |

## 2. 記憶管理 (OpenViking 思想)
- **L0 (Index)**: 每次對話優先加載 `memory/GLOBAL_LOG.md`。
- **L1 (Abstract)**: 文件級別的 `.abstract` 摘要。
- **L2 (Details)**: 按需讀取具體代碼或報告全文。

## 3. 開發規範 (Based on `workflow_dev.md`)
- **項目路徑**: `/home/dts-project/<project_name>/`
- **源碼**: `src/`
- **測試**: `tests/`
- **任務**: `TODO.md`

## 4. 質量門禁 (QA & Evals)
- 實施 **EDD (評估驅動開發)**。
- 所有代碼變更必須通過 `pytest` 且經由 **Expert (🐲)** 審核後方可合併。
- 採用 **Review Loop** 閉環：開發 -> 審核 -> 反饋 -> 修復。

---
*本說明書將隨項目重大更新而持續迭代。*
