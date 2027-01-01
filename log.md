## [2026-11-17] ingest | 彰化銀行財經理財晨訊（2026-11-16）
- 將上傳的 `財經理財晨訊20261116.pdf` 完整文字與數據存檔至 `raw/chb-morning-briefing-2026-11-16.md`（唯讀來源）。
- 依 `AGENTS.md` 規範建立 `wiki/chb-morning-briefing-2026-11-16.html`，彙整美歐亞市場回顧、高盛／美銀觀點分歧與重點商品個股行情。
- 更新 `index.html`，新增「財經與市場研究」分類與頁面索引連結。

## [2026-11-17] ingest | 11/16–11/17 三大面向金融新聞匯入
- 聯網蒐集 11/16–11/17 美國總經與 Fed、台股與輝達半導體、國際匯市與原物料三篇新聞，存檔至 `raw/us-macro-fed-warsh-2026-11-16.md`、`raw/tw-stock-nvidia-2026-11-16-17.md` 與 `raw/global-fx-commodities-2026-11-16-17.md`。
- 編譯產出對應 Wiki 頁面 `wiki/us-macro-fed-warsh-2026-11-16.html`、`wiki/tw-stock-nvidia-2026-11-16-17.html`、`wiki/global-fx-commodities-2026-11-16-17.html`（含 MathJax 與雙向交叉連結），並更新 `index.html`。

## [2026-11-17] note | 11/16–11/17 全球金融市場日報統整筆記
- 嚴格依據 `wiki/` 現有 4 篇財經條目彙整產出 `notes/financial-daily-2026-11-16-17.md`，每段論點皆附上 `[條目名稱](../wiki/xxx.html)` 來源標記，並於文末列出待擴充外部文獻與 Ingest 指令。

## [2026-11-17] slide | 11/16–11/17 全球金融市場日報簡報
- 依 `notes/financial-daily-2026-11-16-17.md` 萃取 7 頁簡報大綱至 `slides/drafts/financial-daily-2026-11-16-17-slides.md`。
- 轉換產出深色量化金融風格 Reveal.js 簡報 `slides/html/financial-daily-2026-11-16-17-slides.html`（含 MathJax 公式與 `assets/slides.css`）。

## [2026-11-17] note | 2026-11-17 全球金融市場日報（11-17-daily-report.md）
- 嚴格依據 `wiki/` 現有 4 篇條目產出 `notes/11-17-daily-report.md`，並依防腦補原則明確標示「澳洲央行升息」與「美國 CPI 細項」尚無收錄，於文末附上官方與財經參考文獻連結與 Ingest 指令。

## [2026-11-17] slide | 2026-11-17 全球金融市場日報簡報（11-17-daily-report-slides.html）
- 依 `notes/11-17-daily-report.md` 萃取 7 頁分頁大綱至 `slides/drafts/11-17-daily-report-slides.md`。
- 轉換產出 Reveal.js + MathJax + `assets/slides.css` 深色風格網頁簡報 `slides/html/11-17-daily-report-slides.html`。

## [2026-11-17] ingest | 補齊 7 份原始資料配額（美國 CPI、RBA 升息紀要、比特幣重挫）
- 聯網補齊 3 篇新聞存檔至 `raw/us-cpi-oct-2026-inflation.md`、`raw/rba-rate-hike-minutes-2026-11-17.md` 與 `raw/crypto-bitcoin-market-2026-11-16-17.md`（使 `raw/` 總數達 7 份）。
- 編譯產出對應 Wiki 頁面 `wiki/us-cpi-oct-2026-inflation.html`、`wiki/rba-rate-hike-minutes-2026-11-17.html`、`wiki/crypto-bitcoin-market-2026-11-16-17.html`，並更新 `index.html` 納入全部 7 篇條目。

## [2026-11-17] note | 刷新 2026-11-17 全球金融市場日報（納入 7 篇 Wiki）
- 基於完整 7 篇 `wiki/` 重新產出 `notes/11-17-daily-report.md`，補齊美國 10 月 CPI、澳洲央行 4.85% 升息暨 11/17 會議紀要與比特幣爆倉動態，全篇嚴格標註 `[條目名稱](../wiki/xxx.html)` 來源連結。

## [2026-11-17] slide | 刷新 2026-11-17 全球金融市場日報簡報（8 頁完整版）
- 依新版 `notes/11-17-daily-report.md` 重新萃取 `slides/drafts/11-17-daily-report-slides.md`（8 頁大綱）。
- 重新生成 Reveal.js + MathJax + `assets/slides.css` 深色量化金融簡報 `slides/html/11-17-daily-report-slides.html`。

## [2026-11-18] ingest | 匯入 2026-11-18 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 透過 `scripts/fetch_candidates.py` 撈取 54 則候選新聞（`raw/candidates_11-18.json`），精選 7 篇全文存檔至 `raw/`（`apec-shenzhen-us-china-trade-2026-11-18.md`、`tw-stock-rebound-40k-2026-11-18.md`、`nvidia-q3-fy27-earnings-2026-11-18.md`、`suregiant-foplp-hydrolyzable-tape-2026-11-18.md`、`anthropic-ipo-nasdaq-2026-11-18.md`、`japan-oct-2026-trade-deficit-oil-2026-11-18.md`、`us-tech-outages-rubio-ai-patches-2026-11-18.md`）。
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax 與跨日雙向交叉連結），並更新 `index.html`。

## [2026-11-18] note | 產出 2026-11-18 全球金融市場日報（11-18-daily-report.md）
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-18-daily-report.md`，全篇標註 `[條目名稱](../wiki/xxx.html)` 來源連結，並於文末附上待擴充參考文獻。

## [2026-11-18] slide | 產出 2026-11-18 全球金融市場日報簡報（8 頁完整版）
- 依 `notes/11-18-daily-report.md` 萃取 8 頁逐頁簡報大綱至 `slides/drafts/11-18-daily-report-slides.md`。
- 轉換產出 Reveal.js + MathJax + `assets/slides.css` 深色風格網頁簡報 `slides/html/11-18-daily-report-slides.html`，並更新 `index.html` 最新日報連結。

## [2026-11-18] schema | 新增每日 7 篇選題配額與研究導向重點萃取標準至 AGENTS.md
- 於 `AGENTS.md` 新增第 5.5 節，明訂每日 1+2+2+1+1（含 AI 國際焦點盲盒）共 7 篇之選題配額，並搭配 `scripts/fetch_candidates.py` 之 RSS 兩段式候選流程。
- 確立研究導向文章重點萃取標準：常規新聞必抓「硬數據與預期差、因果傳導鏈、知識庫連貫與衝突、1–3 天短線催化劑」；盲盒新聞必抓「入選理由、核心事實與量化規模、跨市場外溢風險」。

## [2026-11-18] slide & schema | 升級簡報為 6 頁宏觀到微觀漏斗模板並重製 11-18 簡報
- 更新 `AGENTS.md` 第 5.2.5 節，確立「6 頁宏觀到微觀漏斗架構（封面 → 宏觀與匯市 → 全球產業與科技核心主線 → 台股與供應鏈 → 盲盒 → 催化劑）」，並要求頁內附 `[原文]`/`[Wiki]` 小標籤連結、支援內嵌向量圖表及標註來源之 `.callout` 延伸見解。
- 重製 `slides/drafts/11-18-daily-report-slides.md` 與 `slides/html/11-18-daily-report-slides.html`（納入封面金融 K 線背景圖、輝達營收趨勢與台股四萬點攻防兩張內嵌 SVG 圖表，以及跨日對照見解）。

## [2026-11-19] ingest | 匯入 2026-11-19 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 依 `raw/candidates_11-19.json` 經使用者確認選出 7 篇全文存檔至 `raw/`（`walmart-q3-earnings-us-consumer-2026-11-19.md`、`tw-stock-plunge-1768-2026-11-19.md`、`nand-flash-2027-oversupply-2026-11-19.md`、`anthropic-record-ipo-2026-11-19.md`、`trump-blackwell-china-policy-2026-11-19.md`、`gold-silver-fed-minutes-2026-11-19.md`、`trump-putin-apec-meeting-2026-11-19.md`）。
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax 與跨日雙向交叉連結），並更新 `index.html`。

## [2026-11-19] note & slide | 產出 2026-11-19 全球金融市場日報與 6 頁漏斗簡報
- 嚴格依據 `wiki/` 萃取產出 `notes/11-19-daily-report.md`，全篇標註 `[條目名稱](../wiki/xxx.html)` 來源連結，並於文末附上待擴充參考文獻與 Ingest 指令。
- 產出 6 頁漏斗大綱 `slides/drafts/11-19-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-19-daily-report-slides.html`（含頁內雙標籤、兩張深色內嵌 SVG 圖表及 `.callout` 跨日／外溢評估）。


## [2026-11-20] ingest | 匯入 2026-11-20 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-20.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`（`fed-paulson-interest-rate-guidance-2026-11-20.md`、`phison-nand-flash-ai-growth-2026-11-20.md`、`intel-18a-emib-five-year-contract-tsmc-2026-11-20.md`、`tsmc-samsung-halt-china-chips-us-curbs-2026-11-20.md`、`anthropic-nasdaq-debut-valuation-check-2026-11-20.md`、`gold-slump-dollar-four-week-rally-2026-11-20.md`、`california-subpoena-nvidia-nsa-disruption-2026-11-20.md`）。
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、語意標籤與跨日/跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報連結。

## [2026-11-20] note & slide | 產出 2026-11-20 全球金融市場日報與 6 頁漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-20-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 6 頁宏觀到微觀漏斗大綱 `slides/drafts/11-20-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-20-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、兩張深色內嵌 SVG 圖表及具類型標註之 `.callout` 見解卡片）。

