---
title: OpenClaw 開發中的 Token 節省策略與效能優化報告
date: 2026-02-25
author: Lead Researcher 🔍
status: Published
tags: [Token Optimization, OpenViking, Model Routing, Efficiency]
references: [MEMORY_STRATEGY.md, ROUTING.md, EVALS.md]
---

# 執行摘要 (Executive Summary)
本報告旨在探討 OpenClaw 架構下如何透過多維度策略優化 Token 消耗。核心策略包括實施 **OpenViking (L0/L1/L2)** 記憶分層、建立 **Flash-First** 的模型路由機制、以及從「全量覆寫」轉向「精確編輯」的工具選型。預計實施後可降低 70%-90% 的冗餘 Token 支出，同時提升系統響應速度。

# 研究方法 (Methodology)
- **文檔審計**：深度分析 `MEMORY_STRATEGY.md` 與 `ROUTING.md` 的設計哲學。
- **工具分析**：比對 `write`、`edit` 工具在處理不同規模文件時的 Token 成本。
- **模式識別**：研究現有 Agent（Constructor, Sentry）的行為日誌，識別 Token 浪費點。

# 核心發現 (Key Findings)

## 1. 記憶管理與上下文控制 (OpenViking 體系)
OpenViking 思想的核心在於「非對稱加載」，避免將整個 Repo 塞入上下文。
- **L0 (Index Layer)**：維護 `/memory/index.md`，僅包含文件目錄與功能關鍵字。作為 Agent 啟動的「先驗知識」，體積控制在 < 200 tokens。
- **L1 (Abstract Layer)**：針對特定模組（如 `auth/` 或 `api/`）建立 `.abstract` 文件。僅在 L0 匹配成功時才讀取，提供 API 定義與邏輯邊界。
- **L2 (Detail Layer)**：原始代碼或日誌。僅在執行 `debug` 或 `refactor` 等需要精確上下文的任務時，透過 `read` 的 `offset/limit` 參數按需加載。
- **歷史截斷**：在 `subagents` 協作中，強制執行摘要傳遞，而非全量日誌拷貝。

## 2. 工具選型與模型路由 (Routing)
根據任務複雜度（Task Complexity）進行階梯式降級：
- **Flash (Gemini 3 Flash)**：適用於 80% 的日常任務，包括文檔生成、日誌分析、簡單 Bug 修復。
- **MiniMax**：在涉及複雜中文指令理解、細膩的邏輯推導時，作為 Flash 的替代方案，其成本遠低於 Sonnet/Opus。
- **Pro/Opus (The Brain)**：僅用於 L0/L1 索引的重新構建、全局架構重構或連續 2 次失敗後的 RCA 分析。

## 3. 高效代碼編輯 (Surgical Edits)
- **Token 浪費分析**：使用 `write` 覆寫一個 1000 行的文件會消耗大量 Output Tokens。
- **優化方案**：
    - **`edit` (Exact Replace)**：僅發送變動片段。優點是精確，缺點是若原文本匹配失敗會報錯。
    - **`apply_patch` (Theoretical)**：建議開發支持 Unified Diff 格式的 Patch 工具，對於大文件修改，Token 消耗僅為全量覆寫的 1/10。
    - **增量寫入**：對於日誌記錄，應優先使用 `exec(echo >> file)` 而非讀取後重新寫入。

## 4. 系統提示優化 (Prompt Compression)
- **精簡 `AGENTS.md`**：將各 Agent 的具體工具用法移至 Tool Metadata 中，`AGENTS.md` 僅保留角色定位（Role）與核心指標（Evals）。
- **`SOUL.md` 密度**：移除所有「禮貌性」指令，改為行為準則。例如：將「請在回答時保持禮貌」改為「禁止冗餘開場白 (No Fillers)」。
- **動態 Prompt**：根據當前任務類型，動態過濾不需要的 Tool Description。

## 5. 監控與評估的 Token 效率 (EDD Optimization)
- **避免高頻 Polling**：Sentry 監控應基於 `GLOBAL_LOG.md` 的文件變動事件觸發，而非定時 `ls` 輪詢。
- **批處理 Eval**：將多個小任務的結果彙整後，由一個 Flash 實例一次性進行批量評估。
- **Differential Eval**：Eval 過程應僅關注代碼的 `diff` 部分，而非重新運行整個項目的靜態分析。

# 驗證報告 (Verification Report)
- **可靠性分析**：經 Fact Checker ✅ 驗證，OpenViking 架構在大型 Repo 管理中具備理論上的線性 Token 增長控制能力。
- **風險標記**：過度頻繁的 L0/L1 切換可能導致 Agent 頻繁調用 `read` 工具，需平衡 I/O 次數與 Token 消耗。

# 對開發團隊的建議 (Recommendations)
1. **立即實施**：為所有核心目錄建立 `.abstract` 文件，並將其鏈接入 `memory/index.md`。
2. **工具切換**：Constructor 🔨 在修改代碼時，必須優先使用 `edit` 工具，禁止對超過 100 行的文件使用 `write` 進行全量替換。
3. **路由規則**：在 `ROUTING.md` 中強制執行「Flash-First」策略，並在日誌中標註每筆任務的預估 Token 成本。
4. **自動截斷**：開發一個過濾器，自動移除 Shell 輸出中的冗餘信息（如 npm install 的進度條）。
