---
id: data/emission-limits
title: Emission limits, permit conditions and achievable levels
type: data
covers: [NOx limits, CO limits, ammonia slip, NSPS KKKK, BACT, California, PSD, Title V, synthetic minor, startup limits, Mariposa, Orange Grove, La Luz, xAI Memphis, DLE ratings, water injection ppm, AP-42, ppm to mg/m3, international limits]
as_of: 2026-09
related: [concepts/emissions, cases/us-peaker-and-cc-plants, cases/data-center-projects, concepts/data-center-power, concepts/fuels]
---

# Emission limits, permit conditions and achievable levels

## How to use

- Turbine concentration limits are in ppmvd (parts per million by volume, dry) corrected to 15% O₂ unless a row says otherwise. Mass limits are lb/hr, lb/event, lb/day or tons per year (tpy, short tons). mg/m³ limits are at 15% O₂.
- A limit means nothing without its **averaging time** (1-hr, clock-hour, rolling 3-hr, daily, annual), **whether it applies per turbine or per facility**, and **its type** (concentration, output-based kg/MWh, or mass cap). Compare headline numbers only after matching these. (BC MoE / SNC-Lavalin regulatory overview, 03/2013 [gov])
- Permit limits are site- and era-specific. Use them as evidence of what a regulator accepted at that plant and date, not as a universal value.
- Section A: regulatory floors and tests. Section B: real plant permits. Section C: startup/shutdown/commissioning. Section D: what each technology or model achieves before and after controls. Section E: factors and conversions. Concepts behind the numbers: [concepts/emissions](../concepts/emissions.md). Plant profiles: [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md). Data-center permits: [cases/data-center-projects](../cases/data-center-projects.md).

## A. Regulatory limits and thresholds

### A1. United States, federal

| Rule | Limit | Basis / scope | Date | Source | Label |
|---|---|---|---|---|---|
| NSPS 40 CFR 60 Subpart KKKK, new gas turbines | 42 ppm NOx (electric) / 100 ppm (mechanical drive) | heat input <50 MMBtu/h at peak load | 2006 rule, revised 2012 | BC MoE / SNC-Lavalin report, 03/2013, p.27–28 | [gov] |
| NSPS KKKK | 25 ppm NOx | 50–850 MMBtu/h | as above | same | [gov] |
| NSPS KKKK | 15 ppm NOx | >850 MMBtu/h | as above | same | [gov] |
| NSPS KKKK | 150 ppm NOx | units below 75% of peak load, north of the Arctic Circle, below 0 °F, or offshore modified/reconstructed | as above | same, p.28 | [gov] |
| NSPS KKKK, SO₂ | 0.90 lb/MWh, or fuel-sulfur option 0.060 lb SO₂/MMBtu | — | as above | same, p.28 | [gov] |
| NSPS KKKK (as applied at Mariposa) | 25 ppm or 1.2 lb/MWh NOx | — | 2010 | Mariposa FDOC, BAAQMD, 11/2010, p.81, p.83 | [permit] |
| Federal HAP rule for new turbines | expressed through CO and CO oxidation catalysts (CO is the HAP surrogate) | new turbines | 2003 | BC MoE report, 03/2013, p.35 | [gov] |
| NSPS TTTT (CO₂) as applied at La Luz | <160 lb CO₂/MMBtu fuel | — | 2022 | La Luz Title V application, NMED, 02/2022, p.91 | [permit] |
| EPA turbine rule | 5 ppm NOx floor for new large base-load turbines, so SCR "from day one"; any turbine ≥10 MMBtu/h falls under a federal emission standard | analyst reading; rule text not read | 01/2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Same rule, other readings | turbines leave the "stationary" definition only if they qualify as nonroad engines and are certified to future nonroad standards that do not yet exist; SELC says EPA confirmed large turbines need permits | search summaries only | 01/2026 | Clark Hill, 2026; SELC press release, 15 Jan 2026 | [unverified] |
| Major-source review (PSD), simple cycle | potential to emit (PTE) >250 t/yr of any pollutant | attainment areas | as of 2026 | SemiAnalysis summary of 40 CFR 52.21, 51.165, 70.2, 10 Sep 2026 | [analyst] |
| PSD, combined cycle ("steam electric") | PTE >100 t/yr | — | as of 2026 | same | [analyst] |
| Title V operating permit | PTE >100 t/yr; 5-year term | — | as of 2026 | same | [analyst] |
| Ozone non-attainment NOx/VOC thresholds | 100, 50, 25 or 10 t/yr; offsets 1.1–1.5 to 1 | Dallas, Houston 25 t; Chicago, Salt Lake City, Las Vegas 50 t; Northern Virginia, Phoenix 100 t | as of 2026 | same | [analyst] |
| PSD procedure | BACT, modelling, usually a year of monitoring data, ≥30 days public comment; decision required within a year of a complete application | — | as of 2026 | same | [analyst] |
| Illustrative tonnage arithmetic | 0.10 g/kWh controlled NOx × 250 MW × 8,760 h ≈ 241 short tons/yr; 250 t line reached at ~259 MW | illustrative | 2026 | same | [analyst] |
| Non-emergency recip engine use for data centers | allowed, subject to existing 100-hour annual limit for non-emergency operation | EPA guidance summary | 2026 | Columbia Sabin Center summary | [unverified] |
| Acid Rain Program | does not apply to "islanded" plants that neither sell electricity nor report to DOE; connecting later may bring a plant under it | — | 07/2026 | US EPA press release, 27 Jul 2026 | [gov] |
| Texas standard permit example | 560 MW Bloom fuel-cell plant: application 19 Dec 2025, authorization 14 Jan 2026, $900 fee | — | 2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |

### A2. California and districts

| Rule / test | Limit | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| California BACT, new combined cycle | 2 ppm NOx | ppmvd @15% O₂ | as of 2013 | BC MoE report, 03/2013, p.56 | [gov] |
| California BACT, new simple cycle | 2.5 ppm NOx | ppmvd @15% O₂ | as of 2013 | same | [gov] |
| California permitted examples (GE 7FA, LM6000, Westinghouse 501F) | 1.5–2.5 ppm NOx, 2–6 ppm CO | SCR + oxidation catalyst | 1999–2013 | same, p.37–39 | [gov] |
| SCAQMD Rule 1134 | 9 ppm × EFF/25% | output-scaled | — | same, p.26–27 | [gov] |
| San Diego APCD Rule 69.3 | 42 ppm | — | — | same | [gov] |
| Kern Rule 425 | listed, value not given | — | — | same | [gov] |
| BAAQMD Reg 9-9 | 9 ppm NOx | — | 2010 | Mariposa FDOC, 11/2010, p.81, p.83 | [permit] |
| BAAQMD BACT trigger | each source/pollutant emitting ≥10 lb on the highest day | "BACT 2" = achieved in practice; "BACT 1" = technologically feasible and cost-effective | 2010 | Mariposa FDOC, p.29, p.37 | [permit] |
| BAAQMD cost-effectiveness guideline | $17,500/ton | used to judge BACT options | 2010 | Mariposa FDOC p.54–56; Mariposa RTC, CEC docket 09-AFC-3, 10/2010, p.6–7 | [permit] |
| BAAQMD offsets | NOx and POC offsets above 10 tpy, at 1.15:1 above 35 tpy; PM10 and SO₂ above 100 tpy | — | 2010 | Mariposa FDOC, p.30–31, p.75 | [permit] |
| California ammonia slip | 5 ppm | per turbine | 2010–2021 | Mariposa FDOC p.96; Orange Grove PTO, SDAPCD, in CEC petition 08/2021, p.16 | [permit] |
| California Title 20 §2900 "baseload" | ≥60% annual capacity factor = 5,256 h | — | 2010 | Mariposa FDOC, p.19, p.82 | [permit] |

### A3. Other jurisdictions (for context; regulatory snapshot as of 2013–2015)

| Jurisdiction | NOx limit | CO / other | Basis | Source | Label |
|---|---|---|---|---|---|
| British Columbia 1992 criteria | >3–25 MW plant 80 mg/m³; >25 MW 17 mg/m³; >25 MW where SCR inappropriate 48 mg/m³ | CO 80 and 58 mg/m³; CEMS for O₂, NOx, CO, NH₃ above 25 MW | in force 2013 | BC MoE report, 03/2013, p.25, p.40 | [gov] |
| British Columbia proposed | with SCR/SCONOx 5 mg/m³ (high stringency) or 10 mg/m³; without post-combustion 30 or 50 mg/m³; size classes 1 to <4, 4 to <50, ≥50 MW per turbine | CO 57 mg/m³; NH₃ slip 3.5 mg/m³; no SO₂ limit; retrofit review every 5 years; CEMS ≥50 MW and 25–50 MW, PEMS <25 MW in compromised airsheds, none for 1–4 MW | proposal; adoption not stated | same, p.9, p.57–61 | [gov] |
| Alberta 2006 | 0.6 / 0.4 / 0.3 kg NOx/MWh for 0–20 / 20–60 / >60 MW (≈55, 42, 35 mg/m³) | peakers have an annual mass cap; NOx trading Reg. 33/2006; BATEA sets a standard, not a technology | output-based | same, p.25–26, p.31–32 | [gov] |
| Ontario (CCME 1992) | 0.50 / 0.24 / 0.14 kg NOx/GJ output for 0–3 / 3–20 / >20 MW non-peaking (≈137, 73, 49 mg/m³); peaking >3 MW 0.28 kg/GJ (≈83) | CO 50 ppm (57 mg/m³) | output-based | same, p.26, p.34 | [gov] |
| NSW Australia | 70 mg/m³ outside Sydney/Illawarra; "NOx-neutral or BAT" inside | — | — | same, p.27, p.33 | [gov] |
| EU Directive 2001/80/EC (as reported) | 300 mg/m³ (50–500) and 200 mg/m³ (>500), units printed "MWh"; "301 mg/m³" in text | — | doubtful; superseded by IED 2010/75/EU | same, p.28–29, p.56 | [unverified] |
| EU IED / LCP BREF (as reported) | 50 mg/Nm³ NOx | CO 100 mg/Nm³ (p.5, p.14) or 40 mg/Nm³ (p.16) in the same note | 2015 | PI Ltd / Oil & Gas UK Technical Note ENV002 Rev01, 02/2015 | [independent] |
| EU monitoring | continuous SO₂, NOx and dust monitoring at ≥100 MW thermal input; compliance = no validated daily average above limit and 95% of hourly averages ≤200% of limit | — | 2013 | BC MoE report, p.43–44 | [gov] |