## [2026-11-20] slide & schema | 重製 11-20 簡報為深度內容版（11 頁）並升級 AGENTS.md 規則
- **用戶需求**：(1) 修正空白過多／內容偏下的排版問題；(2) 每個重點深化為「主標題＋2–3 行敘述＋傳導鏈推論＋台股量化影響估算」；(3) 取消固定 6 頁限制，改為「每主題 1–3 頁，總頁數 < 15 頁」；(4) 其他頁面適當加背景圖。
- **CSS 修復（`assets/slides.css`）**：加入 `display: block !important; top: 0 !important;` 覆蓋 Reveal.js 主題的垂直置中機制，新增 `.supplement` 輔助類別用於傳導鏈與量化說明文字。
- **規則更新（`AGENTS.md` 第 5.2.5 節）**：廢除「固定 6 頁」限制，確立「每主題 1–3 頁彈性、總頁數 ≤ 15、傳導鏈推論為必要項目、量化影響不硬湊、不硬湊無效 URL」的新規範。
- **重製簡報（`slides/html/11-20-daily-report-slides.html`）**：擴充為 11 頁深度版，每頁涵蓋完整傳導鏈推論與台股量化情境分析，各主題頁加入低透明度 Unsplash 主題背景圖，新增輝達傳票 2 頁情境分析矩陣、英特爾封裝格局 SVG 對照表與台股限空令多空情境估算。

## [2026-11-20] slide & style | 解除 SVG 高度限制並大幅放大圖表字級
- **問題診斷**：`assets/slides.css` 內原先設定 `.reveal svg { max-height: 120px; }`，導致 HTML 設定更大 height 時仍被 CSS 硬鎖在 120px，文字縮小難以辨識。
- **樣式修復**：修改 `assets/slides.css` 將 SVG `max-height` 放寬至 `280px`，表格字級提升至 `0.82em`。
- **圖表重繪**：重構黃金破位走勢圖（height: 180px, 字級 13–16px, 粗折線與大數據點）與英特爾封裝對照表（height: 185px, 字級 13.5–16px），確保視覺清晰大方。
- **規則手冊**：同步更新 `AGENTS.md` 圖表字級標準（13.5px–16px）。


## [2026-11-21] ingest | 匯入 2026-11-21 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-21.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`（`us-market-correction-nasdaq-ai-rout-2026-11-21.md`、`tw-otc-defaults-four-days-ginko-2026-11-21.md`、`trump-backs-huang-nvidia-second-chance-2026-11-21.md`、`nvidia-post-huang-credit-exposure-taiwan-2026-11-21.md`、`lam-research-zhunan-rd-center-advanced-packaging-2026-11-21.md`、`fed-warsh-communications-rate-hike-pricing-2026-11-21.md`、`trump-penalties-overseas-datacenters-blindbox-2026-11-21.md`）。
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報連結。

## [2026-11-21] note & slide | 產出 2026-11-21 全球金融市場日報與 6 頁漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-21-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 6 頁宏觀到微觀漏斗大綱 `slides/drafts/11-21-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-21-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、兩張深色內嵌 SVG 圖表及具類型標註之 `.callout` 見解卡片）。

## [2026-11-21] slide & schema | 診斷 6 頁成因、修正 sidecar 與 AGENTS.md 規範並重製 11-21 簡報為 11 頁深度版
- **問題診斷**：(1) 排程自動化設定檔 `~/.gemini/config/sidecars/daily-rss-candidate-fetcher/sidecar.json` 內的 Prompt 原先仍寫著 `5. 6-Page Funnel Slides ...`，導致每日 8:30 自動被喚醒的 Agent 嚴格執行該 6 頁指令；(2) `AGENTS.md` 主題列表原先編號為 1~6，易導致模型誤判為固定 6 頁。
- **排程與手冊修正**：
  - 更新 `sidecar.json` 提示詞為 `Multi-Page In-Depth Funnel Slides (10–13 slides, maximum 15 slides; strictly do NOT compress into 6 slides)`。
  - 更新 `AGENTS.md` 第 5.2.5 節，明確列出 10–13 頁的推薦結構（封面 1 頁、宏觀 2 頁、匯市 1 頁、美股主線 2 頁、台廠落地 3 頁、盲盒 2 頁、催化劑 1 頁），並嚴禁將日報壓縮為 6 頁。
- **重製 11-21 簡報**：
  - 將 `slides/drafts/11-21-daily-report-slides.md` 與 `slides/html/11-21-daily-report-slides.html` 擴充重構為 **11 頁深度架構**。
  - 完整展開美股三大指數破 200 DMA 修正、櫃買市場連四日違約交割潮、輝達 2,000 億美元信用擔保曝險傳導、科林研發竹南萬坪中心動土，以及川普無預警海外資料中心懲罰盲盒之外溢風險矩陣與情境分析表。


## [2026-11-22] ingest | 匯入 2026-11-22 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-22.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`bis-us-ai-chip-curbs-southeast-asia-data-centers-2026-11-22.md`
  2. 台股大盤與核心半導體：`tw-led-cpo-expansion-45b-dingyuan-lige-whitetech-2026-11-22.md`
  3. 台股大盤與核心半導體：`nvidia-sc26-vera-rubin-platform-supercomputing-2026-11-22.md`
  4. 前瞻科技與台廠供應鏈：`anthropic-record-ipo-collides-wall-street-worst-week-2026-11-22.md`
  5. 前瞻科技與台廠供應鏈：`spacex-goldman-apollo-44b-bonds-nvidia-ai-chips-2026-11-22.md`
  6. 國際匯市與大宗避險資產：`gold-xau-usd-breaks-multi-year-uptrend-rate-hike-fear-2026-11-22.md`
  7. 🔮 AI 焦點盲盒：`anthropic-claude-helps-solve-riemann-hypothesis-blindbox-2026-11-22.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-22] note & slide | 產出 2026-11-22 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-22-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-22-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-22-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、兩張深色內嵌 SVG 圖表【黃金破位走勢圖、台廠 CPO 45 億元矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-11-22] weekly & schema | 建立金融週報規範並首發 2026 年第 47 週全球金融週報（15 頁）
- **規範升級（`AGENTS.md`）**：確立金融週報標準架構，納入「🇺🇸 美股深度體檢（200 DMA破位/板塊避險/估值壓縮）」與「一週 7 大 AI 焦點盲盒外溢評級計分板」，不設頁數限制，深度貫通本週 42 篇 `wiki/` 知識庫。
- **產出深度研究筆記**：生成 `notes/weekly-2026-W47.md`，涵蓋全週利率定價演進、美股三大指數修正、櫃買違約交割潮、盲盒三大灰犀牛聚類與下週戰術作戰地圖，全篇維持 100% 交叉引用。
- **產出 Reveal.js 週報簡報**：生成 `slides/html/weekly-2026-W47-slides.html`（共 15 頁深度架構），包含全週 12 月升息機率位移 SVG、盲盒外溢評級計分板、跨市場催化劑日程表與多空攻防關鍵分水嶺。
- **首頁更新**：於 `index.html` 新增「最新金融週報（Weekly Strategic Report）」專區與跳轉連結。

## [2026-11-22] schema | 週報防單句壓縮與重大事件獨立成頁鐵則寫入 AGENTS.md
- **規範永久固化（`AGENTS.md` 5.6 節）**：
  1. **重大事件獨立成頁原則（One Major Event Per Slide）**：嚴禁將多個獨立重大事件（如輝達 SC26 Vera Rubin 架構與 SpaceX 440 億美元發債買 GPU）強行壓縮於單頁以一句話帶過；凡重大架構發表、巨額融資、監管新規、重大代工長約，一律獨立成專頁充分展開。
  2. **關鍵硬數據、技術規格與結構性條款必留原則**：嚴禁定性空話，強制保留 CUDA 核心數、NVLink 交換機頻寬、MLPerf 效率、Saturn SPV 隔離破產機制、8.05% 利率、防升空贖回條款等核心量化與結構性細節。
  3. **徹底解除頁數天花板（No Artificial Page Cap）**：週報不設頁數上限，依內容深度自然展開為 18–25 頁或更多。
- **自動化排程同步**：更新 `~/.gemini/config/sidecars/weekly-financial-report/sidecar.json` 之每週日 20:00 自動編譯提示詞，強制要求遵循 AGENTS.md 5.6 防壓縮規範。
- **週報簡報實作驗證**：已將 `slides/html/weekly-2026-W47-slides.html` 由 15 頁擴充重製為 19 頁完整獨立版，實踐新版規範標準。

## [2026-11-23] ingest | 匯入 2026-11-23 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-23.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`bessent-warns-fed-overtightening-financial-stress-2026-11-23.md`
  2. 台股大盤與核心半導體：`tw-stock-plunge-short-selling-ban-stabilization-fund-2026-11-23.md`
  3. 台股大盤與核心半導體：`us-ai-export-curbs-neocloud-datasection-taiwan-odm-2026-11-23.md`
  4. 前瞻科技與台廠供應鏈：`rapidus-2nm-sram-yield-zero-bottleneck-2026-11-23.md`
  5. 前瞻科技與台廠供應鏈：`softbank-1-trillion-sk-hynix-buyout-explored-2026-11-23.md`
  6. 國際匯市與大宗避險資產：`crude-oil-slides-bessent-challenges-fed-hawkish-rates-2026-11-23.md`
  7. 🔮 AI 焦點盲盒：`blindbox-jensen-huang-affair-megaspeed-chip-smuggling-probe-2026-11-23.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-23] note & slide | 產出 2026-11-23 全球金融市場日報與 12 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-23-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 12 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-23-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-23-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、兩張深色內嵌 SVG 圖表【原油走跌與美債殖利率回穩對照圖、台股大盤跌點與金管會平盤禁空/國安基金雙軌穩市防線】及具類型標註之 `.callout` 見解卡片）。


