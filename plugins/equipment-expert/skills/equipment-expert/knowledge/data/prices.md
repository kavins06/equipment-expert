---
id: data/prices
title: Price signals for gas turbines, engines, plants, overhauls and electrical gear
type: data
covers: [new turbine prices, used turbine prices, refurbished prices, installed plant $/kW, EIA reference costs, recip engine $/kW, PREPA TM2500, ReflowX Solar sale, Origin Partners, overhaul costs, LM6000 hot section cost, LM2500 overhaul cost, 7FA major cost, slot reservation fee, transformer prices, switchgear prices, value of time, liquidated damages]
as_of: 2026-11
related: [concepts/value-and-pricing, concepts/market-2024-2026, data/lead-times, cases/transactions-and-offers, cases/us-peaker-and-cc-plants, concepts/maintenance-and-life, concepts/generators-switchgear-gsu]
---

# Price signals

## How to use

- **Every figure here is an indication, not a quote.** There is no public price index for used turbines; most sales are private and brokered. Published used-price data points disagree by a factor of three or more (course research note H2 §4, 11/2026) [course-synthesis].
- **Always carry three tags with a price: date, scope, source.** "$/kW" can mean a bare turbine, a packaged genset, an equipment package with emissions kit, an EPC/overnight plant (whole plant, excluding finance) or an all-in figure (including fuel and pipelines). Mixing scopes is the commonest pricing error.
- **Pre-surge vs now.** EIA/Sargent & Lundy reference costs (01/2024, 2023 dollars) predate most of the 2024–2026 price surge. Use them as a "before" baseline only.
- **Currency.** Overhaul costs below are in euros as published. The inputs give no exchange rate; do not convert without a dated rate.
- **Per-MW basis.** A $/MW figure is only as good as its MW: ISO vs site, nameplate vs net, shaft vs electrical. PREPA's TM2500s were bought "at approximately 25 MW" each, against GE's 34–37 MW ISO ratings; Fermi America lists its TM2500s at 22.5 MW each. See [concepts/ratings-and-performance](../concepts/ratings-and-performance.md).
- How to turn these into a price view: [concepts/value-and-pricing](../concepts/value-and-pricing.md). Lead times: [data/lead-times](lead-times.md). Market context: [concepts/market-2024-2026](../concepts/market-2024-2026.md).

Short source names used below:
- **WoodMac PR 04/2026** = Wood Mackenzie press release, "Gas turbine prices soar 195% as market faces supply-demand crisis", 1 Apr 2026.
- **Reuters 11/2026** = Reuters report "AI developers seek used turbines amid six-year waits", 9 Nov 2026, read via Magica News summary.
- **EIA/S&L 01/2024** = U.S. EIA / Sargent & Lundy, "Capital Cost and Performance Characteristics for Utility-Scale Electric Power Generating Technologies" (for AEO2025), Jan 2024 (S&L report dated 6 Dec 2023), 2023 dollars.
- **GridLab 09/2025** = GridLab / Energy Futures Group / Halcyon, "Gas Turbine Costs Report", Sep 2025.
- **VBR 01/2025** = VBR Turbine Partners, "Hot section and major overhaul process" PDF, uploaded Jan 2025; no price year stated.
- **PGJ 09/2026** = Pipeline & Gas Journal (Reuters Events), "Dash for small gas turbines set to impact data center costs", Sep 2026.

## 1. New gas turbine equipment

