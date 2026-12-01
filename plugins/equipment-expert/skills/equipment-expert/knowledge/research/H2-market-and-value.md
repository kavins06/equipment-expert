# H2: The market and value of new and used power-generation equipment

Research sheet for The Power Equipment Trader's Course. Compiled 29 Nov 2026 from public web sources. Local copies of most sources are in `video/sources/web3/` (raw HTML/PDF), with text extracts in `video/sources/web3/txt/`.

**How to use this sheet**
- **All prices are indicative.** They come from published estimates, broker comments and filings, not from quotes. Every figure has its source and date. On screen, show prices as "indicative, [source], [date]".
- **Flags used below:**
  - **[MARKETING]** means a vendor or broker is talking about its own product or market.
  - **[HEARSAY]** means an unverified remark from an interview.
  - **[DERIVED]** means arithmetic done for this sheet, not a figure the source printed.
  - **[PRE-2020]** means the source is older than 2020.
  - **[CONFLICT]** means sources disagree.
- **Scope varies.** "$/kW" can mean a bare turbine, a packaged genset, or a whole installed plant. Always say which one.
- **Not fully verified.** Some figures were seen only in search-engine summaries of pages that blocked download. They are marked "(via search summary; page not downloaded)". Treat them as lower confidence.

---

## 1. Why prices moved: the 2024–2026 demand shock

**What happened.** Until about 2022 the gas turbine market was oversupplied. OEMs cut production during the pandemic. Then demand from AI data centers, coal retirements, general load growth and grid-reliability programmes arrived together. The result is the tightest market in decades: long queues, reservation fees and rising prices for new, used and refurbished units alike.

### Supply and demand figures
- **Orders vs. factory capacity.** Wood Mackenzie put global gas turbine orders at **110 GW at end-2025**, against global manufacturing capacity of **60–70 GW a year**. It expects orders to peak in 2026.
  - Source: Wood Mackenzie press release, "Gas turbine prices soar 195% as market faces supply-demand crisis", https://www.woodmac.com/press-releases/gas-turbine-prices-soar-195-as-market-faces-supply-demand-crisis/, 1 Apr 2026.
- **Capacity forecast for 2028.** Jefferies estimates about **87 GW** of global turbine manufacturing capacity in 2028, against expected demand of **129 GW**. It also estimates nearly **17 GW** of US data-center turbine demand in 2026, potentially more than tripling by 2028. These are forecasts.
  - Source: Magica News (summarising Reuters, 9 Nov 2026), "AI developers seek used turbines amid six-year waits", https://magica.com/news/ai-power-developers-used-gas-turbines-six-year-wait, 9 Nov 2026.
- **Factory utilisation.** Wood Mackenzie calculated about **90% utilisation** of gas turbine manufacturing capacity in 2025.
  - Source: American Public Power Association, "With Gas-Fired Generation Surging, Gas Turbine Backlogs Come to the Forefront", https://www.publicpower.org/periodical/article/with-gas-fired-generation-surging-gas-turbine-backlogs-come-forefront, 16 Jul 2025.
- **Behind-the-meter build-out.** Enverus expects **29.6 GW** of behind-the-meter (BTM) gas generation to be added in the US through 2030. Data centers account for roughly **88%** of that demand.
  - Source: Pipeline & Gas Journal (Reuters Events), "Dash for small gas turbines set to impact data center costs", https://pgjonline.com/news/2026/september/dash-for-small-gas-turbines-set-to-impact-data-center-costs, Sep 2026.
- **AI share of orders.** Siemens Energy said in 2025 that more than **60% of its US gas turbine orders** were linked to AI data centers.
  - Source: Tom's Hardware, "Jet engine shortages threaten AI data center expansion as wait times stretch into 2030", https://www.tomshardware.com/tech-industry/turbine-shortage-threatens-ai-datacenters-as-wait-times-stretch-into-2030, 27 Oct 2025.
- **Data centers in Siemens Energy's backlog.** Data center customers make up about **€15 bn** of the group's backlog. The CFO said this is "less than 10% of the total".
  - Source: Utility Dive, "Elevated demand for gas turbines could persist through 2035: Siemens Energy", https://www.utilitydive.com/news/elevated-demand-for-gas-turbines-could-persist-through-2035-siemens-energy/874839/, 17 Nov 2026.
  - **Teaching point:** data centers are the headline, but they are not the only buyer. Grid reliability, coal replacement and industry matter too.

### Why data centers pay up
- **Revenue per MW.** Data center developers earn very high revenue per MW of powered capacity. Modo Energy cites public contract disclosures of **$9.7M/MW-year** (IREN–Microsoft) up to **$20–25M/MW-year** (Nebius deals).
- **Cost of on-site power.** At an illustrative all-in recip-engine power cost of **$125/MWh**, on-site power costs about 5–13% of compute revenue. The premium over grid power is only about **2–6%** of revenue.
- **Conclusion.** That is why buyers accept expensive bridge power and premium prices for equipment that is available now.
  - Source: Modo Energy, "The $10-billion case for on-site gas at data centers", https://modoenergy.com/research/en/us-data-center-onsite-gas-speed-to-power, 10 Sep 2026.
- **Grid delays.** Omdia expects more than **35 GW** of data center power to be self-generated by 2030. Utilities "can't deliver the power they need for several years".
  - Source: TechRepublic, "Power Is the New Gold Rush for AI Data Centers", https://www.techrepublic.com/article/news-power-new-gold-rush-ai-data-centers/, 17 Dec 2025.