## B. Real plant permit limits (per turbine unless stated)

| Plant (equipment) | NOx | CO | VOC / POC | NH₃ slip | Mass and hours limits | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|
| Mariposa, CA (4 × LM6000PC Sprint, water injection + SCR + ox-cat, simple cycle, 200 MW nominal, 194 MW net at 59 °F) | 2.5 ppmvd @15% O₂ (1-hr); 4.4 lb/hr | 2.0 ppm (rolling 3-hr); 2.14 lb/hr | POC 0.61 lb/hr (≈1 ppm; limit 0.616 lb/hr) | 5 ppm (3-hr) | SO₂ 1.35 lb/hr; gas ≤1 grain S/100 scf (0.25 grain average for annual calcs); up to 5,200 h/yr and 300 starts per turbine; 16,900 h/yr all four; up to 12 starts/shutdowns per day; facility caps NOx 45.6 tpy, CO 27.2, POC 5.6, PM10 18.6, SO₂ 2.9; sulfuric acid mist 7 tpy | 11/2010 | Mariposa FDOC, BAAQMD, p.19, p.59, p.95–98, p.101 | [permit] |
| Orange Grove, CA (2 × LM6000PC Sprint, 49.8 MW each, water injection + SCR + ox-cat) | 2.5 ppm (clock hour); 4.3 lb/hr; 141.2 lb/day; 8.6 tpy | 6.0 ppm; 6.1 lb/hr; 182.2 lb/day; 11.3 tpy | VOC 2.0 ppm (CO/VOC surrogate); 1.3 lb/hr; 36.5 lb/day; 2.3 tpy | 5 ppm; ammonia <20% solution | PM10 3.0 lb/hr; both units ≤6,400 h/yr combined; stacks ≥80 ft; black-start engine 0.5 h/day and 52 h/yr testing; diesel fire pump 50 h/yr testing; loaner engine ≤100 lb/day each of NOx, CO, VOC, SOx, PM10 | 08/2021 | Orange Grove PTO (SDAPCD) in CEC petition 08-AFC-04C, TN 239305, p.4–16, p.52–56 | [permit] |
| La Luz, NM (2 × LM6000PC Sprint, 42 MW each, 5,175 ft, water injection + SCR + ox-cat) | 25 ppm uncontrolled → 2.5 ppm controlled basis; 3.64 lb/hr; 12.31 tpy | 40 → 6 ppm basis; 5.32 lb/hr; 17.98 tpy | VOC 4 → 2 ppm; 1.01 lb/hr; 3.43 tpy | 10 ppm | PM 4.0 lb/hr, 13.52 tpy; 8,760 h/yr with up to 1,000 startups and 1,000 shutdowns/yr; facility max input 791 MMBtu/hr | 02/2022 | La Luz Title V renewal application, NMED P-263, p.4, p.14, p.34–35, p.85 | [permit] |
| Pico, CA (2 × LM6000PC Sprint, combined cycle, water injection, SCR + CO catalyst in HRSGs) | air section not in the document read | — | — | aqueous ammonia, 10,000 gal storage | — | 03/2003 | Pico Staff Assessment, CEC 02-AFC-3, p.13–14, p.66–67 | [permit] |
| BAAQMD BACT survey of peer plants (Table 19) | Los Esteros 5.0 ppm (3-hr); Panoche, Walnut Creek, Sun Valley, CPV Sentinel, Lambie, Riverview, Wolfskill, Goosehaven 2.5 ppm (1-hr) | survey 4–6 ppm (Table 20) | POC survey 2 ppm (Table 23) | — | — | 2010 | Mariposa FDOC, p.45, p.49, p.54 | [permit] |
| xAI Colossus 1, Memphis TN (15 permanent Solar SMT-130 turbines, "secondary emergency backup") | 2 ppm with SCR | — | — | — | — | 07/2025 | Greater Memphis Chamber press release, 2 Jul 2025 (permit text not read) | [unverified] |
| xAI Southaven, MS (41 permanent turbines, MZX Tech) | "emission controls and modelling required"; no ppm stated | — | — | — | — | 03/2026 | Mississippi Free Press, 10 Mar 2026 | [trade-press] |
| California DWR (four 30 MW TM2500 units with SCR) | 2.5 ppm | — | — | — | — | undated | GE Vernova TM2500 web page case | [OEM] |
| Stargate Abilene, TX (LM2500XPRESS) | units have SCR; ppm not stated | — | — | — | permits for only 10 turbines in 07/2025 | 07/2025 | Tom's Hardware, 25 Jul 2025 | [trade-press] |
| Oracle Project Jupiter, NM (34 TM2500 + 20 FT8 proposed) | synthetic-minor caps 1.1 t below the 250 t line ruled not "practically enforceable"; moved to 245 t; then withdrawn; fuel-cell redesign ~37 t/yr NOx (~92% lower) | — | — | — | — | 2025–2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |

