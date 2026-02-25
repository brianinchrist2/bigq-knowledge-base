# Markdown.New 技術分析報告

> **研究主題**：markdown.new 工具對研究效率與 Token 節省的具體貢獻  
> **分析目標**：https://markdown.new/  
> **產出日期**：2026-02-25  
> **報告類型**：技術調研 / 工具評估

---

## 摘要

Markdown.new 是 Cloudflare 推出的 URL 到 Markdown 轉換服務，宣稱可實現相比原始 HTML 減少 80% Token 的效果。本報告深入分析其技術原理、三層轉換管線，並評估其對研究團隊的價值及與 OpenClaw 的整合建議。

---

## 1. Token 節省原理

### 1.1 核心原理：去除 HTML 結構雜訊

Markdown.new 的 Token 節省並非壓縮演算法，而是**結構簡化**。HTML 文件包含大量對 AI 無用的標記語言：

| 範例內容 | HTML Token 數 | Markdown Token 數 |
|---------|---------------|-------------------|
| `<h2 class="section-title" id="about">About Us</h2>` | 12-15 | 3 (`## About Us`) |
| 整篇部落格文章 | ~16,180 | ~3,150 |

### 1.2 節省效果的關鍵因素

1. **移除屬性**：HTML 標籤的 `class`、`id`、`style`、`data-*` 等屬性對語義無貢獻
2. **簡化標籤**：`<div>`、`<span>`、`<p>` 等容器標籤被完全移除
3. **保留語義結構**：標題、列表、連結、表格等關鍵語義被轉換為精簡的 Markdown 語法
4. **去除干擾**：廣告追蹤腳本、樣式表、Meta 標籤等非內容元素被過濾

### 1.3 量化效益

- **Token 減少**：80%（官方數據）
- **上下文窗口利用率**：提升 5 倍（相同預算可處理 5 倍內容量）
- **回應速度**：0.1–0.6 秒

---

## 2. 三層轉換管線

Markdown.new 採用**智慧 fallback 機制**，依序嘗試三種轉換方式，以最快的成功方法為準：

### 2.1 優先級架構

```
┌─────────────────────────────────────────────────────────────┐
│                    请求进入                                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                ┌─────────────────────────────┐
                │  Tier 1: Markdown for Agents │
                │  Accept: text/markdown      │
                └─────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                 成功                   失敗
                    │                   │
                    ▼                   ▼
                ┌─────────┐   ┌─────────────────────────────┐
                │  返回   │   │  Tier 2: Workers AI         │
                │ Markdown│   │  toMarkdown()               │
                └─────────┘   └─────────────────────────────┘
                                         │
                               ┌─────────┴─────────┐
                               │                   │
                            成功                   失敗
                               │                   │
                               ▼                   ▼
                           ┌─────────┐   ┌─────────────────────────────┐
                           │  返回   │   │  Tier 3: Browser Rendering  │
                           │ Markdown│   │  Headless Browser           │
                           └─────────┘   └─────────────────────────────┘
```

### 2.2 各層級詳細說明

#### Tier 1：Markdown for Agents（首選）

```javascript
fetch(url, { headers: { Accept: "text/markdown" } })
```

- **原理**：發送帶有 `Accept: text/markdown` 標頭的請求
- **前提**：目標網站須啟用 Cloudflare Markdown for Agents
- **優勢**：零解析延遲，邊緣節點直接返回 Markdown
- **適用場景**：Cloudflare 托管的網站

#### Tier 2：Workers AI（第一 fallback）

```javascript
env.AI.toMarkdown([{ name: "page.html", blob: htmlBlob }])
```

- **原理**：將 HTML 直接傳給 Cloudflare Workers AI 的 `toMarkdown()` 模型
- **優勢**：無需重新 fetch，速度快
- **適用場景**：一般靜態 HTML 頁面

#### Tier 3：Browser Rendering（最終 fallback）

```javascript
POST /browser-rendering/markdown
{ "url": "https://..." }
```

- **原理**：使用 Headless Browser 完整渲染頁面
- **延遲**：額外 1-2 秒
- **適用場景**：JavaScript 驅動的動態內容（SPA、SSR 頁面）

### 2.3 轉換控制參數

| 參數 | 值 | 預設 | 說明 |
|------|-----|------|------|
| `method` | `auto` / `ai` / `browser` | `auto` | 強制指定轉換方法 |
| `retain_images` | `true` / `false` | `false` | 是否保留圖片 |

---

## 3. 對研究團隊的價值

### 3.1 應用場景