### Demand may not hold
**[CONFLICT/RISK]** Utility Dive reported that GE Vernova's Q3 2026 gas gigawatts grew by only 6 GW, a slower pace than earlier in 2026. Siemens Energy's Q4 FY2026 gas orders "moderated somewhat", which its CFO put down to project phasing. SoftBank's cancellations (section 9) show that some reserved capacity was over-ordered. Traders should not assume prices only go up.
- Sources: Utility Dive (GE Vernova Q3 2026 coverage, via search summary; page not downloaded), Oct 2026; Utility Dive Siemens Energy article above, 17 Nov 2026.

---

## 2. OEM lead times and backlogs, 2024–2026

**Comparing the OEMs.** The three big OEMs define "backlog" differently:
- GE Vernova reports gigawatts of firm orders plus slot reservation agreements.
- Siemens Energy reports euros, and gigawatt "commitments".
- MHI reports large-frame units only.

Do not add the figures together or compare them directly.

**What a slot reservation is.** A slot reservation agreement (SRA) is a paid place in the factory queue. It is not yet a firm order. Two Kentucky utilities (LG&E/KU) told regulators they paid GE Vernova a **$25 million reservation fee** to hold a turbine for a 2030 commercial operation date.
- Source: GridLab / Energy Futures Group / Halcyon, "Gas Turbine Costs Report", https://gridlab.org/wp-content/uploads/2025/09/GridLab_Gas-Turbine-Costs-Report-1.pdf, Sep 2025. It cites direct testimony in Kentucky PSC Case No. 2025-00045.

### GE Vernova
- **April 2025 (Q1 2025 call).** Gas turbine backlog was **29 GW**, plus **21 GW** of slot reservations: **50 GW** in total. CEO Scott Strazik said: "'26 and '27 are largely sold out, we are approaching filling out '28". He targeted **20 GW a year** of deliveries from the second half of 2026.
  - Source: APPA article above, 16 Jul 2025, quoting the 23 Apr 2025 earnings call.
- **2025 progression.** Gigawatts under contract (backlog plus reservations) were **46 GW at the start of 2025 and 83 GW at year-end** (via search summary of trade press; not independently verified).
- **Q2 2026.** Backlog plus slot reservations reached **116 GW**. GE Vernova was "now selling **2031** delivery slots".
  - Source: OilPrice.com, "The Gas Turbine Shortage Just Became AI's Biggest Constraint", https://oilprice.com/Energy/Energy-General/The-Gas-Turbine-Shortage-Just-Became-AIs-Biggest-Constraint.html, 22 Aug 2026.
  - Search summaries give the Q2 split as about 53 GW firm and 63 GW reservations.
- **Q3 2026 (reported 28 Oct 2026).**
  - Gas Power equipment backlog plus slot reservations "grew from **116 to 122 GW**". The company expects at least **130 GW** by year-end 2026.
  - In the quarter it signed **11 GW** of new gas equipment contracts (**8 GW** of slot reservations and **3 GW** of orders). It converted **13 GW** of reservations into orders and shipped **5 GW**.
  - Source: GE Vernova Q3 2026 press release (SEC Form 8-K Ex. 99), https://www.sec.gov/Archives/edgar/data/0001996810/000199681026000162/gevpressrelease3q26.htm, 28 Oct 2026.
  - Trade press gives the split as about **64 GW firm and 58 GW reservations** (via search summary; Turbomachinery Magazine, 29 Oct 2026).
- **Factory expansion.** GE Vernova is investing more than **$160 million** to raise large-frame output from about **50 to 70–80 units a year** by late 2026. Wood Mackenzie described the Greenville, SC, expansion as due by 2028.
  - Sources: Magica/Reuters, 9 Nov 2026; PGJ, Sep 2026.

### Siemens Energy (fiscal year ends 30 Sep)
- **FY2026 headline figures.**
  - Group backlog reached a record **€164 bn**. Orders were **€68.1 bn**. Gas Services orders rose about **46%**, to **€32.8 bn**.
  - The Gas Services backlog rose 35% to **€74 bn**.
  - The company booked a record **42 GW** of gas turbine unit orders. Year-end commitments were **104 GW**, including **39 GW** of slot reservations expected to convert to firm orders in FY2027.
  - Sources: Turbomachinery Magazine, "Siemens Energy Closes Record Fiscal 2026 With €164 Billion Backlog…", https://www.turbomachinerymag.com/view/siemens-energy-fy2026-record-backlog-164-billion-gas-services-orders, 13 Nov 2026; Siemens Energy earnings release Q4 FY2026, https://www.siemens-energy.com/us/en/home/press-releases/earnings-release-q4-fy-2026--siemens-energy-reports-a-record-yea.html, 11 Nov 2026.
- **Earlier figure.** At fiscal Q3 2026 the gas turbine backlog was about **69–70 GW**.
  - **[CONFLICT]** Sources differ on whether that figure included reservations. One search summary gave 95 GW, made up of 69 GW firm and 26 GW reservations.
- **Outlook and capacity.**
  - The CEO expects gas turbine orders to continue at roughly the current pace through 2030, "possibly through 2035".
  - Medium gas turbine capacity is reported to have risen from about 50 to about 80 units a year.
  - Siemens Energy plans about **€4 bn** of manufacturing investment by 2030. A Charlotte, NC, factory restart is reported for 2028.
  - Gas turbine service revenue is expected to more than double by 2035.
  - New 20-year service contracts carry margins about **5 percentage points higher** than before.
  - Sources: Utility Dive, 17 Nov 2026; PGJ, Sep 2026; Turbomachinery, 13 Nov 2026.