Hours arithmetic at Mariposa: 4 × 5,200 = 20,800 h exceeds the 16,900 h combined cap on purpose (flexibility); the emissions basis is 16,900 / 4 = 4,225 h per turbine = 4,000 steady + 150 startup + 75 shutdown hours. (Mariposa FDOC p.19, p.35, p.96, p.111 [permit])

Cost tests behind the Mariposa limits (2010): LM6000PF with 15 ppm DLN instead of PC + water: +$1.5 M per turbine, about $25,000/ton NOx vs the $17,500 threshold (rejected); the PF also had little operating history (31 sold by March 2010, 15 ppm DLN "commercially available April 2010") and fell short of the 184 MW July output requirement (4 × 46.8 MW gross − 6 MW parasitic = 181.2 MW). Tightening SCR from 2.5 to 2.3 ppm: $500k for 12–15% more catalyst and +1 inch w.c. back-pressure, about $151,000/ton (rejected). 1-hr 2.0 ppm CO: $42,500/ton (rejected). Larger catalyst for 1 ppm POC: below $17,500/ton (accepted); text says $8,822/ton, worksheet $13,339/ton. "$400 per ton" CO benchmark is unsourced in the document. (Mariposa FDOC p.50–56; Mariposa RTC p.6–8, p.12–16 [permit])

## C. Startup, shutdown and commissioning limits

| Plant | Startup definition | Startup limit per event (NOx / CO / VOC-POC) | Shutdown | Other | Source | Label |
|---|---|---|---|---|---|---|
| Mariposa (LM6000PC Sprint) | lesser of first 30 min of fuel flow or until two consecutive CEMS points comply | 14.2 / 14.1 / 1.1 lb | ≤15 min: 3.2 / 2.7 / 0.12 lb | hour containing a startup: 18.5 lb NOx, 17.3 lb CO, 1.4 lb POC | Mariposa FDOC, 11/2010, p.68, p.91, p.97 | [permit] |
| Orange Grove (LM6000PC Sprint) | up to 30 consecutive minutes from fuel flow | 13.25 / 12.05 / 1.95 lb | 15 min before fuel cut-off: 2.68 / 4.43 / 0.73 lb | — | Orange Grove PTO in CEC petition, 08/2021, p.11–12 | [permit] |
| La Luz (LM6000PC Sprint) | first fire to >50% load with controls working; typically 10–20 min, up to 30 | hourly SSM rates 20.03 lb/hr NOx, 20.39 lb/hr CO (half uncontrolled + half controlled) | — | calcs assume 6,760 h steady + 1,000 h startup + 1,000 h shutdown | La Luz Title V application, 02/2022, p.15, p.36, p.41, p.43 | [permit] |

Mariposa minute-by-minute startup model (Appendix A): minutes 0–10 manufacturer start 3.5 lb NOx, 3.0 lb CO, 0.058 lb POC; minutes 10–24 uncontrolled 0.733 lb/min NOx (43.95 lb/hr) and 1.113 lb/min CO (66.8 lb/hr); minutes 24–30 controlled 0.073 lb/min NOx (4.395 lb/hr). 3.5 + 14×0.733 + 6×0.073 = 14.2 lb NOx. Arithmetic gives 18.79 lb CO and 1.60 lb POC against limits of 14.1 and 1.1. Manufacturer shutdown (final 8 minutes): 2.7 lb NOx, 2.4 lb CO, 0.047 lb POC. Ammonia injection starts at 600 °F catalyst temperature. Startups and shutdowns add about 30% to annual NOx. (Mariposa FDOC p.29–31, p.66, p.69, p.115–116 [permit])

Mariposa commissioning (per turbine, one at a time): phases of 10% load 4 h/day for 2 days; pre-catalyst tuning 50–100% load 8 h/day for 9 days; post-catalyst tuning 8 h/day for 15 days. Limits 51 lb/hr NOx and 45 lb/hr CO; ≤200 h unabated per turbine; counts toward annual caps; CEMS before first fire; plan due 4 weeks before first fire. Four-turbine total 16.3 t NOx and 8.7 t CO over 800 hours. Commissioning PM10/SOx 17.6 lb/day in tables vs 20 lb/day in condition 9a. (Mariposa FDOC p.25–27, p.70–73, p.93–95 [permit])

## D. What technologies and models achieve

### D1. Technology ladder (NOx, ppmvd @15% O₂ unless stated)

