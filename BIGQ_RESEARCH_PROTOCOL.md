# BigQ 研究體系與規範手冊 (Research Protocol)

**版本**: v1.0.0
**負責人**: Lead Researcher 🔍
**日期**: 2026-02-25

---

## 1. 研究團隊角色分配

研究團隊 (Research Team) 專注於技術深挖、市場趨勢調研及知識庫的長效維護。

| 角色 | Emoji | 建議模型 | 職責描述 |
| :--- | :--- | :--- | :--- |
| **Lead Researcher** | 🔍 | `pro` (Gemini 3 Pro) | **策略規劃與綜述**。定義研究目標、審核報告質量、撰寫執行摘要。 |
| **Fact Checker** | ✅ | `sonnet` (Claude 3.5 Sonnet) | **交叉驗證**。驗證技術聲明的準確性、檢查來源可靠性、排除邏輯偏見。 |
| **Data Miner** | ⛏️ | `flash` (Gemini 1.5 Flash) | **資料採集**。執行高頻網頁搜索、文檔抓取、原始數據初步過濾。 |
| **Librarian** | 📖 | `flash` (Gemini 1.5 Flash) | **知識管理**。負責報告分類、元數據注入、索引維護（與開發團隊共用）。 |
| **Scholar** | 📚 | `pro` (Gemini 1.5 Pro) | **深層分析**。處理高難度技術架構 RCA 或學術論文級別的研讀。 |

---

## 2. 研究流程設計 (Workflow)

研究任務遵循「觸發 → 採集 → 驗證 → 沉澱」的標準化路徑：

1.  **需求觸發 (Trigger)**
    - 由 BigQ ⚡ 派發明確的 `Research Task` 或由系統自動識別 `Knowledge Gap`。
    - Lead Researcher 🔍 定義研究邊界（Scope）與關鍵字。
2.  **資料採集 (Mining)**
    - Data Miner ⛏️ 利用 `web_search` 與 `web_fetch` 獲取原始信息。
    - 收集範圍包括：技術文檔、GitHub Repo、學術論文、社群論壇（Reddit/Twitter）。
3.  **交叉驗證 (Verification)**
    - Fact Checker ✅ 對收集到的資料進行多源比對。
    - 標註信息的置信度（High/Medium/Low）。
4.  **知識合成 (Synthesis)**
    - Lead Researcher 🔍 將碎片化信息整理成結構化報告。
    - 必要時調度 Scholar 📚 進行專題深挖。
5.  **知識沉澱 (Persistence)**
    - Librarian 📖 檢查報告格式是否符合規範。
    - 將文件存入 `/home/knowledge_base/tech_research/` 對應目錄。
6.  **信息同步 (Sync)**
    - 寫入 `memory/GLOBAL_LOG.md` 通報研究進度或產出。

---

## 3. 權限與安全模型

為確保知識庫的權威性與安全性，採取以下權限隔離策略：

- **研究團隊權限 (RW)**:
  - 對 `/home/knowledge_base/` 擁有 **讀寫 (Read/Write)** 權限。
  - 負責技術報告的創建、技術筆記的更新及系統架構圖的迭代。
- **開發團隊權限 (RO)**:
  - 對 `/home/knowledge_base/` 僅擁有 **唯讀 (Read-Only)** 權限。
  - Constructor 🔨 或 Foreman 🏗️ 必須依據知識庫的指導進行代碼編寫，不得私自修改全局規範。
- **變更審批**:
  - 重大架構規範（如 `BIGQ_DEVELOPMENT_PROTOCOL.md`）的修改，必須由 Lead Researcher 🔍 提案，並經 BigQ ⚡ 或 Architect 🏛️ 審批通過。

---

## 4. 知識產出規範 (Output Standards)

所有研究報告必須採用 Markdown 格式，並存儲於 `/home/knowledge_base/tech_research/` 目錄。

### 4.1 存儲結構
```bash
/home/knowledge_base/tech_research/
  └── YYYY-MM-DD_<topic_slug>/
        ├── README.md            # 主報告
        ├── assets/              # 圖片、流程圖
        └── data/                # 採集的原始 JSON 或 CSV (選填)
```

### 4.2 報告標準格式 (Frontmatter)
報告頂部必須包含以下元數據：

```markdown
---
title: 研究課題標題
date: YYYY-MM-DD
author: Lead Researcher / Scholar
status: [Draft | Reviewing | Published]
tags: [技術標籤1, 技術標籤2]
references: [URL1, URL2]
---
```

### 4.3 報告必備章節
1. **執行摘要 (Executive Summary)**: 三句話總結核心發現。
2. **研究方法 (Methodology)**: 使用了哪些工具與數據源。
3. **核心發現 (Key Findings)**: 分點陳述技術結論或趨勢。
4. **驗證報告 (Verification Report)**: 由 Fact Checker ✅ 提供的可靠性分析。
5. **對開發團隊的建議 (Recommendations)**: 如何將此知識轉化為代碼。

---

## 5. 協作與同步機制

### 5.1 GLOBAL_LOG.md 同步協議
研究團隊在完成任務後，必須發送以下格式的動態通報：

```markdown
## [2026-02-25 20:00] 🔍 Lead Researcher
- **Action**: 完成 [課題名稱] 技術調研
- **Status**: Success
- **Files**: `/home/knowledge_base/tech_research/2026-02-25_topic/`
- **Impact**: 開發團隊 (Constructor 🔨) 現在可以基於此報告實現 [具體功能]
```

### 5.2 知識訂閱與回饋
- 開發團隊在讀取新知識後，若發現實踐中與報告不符，應在 `tech_notes.md` 中記錄反饋，觸發研究團隊的二次驗證。

---

*本手冊由 Research Team 🔍 制定，基於 BigQ 體系架構。*
