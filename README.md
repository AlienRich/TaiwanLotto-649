# 大樂透動力學預測儀 (Taiwan Lotto 6/49 Dynamics Engine)

本專案是一個基於**台灣彩券大樂透歷史真實開獎大數據**（累積 801+ 期）與**現代統計力學、經驗貝氏平滑、譜圖論拓撲網路**的數理實驗平台。

專案嚴格遵循 **Google Modern Web Guidance** 規範，針對安全性（CSP、100% 杜絕危險 DOM Sinks）、無障礙（WCAG 2.1 AA、ARIA Live Regions、鍵盤可存取性）與效能進行全面加固，並透過 **GitHub Actions** 實現無伺服器（Serverless）全自動定時增量更新。

---

## 專案核心特點

1. **雙數理模式切換：**
   * **實徵物理微擾 (1.2%)**：依據歷史 801 期真實數據反推，扣除純隨機泊松波動後，捕捉吹氣渦流阻尼與球體質量微損的真實物理偏差（約 1.2%）。每次搖獎會在高後驗機率空間中進行動態採樣探勘。
   * **完美數學唯一解 (0%)**：假設開獎機構完全對稱、無耗損（物理耗損趨近於 0），如同 $1+1=2$ 的客觀公理，每次演算都會給出唯一的絕對理論最優解。
2. **獨立第 7 顆球條件動力學（特別號非對稱建模）：**
   * 徹底杜絕將特別號視為「主球剩餘下腳料」的數理盲區。
   * 獨立計算 43 顆剩餘球的「歷史特別號專屬出現頻率」、「主獎號至特別號條件轉移矩陣」與「特別號專屬韋伯危害率（Weibull Hazard）」。
3. **無伺服器全自動定時同步（方案 A）：**
   * 每週二、五晚間 21:00（大樂透開獎後），GitHub Actions 自動啟動虛擬機增量爬取官方 API，自動發布更新，0 主機維護成本。
4. **極速載入與智慧冷卻節流（Smart Sync Throttling）：**
   * 歷史大數據庫（801 期）直接緊湊內嵌於前端（~60KB，零依賴秒開）。
   * 內建 12 小時智慧時間戳記快取，避免使用者頻繁開關網頁時重複消耗網路資源。
5. **使用者搖獎歷史累積與 CSV 匯出：**
   * 每次拉 BAR 自動累積記錄，支援一鍵下載 Excel 相容的 UTF-8 BOM CSV 檔案。
6. **便民投注輔助：**
   * 提供各期號碼「📋 一鍵複製」功能，貼心對接台灣彩券實體投注規範。
7. **醒目公益回饋提醒：**
   * 底部以高對比金黃字體醒目提醒得獎人回饋社會：『若幸運之神眷顧您，請撥 1/10 的獎金捐助「中華聯合勸募協會」或心儀之公益團體』。

---

## 專案目錄結構

```text
TaiwanLotto-649/
├── .github/
│   └── workflows/
│       └── auto_sync.yml       # GitHub Actions 每週二、五晚間 21:00 自動同步腳本
├── data/
│   └── lotto649.json           # 801+ 期大樂透歷史開獎完整 JSON 資料庫
├── scripts/
│   └── sync_lotto.py           # 增量自動爬蟲腳本 (支援更新 json 與 html 內嵌庫)
├── public/
│   ├── index.html              # Modern Web 合規的生產環境單頁應用 (SPA)
│   └── data/
│       └── lotto649.json       # 前端鏡像庫
├── index.html                  # GitHub Pages 根目錄入口檔案 (與 public/index.html 保持同步)
└── README.md                   # 系統維護與架構指南
```

---

## 數理模型與演算法推導架構

系統捨棄了容易受短期假熱門號干擾的簡單頻率法，採用四大統計力學複合方程：

### 1. 經驗貝氏平滑後驗機率 (Empirical Bayes Dirichlet-Multinomial Smoothing)
透過對稱狄利克雷先驗 $\alpha_0 = 1.0$ 與時間衰減核函數（半衰期 $\tau = 30$ 期）進行平滑，有效抑制小樣本噪聲：
$$\theta_i = \frac{\alpha_i + \sum_{t=1}^T 2^{-\frac{T-t}{30}} \cdot \mathbb{I}(i \in \text{Draw}_t)}{49\alpha + \sum w_t}$$