## [2026-11-24] ingest | 匯入 2026-11-24 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-24.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`fed-oig-probes-bowman-quiet-period-bofa-dinner-2026-11-24.md`
  2. 台股大盤與核心半導體：`tw-stock-rebound-nvidia-huang-reinstated-sox-surge-2026-11-24.md`
  3. 台股大盤與核心半導體：`openai-proposes-perplexity-compute-caps-ai-safety-2026-11-24.md`
  4. 前瞻科技與台廠供應鏈：`us-bis-blacklists-megaspeed-chip-smuggling-taiwan-kyc-2026-11-24.md`
  5. 前瞻科技與台廠供應鏈：`anthropic-launches-claude-ship-autonomous-pr-agents-2026-11-24.md`
  6. 國際匯市與大宗避險資產：`gold-holds-gains-above-3600-huang-rally-risk-hedging-2026-11-24.md`
  7. 🔮 AI 焦點盲盒：`blindbox-republicans-break-trump-huang-smuggling-subpoena-2026-11-24.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-24] note & slide | 產出 2026-11-24 全球金融市場日報與 12 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-24-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 12 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-24-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-24-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、兩張深色內嵌 SVG 圖表【黃金現貨企穩 3,600 關卡 vs 美元指數回吐走勢、費城半導體指數 vs 台指期夜盤暴衝走勢】及具類型標註之 `.callout` 見解卡片）。

## [2026-11-25] ingest | 匯入 2026-11-25 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-25.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-macro-pce-anticipation-tech-pullback-2026-11-25.md`
  2. 台股大盤與核心半導體：`tw-stock-historic-rebound-40k-tsmc-supply-chain-2026-11-25.md`
  3. 台股大盤與核心半導體：`nvidia-new-huang-era-500b-financing-platform-2026-11-25.md`
  4. 前瞻科技與台廠供應鏈：`dell-q3-fy27-ai-server-surge-25b-buyback-2026-11-25.md`
  5. 前瞻科技與台廠供應鏈：`anthropic-breaks-83-ipo-price-insider-sales-2026-11-25.md`
  6. 國際匯市與大宗避險資產：`gold-slips-below-3600-us-tariffs-rate-hike-bets-2026-11-25.md`
  7. 🔮 AI 焦點盲盒：`blindbox-trump-open-to-pardoning-huang-15m-gain-2026-11-25.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-25] note & slide | 產出 2026-11-25 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-25-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-25-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-25-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【黃金 3,600 關卡反轉攻防 vs 12 月升息定價、AI 軟硬體雙極化定價對照、台股 11/19–11/24 V 型收復四萬點走勢】及具類型標註之 `.callout` 見解卡片）。


## [2026-11-26] ingest | 匯入 2026-11-26 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-26.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-macro-oct-pce-beige-book-dow-v-reversal-2026-11-26.md`
  2. 台股大盤與核心半導體：`tw-stock-plunge-1926-301-tariffs-taiwan-15-cap-2026-11-26.md`
  3. 台股大盤與核心半導體：`tsmc-arizona-expansion-ceremony-trump-dec4-2026-11-26.md`
  4. 前瞻科技與台廠供應鏈：`sp-nvidia-credit-downgrade-review-ai-cds-surge-2026-11-26.md`
  5. 前瞻科技與台廠供應鏈：`spacex-fcc-1m-orbital-ai-satellites-starmind-2026-11-26.md`
  6. 國際匯市與大宗避險資產：`gold-falls-below-3500-one-year-low-hot-pce-tariffs-2026-11-26.md`
  7. 🔮 AI 焦點盲盒：`blindbox-pentagon-dpa-vance-alice-huang-270m-china-2026-11-26.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-26] note & slide | 產出 2026-11-26 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-26-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-26-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-26-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【黃金貫破 3,500 美元 vs 12 月升息完全定價、AI 信用市場 CDS 利差與違約風險壓力表、台股寬幅巨震與外資連 8 賣籌碼對照】及具類型標註之 `.callout` 見解卡片）。


## [2026-11-27] ingest | 匯入 2026-11-27 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-27.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-q3-gdp-revision-trump-probe-fed-hike-2026-11-27.md`
  2. 台股大盤與核心半導體：`tw-stock-rebound-956-tsmc-futures-301-relief-2026-11-27.md`
  3. 台股大盤與核心半導體：`tw-semis-301-exemptions-section-232-next-test-2026-11-27.md`
  4. 前瞻科技與台廠供應鏈：`nvidia-pauses-se-asia-shipments-b300-gpu-selloff-2026-11-27.md`
  5. 前瞻科技與台廠供應鏈：`kioxia-nvidia-ssd-1pb-gpu-memory-storage-next-2026-11-27.md`
  6. 國際匯市與大宗避險資產：`dollar-storm-longest-winning-run-gold-steadies-oil-2026-11-27.md`
  7. 🔮 AI 焦點盲盒：`blindbox-australia-20pct-gas-reservation-asian-lng-taiwan-2026-11-27.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-27] note & slide | 產出 2026-11-27 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-27-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-27-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-27-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【跨資產美元風暴／黃金／原油對照、GB200 NVL72 × 鎧俠 1.1 PB SSD 擴充架構、台股 956 點收復年線與三大法人籌碼轉折】及具類型標註之 `.callout` 見解卡片）。


## [2026-11-28] ingest | 匯入 2026-11-28 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-28.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-black-friday-spending-wall-street-rally-ecb-france-2026-11-28.md`
  2. 台股大盤與核心半導體：`auo-spil-197b-huaya-fab-taiex-39308-2026-11-28.md`
  3. 台股大盤與核心半導體：`wangsi-tp-cut-citi-daiwa-mems-cpo-2026-11-28.md`
  4. 前瞻科技與台廠供應鏈：`jensen-huang-return-2027-ai-slowdown-credit-risks-2026-11-28.md`
  5. 前瞻科技與台廠供應鏈：`dgbass-taiwan-2027-exports-1t-ai-shortage-2026-11-28.md`
  6. 國際匯市與大宗避險資產：`gold-rebounds-3653-oil-95-norse-atlantic-bankruptcy-2026-11-28.md`
  7. 🔮 AI 焦點盲盒：`blindbox-usaf-cloud-one-breach-ai-cyber-2026-11-28.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-28] note & slide | 產出 2026-11-28 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-28-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-28-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-28-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【跨資產修復與航空燃油 72% 信用破產對照、2027 AI 主計總處 1.11 兆出口 vs 華爾街降檔雙軌矛盾、台股 11/25–27 守年線與外資賣超遞減軌跡】及具類型標註之 `.callout` 見解卡片）。

## [2026-11-29] ingest | 匯入 2026-11-29 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-29.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`united-fidelity-bank-seizure-fed-jobs-inflation-2026-11-29.md`
  2. 台股大盤與核心半導體：`tw-nuclear-referendum-passed-semis-power-2026-11-29.md`
  3. 台股大盤與核心半導體：`tw-semi-trio-nov30-briefing-se-asia-kyc-2026-11-29.md`
  4. 前瞻科技與台廠供應鏈：`google-mediatek-tpu-v10-hbm5-base-die-emib-t-2026-11-29.md`
  5. 前瞻科技與台廠供應鏈：`us-ai-data-center-construction-labor-crunch-texas-2026-11-29.md`
  6. 國際匯市與大宗避險資產：`opec-plus-brent-95-kospi-116-bust-wlfi-crash-2026-11-29.md`
  7. 🔮 AI 焦點盲盒：`blindbox-iran-starlink-us-forces-spacex-reseller-halt-2026-11-29.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-29] note & slide | 產出 2026-11-29 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-29-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-29-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-29-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【美國 United Fidelity Bank 31% 處置損失 vs 12/04 非農、亞太台韓半導體動能與外資結構對照、半導體千金三雄 Q3 創高 vs 東南亞 KYC 合規風險】及具類型標註之 `.callout` 見解卡片）。


