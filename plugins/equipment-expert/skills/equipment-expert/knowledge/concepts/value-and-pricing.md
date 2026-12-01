---
id: concepts/value-and-pricing
title: Value and pricing of used power-generation equipment
type: concept
covers: [value drivers, price view, valuation waterfall, normalising price, scope basis, $/kW, $/MW, remaining life adjustment, next shop visit, overhaul cost deduction, completeness, GSU value, emissions configuration value, DLE SCR value, 60 Hz value, location value, documentation value, OEM support, orphan models, warranty transfer, availability premium, sanity check against public signals]
as_of: 2026-11
related: [data/prices, data/lead-times, concepts/market-2024-2026, concepts/maintenance-and-life, concepts/packages-and-scope, concepts/emissions, concepts/frequency-conversion, concepts/records-and-inspections, concepts/condition-and-storage, cases/transactions-and-offers, checklists/offer-screening]
---

# Value and pricing

## Key facts

- There is **no public price index** for used turbines; most sales are private and brokered; published data points disagree by a factor of three or more — course research note H2 §4, 11/2026 [course-synthesis].
- Public signals, 11/2026: new turbines **$2–2.5M/MW** (Aurora, [analyst]); well-maintained used **$1.5–1.7M/MW** and refurbished about **$1.3M/MW** (Origin Partners, [broker]); a pair of used 14.5 MW Solar units about **$0.43M/MW** (ReflowX, [broker]); scope not stated for any — Reuters, 11/2026. See [data/prices](../data/prices.md#4-used-and-refurbished-units).
- One public deal: PREPA bought **14 installed TM2500s** with balance of plant for **$306,598,756.47** (about **$21.9M per unit**, about **$880/kW** at 25 MW each), closed 03/2024 — Puerto Rico Energy Bureau, Case MI2024-0005 [permit].
- **Remaining life is the biggest single driver:** a unit due for a shop visit is worth a fresh one minus that bill [course-synthesis].
- LM6000 shop-visit costs: hot section **€1.3–2.2M**, major **€3.5–4.5M**; LM2500(+) hot section **€550k–€1.2M**, major **€1.8–2.5M** — VBR Turbine Partners table, 01/2025, no price year [vendor-claim].
- LM intervals: hot section about **25,000 h**, overhaul about **48,000 h**, **halved on diesel** — GE Vernova at WTUI 2025, via Combined Cycle Journal 2025 [trade-press]; VBR gives LM6000 **25,000–30,000 h** and **50,000–60,000 h** [vendor-claim].
- Missing electrical scope costs time as much as money: GSU about **144 weeks**, switchgear about **44 weeks** — Wood Mackenzie, Q2 2025 [analyst]. A GSU can take longer to get than the turbine.
- The US buyer baseline is **DLE + SCR + CO catalyst** — the EIA reference aero plant assumes it (EIA/Sargent & Lundy, 01/2024) [gov]. Recent permits land at **2–2.5 ppm** NOx, which needs an SCR.
- **60 Hz** is a gate for US, Canadian and Mexican buyers; no public figure exists for conversion cost: "a conversion adds cost and time, and varies by unit" — course research note H2 §5.5 [course-synthesis].
- Popular, supported fleets (LM6000, LM2500, TM2500, SGT-800, Solar Titan/Taurus, 7FA/7EA) are easier to resell, service and finance; orphan models (e.g. LM5000, no longer supported as an integral unit) are worth far less — course research note H2 §5.6; Combined Cycle Journal issue 81, 02/2025, p.26 [trade-press].
- A unit needing a complete overhaul can have "very limited residual value", not even as spare parts (Siemens SGT-500 assessment, Spain; search summary) [unverified].
- Documentation is a price driver: OEM factory test, as-builts, full service/overhaul history, logbooks, borescope reports; no mandatory disclosure standard exists, so the buyer carries the diligence burden — USP&E buyer guide (search summary) [broker].
- Location: a unit already in North America, or installed and connected, can be worth more than a cheaper unit overseas; there is **no public dismantling or shipping cost benchmark** [course-synthesis].
- Every price needs **a date and a scope**; it is a view, not a quote [course-synthesis].

## How it works

### Why two units with the same name differ by millions

Value is the buyer's avoided cost and avoided delay. Two identical LM6000s, same frequency and combustor:

| | Unit A | Unit B |
|---|---|---|
| Maintenance position | just out of a major overhaul | due for its major |
| Bill the buyer inherits | none soon | major at about €3.5–4.5M (VBR, 01/2025, indicative) |
| Electrical scope | GSU and switchgear included | by others: GSU ≈144 weeks (Wood Mackenzie, Q2 2025) |
| Value | clearly higher | fresh-unit value minus the major, minus the delay cost of a missing GSU |

[illustrative] Composite example; figures as sourced.

### Value drivers, in order of weight

Course synthesis ranking (course research note H2 §5), for a typical data-center or utility buyer in the US, 2026:

**Gates (pass/fail before any price talk).** Any one can make an offer worthless to a given buyer:
1. **Frequency** — 60 Hz for North American buyers. A 50 Hz direct-drive frame cannot practically serve a 60 Hz grid; geared units and some aeros can convert, at unpublished cost and time. See [concepts/frequency-conversion](frequency-conversion.md).
2. **Combustor and emissions fit** — can it meet the buyer's permit (2–2.5 ppm NOx needs SCR; DLE holds low emissions only above roughly half load)? See [concepts/emissions](emissions.md).
3. **Electrical scope** — GSU, switchgear and generator breaker in or out; lead times can sink a delivery date. See [concepts/generators-switchgear-gsu](generators-switchgear-gsu.md).

**Weighted drivers (move price within a buyer's acceptable set):**
1. **Market and availability** — how soon it can run at the buyer's site. New lead times of 3–6 years make "available now, in North America, documented" the premium. See [concepts/market-2024-2026](market-2024-2026.md).
2. **Remaining life** — distance to the next hot section/HGP and major, hours and starts, LLP cycles, trips, fuel history. Value is high just after a shop visit and low just before one.
3. **Completeness** — generator, gearbox (where fitted), enclosure, controls, fuel and lube skids, inlet and exhaust, step-up transformer, emissions kit. Each missing piece is a new long-lead purchase for the buyer. See [concepts/packages-and-scope](packages-and-scope.md).
4. **Emissions configuration** — DLE, or SCR + CO catalyst, is worth more where permits demand low NOx. Choices carry real money: in 2010 upgrading Mariposa's four LM6000PC to PF DLE would have cost about **$1.5M more per turbine** (applicant's figure, CEC docket TN 58850, 10/2010) [permit].
5. **Documentation** — the full file sells for more and sells faster; priority-list buyers accept used units "if documented". Missing logbooks or hours that don't add up are reasons to walk away whatever the price.
6. **Model, vintage and OEM support** — big supported fleets resell, service and finance easily; orphans become repair projects. Bigger, newer machines are "more suited to eventually become a merchant grid asset" because lower running costs help them keep value (Capstone's Jack Painter, Pipeline & Gas Journal, 09/2026) [analyst].
7. **Location and logistics** — dismantle → pack → ship → import → re-package → re-permit takes months; installed and connected is worth more (PREPA paid in part for "in place and running").
8. **Fuel history** — diesel firing halves LM maintenance intervals, so a unit that ran mostly on liquid fuel should sell for less than one that ran on gas.
9. **Warranty and service agreements** — remaining OEM warranty, LTSA/CSA terms and whether they transfer; a CSA written for an old duty cycle can be costly to a new owner (Combined Cycle Journal, "Due diligence 'gotchas'", c. 2016–2019) [trade-press].

Put together: a complete, low-NOx, 60 Hz package with service support and a full file is the easiest unit to sell in the US. Data-center buyers pay most for certainty: a documented, complete unit they can have running soon [course-synthesis].

### Remaining-life adjustment

Rule: **price of a due unit ≈ price of a fresh unit − cost of the next shop visit** (course synthesis); add value for a fresh overhaul. Mechanics:

1. Place the unit on its maintenance track (fired hours and starts since new and since the last hot section/HGP and major; factored hours on frames). Canonical intervals: [concepts/maintenance-and-life](maintenance-and-life.md), [data/maintenance-intervals](../data/maintenance-intervals.md).
2. Identify the next shop visit and its cost range:

| Engine | Next visit | Interval | Indicative cost | Source | Label |
|---|---|---|---|---|---|
| LM6000 | hot section | 25,000–30,000 h (VBR); ~25,000 h (GE Vernova) | €1.3–2.2M | VBR 01/2025; CCJ 2025 | [vendor-claim] |
| LM6000 | major overhaul | 50,000–60,000 h (VBR); ~48,000 h (GE Vernova) | €3.5–4.5M | same | [vendor-claim] |
| LM2500(+) | hot section | VBR year-based: 3–4 years | €550k–€1.2M | VBR 01/2025 | [vendor-claim] |
| LM2500(+) | major overhaul | VBR year-based: 6–8 years | €1.8–2.5M | VBR 01/2025 | [vendor-claim] |
| 7FA class | major | per factored hours/starts | about $4–8M + 10–15% contingency; $2–18M range by class and findings | vendor content, search summary | [vendor-claim] |
| Large frame | major | weeks on site | "several million dollars, varies by unit" | course research note H2 §7 | [course-synthesis] |

3. Adjust for things that pull the next visit closer: diesel hours (intervals halved), SPRINT erosion of stage-0 LPC blades (seen at ~55,000 h TSN on LM6000), trips (on a 2010 GE LM6000 document, one trip consumes **2.67** normal cycles on the HPT stage-2 disk, which has a **6,200-cycle** limit [OEM-old]), peak firing. Aero LLPs are scrapped at their cycle limit however good they look; ask for the LLP sheet.
4. Scope of the visit swings the bill by millions (inspect vs repair vs replace airfoils; GE says airfoils total "multi-million U.S. dollars" across over 3,000 parts). Repair-instead-of-replace can save about 80% (ProEnergy single-project claim, 2022) [vendor-claim].
5. An engine sold "as removed" has no workscope: treat as unknown condition and price it that way.
6. At the far end, a unit needing a complete overhaul may be worth very little (SGT-500 assessment) [unverified].

### Building a price view (the waterfall)

1. **Start from a reference:** a recent comparable sale or offer, same scope, dated. If none, use the public signals as a sanity band only.
2. **Down:** next shop visit if due (e.g. LM6000 major €3.5–4.5M); missing scope (GSU, switchgear, controls, emissions kit) priced by separate quotes and by delay; 50 Hz for a US buyer; overseas location (dismantle, ship, import, re-package, re-permit: get a rigging/logistics quote); storage without a preservation log (budget opening inspections); open service bulletins; diesel history.
3. **Up:** fresh overhaul; DLE + SCR + CO catalyst included; full documents; available now in North America; transferable warranty/service agreement.
4. **Result:** a price range with a date, checked against the public signals. It is a view, not a quote; update it as the market moves.

Worked end to end on two LM6000 PD SPRINT units: [cases/transactions-and-offers](../cases/transactions-and-offers.md#the-capstone-offer-worked-end-to-end).

### Normalising a price

Before comparing any two prices, put them on the same basis:

| Dimension | Variants met in the inputs | Example |
|---|---|---|
| Scope | bare turbine/engine; turbine + generator package; equipment incl. emissions kit; EPC/overnight plant; all-in (fuel, pipelines) | Woodmac $600/kW (turbine only) vs EIA $1,606/kW (whole aero plant, 2023$) vs PREPA $880/kW (installed units incl. balance of plant) |
| Date and cycle | pre-surge (2023$) vs 2025–26 | EIA H-class SC $836/kW (2023$) vs new H-class CC ~$2,400/kW (S&P, 05/2025) |
| MW basis | ISO vs site; nameplate vs net; shaft vs electrical; 50 vs 60 Hz rating; with or without SPRINT | PREPA "approx. 25 MW" and Fermi 22.5 MW per TM2500 vs GE 34–37 MW ISO; Titan 350 38 MWe vs 39 MW shaft |
| Currency | € (overhaul table) vs $ (market signals) | no exchange rate in the inputs: keep currencies separate |
| Condition | new / refurbished / well-maintained used / due for overhaul / as removed | Origin Partners: used $1.5–1.7M/MW vs refurbished ~$1.3M/MW |
| Size | small units vary far more | ReflowX 2 × 14.5 MW Solar at ~$0.43M/MW |
| Location and state | installed and running vs crated vs overseas | PREPA bought units in place and running |
| Who says it | transaction, broker indication, analyst, interview remark | In Practise $1–1.5M/MW is an interviewer's remark |

Reconciling the used-price paradox: Origin Partners' used $1.5–1.7M/MW exceeds EIA's whole installed aero plant cost ($1,606/kW, 2023$) and Woodmac's new-turbine average ($600/kW). Likely explanations: scope (packaged genset with generator and controls), scarcity premium (a unit shipping this year saves 3–6 years for a data center earning $10–25M/MW-year), and size dispersion (course research note H2 §4) [course-synthesis].

### The value of performance numbers

Performance differences have prices. In GE's 2008 contract for three LM6000PD-SPRINT DLE units at Caleta Cruz, Peru, liquidated damages were **$785 per kW short** and **$13,550 per Btu/kWh** over the guaranteed heat rate (guarantee 47,925 kW and 8,355 Btu/kWh at 89.8 °F ambient, inlet chilled to 46 °F, 120 ft; minimum guarantees 95% of output and 105% of heat rate) — GE contract, SEC Exhibit 10.11, 09/2008 [OEM-old]. Fuel is typically 50–80% of a plant's operating budget; saving $1/MMBtu on an LM2500 running 8,000 h is worth about $2.1M a year — GE Vernova fuel-flexibility white paper, 2024 [OEM]. Use these to price heat-rate or output shortfalls between two offers.

## Figures

All price figures with full sourcing are in [data/prices](../data/prices.md); lead times in [data/lead-times](../data/lead-times.md). Summary of the numbers most used in a price view:

| Signal | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| New turbines | $2–2.5M/MW | scope not stated | 11/2026 | Aurora via Reuters | [analyst] |
| New turbine average forecast | $600/kW by end-2027, +195% since 2019 | turbine only | 04/2026 | Wood Mackenzie PR | [analyst] |
| Used, well maintained | $1.5–1.7M/MW | scope not stated | 11/2026 | Origin Partners via Reuters | [broker] |
| Refurbished | ~$1.3M/MW | scope not stated | 11/2026 | Origin Partners via Reuters | [broker] |
| Aero resale | $1–1.5M/MW | interviewer remark | 01/2026 | In Practise | [unverified] |
| 2 × 14.5 MW Solar, used | $12.5M total, ~$430,000/MW | sale | 11/2026 | ReflowX via Reuters | [broker] |
| PREPA 14 × TM2500 | $306,598,756.47; ~$21.9M/unit; ~$880/kW at 25 MW | installed + BOP, nearly new | 03/2024 | PREB Case MI2024-0005 | [permit] |
| EIA aero SC plant | $1,606/kW | whole plant, 2023$, pre-surge | 01/2024 | EIA/S&L | [gov] |
| EIA H-class SC plant | $836/kW | whole plant, 2023$, pre-surge | 01/2024 | EIA/S&L | [gov] |
| US CC average | $2,157/kW (2025) from <$1,500/kW (2023) | whole plant | 04/2026 | BNEF via Baxtel | [analyst] |
| LM6000 hot section / major | €1.3–2.2M / €3.5–4.5M | project cost, no price year | 01/2025 | VBR | [vendor-claim] |
| GSU / switchgear lead time | ~144 / ~44 weeks | average | Q2 2025 | Wood Mackenzie | [analyst] |
| DC revenue | $9.7M to $20–25M per MW-year | contract disclosures | 09/2026 | Modo Energy | [analyst] |

## What it means for a deal

- **Price remaining life before anything else.** A unit due for a shop visit is worth a fresh one minus that bill, and the bill can run to millions.
- **Check the gates before price:** frequency, combustor/emissions, electrical scope. Each can add or remove millions, or rule out a buyer.
- **Use public signals to sanity-check a price, never to set one.** They are indications from different sources and scopes.
- **Speed is the premium today, and premiums can fade.** Date every price; say what scope it covers.
- **Price missing scope separately, by quote and by lead time.** The SCR and GSU need their own quotes; the GSU's lead time may matter more than its price.
- **Keep unvalued parts out of the number.** An engine with no hours or records stays out of the valuation until documented.
- **Margin comes from certainty.** Data-center buyers pay most for a documented, complete unit they can run soon.

## Traps and red flags

- **A $/MW figure with no scope.** Broker per-MW figures may include generator and controls; EIA figures include the whole plant; Woodmac's are turbine only.
- **A $/MW figure on the wrong MW.** ISO with SPRINT on vs site; nameplate vs net; shaft vs electrical (Titan 350 39 MW shaft vs 38 MWe; SGT-700 36.2 vs 35.2 MW).
- **Anchoring on pre-surge EIA costs** or on old CEC-era plant costs (Pico $155–165M in 2003; Mariposa $185M in 2010): sense of scale only.
- **Converting € overhaul costs to $ with no dated rate.**
- **"Low hours" with no counters**; package hours vs engine hours (one Solar Taurus 65 listing: 80,200 package hours, 2,700 engine hours).
- **"Complete package" with GSU/switchgear "by others".**
- **"Overhauled" with no shop report, depot name or workscope;** "as removed".
- **Missing logbooks or hours that don't reconcile with the controller** — walk away whatever the price.
- **A price far below the public signals with a deposit needed today** — the oldest scam (non-existent inventory).
- **Assuming warranties and service agreements transfer.** Many don't.

## Questions to ask

- What exactly does the price include (engine, generator, gearbox, enclosure, controls, skids, inlet/exhaust, emissions kit, GSU, switchgear, spares, software licences, drawings) and at what delivery point and date?
- On what MW basis is the per-MW price quoted (ISO/site, gross/net, with/without SPRINT, 50/60 Hz)?
- Where is each engine on its track: fired hours, starts and trips since new and since last hot section/HGP and major; LLP sheet; hours on liquid fuel; SPRINT hours?
- Who did the last overhaul (OEM depot, independent shop), and what was the workscope? Is there a shop report?
- Which warranties, LTSA/CSA or service agreements exist, and do they transfer?
- Where is it, installed or crated, and what are weights, dimensions and the export route?
- What is the price basis, and can our independent inspector visit and witness a run test?

## Conflicts and gaps

- **Used-price signals disagree** (×3 or more): $0.43M/MW (ReflowX small units) to $1.5–1.7M/MW (Origin Partners); none states scope. Trust ranking: transactions with documents (PREPA) > broker indications > interview remarks; none is a quote.
- **LM intervals:** VBR 25,000–30,000 h / 50,000–60,000 h [vendor-claim] vs GE Vernova ~25,000 h / ~48,000 h (CCJ 2025) vs Baker Hughes LM6000PF 25,000 / 50,000 h (Baker Hughes LM6000PF overview 2021/2025 [OEM]; sometimes mislabelled "LM2500-class"). WTUI 2025 users argued 25,000 h is treated as a planning certainty when parts sometimes fall short. Use as typical, not guaranteed; canonical home [concepts/maintenance-and-life](maintenance-and-life.md).
- **VBR's year-based intervals** (3–4 years hot section; 6–8 years major) assume a particular duty; hour-based intervals are more reliable.
- **Overhaul costs** have no price year (VBR) or come from search summaries (frames).
- **Gaps:** no public used-price index; no public frequency-conversion cost; no public dismantling/shipping benchmark; no public rental rates; no public price for a 30–60 MVA generator.

## Sources

- Reuters, "AI developers seek used turbines amid six-year waits", 9 Nov 2026 (via Magica News): Aurora Energy Research, Origin Partners, ReflowX, Wood Mackenzie (Tenorio), TVA, NRECA.
- In Practise, "FTAI Aviation: Aeroderivative Gas Turbine Competition", interview 13 Jan 2026, published 26 Jan 2026.
- Puerto Rico Energy Bureau, Resolution and Order, Case MI2024-0005, Aug 2026; Cleary Gottlieb, "Puerto Rico's P3 Authority in Landmark Acquisition of Power Generation Assets", 19 Mar 2024.
- Wood Mackenzie press release, 1 Apr 2026.
- U.S. EIA / Sargent & Lundy capital cost study (AEO2025), Jan 2024.
- BloombergNEF via Baxtel, 29 Apr 2026; S&P Global (search summaries), 2025–26.
- VBR Turbine Partners, "Hot section and major overhaul process" PDF, Jan 2025; VBR LM6000 page (accessed Nov 2026).
- Combined Cycle Journal, "2025 WTUI Recap: LM Engine Breakout Sessions", 2025; Combined Cycle Journal issue 81 (aero O&M), Feb 2025; Combined Cycle Journal, "Practical plant economics… Due diligence 'gotchas'", c. 2016–2019.
- Wood Mackenzie transformer and switchgear data, Q2 2025, via EEPower (27 Aug 2025) and POWER (2 Jan 2026).
- USP&E, "How to Buy a Used Gas Turbine" (search summary), 2025–26.
- Pipeline & Gas Journal, Sep 2026 (Capstone's Jack Painter).
- GE–Empresa Eléctrica Nueva Esperanza contract for three LM6000PD-SPRINT DLE units, SEC Exhibit 10.11, 26 Sep 2008.
- GE Vernova, "Gas to Power: The Art of the Possible" (GEA34108), 2024.
- GE Power & Water, "LM6000 Engine Session" deck, 2010 (HPT stage-2 disk, trip factor).
- Mariposa Energy response to comments, CEC docket TN 58850, Oct 2010.
- Modo Energy, 10 Sep 2026.
- ProEnergy LM6000 HPT/LPT repair case study, 2022 (search summary); GE Vernova aero repair page, 2026.
- SGT-500 assessment report (search summary), date not confirmed.