| Technology / era | NOx | Notes | Date | Source | Label |
|---|---|---|---|---|---|
| Diffusion flame, uncontrolled | >70 ppm (WIKI table); >200 ppm unless water/steam injected (GE) | WIKI lead's "15–25 ppm" for diffusion looks garbled | 2024 / 2026 | GE Vernova aero fuel-flex whitepaper GEA34108, 2024, p.4–5; Wikipedia "Dry low emission", 11/2026 | [OEM] / [unverified] |
| 1970s guarantee, gas CT | 141 mg/m³ (≈75 ppm) | — | 2013 | BC MoE report, p.16 | [gov] |
| Water injection, 1980s–90s | 79 mg/m³ (≈42 ppm) | — | 2013 | BC MoE report, p.17, p.19, p.22 | [gov] |
| Water injection, gas | 25 ppm (47 mg/m³) | "can only achieve 47.0" (BC) | 2010 / 2013 | GE LM6000 engine session deck, 2010, p.9; BC MoE p.22 | [OEM-old] |
| Water injection, liquid fuel | 42 ppm | steam injection 25 ppm and 65 ppm on liquid also shown (garbled layout) | 2010 | GE LM6000 engine session deck, 2010, p.9 | [OEM-old] |
| Water or steam injection (generic) | ~25 ppm | can raise CO/POC and destabilise flame | 2010 | Mariposa FDOC p.39 | [permit] |
| DLN first generation | 47 mg/m³ (≈25 ppm) | — | 2013 | BC MoE p.18 | [gov] |
| DLN refined | 17–28 mg/m³ (≈9–15 ppm) | 15 ppm (28.2 mg/m³) at 100% MCR; 9 ppm (16.9 mg/m³) with advanced DLE; below 16.9 mg/m³ needs SCR | 2013 | BC MoE p.18, p.22 | [gov] |
| DLN/DLE (generic) | ~9 ppm | below 9 ppm hard without SCR | 2010 / 2026 | Mariposa FDOC p.39; Wikipedia | [permit] |
| 2013 guarantees, gas CT | 17–47 mg/m³ NOx; 10–30 mg/m³ CO | — | 2013 | BC MoE p.16 | [gov] |
| SCR + wet injection | <10 ppm | — | 04/2000 | EPA AP-42 §3.1, p.7 | [gov] |
| DLE + SCR | <2.5 ppm; 1.5–5 ppm with DLN | — | 2016 / 2026 | UKERC/ETI hydrogen GT review, 09/2016, p.22–23; Wikipedia | [independent] |
| SCONOx / EMx | guarantee 2 ppm NOx, 1 ppm CO (unverified as of 2000); demonstrated <1.9 mg/m³ NOx; EPA Region 9 LAER 1998; Redding Unit 5 (45 MW CC) could not reliably hold 2.0 ppm | — | 2000 / 2010 / 2013 | EPA AP-42 p.7; BC MoE p.19; Mariposa FDOC p.40–44 | [gov] / [permit] |
| XONON catalytic combustion | claim <3 ppm NOx, <10 ppm CO/UHC; demonstrated only to 10 MW | historical | 2000 / 2010 | EPA AP-42 p.8; Mariposa FDOC p.39 | [gov] |
| Solid-oxide fuel cells | far less NOx; chosen mainly to ease air permitting | — | 2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |

### D2. Model ratings before after-treatment