## [2026-11-30] ingest | 匯入 2026-11-30 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_11-30.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-rally-nfp-tesla-spacex-merger-2026-11-30.md`
  2. 台股大盤與核心半導體：`tsmc-a14-apple-first-customer-2029-revenue-2026-11-30.md`
  3. 台股大盤與核心半導體：`nvidia-gtc-dc-dsx-pod-hon-hai-2026-11-30.md`
  4. 前瞻科技與台廠供應鏈：`jensen-huang-capitol-hill-us-chip-curbs-2026-11-30.md`
  5. 前瞻科技與台廠供應鏈：`tw-taiex-50k-valuation-variables-2026-11-30.md`
  6. 國際匯市與大宗避險資產：`opec-plus-q1-freeze-gold-3689-kospi-rescue-2026-11-30.md`
  7. 🔮 AI 焦點盲盒：`blindbox-spain-rightwing-victory-eu-shockwaves-2026-11-30.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-11-30] note & slide | 產出 2026-11-30 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/11-30-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/11-30-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/11-30-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【美股週線修復 vs 11 月月線負報酬結構、台積電 2nm 70% CAGR 與美廠占比暨 2029 9.9 兆營收藍圖、台股「3+1 變數」與前瞻 12x P/E 及 10 兆盈餘支撐】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-01] ingest | 匯入 2026-12-01 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-01.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-nov-loss-fed-hike-jobs-2026-12-01.md`
  2. 台股大盤與核心半導體：`tw-stock-reclaims-41k-foreign-buying-huang-hearing-2026-12-01.md`
  3. 台股大盤與核心半導體：`samsung-em-mlcc-sellers-market-yageo-walsin-2026-12-01.md`
  4. 前瞻科技與台廠供應鏈：`anthropic-delays-pretraining-106-rally-ai-legislation-2026-12-01.md`
  5. 前瞻科技與台廠供應鏈：`us-china-business-advisory-semi-ip-huang-house-intel-2026-12-01.md`
  6. 國際匯市與大宗避險資產：`november-commodities-slump-oil-19pct-copper-15yr-low-gold-3650-2026-12-01.md`
  7. 🔮 AI 焦點盲盒：`blindbox-inpex-ichthys-lng-darwin-benzene-scandal-2026-12-01.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-01] note & slide | 產出 2026-12-01 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-01-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-01-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-01-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【11 月美股連三月收黑 vs 網安與 AI 軟體輪動、11 月大宗商品跨資產清算矩陣、MLCC 賣方市場傳導鏈與台廠國巨／華新科受惠架構】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-02] ingest | 匯入 2026-12-02 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-02.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-10y-yield-5pct-jolts-buffett-2026-12-02.md`
  2. 台股大盤與核心半導體：`tw-stock-41540-sox-471-huang-hill-testimony-2026-12-02.md`
  3. 台股大盤與核心半導體：`aspeed-ase-sigurd-slt-packaging-ast2700-2026-12-02.md`
  4. 前瞻科技與台廠供應鏈：`nvidia-spacex-kyber-galaxy-19b-orbital-chips-2026-12-02.md`
  5. 前瞻科技與台廠供應鏈：`cerebras-nvidia-dynamo-inference-partnership-2026-12-02.md`
  6. 國際匯市與大宗避險資產：`usdjpy-160-gold-3605-oil-87-yields-5pct-2026-12-02.md`
  7. 🔮 AI 焦點盲盒：`blindbox-israel-eisenkot-coalition-netanyahu-iran-2026-12-02.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-02] note & slide | 產出 2026-12-02 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-02-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-02-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-02-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【美股開門紅 vs 10Y 破 5% 估值壓力、10Y 破 5% 下之日圓破 160／金測 $3,605／油彈 $87–$95 再定價矩陣、台廠地面 SLT 封測長約 × 太空衛星算力雙軌實績】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-03] ingest | 匯入 2026-12-03 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-03.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-dow-7day-streak-adp-fomc-2026-12-03.md`
  2. 台股大盤與核心半導體：`tw-stock-41252-huang-china-chip-diversion-2026-12-03.md`
  3. 台股大盤與核心半導體：`nvidia-server-odm-negative-fcf-inventory-surge-2026-12-03.md`
  4. 前瞻科技與台廠供應鏈：`nvidia-us-manufacturing-dsx-pod-tsmc-foxconn-wistron-2026-12-03.md`
  5. 前瞻科技與台廠供應鏈：`salesforce-q3-fy27-guidance-miss-10pct-drop-chatgptforce-2026-12-03.md`
  6. 國際匯市與大宗避險資產：`spr-1982-low-oil-hormuz-gold-jobs-2026-12-03.md`
  7. 🔮 AI 焦點盲盒：`blindbox-russia-kyiv-german-embassy-nato-air-defense-2026-12-03.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-03] note & slide | 產出 2026-12-03 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-03-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-03-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-03-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【12/02 美股防禦輪動 vs 升息 92% 利率壓力、SPR 44 年新低 vs 荷姆茲油價與黃金／美元匯市定價矩陣、十大 AI 伺服器 ODM 財務韌性與存貨分化對照】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-04] ingest | 匯入 2026-12-04 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-04.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-dow-snaps-streak-claims-181k-nfp-fomc-2026-12-04.md`
  2. 台股大盤與核心半導體：`tw-stock-42043-sox-10k-tsmc-adr-institutional-buy-2026-12-04.md`
  3. 台股大盤與核心半導體：`mediatek-ayar-labs-tsmc-coupe-optical-asic-2026-12-04.md`
  4. 前瞻科技與台廠供應鏈：`renesas-buys-sharp-kameyama-fab2-ai-semis-2026-12-04.md`
  5. 前瞻科技與台廠供應鏈：`ai-gpu-rental-prices-b200-backstop-china-curbs-2026-12-04.md`
  6. 國際匯市與大宗避險資產：`gold-above-3700-oil-slides-ai-crypto-rout-2026-12-04.md`
  7. 🔮 AI 焦點盲盒：`blindbox-huang-senate-felony-threat-supply-chain-leakages-2026-12-04.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-04] note & slide | 產出 2026-12-04 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-04-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-04-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-04-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【12/03 美股結構反轉 vs 初領 18.1 萬與升息路徑、AI 破密屠殺加密幣 vs 黃金破 $3,700 與油價／日圓矩陣、B200 現貨租金指數 vs $1,180 億表外背書對照】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-05] ingest | 匯入 2026-12-05 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-05.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-macro-nov-nfp-minus-6k-leisure-drop-markets-selloff-2026-12-05.md`
  2. 台股大盤與核心半導體：`tsmc-arizona-fab21-p5-265b-trump-apple-amd-broadcom-2026-12-05.md`
  3. 台股大盤與核心半導體：`tw-stock-40963-tsmc-foreign-68pct-ai-supply-chain-revenue-2026-12-05.md`
  4. 前瞻科技與台廠供應鏈：`nvidia-delays-10q-material-weakness-puri-house-transcript-2026-12-05.md`
  5. 前瞻科技與台廠供應鏈：`openai-q4-revenue-50b-miss-neoclouds-chip-plunge-2026-12-05.md`
  6. 國際匯市與大宗避險資產：`gold-rebounds-3700-oil-slides-jobs-miss-bitcoin-quantum-2026-12-05.md`
  7. 🔮 AI 焦點盲盒：`blindbox-us-f16-crash-strait-of-hormuz-drone-boat-rescue-2026-12-05.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-05] note & slide | 產出 2026-12-05 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-05-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-05-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-05-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、三張深色內嵌 SVG 圖表【11 月非農爆冷 -6,000 與 12/04 美股重挫對照、跨資產定價矩陣：黃金站穩 $3,700+ vs BTC 破 $5 萬 vs 油價續跌、AI 變現剪刀差：OpenAI $500 億停滯與 Neocloud／晶片鏈傳導矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-06] ingest | 匯入 2026-12-06 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-06.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`fed-boc-year-end-rate-hikes-fomc-2026-12-06.md`
  2. 台股大盤與核心半導體：`nvidia-partner-vstecs-china-state-pla-links-2026-12-06.md`
  3. 台股大盤與核心半導體：`us-export-curbs-foxconn-quanta-limited-impact-2026-12-06.md`
  4. 前瞻科技與台廠供應鏈：`umc-revenue-high-stock-halved-2027-transition-2026-12-06.md`
  5. 前瞻科技與台廠供應鏈：`ai-cryptography-flaws-openai-anthropic-pqc-2027-2026-12-06.md`
  6. 國際匯市與大宗避險資產：`hormuz-five-oil-tankers-fire-irgc-energy-risk-2026-12-06.md`
  7. 🔮 AI 焦點盲盒：`blindbox-pakistan-reko-diq-copper-gold-mine-attack-2026-12-06.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-06] note & slide | 產出 2026-12-06 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-06-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-06-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-06-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/09 美加央行雙重緊縮路徑、低 SPR 撞上荷姆茲 5 油輪爆炸起火、BTC 三日量子連環崩跌破 $4.1 萬 vs 九巨頭 PQC 2027 H1、BIS 三大出口管制組別與鴻海／廣達分化矩陣、巴基斯坦 Reko Diq 銅金礦恐襲外溢路徑】及具類型標註之 `.callout` 見解卡片）。