| Item | Value | Basis / scope | Date | Source | Label |
|---|---|---|---|---|---|
| Average new gas turbine price, forecast | US$600/kW by end-2027 | Turbine only; classes covered not stated; treat as market-wide average, probably weighted to large frames | 04/2026 | WoodMac PR 04/2026 | [analyst] |
| Rise in gas turbine prices since 2019 | +195% | Same | 04/2026 | WoodMac PR 04/2026 | [analyst] |
| Implied 2019 price | about $200/kW | Arithmetic from the 195% rise; Woodmac does not print it | 11/2026 | course research note H2 §3 [DERIVED] | [course-synthesis] |
| Gas turbines as share of project cost | 20–30% of a combined-cycle project; higher share for simple cycle | Project cost share | 04/2026 | WoodMac PR 04/2026 | [analyst] |
| New turbines | $2–2.5 million/MW | Scope not stated | 11/2026 | Aurora Energy Research, quoted in Reuters 11/2026 | [analyst] |
| New equivalent of two 14.5 MW Solar units | "about $35 million" total, with a five-year wait | Two units; scope not stated | 11/2026 | ReflowX marketplace, quoted in Reuters 11/2026 | [broker] |
| Price change, CEO remark | "gone up threefold just in the last 24 months" | Gas turbine price; a remark, not an index | 06/2025 | NextEra CEO John Ketchum at a Politico event, quoted by American Public Power Association article, 16 Jul 2025 | [trade-press] |
| EIA aero plant: owner-furnished equipment | $155.9 million for CTs, SCRs and CO catalysts | 4 × 54 MW aeroderivatives; 2023$ | 01/2024 | EIA/S&L 01/2024 | [gov] |
| Same, per unit | about $39 million per 54 MW unit, about $740/kW | Turbine plus its share of emissions catalysts; derived | 11/2026 | course research note H2 §3 [DERIVED] from EIA/S&L | [course-synthesis] |
| EIA H-class plant: owner-furnished CT/SCR/CO equipment | $132.8 million | 419 MW net simple cycle; 2023$ | 01/2024 | EIA/S&L 01/2024 | [gov] |
| Same, per kW | about $317/kW | Equipment; derived | 11/2026 | course research note H2 §3 [DERIVED] | [course-synthesis] |
| F-class GT within a 2+1 CC plant | $214/kW (GT) of $685/kW total plant | 2011 cost basis | 09/2016 | UKERC/ETI, "A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas" (J. Davison), p.36 Table 2 | [independent] |

Reading: the EIA-derived equipment figures ($740/kW aero, $317/kW H-class) and Woodmac's $600/kW are turbine/equipment scope. Aurora's $2–2.5M/MW has no stated scope; it sits far above them, which suggests a wider scope (packaged genset, plant) or a different mix [course-synthesis].

## 2. Installed plant cost ($/kW)