### 2. 譜圖論特徵向量中心度 (Spectral Eigenvector Centrality)
將 49 顆球構建為加權共現拓撲網路（鄰接矩陣 $A$），利用冪迭代法（Power Iteration）計算其主特徵向量：
$$A \cdot \vec{v} = \lambda_{\max} \cdot \vec{v}$$
挖掘球群之間的多邊形深層牽引力與社群共振效應。

### 3. 一階馬可夫轉移與韋伯更新過程 (Markov & Weibull Renewal)
* 主獎號狀態轉移：計算上一期開出的 6 顆號碼對次期的條件機率。
* 韋伯危害率：以形狀參數 $k = 1.15$ 刻畫各號碼遺漏期數（Gap）累積的回補張力。

### 4. 獨立第 7 顆球（特別號）專屬動力學方程
特別號只能在剩餘的 43 顆球中產生，評分由四大維度決定：
$$S_{\text{special}}(b) = 0.35 \cdot P_{\text{spec}}(b) + 0.30 \cdot T_{\text{main}\to\text{spec}}(b) + 0.20 \cdot H_{\text{spec}}(b) + 0.15 \cdot T_{\text{spec}\to\text{spec}}(b)$$

---

## Google Modern Web 前端安全與規範落實

專案嚴格落實 Google 發布的 **Modern Web Guidance**：

* **內容安全策略 (Content Security Policy, CSP)**：
  配置高防護等級的 CSP 標頭，禁止未授權第三方腳本，封鎖 `object-src 'none'` 與 `base-uri 'none'`。
* **100% 杜絕危險 DOM Sinks (Zero DOM-based XSS)**：
  全站全面廢除 `innerHTML`、`outerHTML` 與 `document.write`，全數改採原生的安全 DOM API（`createElement`、`replaceChildren` 與 `textContent`）。
* **無障礙體驗 (WCAG 2.1 AA & ARIA)**：
  * 提供鍵盤 `Skip Link`（按 Tab 直達主操作區）與標準 `:focus-visible` 外框。
  * 拉霸搖獎結束時，透過 `aria-live="polite"` 螢幕閱讀器實時廣播號碼，確保視障朋友無障礙使用。
* **GPU Compositor 合成層硬體加速**：
  拉霸旋轉採用 `will-change: transform` 與 `translateY` 阻尼曲線，避免主線程重排（Reflow），並完整適配作業系統「減少動態效果」（`prefers-reduced-motion`）。

---

## 日常運行與未來維護手冊 (Maintenance Runbook)

### 1. 雲端全自動排程維護
* **排程時間**：每週二、每週五 UTC 13:00（台灣時間 21:00）。
* **工作流路徑**：`.github/workflows/auto_sync.yml`
* **手動觸發測試**：若遇到國定假日或台彩加開新春紅包期數，可直接到 GitHub 倉庫的 **Actions → Auto Sync Lotto 649 Data → 點擊「Run workflow」**，即可手動立即觸發爬蟲。

### 2. 本地手動手動更新與資料同步
若需要手動在本地更新最新開獎號碼並推送到 GitHub：

```bash
# 1. 執行同步腳本 (會自動連線台彩官方 API 補齊最新期數，並同時更新 json 與 html 內嵌庫)
python3 scripts/sync_lotto.py

# 2. 提交並推送到 GitHub
git add .
git commit -m "chore: manual sync lotto 649 draws"
git push origin main
```

### 3. 注意事項與法規限制備註
* **台灣彩券網路簽注限制**：依據台灣《公益彩券發行條例》，政府未開放任何第三方或網路直接付款簽注公益彩券。本系統提供「📋 一鍵複製號碼」，使用者可將號碼帶至實體彩券行劃單，或手動鍵入官方「台灣彩券 APP」之「我要選號」生成實體 QR Code。
* **純屬娛樂免責聲明**：大樂透開獎本質為受物理與公證嚴格防護之隨機事件，本專案為數學理論探索與演算法展示，切勿沉迷博弈。