## [2026-12-07] ingest | 匯入 2026-12-07 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-07.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`nsa-ai-cryptography-restrictions-google-openai-anthropic-2026-12-07.md`
  2. 台股大盤與核心半導體：`tw-stock-40k-defense-nvidia-recheck-23-5-trading-2026-12-07.md`
  3. 台股大盤與核心半導體：`apple-cpo-silicon-photonics-foxconn-baltra-2026-12-07.md`
  4. 前瞻科技與台廠供應鏈：`doj-blanche-nvidia-no-crime-probe-continues-2026-12-07.md`
  5. 前瞻科技與台廠供應鏈：`seaj-q3-2026-global-chip-equipment-record-taiwan-2026-12-07.md`
  6. 國際匯市與大宗避險資產：`houthis-strike-riyadh-faisaliah-tower-oil-hormuz-2026-12-07.md`
  7. 🔮 AI 焦點盲盒：`blindbox-israel-eisenkot-new-government-oust-netanyahu-2026-12-07.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-07] note & slide | 產出 2026-12-07 全球金融市場日報與 10 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-07-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 10 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-07-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-07-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【NSA 密碼學管制與三大實驗室凍結時間線、中東海上封鎖與利雅德遇襲 vs 杜哈外交新構想、2026 Q3 全球晶片設備 $488.4 億七大區域排行、12/07 美台 23/5 與零股新制暨台股 4 萬點籌碼攻防、以色列國會 120 席組閣算術與中東能源雙向情境】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-08] ingest | 匯入 2026-12-08 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-08.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-sp500-selloff-fomc-95pct-hike-btc-vol-2026-12-08.md`
  2. 台股大盤與核心半導體：`tw-stock-38886-plunges-2077-pts-nvidia-recheck-2026-12-08.md`
  3. 台股大盤與核心半導體：`intel-pqc-hardware-upgrade-winbond-nuvoton-ememory-2026-12-08.md`
  4. 前瞻科技與台廠供應鏈：`spacex-tesla-terminate-merger-talks-valuation-clash-2026-12-08.md`
  5. 前瞻科技與台廠供應鏈：`china-3d-nand-dram-export-controls-ymtc-xtacking-2026-12-08.md`
  6. 國際匯市與大宗避險資產：`gold-3757-oil-supply-vs-hormuz-fomc-rate-hike-2026-12-08.md`
  7. 🔮 AI 焦點盲盒：`blindbox-nvidia-25m-ballroom-teter-contradiction-pentagon-shutdown-2026-12-08.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-08] note & slide | 產出 2026-12-08 全球金融市場日報與 10 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-08-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 10 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-08-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-08-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/07 美股重挫與 FOMC 95%／BTC BVIV 破 140、跨資產黃金 $3,757–$3,823 與日本 GDP 萎縮矩陣、中國 3D NAND／Xtacking IP 管制三大門檻、12/07 台股暴跌 2,077 點破年線 vs 期空回補至 96,978 口、華府雙重尾部危機：$2,500 萬對價＋Teter 證詞 × 12/11 歐陸撤軍關門備忘錄】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-09] ingest | 匯入 2026-12-09 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-09.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-fed-decision-day-2027-dot-plot-el-erian-2026-12-09.md`
  2. 台股大盤與核心半導體：`tw-stock-38976-shrinking-volume-nvidia-5day-loss-2026-12-09.md`
  3. 台股大盤與核心半導體：`quanta-nov-rev-370b-vera-rubin-q1-2027-2026-12-09.md`
  4. 前瞻科技與台廠供應鏈：`doj-indicts-chinese-ceo-megaspeed-supermicro-nvidia-diversion-2026-12-09.md`
  5. 前瞻科技與台廠供應鏈：`samsung-14-5b-modexus-ai-cooling-buyout-2026-12-09.md`
  6. 國際匯市與大宗避險資產：`gold-oil-api-surge-spr-267m-japan-yen-27t-2026-12-09.md`
  7. 🔮 AI 焦點盲盒：`blindbox-us-senate-clears-trump-saudi-nuclear-tech-deal-2026-12-09.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-09] note & slide | 產出 2026-12-09 全球金融市場日報與 10 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-09-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 10 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-09-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-09-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/08 美股反彈分化 × FOMC 95% 升息與 2027 點陣圖預期差、金油／API 庫存暴增 vs SPR 2.671 億桶與日本 ¥27 兆阻貶劇本、Megaspeed $25 億 B200／H200 走私時間軸與三方禁售時點衝突、12/08 台股量縮 6,077 億擴賣 249 億 vs 台鏈 11 月營收創高背離、美沙 30 年核協議雙面外溢矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-10] ingest | 匯入 2026-12-10 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-10.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-fed-1209-hike-2027-dot-plot-46pct-shutdown-2026-12-10.md`
  2. 台股大盤與核心半導體：`tw-stock-38633-morris-chang-silicon-shield-power-shortage-2026-12-10.md`
  3. 台股大盤與核心半導體：`us-match-act-china-fabs-umc-psmc-orders-tw-equip-2026-12-10.md`
  4. 前瞻科技與台廠供應鏈：`broadcom-q4-ai-sales-soar-245pct-125b-fy27-outlook-2026-12-10.md`
  5. 前瞻科技與台廠供應鏈：`nvidia-delayed-10q-sec-doj-megaspeed-jensen-1dollar-2026-12-10.md`
  6. 國際匯市與大宗避險資產：`fed-hawkish-dots-dxy-usdjpy-161-gold-oil-hkma-2026-12-10.md`
  7. 🔮 AI 焦點盲盒：`blindbox-met-office-2027-hottest-year-1-7c-el-nino-2026-12-10.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-10] note & slide | 產出 2026-12-10 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-10-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-10-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-10-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、六張深色內嵌 SVG 圖表【12/09 FOMC 4.6% 點陣圖 vs 華許安撫定價反轉、FOMC 後匯市／金價／EIA 跨資產反應、博通 AI 半導體爆發曲線與 FY27 上修至 $1,250 億、輝達 10-Q 聯邦調查與台灣 91% 集中度暨 8-K 減薪 $1、台股量縮 5,395 億連四賣 vs 夜盤強彈千點與張忠謀談台灣缺電、Met Office 2027 +1.7°C 物理衝擊三線傳導矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-11] ingest | 匯入 2026-12-11 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-11.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-1586-dow-plunge-nov-cpi-37pct-nscale-ai-selloff-2026-12-11.md`
  2. 台股大盤與核心半導體：`tw-stock-38880-tsmc-nov-rev-561b-sox-night-futures-plunge-2026-12-11.md`
  3. 台股大盤與核心半導體：`us-gop-hawley-ai-data-center-moratorium-198b-tw-odm-2026-12-11.md`
  4. 前瞻科技與台廠供應鏈：`nvidia-end-to-end-compliance-retain-ownership-fleet-monitoring-2026-12-11.md`
  5. 前瞻科技與台廠供應鏈：`us-house-ndaa-197-224-failure-chip-export-bills-in-peril-2026-12-11.md`
  6. 國際匯市與大宗避險資產：`gold-dives-25pct-dxy-yearly-high-usdjpy-161-brent-90-2026-12-11.md`
  7. 🔮 AI 焦點盲盒：`blindbox-palantir-nhs-570m-nao-audit-ai-roi-lockin-2026-12-11.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-11] note & slide | 產出 2026-12-11 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-11-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-11-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-11-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、六張深色內嵌 SVG 圖表【24 小時跨市場定價反轉：CPI 3.7% ＋ Nscale 停工引爆美亞股雙殺、DXY 逼 106 × USD/JPY 破 161.7 × 黃金急殺 2.5% × 原油襲船 vs 累庫、Nscale $450 億園區停工衝擊鏈、輝達端對端合規只租不賣五大鐵則 × 中國黑市 B300 飆漲 30%、台積電 11 月營收 5,619 億創高 vs 外資連五賣與夜盤 -1,273 點、Palantir NHS 合約膨脹 3.5 倍 × 毛 ROI +1.66% 跨市場外溢矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-12] ingest | 匯入 2026-12-12 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-12.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-senate-averts-shutdown-cr-waller-fed-markets-2026-12-12.md`
  2. 台股大盤與核心半導體：`tw-stock-36814-plunge-2065-pts-ai-datacenter-pause-odms-2026-12-12.md`
  3. 台股大盤與核心半導體：`nvidia-vera-rubin-rent-only-taiwan-odm-l10-us-manufacturing-2026-12-12.md`
  4. 前瞻科技與台廠供應鏈：`openai-gpt-6-3-astra-audio-motion-3x-usage-ipo-race-2026-12-12.md`
  5. 前瞻科技與台廠供應鏈：`karman-320m-co2-heat-pump-rubin-ultra-600kw-cooling-2026-12-12.md`
  6. 國際匯市與大宗避險資產：`brent-plunges-6pct-iran-war-vote-gold-rebounds-dxy-cmbs-2026-12-12.md`
  7. 🔮 AI 焦點盲盒：`blindbox-maryland-ai-cyber-emergency-17-states-gates-principal-2026-12-12.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-12] note & slide | 產出 2026-12-12 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-12-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-12-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-12-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、六張深色內嵌 SVG 圖表【12/11 華府 CR 拆彈 × 美股分化止穩、跨資產戰爭溢價消散 Brent -6% × 金價 +1.2% × $2.15 億 AAA CMBS 歸零、OpenAI GPT-6.3 Astra 3 倍補貼 vs Anthropic +23%、Karman 10MW CO₂ 無水渦輪 HPU 四大指標、12/11 台股暴跌 2,065 點收 36,814 × 外資連六賣 501.88 億＋期空 96,653 口、全美 17 州 AI 網攻 × Gates Q3 漏洞增 3 倍外溢矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-13] ingest | 匯入 2026-12-13 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-13.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-trump-signs-cr-g7-central-banks-ecb-boe-boj-2026-12-13.md`
  2. 台股大盤與核心半導體：`tw-apple-spring-3-iphones-tsmc-2nm-a20-supply-chain-2026-12-13.md`
  3. 台股大盤與核心半導體：`tw-ai-specialty-chemicals-testing-cpo-confs-2026-12-13.md`
  4. 前瞻科技與台廠供應鏈：`openai-nov-revenue-slowdown-enterprise-miss-42pct-2026-12-13.md`
  5. 前瞻科技與台廠供應鏈：`texas-345m-nuclear-grants-x-energy-fermi-ai-power-2026-12-13.md`
  6. 國際匯市與大宗避險資產：`g20-miami-trump-vietnam-trade-deal-xi-dinner-truce-2026-12-13.md`
  7. 🔮 AI 焦點盲盒：`blindbox-jd-vance-ai-revolution-profit-sharing-ceos-2026-12-13.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-13] note & slide | 產出 2026-12-13 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-13-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-13-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-13-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、六張深色內嵌 SVG 圖表【12/12 華府乾淨 CR 落地與排除清單、G7 央行年末緊縮接力表、OpenAI 11 月企業營收 -42% 失速拆解、德州 $3.45 億先進核能補助與資料中心園區配置、台灣特化四雄獲利實績 vs 12/15–18 法說檢驗、范斯 AI 民粹宣言三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-14] ingest | 匯入 2026-12-14 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-14.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-futures-rebound-wall-street-losing-week-yardeni-ppi-orcl-mu-2026-12-14.md`
  2. 台股大盤與核心半導體：`tw-stock-sox-4pct-tx-night-rebound-779-pts-2026-12-14.md`
  3. 台股大盤與核心半導體：`tw-foundry-tsmc-10pct-ic-design-realtek-q1-price-hike-2026-12-14.md`
  4. 前瞻科技與台廠供應鏈：`openai-consumer-ai-hardware-jony-ive-delayed-2027-2026-12-14.md`
  5. 前瞻科技與台廠供應鏈：`japan-57-companies-fast-fusion-alliance-ai-2035-2026-12-14.md`
  6. 國際匯市與大宗避險資產：`state-street-gold-4000-4750-2027-central-banks-fed-2026-12-14.md`
  7. 🔮 AI 焦點盲盒：`blindbox-woolworths-180m-ai-cyberattack-supply-chain-2026-12-14.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-14] note & slide | 產出 2026-12-14 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-14-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-14-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-14-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、六張深色內嵌 SVG 圖表【美股週線失血 vs 期指亞太反彈 vs Yardeni 與 Fed 2027 利率分歧、道富 2027 黃金三情境機率分布、OpenAI 軟體營收失速與 Jony Ive 硬體延至 2027 雙線壓力、日本 57 企 FAST 核融合聯盟資金結構與時程、台股週跌 4,149 點後費半 +4.24% 與夜盤 +779 點技術座標、Woolworths AI 網攻「資安通膨」三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-15] ingest | 匯入 2026-12-15 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-15.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`oracle-q2-fy27-cloud-jumps-80pct-debt-135b-rpo-2026-12-15.md`
  2. 台股大盤與核心半導體：`tw-stock-37028-sox-drops-3pct-tsmc-adr-g20-2026-12-15.md`
  3. 台股大盤與核心半導體：`tw-tonbu-pqc-chip-qb2-qb77-tsmc-cloudflare-2027-2026-12-15.md`
  4. 前瞻科技與台廠供應鏈：`perplexity-35b-valuation-nvidia-enterprise-48pct-2026-12-15.md`
  5. 前瞻科技與台廠供應鏈：`cnn-us-struggles-replicate-taiwan-chip-culture-2026-12-15.md`
  6. 國際匯市與大宗避險資產：`gold-dives-2pct-3668-dxy-105-93-hawkish-fed-silver-2026-12-15.md`
  7. 🔮 AI 焦點盲盒：`blindbox-burnham-g20-manchester-compact-ai-safety-2026-12-15.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-15] note & slide | 產出 2026-12-15 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-15-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-15-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-15-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、七張深色內嵌 SVG 圖表【ORCL Q2 實績／Q3 財測與 GPU +12% 轉售定價權、DXY 105.93 壓低金價測道富空頭區與 BOJ 37 年三度升息前哨、Perplexity $350 億企業 Agent 飛輪 vs OpenAI 失速、台美半導體製造護城河 10 倍人才差與 2030 年 22% 上限、台股 37,028 點拉鋸與 12/16 結算防線、Cloudflare 2027 PQC 換軌與通寶 QB2／QB77 藍圖、邁阿密 G20 曼徹斯特公約三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-16] ingest | 匯入 2026-12-16 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-16.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-core-ppi-49pct-dow-plunge-786-nasdaq100-death-cross-2026-12-16.md`
  2. 台股大盤與核心半導體：`tw-stock-36102-plunge-926-etf-redemption-foreign-shorts-93k-2026-12-16.md`
  3. 台股大盤與核心半導體：`tsmc-texas-brazos-county-22-6b-2nm-fab-abbott-2026-12-16.md`
  4. 前瞻科技與台廠供應鏈：`nvidia-below-120-nyt-white-house-reinstatement-trump-lehman-2026-12-16.md`
  5. 前瞻科技與台廠供應鏈：`spacex-colossus-3-arizona-50b-6gw-honhai-wistron-2026-12-16.md`
  6. 國際匯市與大宗避險資產：`oil-4month-low-brent-83-wti-76-japan-deficit-121t-boj-2026-12-16.md`
  7. 🔮 AI 焦點盲盒：`blindbox-us-house-ndaa-114t-fails-212-216-iran-war-2026-12-16.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-16] note & slide | 產出 2026-12-16 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-16-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-16-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-16-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、七張深色內嵌 SVG 圖表【11 月 PPI 剪刀差與美股 YTD 反轉、油價四個月低與日本 1.21 兆逆差、輝達腰斬破 $120 與白宮／SEC 壓力、SpaceX Colossus 3 6GW 與鴻海緯創鏈、台股投信 -213.99 億 ETF 贖回與 35,442 防線、台積電德州 $226 億評估與本土雍智／永光擴產、$1.14 兆 NDAA 觸礁三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-17] ingest | 匯入 2026-12-17 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-17.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-openai-banks-credit-resistance-5-2b-ipo-2026-12-17.md`
  2. 台股大盤與核心半導體：`tw-stock-36866-v-rebound-2100-sox-6pct-warren-probe-2026-12-17.md`
  3. 台股大盤與核心半導體：`tw-umc-capex-138-9b-silicon-box-foplp-faraday-ip-2026-12-17.md`
  4. 前瞻科技與台廠供應鏈：`anthropic-17b-gpu-financing-nvidia-25pct-backstop-2026-12-17.md`
  5. 前瞻科技與台廠供應鏈：`us-4-state-ags-sue-frontier-ai-injunction-2026-12-17.md`
  6. 國際匯市與大宗避險資產：`fx-ecb-boe-year-end-hikes-eur-gbp-inflation-2026-12-17.md`
  7. 🔮 AI 焦點盲盒：`blindbox-doj-debanking-jpmorgan-capital-one-trump-2026-12-17.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-17] note & slide | 產出 2026-12-17 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-17-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-17-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-17-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、七張深色內嵌 SVG 圖表【OpenAI $52 億無擔保信貸遇阻 vs Anthropic 雙軌融資分化、12/16 美股反彈與費半 +5.99% 座標、G7 四大央行 12 月緊縮接力時刻表、Anthropic $8,954 億採購與 $170 億／$630 億雙軌架構、台股 34,847 破底翻收 36,866 與外資／5 日線座標、聯電 1,389 億三箭轉型與 FOPLP 布局、DOJ 38 頁去銀行化報告三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-18] ingest | 匯入 2026-12-18 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-18.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-sox-8pct-nasdaq-4pct-micron-futures-boj-2026-12-18.md`
  2. 台股大盤與核心半導體：`tw-stock-38267-surge-1400-cbc-hike-2125-sox-8pct-tsmc-adr-7pct-2026-12-18.md`
  3. 台股大盤與核心半導體：`us-ercot-texas-180gw-ai-power-delay-wistron-honhai-quanta-2026-12-18.md`
  4. 前瞻科技與台廠供應鏈：`micron-q1-fy27-revenue-63-6b-86-7pct-gm-afterhours-drop-7pct-2026-12-18.md`
  5. 前瞻科技與台廠供應鏈：`us-lutnick-senate-brick-chips-smuggled-china-nvidia-2026-12-18.md`
  6. 國際匯市與大宗避險資產：`oil-wti-above-80-iran-hormuz-eia-drawdown-2026-12-18.md`
  7. 🔮 AI 焦點盲盒：`blindbox-congress-overrides-trump-epstein-veto-415-lame-duck-2026-12-18.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-18] note & slide | 產出 2026-12-18 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-18-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-18-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-18-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、七張深色內嵌 SVG 圖表【12/17 美股噴出 vs 美光盤後降溫期指、12/18 亞太早盤與日本 2.6% 核心 CPI／BOJ 1.50% 倒數座標、原油 48 小時 V 轉破 $80 與荷姆茲／EIA 通膨傳導、美光 Q1 實績／Q2 微勝／$2,500 億美國擴產拆解、台股強彈 1,400 點攻月線 38,849 與內外資籌碼對作、德州 ERCOT 362 案審查與 180GW／2028 電網遞延軸、國會 415 票推翻否決權華府「跛鴨效應」三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-19] ingest | 匯入 2026-12-19 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-19.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-market-3day-rally-boj-150-sec-rule611-2026-12-19.md`
  2. 台股大盤與核心半導體：`tw-stock-38437-ftse-trillion-vol-foreign-buy-207b-tsmc-2125-2026-12-19.md`
  3. 台股大盤與核心半導體：`tw-nanya-tech-302-8b-capex-micron-three-shadows-2026-12-19.md`
  4. 前瞻科技與台廠供應鏈：`anthropic-surges-12pct-2-trillion-market-cap-nasdaq100-2026-12-19.md`
  5. 前瞻科技與台廠供應鏈：`us-bis-blacklists-47-entities-megaspeed-indonesia-2026-12-19.md`
  6. 國際匯市與大宗避險資產：`gold-3657-dxy-21month-high-106-brent-oil-weekly-6pct-2026-12-19.md`
  7. 🔮 AI 焦點盲盒：`blindbox-polymarket-maduro-raid-wire-fraud-verdict-2026-12-19.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-19] note & slide | 產出 2026-12-19 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-19-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-19-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-19-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/18 華爾街三連彈座標、DXY 破 106 壓低金銀 vs 布蘭特週漲 6.2%、華府對中算力防線三層封鎖演進、台股 1.02 兆籌碼反轉與緯創 223.45 億四地擴產明細、Polymarket 首宗定罪案三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-20] ingest | 匯入 2026-12-20 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-20.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-fed-core-pce-moderation-higher-rates-2026-12-20.md`
  2. 台股大盤與核心半導體：`tw-10-firms-bis-entity-list-ubitus-dejin-accton-2026-12-20.md`
  3. 台股大盤與核心半導體：`tw-overseas-fundraising-27-6b-ecb-gdr-2027-headwinds-2026-12-20.md`
  4. 前瞻科技與台廠供應鏈：`tw-fubon-2027-taiex-55000-ai-capex-credit-risk-2026-12-20.md`
  5. 前瞻科技與台廠供應鏈：`anthropic-restricts-pretraining-research-compute-multipliers-2026-12-20.md`
  6. 國際匯市與大宗避險資產：`oil-hormuz-4-tankers-exploded-iran-crackdown-2026-12-20.md`
  7. 🔮 AI 焦點盲盒：`blindbox-tel-aviv-protests-29-police-injured-eisenkot-2026-12-20.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-20] note & slide | 產出 2026-12-20 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-20-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-20-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-20-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/23 核心 PCE 前哨座標、荷姆茲 4 艘油輪爆炸含 2 艘觸雷傳導鏈、2027 AI 基建雙軌分化與 Neocloud 淘汰座標、BIS 28 頁黑名單台灣 10 企 2 人結構與供應鏈隔離網、以色列特拉維夫政局裂痕三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-21] ingest | 匯入 2026-12-21 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-21.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-weekly-gains-fed-jan-83pct-pce-test-2026-12-21.md`
  2. 台股大盤與核心半導體：`tw-stock-futures-surge-842-eyeing-40000-wall-street-3day-rally-2026-12-21.md`
  3. 台股大盤與核心半導體：`tsmc-n2p-intel-nova-lake-compute-tile-outsourcing-2026-12-21.md`
  4. 前瞻科技與台廠供應鏈：`us-senate-passes-ai-chip-export-control-package-nvidia-match-2026-12-21.md`
  5. 前瞻科技與台廠供應鏈：`qualcomm-layoffs-memory-surge-smartphone-0pct-2027-ai-polarization-2026-12-21.md`
  6. 國際匯市與大宗避險資產：`gold-3665-bloomberg-dollar-8week-streak-worst-year-since-2013-2026-12-21.md`
  7. 🔮 AI 焦點盲盒：`blindbox-australia-ai-cyber-attacks-home-affairs-aldi-kmart-2026-12-21.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-21] note & slide | 產出 2026-12-21 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-21-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-21-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-21-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【耶誕縮短週總經與 83% 升息座標、彭博美元連八紅 vs 黃金 2013 年來最差年線、美參院五合一晶片管制法案結構與台股影響、英特爾 Nova Lake 轉單台積電 N2P 與 HPC 68% 路線圖、澳洲國家級 AI 網攻暨 Yotpo 三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-22] ingest | 匯入 2026-12-22 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-22.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-4day-rally-pce-test-jan-hike-2026-12-22.md`
  2. 台股大盤與核心半導體：`tw-stock-surge-1083-39520-foreign-buy-472b-sox-dip-2026-12-22.md`
  3. 台股大盤與核心半導體：`openai-600b-financing-crunch-tw-server-odm-risk-2026-12-22.md`
  4. 前瞻科技與台廠供應鏈：`us-house-331-0-passes-ai-chip-export-control-trump-desk-2026-12-22.md`
  5. 前瞻科技與台廠供應鏈：`anthropic-launches-opus-sonnet-5-6-3d-builds-declaude-2026-12-22.md`
  6. 國際匯市與大宗避險資產：`oil-brent-90-61-hormuz-mines-trump-eisenkot-summit-2026-12-22.md`
  7. 🔮 AI 焦點盲盒：`blindbox-un-caretaker-sg-uk-uae-rift-sudan-us-congress-2026-12-22.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-22] note & slide | 產出 2026-12-22 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-22-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-22-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-22-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【華爾街四連紅 vs 半導體分化與 1 月 4.25%–4.50% 座標、布蘭特 $90.61 推升美債 10Y 重返 5% 與川艾會座標、眾院 331:0 法案三大支柱與台廠影響、OpenAI 融資剪刀差與 200+ Neocloud 洗牌對台廠 ODM 衝擊、聯合國僵局 × 美新國會 1/3 究責阿聯三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-23] ingest | 匯入 2026-12-23 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-23.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-sp500-snaps-streak-nvda-aa-minus-pce-test-2026-12-23.md`
  2. 台股大盤與核心半導體：`tw-stock-falls-853-38667-tsmc-adr-3pct-futures-334-2026-12-23.md`
  3. 台股大盤與核心半導體：`spacex-starship-double-catch-tw-leo-supply-chain-2026-12-23.md`
  4. 前瞻科技與台廠供應鏈：`us-trump-noncommittal-ai-chip-export-control-bill-pocket-veto-2026-12-23.md`
  5. 前瞻科技與台廠供應鏈：`global-semiconductor-sales-record-182-69b-6m-doubling-2026-12-23.md`
  6. 國際匯市與大宗避險資產：`oil-brent-94-wti-84-hormuz-tanker-fires-uae-iraq-2026-12-23.md`
  7. 🔮 AI 焦點盲盒：`blindbox-nyc-gig-driver-deactivation-blocked-amazon-uber-instacart-2026-12-23.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-23] note & slide | 產出 2026-12-23 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-23-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-23-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-23-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/22 美股修正與 NVDA AA- 降評暨 1 月 85% 升息座標、波斯灣三線遇襲推升 Brent $93.90 與壓抑黃金測 $3,600、SIA 10 月全球半導體銷售 $1,826.9B 五大區域表現與費半背離、SpaceX 星艦雙回收與台廠低軌衛星四雄傳導、紐約停權禁制令與外包限縮三線外溢風險矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-24] ingest | 匯入 2026-12-24 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-24.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-dow-50k-truce-extended-pce-34pct-2026-12-24.md`
  2. 台股大盤與核心半導體：`tw-stock-plunge-1396-37271-night-futures-surge-798-2026-12-24.md`
  3. 台股大盤與核心半導體：`us-pjm-power-deficit-139pct-16gw-tw-heavy-electric-2026-12-24.md`
  4. 前瞻科技與台廠供應鏈：`spacex-250b-nvidia-chips-2027-terafab-intel-2026-12-24.md`
  5. 前瞻科技與台廠供應鏈：`tw-kyec-2027-capex-39-2b-ai-hpc-testing-2026-12-24.md`
  6. 國際匯市與大宗避險資產：`oil-slumps-brent-90-65-wti-below-81-trump-iran-gold-3600-2026-12-24.md`
  7. 🔮 AI 焦點盲盒：`blindbox-el-nino-latam-disaster-bolivia-goldmine-paraguay-2026-12-24.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-24] note & slide | 產出 2026-12-24 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-24-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-24-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-24-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/23 美股重返五萬點與美中休戰延半年座標、原油挫 3.5% 至 $90.65 與黃金守穩 $3,600、PJM 容量缺口飆 139% 與 CSP 自建電力轉向、台廠重電五雄×京元電 392 億 AI 測試擴產雙支柱、百年強聖嬰對雙航道與農礦二次通膨三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-25] ingest | 匯入 2026-12-25 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-25.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-santa-rally-trump-to-sign-chip-bill-megaspeed-2026-12-25.md`
  2. 台股大盤與核心半導體：`tw-tsmc-trump-450b-texas-vs-265b-az-clarification-2026-12-25.md`
  3. 台股大盤與核心半導體：`tw-heavy-electric-inverters-us-doe-grid-security-review-2026-12-25.md`
  4. 前瞻科技與台廠供應鏈：`nvidia-china-business-44b-risk-us-export-controls-2026-12-25.md`
  5. 前瞻科技與台廠供應鏈：`tw-tsmc-2030-green-energy-10b-kwh-shortfall-supply-chain-2026-12-25.md`
  6. 國際匯市與大宗避險資產：`oil-steady-brent-90-53-oman-houthis-us-10y-yield-503-2026-12-25.md`
  7. 🔮 AI 焦點盲盒：`blindbox-trump-china-chip-bill-eu-retaliation-cuba-military-2026-12-25.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-25] note & slide | 產出 2026-12-25 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-25-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-25-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-25-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/24 平安夜站上 40 週均線與川普翻盤暨耶誕行情座標、油市 EIA 累庫對決阿曼／沙國遇襲、輝達中國 $440 億風險與 H3C 砍半暨 Megaspeed 起訴圖譜、美 DOE 12/29 電網國安審查引爆台灣重電與逆變器轉單矩陣、川普簽晶片法案與古巴動武三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。