### Mitsubishi Heavy Industries (MHI / Mitsubishi Power)
- **Backlog and orders.** MHI sold **35 large-frame gas turbines (16 GW)** in FY2025. Its large-frame backlog was **35 GW**, up from 23 GW a year earlier.
- **Lead times.** Orders booked in the quarter to June 2026 were scheduled for delivery **2028–2030**. MHI still plans to double production capacity relative to 2024, but will not immediately double order intake.
  - Source: Utility Dive, Mitsubishi gas turbine backlog/earnings article, https://www.utilitydive.com/news/mitsubishi-gas-turbine-backlog-earnings/827761/, 13 Aug 2026.
- **Later statement.** "We're talking about delivery at around **2031**." Slots for 2028 and 2029 are "almost full". This was said by Mitsubishi Power Asia Pacific CEO Akihiro Ondo.
  - Source: Energy Connects (Bloomberg), "High Demand for Gas Turbines Is Pushing Out Deliveries to 2031, Mitsubishi Power Says", https://www.energyconnects.com/news/renewables/2026/october/high-demand-for-gas-turbines-is-pushing-out-deliveries-to-2031-mitsubishi-power-says/, 28 Oct 2026.

### Lead times by equipment class (indicative, US)

| Class | Lead time | Source, date |
|---|---|---|
| New heavy-duty / large combined cycle | Average about **6 years** to arrive in the US; delivery talks focus on **2030–31** | Wood Mackenzie via Magica/Reuters, 9 Nov 2026; Woodmac PR, 1 Apr 2026 |
| Large CCGT plants | Up to 6 years | Enverus via PGJ, Sep 2026 |
| Small/medium frame turbines | About **2 years** | Enverus via PGJ, Sep 2026 |
| Aeroderivatives | About **40 months** | Enverus via PGJ, Sep 2026 |
| LM6000 (and Siemens SGT-A35) | "Anywhere from three to five years" | IEEE Spectrum, "Data Centers Look to Old Airplane Engines for Power", https://spectrum.ieee.org/ai-data-centers, 20 Oct 2025 |
| Mobile turbines (TM2500 class) | "A two or three year wait right now" **[MARKETING, rental-company CEO]** | Construction Briefing, "APR looks to cash in on data centre power gold rush", https://www.constructionbriefing.com/apr-looks-to-cash-in-on-data-centre-power-gold-rush/8051948.article, 26 Mar 2025 |
| GE Vernova industrial units | "2028 or later" | Tom's Hardware, 27 Oct 2025 |
| Converted ex-airliner PE6000 (ProEnergy) | "Can be delivered in 2027" **[MARKETING]** | IEEE Spectrum, 20 Oct 2025 |
| Reciprocating gas engines | Typically "a year or two", some faster; Wärtsilä cites about 8–10 months factory delivery **[MARKETING]** | TechRepublic, 17 Dec 2025; Wärtsilä marketing (via search summary) |
| New combined-cycle plant, project lead time | 5 years in 2025, up from 3.5 years in 2023 | BloombergNEF (via search summary; not downloaded) |
| New combined-cycle plants, build time | 23% longer on average | BNEF via Baxtel, 29 Apr 2026 |

**Bottlenecks.** Wood Mackenzie names the main limits on throughput:
- shortages of specialised labour;
- trade-related costs;
- hot-section parts, especially **single-crystal blades**, which only a handful of suppliers make at scale.

Source: Magica/Reuters, 9 Nov 2026.

---

## 3. New-equipment price benchmarks

**Why ranges vary so much.** Different sources price different things:
- **Equipment only:** the turbine package, sometimes with generator and emissions kit.
- **EPC/overnight:** the whole plant, excluding finance.
- **All-in:** includes fuel and pipelines.

### Turbine equipment price ($/kW)
- **Wood Mackenzie forecast.** Gas turbine prices are "anticipated to reach **US$600/kW by end-2027**", a **195% rise since 2019**. Turbines are an estimated **20–30%** of combined-cycle project cost, and a higher share for simple cycle.
  - Source: Woodmac press release, 1 Apr 2026.
  - **[DERIVED]** That implies about $200/kW in 2019. The release does not state the 2019 figure.
  - Woodmac does not say which turbine classes the $600/kW average covers. Treat it as a market-wide average, probably weighted to large frames.
- **CEO remark.** NextEra CEO John Ketchum said the price of a gas turbine "has gone up **threefold** just in the last 24 months".
  - Source: APPA article, 16 Jul 2025, quoting a Jun 2025 Politico event.
  - This is a CEO remark, not a price index.

### EIA / Sargent & Lundy reference costs (pre-surge baseline)
These are 2023 dollars, and they predate most of the price surge.
- **Aeroderivative simple-cycle plant.** 4 × 54 MW aeroderivatives (211 MW net, DLE plus SCR and CO catalyst):
  - total capital cost **$1,606/kW**, or $339 million;
  - "major owner-furnished equipment" (the CTs, SCRs and CO catalysts) **$155.9 million**;
  - **[DERIVED]** about **$39 million per 54 MW aero unit**, or about **$740/kW**, for turbine plus its share of emissions catalysts.
- **H-class simple-cycle plant.** 419 MW net:
  - total **$836/kW**;
  - owner-furnished CT/SCR/CO equipment **$132.8 million**;
  - **[DERIVED]** about **$317/kW** for equipment.
- **Combined cycle.**
  - 2×2×1 H-class (1,227 MW): **$868/kW**.
  - 1×1×1 H-class (627 MW): **$921/kW**.
