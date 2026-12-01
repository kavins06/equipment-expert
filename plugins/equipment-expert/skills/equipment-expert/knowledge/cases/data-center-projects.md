---
id: cases/data-center-projects
title: Data-center power projects 2024-2026
type: case
covers: [xAI Colossus 1, xAI Colossus 2, Southaven, Memphis, Stargate Abilene, Crusoe, OpenAI, Oracle, VoltaGrid, Shackelford County, Project Jupiter, Meta Socrates, Williams, Monarch, Joule Capital, Fermi America, Liberty Energy, Bergen, Wärtsilä 50SG, Google, Microsoft, ERock, Stella Power, Nexus Hubbard, Meta Hyperion, Bloom fuel cells, Loudoun load loss, rental fleets, LM2500XPRESS, TM2500, Titan 350, SMT-130, FT8, PE6000, Jenbacher, G3516]
as_of: 2026-11
related: [concepts/data-center-power, concepts/emissions, data/emission-limits, concepts/fuels, models/ge-lm2500-tm2500, models/solar-turbines, models/reciprocating-engines, models/mitsubishi-aero-and-h25, models/proenergy-pe6000, cases/transactions-and-offers]
---

# Data-center power projects 2024–2026

How to read: status is as last reported in the sources (to 11/2026). Counts and MW often disagree between reports; each figure carries its date and source. Analyst (SemiAnalysis) and index-only facts are flagged. Concepts: [concepts/data-center-power](../concepts/data-center-power.md).

## Summary table

| Project | Equipment | Size | Job | Status (date) | Source | Label |
|---|---|---|---|---|---|---|
| xAI Colossus 1, Memphis TN | Solar SMT-130 (~16 MW each); 150 MW Tesla Megapacks | 35 turbines seen early 2025; 15 permanent approved 07/2025 (12 per another report) | bridge → backup | 15 permanent, SCR to 2 ppm (07/2025); appeal heard 15 Dec 2025 | The Register 8 May 2025; Greater Memphis Chamber 2 Jul 2025; Tom's Hardware 18 Sep 2025 | [trade-press] / [unverified] |
| xAI Colossus 2, Southaven MS | 7 Solar Titan 350 (>35 MW each) in 09/2025; 41 permanent turbines approved 03/2026 | ~460 MW across both sites (09/2025); "1.2 GW plant" (analyst) | prime/bridge | 41 permanent approved 10 Mar 2026; appeal 9 Apr 2026 | Tom's Hardware; Mississippi Free Press; SemiAnalysis | [trade-press] / [analyst] |
| Stargate, Abilene TX (OpenAI/Oracle/Crusoe) | 29 × GE LM2500XPRESS (10 ordered 12/2024, 19 in 2025), with SCR; Solar Titan 350s in permit documents; 13 ProEnergy PE6000 ordered 04/2026 (650 MW) | "nearly 1 gigawatt" of aeros | backup/bridge (site described as grid-powered) | permits for only 10 turbines in 07/2025 | GE Vernova 24 Jul 2025; Tom's Hardware 25 Jul 2025; Cleanview (index only) | [OEM] / [trade-press] |
| Fermi America "Project Matador", TX | 7 × GE TM2500, long-term capital lease from Mobile Power Solutions | 157.5 MW nameplate (22.5 MW each) | part of initial 500 MW | delivery Q4 2025, operation early 2026 | Modern Power Systems / Power Technology, 3 Nov 2025 | [trade-press] |
| Oracle / VoltaGrid, TX (multiple sites) | INNIO Jenbacher engines, 92 power packs of 25 MW; ABB automation | 2,300 MW | not disclosed (BTM vs export) | announced 15 Oct 2025 | POWER, 15 Oct 2025 | [trade-press] |
| Oracle / OpenAI, Shackelford County TX | "over five hundred 4.25 MW Jenbacher J624" engines | 1.4 GW (IT), off-grid | prime | reported 09/2026 | SemiAnalysis | [analyst] |
| Oracle Project Jupiter, Doña Ana County NM | proposed 34 GE TM2500 + 20 Mitsubishi FT8 (54 turbines, ~1,677 MW) for West microgrid | ~1,677 MW | prime | withdrawn 27 Apr 2026; switched to Bloom fuel cells | SemiAnalysis | [analyst] |
| Meta, New Albany OH (Williams "Socrates") | "high efficiency natural gas turbine and engine technology"; per plant 3 Solar Titan 250 (67 MW) + 9 PGM 130 (140 MW) per Cleanview | 2 × 200 MW, 400 MW committed | prime (no grid tie per Cleanview) | target in service Q3–Q4 2026 | Williams fact sheet 08/2025; Cleanview (index only) | [vendor-claim] / [unverified] |
| American Intelligence & Power "Monarch", WV | Caterpillar G3516 Fast Response gensets + BESS + SCR | 2 GW by 2027; up to 6 GW more on 2,380 acres | prime | announced late 01/2026; deliveries from 2026 | TechRepublic 3 Mar 2026; POWER 2 Mar 2026 | [trade-press] |
| Joule Capital, Millard County UT | Caterpillar G3520K gensets with combined cooling, heat and power, via dealer Wheeler; 1.1 GWh grid-forming BESS | 4 GW; 4,000-acre campus | prime | first capacity targeted 2026 | Microgrid Knowledge 7 Aug 2025; Data Center Frontier 2 Sep 2025 | [trade-press] |
| Liberty Energy | 45 × Bergen B36:45V20 AG1 gensets, 11.2 MWe each, island-capable, Piller SHIELD | >500 MW | prime | ordered 05/2026 | Powertrain International, 14 May 2026 | [trade-press] |

