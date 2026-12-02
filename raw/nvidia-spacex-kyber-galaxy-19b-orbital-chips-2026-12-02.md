# 輝達攜手 SpaceX 推「Kyber Galaxy」太空算力平台：2027 升空、年耗 190 億美元晶片並牽動台廠衛星與 AI 伺服器鏈（2026-12-02）

> 來源：[TechCrunch - SpaceX is planning to launch $19 billion of chips into space every year (2026-12-01)](https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/) ｜ [經濟日報 - AI 明年上太空！輝達、SpaceX 重磅合作 台鏈跟著起飛（2026-12-02）](https://money.udn.com/money/story/5612/9914217)

## 核心事實與量化數據
* **輝達 GTC DC 發布「Kyber Galaxy」軌道太空超級電腦，2027 Q3 首波升空**：
  * 輝達 12/01 於 GTC DC 大會攜手 SpaceX 發表專為軌道資料中心共同設計的太空算力平台 **Kyber Galaxy**（取代今年春季曾提及但未量產的 Vera Rubin Space-1 晶片設計）。
  * **硬體規格與資料差異**：單套 Kyber Galaxy 重約 **0.5 噸**、體積僅為地球同級 Kyber 機櫃的 **三分之一**，採無排線、抗輻射、粒子撞擊自動修復與真空不釋氣特種材料設計，功耗約 **220 kW**（對應 SpaceX Starmind 衛星供電規格）；內部搭載 **72 顆 Vera Rubin GPU**，至 CPU 數量則見 **TechCrunch 報導為 36 顆 Vera CPU、經濟日報報導為 32 顆 Vera CPU**（透過 NVLink 互連）。
  * **量產與部署時程**：輝達預計 **2027 年** 供貨 Kyber Galaxy，馬斯克預告首批太空資料中心衛星將於 **2027 年第 3 季（Q3）** 透過 Starship 升空；先前 SpaceX 已在德州 Cameron County 申請環評建置地面測試機房，以預先對抗輻射晶片進行數月「燒機（burn-in）」篩選。
* **龐大晶片資本支出規模：年耗 190 億美元晶片，遠期想像達 4 兆美元**：
  * 單套 Kyber Galaxy 晶片成本約 **400 萬美元**（對照地面版完整 NVL72 機櫃含記憶體與周邊約 **780 萬美元**）。
  * 若要部署 **FCC 上週核准的 100 萬顆 Starmind 衛星**，僅晶片成本即高達 **4 兆美元**；FCC 執照要求 2038 年前須部署半數（50 萬顆），相當於 **2 兆美元** 晶片承諾。
  * **中期實務估算（2027 年底 1 GW/年）**：若達成馬斯克預期 2027 年底前每年部署 **1 GW** 軌道算力（約 **4,500 顆衛星／年**），每年僅晶片採購成本就高達 **190 億美元**；Jefferies 分析師 Sheila Kahyaoglu 預估至 **2030 年** SpaceX 軌道 AI 算力將達 **4.1 GW**（占其預估全球總算力 28.5 GW 的 **13%**），支撐 SpaceX 逼近 **2 兆美元** 完全稀釋估值。
* **台廠供應鏈受惠名單 & FCC 離軌銷毀與 400 億債務抵押衝突**：
  * **台鏈受惠**：經濟日報指出 **鴻海、廣達、仁寶、英業達、緯創**（AI 伺服器與機箱系統）及 **昇達科、華通**（低軌衛星零組件與高階衛星板）將迎來新一波軌道 AI 訂單。
  * **監管與財務衝突暗礁**：FCC 雖核准 100 萬顆衛星，但**正式駁回 SpaceX 豁免「壽命結束須大氣層燒毀（deorbit）」的申請**；這不僅衝擊太空垃圾與鋁燒蝕環境風險，更直接撞擊 SpaceX 為採購 GPU 所籌措的 **400 億至 440 億美元債務融資**——債權人原本要求晶片保留可回收/扣押擔保權，若衛星強制燒毀將使軌道晶片徹底喪失殘值與抵押擔保功能。

## 因果傳導鏈推論
$$\text{FCC 核准 100 萬顆 Starmind＋Kyber Galaxy（72 Rubin GPU）2027 升空} \longrightarrow \text{2027 年起年耗約 \$190 億晶片（4,500 顆衛星）} \longrightarrow \text{台廠低軌衛星（昇達科／華通）與 AI ODM 迎新藍海，惟 FCC 強制燒毀令衝擊 \$440 億債權抵押}$$

## 知識庫連貫與衝突
* **完美串接 SpaceX 發債與 FCC 衛星許可**：本案直接驗證了 [11/22 SpaceX 440 億美元 Saturn SPV 發債買輝達晶片](spacex-goldman-apollo-44b-bonds-nvidia-ai-chips-2026-11-22.html)（當時債券設有「禁止升空、限地面運行」條款）與 [11/26 FCC 核准 100 萬顆 Starmind 衛星](spacex-fcc-1m-orbital-ai-satellites-starmind-2026-11-26.html) 之間的結構性張力——FCC 本週駁回免燒毀申請，使「地面 SPV 債權抵押」與「太空軌道算力部署」的融資隔離問題更形尖銳。
* **規格數據對照**：Kyber Galaxy 搭載之 Vera CPU 數量，TechCrunch（引述算力架構規格）載明為 **36 顆**（對應地面 NVL72 比例），經濟日報則載明為 **32 顆**，待輝達官方白皮書進一步對齊。

## 短線催化劑
* **12/02（週三）台股低軌衛星與 AI 伺服器族群對 SpaceX＋輝達太空平台之盤中反應**。
* **2027 年 Q3 SpaceX Starship 首批 Kyber Galaxy 軌道衛星發射進度與地面德州 Cameron County 環評審批**。