- **Project timeline.** Typical lead time to commercial operation (COD) for the aero case is **40 months**: 18 months of development/permitting plus 22 months of construction.
- **Source:** U.S. EIA / Sargent & Lundy, "Capital Cost and Performance Characteristics for Utility-Scale Electric Power Generating Technologies" (for AEO2025), https://www.eia.gov/analysis/studies/powerplants/capitalcost/pdf/capital_cost_AEO2025.pdf, Jan 2024 (S&L report dated 6 Dec 2023).
- **Teaching point:** aeroderivatives cost about twice as much per kW as large frames. They buy speed, flexibility and modularity.
- **[CONFLICT]** These EIA numbers are now well below market (see next subsection). GridLab criticises planners for still using them.

### Recent plant-level costs ($/kW installed)
- **Combined cycle, recent projects.** Projects due in 2026–2027 reported **$1,116–$1,427/kW**. Recent combined-cycle projects for 2030–31 "routinely" report **$2,000/kW or more**.
  - Source: GridLab report, Sep 2025; Latitude Media, "Gas turbine prices are up — and aren't going down anytime soon", https://www.latitudemedia.com/news/gas-turbine-prices-are-up-and-arent-going-down-anytime-soon/, 17 Sep 2025.
- **Simple cycle, utility filings.** GridLab's limited table spans **$728/kW** (A.B. Brown, IN, 460 MW, 2025, actual) to **$1,969/kW** (Aberdeen CT, SD, 2026). Examples:
  - Castle Bluff, MO: 800 MW, **$1,125/kW** (estimate, 2027);
  - Chesterfield, VA: 944 MW, **$1,557/kW** (estimate, 2029);
  - Lone Star, TX: 453 MW, **$1,699/kW** (estimate, 2028).
  - Source: GridLab report, Table 1, Sep 2025.
- **BloombergNEF average.** US combined-cycle costs rose from under **$1,500/kW in 2023** to **$2,157/kW in 2025**, a **66%** increase.
  - Source: Baxtel, "New Gas Plant Construction Costs Jump 66% Amid Data Center Demand", https://baxtel.com/news/new-gas-plant-construction-costs-jump-66-amid-data-center-demand, 29 Apr 2026.
- **Other estimates (via search summaries; not downloaded):**
  - S&P Global modelled a hypothetical 627 MW West Texas combined-cycle plant at **$2,293/kW** (2026).
  - An industry source told S&P (May 2025) that a new GE H-class combined-cycle plant costs about **$2,400/kW**.
- **Example project.** Duke Energy Indiana estimated its 1.5 GW Cayuga CCGT at **$3.3 billion**, $900 million more than its 2024 generic assumption.
  - Source: PGJ, Sep 2026.
  - **[DERIVED]** That is about $2,200/kW.