## Case details

### xAI Colossus 1 (Memphis, Tennessee)

- **What it is:** xAI's first AI training campus; on-site turbines used as bridge, then backup.
- **Equipment and figures:** early 2025 SELC aerial footage showed 35 gas turbines, not the 15 first reported; thermal imagery showed heat plumes from 33. SELC estimated 1,200–2,000 t/yr of NOx. xAI's consultant argued no permit was needed if used "temporarily" for under 365 days. (The Register, 8 May 2025 [trade-press])
- **What happened:** May 2025, the Memphis Chamber said half would be removed because an MLGW substation now supplied 150 MW of grid power, plus 150 MW of Tesla batteries; the rest stayed until a second substation was done. July 2025: Shelby County Health Department approved 15 permanent turbines as "secondary emergency backup" behind the battery system, with SCR limiting NOx to 2 ppm. (The Register, 8 May 2025 [trade-press]; Greater Memphis Chamber, 2 Jul 2025 [unverified])
- Model: Solar SMT-130 (about 16 MW each). One report says the 15-unit permit covers up to 247 MW (index only). Tom's Hardware (citing SemiAnalysis and legal disclosures) lists 12 SMT-130. (Tom's Hardware, 18 Sep 2025 [trade-press])
- Load swings: jitters of 10–20 MW several times a second excited torsional modes and ate shaft life; first phase of 150 MW Megapacks added. (SemiAnalysis, 10 Sep 2026 [analyst])
- SELC appeal of the Shelby permit heard 15 Dec 2025 (index only); outcome not found.
- **Lessons:** "temporary" unpermitted turbines invite legal action; SCR to 2 ppm became the price of permanence; AI swings need batteries beside the turbines; unit counts depend on date and permanent vs temporary status.

### xAI Colossus 2 (Memphis, with plant in Southaven, Mississippi)