| Plant | Value | Basis / scope | Date | Source | Label |
|---|---|---|---|---|---|
| Aeroderivative simple-cycle plant, 4 × 54 MW, 211 MW net, DLE + SCR + CO catalyst | $1,606/kW total capital ($339 million); "about 1,600 dollars per kilowatt" rounded | Whole plant, 2023$, pre-surge | 01/2024 | EIA/S&L 01/2024 | [gov] |
| H-class simple-cycle plant, 419 MW net | $836/kW (about $840/kW rounded); roughly half the aero plant per kW | Whole plant, 2023$, pre-surge | 01/2024 | EIA/S&L 01/2024 | [gov] |
| H-class combined cycle 2×2×1, 1,227 MW | $868/kW | Whole plant, 2023$ | 01/2024 | EIA/S&L 01/2024 | [gov] |
| H-class combined cycle 1×1×1, 627 MW | $921/kW | Whole plant, 2023$ | 01/2024 | EIA/S&L 01/2024 | [gov] |
| Combined cycle, projects due 2026–2027 | $1,116–$1,427/kW | Reported project costs | 09/2025 | GridLab 09/2025; Latitude Media, "Gas turbine prices are up — and aren't going down anytime soon", 17 Sep 2025 | [independent] |
| Combined cycle, projects for 2030–31 | "routinely" $2,000/kW or more | Reported project costs | 09/2025 | GridLab 09/2025; Latitude Media 09/2025 | [independent] |
| US combined cycle, average | under $1,500/kW (2023) to $2,157/kW (2025), +66% | Average plant cost | 04/2026 | BloombergNEF, via Baxtel, "New Gas Plant Construction Costs Jump 66% Amid Data Center Demand", 29 Apr 2026 | [analyst] |
| Hypothetical 627 MW West Texas combined cycle | $2,293/kW | Modelled plant, 2026 | 2026 | S&P Global (search summary only; page not downloaded) | [analyst] |
| New GE H-class combined cycle | about $2,400/kW | Industry source to S&P | 05/2025 | S&P Global (search summary only) | [analyst] |
| Duke Energy Indiana Cayuga CCGT, 1.5 GW | $3.3 billion, $900 million above its 2024 generic assumption; about $2,200/kW derived | Utility estimate | 09/2026 | PGJ 09/2026; derived by course research note H2 §3 | [trade-press] |
| Simple cycle, A.B. Brown, Indiana, 460 MW | $728/kW (actual, 2025) | Utility filing | 09/2025 | GridLab 09/2025, Table 1 | [independent] |
| Simple cycle, Aberdeen CT, South Dakota | $1,969/kW (2026) | Utility filing | 09/2025 | GridLab 09/2025, Table 1 | [independent] |
| Simple cycle, Castle Bluff, Missouri, 800 MW | $1,125/kW (estimate, 2027) | Utility filing | 09/2025 | GridLab 09/2025, Table 1 | [independent] |
| Simple cycle, Chesterfield, Virginia, 944 MW | $1,557/kW (estimate, 2029) | Utility filing | 09/2025 | GridLab 09/2025, Table 1 | [independent] |
| Simple cycle, Lone Star, Texas, 453 MW | $1,699/kW (estimate, 2028) | Utility filing | 09/2025 | GridLab 09/2025, Table 1 | [independent] |
| Small vs large turbines | capital cost per unit of electricity up to 50% higher for smaller turbines | Statement | 09/2026 | EPRI's Bobby Noble, quoted in PGJ 09/2026 | [independent] |
| Pico Power Project, Santa Clara CA, 2 × LM6000PC Sprint 2-on-1 combined cycle, 122 MW (147 MW with duct firing) | $155–165 M capital; 30-year life | Whole plant, 2003 estimate; a sense of scale, not a current price | 03/2003 | CEC Staff Assessment, Pico Power Project 02-AFC-3, Mar 2003, p.4, p.15 | [permit] |
| Mariposa Energy Project, CA, 4 × LM6000PC Sprint simple cycle, 200 MW nominal | $185 M | Whole plant, 2010 | 10/2010 | Mariposa Energy LLC response to comments (CEC docket 09-AFC-3, TN 58850), Oct 2010, p.3 | [permit] |
| Alternative studied for Mariposa: Siemens FP10 fast-start combined cycle, 259 MW | about $234 M, i.e. +$49 M over Mariposa for about 6% better heat rate | Applicant's position | 10/2010 | same, p.2–3 | [permit] |
| F-class 2+1 combined cycle | $685/kW total plant; per-kW costs level off above about 400 MW | 2011 cost basis | 09/2016 | UKERC/ETI review (Davison), p.6, p.36 | [independent] |
| Parallel repowering | $300–500/kW, 1.5–2 months downtime | Plant upgrade | c. 2006 | NETL/DOE Gas Turbine Handbook ch.1.1 (Soares), p.67 | [gov] |
| Power plant for an islanded 1 GW IT data center | "~$5B" | Analyst estimate | 09/2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Fuel cells vs engines | "roughly double the installed capital cost per kilowatt" of engine capacity | Installed | 2026 | AOGR (American Oil & Gas Reporter), 2026 | [trade-press] |
| EIA reference costs vs market | EIA figures now "well below market"; GridLab criticises planners for still using them | — | 09/2025 | GridLab 09/2025 | [independent] |

## 3. Reciprocating gas engines

No authoritative 2025–26 $/kW benchmark was found; all figures are secondary or vendor-sourced and seen only in search summaries. Use only as "roughly $1,000–1,500/kW installed, varies widely" (course research note H2 §3) [course-synthesis].

| Item | Value | Basis / scope | Date | Source | Label |
|---|---|---|---|---|---|
| Rule of thumb, 5 MW recip | $1,500/kW | Not stated | 2025–26 | Thunder Said Energy (search summary only) | [analyst] |
| Recip installed cost | $900–1,500/kW installed, with 8–14 month lead time | Installed | 2025–26 | USP&E (dealer; search summary only) | [broker] |
| EPC sample average | about $1,100/kW | EPC | 2025–26 | Power Engineering (search summary only) | [trade-press] |
| Installed cost vs engine price | installed runs 40–80% above engine price | Ratio | 2025–26 | USP&E (search summary only) | [broker] |
| All-in recip power cost used for data-center maths | $125/MWh (illustrative) | All-in power cost | 09/2026 | Modo Energy, "The $10-billion case for on-site gas at data centers", 10 Sep 2026 | [analyst] |
| Lifecycle cost claim | medium-speed LCOE 15–30% below turbines (EUR 110,000–340,000 per MW per year) | Vendor comparison | 2026 | Wärtsilä | [vendor-claim] |

