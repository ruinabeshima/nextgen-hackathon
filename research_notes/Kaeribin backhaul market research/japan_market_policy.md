# Japan road freight market, load-efficiency problem and shared/return-trip policy (as of Dec 2026)

Research date: 2026-12-12. Primary sources: MLIT (国土交通省), Cabinet Secretariat, MAFF, the Japan Trucking Association (全日本トラック協会, JTA), and an MLIT advisory paper by Ryutsu Keizai University (流通経済大学). Trade press (日本食糧新聞, LNEWS, LOGISTICS TODAY, ベストカー) fills some gaps. Lines marked "(search summary)" come from a search-result summary; the page itself was not opened, so treat them as less certain. Japanese fiscal years (FY) run April to March.

---

## Q1. Size of the Japanese road freight / trucking market

### Takeaway
Trucking (トラック運送事業) earned about ¥20.0 trillion in FY2023. It has 62,383 operators (99.9% SMEs) and about 1.47 million vehicles in FY2024, and about 860,000 drivers in FY2025. Trucks carry over 90% of domestic freight by tonnes and over 50% by tonne-km. The industry is fragmented and barely profitable: about half of firms lose money, and 74% run 20 vehicles or fewer.

### Cited Findings
- **Trucking market size (MLIT, July 2026):**
  - Operating revenue (営業収入): **¥20兆392億円 (≈¥20.04 trillion), FY2023**.
  - Operators (事業者数): **62,383, FY2024**.
  - Vehicles (車両数): **1,468,675, FY2024**.
  - Employees: **2.01 million, FY2025**.
  - Truck drivers: **860,000 (86万人), FY2025**.
  - **SME share: 99.9%**.
  - Source: [MLIT 物流・自動車局「トラック運送業をとりまく現状及び最近の取り組み」(令和8年7月), p.4](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Breakdown by segment (same MLIT table):**
  - 一般貨物 (general trucking, excluding LTL and hearse): ¥14兆4,635億円 revenue, 56,954 operators, 1,439,472 vehicles.
  - 特別積合せ (scheduled LTL trunk networks): ¥5兆4,950億円, 323 operators, 11,161 trunk vehicles.
  - 霊きゅう (hearse): ¥653億円.
  - 特定 (single-shipper): ¥151億円.
  - Source: [MLIT, July 2026, p.4](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Logistics as a whole:** revenue of about ¥29 trillion (2% of all industries) and about 2.23 million employees (3% of employment). — [MLIT, July 2026, p.2](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Modal share:** "トンベースで自動車が９割超、トンキロベースでは自動車が約５割超、内航海運が約４割、鉄道が５％程度" (trucks over 90% by tonnes and over 50% by tonne-km; coastal shipping about 40%; rail about 5%). — [MLIT, July 2026, p.2](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
  - FY2024 chart labels as extracted: road about 37億 t of about 40.4億 t total; road 232 bn tonne-km, coastal 153, rail 18, air 0.77. That puts road at roughly 92% of tonnes and roughly 57% of tonne-km.
  - These are my reading of chart text, so verify visually before quoting exact figures.
- **Truck freight demand baseline:** 25.1億 t in FY2024, used by MLIT as the base for 2030 supply-demand scenarios. 2019 level was 28.4億 t. — [MLIT 総合物流施策大綱検討会 提言案 資料1-1](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984794.pdf)
  - NX総研's 2019 baseline matches: 営業用 trucks carried 28.4億 t with 860,000 drivers. — [ベストカー, 2022-11-30, on the NX総研 estimate](https://bestcarweb.jp/?p=554443)
- **Fragmentation:** 74.2% of operators have 20 or fewer vehicles; firms with 10 or fewer are the largest group. — [MLIT, July 2026, p.5](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Profitability by fleet size** (JTA 経営分析報告書, FY2024 決算):
  - ≤10 vehicles: −2.3%.
  - 11–20: 0.1%.
  - 21–50: 0.9%.
  - 51–100: 2.1%.
  - 101+: 2.3%.
  - All of these are below the 2.98% "appropriate profit" assumed in the standard freight rates.
  - Source: [MLIT, July 2026, p.5–6](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Average firm** (JTA FY2024 決算, 2,631 firms analysed): revenue ¥285.2m (+8.0% YoY), operating margin 1.0%, ordinary margin 2.5%; 52% made an operating profit. — [LOGISTICS TODAY](https://www.logi-today.com/943949) (search summary)
- **Weak pricing power:** in the SME Agency's March 2026 follow-up survey, trucking ranked **31st of 32 industries** for getting cost increases passed on to its customers, and 32nd of 32 as a buyer passing costs on. — [MLIT, July 2026, p.7](https://www.mlit.go.jp/jidosha/content/002013675.pdf)

### Inferences
- **Revenue per vehicle:** ¥20.04 tn ÷ 1.469 m vehicles ≈ **¥13.6m per vehicle per year**, or about ¥54,600 per vehicle-day over 250 working days.
  - For 一般貨物 alone: ≈ ¥10.0m per vehicle, about ¥40,000 per day.
  - This is close to the ¥58,500–62,000 cost and rate per standard trip in the Kaeribin case (Case Exh. 7), which supports the case's unit economics as realistic.
  - The year bases differ (FY2023 revenue, FY2024 vehicles), so this is approximate.
- **Carriers and shippers are both long-tail.** The 74% of carriers with ≤20 trucks are loss-making or near zero margin, so any extra revenue from return legs at almost no marginal cost matters a lot to them. That is the core of the Kaeribin carrier value proposition.

### Gaps
- I found no official count of **営業用 trucks by size class** in this pass. The vehicle total includes small trucks, and the RKU paper only gives the tonnage share for vehicles of 11 t and over (see Q2).
- The JTA's 「日本のトラック輸送産業 現状と課題 2025」 PDF was not retrieved. The MLIT July 2026 table above replaces it as the more recent official source.

---

## Q2. Load efficiency (積載効率), empty running and return-trip loading

### Takeaway
Load efficiency (積載効率) of for-hire standard trucks was **39.08% in FY2025**, down 2.3 points from about 41.3% in FY2024. MLIT's own explanation names **fewer return loads (帰り荷の減少)** as a cause. The figure has stayed around 38–41% for years and has declined since deregulation in 1990. The government target is **44% by FY2028/2030**. No current national figure for 実車率 (share of distance run loaded) or for return-leg loading was found.

### Cited Findings
- **積載効率, 営業用普通 trucks:**

  | FY | 積載効率 |
  |---|---|
  | 2020 | 38.2% |
  | 2021 | 38.5% |
  | 2022 | 39.7% |
  | 2023 | 39.9% |
  | 2024 | 41.3% |

  - Source: 自動車輸送統計年報 FY2020–23 and 月報 FY2024, as charted in [流通経済大学 味水「トラック輸送における労働需給ギャップの将来推計」(2026-02-26, MLIT 検討会 資料1-2), p.24](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984795.pdf)
  - The same paper notes a shift to larger trucks: vehicles of 11 t and over carried 52.4% of tonnage in FY2020 and 57.0% in FY2024.
- **FY2025 (年報 released 2026-09-28):** 営業用普通 積載効率 **39.08%**, "前の年度に比べ2.3ポイント悪化" (2.3 points worse than the previous year). The article gives the growth of relay transport (中継輸送) and fewer return loads (帰り荷の減少) as the causes. — [日本食糧新聞, 2026-10-02](https://news.nissyoku.co.jp/?p=1323534)
- **FY2024 (年報 released 2025-09-26):** for-hire truck load factor 41.3%, up 1.4 points, "9年ぶり40％台回復" (back above 40% for the first time in nine years). — [日本食糧新聞, 2025-10-01](https://news.nissyoku.co.jp/news/yokotah20250929035540883)
- **Long-run trend:** "実車率・積載率は平成2年の参入規制緩和以降減少傾向にある" (both loaded-distance ratio and load factor have been falling since the 1990 entry deregulation). The chart in this document has no extractable numbers. — [MLIT, July 2026, p.3](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Definitions** (MLIT 自動車輸送統計):
  - 実車率 = 実車キロ ÷ 走行キロ (loaded km over total km).
  - 積載効率 = 輸送トンキロ ÷ 能力トンキロ (tonne-km carried over tonne-km of capacity), which equals 積載率 × 実車率 (load factor × loaded-distance ratio).
  - Sources: [MLIT 用語解説](https://www.mlit.go.jp/k-toukei/jidousya_yougo.html) (search summary); [LNEWS 物流の読解術 第32回, 2025-11-25](https://www.lnews.jp/2025/11/r1125702.html)
  - The survey and aggregation method changed in 2010 and again in April 2020, and earlier data were back-cast with linking coefficients, so long-run comparisons are approximate. — [MLIT, July 2026, p.3](https://www.mlit.go.jp/jidosha/content/002013675.pdf); search summary on the 2020 change
- **Empty running on trunk corridors (uncertain, older):** an MLIT road-council traffic survey found that on Kanto–Chubu–Kinki inter-regional flows of standard trucks, the single largest "commodity" was empty (空車): 27.5% on one section and 35.8% on another. Date and method were not confirmed. — [MLIT 道路 council doc](https://www1.mlit.go.jp:8088/road/ir/ir-council/buturyu_douro/pdf02/05.pdf) (search summary)
- **Government recognises the empty-return problem:**
  - MLIT's relay-transport explainer: "復路は空荷となり、空車回送分の輸送力のロスが発生" (the return leg runs empty, so the capacity of that empty repositioning is lost). Relay transport is promoted partly to secure return loads.
  - The relay-transport promotion law amendment was promulgated on 2026-05-20.
  - Source: [JIL forum, MLIT 行政報告 resume (2026-05-29)](https://www.jil.go.jp/event/ro_forum/20260529/resume/03-gov-report-sashida.pdf)
- **Waiting and handling time is falling fast** (MLIT survey of driver duty time per operation):
  - FY2025: average duty time 10h13m, of which 荷待ち・荷役等 (waiting, loading and related work) was 2h02m.
  - Change from FY2024: duty time −1h33m, waiting and handling −1h16m.
  - Source: [MLIT, July 2026, p.18](https://www.mlit.go.jp/jidosha/content/002013675.pdf)

### Inferences
- **The case figures fit the official data.** The case's "trucks run ~38% full" matches the official 積載効率 of 38–41% (FY2020–25). Its "returns 27% loaded / 44% of return km empty" are company-level and plausible, but **no official national return-leg statistic exists to confirm them**. Present them as case-company data.
- **FY2025 is a strong pitch hook.** The government's own statistics show load efficiency falling 2.3 points, and the cited reason is fewer return loads. At the same time the legal target is 44%. The gap between 39% and 44% is the policy problem Kaeribin addresses.
- **Freed driver time could go to backhaul work.** As waiting time falls, drivers gain hours that could be used for short backhaul pickups within the 960-hour overtime cap.
  - This is consistent with Kaeribin's 30-minute added-time cap per trip.

### Gaps
- No recent official **national 実車率** (loaded-distance ratio) figure was retrieved. The MLIT chart exists but its numbers could not be extracted.
- No official statistic on **return-leg loading** or the **share of empty return km** for Japan. The case's 27% / 44% cannot be benchmarked.
- No size-class breakdown of 積載効率 was extracted. The RKU chart is titled 車種別 (by vehicle type), but only the aggregate series came through.

---

## Q3. The 2024 problem: overtime cap, capacity shortfall, drivers, wages

### Takeaway
- **Overtime cap:** 960 hours a year for truck drivers since April 2024, with tighter duty-time rules.
- **The 2024 shortfall was largely avoided:** NX総研 had projected 14% for 2024 and 34% for 2030. As of 2026, MLIT says the 14% gap was "概ね克服" (largely overcome).
- **The 2030 shortfall has been re-estimated:** now about 7% on average and up to about 25% in the worst case, versus the 34% headline in the case.
- **Drivers:** about 880,000 in 2024, projected to fall to about 813,000 by 2030, average age about 50.
- **Pay and hours:** wages are 7–18% below the all-industry average, and hours about 20% longer.

### Cited Findings
- **Working-time rules from April 2024:**
  - Overtime capped at **960 h/yr** (excluding holiday work).
  - 改善基準告示 (MHLW duty-time standards): annual duty time 3,300 h in principle (3,400 h by agreement); monthly 284 h (310 h max); daily 13 h in principle and 15 h max.
  - Before: 3,516 h, 293 h and 16 h.
  - Source: [MLIT, July 2026, p.10](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Original NX総研 estimate (November 2022, base year 2019):**
  - 2024: shortfall of **14.2% (about 4.0億 t)**.
  - 2030: shortfall of **34.1% (9.4億 t)**.
  - By shipper type, the worst was agricultural and fishery shipper groups at **32.5%**, followed by LTL (特積み) at 23.6%.
  - By region: Chugoku 20.0%, Kyushu 19.1%, Kanto 15.6%.
  - Sources: [ベストカー, 2022-11-30](https://bestcarweb.jp/?p=554443); [MAFF タスクフォース, JTA presentation 2025-11-12](https://www.maff.go.jp/j/shokusan/ryutu/attach/pdf/buturyu-654.pdf)
  - Nomura Research Institute's parallel estimate was about 35% short in 2030. — [MAFF/JTA 2025-11-12](https://www.maff.go.jp/j/shokusan/ryutu/attach/pdf/buturyu-654.pdf)
- **Prefecture-level projections:**
  - 2030: Akita about 46% short, Kochi about 42% short ("貨物が運べなくなる可能性", freight that may not get carried). — [MAFF/JTA 2025-11-12](https://www.maff.go.jp/j/shokusan/ryutu/attach/pdf/buturyu-654.pdf)
  - No Toyama, Ishikawa or Niigata figures were found.
- **Official re-estimate (MLIT, 2025–26):**
  - Of the roughly 34% gap originally assumed for 2030, about 14 points was "概ね克服" thanks to public and private 2024-problem measures. Truck demand also fell about 12%.
  - Re-verified outlook for 2030: shortfall of "平均で約7％～最大で約25％(1.7億トン～7.2億トン)" (about 7% on average, up to about 25%).
  - The new outline therefore prepares measures worth up to about 26 points of capacity.
  - Source: [MLIT 提言案 資料1-1](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984794.pdf)
- **Scenarios behind the re-estimate:**
  - Base: 2024 truck freight of 25.1億 t.
  - 2030 demand: 24.3億 t on the average assumption, 25.1億 t on a 2024 base, 28.4億 t on a 2019 base.
  - 2030 supply: 22.6億 t (−9.9%) or 21.3億 t (−15.2%).
  - Source: [same, p.2](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984794.pdf)
- **RKU projection (2026-02-26):**
  - Status quo: 2030 shortfall **7.0% (1.7億 t)**, within a range from 25.2% short to 3.4% surplus.
  - Later years: 25.2% short in 2040 and 41.6% short in 2050.
  - If the law's waiting-time target is met, 2030 is roughly balanced.
  - If load efficiency also reaches 44% (a 6.5% productivity gain), 2030 has a 7.8% surplus.
  - Source: [RKU 資料1-2](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984795.pdf)
- **Driver numbers:**
  - **880,000 in 2024**: 431,000 large-truck for-hire drivers and 449,000 others, per the 賃金構造基本統計調査 (Basic Survey on Wage Structure).
  - Projected: **813,000 (2030)**, 620,000 (2040), 451,000 (2050).
  - Average monthly hours: 204.4 h in 2024, falling to 199.5 h in 2030.
  - Source: [RKU 資料1-2, Tables 8–9](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984795.pdf)
  - MLIT's own table gives 860,000 drivers for FY2025, from the Labour Force Survey. — [MLIT, July 2026](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Wages, hours and labour market:**
  - Annual wages are **about 7–18% below** the all-industry average.
  - Annual hours are **about 20% longer** than the all-occupation average.
  - The job-openings ratio is about **2× the all-occupation average**.
  - The age mix has fewer young and old workers and more middle-aged ones.
  - Source: [MLIT, July 2026, p.8](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
  - The JIL forum version of the same talk said wages were 5–15% lower and the openings ratio was above 2.0. — [JIL 行政報告, 2026-05-29](https://www.jil.go.jp/event/ro_forum/20260529/houkoku/03-gov-report-sashida.html)
- **JTA wage survey (FY2024 edition, published 2025-08-18; wages for May–July 2024):**
  - Average monthly wage ¥360,300 (+7.4%); including bonus, ¥404,100 a month (+6.3%).
  - Tractor-trailer (けん引) drivers are highest at ¥460,800.
  - Average age of male drivers is **49.7** (up from 49.0).
  - Source: [LNEWS](https://www.lnews.jp/2025/08/r0818901.html)
- **Compliance after the cap (JTA surveys):**
  - May–June 2025: 93% of carriers comply with the 960-hour cap (63.4% say all drivers comply, 29.6% say most do), and 76.3% meet the 改善基準告示.
  - Nov 2024–Jan 2025: 94.3% raised rates (20.2% by the full amount asked, 74.1% by less). The fees hardest to collect were waiting-time charges (47.3%) and ancillary work (45.4%).
  - Source: [MAFF/JTA 2025-11-12](https://www.maff.go.jp/j/shokusan/ryutu/attach/pdf/buturyu-654.pdf)
- **Enforcement:** FY2024 audits found 358 operators not meeting the new duty-time standards. — [JIL 行政報告](https://www.jil.go.jp/event/ro_forum/20260529/houkoku/03-gov-report-sashida.html)

### Inferences
- **The pitch should not lead with "34% short by 2030".** The government now treats it as a superseded scenario that assumed no measures were taken. A stronger framing:
  - "Even after the 2024 measures, MLIT expects up to 25% (7.2億 t) of truck capacity to be missing in 2030."
  - "Raising 積載効率 to 44% is one of the main official levers to close it."
  - "Agricultural shippers were projected to be the worst-hit shipper group (32.5%)."
- **The squeeze will grow after 2030.** Driver numbers fall 8% by 2030 and about 30% by 2040, so the structural pressure for better utilisation increases over time.

### Gaps
- No official 2030 shortfall figures for Hokuriku or Toyama, Ishikawa and Niigata.
- No exact 2025 annual-income figure for large-truck drivers versus the all-industry average. Only the 7–18% range was found.

---

## Q4. Laws and policy: efficiency law, trucking law, policy package, freight rates, subsidies, targets

### Takeaway
- **The 2024 law changes are now fully in force.** The 物流総合効率化法 (Act on Advancement of Integration and Streamlining of Distribution Business), renamed **物資の流通の効率化に関する法律** (Act on Improving the Efficiency of Goods Distribution), and the trucking business law were amended in 2024.
  - Since **April 2025**: all shippers and carriers have a duty to make efforts on efficiency, judged against national criteria. Those criteria explicitly include combining shippers' cargo, joint delivery and **securing return loads**.
  - Since **April 2026**: about 3,200 large shippers have been designated and must appoint a **CLO** and file plans and reports.
- **Targets for FY2028:** average load efficiency of 44%, half of vehicles at 50% or better, and 125 hours a year less waiting per driver.
- **Standard freight rates:** raised about 8% in 2024 and added a per-unit fare for consolidated shipments. They are **due to be abolished and replaced by a binding "適正原価" (fair-cost) floor** under the 2025 trucking reform laws, likely by about 2028.
- **New logistics outline (FY2026–2030):** approved by Cabinet on 2026-03-31.
- **Subsidies:** MLIT runs a dedicated subsidy for data-linkage platforms for joint delivery and return-load matching.

### Cited Findings
- **Amended logistics laws (公布 2024-05-15):**
  - From **2025-04-01**, every shipper (both consignor and consignee), franchise HQ and logistics operator has a duty to make efforts on efficiency, judged against national criteria (判断基準).
  - From **2026-04-01**, designated large operators (特定事業者) must file mid-to-long-term plans and periodic reports; the government can recommend and order. Designated shippers must appoint a **物流統括管理者 (CLO)** from executive management.
  - Source: [MLIT, July 2026, p.14–16](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Shippers' 判断基準 (efficiency criteria)** under "積載効率の向上等":
  - "複数の荷主の貨物の積合せ、共同配送、帰り荷の確保等のための実態に即したリードタイムの確保や荷主間の連携" (realistic lead times and cooperation between shippers to combine cargo, deliver jointly and secure return loads).
  - Also levelling volumes and "配車システムの導入等を通じた配車・運行計画の最適化" (optimising dispatch through dispatch systems).
  - Source: [MLIT, July 2026, p.15](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Designation thresholds:**

  | Category | Threshold | Approx. number |
  |---|---|---|
  | 特定荷主 (designated shippers) | ≥90,000 t of cargo handled | top ~3,200 companies |
  | 特定倉庫 (designated warehouses) | ≥700,000 t stored | ~70 |
  | 特定貨物自動車運送事業者 (designated carriers) | ≥150 vehicles | ~790 |

  - Source: [MLIT, July 2026, p.16](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
  - Schedule: notifications by end of May 2026, first plans by end of October 2026, first periodic report in July 2027. — [JIL 行政報告](https://www.jil.go.jp/event/ro_forum/20260529/houkoku/03-gov-report-sashida.html)
- **基本方針 (basic policy) targets for 令和10年度 (FY2028):**
  - **Waiting and handling:** cut 荷待ち・荷役等 (waiting, loading and related work) by 1 hour on 50% of operations, saving **125 h per driver per year**.
  - **Load efficiency:** **50% of vehicles at 50% 積載効率, and 44% across all vehicles**.
  - **Per-operation limit:** a separate goal of 2 hours or less of waiting and handling per operation.
  - Source: [MLIT, July 2026, p.15, 18](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
  - KPI three years after enforcement, against FY2019: transport capacity **+16% from higher load factors**. — MLIT/MAFF 物流効率化法 materials (search summary; [MAFF Hokkaido page](https://www.maff.go.jp/hokkaido/suishin/syokuhinsangyou/butsuryu-kouritsuka.html))
- **Trucking business law (2024 amendment):**
  - From 2025: written contracts listing services and charges are mandatory.
  - Prime contractors must keep a **実運送体制管理簿** (register of the actual carriers).
  - Duty to make efforts to place subcontracts properly; larger firms must adopt management rules and appoint an officer.
  - These **also apply to freight forwarders (利用運送事業者)** that act as subcontractors.
  - Source: [MLIT, July 2026, p.17](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **トラック適正化二法 (two trucking reform laws), promulgated 2025-06-11:**
  - **Five-year permit renewal.**
  - Fares must not continuously fall below a ministerial **「適正原価」** (fair cost). This duty applies both to carriers accepting work and to carriers and forwarders placing work. It will be judged over the five-year permit period using total distance and hours.
  - Duty to make efforts to keep **subcontracting to two tiers or fewer**.
  - **Ban on using illegal "white-plate" trucks** (unlicensed for-hire trucks), with penalties.
  - **"標準的運賃については廃止"**: the standard freight rates will be abolished.
  - Timing:
    - Subcontracting-tier limit and white-plate ban: within one year, effective **2026-04-01**.
    - Permit renewal and the fair-cost duty: within three years, i.e. by about mid-2028, with a two-year transition.
  - Source: [MLIT, July 2026, p.21–24](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **標準的な運賃 2024 revision (告示 2024-03-22, effective 2024-06-01):**
  - Rate table raised **about 8% on average**.
  - New loading and unloading fees, e.g. ¥2,180 per 30 min (mechanical) and ¥2,100 per 30 min (manual) for a medium truck.
  - 50% surcharge when waiting and handling together exceed 2 h.
  - Prime contractors may charge a **10% subcontracting fee**.
  - New **「個建運賃」 (per-unit fares) intended for joint and consolidated delivery**, plus an express surcharge.
  - Sources: [LNEWS 2024-03](https://www.lnews.jp/2024/03/q0322402.html); [MLIT press](https://www.mlit.go.jp/report/press/jidosha04_hh_000294.html) (search summary)
- **Policy package timeline:**
  - **June 2023:** 物流革新に向けた政策パッケージ (Policy Package for Logistics Innovation), with three pillars: efficiency, business-practice reform, and changing shipper and consumer behaviour.
  - **October 2023:** 物流革新緊急パッケージ (emergency package).
  - **February 2024:** 2030年度に向けた政府の中長期計画 (government mid-to-long-term plan to FY2030).
  - The progress report says the package has supported demonstration projects for joint delivery and **return-load matching using the 物流情報標準ガイドライン** (logistics data standard guidelines), with 2 projects adopted, plus about 140 automation projects and about 3,000 EV trucks.
  - Source: [Cabinet Secretariat 物流革新関係閣僚会議 資料 (2024)](https://www.cas.go.jp/jp/seisaku/buturyu_kakushin/dai5/siryou.pdf)
- **総合物流施策大綱 (Comprehensive Logistics Policy Outline) 2026–2030:**
  - Cabinet approval **2026-03-31**. It frames FY2026–30 as a "集中改革期間" (intensive reform period).
  - It states the roughly 14% shortfall in 2024 was largely overcome.
  - Source: [MLIT, July 2026, p.30–31](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
  - **2030 KPIs** in the expert-panel proposal: 積載効率 **44%**; 荷待ち・荷役 (waiting and handling) "年間625時間" (exact meaning not confirmed); modal-shift volume of 677.5億 tonne-km.
  - The proposal estimates total capacity effects of **+25.7 points**, of which about +7.5 comes from shorter waiting and handling and about **+6.6 from higher load efficiency**.
  - The mapping of the smaller items comes from the extracted text order, so verify it in the PDF.
  - Source: [MLIT 提言案 資料1-1](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984794.pdf)
- **Matching services and multi-tier subcontracting:**
  - MLIT's subcontracting review (June 2025) found that "現在のマッチングサービスは単発取引が主" (current matching services are mostly one-off deals).
  - Its stated policy direction is to promote "オープンかつ公正な受発注マッチングを行う仕組み" (open and fair order-matching mechanisms) that absorb demand swings.
  - Source: [MLIT, July 2026, p.20](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Subsidy:** MLIT's 「共同輸配送や帰り荷確保等のためのデータ連携促進支援事業費補助金」 (subsidy for data linkage to promote joint delivery and return-load matching).
  - It funds part of the cost of building and running open logistics data platforms based on the 物流情報標準ガイドライン. Eligible parties include shippers, carriers and **logistics matching providers**.
  - It ran in multiple rounds in 2025 (round 2: June–July, round 3: July–August, then a round 4), with projects running to 2026-02-20.
  - A figure of **¥930m in the FY2025 supplementary budget** appears in an MLIT chart, but it was not confirmed to belong to this subsidy.
  - Source: [MLIT press releases](https://www.mlit.go.jp/report/press/tokatsu01_hh_000937.html) (search summary)
- **Toyama prefectural subsidy:** Toyama subsidises logistics-productivity projects by local carriers and shippers at up to one third, capped at ¥1m. — [Toyama Pref. flyer](https://www.pref.toyama.jp/documents/44654/1204flyer.pdf) (search summary)
- **Subcontracting law:** the 中小受託取引適正化法 (取適法), which replaced the old subcontracting act, took effect 2026-01-01. It now covers shippers' consignment of carriage to carriers, and MLIT's Truck G-Men gained guidance powers. — [MLIT, July 2026, p.27–28](https://www.mlit.go.jp/jidosha/content/002013675.pdf); [JIL](https://www.jil.go.jp/event/ro_forum/20260529/houkoku/03-gov-report-sashida.html)
- **Truck/Logistics G-Men** (launched July 2023, about 360 staff): 2,587 legal actions by the end of March 2026, about 70% aimed at shippers. — [JIL 行政報告](https://www.jil.go.jp/event/ro_forum/20260529/houkoku/03-gov-report-sashida.html)

### Inferences
- **Regulatory tailwind:**
  - About 3,200 designated shippers (特定荷主) must now report against criteria that explicitly name return-load securing and combining shippers' cargo.
  - The 44% target needs about +5 points from today's 39%.
  - MLIT says it wants open, ongoing matching rather than one-off spot matching.
  - Kaeribin can pitch itself as compliance infrastructure for shippers (evidence of 積載効率 gains for CLO reports) as well as extra revenue for carriers.
- **Pricing risk to flag:**
  - Kaeribin's model prices against the **標準的運賃**: shipper price at 80% of the standard rate per pallet, carrier payout at 60%.
  - Those rates are being **abolished** in favour of a binding **適正原価** floor, likely by about 2028.
  - The floor is to be judged over five years of total distance and hours, which may accommodate low marginal backhaul prices. That is not confirmed.
  - The pitch should say pricing will be re-based on 適正原価 when it is published, and that the 2024 **個建運賃** (per-unit fare) shows a per-unit model is officially recognised.
- **Legal-structure risk:**
  - If Kaeribin contracts with shippers and hands loads to carriers, it probably needs **貨物利用運送事業** (freight forwarding) registration.
  - It would then be subject to written-contract duties, the actual-carrier register and the two-tier subcontracting limit.
  - Positioning as a direct, one-tier link between shipper and actual carrier fits the policy direction.

### Gaps
- The exact effective date of the 適正原価 duty and the publication date of the fair-cost schedule were not found. The best available is "within 3 years of 2025-06-11, with a 2-year transition".
- The FY2026 budget and supplementary amounts for joint-delivery, matching and relay-transport subsidies were not confirmed.
- The original June 2023 package's numeric targets (contributions by measure) were not retrieved. Only the 2028 basic-policy targets and the 2030 outline KPIs were.

---

## Q5. Hokuriku data: Ishikawa, Toyama, Niigata

### Takeaway
The three corridor prefectures (Ishikawa, Toyama, Niigata) have **2,137 trucking operators and about 40,000 for-hire vehicles** (end of March 2025), about **2.7% of national trucks**. Both numbers are falling year on year. No official prefecture-level shortfall projections, inter-prefectural freight flows or farm-shipping cost data for Hokuriku were found in this pass.

### Cited Findings
- **Carriers and vehicles, 北陸信越運輸局 (as of 2025-03-31):**

  | Prefecture | Operators | Vehicles |
  |---|---|---|
  | Niigata | 774 | 18,431 |
  | Toyama | 620 | 10,723 |
  | Ishikawa | 743 | 10,809 |
  | Nagano (for reference) | 729 | 15,168 |
  | Four-prefecture total | 2,866 | 55,131 |

  - Light-vehicle (軽) carriers are excluded and counted separately.
  - Source: [北陸信越運輸局「貨物自動車運送事業者数及び車両数」R7.3.31](https://wwwtb.mlit.go.jp/hokushin/content/000373531.pdf)
  - The previous year (2024-03-31) the four-prefecture total was 2,891 operators and 55,807 vehicles. — same series (search summary)
- **Hokuriku in national policy:**
  - Expanded double-trailer (ダブル連結) truck routes include the **北陸道 (Hokuriku Expressway)** and 上信越道 as disaster detour routes. — [北陸信越運輸局 資料, 2025-03-03](https://www.pa.hrr.mlit.go.jp/file/2e7102de.pdf)
  - The regional bureau briefs the 北陸地域国際物流戦略チーム (Hokuriku international logistics strategy team) on the 2030 outline. — [北陸信越運輸局 資料, 2026-03-02](https://www.pa.hrr.mlit.go.jp/file/5651f6b9.pdf)
- **Agricultural freight is the most exposed segment nationally:** NX総研 projected the agricultural and fishery shipper-group shortfall at 32.5%, the highest of any shipper type. Rural regions are projected to be hit hardest (e.g. Akita about 46%, Kochi about 42% in 2030). — [MAFF/JTA 2025-11-12](https://www.maff.go.jp/j/shokusan/ryutu/attach/pdf/buturyu-654.pdf); [ベストカー](https://bestcarweb.jp/?p=554443)
- **Fresh-produce logistics** (MAFF/MLIT material, search summary): produce is typically arranged by each JA with local carriers and often floor-loaded (ベタ積み, no pallets). Distant producing areas suffer most from driving-distance limits. — [MLIT freight doc](https://www.mlit.go.jp/seisakutokatsu/freight/content/001572651.pdf) (search summary)
- **Rice by rail (uncertain):** JA全農 and 全農物流 reportedly started dedicated rice freight trains with JR貨物, including loading at 金沢貨物ターミナル, to keep rice moving after April 2024. — search summary only; not verified.

### Inferences
- **Corridor fleet share:** the corridor's roughly 39,963 for-hire vehicles are 2.72% of the national 1,468,675. That ratio is used for the regional slice in Q6.
  - The count includes only carriers headquartered in the three prefectures. Out-of-region trucks running through Hokuriku (e.g. Kanto–Kansai via the 北陸道 or Joetsu routes) would add to it.
- **Supply is shrinking:** the operator count fell about 1% in a year in the Hokuriku-Shinetsu region, in line with the national consolidation of small carriers.

### Gaps
- **Inter-prefectural freight flows** (Ishikawa ↔ Toyama ↔ Niigata), e.g. from the 全国貨物純流動調査 (物流センサス, the national freight flow census), were not retrieved.
- **Toyama and Niigata produce volumes and freight-cost burden on small growers** (e.g. JA freight-rate increases since 2024): no reliable source found.
- **Hokuriku Shinkansen (Tsuruga extension, March 2024) or expressway traffic data** relevant to freight: not researched in this pass.
- **Prefecture-level 2030 shortfall** for Toyama, Ishikawa and Niigata: not found. NX総研 publishes prefectural figures, but these three were not located.

---

## Q6. Rough addressable-market sizing for return-trip space (OWN ESTIMATE, not official)

### Takeaway
On transparent and deliberately rough assumptions:
- **Theoretical value of empty return-leg space nationally:** about **¥2–5 trillion a year** (central about ¥3–4 trillion, or about 15–20% of trucking revenue).
- **Realistically matchable slice:** about **¥0.1–0.4 trillion**.
- **Hokuriku corridor theoretical pool:** about **¥55–145bn a year** (central about ¥110bn). Matching 10% of it would mean about ¥11bn in bookings and about ¥2.3bn of Kaeribin margin.

### Cited Findings (inputs)
- **National inputs:** ¥20.04 tn revenue (FY2023); 一般貨物 ¥14.46 tn; 1,468,675 for-hire vehicles (FY2024). — [MLIT, July 2026](https://www.mlit.go.jp/jidosha/content/002013675.pdf)
- **Corridor inputs:** 39,963 vehicles in Niigata, Toyama and Ishikawa (2025-03-31). — [北陸信越運輸局](https://wwwtb.mlit.go.jp/hokushin/content/000373531.pdf)
- **Official load efficiency:** 39–41%. — [日本食糧新聞](https://news.nissyoku.co.jp/?p=1323534); [RKU](https://www.mlit.go.jp/seisakutokatsu/freight/content/001984795.pdf)
- **Kaeribin case inputs** (case company and team assumptions, not official):
  - Return legs 27% loaded (Case Exh. 5); 16 pallets per truck.
  - Standard trip rate ¥62,000, giving ¥3,875 per pallet (Case Exh. 7).
  - Shipper price at 80%, ¥3,100 per pallet; carrier payout at 60%, ¥2,325; margin after the 3.4% payment fee about ¥670 per pallet.
  - Source: project CLAUDE.md, §5.

### Inferences (the estimate; every number below is an assumption or derived)

**A. Bottom-up, national (theoretical pool)**

| Step | Low | Central | High | Note |
|---|---|---|---|---|
| For-hire vehicles | 1,468,675 | 1,468,675 | 1,468,675 | MLIT FY2024 |
| Share running inter-city out-and-back runs with a return leg | 20% | 30% | 40% | **Assumption** (excludes urban delivery and LTL pickup/delivery) |
| Return legs per truck per year | 250 | 250 | 250 | **Assumption** (1 round trip per working day) |
| Pallet capacity | 12 | 16 | 16 | **Assumption** (12 = blend of medium and large) |
| Free share on return | 73% | 73% | 73% | 1 − 27% (case figure) |
| Value per pallet slot | ¥3,100 | ¥3,100 | ¥3,100 | Kaeribin shipper price |
| **Theoretical return-space value** | **≈¥2.0 tn** | **≈¥4.0 tn** | **≈¥5.3 tn** | per year |

- **Cross-check (top-down):**
  - Take 一般貨物 revenue of ¥14.46 tn.
  - Assume 30–50% of it is charter trips where the outbound fare effectively pays for the round trip.
  - Value the return leg's free 73% at 80% of the same rate.
  - Result: **≈ ¥2.5–4.2 tn**. The two methods agree on order of magnitude, roughly ¥3–4 tn central.
- **Sanity check:** revenue per vehicle-day of about ¥54,600 is close to the ¥62,000 standard trip rate. So "1 paid trip per day plus a mostly empty return" is a reasonable stylised fleet.

**B. Serviceable / obtainable**
- **Not all free space is sellable.** Direction, time windows, chilled requirements, the driver-hours cap, access to pickups, and pallet or packaging fit all rule some out.
- **Assume 5–10% is matchable** to small shippers' loads: **≈ ¥0.1–0.4 tn per year** in gross bookings nationally (low × 5% to central × 10%).
- **Kaeribin take:** about ¥670 of each ¥3,100 per pallet, or 21.6%. That gives **≈ ¥20–90bn a year** of net revenue potential nationally at that penetration.

**C. Hokuriku corridor slice (Niigata + Toyama + Ishikawa)**
- **Vehicles:** 39,963 (2.72% of national).
- **Theoretical return-space value:** about **¥54bn (low) / ¥109bn (central) / ¥145bn (high)** per year, using the same assumptions as A.
- **At 10% matched:** about **¥11bn in bookings and about ¥2.3bn of Kaeribin margin** (central case).
- **Subscription upside:** if 10% of corridor vehicles (about 4,000) pay ¥4,500 per vehicle-month (case assumption), that adds about **¥0.22bn a year**.
- **Not included:** out-of-region trucks passing through the corridor (upside), and the fact that many corridor-based trucks' return legs run outside the corridor (downside).

**Caveats for the pitch**
- **Biggest swing factors** (each moves the result about ±30%): share of fleet on out-and-back runs, pallet capacity, and the case's 27% return-load figure. None of these has an official national benchmark.
- **The pool is a revenue opportunity for carriers, not new demand.** It competes with existing ways of filling space: mixed loads arranged by forwarders, spot matching platforms, and relay transport.
- **Price basis will change:** pricing off the 標準的運賃 (standard freight rates) should be revisited once the 適正原価 (fair-cost floor) is published, likely by about 2028.

### Gaps
- No official share of trucks on out-and-back inter-city work, no national figure for loading or empty kilometres on return legs, and no trucks-by-pallet-capacity distribution were found. These are the key unknowns behind the estimate.
- No third-party market-size estimates were found for Japanese 求貨求車 (freight-to-truck) or backhaul matching, for example from Yano Research. This pass did not cover them; a sibling research file on incumbents may have them.