| Model / combustor | NOx | CO | Basis | Date | Source | Label |
|---|---|---|---|---|---|---|
| GE LM6000PD DLE | 25 ppm | 25 ppm | full load, ISO, pipeline gas | 2013 | vendor data in BC MoE report, p.65–67 | [OEM-old] |
| GE LM6000PF DLE | 15 ppm | 25 ppm | same | 2013 | same | [OEM-old] |
| GE LM6000PC (water) / PD / PF at 59 °F | 25 / 25 / 15 ppm uncontrolled | 15 / 25 / 25 ppm; HC 2.1 vs 15 ppm | Mariposa Table 1 vendor data | 2010 | Mariposa FDOC p.13 | [permit] |
| GE LM6000PC SAC (GE Vernova) | 25 ppm | 89 ppm | ISO, net | 10/2025 | GE Vernova Gas Power catalog, p.76 | [OEM] |
| GE LM6000PF DLE / PF DLE Sprint | 15 ppm | — | ISO | 10/2025 | same, p.76–77 | [OEM] |
| GE LM6000PF+ DLE Sprint | 25 ppm | — | ISO | 10/2025 | same, p.77 | [OEM] |
| LM6000PF / PF+ (Baker Hughes DLE 1.5) | 15 ppm / 25 ppm; both say "<25 ppm at 75–100% load" | — | ISO | 2021 / 2025 | Baker Hughes LM6000PF (2021) and PF+ (2025) overviews | [OEM] |
| LM6000PC Sprint (La Luz guarantee) | 25 ppm uncontrolled | 110 ppm; VOC 6.3 ppm | 90 °F, 5,100 ft | 02/2022 | La Luz Title V application, GE guarantee sheet, p.53 | [permit] |
| LM6000 DLE after overhaul with new premixers | ~28 → ~15 ppm | ~22 → <5 ppm | premixer shroud wear limit tightened 0.008 → 0.004 in | 2010 | GE LM6000 engine session deck, p.80–84 | [OEM-old] |
| LM6000 RQM combustor | 25 ppm, 32,500 h combustor life | — | upgrade | 10/2025 | GE Vernova catalog p.44 | [OEM] |
| GE LM2500 DLE | 15 ppm | — | 2017 catalog | 12/2016 | GE 2017 Gas Power Systems catalog | [OEM-old] |
| GE TM2500 SAC / DLE | 25 / 25 ppm | 57 / 25 ppm | baseload | 10/2025 | GE Vernova catalog p.76 | [OEM] |
| TM2500+ (2008 launch) | 25 ppm, water injection | — | — | 12/2008 | GE Energy press release, 2 Dec 2008 | [OEM-old] |
| GE LM2500XPRESS DLE | 15 ppm on gas (GE: "only" dual-fuel aero DLE at 15 ppm, a marketing claim) | — | — | 2026 | GE Vernova LM2500 page | [vendor-claim] |
| GE aero DLE (generic) | 15 ppm dry | — | — | 2024 | GE Vernova whitepaper GEA34108, p.6 | [OEM] |
| GE LMS100 DLE2 | 25 ppm | — | — | 2010s–2019 | GE LMS100 brochure GEA13640, 11/2003, p.7 (DLE 25 ppm); GE LM6000 Engine Session deck, 2010, p.137 (DLE2 named) | [OEM-old] |
| GE 7EA, Mitsubishi M501DA, Siemens SGT6-5000F | 9 ppm | — | full load ISO | 2013 | BC MoE vendor tables p.65–67 | [OEM-old] |
| GE 6FA DLN-2 | ≤25 ppm | ≤15 ppm | — | 12/2001 | GE for DOE/NETL NGGT study, p.24 | [gov] |
| Siemens SGT-800 DLE | 15 ppmvd to 54 MW; 15–18 ppmvd at 57 MW | — | — | 2019 | Siemens gas turbine portfolio, p.37 | [OEM-old] |
| SGT-800 (third party) | 15–25 ppmvd | — | — | 08/2026 | SimTurbo blog | [unverified] |
| Siemens SGT-750 DLE | <9 ppmvd (older edition <15 ppmvd) | — | — | 2019 / ~2015 | Siemens portfolio p.39; older catalog p.35 | [OEM-old] |
| SGT-750 and SGT-800 | <15 ppmvd | — | — | 2020 | Umeå thesis (Raddum), p.10–11 | [independent] |
| SGT-600 / OGT-600 third-gen DLE | NOx and CO <9 vppm, turndown to 50% | — | gross ISO | 2026 | Omterra OGT-600 page | [OEM] |
| SGT-600 older DLE (EV cone burners, 18 burners) | <25 ppmv over 50–100% load | — | — | c.2006 | NETL Gas Turbine Handbook ch.1.1, p.25 | [gov] |
| SGT-700 / OGT-700 | NOx <15 vppm (≤15 ppmvd), CO <20 vppm, 50% turndown | — | — | 2026 | Omterra OGT-700 page | [OEM] |
| SGT-400 / OGT-400 | <10 ppmvd (table); ≤15 ppmvd down to 30% load (DLE description) | — | — | 2026 | Omterra OGT-400 page | [OEM] |
| SGT-A35 DLE | NOx and CO 25 vppm; NOx 15–25 ppmvd | — | — | 2026 | Omterra OGT-A35 page | [OEM] |
| SGT-A45 mobile, FT8 MobilePac, FT4000 | water injection for NOx (no DLE) | — | — | 2019 / 2026 | Siemens portfolio p.55; Mitsubishi Power Aero pages | [OEM] |
| Solar Titan 250 / Titan 350 SoLoNOx | options 9, 15 or 25 ppm on gas | — | — | undated | Solar product pages (index only) | [unverified] |
| Siemens HL | down to 2 ppm with SCR | — | — | 2019–2025 | Siemens documents (original page not identified in the inputs) | [unverified] |
| EGT Typhoon | <10 ppmvd | — | — | 2026 | Wikipedia | [unverified] |
| Kawasaki GPB17D / GPB50D | single-digit and 15 ppm systems (air bleed for part load) | — | — | 2026 | Wikipedia | [unverified] |
| Wärtsilä 34SG / 50SG gas engines | NOx basis 90 ppm @15% O₂ (US generally needs SCR) | — | — | 04/2022, 05/2022 | Wärtsilä 34SG Balancer and 50SG leaflets | [OEM] |
| Black-start engine at Orange Grove: 965 bhp Cummins GTA38-G2, natural gas | Miratech catalytic converter + air-fuel ratio controller | — | — | 08/2021 | Orange Grove PTO, p.52–53 | [permit] |

### D3. DLE minimum compliant load