## [2026-12-26] ingest | 匯入 2026-12-26 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-26.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`china-stocks-us-chip-curbs-rare-earth-retaliation-2026-12-26.md`
  2. 台股大盤與核心半導體：`tw-abf-substrate-ibiden-2035-unimicron-kinsus-2026-12-26.md`
  3. 台股大盤與核心半導體：`tw-stock-weekly-38040-emerging-cybersec-2026-12-26.md`
  4. 前瞻科技與台廠供應鏈：`ai-safety-pace-quitting-16-researchers-rsi-regulation-2026-12-26.md`
  5. 前瞻科技與台廠供應鏈：`kr-customs-ai-cyberattack-860k-records-leak-2026-12-26.md`
  6. 國際匯市與大宗避險資產：`copper-lme-11500-low-332b-mining-gap-ai-grid-2026-12-26.md`
  7. 🔮 AI 焦點盲盒：`blindbox-ny-extends-datacenter-moratorium-36mw-2027-2026-12-26.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-26] note & slide | 產出 2026-12-26 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-26-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-26-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-26-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/25 美港休市陸股設備材料 -4% vs 稀土報復逆揚、LME 期銅回測 $11,500 vs 2050 年 $3,320 億供給缺口、AI 網攻跨國滲透韓國海關 86 萬筆與台美資安估值重估、Ibiden 滿單至 2035 引爆欣興／景碩 2027–2029 轉單矩陣、紐約州 36 MW 資料中心禁建令延至 2027 年底三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-27] ingest | 匯入 2026-12-27 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-27.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-cuba-warship-tankers-congress-funding-clash-2026-12-27.md`
  2. 台股大盤與核心半導體：`tw-cleanroom-semis-1t-backlog-lixiang-han-tang-marketech-2026-12-27.md`
  3. 台股大盤與核心半導體：`tw-robotics-non-red-supply-chain-2027-commercialization-2026-12-27.md`
  4. 前瞻科技與台廠供應鏈：`pimco-ai-1t-financing-ccc-credit-divergence-2027-2026-12-27.md`
  5. 前瞻科技與台廠供應鏈：`north-korea-facestealer-ai-crypto-hacks-6-3b-binance-2026-12-27.md`
  6. 國際匯市與大宗避險資產：`iraq-us-oil-play-12m-bpd-exxon-chevron-opec-2026-12-27.md`
  7. 🔮 AI 焦點盲盒：`blindbox-israel-beirut-strike-ceasefire-breach-hezbollah-2026-12-27.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-27] note & slide | 產出 2026-12-27 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-27-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-27-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-27-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【美古 7.5 英里海空集結與國會 12/28 阻戰費、PIMCO AI 融資破兆與 CCC 級債極值、北韓 FaceStealer 四大 AI 網攻與資安剛需、台系無塵室五雄破兆在手訂單矩陣、貝魯特破紅線與古巴雙線地緣火藥庫三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-28] ingest | 匯入 2026-12-28 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-28.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-final-week-futures-fomc-minutes-chip-bill-2026-12-28.md`
  2. 台股大盤與核心半導體：`tw-stock-2026-year-end-countdown-tx-night-minus-299-2026-12-28.md`
  3. 台股大盤與核心半導體：`tw-ic-design-5-tigers-pqc-aspeed-mediatek-phison-2026-12-28.md`
  4. 前瞻科技與台廠供應鏈：`trump-warns-chip-export-bill-ww3-taiwan-attack-inevitable-2026-12-28.md`
  5. 前瞻科技與台廠供應鏈：`tw-green-energy-shortage-exporters-re100-6pct-cost-matrix-2026-12-28.md`
  6. 國際匯市與大宗避險資產：`gold-3619-dxy-106-usdjpy-162-oil-90-israel-bekaa-strikes-2026-12-28.md`
  7. 🔮 AI 焦點盲盒：`blindbox-serbia-election-saicic-86pct-gru-defense-plant-blast-2026-12-28.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-28] note & slide | 產出 2026-12-28 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-28-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-28-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-28-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【2026 封關週美亞股開盤與 12/30 FOMC 紀要座標、DXY 106.1／¥162／金價 $3,619.62 對決以軍貝卡 21 輪與低量油價、台灣出口商綠電荒 RE100 6% 與 2.68–8.64 元三階成本矩陣、台灣 IC 設計五虎 PQC 量產與 IP 授權地圖、塞爾維亞變天與疑俄 GRU 破壞歐陸工業三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-29] ingest | 匯入 2026-12-29 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-29.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-cuba-strikes-record-trade-deficit-fomc-2026-12-29.md`
  2. 台股大盤與核心半導體：`tw-stock-37870-tx-night-rebound-644-sox-up-2026-12-29.md`
  3. 台股大盤與核心半導體：`tw-otc-defaults-win-semis-5th-luxnet-2nd-25-6m-2026-12-29.md`
  4. 前瞻科技與台廠供應鏈：`us-pentagon-removes-cxmt-1260h-military-blacklist-2026-12-29.md`
  5. 前瞻科技與台廠供應鏈：`singapore-charges-megaspeed-162m-nvidia-h800-servers-2026-12-29.md`
  6. 國際匯市與大宗避險資產：`gold-3600-dxy-106-4-usdjpy-163-oil-brent-90-cuba-iran-2026-12-29.md`
  7. 🔮 AI 焦點盲盒：`blindbox-us-airstrikes-cuba-havana-aukus-backlash-lng-2026-12-29.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-29] note & slide | 產出 2026-12-29 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-29-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-29-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-29-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/28 美股四大指數與必需消費／稀土分化、DXY 106.4／日圓 ¥163／黃金破 $3,600 與油價回歸荷姆茲水雷、Megaspeed 案美星三維司法與出口圍堵閉環、櫃買 31 起破 10.57 億違約交割與穩懋／華星光明細、美軍空襲古巴與澳洲 AUKUS 反噬三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。



## [2026-12-30] ingest | 匯入 2026-12-30 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-30.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-10y-506-fed-minutes-tips-cuba-2026-12-30.md`
  2. 台股大盤與核心半導體：`tw-stock-38774-surge-904-foreign-buy-224b-tx-night-minus-370-2026-12-30.md`
  3. 台股大盤與核心半導體：`tw-optical-transceivers-china-price-hike-800g-1-6t-dsp-2026-12-30.md`
  4. 前瞻科技與台廠供應鏈：`samsung-1-4nm-one-team-2029-vs-tsmc-a14-2028-2026-12-30.md`
  5. 前瞻科技與台廠供應鏈：`google-gemini-4-model-theft-cyber-stocks-ai-security-2026-12-30.md`
  6. 國際匯市與大宗避險資產：`gold-3542-dxy-106-7-usdjpy-162-7-oil-api-build-8-5m-2026-12-30.md`
  7. 🔮 AI 焦點盲盒：`blindbox-trump-truth-api-100k-wall-street-unconstitutional-2026-12-30.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-30] note & slide | 產出 2026-12-30 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-30-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-30-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-30-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/29 美股四大指數與費半／資安／亞盤分化、黃金破 $3,550／DXY 106.69＆¥162.7／API +850 萬桶累庫座標、台積電 A14 vs 三星 SF1.4 先進製程競合表、大陸 800G／1.6T 漲價與美系 DSP 雙寡頭外溢台廠矩陣、Truth API 月費 $10 萬違憲裁定三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2026-12-31] ingest | 匯入 2026-12-31 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_12-31.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-wall-street-3day-loss-sp500-death-cross-fed-minutes-2026-12-31.md`
  2. 台股大盤與核心半導體：`tw-stock-39075-2day-gain-tx-night-minus-720-closing-day-2026-12-31.md`
  3. 台股大盤與核心半導體：`google-tpu-tsmc-wafer-parity-nvidia-mediatek-winner-2026-12-31.md`
  4. 前瞻科技與台廠供應鏈：`oracle-broadcom-15-7b-financing-openai-jalapeno-chips-2026-12-31.md`
  5. 前瞻科技與台廠供應鏈：`tw-accton-bis-entity-list-error-cleared-2026-12-31.md`
  6. 國際匯市與大宗避險資產：`oil-eia-5m-build-wti-76-brent-87-gold-3524-dxy-106-9-2026-12-31.md`
  7. 🔮 AI 焦點盲盒：`blindbox-houthis-strike-saudi-jazan-refinery-riyadh-vision2030-2026-12-31.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2026-12-31] note & slide | 產出 2026-12-31 全球金融市場日報與 11 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/12-31-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 11 頁宏觀到微觀深度漏斗大綱 `slides/drafts/12-31-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/12-31-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/30 美股連三黑與標普死亡交叉／封關亞盤座標、EIA +500 萬桶暨 SPR 2.557 億桶與美元 107／黃金 $3,524 座標、Google TPU 2027 投片追平輝達版圖圖譜、台廠聯發科 $160 億 ASIC 與智邦 BIS 即刻豁免雙引擎矩陣、胡塞襲沙國吉贊煉油廠油輪與利雅德電廠三線尾部外溢矩陣】及具類型標註之 `.callout` 見解卡片）。