| 場景 | 價值說明 |
|------|----------|
| **AI 代理網頁摘要** | 為代理提供乾淨的輸入格式，提升摘要品質 |
| **RAG 管道** | 產生結構化的文檔塊，便於向量化和檢索 |
| **訓練數據準備** | 清理網頁雜訊，產生高質量訓練範例 |
| **文檔遷移** | 將現有網頁轉為 Markdown 格式 |
| **知識庫建設** | 快速將公開資料轉為可讀格式存儲 |
| **研究工具** | 自動化的網頁內容擷取與結構化 |

### 3.2 整合工作流程建議

```
研究目標 → 網頁清單 → markdown.new 轉換 → 品質審核 → 知識庫存儲
                              │
                              ▼
                      ┌───────────────┐
                      │ Token 節省 80% │
                      │ 提升 5x 上下文  │
                      └───────────────┘
```

### 3.3 限制與注意事項

- **僅支援公開 URL**：需要登入或付費的頁面無法存取
- **速率限制**：每日 500 請求/IP，大規模使用需自托管
- **圖片預設排除**：需明確啟用 `retain_images=true`
- **大型頁面**：可能遭截斷
- **robots.txt 遵守**：應尊重目標網站的存取政策

---

## 4. 與 OpenClaw 的集成建議

### 4.1 當前 web_fetch 工具分析

現有 `web_fetch` 工具已支援 `extractMode: markdown`，但其底層機制與 markdown.new 不同：

| 特性 | 現有 web_fetch | markdown.new |
|------|---------------|---------------|
| Token 節省 | 有限 | 80% |
| 三層 fallback | 否 | 是 |
| 原生 Accept 協商 | 否 | 是 |
| Browser Rendering | 否 | 是 |
| 速率限制 | 無明確限制 | 500/日/IP |

### 4.2 集成建議

#### 方案 A：作為首選轉換引擎（推薦）

```javascript
// 將 markdown.new 作為 web_fetch 的預設轉換器
async function fetchMarkdown(url, options = {}) {
  const method = options.method || 'auto';
  const retainImages = options.retainImages || false;
  
  const params = new URLSearchParams({
    method,
    retain_images: retainImages
  });
  
  const response = await fetch(`https://markdown.new/${url}?${params}`);
  return {
    content: await response.text(),
    tokenCount: response.headers.get('x-markdown-tokens'),
    rateLimit: response.headers.get('x-rate-limit-remaining')
  };
}
```

**優點**：
- 立即獲得 80% Token 節省
- 統一的轉換介面
- 內建 token 計數與速率限制追蹤

**缺點**：
- 依賴外部服務
- 速率限制（可透過自托管解決）

#### 方案 B：混合模式

維持現有 web_fetch，同時支援 markdown.new 作為可選增強：

```javascript
// 使用時
web_fetch(url, { useMarkdownNew: true, method: 'auto' })
```

#### 方案 C：自托管部署

對於大規模研究需求，可自托管 Cloudflare Workers 開源實現：

- **好處**：無速率限制、內部部署、資料隱私
- **成本**：需要 Cloudflare Workers 配額

### 4.3 具體改進建議

1. **新增 `provider` 參數**：讓使用者選擇轉換引擎（`default` / `markdown-new` / `browser`）
2. **整合 token 計數**：在返回結果中包含 `x-markdown-tokens` 資訊
3. **智慧 fallback**：當 primary 失敗時，嘗試 markdown.new 作為 fallback
4. **速率限制處理**：優雅處理 429 錯誤，建議用戶切換到自托管方案

---

## 5. 結論

### 5.1 關鍵發現

1. **Token 節省 80%** 來自於去除 HTML 結構雜訊，而非壓縮
2. **三層轉換管線** 提供了智慧 fallback，平衡速度與相容性
3. **對研究團隊** 有明確價值，特別是 RAG 管道和知識庫建設
4. **建議整合** 到 OpenClaw 的 web_fetch 工具中作為首選轉換引擎

### 5.2 下一步行動

- [ ] 在 OpenClaw 中新增 `useMarkdownNew` 選項到 web_fetch
- [ ] 測試 markdown.new 與現有轉換的品質差異
- [ ] 評估自托管需求與成本
- [ ] 更新工具文檔說明

---

## 參考資源

- 官方網站：https://markdown.new/
- 技術文檔：https://developers.cloudflare.com/markdown/
- 開源實現：https://github.com/cloudflare/markdown-for-agents

---

*報告產出：Subagent (Lead Researcher)*  
*遵循協議：BGQ_RESEARCH_PROTOCOL.md*