| Unit | Minimum load in low-emission mode | Basis | Source | Label |
|---|---|---|---|---|
| Solar SoLoNOx (generic) | 60–100% load on gas; 65–100% on liquid | offshore field data | PI Ltd / Oil & Gas UK, 02/2015, p.12 | [independent] |
| Rolls-Royce RB211-G62 DLE | 12.3 of 27.9 MW (≈44%) | within 25 ppm NOx, 50 ppm CO | Rolls-Royce note in BC MoE report, 03/2013, p.64 | [OEM-old] |
| Rolls-Royce Trent 60 DLE | 25.8 of 52.5 MW (≈49%) | same | same | [OEM-old] |
| Solar Titan 130 | 7.7 of 14.8 MW (older 14.8 MW rating) | same | BC MoE report, p.64 | [OEM-old] |
| LM6000 GT turndown | 25% (SAC), 50% (DLE) | GE catalog | GE 2017 catalog (12/2016); GE Vernova catalog 10/2025 (50% all variants) | [OEM-old] / [OEM] |
| LM2500 family | 50% GT turndown | — | GE 2017 catalog | [OEM-old] |
| DLE (analyst summary) | "roughly half of rated load, or about 35% with turndown upgrades" | — | SemiAnalysis, 10 Sep 2026 | [analyst] |

## E. Factors, conversions and costs

### E1. EPA AP-42 uncontrolled factors, ≥80% load, lb/MMBtu (HHV)

| Pollutant | Natural gas | Distillate |
|---|---|---|
| NOx | 0.32 | 0.88 |
| CO | 0.082 | 0.0033 |
| CO₂ | 110 | 157 |
| SO₂ | 0.94·S (S = wt% sulfur) | 1.01·S |
| VOC | 0.0021 | 0.00041 |
| TOC | 0.011 | 0.004 |
| CH₄ | 0.0086 | ND |
| N₂O | 0.003 (rating E) | ND |
| PM total (filterable + condensable) | 0.0066 (0.0019 + 0.0047) | 0.012 (0.0043 + 0.0072) |
| Formaldehyde | 7.1E-04 | 2.8E-04 |

Controlled natural-gas factors: water-steam injection NOx 0.13, CO 0.030; lean premix NOx 0.099 (rating D), CO 0.015. With SCONOx: benzene 9.1E-07 and formaldehyde 2.0E-05 vs 1.2E-05 and 7.1E-04 uncontrolled. SO₂ defaults if S unknown: 3.4E-03 (gas), 3.3E-02 (oil); an earlier supplement allowed 0.0006 for gas. Volume conversions: gas × 1020 Btu/scf; distillate × 139 MMBtu/10³ gal; landfill gas × 400; digester gas × 600. (EPA AP-42 §3.1, 04/2000, p.8–13 [gov])

### E2. Unit conversions

| Conversion | Value | Source | Label |
|---|---|---|---|
| mg/m³ = ppm × 0.0409 × molecular weight | 1 ppm NOx (as NO₂, MW 46) ≈ 1.9 mg/m³; 1 ppm CO (MW 28) ≈ 1.1 mg/m³; 1 ppm UHC ≈ 0.7–2.4 mg/m³ | BC MoE report, 03/2013, p.7 | [gov] |
| Equivalences | 2 ppm ≈ 3.8; 2.5 ≈ 4.7; 9 ≈ 17; 15 ≈ 28.2; 25 ≈ 47; 42 ≈ 79 mg/m³; 50 ppm CO ≈ 57 mg/m³ | same, p.26–27, p.56–58 | [gov] |
| Reference-condition caveat | BC states 20 °C and 101.325 kPa but its 0.0409 factor implies ~24.45 L/mol (25 °C), ≈2% difference | same, p.7, p.25 | [gov] |
| ppm → lb/hr (Mariposa) | 2.5 ppm @15% O₂ × 20.95/(20.95−15) = 8.80 ppm @0% O₂; × 46/385.54 × 8,710 dscf/MMBtu = 0.00915 lb/MMBtu; × 481 MMBtu/hr = 4.40 lb/hr; same method gives CO 2.14 lb/hr and POC 0.612 lb/hr | Mariposa FDOC, p.110 | [permit] |
| La Luz equivalent | F-factor 8,578 dscf/MMBtu at 60 °F, 379.5 scf/lbmol | La Luz application, p.34 | [permit] |

### E3. Cost-effectiveness of NOx controls (1999 DOE data)

| Technology | NOx (mg/m³ @15% O₂) | 5 MW $/ton | 25 MW $/ton | 150 MW $/ton | 150 MW ¢/kWh |
|---|---|---|---|---|---|
| DLN/DLE | 47 | 260 | 210 | 122 | 0.054 |
| Water/steam injection | 79 | 1,652 | 692 | 371 | 0.146 |
| Conventional SCR | 16.9 | 9,274 | 3,541 | 1,938 | 0.117 |
| High-temperature SCR | 16.9 | 7,148 | 3,841 | 2,359 | 0.134 |
| SCONOx | 3.8 | 16,327 | 11,554 | 6,938 | 0.289 |

Source: BC MoE report, 03/2013, p.20 (Table 1) [gov]. US permit examples 1999–2003: extra SCR $13,866–$50,602/ton NOx; SCONOx $18,403–$48,663/ton; CatOx $2,634–$15,000/ton CO (same, p.21 [gov]).

## Conflicts and gaps