## [2027-01-01] ingest | 匯入 2027-01-01 五大類 7 篇財經新聞（含 AI 國際焦點盲盒）
- 執行 `scripts/fetch_candidates.py` 產出 `raw/candidates_01-01.json`（共 54 則候選新聞），依 `AGENTS.md` 第 5.5 節標準自主遴選 7 篇核心文章存檔至 `raw/`：
  1. 美國總經與政策：`us-2027-outlook-no-santa-death-cross-canada-35pct-tariff-2027-01-01.md`
  2. 台股大盤與核心半導體：`musk-1-2m-blackwell-gb300-tw-closing-38835-server-chain-2027-01-01.md`
  3. 台股大盤與核心半導體：`tw-landmark-3081-ms-target-cut-2000-silicon-photonics-2027-01-01.md`
  4. 前瞻科技與台廠供應鏈：`us-chip-act-31-equip-makers-28-4b-150day-china-fabs-2027-01-01.md`
  5. 前瞻科技與台廠供應鏈：`crypto-hack-losses-10b-2026-dprk-7b-ai-pqc-risks-2027-01-01.md`
  6. 國際匯市與大宗避險資產：`wall-street-2026-close-oil-iran-copper-15pct-tariff-yield-surge-2027-01-01.md`
  7. 🔮 AI 焦點盲盒：`blindbox-socal-catastrophic-storm-el-nino-tornado-800k-evac-2027-01-01.md`