## 4. Used and refurbished units

| Item | Value | Basis / scope | Date | Source | Label |
|---|---|---|---|---|---|
| Well-maintained used units | $1.5–1.7 million/MW | Scope (bare unit vs package) not stated | 11/2026 | Origin Partners (buys equipment for data-center developers), quoted in Reuters 11/2026 | [broker] |
| Refurbished units | about $1.3 million/MW | Scope not stated | 11/2026 | Origin Partners, Reuters 11/2026 | [broker] |
| Aeroderivative resale | "between $1 million and $1.5 million per megawatt" | Scope not stated; an interviewer's remark, hearsay | 01/2026 | In Practise, "FTAI Aviation: Aeroderivative Gas Turbine Competition" (interview 13 Jan 2026, published 26 Jan 2026) | [unverified] |
| Combined public range for used aeros (as used in the capstone) | roughly $1.0–1.7 million/MW | One broker plus one interview remark; scope unclear | 2026 | Origin Partners + In Practise, as combined in course synthesis | [course-synthesis] |
| Two used 14.5 MW Solar Turbines units | $12.5 million total, about $430,000/MW (about $0.43M/MW) | Sale price; scope not stated | 11/2026 | ReflowX marketplace, Reuters 11/2026 | [broker] |
| PREPA purchase of 14 TM2500 turbine-generator units (10 San Juan, 4 Palo Seco), "each rated at approximately 25 MW" | $306,598,756.47 aggregate; FEMA funding up to 90% | Installed, connected, nearly new, emergency-deployed, includes "related equipment" (balance of plant): not a bare-unit price | closed 03/2024 | Puerto Rico Energy Bureau, Resolution and Order, Case MI2024-0005, Aug 2026; Cleary Gottlieb client note, 19 Mar 2024 | [permit] |
| Same, per unit | about $21.9 million per unit, about $880/kW at the stated 25 MW (headline rounding: $306.6M total, roughly $22M per unit) | Derived | 11/2026 | course research note H2 §4 [DERIVED] | [course-synthesis] |
| Market direction statement | prices for new, used and refurbished equipment "had risen significantly" over the previous two years | Statement | 11/2026 | Tennessee Valley Authority, via Reuters 11/2026 | [trade-press] |
| Market behaviour | some NRECA members turning to refurbished turbines | Statement | 11/2026 | NRECA, via Reuters 11/2026 | [trade-press] |
| Old unit needing complete overhaul | "very limited residual value"; not even usable as a source of spare parts | Siemens SGT-500, Spain | date not confirmed | SGT-500 assessment report (search summary only) | [unverified] |

