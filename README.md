# Wealthfolio - 系統架構與開發藍圖 (Architecture & Roadmap)

這份文件旨在協助未來接手或參與開發的工程師，快速了解 Wealthfolio 專案的系統架構、核心設計理念、資料流向以及未來的開發藍圖 (Roadmap)。

---

## 1. 系統概覽 (System Overview)

Wealthfolio 是一個專為個人設計的資產管理、借貸計算與財務預測工具。為了達成**輕量化、免費託管與快速迭代**的目標，本專案採用了無伺服器 (Serverless) 的輕量級架構：

- **前端 (Frontend):** 採用純原生 Vanilla HTML, CSS, JavaScript 開發的單頁應用程式 (SPA)。已具備 Progressive Web App (PWA) 能力，可安裝於手機桌面。
- **後端 (Backend):** 採用 Google Apps Script (GAS) 作為 API 伺服器，負責處理前端請求並與資料庫溝通。
- **資料庫 (Database):** 採用 Google Sheets 作為資料儲存中心，方便使用者在無 UI 的情況下也能直接檢視與修改原始資料。

---

## 2. 系統架構圖與資料流 (Architecture & Data Flow)

```mermaid
graph TD
    A[Frontend PWA<br>index.html] <-->|HTTPS GET/POST<br>JSON| B(Google Apps Script<br>程式碼.js)
    B <-->|Read/Write| C[(Google Sheets Database)]
    
    subgraph Google Sheets
        C1(借貸與現金參數)
        C2(台股 / 美股現狀)
        C3(台股 / 美股交易紀錄 Ledger)
        C4(淨值歷史紀錄)
    end
    C --- C1
    C --- C2
    C --- C3
    C --- C4
    
    subgraph Frontend Modules
        F1(Dashboard UI)
        F2(Loan & Compound Calculator)
        F3(Holdings & Market Split)
        F4(Data Parser & State)
    end
    A --- F1
    A --- F2
    A --- F3
    A --- F4
```

---

## 3. 核心設計模式與機制 (Core Mechanisms)

為了確保系統的穩定性與擴充性，Wealthfolio 實作了以下幾個關鍵機制：

### 3.1 雙寫入帳本系統 (Dual-write Ledger System)
過去的記帳往往只更新「庫存現況」，導致歷史軌跡遺失。現在採用了雙寫模式：
- 當前端送出 `addBuyRecord` 時，後端會先將交易明細寫入 `[市場]交易紀錄` (Ledger Sheet)。
- 接著，後端會同步去更新該股票在主表 (例如 `台股` 頁籤) 的「庫存股數」與「持有成本」。
- 具備 `syncLedger()` 自動校正功能，可隨時根據 Ledger 重新計算並覆寫主表的庫存，確保資料 100% 準確。

### 3.2 動態表頭解析 (Dynamic Header Parsing)
為了避免使用者在 Google Sheets 中新增/刪除欄位導致程式崩潰，GAS 後端實作了 `getHeaderIndices()`。程式不依賴寫死的欄位字母 (如 A 欄、B 欄)，而是透過搜尋表頭名稱（如「台股代碼」、「現價」、「持有成本」）來動態定位資料，大幅提升了容錯率。

### 3.3 前端運算卸載 (Frontend Calculation Offloading)
為了提升操作流暢度，所有的「金融計算」（包含信貸月還款額、定期定額複利模擬、資產配置比例圓餅圖/橫條圖計算）皆移至前端 JavaScript 執行。GAS 僅負責拉取使用者的初始參數與股票庫存清單。

### 3.4 歷史軌跡自動快照 (Automated Net Worth Snapshot)
GAS 內建 `recordDailyHistory()` 函式，建議在 Google Apps Script 中設定**每日觸發器 (Daily Time-driven Trigger)**，系統會在每天自動結算當下的台股市值、美股市值與現金，寫入「淨值歷史」頁籤，作為未來繪製資產成長曲線的基石。

---

## 4. 檔案與目錄結構 (File Structure)

專案目錄保持極簡，主要檔案如下：

* **`index.html`**: 專案的核心前端檔案。包含了所有的 UI 結構 (HTML)、樣式 (CSS, 採 CSS Variables 定義的主題)，以及所有的邏輯互動 (JavaScript)。
* **`程式碼.js` (GAS)**: 後端控制器。包含 `doGet()` 渲染頁面、`getData()` 取得資料 API，以及寫入/同步交易的邏輯。
* **`Google sheet 邏輯.md`**: 紀錄試算表內部公式運作邏輯的文件（主要用於借貸與資產部位的原始 Google Finance 串接邏輯）。
* **`manifest.json` / `service-worker.js` / Icons**: 負責將網頁轉化為 PWA 的核心設定檔，提供離線快取機制與加入主畫面功能。

---

## 5. 未來開發藍圖 (Roadmap)

對於接下來接手的工程師，以下是 Wealthfolio 可以持續進化的方向，依優先級排列：

### Phase 1: 視覺化與互動增強 (Data Visualization & UX)
- [ ] **資產歷史圖表 (Historical Charts):** 在前端導入輕量級圖表庫 (如 Chart.js)，讀取「淨值歷史」頁籤，繪製使用者的資產成長曲線。
- [ ] **現金流日曆 (Cashflow Calendar):** 將即將到來的信貸還款日、預期股息發放日視覺化。
- [ ] **離線與快取優化 (Offline PWA):** 增強 `service-worker.js` 的快取策略，將 API 回傳的 JSON 存入 `localStorage` 或 `IndexedDB`，實現秒開 App 與離線檢視。

### Phase 2: 功能擴充 (Feature Expansion)
- [ ] **股息追蹤系統 (Dividend Tracker):** 目前僅追蹤資本利得 (Capital Gains)，未來需在 Ledger 中新增 "Dividend" 交易類型，並於前端分開顯示未實現損益與已實現股息。
- [ ] **多帳戶/跨幣別管理 (Multi-currency & Accounts):** 支援加密貨幣 (Crypto) 頁籤，以及處理 USD/TWD 即時匯率換算的資產統整功能。
- [ ] **滑動操作與手勢 (Swipe Gestures):** 在庫存清單引入向左滑動即可「新增買賣/刪除」的手勢操作，提升手機端體驗。

### Phase 3: 架構升級 (Architecture Upgrades)
- [ ] **即時報價 API 替代方案:** 目前高度依賴 Google Finance 函式，若遇到延遲或 #N/A 時會影響體驗。可評估在 GAS 整合 Yahoo Finance API 或是其他第三方報價 API 進行後端快取。
- [ ] **前端框架導入 (Framework Migration):** 若專案規模與元件持續擴張，可考慮將 `index.html` 拆解，並使用 Vite + Vue3 或 React 進行重構，再透過 CI/CD 打包後部署。

---

> **給未來工程師的建議 (Note to Future Devs):**  
> Wealthfolio 的核心精神是 **「簡潔、高效、行動優先」**。在增加新功能時，請務必兼顧 UI 的高級感（Premium Feel）與效能。任何更動前，請確保能與 Google Sheets 的 `[市場]交易紀錄` 雙寫機制完美相容，絕不能破壞使用者的記帳信任感。