- 編譯產出對應 7 篇 `wiki/*.html` 頁面（含 MathJax LaTeX 公式渲染、標準語意標籤與跨日／跨條目雙向交叉連結），並更新 `index.html` 首頁目錄與最新日報簡報連結。

## [2027-01-01] note & slide | 產出 2027-01-01 全球金融市場日報與 12 頁深度漏斗簡報
- 嚴格依據 `wiki/` 既有條目萃取產出 `notes/01-01-daily-report.md`，全篇每一論點皆標註 `[條目名稱](../wiki/xxx.html)` 來源標籤，並於文末附上待擴充外部參考文獻與 Ingest 指令。
- 產出 12 頁宏觀到微觀深度漏斗大綱 `slides/drafts/01-01-daily-report-slides.md` 及 Reveal.js + MathJax 網頁簡報 `slides/html/01-01-daily-report-slides.html`（含封面深色金融背景圖、頁內雙標籤、五張深色內嵌 SVG 圖表【12/31 美股連四黑與 10Y 破 5.2%／寬度背離座標、伊朗戰訊油價飆 7% 與精煉銅 15% 關稅／美元亞股座標、美新法 31 家設備商 $284 億曝險與中國 343 台 ASML 死穴圖譜、SpaceX 120 萬顆 Blackwell／GB300 與鴻海 10.23 兆／緯創史高對照、強聖嬰南加州跨年巨災對產險再保／SFO 物流／雙半球實體通膨三線外溢矩陣】及具類型標註之 `.callout` 見解卡片）。