- **Equipment and figures:** Sep 2025: 7 Solar Titan 350 units ("more than 35 MW" each) at Southaven; xAI total ~460 MW installed or under construction across both sites. (Tom's Hardware, 18 Sep 2025 [trade-press])
- The plant sits just across the state line on a former Duke Energy site bought July 2025, moving the air permit to Mississippi, which let trailer-mounted turbines run up to 12 months as "temporary-mobile" with no air permit (challenged in federal court). (SemiAnalysis, 10 Sep 2026 [analyst])
- **What happened:** 10 Mar 2026, the Mississippi Environmental Quality Permit Board unanimously approved 41 permanent turbines for xAI affiliate MZX Tech, replacing 27 unpermitted temporary units, with emission controls and modelling required. SemiAnalysis calls it a "1.2 GW plant". Appeal filed 9 Apr 2026 by NAACP, Young Gifted & Green and Safe and Sound Coalition (SELC release, index only). Mississippi Today (31 Jul 2026) reported 69 turbines at the site with no air permit (index only). Residents complained of droning noise. (Mississippi Free Press, 10 Mar 2026 [trade-press]; SemiAnalysis [analyst]; index-only items [unverified])
- Batteries: Canary Media counted 720 Tesla Megapacks (≈2.8 GWh; 720–1,400 MW depending on model) in July 2026 imagery; a company executive cited 3.3 GWh; the MLGW CEO said "2,000 MW of batteries". (Canary Media, 11 Sep 2026 [trade-press])
- A tracker lists Titan 350s at 38 MW each, 48 units across 4 plants (index only, unverified). (Cleanview tracker [unverified])
- **Lessons:** state lines and exemptions shape permits; permanent permits come with controls; Titan 350 is a recurring data-center model; turbine counts range 12, 15, 27, 35, 41, 69 across xAI reports, so always give date and source.

### Stargate, Abilene, Texas (OpenAI / Oracle / Crusoe)

- **Equipment:** Crusoe ordered 10 LM2500XPRESS in Dec 2024 and 19 more in 2025: 29 units, "nearly 1 gigawatt". Per-unit figures conflict: 34 MW (Tom's Hardware) vs ~35 MW (GE); totals 986 MW vs 1.015 GW (DCD, index only). The units have SCR. (GE Vernova, 24 Jul 2025 [OEM]; Tom's Hardware, 25 Jul 2025 [trade-press])
- **What happened:** in July 2025 the site had permits for only 10 turbines. Permit documents mention an initial 360 MW from five LM2500XPRESS plus Solar Titan 350s; reports describe the site as grid-powered with on-site gas mainly as backup (index only). Crusoe filed for its own 16-inch gas line to the Duroc power plant. Crusoe also ordered 13 ProEnergy PE6000 (650 MW), announced 16 Apr 2026, and Boom Supersonic signed to supply Crusoe 1.21 GW of 42 MW "Superpower" turbines (Baxtel, 29 Apr 2026). Crusoe has an "approximately 750 MW" US agreement for Bergen B36:45V20AG2 gensets at 12.5 MWe (index only; one snippet mentions 27 units, ~340 MW). (Cleanview [unverified]; SemiAnalysis [analyst]; Magica/Reuters, 9 Nov 2026 [trade-press]; Baxtel [trade-press]; Piller news (index only) [unverified])
- GE: one ~35 MW LM2500XPRESS ≈ 11 or 12 diesel gensets. (GE Vernova, 24 Jul 2025 [vendor-claim])
- **Lessons:** big aero orders can serve backup duty, not just prime; permits lag orders; the buyer diversifies across aeros, converted CF6 cores, new entrants and recips.

### Fermi America, Texas ("Project Matador", HyperGrid)

- Long-term capital lease with Mobile Power Solutions for seven GE TM2500s, 157.5 MW nameplate (22.5 MW each), delivery Q4 2025, operation early 2026, part of an initial 500 MW. (Modern Power Systems, 3 Nov 2025; Power Technology, 3 Nov 2025 [trade-press])
- **Lessons:** mobile units are leased, not only bought; per-unit nameplate used by the lessee (22.5 MW) is well below the TM2500's ISO rating (SAC 34.6/36.9 MW net, 50/60 Hz, GE Vernova TM2500 factsheet 09/2025 [OEM]): ask the basis.

### Oracle / VoltaGrid, Texas

- 2,300 MW of modular gas generation, announced 15 Oct 2025, with INNIO Jenbacher engines and ABB automation, firm gas from Energy Transfer ("140,000-mile pipeline and storage network"). INNIO: 92 power packs of 25 MW each, its largest-ever order. BTM vs grid-export not disclosed. VoltaGrid also has a deal for 1 GW+ BTM across Vantage campuses (Feb 2025). The Jenbacher model is unconfirmed (do not say "J620"). VoltaGrid markets "zero reliance on battery storage"; INNIO claims full power and efficiency up to 122 °F (50 °C). ERCOT delay for one West Texas Oracle/Vantage campus: 5–7 years. (POWER, 15 Oct 2025 and 2 Mar 2026 [trade-press]; claims [vendor-claim])
- **Lessons:** engines win on lead time and heat tolerance claims; firm gas is part of the offer.

### Oracle / OpenAI, Shackelford County, Texas

- Off-grid 1.4 GW (IT) campus using "over five hundred 4.25 MW Jenbacher J624 engines". (SemiAnalysis, 10 Sep 2026 [analyst])

### Oracle Project Jupiter, Doña Ana County, New Mexico

- **Equipment:** filed 17 Nov 2025 for 34 GE TM2500 and 20 Mitsubishi FT8 (54 turbines, ~1,677 MW) for the West microgrid, sized as a "synthetic minor" just under the 250 t/yr major-source line. (SemiAnalysis [analyst])
- **What happened:** New Mexico ruled caps set 1.1 t below 250 t were not "practically enforceable"; the developer moved to 245 t; after 7,155 public comments (more than 7,000) it withdrew on 27 Apr 2026 and switched to Bloom fuel cells (~37 t/yr NOx, ~92% lower). The "Green Chile" pipeline (Transwestern) missed its 15 Aug 2026 in-service date and refiled for 1 Feb 2027 (about six months' slip); the NM Supreme Court stayed the air-permit proceeding on 23 Aug 2026. (SemiAnalysis, 10 Sep 2026 [analyst])
- **Lessons:** synthetic-minor caps must be enforceable; public opposition can kill turbines; cancelled projects release TM2500 and FT8 units to the market; FT8 MobilePacs use water injection (continuing water demand).

### Meta, New Albany, Ohio (Williams "Socrates")

- Two 200 MW plants (Socrates North and South, ~20 acres each), 400 MW committed, built and operated by Williams subsidiary Will-Power; target in service Q3–Q4 2026. Williams describes "high efficiency natural gas turbine and engine technology". Cleanview lists per plant 3 Solar Titan 250 (67 MW) + 9 PGM 130 (140 MW) and says neither plant connects to the grid (index only). Ohio Power Siting Board approved Socrates South 9 Jun 2025 (index only). (Williams fact sheet, 08/2025 [vendor-claim]; Cleanview [unverified])
- Related: Williams' Project Aquila uses Titan 250s for Meta's Utah campus, expected online 2027 (tracker, index only); Williams is building a pipeline to Meta's Eagle Mountain, Utah plant (S&P, index only). Entergy's plants serving Meta Hyperion (Louisiana) get gas through ETC Tiger's 13.2-mile, 36-inch Franklin Farms lateral (1 Bcf/d): 19 months from federal filing (Jul 2026) to service (Feb 2028). (Cleanview [unverified]; S&P Global, 27 May 2026 [unverified]; SemiAnalysis [analyst])
- **Conflict:** Williams says "turbine and engine"; Cleanview lists only Solar turbines.

### American Intelligence & Power "Monarch", West Virginia

- Caterpillar to supply 2 GW of G3516 Fast Response gensets with BESS and SCR; deliveries from 2026, 2 GW by 2027, up to 6 GW more over time on a 2,380-acre site; announced late Jan 2026. G3516 Fast Response "can ramp from zero to full load in approximately seven seconds". (TechRepublic, 3 Mar 2026; POWER, 2 Mar 2026 [trade-press])

### Joule Capital, Millard County, Utah

- Caterpillar and dealer Wheeler to supply 4 GW based on G3520K gensets with combined cooling, heat and power, plus 1.1 GWh grid-forming BESS; 4,000-acre campus; first capacity targeted 2026; no unit count or contract value disclosed. (Microgrid Knowledge, 7 Aug 2025; Data Center Frontier, 2 Sep 2025 [trade-press])
- **Lesson:** high-altitude Utah site; engines chosen; large BESS despite engine-vendor claims that engines need less storage.

### Liberty Energy (and PowerBridge)

- 45 × Bergen B36:45V20 AG1 gensets, 11.2 MWe each, over 500 MW, island-mode capable, integrated with Piller's SHIELD system. Liberty/PowerBridge 2 GW West Texas campus, >300 MW first phase Q4 2027. Liberty's CFO: battery power capacity "averages 50% of gas capacity" across its data-center clients (23 Jul 2026). A 400 MW East Coast AI plant uses 36 × 11.2 MW Bergen engines (index only). (Powertrain International, 14 May 2026 [trade-press]; SemiAnalysis [analyst]; Piller news [unverified])

### Other named orders and projects

| Buyer / project | Equipment | Size | Date | Source | Label |
|---|---|---|---|---|---|
| US investor-owned utility plant serving a data center | 24 × Wärtsilä 50SG | 429 MW | 2025–2026 | POWER, 2 Mar 2026; Wärtsilä call, 12 Feb 2026 | [trade-press] |
| Wärtsilä data-center orders | — | ~800 MW in 2025 | 02/2026 | Wärtsilä data-centre theme call | [OEM] |
| Ohio data center | Wärtsilä 18V50SG plant | almost 300 MW planned | 03/2026 | TechRepublic, 3 Mar 2026 | [trade-press] |
| Wärtsilä Texas engine plant | engines | 214 MW (models 40–45 dBA beyond boundary) | 2026 | Wärtsilä | [vendor-claim] |
| Google, Armstrong County campus | off-grid aeroderivatives | 930 MW | 09/2026 | SemiAnalysis | [analyst] |
| Google, Wyoming | Bloom fuel cells + >1 GW Mitsubishi J-class turbines | 900 MW fuel cells | 09/2026 | SemiAnalysis | [analyst] |
| Anthropic; Meta | ERock 0.5 MW gensets (21.9-litre V12) | 300–500 MW deals each | 09/2026 | SemiAnalysis | [analyst] |
| Microsoft | BTM nameplate incl. 2.7 GW with "Joulent & Chevron" | >5 GW signed in 2026 to date | 09/2026 | SemiAnalysis | [analyst] |
| Microsoft Fairwater Atlanta | no on-site generation, UPS or dual-cord for GPUs ("4x9 availability at 3x9 cost") | — | 11/2025 | SemiAnalysis quoting S. Guthrie | [analyst] |
| Stella Power (IPP backed by Arroyo Investors) | "large quantity" of Solar PGM130 (Titan 130), "over 16 MW" ISO each, ~90 s to full load | — | 08/2026 | Business Wire, 4 Aug 2026 (index only) | [vendor-claim] |
| Nexus Hubbard campus | engines; Energy Transfer contract 150 MMcf/d ("about 750 MW") | air permit 5,230 MW | 09/2026 | SemiAnalysis | [analyst] |
| Nebius | 328 MW of Bloom fuel cells replacing combustion plans | 328 MW | 09/2026 | SemiAnalysis | [analyst] |
| AEP Ohio at an AWS site | Bloom fuel cells | 72.9 MW | 09/2026 | SemiAnalysis | [analyst] |
| Texas Bloom plant | fuel cells; application 19 Dec 2025 → authorization 14 Jan 2026, $900 fee | 560 MW | 2026 | SemiAnalysis | [analyst] |
| Crusoe / Redwood Materials, Sparks NV | 12 MW solar + 63 MWh second-life EV batteries; 99.2% availability over seven months | small | 03/2026 | SemiAnalysis quoting Crusoe | [analyst] |
| Kentucky data center | 32 × 420 kW gensets | — | 03/2026 | TechRepublic, 3 Mar 2026 | [trade-press] |
| New APR Energy at one large AI data center | four mobile turbines (~100 MW), negotiating six more | ~100 MW | 03/2025 | Construction Briefing, 26 Mar 2025 | [vendor-claim] |
| APR rental fleet sale | 20 GE TM2500 + 10 FT8 MobilePacs, deployed at data centers by Duos/New APR | ~850 MW | completed 31 Dec 2024 | Construction Briefing, 26 Mar 2025 | [trade-press] |
| ProEnergy PE6000 | converted CF6-80C2 cores, ~48 MW each; 75 packages since 2020; 21 sold to two data-center projects (>1 GW) | — | 10/2025 | IEEE Spectrum, 20 Oct 2025 | [vendor-claim] |
| SecondWatt view | redeployed offshore SGT-A35/RB211 as ~30 MW bridge power | — | 11/2026 | SecondWatt dossier | [broker] |

### Grid-side events that shape buyer requirements

- July 2024: 1,500 MW of data-center load in Loudoun County, VA dropped off across 60 load points and 25 substations during a normal 230 kV fault clearing; February 2025: 1,800 MW in Loudoun and Fairfax. Data centers switched to backup generators instead of riding through. (NERC/M. Lauby at FERC, 17 Apr 2025 [gov])
- 22 July 2026: after a 230 kV fault in Northern Virginia, about 3,000 MW transferred to backup, causing an Eastern Interconnection frequency spike (an NRC-hosted deck summary says ~3,800 MW). (Texas Reliability Entity, 08/2026 [gov])
- **Lesson:** utilities now require ride-through and ramp limits (NERC alert asks for MW/min limits and ride-through for loads ≥20 MW), and backup gensets are part of grid stability studies.

## Lessons for a trader (across cases)

1. The same few models recur: Solar SMT-130/PGM130/Titan 250/350, GE LM2500XPRESS/TM2500, Mitsubishi FT8, ProEnergy PE6000, Cat G3516/G3520, Jenbacher J624/J920, Wärtsilä 50SG, Bergen B36:45.
2. Orders, permits and operating plants are different numbers; many announced projects will not be built (Jupiter).
3. Permanent permits bring SCR and tight NOx (2 ppm at Memphis); temporary/mobile exemptions are being challenged.
4. Batteries sit beside the gas plant in most large projects.
5. Bridge fleets, cancelled projects and rental-fleet sales feed the used market.
6. Gas pipelines and firm transport are on the critical path.

## Conflicts and gaps

- xAI turbine counts: 12, 15, 27, 35, 41, 69 depending on date, site and permanent vs temporary.
- Stargate per-unit MW: 34 (Tom's Hardware) vs ~35 (GE); total 986 MW vs 1.015 GW.
- Colossus 2 batteries: 2.8 GWh vs 3.3 GWh vs "2,000 MW".
- Socrates equipment: turbines and engines (Williams) vs only Solar turbines (Cleanview).
- Crusoe–Bergen: ~750 MW vs a 27-unit snippet (~340 MW).
- APR fleet deal: buyer/seller account muddled (Atlas Corp and Fortress both mentioned).
- July 2026 load-loss: ~3,000 MW vs ~3,800 MW.
- Gaps: no contract prices or rental rates; outcome of the SELC Memphis appeal not found; Cleanview equipment lists index-only; Jenbacher model for VoltaGrid unconfirmed; no permit ppm for Southaven or Stargate.

## Sources

- The Register, 8 May 2025; Greater Memphis Chamber press release, 2 Jul 2025; Tom's Hardware, 25 Jul 2025 and 18 Sep 2025; Mississippi Free Press, 10 Mar 2026; Canary Media, 11 Sep 2026; Mississippi Today, 31 Jul 2026 (index only).
- GE Vernova, Crusoe article, 24 Jul 2025; Modern Power Systems and Power Technology, 3 Nov 2025; POWER, 15 Oct 2025 and 2 Mar 2026; TechRepublic, 3 Mar 2026; Microgrid Knowledge, 7 Aug 2025; Data Center Frontier, 2 Sep 2025; Powertrain International, 14 May 2026; Construction Briefing, 26 Mar 2025; IEEE Spectrum, 20 Oct 2025; Magica (Reuters summary), 9 Nov 2026; Baxtel, 29 Apr 2026; Business Wire, 4 Aug 2026.
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026.
- Williams, Socrates North fact sheet, 08/2025; Cleanview behind-the-meter tracker and Stargate report (index only); S&P Global, 27 May 2026 (index only); Piller news (index only); SecondWatt RB211 dossier, 11/2026.
- Wärtsilä data-centre theme call, 12 Feb 2026; Wärtsilä "Power solutions for AI" study, 2026.
- NERC (M. Lauby) presentation at FERC, 17 Apr 2025; NERC Level 2 Alert, 9 Sep 2025; Texas Reliability Entity newsletter, 08/2026.