- **Recent-permit range.** Recent permits read show 2–2.5 ppm NOx (Memphis 2; Mariposa, Orange Grove, La Luz 2.5). No source gives 5 ppm NOx for recent permits; 5 ppm is the California ammonia-slip limit. (Course fact-check log, 11/2026)
- **Ammonia slip:** 5 ppm in California vs 10 ppm at La Luz. Both are real; jurisdictions differ.
- **Mariposa text vs tables:** text says startup limits 14.2 lb NOx, 17.3 lb CO, 1.4 lb POC; 17.3 and 1.4 are hourly limits. Per-event limits are 14.1 lb CO and 1.1 lb POC. Annual NOx 45.9 tpy (Table 14, offsets basis) vs 45.6 tpy (condition 20a); CO 27.3 vs 27.2; daily totals 1,130 / 949 / 97 lb (Table 12) vs 1,100 / 934 / 95 lb (condition 19). Trust the permit conditions; BAAQMD lowered some limits after comments.
- **Mariposa PM:** the PDOC proposed a 2.5 lb/hr hourly PM10 limit; the FDOC replaced it with an annual facility limit 2.53 tpy lower; Table 2b's 2.2 lb/hr is an average; a Table 32 footnote cites steady-state SOx/PM of 0.91 and 2.5 lb/hr vs 1.35 and 2.2 elsewhere. Use the FDOC conditions.
- **Mariposa footnote** says 2.5 ppm "reflects dry low-NOx combustors", contradicting the chosen water-injected PC. Trust the body (water injection).
- **La Luz uncontrolled CO:** 40 ppm in calcs (34 ppm max + 17.65% safety factor), 110 ppm on the GE guarantee, 7–34 ppm in performance decks. Do not quote one "typical" uncontrolled CO.
- **EPA January 2026 turbine rule:** text not read; interpretations conflict (loophole closed vs permitting relief). Check the Federal Register before relying on the 5 ppm floor.
- **Memphis 2 ppm** comes from a chamber of commerce press release, not the permit.
- **EU numbers** in the BC report are doubtful (units printed as MWh; superseded directive).
- **SCR removal efficiency:** 65–90% (EPA 2000) vs >90% and 90–95% (BC 2013) vs 80–90% (UKERC 2016). Technology improved and baselines differ.
- **Gap:** no source gives the formula for correcting a measured concentration to 15% O₂ beyond the Mariposa worked example; no current (post-2015) EU or Canadian limits; Pico's air permit limits not in the part read; Southaven and Stargate permit ppm not found.

## Sources

- US EPA, AP-42 5th ed., §3.1 "Stationary Gas Turbines", Supplement F, 04/2000.
- SNC-Lavalin for British Columbia Ministry of Environment, "Regulatory Overview of Natural Gas Fuelled Turbine Emissions – Final Report", 31 Mar 2013.
- Performance Improvements Ltd for Oil & Gas UK, Technical Note ENV002 Rev01, "Offshore Gas Turbines and Dry Low NOx Burners", 02/2015 (advocacy document).
- Wikipedia, "Dry low emission", revision of 18 Nov 2026.
- BAAQMD, Final Determination of Compliance, Mariposa Energy Project, Application 20737, 11/2010.
- Mariposa Energy LLC, Response to Public Comments on the PDOC, CEC docket 09-AFC-3, 19 Oct 2010 (applicant positions).
- Orange Grove Energy, Petition for Minor Amendments, CEC 08-AFC-04C, TN 239305 (with SDAPCD Permits to Operate), 08/2021.
- PNM / Trinity Consultants, La Luz Energy Center Title V Renewal Application, NMED P-263, 02/2022 (includes GE brochure and guarantee sheet).
- California Energy Commission, Pico Power Project Staff Assessment, 02-AFC-3, 03/2003.
- GE, LM6000 Engine Session deck, 2010; GE Gas Power Systems 2017 catalog GEA32624, 12/2016; GE Vernova Gas Power catalog GEA35421, 10/2025; GE Vernova aero fuel-flexibility whitepaper GEA34108, 2024; GE Energy TM2500+ press release, 2 Dec 2008; GE Vernova TM2500 and LM2500 web pages, 2026.
- Baker Hughes, LM6000PF overview (2021) and LM6000PF+ overview (2025).
- Siemens, gas turbine portfolio, 2019; Omterra (ex-Siemens Energy) OGT-400/600/700/A35 pages, 2026; Wärtsilä 34SG Balancer leaflet 04/2022 and 50SG leaflet 05/2022.
- GE Power Systems for DOE/NETL, Next Generation Gas Turbine Systems Study, 12/2001; NETL Gas Turbine Handbook ch.1.1, c.2006; UKERC/ETI, Review of Gas Turbines and Hydrogen, 09/2016; Raddum, Umeå University thesis, 2020.
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026; US EPA press release on data-center permitting guidance, 27 Jul 2026; Greater Memphis Chamber press release, 2 Jul 2025; Mississippi Free Press, 10 Mar 2026; Tom's Hardware, 25 Jul 2025; Clark Hill and SELC (summaries), 2026; Columbia Sabin Center (summary), 2026.