- **Small vs. large turbines.** Capital cost per unit of electricity can be up to **50% higher** for smaller turbines (EPRI's Bobby Noble).
  - Source: PGJ, Sep 2026.

### Reciprocating gas engines (Wärtsilä 34SG, Jenbacher, mtu and others)
- **[CONFLICT]** No authoritative 2025–26 $/kW benchmark was found. Rough indications, all secondary or vendor-sourced:
  - Thunder Said Energy uses **$1,500/kW** as a rule of thumb for a 5 MW recip.
  - USP&E gives **$900–1,500/kW installed**, with an 8–14 month lead time **[MARKETING]**.
  - A Power Engineering EPC sample averaged about **$1,100/kW**.
  - USP&E warns that installed cost runs **40–80% above** engine price **[MARKETING]**.
  - All via search summary; pages not verified. Use only as "roughly $1,000–1,500/kW installed, varies widely".
- **Market activity.**
  - Wärtsilä booked close to **800 MW** of data-center-related orders in 2025, plus a **429 MW** order from a US utility in early 2026. Source: Wärtsilä investor blog, "Highlights from the Data Centre theme call", https://www.wartsila.com/investors/blog/post/highlights-from-the-data-centre-theme-call, 18 Feb 2026.
  - Reuters reported in November 2026 that Wärtsilä had booked about **3 GW** of US data-center orders since spring 2025. Source: Magica/Reuters, 9 Nov 2026.
  - Wärtsilä is investing **€140 million** to raise Vaasa engine capacity by **35%**, with the new capacity commissioned in Q1 2028. Source: POWER, "Engine Power Plants Surge as Data Centers Drive Unprecedented Demand", https://www.powermag.com/engine-power-plants-surge-as-data-centers-drive-unprecedented-demand/, 2 Mar 2026.
  - Rolls-Royce said power-generation sales to data centers grew almost **50% in 2024**. Source: TechRepublic, 17 Dec 2025.

---

## 4. Used and refurbished equipment: published price indications

**Read this first.** There is no public price index for used turbines. Most sales are private and brokered. Figures below are scattered data points. **[CONFLICT]** They disagree by a factor of three or more.

### Per-MW indications (Reuters, November 2026)

| Category | Indicative price | Who said it | Notes |
|---|---|---|---|
| Well-maintained used units | **$1.5–1.7 million/MW** | Origin Partners (buys equipment for data-center developers) **[MARKETING/broker]** | Scope (bare unit vs. package) not stated |
| Refurbished units | About **$1.3 million/MW** | Origin Partners **[broker]** | — |
| New turbines | **$2–2.5 million/MW** | Aurora Energy Research | — |
| Two 14.5 MW Solar Turbines units (used) | **$12.5 million total**, about **$430,000/MW** | ReflowX marketplace **[broker]** | New equivalents "about $35 million" and five years' wait |

Source for all four rows: Magica/Reuters, 9 Nov 2026.
- The source says these are "equipment-market indications from different sources, not matched bids for identical machines". Prices "can vary much more widely for smaller units".
- The Tennessee Valley Authority said prices for **new, used and refurbished** equipment had risen significantly over the previous two years. The National Rural Electric Cooperative Association (NRECA) said some members are turning to refurbished turbines.

### Aeroderivative resale
"On a dollar per megawatt basis today for aeroderivatives, I have been hearing you can sell them for between **$1 million and $1.5 million per megawatt**."
- **[HEARSAY]** This is an interviewer's remark in an expert interview transcript.
- Source: In Practise, "FTAI Aviation: Aeroderivative Gas Turbine Competition" (interview conducted 13 Jan 2026), https://inpractise.com/articles/ftai-aviation-aeroderivative-gas-turbines, 26 Jan 2026.

### A public transaction: Puerto Rico's TM2500 fleet
- **The deal.** PREPA (Puerto Rico's utility) bought **14 TM2500 turbine-generator units** (10 at San Juan, 4 at Palo Seco), "each rated at approximately 25 MW". The aggregate purchase price was **$306,598,756.47**, with FEMA funding up to 90%.
- **History.** The units had been installed by FEMA and the US Army Corps of Engineers under an emergency mission. They were owned by NFE Power PR (New Fortress Energy). The deal closed **15 March 2024**.
- **Operating cost.** O&M is budgeted at about **$17 million a year** for the 14 units.
- **[DERIVED]** About **$21.9 million per unit**, or about **$880/kW** at the stated 25 MW rating.
  - The purchase also included "related equipment" (balance of plant), so this is not a bare-unit price.
  - The units were nearly new, emergency-deployed, and on site and connected. That is a different case from a crated used unit.
- Sources: Puerto Rico Energy Bureau, Resolution and Order, Case MI2024-0005, https://energia.pr.gov/wp-content/uploads/sites/7/2026/08/20280831-MI20240005-Resolution-and-Order.pdf, Aug 2026 (the file name shows "2028", an apparent typo); Cleary Gottlieb, "Puerto Rico's P3 Authority in Landmark Acquisition of Power Generation Assets", https://www.clearygottlieb.com/news-and-insights/news-listing/puerto-ricos-p3-authority-in-landmark-acquisition-of-power-generation-assets, 19 Mar 2024.

### A fleet deal: mobile rental units
- **The deal.** A fleet of **20 GE TM2500s and 10 Pratt & Whitney FT8 MobilePacs** (about **850 MW**) from APR Energy changed hands in a deal completed **31 Dec 2024**. Duos/New APR deployed it at data centers.
- The price is not stated in the source.
- **[CONFLICT]** The article's account of buyer and seller is muddled: it mentions both Atlas Corp and Fortress Investment Group.
- Source: Construction Briefing, 26 Mar 2025.

### How to reconcile the conflicting numbers
**[CONFLICT, analysis for this sheet]** Origin Partners' used figure of $1.5–1.7M/MW is above:
- EIA's whole installed aeroderivative plant cost of $1,606/kW (2023$);
- Woodmac's forecast average new-turbine price of about $600/kW.

Likely explanations:
1. **Scope.** Broker per-MW figures may cover a complete packaged genset with generator and controls, not just the gas turbine.
2. **Scarcity premium.** A unit that can ship this year saves 3–6 years of waiting for a data center earning $10–25M/MW-year (Modo, Sep 2026).
3. **Size.** Small units vary widely, as the ReflowX sale at $430k/MW shows.

**Rule for the course:** quote used prices only as a wide, dated, sourced range. Always say what scope the figure covers.

### Older listings
Broker listings show the kinds of data that drive value, such as hours, starts, overhaul year and hours to next major. They rarely show prices. Examples:
- A GE PG6581B with about 170,000 hours and 298 starts, major overhaul in 2021 (Exapro listing).
- An LM6000 listing showing "hours remaining until next major overhaul" (Machineseeker).
- All via search summary; seller-reported. Treat listings as **[MARKETING]**.

---

## 5. What makes a used unit worth more or less

These are the value drivers. Where public sources give specifics they are cited. The rest is standard industry practice: teach it as practice, without invented numbers.

### 1. Hours, starts and position in the maintenance cycle
Price depends most on how much life remains before the next big shop visit.
- **Intervals.** For LM engines, GE Vernova described standard intervals of about **25,000 hours** for a hot section and **48,000 hours** for an overhaul, **halved when running on diesel**.
  - Users at the 2025 Western Turbine Users (WTUI) meeting complained that 25,000 hours was treated as a planning certainty when parts sometimes fell short. They argued for condition-based intervals.
  - Source: Combined Cycle Journal, "2025 WTUI Recap: LM Engine Breakout Sessions", https://www.ccj-online.com/2025-wtui-recap-lm-engine-breakout-sessions/, 2025.
- **[CONFLICT]** VBR Turbine Partners says the OEM recommends an LM6000 hot section exchange every **25,000–30,000 hours** and a major overhaul every **50,000–60,000 hours**. It recommends a borescope every 4,000–8,000 hours **[MARKETING]**.
  - Source: VBR, LM6000 page, https://vbr-turbinepartners.com/lm6000/, undated (accessed Nov 2026).
  - See also E_om_outages.md for cycle-related findings, e.g. the 1,500-start blade limits.
- **Teaching point.** A unit just out of a major overhaul is worth far more than an identical one due for overhaul. The buyer otherwise inherits a multi-million-euro bill (section 7).
- **Too-good numbers.** Very low hours on an old unit, or high starts relative to hours, call for questions.
  - A USP&E buyer guide flags missing logbooks, hour counts that don't add up, and high start counts relative to run hours as reasons to stop **[MARKETING]**.
  - Source: USP&E, "How to Buy a Used Gas Turbine", https://uspeglobal.com/articles/how-to-buy-a-used-gas-turbine/ (via search summary; page blocked), 2025–26.
- **Package hours vs. engine hours.** These can differ sharply. One CAT Taurus 65 listing shows 80,200 package hours but 2,700 engine hours, because aero and industrial engines get swapped. Always ask which hours belong to which serial number.
  - Source: Exapro listing (via search summary).

### 2. Overhaul status and who did it
- OEM depot overhaul, independent shop overhaul, or "as removed" are very different propositions.
- An overhaul record should show:
  - total fired hours;
  - hours since refurbishment;
  - firing temperature and operating mode for each hot-section part.
  - Source: Power Engineering, "Gas Turbine Component Repair: Know Thy Vendor" (via search summary; page blocked), date not confirmed.
- **Low value.** One Spanish SGT-500 assessment said a unit needing a complete overhaul has "very limited residual value". It said the unit could not even be treated as a source of spare parts.
  - Source: SGT-500 report on cloudfront (via search summary), date not confirmed.

### 3. Completeness
A full package is worth much more than a bare engine. A full package includes:
- generator;
- gearbox, where fitted;
- enclosure;
- controls;
- fuel and lube skids;
- inlet and exhaust;
- step-up transformer;
- emissions kit.

Missing pieces mean new long-lead items. Switchgear and transformers are themselves sold out: Siemens Energy's new North Carolina grid-equipment hub is sold out for its first two years (Utility Dive, 17 Nov 2026).

### 4. Emissions configuration
- A **DLE (dry low emissions)** combustor, or a unit with SCR/CO catalyst, is worth more where permits demand low NOx. See B_emissions.md.
- EIA's reference aero plant assumes **DLE plus SCR plus CO catalyst** (EIA, Jan 2024). That is the baseline a US buyer expects.

### 5. Frequency (50 Hz vs 60 Hz)
- US, Canadian and Mexican buyers need **60 Hz**; much of the rest of the world uses 50 Hz.
- Some machines can switch frequency with a gearbox or generator change. One trade story describes a Frame 6 package converted from 60 to 50 Hz by changing the gearbox and modifying electric motors (Power Engineering, via search summary; date not confirmed). Others cannot convert cheaply.
- An older ASME/IJPGC paper explored options for running a 60 Hz GE 7FA at 50 Hz **[PRE-2020; 2003]**.
- No public cost figure for conversion was found. Say "a conversion adds cost and time, and varies by unit".
- The priority list prefers 60 Hz.

### 6. Vintage and model popularity
- Popular, still-supported fleets (LM6000, LM2500, TM2500, SGT-800, Solar Titan/Taurus, 7FA/7EA) are easier to resell, service and finance.
- Bigger, newer machines are "more suited to eventually become a merchant grid asset", because lower running costs help them keep value (Capstone's Jack Painter).
  - Source: PGJ, Sep 2026.

### 7. OEM support and service availability
- Wood Mackenzie's Aurora Tenorio warned that overhauled turbines can have "uncertain maintenance histories, limited remaining life and weak long-term servicing".
  - Source: Magica/Reuters, 9 Nov 2026.
- Converted jet engines raise questions about their suitability for continuous duty (same source).
- Whether the OEM or a capable independent shop will service the unit, and whether parts are available, directly affects value.

### 8. Documentation
Expect to see:
- OEM factory test records;
- as-built drawings;
- full service and overhaul history;
- logbooks;
- borescope reports.

There are no mandatory disclosure standards, so the buyer carries the diligence burden.
- Source: USP&E buyer guide (via search summary) **[MARKETING]**.
- Buyers typically accept used units "if documented". Documentation is a price driver, not paperwork.

### 9. Location and logistics
- A unit already in North America, or already installed and connected, can be worth more than a cheaper unit overseas. Shipping, import, re-packaging and re-permitting all take time.
- The PREPA purchase of TM2500s that were already installed is an example of paying for "in place and running" (section 4).

### 10. Fuel capability and site fit
- Dual-fuel capability (gas plus diesel) matters for backup duty.
- Diesel firing halves LM maintenance intervals (CCJ, 2025), so running mostly on liquid fuel should lower the price of a used unit.

---

## 6. Rental and lease market (bridge power)

**Why it exists.** Data centers rent or lease mobile turbines and engine gensets to start operating before the grid connection or permanent plant arrives. These are called "bridge" or "fast power" units.

### Key facts
- **Contract length.** Rental agreements "tend to run for between **two and five years**", per the New APR Energy CEO **[MARKETING]**.
  - The same company deployed **four mobile turbines (about 100 MW)** at one large AI data center and was negotiating six more.
  - Industrial gas turbine rental margins "remain far higher" than diesel genset rental, where Aggreko-type competition has pushed rates down.
  - Source: Construction Briefing, 26 Mar 2025; TechRepublic, 17 Dec 2025.
- **Capital lease.** Fermi America signed a long-term **capital lease** with Mobile Power Solutions for **seven GE TM2500s (157.5 MW nameplate)**, due Q4 2025.
  - Source: Power Technology, "Fermi America leases GE turbines for Texas HyperGrid project", https://www.power-technology.com/news/fermi-america-leases-ge-turbines-for-texas-hypergrid-project, 3 Nov 2025.
  - **[DERIVED]** About 22.5 MW per unit at nameplate, as used by Fermi.
- **Bulk purchases for bridge power.** Crusoe ordered **29 LM2500XPRESS** units for about **1 GW** of temporary generation for Stargate (Tom's Hardware, 27 Oct 2025). Crusoe later ordered **13 PE6000** sets (**650 MW**) from ProEnergy, announced 16 Apr 2026 (Magica/Reuters, 9 Nov 2026).
- **What happens to bridge units later.** ProEnergy says some data centers use its PE6000s through construction and the first years of operation. When grid power arrives, the units become backup, supplement the grid, or "are sold to the local utility".
  - Search summaries cite a planned bridge life of about five to seven years.
  - Source: IEEE Spectrum, 20 Oct 2025.
  - **Teaching point:** today's bridge fleets are tomorrow's used-equipment supply.
- **Fleet acquisitions.** Rental fleets themselves trade, as with the APR fleet deal in section 4. Solaris Energy Infrastructure has acquired Mobile Energy Rentals (Solaris website, via search summary; date not confirmed).
- **Rental rates: gap.** No public $/kW-month rental rate or $/MWh price for mobile turbine rental was found. Vendors describe bridge power as "expensive" but publish no rates.
  - Tetra Tech's "$250/kW monthly" figure is data center *space* rent. Do not use it.
  - Say "rental rates are negotiated and not published".

---

## 7. Refurbishment and overhaul cost ranges (public, indicative)

### LM aeroderivatives (VBR Turbine Partners table)
**[MARKETING]** These are an independent overhaul consultant's ranges. No year or price basis is stated; the PDF was uploaded in Jan 2025.

| Engine | Work scope | Indicative project cost | Interval |
|---|---|---|---|
| LM2500(+) | Hot section overhaul | €550k – €1.2M | 3–4 years |
| LM2500(+) | Major overhaul | €1.8M – €2.5M | 6–8 years |
| LM6000 | Hot section overhaul | €1.3M – €2.2M | 3–4 years |
| LM6000 | Major overhaul | €3.5M – €4.5M | 6–8 years |

- Source: VBR, "Hot section and major overhaul process", https://vbr-turbinepartners.com/wp-content/uploads/2025/01/VBR-–-Hot-section-and-major-overhaul-process.pdf, Jan 2025.
- The year-based intervals assume a particular duty. The hour-based intervals in section 5 are more reliable.

### Turnaround and repair vs. replace
- **GE Vernova** says a standard aero hot section repair can take "as little as four to six days". A major overhaul can be done in "less than 50 days" using its engine exchange programme **[MARKETING]**.
  - Airfoils (the blades, vanes and shrouds, "over 3,000" parts in the flow path) cost "multi-million U.S. dollars" in total.
  - Source: GE Vernova aero repair & maintenance page (via search summary), current site.
- **ProEnergy case study, 2022.** It repaired the HPT and LPT of an LM6000PC in 18 days, against 75–90 days typical for a full hot section overhaul. It claims about **80% savings** from repairing instead of replacing, and **$600k–$1.2M** of avoided lease-engine cost **[MARKETING; single project]**.
  - Source: ProEnergy, "Northern US 2022 LM6000 HPT and LPT Repairs Save 1.2M" (via search summary; PDF certificate error prevented download), 2022/2024.

### Heavy-duty frames
**[MARKETING/low confidence]** No authoritative public figure was found.
- Vendor content puts a 7FA-class major overhaul at about **$4–8 million** in parts and labour, plus a 10–15% contingency. Another vendor gives **$2–18 million** depending on class and findings.
- A Sulzer-related article cites about **$1.5 million** to repair a set of 7FA hot-gas-path parts. It says an OEM end-of-life assessment that ends in a new rotor runs about **$25 million**.
- All via search summary; not verified. Use only as "several million dollars, varies by unit".

**Teaching point.** Overhaul cost should be subtracted from the price of a used unit that is due for overhaul. The scope (inspect, repair or replace airfoils) can swing the bill by millions.

---

## 8. Converted jet engines and new entrants: added supply

- **ProEnergy PE6000.**
  - It takes retired **CF6-80C2** cores, the same core family as the LM6000, overhauls them, and adds new low-pressure parts. Output is about **48 MW** per unit, sold as two-turbine blocks with generators, cooling and SCR.
  - ProEnergy has fabricated **75 PE6000 packages since 2020**. It sold **21** to two data-center projects, more than 1 GW in total.
  - It expects about **1,000** CF6-80C2 engines to retire over the next decade **[MARKETING]**.
  - Sources: IEEE Spectrum, 20 Oct 2025; TechRepublic, 17 Dec 2025.
- **Other new entrants.**
  - Boom Supersonic signed to supply Crusoe **1.21 GW** of 42 MW "Superpower" turbines (Baxtel, 29 Apr 2026).
  - Ansaldo Energia is re-entering the US market (Power Engineering, via search summary).
- **Mixed fleets.** Developers sometimes install **more than 100 smaller turbines** at one site, mixing brands, when large units are unavailable (SVI Bremco, via Magica/Reuters, 9 Nov 2026).

---

## 9. How surplus and cancelled-order units reach the market

Channels seen in the sources, plus standard practice:

1. **Cancelled or over-ordered reservations.** SoftBank reserved more than **13 GW** of gas turbine capacity in late 2025 and early 2026, more than the **9.2 GW** its Ohio campus needed. It cancelled the surplus and booked a **$3.7 billion** (¥597.2 bn) charge in the quarter to 30 Sep 2026.
   - It had made **$9.48 bn** of cumulative advance payments for US power equipment.
   - It keeps conditional rebate rights of up to **$2.1 bn** on future purchases.
   - No resale of the slots was reported.
   - Source: Beinsure, "SoftBank reports $7bn quarterly loss after $3.7bn AI turbine writedown", https://beinsure.com/news/softbank-reports-7bn-quarterly-loss-after-3-7bn-ai-turbine-writedown/, 12 Nov 2026; Panabee (citing WSJ), "SoftBank's $3.7 Billion Turbine Loss: Why Not Resell the Slots?", https://www.panabee.com/insights/softbank-turbine-loss-why-not-resell-the-slots-11112026, 11 Nov 2026.
   - **Teaching point:** cancelled orders usually go back to the OEM, which resells the slot. They do not necessarily become a "new surplus unit" a trader can buy. Slot rights may not be transferable. Check the contract.
2. **OEM pre-pandemic inventory.** "Four or five years ago … there was a glut of equipment on the shelf for OEMs". OEMs then slowed production. That glut is gone.
   - Source: New APR Energy CEO, Construction Briefing, 26 Mar 2025 **[MARKETING]**.
   - VoltaGrid bought many gas generators during the COVID period and is now selling that capacity, e.g. 2.3 GW for Oracle (TechRepublic, 17 Dec 2025).
3. **Emergency and government fleets.** Mobile units deployed after disasters later get sold, e.g. the FEMA-deployed TM2500s bought by PREPA (section 4).
4. **Bridge-power fleets coming off contract** after the 2–5 or 5–7 year bridge period (section 6).
5. **Plant retirements, mothballing and repowering.** Developers and utilities are "restarting mothballed machines" and searching for used turbines. Some co-ops turn to refurbished units (Magica/Reuters, 9 Nov 2026).
   - Older frames (Frame 5, 7EA, 9FA) are offered by brokers as refurbished and relocated plants (USP&E inventory, via search summary) **[MARKETING]**.
6. **Rental-fleet M&A.** Whole fleets change hands, e.g. the APR fleet and Solaris/Mobile Energy Rentals (section 6).
7. **Retired aircraft engines** converted to power, e.g. ProEnergy (section 8).

---

## 10. Reliability of these sources

- **No public used-price index exists.** Every used-price figure here is a broker remark, a single transaction or arithmetic. Keep them as wide ranges with dates.
- **Sources disagree on scope.**
  - Woodmac's $600/kW is turbine-only.
  - EIA/GridLab/BNEF figures are whole plant.
  - Origin Partners' $1.5–1.7M/MW has no stated scope.
- **Backlog definitions differ** by OEM: gigawatts vs euros, firm vs reservations, large-frame only.
- **Pages not downloaded.** Several sources (S&P Global, Power Engineering, USP&E, the ProEnergy PDF) blocked download. Their figures here come from search summaries and are lower confidence.
- **Undated material.** The VBR cost table and the vendor overhaul ranges are undated.
- **Pre-2020 material.** Only the 2003 7FA frequency-conversion paper is cited for frequency conversion.
- **Pre-surge baseline.** The EIA cost study is Jan 2024 in 2023 dollars. Use it as a "before" baseline only.

---

## Key takeaways for a trader

1. **Supply decides the market now.** Global orders (about 110 GW at end-2025) exceed factory capacity (60–70 GW/yr). Large-frame and many aero deliveries are quoted for 2028–2031. *(Woodmac 1 Apr 2026; GE Vernova Q3 2026; MHI/Bloomberg 28 Oct 2026)*
2. **Availability is worth money.** Data centers earn about $10–25M per MW-year. A unit that ships this year can command a premium over a new one that arrives in 2030. *(Modo, Sep 2026)*
3. **Price benchmarks are wide and must be dated** (all indicative):
   - New turbines: about $600/kW forecast for end-2027, turbine-only.
   - New combined-cycle plants: $2,000–2,400/kW.
   - Used units: $1.5–1.7M/MW, broker figure.
   - Refurbished units: about $1.3M/MW, broker figure.
   - Small Solar Turbines sale: about $0.43M/MW.
   - Always say what scope a price covers. *(Woodmac 2026; GridLab 2025; Reuters via Magica Nov 2026)*
4. **Value follows remaining life.** Hours and starts relative to the next hot section (about 25k h for LM engines) and the next major (about 48–60k h) drive price. Diesel firing halves intervals. *(CCJ 2025; VBR)*
5. **Price in the next overhaul.** Indicative LM6000 costs are €1.3–2.2M for a hot section and €3.5–4.5M for a major. A unit due for overhaul should be priced net of that bill. *(VBR, Jan 2025)*
6. **Documentation is value.** OEM test records, logbooks, overhaul reports and borescope data justify price. Missing records or hours that don't add up are a reason to walk away. *(USP&E buyer guide)*
7. **Completeness, emissions kit, 60 Hz and OEM support each move price.** A complete DLE/SCR-ready 60 Hz package with service support sells fastest in the US.
8. **Watch for new supply.** Bridge fleets coming off 2–7 year contracts, cancelled reservations (e.g. SoftBank's surplus), emergency fleets and converted jet engines will add supply. They may soften prices if demand slows.
9. **Slots are a tradeable-looking asset with contract risk.** Reservation fees (e.g. $25M paid by Kentucky utilities) buy a place in the queue, not a machine. Check transferability before treating a slot as inventory. *(GridLab, Sep 2025)*
10. **Rental is a real alternative to buying.** Data centers rent mobile turbines on 2–5 year terms or capital leases. Rental rates are not public, so expect to negotiate. *(Construction Briefing, Mar 2025; Power Technology, Nov 2025)*
