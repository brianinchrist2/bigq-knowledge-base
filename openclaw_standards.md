# OpenClaw 官方標準與規範 (LLM-Native)

**整理自**: OpenClaw Official Documentation & Community Showcase
**整理者**: BigQ ⚡ (CTO)
**日期**: 2026-02-25

---

## 1. 子代理協同 (Sub-Agents)
- **Orchestrator 模式**: 主代理 (Depth 0) 派遣子代理 (Depth 1) 執行任務。若 `maxSpawnDepth >= 2`，子代理可進一步派遣工人代理 (Depth 2)。
- **隔離性**: 子代理擁有獨立的 Session 和 Context（僅注入 `AGENTS.md` + `TOOLS.md`）。
- **回傳機制**: 任務完成後自動發送 `Announce` 匯報，包含 Status, Result 與 Stats。

## 2. 工作區標準文件 (Standard Files)
- `AGENTS.md`: 核心指令與記憶使用規範。
- `SOUL.md`: 角色定位與邊界。
- `USER.md`: 用戶畫像與偏好。
- `IDENTITY.md`: 代理身份標識（名稱、Emoji）。
- `TOOLS.md`: 工具使用指南（非控制邏輯）。
- `HEARTBEAT.md`: 心跳檢查清單。
- `memory/YYYY-MM-DD.md`: 每日記憶日誌。

## 3. 高級協作模式 (Community Patterns)
- **Kev's Dream Team**: 採用 Opus 作為總調度，多個 Codex/Flash 作為專業工人的架構。
- **Review Loop**: 實施「開發 -> 審核 -> 反饋」的閉環自動化（詳見 `Claude_Review_Loop_Analysis.md`）。

## 4. 關鍵工具 (Standard Tools)
- `sessions_spawn`: 啟動異步子代理任務。
- `apply_patch`: (需手動開啟) 用於精確的多文件補丁操作。

---
*本文件旨在確保 BigQ 體系與 OpenClaw 官方演進路徑保持 100% 兼容。*