Notes:
- Reuters itself says these are "equipment-market indications from different sources, not matched bids for identical machines", and that prices "can vary much more widely for smaller units".
- Broker listings show hours, starts, overhaul year and hours to next major, but rarely prices (examples in [cases/transactions-and-offers](../cases/transactions-and-offers.md#listings-and-offer-patterns)).
- Reconciliation of the used figures against new-equipment benchmarks: see [concepts/value-and-pricing](../concepts/value-and-pricing.md#normalising-a-price).

## 5. Overhaul, repair and refurbishment costs

| Engine / scope | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| LM2500(+) hot section overhaul | €550k – €1.2M; interval 3–4 years | Indicative project cost; no price year | 01/2025 | VBR 01/2025 | [vendor-claim] |
| LM2500(+) major overhaul | €1.8M – €2.5M; interval 6–8 years | Same | 01/2025 | VBR 01/2025 | [vendor-claim] |
| LM6000 hot section overhaul | €1.3M – €2.2M; interval 3–4 years | Same | 01/2025 | VBR 01/2025 | [vendor-claim] |
| LM6000 major overhaul | €3.5M – €4.5M; interval 6–8 years | Same | 01/2025 | VBR 01/2025 | [vendor-claim] |
| Aero airfoils (blades, vanes, shrouds), "over 3,000" in the flow path | "multi-million U.S. dollars" in total | Parts | 2026 | GE Vernova aero repair & maintenance page | [OEM] |
| LM6000PC HPT and LPT repair instead of replacement | about 80% savings; $600k–$1.2M of lease-engine cost avoided | Single project, 2022 | 2022 (published 2022/2024) | ProEnergy case study "Northern US 2022 LM6000 HPT and LPT Repairs Save 1.2M" (search summary only) | [vendor-claim] |
| Component repair vs replacement | repairs at 25–30% of replacement cost | Advertising claim | 02/2025 | Liburdi, in Combined Cycle Journal issue 81 (aero O&M focus), p.90 | [vendor-claim] |
| 7FA-class major overhaul | about $4–8 million parts and labour, plus 10–15% contingency | Vendor content | 2025–26 | vendor content (search summary only) | [vendor-claim] |
| Heavy-duty major overhaul | $2–18 million depending on class and findings | Vendor content | 2025–26 | vendor content (search summary only) | [vendor-claim] |
| Repair of a set of 7FA hot-gas-path parts | about $1.5 million | Article | 2025–26 | Sulzer-related article (search summary only) | [unverified] |
| OEM end-of-life assessment ending in a new rotor | about $25 million | Article | 2025–26 | Sulzer-related article (search summary only) | [unverified] |
| Offshore DLE vs SAC, extra major-overhaul cost | up to £300,000 more per major overhaul, roughly every 24,000 fired hours | UK offshore fleet experience (advocacy document against DLE as BAT) | 02/2015 | Performance Improvements (PI) Ltd for Oil & Gas UK, "Offshore Gas Turbines and Dry Low NOx Burners", Technical Note ENV002 Rev 1, 02/2015, p.13–14 | [independent] |
| Large-frame major, as stated for trading | "several million dollars, varies by unit" | Usage rule for low-confidence figures | 11/2026 | course research note H2 §7 | [course-synthesis] |

Turnaround times for these shop visits: [data/lead-times](lead-times.md#7-service-and-overhaul-turnaround). Intervals: [concepts/maintenance-and-life](../concepts/maintenance-and-life.md) and [models/ge-lm6000](../models/ge-lm6000.md#maintenance-and-life).

## 6. Electrical equipment prices

| Item | Change | Period | Date | Source | Label |
|---|---|---|---|---|---|
| Generator step-up transformers (GSU) | prices +45% | since 2019 | 01/2026 | POWER, "Transformers in 2026: Shortage, Scramble, or Self-Inflicted Crisis?", 2 Jan 2026, citing Wood Mackenzie | [analyst] |
| Power transformers | prices +77% | since 2019 | 01/2026 | POWER, 2 Jan 2026, citing Wood Mackenzie | [analyst] |
| GSU demand | +274% | 2019–2025 | 08/2025 | EEPower, 27 Aug 2025, citing Wood Mackenzie | [analyst] |
| Power transformer demand | +116%; projected 30% supply deficit in 2025 | 2019–2025 | 08/2025 | EEPower 2025; POWER 2026, citing Wood Mackenzie | [analyst] |
| Medium-voltage circuit breakers | prices +47% | since 2021 | 01/2026 | POWER, 2 Jan 2026, citing Wood Mackenzie / ACP Sep 2025 | [analyst] |
| Medium-voltage switchgear | prices +50% | since 2021 | 01/2026 | same | [analyst] |
| Transformer import tariffs | up to 50% on some imports; expanded Section 232 steel and aluminium duties | — | 01/2026 | POWER, 2 Jan 2026 | [trade-press] |
| GE packaged TM2500 substation (2 × 42 MVA GSU containers) | claims site installation cost cut by "up to 50%" | Marketing claim | 2014 | GE eBOP brochure, 2014 | [OEM-old] |
| Generator (30–60 MVA) price | no public figure found | — | 11/2026 | course research note H3 | [course-synthesis] |

## 7. Slots, rentals and financial events

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Slot reservation fee paid to GE Vernova by LG&E/KU (Kentucky) | $25 million, to hold a turbine for a 2030 commercial operation date | Reservation fee, not a turbine price | 09/2025 | LG&E/KU direct testimony, Kentucky PSC Case No. 2025-00045, cited in GridLab 09/2025 | [permit] |
| Secondary-market slot assignment | 16% above fixed price (46% all-in) | One slot assignment | 09/2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| SoftBank turbine writedown | $3.7 billion (¥597.2 bn) charge in the quarter to 30 Sep 2026 | Cancelled surplus reservations | 11/2026 | Beinsure, 12 Nov 2026; Panabee citing WSJ, 11 Nov 2026 | [trade-press] |
| SoftBank advance payments for US power equipment | $9.48 bn cumulative | — | 11/2026 | same | [trade-press] |
| SoftBank conditional rebate rights | up to $2.1 bn on future purchases | — | 11/2026 | same | [trade-press] |
| Bergen Engines sale (Rolls-Royce to Langley Holdings) | enterprise value €63 million | Company sale, completed 31 Dec 2021 | 01/2022 | Rolls-Royce press release, 4 Jan 2022 (index only) | [OEM] |
| Siemens Energy new 20-year service contracts | margins about 5 percentage points higher than before | — | 11/2026 | Utility Dive, 17 Nov 2026; Turbomachinery Magazine, 13 Nov 2026 | [trade-press] |
| Mobile turbine rental rates | none published; "rental rates are negotiated and not published" | Gap | 11/2026 | course research note H2 §6 | [course-synthesis] |
| Industrial gas turbine rental margins | "remain far higher" than diesel genset rental | Statement | 03/2025 | New APR Energy CEO, Construction Briefing, 26 Mar 2025 | [broker] |
| "$250/kW monthly" | data center space rent, not power rental: do not use as a rental rate | — | — | Tetra Tech, flagged in course research note H2 §6 | [course-synthesis] |
| PREPA TM2500 fleet O&M | about $17 million a year for 14 units | Budget | 08/2026 | Puerto Rico Energy Bureau, Case MI2024-0005 | [permit] |

## 8. What performance, time and emissions are worth (money references)

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Liquidated damages, output | $785 per kW short | 3 × LM6000PD-SPRINT DLE, Caleta Cruz, Peru | 09/2008 | GE–Empresa Eléctrica Nueva Esperanza "Contract for Sale of Equipment and Services", SEC Exhibit 10.11, 26 Sep 2008, Art. 10 | [OEM-old] |
| Liquidated damages, heat rate | $13,550 per Btu/kWh above guarantee | same | 09/2008 | same | [OEM-old] |
| Minimum performance guarantees | 95% of output and 105% of heat rate | same | 09/2008 | same | [OEM-old] |
| Fuel share of plant operating budget | typically 50–80% | General | 2024 | GE Vernova, "Gas to Power: The Art of the Possible" aero fuel-flexibility white paper (GEA34108), 2024, p.16 | [OEM] |
| Value of $1/MMBtu fuel saving, LM2500 at 8,000 h | about $2.1 million a year | GE estimate | 2024 | same | [OEM] |
| Fixed plus variable O&M, F-class CC | about $37–38 per kW per year | 2011 basis | 09/2016 | UKERC/ETI review, p.36 | [independent] |
| LCOE of a 450 MW-class combined cycle, baseline vs 5 vol% hydrogen blend | 46.35 vs 46.97 USD/MWh (baseline lowest; the thesis abstract wrongly says the blend is lowest) | Modelled, thesis case | 10/2023 | I W. Sudiasa, "Modification of combined cycle power plant to reduce CO2 footprint", MSc thesis, KTH, 10/2023, p.41, p.49 | [independent] |
| Start cost, capital and maintenance per MW of capacity | hot start: $19 (aero), $32 (large frame SC), $35 (CC); cold start: $32, $103, $79; cold start about 1.5–3× a hot start | Per start | 09/2016 | UKERC/ETI review, p.37 Table 4 | [independent] |
| Data-center contracted revenue | $9.7M/MW-year (IREN–Microsoft) to $20–25M/MW-year (Nebius deals) | Public contract disclosures | 09/2026 | Modo Energy, 10 Sep 2026 | [analyst] |
| On-site power cost vs compute revenue | about 5–13% of revenue at $125/MWh; premium over grid power about 2–6% of revenue | Illustrative | 09/2026 | Modo Energy, 10 Sep 2026 | [analyst] |
| Cost of a 12-month delay, 500 MW data center | about EUR 1.1 billion of lost revenue, at colocation leases above EUR 180/kW/month | Vendor estimate | 11/2026 | Wärtsilä, "Power solutions for AI" study, 2026 | [vendor-claim] |
| On-site primary power share of a fully fitted data center's capex | "only 5-10%" | Vendor estimate | 11/2026 | same | [vendor-claim] |
| Inference revenue | "$100B per GW per year" (aggressive; prefer Modo's $10–25M per MW-year) | Analyst estimate | 09/2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Upgrading Mariposa's four LM6000PC to PF with 15 ppm DLN | +$1.5 M per turbine; about $25,000/ton NOx vs the $17,500/ton BACT threshold | Applicant's position | 10/2010 | Mariposa response to comments, CEC TN 58850, p.6–7, p.12, p.14 | [permit] |
| Tightening SCR from 2.5 to 2.3 ppm | $500k for 12–15% more catalyst volume, +1 inch w.c. back-pressure, about $151,000/ton | same | 10/2010 | same, p.8, p.16 | [permit] |
| 1-hr 2.0 ppm CO limit (rejected) | $42,500 per ton CO | BAAQMD analysis | 11/2010 | Mariposa FDOC, BAAQMD App. 20737, Nov 2010, p.50–53 | [permit] |
| Orange Grove construction-era offsets | Carl Moyer funding at $16,000/ton | NOx 6.86, PM10 3.76, SOx 0.40, VOC 1.70 tpy | 08/2021 | Orange Grove petition for amendment (CEC 08-AFC-04C, TN 239305), Aug 2021, p.33–34 | [permit] |
| US permit examples, extra-control cost-effectiveness | SCR about $13,866–$50,602/ton NOx; SCONOx $18,403–$48,663/ton; CatOx $2,634–$15,000/ton CO | 1999–2003 permits | 2013 | British Columbia government turbine emissions report (SNC-Lavalin), p.21 | [gov] |
| Texas standard air permit fee, 560 MW Bloom fuel-cell plant | $900; application 19 Dec 2025 to authorization 14 Jan 2026 | — | 09/2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Private gas lateral extension, 31 miles | $120 million budgeted by one developer | Texas | 09/2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |

## Conflicts and gaps

- **Used vs new benchmarks [CONFLICT].** Origin Partners' used $1.5–1.7M/MW is above EIA's whole installed aero plant ($1,606/kW, 2023$) and above Woodmac's forecast new-turbine average ($600/kW). Likely causes: (1) scope: broker figures may cover a complete packaged genset with generator and controls; (2) scarcity premium: a unit shipping this year saves 3–6 years of waiting for a data center earning $10–25M/MW-year; (3) size: small units vary widely (ReflowX $430k/MW). Trust: none of these is a quote; use as a wide, dated range with scope stated (course research note H2 §4, §10) [course-synthesis].
- **EIA vs market [CONFLICT].** EIA's $836/kW (H-class SC) and $1,606/kW (aero SC) are pre-surge; S&P sources put a new GE H-class CC at about $2,400/kW (05/2025) and BNEF at $2,157/kW average (2025). Trust the recent figures for today; use EIA only as a 2023 baseline and for the aero vs frame ratio (aero about twice frame per kW).
- **Scope conflicts.** Woodmac $600/kW is turbine-only; EIA/GridLab/BNEF are whole plant; Origin Partners has no stated scope; PREPA includes balance of plant and installation.
- **Overhaul costs.** VBR's table is undated marketing with no price year; its year-based intervals assume a particular duty. Frame overhaul figures are search-summary vendor content. Treat both as orders of magnitude.
- **Hearsay.** The In Practise $1–1.5M/MW is an interviewer's remark, not a broker quote.
- **Search-summary-only figures** (S&P, Power Engineering, USP&E, Thunder Said, ProEnergy PDF, Sulzer article) are lower confidence; pages blocked download.
- **Gaps.** No public used-turbine price index; no public mobile-turbine rental rate ($/kW-month or $/MWh); no public frequency-conversion cost; no public dismantling or shipping cost benchmark; no dated public price for a 30–60 MVA generator; no authoritative 2025–26 recip $/kW benchmark; no price disclosed for the APR fleet deal, the Fermi America lease, the Crusoe orders or the slot cancellations' resale.
