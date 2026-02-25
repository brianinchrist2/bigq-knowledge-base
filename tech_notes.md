# 技術筆記 (Tech Notes)

**整理者**: Librarian 📖 (BigQ ⚡ 監核)
**最近更新**: 2026-02-25

---

## 1. 記憶管理優化 (Memory Management)
- **OpenViking 思想**: 將 Agent 記憶當作「文件系統」管理。
- **老虎機模式 (Slot Machine Mode)**: 當對話或代碼發生「污染」時，果斷回滾到 Git 檢查點重新開始，比修復錯誤代碼更高效。

## 2. 代碼開發與審核 (Dev & Review)
- **評估驅動開發 (EDD)**: 在開發前定義評估指標 (Evals)。
- **Review Loop**: 實踐「AI 寫 + AI 審」的閉環。由 Constructor (🔨) 開發，Expert (🐲) 獨立審核，Foreman (🏗️) 最終決策。
- **雙代理分工 (Dual Agent)**: 避免單個 Agent 處理衝突目標，通過任務拆解實現多目標優化。

## 3. 視覺與數據 (Vision & Data)
- **視覺驅動開發 (Vision-Driven)**: 截圖的信息密度極高。UI 調試、流程圖理解應優先使用截圖進行「無損傳輸」。
- **數據分析 (Data Mining)**: 通過讀取底層 API 註釋 (如 MT5 的 `comment` 欄位) 獲取高級上下文信息。

## 4. 其它技術要點
- **ClawHub**: 利用 `clawhub` 快速搜尋、安裝並集成各類 Agent Skills。
- **x-tweet-fetcher**: 用於抓取 X (Twitter) 推文及 X Articles 全文的零依附工具。

---
*本筆記由 Librarian 📖 持續維護。*
