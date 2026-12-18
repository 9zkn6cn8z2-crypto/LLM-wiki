# 美商務部長盧特尼克參院投震撼彈：擬於一個月內立法強制晶片內建 GPS 定位，走私進中國即自動「變磚鎖死」（2026-12-18）

> 來源：[TechCrunch — Lutnick says he will require tech to ‘brick’ chips and GPUs smuggled into China](https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/) ｜ 發布時間：2026-12-18 03:55（台北時間）

## 核心事實與量化數據
* **盧特尼克 12/17 參院銀行委聽證會預告「強制晶片遠端鎖機（Bricking）」新規**：
  * 美國商務部長 **Howard Lutnick** 在參議院銀行、住宅與都市事務委員會聽證會上接受輝達出口管制晶片走私中國案質詢時宣布，商務部正草擬一項新規，**預計在未來一個月內發布**。
  * **核心內容**：強制所有受出口管制之晶片與 GPU 製造商（**明確點名輝達 Nvidia、超微 AMD 與英特爾 Intel**）在軟體／韌體層級內建類似 **GPS 定位追蹤機制**；一旦檢測到該晶片進入中國（或受禁運地區），系統將**自動「變磚（brick）」並強制停機關機**。
* **從「被動遙測稽核」全面升級為「主動自動斷電」**：
  * Lutnick 坦承商務部人力與資源有限、無法查遍所有走私案，因此必須將執法壓力與防護權限直接轉嫁給晶片商。
  * 先前輝達已於上月強制非美國 Neocloud 業者安裝 **Fleet Intelligence** 軟體以追蹤硬體位置供政府查核，但 AMD 與 Intel 至今均未公開討論類似定位工具；新制將使所有業者從「配合政府稽核」強制升級為「技術性自動停機」。
* **商業與技術反作用力風險**：
  * **誤殺成本極高**：鑑於高階 AI GPU 單價昂貴，自動鎖機流程一旦出現定位誤判（false positives），將對客戶與雲端營運商造成鉅額財損。
  * **海外客戶信任危機與本土替代加速**：如同先前美國限制 Anthropic 的 Mythos 與 Fable 資安模型對外授權引爆亞洲新創加速自研替代，強制內建「美國政府遠端殺手開關（Kill Switch）」恐嚴重衝擊海外非美客戶購買美系 AI 晶片的意願。
  * **中國市場雙向冷卻**：TechCrunch 指出中國先前已不讓國內企業購買全數獲准出口的輝達 H200，隨後美方撤銷 H200 銷中許可並導致輝達認列過剩庫存損失。

## 因果傳導鏈推論
$$\text{Megaspeed 走私案引發國會問責} \longrightarrow \text{商務部擬 1 個月內強制 NVDA/AMD/INTC 晶片內建「進中國自動變磚」開關} \longrightarrow \text{稽核責任與誤殺成本轉嫁晶片廠與海外雲端／OEM} \longrightarrow \text{加劇非美客戶對美系算力「可被遠端關閉」之戒心，推升供應鏈合規成本與海外整機櫃（L6–L10）追蹤認證門檻}$$

## 知識庫連貫與衝突
* **貫穿輝達合規路線的三段式升級**：從 12/09《[SDNY 起訴 Megaspeed 走私逾 $25 億輝達晶片](../wiki/us-doj-indicts-megaspeed-smuggling-2-5b-nvidia-chips-2026-12-09.html)》、12/11《[黃仁勳國會拋只租不賣＋Fleet 遙測](../wiki/nvidia-huang-congress-rent-not-sell-compliance-b300-2026-12-11.html)》與 12/17《[華倫將台灣、南韓等 10 國列入輝達晶片調查](../wiki/tw-stock-36866-v-rebound-2100-sox-6pct-warren-probe-2026-12-17.html)》，本條目印證白宮為回應國會怒火，選擇以「強制自動變磚」取代單純事後稽核。
* **與台廠 ODM 風險隔離直接掛鉤**：如同 12/12《[輝達海外只租不賣促台鏈強化美國製造與 L6–L10 轉移 KYC 風險](../wiki/tw-stock-2065-plunge-rubin-rent-only-l10-us-mfg-2026-12-12.html)》，若未來韌體自動鎖死成為聯邦法規，台系代工廠（鴻海、廣達、緯創）出貨海外 Neocloud 之測試驗證、物流定位與法律免責條款勢必重寫。

## 短線催化劑
* **未來 30 天（2027 年 1 月中旬前）美國商務部 BIS 正式公布「晶片定位與自動鎖機」草案條文**。
* **2027 年初參院銀行委主席 Tim Scott 傳喚輝達董事長 Harvey Jones 與 3 名董事出席公開聽證會**。
