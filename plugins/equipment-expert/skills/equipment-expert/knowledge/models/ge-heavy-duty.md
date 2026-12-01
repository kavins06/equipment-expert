---
id: models/ge-heavy-duty
title: GE heavy-duty frames (6B, 6F, 7E, 9E, 7F, 9F, 7HA, 9HA, GT13E2, Frame 5)
type: model
covers: [GE 6B.03, PG6581B, 6F.03, 7E.03, 7EA, 9E.03, 9E.04, 7F.03, 7F.04, 7F.05, 7FA, 9F.03, 9F.04, 9F.05, 9FA, 7HA.01, 7HA.02, 7HA.03, 9HA.01, 9HA.02, GT13E2, Frame 5, MS5001, Frame 3, MS7000, heavy-duty gas turbine, slot reservation, GER-3620]
as_of: 2026-11
related: [models/ge-lms100, models/heavy-duty-non-ge, concepts/maintenance-and-life, concepts/frequency-conversion, concepts/cycles-and-steam-side, concepts/market-2024-2026, data/maintenance-intervals, data/prices, data/lead-times, cases/engineering-failure-cases]
---

# GE heavy-duty frames

GE Vernova's frame ladder runs from the geared 45 MW 6B.03 to the 571 MW 9HA.02. Frames are single-shaft machines built like steam turbines (horizontally split casings opened in place), maintained on factored hours and factored starts, and, above the 6B/6F, direct-coupled to the generator: 7-series = 60 Hz (3,600 rpm), 9-series = 50 Hz (3,000 rpm). Class letter (E, F, H) = generation = firing temperature and pressure ratio = efficiency. New H-class units are sold years ahead as factory slots; used frames trade as relocation projects.

## At a glance

Simple cycle, net plant, ISO, natural gas, LHV: GE Vernova catalog GEA35421, 10/2025, p.47–55, p.75 [OEM]. Start = conventional / peaking minutes from turning gear to full speed, full load, synchronized, with purge credit. Ramp = "Fast Ramp via AGC".

| Model | Hz / drive | SC MW | SC eff. / heat rate (Btu/kWh) | PR | Exhaust °C / kg/s | GT turndown | GT ramp MW/min | GT start (min) | NOx ppm | H2 (vendor) | Role |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 6B.03 | 50/60, geared | 45 | 33.4% / 10,216 | 12.8 | 561 / 145.1 | 30% | 20 | 12 / 10 | 4 | 100%+ | Industry, cogen, island |
| 6F.03 | 50/60, geared | 88 | 36.8% / 9,277 | 16.4 | 622 / 218.8 | 35% | 22 | 13 / 10 | 15 | 100%+ | Industry, CHP, CC, floating |
| 7E.03 | 60, direct | 90 | 33.8% / 10,107 | 12.7 | 588 / 292.1 | 35% | 40 | 23 / 10 | 4 | 100%+ | Utility, industry |
| 9E.03 | 50, direct | 132 | 34.3% / 9,960 | 13.1 | 550 / 421.5 (about 420) | 35% | 50 | 30 / 10 | 25 | 100%+ | Utility, many fuels |
| 9E.04 | 50, direct | 147 | 36.9% / 9,238 | 13.2 | 547 / 419.6 | 35% | 29 | 30 / 10 | 15 | 100%+ | Utility |
| GT13E2-210 (ex-Alstom) | 50, direct | 210 | 38.0% / 8,980 | 18.2 | 515 / 621.6 | 30% | 14/36 | 25 / 15 | 15 | 30%+ | Utility |
| 7F.04 | 60, direct | 201 | 38.5% / 8,873 | 17.0 | 626 / 466.6 | 49% | 30 | 21 / 11 | 9 | 30%+ | Utility CC, mid-merit |
| 7F.05 | 60, direct | 239 | 38.5% / 8,871 | 18.8 | 652 / 527.9 | 43% | 40 | 21 / 11 | 12 | 30%+ | Utility CC |
| 9F.04 | 50, direct | 294 | 38.7% / 8,811 | 17.4 | 623 / 678.8 | 35% | 23 | 23 / 20 | 15 | 10%+ | 50 Hz utility CC |
| 7HA.01 | 60, direct | 290 | 42.0% / 8,120 | 21.6 | 626 / 586.8 | 25% | 55 | 21 / 10 | 25 | 50% | Utility CC, large IPP |
| 7HA.02 | 60, direct | 384 | 42.6% / 8,009 | 23.1 | 650 / 730.0 | 30% | 60 | 21 / 10 | 25 | 50% | Utility CC |
| 7HA.03 | 60, direct | 430 | 43.3% / 7,884 | 23.7 | 658 / 779.3 | 20% | 75 | 21 / – | 25 | 50% | Utility CC, now peaking too |
| 9HA.01 | 50, direct | 448 | 42.9% / 7,960 (8,398 kJ/kWh) | 22.8 | 648 / 847.8 | 25% | 65 | 23 / – | 25 | 50% | 50 Hz utility CC |
| 9HA.02 | 50, direct | 571 | 44.0% / 7,740 (8,166 kJ/kWh) | 23.8 | 640 / 1,039.9 | 25% | 88 | 23 / – | 25 | 50%, path to 100% | 50 Hz utility CC |

Source and label for every row: GE Vernova catalog, 10/2025 [OEM]. GE's portfolio runs "from a 24 MW LM2500 to a 1600+ MW 2x1 9HA.02" (catalog p.16).

## Identity and variants

### Frame classes (GE data)
| Class | Pressure ratio | Exhaust | SC efficiency | CC efficiency | Source | Label |
|---|---|---|---|---|---|---|
| E (7E, 9E; B-class 6B similar) | about 13 | 547–588 °C | 34–37% (6B.03 33.4%, 7E.03 33.8%) | about 52–55% | GE Vernova catalog, 10/2025, p.75 (class summary derived from tables) | [OEM] / [course-synthesis] |
| F (7F, 9F; 6F.03 at PR 16.4) | about 17–19 | 623–652 °C | about 38.5% | about 60% | Same | [OEM] / [course-synthesis] |
| H (7HA, 9HA) | about 22–24 | 626–658 °C | 42–44% | 62–64%+ | Same | [OEM] / [course-synthesis] |

Ranges: H-class 430 to about 570 MW per unit (7HA up to 430 MW at 60 Hz, 9HA up to about 570 MW at 50 Hz); turbine exhaust across all types about 410–680 °C (aeros lower, heavy frames higher); frames 599–680 °C (GE and Siemens catalogs). Efficiency check: 3,412 ÷ 7,740 Btu/kWh = 44.0%, the printed 9HA.02 figure. Class letter = generation: each step fires hotter and compresses harder. Aeros run PR 25–45 with exhausts 414–552 °C (catalog tables [OEM]). Specific power rises with turbine inlet temperature: the 9HA.02 has 2.35× the mass flow of a 1990s 9E and 1.65× the specific power, almost 4× the output (UKERC/ETI review, 09/2016, p.12 [independent]).

### Naming and frequency rules
- GE: 7 = 60 Hz, 9 = 50 Hz; 6B and 6F are geared and serve both. The 60 Hz frame is roughly a scaled-down 50 Hz frame: 9HA.01 448 MW at 3,000 rpm vs 7HA.01 290 MW at 3,600 rpm (GE Vernova catalog, 10/2025). Rule of thumb: the 50 Hz model is about 1.4–1.5× its 60 Hz sibling (UKERC/ETI review, 09/2016, p.10 [independent]).
- Why only small frames are geared: a GE patent states that above about 60 MW step-down gearboxes "become very bulky and their cost is prohibitive" (GE US Patent 5,694,026, search excerpt [OEM-old]).
- A Frame 6B turns at about 5,100 rpm "because the axial compressor and turbine are designed to produce rated power output (torque) at that speed", hence the gearbox (control.com forum, undated [unverified]).
- A 9-series frame offered into a 60 Hz market is the wrong product: not practically convertible. Options studied for running a 60 Hz 7FA (175 MW ISO) at 50 Hz: generator at 3,000 rpm; 3,600 rpm plus external inverter; or turbine at 3,600 rpm through a gearbox to a 3,000 rpm generator (Sutherland et al., "Conversion of a GE 7FA From 60 Cycle to 50 Cycle Generation", ASME IJPGC 2003, abstract only [independent]). A Frame 6 package was converted from 60 to 50 Hz by changing the gearbox and modifying electric motors (Power Engineering, via search summary, date not confirmed [unverified]). See [concepts/frequency-conversion](../concepts/frequency-conversion.md).
- Old names on broker sheets: MS5001 = Frame 5; PG6581B = Frame 6B; 7EA, 7FA, 9FA = older E/F ratings of the 7E/7F/9F lines. GT13E2 is an ex-Alstom frame now in GE's catalog; ex-Alstom GT24/GT26 use an A/B/C inspection scheme (Type A borescope and visual without opening; B = A + functional checks; C = opening and major) (GE GER-3620P, 2021, p.28 [OEM]). Alstom's power business went to GE and the GT26 to Ansaldo (UKERC 2016, p.27 [independent]).

### History (GE milestones, reconstructed from a column layout; year pairing probable)
| Year | Milestone | Source | Label |
|---|---|---|---|
| 1949 | First GE gas turbine, a 3.5 MW Frame 3 at 17% efficiency | GE Vernova catalog, 10/2025, p.12 | [OEM] |
| 1970 | MS7000 Frame 7 at 47.2 MW | Same | [OEM] |
| 1990 | First F-class, a 147 MW 7F; first 7F entered commercial operation in 1990 and still runs | Same, p.12, p.50 | [OEM] |
| 2003 | First H-class, a 50 Hz 480 MW 9H at Baglan Bay (steam-cooled; UKERC dates the first GE H at Baglan Bay to 2002) | Same; UKERC 2016 p.12–13 | [OEM] / [independent] |
| 2014 | Launch of air-cooled 9HA and 7HA (air cooling chosen for operating flexibility, less GT/steam coupling) | Same | [OEM] |
| 2016 | World-record efficiency 62.22% (EDF Bouchain, 9HA.01: >605 MW, full power in under 30 min) | Catalog p.12; GE 2017 catalog | [OEM] |
| 2023 | HA fleet reaches 2M hours | Catalog p.12 | [OEM] |

## Design and package

- Built like a steam turbine: heavy horizontally split casing; crews lift the top half and work on the rotor on its foundation. Most large frames are single shaft turning the generator directly at 3,000 or 3,600 rpm (UKERC 2016, p.10 [independent]).
- Industrial middle group: 6B/6F share features of aero and frame ("industrial" turbines) (Green Gas Turbines, 12/2025 [independent]).
- Weight: an older Frame 9F about 400 t for about 200 MW vs LM6000 6 t for 40 MW (NETL Gas Turbine Handbook ch.1.1, c.2006, p.35 [gov]). Large frame generators up to 425 t (50 Hz) / 390 t (60 Hz) (Siemens SGen-3000W fact sheet, 2021, p.3 [OEM]): roads, bridges and cranes become part of the price.
- Combined cycle: H/F frames use 3-pressure reheat bottoming (about 2,400–2,685 psia, 165–185 bar, 585–600 °C); E-class and 6B use 2-pressure non-reheat; CC figures assume a once-through condenser at 1.2 inHg (GE Vernova catalog, 10/2025, p.75 [OEM]; GE 2017 catalog appendix [OEM-old]). Steam turbines paired: STF-D650, STF-D600, STF-A200, STF-D200 (catalog p.75).
- Plant configuration (GE): simple cycle lowest capex and shortest build; single-shaft CC smallest footprint and lower $/kW than multi-shaft; multi-shaft CC gives redundancy, phased construction and large steam extractions. Scope ladder: Equipment Only (GE guarantees equipment performance) → Engineered Equipment Package (GT + ST + generator + HRSG + controls + condenser; GE guarantees CC performance, operability, near-field acoustics) → Turnkey (plant emissions, far-field acoustics, COD). HA "prime package" uses stackable modules (GE Vernova catalog, 10/2025, p.14–15 [OEM]).
- Generators: GE pairs air-cooled generators with B/E/F-class GTs, hydrogen-cooled with F/H-class, water-cooled with H-class (GE Vernova catalog, 10/2025, p.78 [OEM]). Detail: [concepts/generators-switchgear-gsu](../concepts/generators-switchgear-gsu.md).
- Controls: Mark VIe; OpFlex software (start-up agility, turndown); autonomous tuning up to 1% fuel reduction and up to 14% lower NOx and CO; Mark VIe DCS "+3.9% availability" vs non-GE DCS with an assumed $5.2M/yr value, and generator availability "0.38% above the industry average" (catalog p.67–72 [vendor-claim]). Older units: Mark V/VI record hours, starts and trips (cross-check seller counters there). Mark V command traffic above 10 commands/s shut down lube-oil pumps on an F-class unit; GE PSIB 20170519A (CCJ No.53, p.101 [trade-press]).

## Performance details

### Combined cycle (GE Vernova catalog, 10/2025, p.47–55, p.75) [OEM]
| Model | 1x1 MW | 1x1 eff. | 1x1 min load | 1x1 ramp MW/min | 1x1 hot start (min) | 2x1 MW | 2x1 eff. | 2x1 min load | 2x1 ramp | 2x1 hot start |
|---|---|---|---|---|---|---|---|---|---|---|
| 9HA.02 | 838 | 64.1% | 33% | 88 | <30 | 1,680 | 64.3% | 15% | 176 | <30 |
| 9HA.01 | 680 | 63.7% | 33% | 65 | <30 | 1,363 | 63.8% | 15% | 130 | <30 |
| 7HA.03 | 640 | 63.9% | 26% | 75 | <30 | 1,282 | >64.0% | 15% | 150 | <30 |
| 7HA.02 | 573 | 63.4% | 37% | 60 | <30 | 1,148 | 63.6% | 18% | 120 | <30 |
| 7HA.01 | 438 | 62.3% | 33% | 55 | <30 | 880 | 62.6% | 15% | 110 | <30 |
| 9F.04 | 452 | 60.1% | 48% | 22 | 30 | 908 | 60.3% | 22% | 44 | 39 |
| 7F.05 | 379 | 60.2% | 46% | 40 | 25 | 762 | 60.5% | 22% | 80 | 25 |
| 7F.04 | 309 | 59.7% | 58% | 30 | 28 | 622 | 60.1% | 27% | 60 | 28 |
| GT13E2 | 305 | 55.1% | 40% | 14 | 30 | 613 | 55.5% | 19% | 36 (p.75) / 28 (p.51) | 30 |
| 9E.04 | 218 | 55.0% | 46% | 29 | 38 | 439 | 55.3% | 22% | 58 | 38 |
| 9E.03 | 205 | 53.1% | 45% | 50 | 38 | 412 | 53.5% | 22% | 100 | 38 |
| 7E.03 | 140 | 52.4% | 45% | 40 | 35 | 283 | 52.9% | 22% | 80 | 35 |
| 6F.03 | 135 | 56.9% | 44% | 7 | 45 | 272 | 57.4% | 21% | 13 | 35 |
| 6B.03 | 70 | 51.9% | 41% | 20 | 30 | 141 | 52.4% | 20% | 40 | 30 |

- Adding a second GT halves plant minimum load because one unit can shut down (9HA.01: 33% → 15%) (course synthesis from catalog).
- 6F.03 is the only frame where the 2x1 start (35 min) is faster than the 1x1 (45 min); reproduce as printed.
- 7HA 2x1 can turn down to about 18% of base load while emissions-compliant (GE 2017 catalog [OEM-old]). 7HA.03 1x1 minimum load 26%, 2x1 15% (GE 2025 via Green Gas Turbines [OEM]).
- Speed: 7HA.03 reaches full GT load in 10 minutes and ramps up to 75 MW/min; CC hot start under 30 min (GE 2025, via Green Gas Turbines, 12/2025 [OEM]). The 7E reaches "100% load in 10 minutes"; the 7F load-follows at 40 MW/min; 6B.03 ramps to 20 MW in under 5 minutes, is black-start capable and "as fast as six months from order to operation" (GE Vernova web 2026; catalog p.55 [OEM]). "Aeros for peaking, frames for baseload" is now only a first guess.
- Frames and low load (2010 permit view): frame units (GE Frame 7, Siemens SGT6-5000, 80–190 MW) "not capable of operating at less than 60% capacity" (Mariposa FDOC, BAAQMD, 11/2010, p.11 [permit]). Compare GE 2025 GT turndown figures of 20–49% above. See Conflicts.
- Part load: 9F CC keeps 89% of full-load efficiency at 50% load (UKERC 2016, p.31 [independent]).

### 2017 catalog values (for older sheets) — GE 2017 catalog (12/2016), net plant, ISO [OEM-old]
| Model | Hz | SC net MW | SC eff. | PR | Exhaust °C | GT ramp MW/min | 1x1 CC MW / eff. | RR hot start (CC) |
|---|---|---|---|---|---|---|---|---|
| 9HA.02 | 50 | 544 | 43.9% | 23.8 | 636 | 88 | 804 / 63.5% (2x1 1,613 / 63.7%) | <30 min |
| 9HA.01 | 50 | 446 | 43.1% | 23.5 | 629 | 65 | 659 / 63.4% | <30 min |
| 7HA.02 | 60 | 372 | 42.5% | 23.1 | 638 | 50 | 560 / 63.1% | <30 min |
| 7HA.01 | 60 | 289 | 41.9% | 21.6 | 627 | 55 | 436 / 62.1% | <30 min |
| 9F.06 | 50 | 359 | 41.9% | 19.5 | 611 | 65 | 532 / 62.2% | <30 min |
| 7F.05 | 60 | 241 | 39.8% | 18.6 | 643 | 40 | 376 / 60.3% | 25 min |
| 9E.03 | 50 | 132 | 34.6% | 13.1 | 544 | 50 | 204 / 53.3% | 38 min |
| 6F.03 | 50/60 geared | 82 | 36.2% | 16.4 | 606 | 7 | 125 / 56.0% | 45 min |
| 6B.03 | 50/60 geared | 44 | 33.5% | 12.7 | 551 | 20 | 68 / 51.5% | 30 min |
| 7E.03 | 60 | 91 | 33.9% | 13.0 | 552 | 40 | 142 / 52.5% | 35 min |

Heavy-duty "startup time, conventional/peaking" in 2017: 9HA "23/–" min, 7F.05 21/11 min. Other databases: 9HA.02 519 MW SC and 42.7% (UKERC 2016, p.60–61 [independent]); 9F.03–9F.06 at 37.8–41.1% (UKERC p.61); an early 9F "only about 34 percent efficient" (NETL handbook, c.2006, p.35 [gov]).

## Emissions and fuel

- NOx at baseload (catalog): 4 ppm (6B.03, 7E.03), 9 ppm (7F.04), 12 ppm (7F.05), 15 ppm (6F.03, 9E.04, 9F.04, GT13E2), 25 ppm (9E.03, HA) (GE Vernova catalog, 10/2025, p.75 [OEM]). GE 7EA vendor figure 9 ppm NOx (BC Ministry of Environment report (SNC-Lavalin), 03/2013, p.65–67 [gov]). 6FA DLN-2 at or below 25 ppm NOx and 15 ppm CO (NGGT study, GE for DOE, 12/2001, p.24 [gov]). DLN1+ sub-5 ppm; DLN 2.6+/AFS extend turndown (catalog p.36, p.39, p.41 [OEM]). DLN-1 "extended lean-lean" carries a combustion maintenance factor of 10 (GER-3620P, 2021, p.18 [OEM]).
- With SCR plus oxidation catalyst, permitted GE 7FA plants reach 1.5–2.5 ppm NOx and 2–6 ppm CO (BC report, 03/2013, p.37–39 [gov]). Limits: [data/emission-limits](../data/emission-limits.md).
- LNG-plant comparison (BC 2013): 2 × GE 7FA CC plant 647.8 MW at 58.5%; specific NOx CCGT no SCR 0.167 g/kWh, with SCR 0.028; GE 7EA driver 0.281 g/kWh, 1,519 t/y NOx (CCGT 904 t/y without SCR, 151 t/y with SCR); CO2 7EA 597 g/kWh vs 367 for CCGT-electric (ratio 1.6 : 1.0); life-cycle cost 7EA $0.054/kWh vs $0.042; fuel 73–92% of total cost (BC report, 03/2013, p.46–55 [gov]).
- Fuel flexibility: 9E "more than 52 types of fuel" and can switch fuels under full load; 7E.03 tri-fuel; GT13E2 operates −50 °C to +55 °C (catalog p.51–53 [OEM]). Wobbe tolerance: E-class (6B.03, 9E) more than ±30%; F/HA ±15% (UKERC 2016, p.39 [independent]).
- Hydrogen (capability statements): catalog banners above; GE 6B.03 takes up to 95% H2 in diffusion combustors (DLN up to 30%); Daesan, Korea has run 85–97% since 1997 (UKERC 2016, p.49–52 [independent]); DLN 2.6e on the 9HA up to 50%, DLN 2.6+ about 15% (DOE/NETL H2 review, 08/2022 [gov]); GE retrofit up to 35% for 6B/7E/9E (KTH thesis, 2023, p.18 [independent]). Hydrogen raises NOx and may need a larger SCR and duct-burner upgrades (catalog p.9 [OEM]). Ammonia: GE and IHI developing a 100% ammonia combustor for 6F, 7F and 9F, targeted 2030 (catalog p.10 [OEM]). CCS "would roughly double [a gas plant's] capital cost and its footprint"; >95% capture achievable; Net Zero Teesside: 9HA.02 with exhaust gas recirculation, up to 742 MW, up to 2 Mt CO2/yr (catalog p.10–13 [OEM]).
- Peak firing costs maintenance factor (OpFlex peak fire adds an HGP penalty; OpFlex AutoTune cold-day output does not) (CCJ No.53, p.20 [trade-press]).

## Maintenance and life

Generic concepts: [concepts/maintenance-and-life](../concepts/maintenance-and-life.md); table home: [data/maintenance-intervals](../data/maintenance-intervals.md).

### Inspection types (GE)
- Standby inspections (idle: batteries, filters, oil and water levels, relays, calibrations, periodic test start), running inspections (load vs exhaust temperature, vibration, fuel flow and pressure, bearing metal temperature, lube oil pressure, exhaust temperature spread, start and coast-down time), disassembly inspections: combustion inspection (CI) → hot gas path (HGP) → major (GE GER-3620P, 2021, p.29 [OEM]).
- CI: liners, end covers, fuel nozzles, end caps, transition pieces, crossfire tubes, flow sleeves, purge and check valves, spark plugs, flame detectors, flex hoses, IGV/VSV bushings, plus borescope. HGP: CI plus turbine nozzles, buckets, stator shrouds of every stage, compressor borescope. Major: HGP plus the whole flange-to-flange machine; compressor and bearing condition drive major planning (GER-3620P, p.28 [OEM]).
- Borescope at each CI or annually on gas and distillate (semi-annually on heavy fuel oil), and after any severe trip, high vibration, high exhaust spread or surge (GER-3620P Fig. 3, p.29 [OEM]).

### Baseline intervals, factored hours / factored starts, whichever first (GE GER-3620P rev P, 2021, Fig. 36, p.29) [OEM]
Basis: current-production hardware, natural gas, base load, no water or steam injection.

| Model | Combustion (DLN) | Hot gas path | Major |
|---|---|---|---|
| 6B.03 | 12,000 h / 450 starts (non-DLN 12,000 / 600) | 32,000 / 1,200 (PIP hardware) | 64,000 / 2,400 |
| 7E.03 | 12,000 / 450 (non-DLN 8,000 / 900) | 32,000 / 1,200 (PIP) | 64,000 / 2,400 |
| 9E.03 | 12,000 / 450 (non-DLN 8,000 / 900) | 32,000 / 900 (AGP) | 64,000 / 2,400 |
| 9E.04 | 32,000 / 900 | 32,000 / 900 | 64,000 / 1,800 |
| 6F.03 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 7F.03 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 7F.04 / 7FB.04 | 32,000 / 950 | 32,000 / 1,250 | 64,000 / 2,500 |
| 7F.05 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 9F.03 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 9F.04 | 32,000 / 1,200 | 32,000 / 1,200 | 64,000 / 2,400 |
| 9F.05 | 12,000 / 450 | 24,000 / 900 | 48,000 / 2,400 |
| 7HA.01 / 9HA.01 | 25,000 / 900 | 25,000 / 900 | 50,000 / 1,800 |
| 7HA.02 / 9HA.02 | 25,000 / 720 | 25,000 / 720 | 50,000 / 1,440 |

- Same document, Fig. 7 example: 6B.03/7E.03 HGP 24,000 h or 1,200 starts, major 48,000 h or 2,400 starts. For a used 6B or 7E, assume the shorter figures unless the seller proves the PIP upgrade (GER-3620P p.6 and footnote 13 [OEM]).
- 6F.03: "Segment-leading 32k maintenance intervals" (catalog p.54) and 32,000-hour combustion and HGP intervals (GE web 2026) vs 24,000 in GER-3620P Fig. 36 (see Conflicts). GE inspection intervals "32k FFH" appear in the catalog upgrade pages (p.35–44) [OEM].
- Older baselines: the original 1989 GER-3620 used CI at 8,000 h and HGP at 24,000 h; 1980s–90s frames ran far shorter intervals than today's hardware; CCJ's text garbles the labels (CCJ, via course research note H4 [trade-press]). Generic industry baseline: CI 8,000 EOH, HGP 24,000 EOH, major about 48,000–50,000 EOH; OEMs count equivalent hours differently (TWI [independent]).
- Upgrades lengthen intervals: Extendor, PIP, DLN 2.6+, AGP (GER-3620P). AGP: about +8–13% MW and −2.5% heat rate; 7F repower, 9EMax upgrade (catalog p.35–44 [OEM]). The 9E.04 adds a 4-stage turbine module that fits the existing 9E footprint (catalog p.52 [OEM]).

### Factors that consume life (GER-3620P, 2021) [OEM]
- Two counters because base-load running wears hot parts by creep, oxidation and corrosion, while starts wear them by thermal-mechanical fatigue. Other OEMs (and ex-Alstom units) convert starts into equivalent operating hours (EOH) instead (p.5).
- Maintenance factor = factored ÷ actual; MF 2 halves the interval. Fuel severity: 1.0 natural gas, 1.5 distillate, 2–3 crude, 3–4 residual. Peak firing (B/E class): Ap = e^(0.018 × ΔTfire °F), so 100 °F of overfiring ≈ a factor of 6 (GE's worked example for B and E class frames). Water/steam injection adds a factor depending on nozzle material (Fig. 10, 41).
- HGP factored starts = 0.5 × part-load starts + base-load starts + 1.3 × peak-load starts + fast-start factor × fast starts + Σ(trip factor − 1) × trips (+ load steps ≥20%) (Fig. 42).
- Trip severity: from 80–100% load 8:1; from peak load 10:1; from full-speed-no-load 2:1 (Fig. 19, p.14). Worked example: 145 normal starts, 5 peaking-fast starts and 20 base-load trips a year → starts-based MF 1.8 (hot-section interval nearly halved, mostly from trips).
- Starts-based CI factors: As = 4.0 (B/E class) and 2.0 (F class) for certain start types (Fig. 40 area).
- Owner counter-view: a 6B DLN-1 running below its exhaust-temperature control curve saw a calculated interval gain of about 9% (19 months of data); GE says the part-load benefit is "not applicable" (CCJ column, 2025 [trade-press]).
- Rotor life: baseline rotor inspection for B, E and F class rotors at 5,000 fired starts; hours-based table lists 144,000 and 200,000 factored hours for F-class and B/E-class (extraction garbled: verify which is which); CCJ uses 200,000 h as the B/E rotor life; ex-Alstom GT13 E1/E2 rotors 144,000 OH minimum, GT24/GT26 150,000 OH; contact GE 1–2 years before rotor end of life; turning-gear time is a rotor-life factor on B/E units (GER-3620P Fig. 44–46, p.35–36 [OEM]).

### Siemens comparison (frames counted the same way)
Siemens HL: 33,000 EBH / 1,250 equivalent starts; SGTx-2000E with upgraded Si3D parts about 41,000 EOH / 1,500 starts (see [models/heavy-duty-non-ge](heavy-duty-non-ge.md)).

### Known issues and cases
| Case | Facts | Lesson | Source | Label |
|---|---|---|---|---|
| 7F turbine-wheel cracking (GE TIL 1945) | Inspection zones: stage 1–2 cooling slots at dovetail bottoms, lock-wire tabs, balance-weight groove. Advanced Turbine Support found 16 cracks, 0.04 in. to >2 in., from stage-1 cooling slots of the original design since 2013; in 2017 three units had wheels condemned. Rotors before 1997 lacked full shot-peen; after 1996 all F-class wheels fully peened. Slot profile: original (1995), contoured (2002), enhanced (2005); original most crack-prone. Inspect with buckets off at HGP or major, eddy-current array after steam/CO2 cleaning. Fix: blend, polish and peen + fluorescent penetrant; lock-wire tab blend in place; three or more consecutive cracked tabs → not OEM-approved, likely condemned | Ask for slot revision and wheel inspection history; "no plant manager can ever assume 'everyone knows this'" | CCJ No.53, 2Q 2017, p.28–30 | [trade-press] |
| Frame 5 (MS5001PA, DLN-1, 24.5 MW, cogen) | About 115,000 fired hours and 1,500 starts since 1997; 12 CIs, 6 HGPs, 3 majors; CI every 8,000 h; liquid-fuel parts removal 3 shifts out, 3 back. Oct 10, 2016 trip on high vibration: original row-2 bucket failed (stress corrosion cracking + fatigue). Turnkey outage combined with third major: on ratchet Nov 27, synchronized Dec 1. Converted to gas only (+280 kW from removed parasitic loads); electric valves; electronic overspeed test at 500 rpm; hot section upgraded for 32k-hour service; load-gear area 625F → about 400F after exhaust-seal repair | Keep spare HGP parts ("two of everything"); exhaust plenum access hatch; inspect exhaust duct at every CI; audit control logic before valve conversion | CCJ No.53, p.95–99 | [trade-press] |
| 7EA generator | Rewind at about 2,000 starts, under 15,000 h, about 30 years; running heaters offline "seems to matter" | Starts age generators too | CCJ No.81, 2025, p.61–62 | [trade-press] |
| 7EA generator breakers | Original GE Magne-Blast and PACS breakers often under-rated with cooling problems; "retrofill" replaces cell and breaker with a 5,000-A, 63-kA self-cooled breaker in under a week per position | Check breaker vintage | CCJ No.81, p.104–106 | [trade-press] |
| Towantic 7HA.01 | Inlet bleed heat flex hoses failed (TIL-2299); 15-ft exclusion zone blocked oil firing; explosion-proof cameras (four per GT compartment) restored dual fuel | Read TILs on HA units | CCJ No.81, p.68–70 | [trade-press] |
| Fairview 7HA | Chipping brushes cured by truing rings and a quick-change brush system with monitoring | — | CCJ No.81, p.73–74 | [trade-press] |
| Frame 7 LPC-type airfoil distress | Same corrosion-reduced-damping phenomenon as the LMS100 booster seen on some Frame 7s | — | CCJ No.53, p.84 | [trade-press] |
| 7FA air filtration | A baseload 7FA swallows 3.5 million lbm/h of air, >1,300 lb/yr of particles <10 µm; EPRI 4-year study of 15 7FAs: sharp gain F8 → E10 filters, smaller E10 → E12 | Filter class matters | CCJ No.53, p.88–90 | [trade-press] |
| 7F oil-firing tests | Skipping monthly verification oil firings (about $60,000/month for two units) saved more than $750,000 | — | CCJ No.53, p.100 | [trade-press] |
| Two Frame 6s at a refinery | Only 2 of 50 fuel transfers succeeded in six years with standard check valves; 100% over two years with water-cooled valves (vendor-linked) | Dual-fuel transfer reliability | CCJ No.81, p.94 | [vendor-claim] |

- Non-approved parts and repairs "may represent a significant risk"; warranties depend on approved practices (GER-3620P, p.4 [OEM]). Ask for the TIL compliance list.

### Overhaul cost (low confidence; canonical [data/prices](../data/prices.md))
| Scope | Cost | Source | Label |
|---|---|---|---|
| 7FA-class major overhaul | about $4–8M parts and labour plus 10–15% contingency | Vendor content, search summary | [vendor-claim] |
| Heavy-duty major, range | $2–18M depending on class and findings | Another vendor, search summary | [vendor-claim] |
| 7FA hot-gas-path parts set repair | about $1.5M | Sulzer-related article, search summary | [unverified] |
| OEM end-of-life assessment ending in a new rotor | about $25M | Same | [unverified] |
Use as "several million dollars per major, varies by unit". Major outages take weeks, casing open under a crane.

## Fleet, market and value

### Fleet (GE claims)
| Model | Fleet | Source | Label |
|---|---|---|---|
| 6B | >1,100 built, >90M running hours | GE Vernova catalog, 10/2025, p.55 | [OEM] |
| 6F.03 | >240 units sold, 11M hours | Catalog p.54 | [OEM] |
| 7F | >950 installed, "~175 GW of power in 11 countries" (printed twice; seems low), "workhorse of the F-Class fleet" | Catalog p.50; TM2500 web selector | [OEM] |
| 9F | ">450 units deployed to more than 40 countries" (catalog p.49) vs ">400 units" (web selector) | Catalog; web | [OEM] |
| 7HA | "more than 70 7HA gas turbines installed"; >2M operating hours (web) | Catalog p.48; web | [OEM] |
| GT13E2 | >190 units, >14M operating hours | Catalog p.51 | [OEM] |

### New-unit market (canonical: [concepts/market-2024-2026](../concepts/market-2024-2026.md), [data/lead-times](../data/lead-times.md), [data/prices](../data/prices.md))
| Signal | Value | Date | Source | Label |
|---|---|---|---|---|
| GE backlog + slot reservations | 29 GW backlog + 21 GW slots = 50 GW; "'26 and '27 are largely sold out, we are approaching filling out '28"; target 20 GW/yr deliveries from H2 2026 | 04/2025 | GE Q1 2025 earnings call, via APPA, 16 Jul 2025 | [trade-press] |
| GE GW under contract | 46 GW start-2025 → 83 GW end-2025 | 2025 | Trade press search summary | [unverified] |
| GE Q2 2026 | 116 GW backlog + slots; "now selling 2031 delivery slots"; about 53 GW firm, 63 GW reservations (search summaries) | 08/2026 | OilPrice.com, 22 Aug 2026 | [trade-press] |
| GE Q3 2026 | 116 → 122 GW; ≥130 GW expected by end-2026; quarter: 11 GW new contracts (8 GW slots, 3 GW orders), 13 GW slots converted, 5 GW shipped; about 64 GW firm / 58 GW reservations | 10/2026 | GE Vernova Q3 2026 release (SEC 8-K Ex. 99), 28 Oct 2026; Turbomachinery Mag, 29 Oct 2026 | [OEM] / [trade-press] |
| GE Q3 2026 pace | gas GW grew only 6 GW, slower than earlier in 2026 | 10/2026 | Utility Dive (search summary) | [trade-press] |
| Factory expansion | >$160M to raise large-frame output from about 50 to 70–80 units/yr by late 2026; Greenville SC expansion due by 2028 (Wood Mackenzie) | 2026 | Reuters via Magica, 9 Nov 2026; PGJ, 09/2026 | [trade-press] |
| Slot reservation fee | LG&E/KU paid GE Vernova $25M to hold a turbine for 2030 COD; slots may not be transferable | 2025 | GridLab Gas Turbine Costs Report, 09/2025, citing Kentucky PSC Case 2025-00045 testimony | [independent] |
| New heavy-duty / large CC lead time (US) | about 6 years; delivery talks 2030–31 | 11/2026 | Wood Mackenzie via Reuters/Magica, 9 Nov 2026 | [analyst] |
| Small/medium frame turbines | about 2 years | 09/2026 | Enverus via PGJ | [analyst] |
| Turbine share of CC cost | about 20–30%; turbine prices to reach $600/kW by end-2027, +195% since 2019 | 04/2026 | Wood Mackenzie press release, 1 Apr 2026 | [analyst] |
| EIA pre-surge reference | H-class simple-cycle plant 419 MW net: $836/kW total (equipment about $317/kW derived); H-class CC 2×2×1 1,227 MW $868/kW; 1×1×1 627 MW $921/kW (2023$) | 01/2024 | EIA / Sargent & Lundy | [gov] |
| GE H-class CC plant | about $2,400/kW | 05/2025 | Industry source to S&P (search summary) | [unverified] |

- One 7HA.03 (430 MW at 43.3%) vs about eight LM6000s: the frame is more efficient and cheaper per kW (EIA 2023, pre-surge: H-class SC about $836/kW, "about 840 dollars", roughly half the aero SC $1,606/kW), but one trip loses all 430 MW, while losing one of eight aeros cuts output by one-eighth (course synthesis from GE catalog and EIA).
- Used frames: brokers offer older Frame 5, 7EA and 9FA units as refurbished and relocated plants (USP&E inventory, search summary [broker]). Listing example: a GE PG6581B with about 170,000 hours and 298 starts, major overhaul in 2021 (Exapro [broker]). Popular fleets (7FA/7EA) resell, service and finance more easily (course research note H2 §5 [course-synthesis]). Bigger, newer machines are "more suited to eventually become a merchant grid asset" (Capstone's Jack Painter, PGJ 09/2026 [trade-press]).

## Buyers and real projects

| Project | Equipment | Facts | Source | Label |
|---|---|---|---|---|
| EDF Bouchain, France | 9HA.01 CC | 62.22% CC record (2016), >605 MW, full power <30 min | GE 2017 catalog | [OEM] |
| Towantic, CT | 7HA.01 2x1, 805 MW multi-shaft | See known issues | GE Vernova catalog, 10/2025, p.63; CCJ No.81 | [OEM] / [trade-press] |
| Baglan Bay, UK | First GE H, 9H, 50 Hz, 480 MW | Steam-cooled | Catalog p.12 | [OEM] |
| Net Zero Teesside, UK | 9HA.02 with EGR and CCS | up to 742 MW, up to 2 Mt CO2/yr | Catalog p.11, p.13 | [OEM] |
| LG&E/KU, Kentucky | GE turbine slot for 2030 COD | $25M reservation fee | GridLab, 09/2025 | [independent] |
| Green Country (3 × 1x1 F-class) | Lost about 20 MW of 795 MW contract capacity to degradation; OpFlex peak fire + AutoTune + duct firing (up to 3 MW per unit); test 801 MW | Upgrades recover capacity | CCJ No.53, p.20–21 | [trade-press] |
| 2 × 7FA LNG power island (study) | 647.8 MW CC at 58.5% | BC 2013 scenario | BC report, 03/2013 | [gov] |

Buyers: utilities and IPPs want frames for efficiency and low $/kW; data centers usually prefer many smaller units for redundancy and speed (course synthesis). Priority list includes frames of 400 MW and up for 60 Hz buyers: 7HA.03 (430 MW) and peers.

## Trader's checklist

1. Model number = frequency: 7 → 60 Hz, 9 → 50 Hz; 6B/6F geared both. Reject 9-series for 60 Hz buyers.
2. Exact model and dash rating (.01/.02/.03/.04/.05), and catalog edition (2017 vs 2025 ratings differ).
3. Hardware: PIP, AGP, Extendor, DLN version, 7F wheel cooling-slot revision (1995/2002/2005), rotor build date and shot-peen status.
4. Counters: fired hours, fired starts by type (part-load, base, peak, fast), trips by load band, fuel mix, peak-fire hours, water/steam injection hours, since each CI, HGP and major. Apply GE factors; a peaker with many trips is "older" than its hours.
5. Rotor: fired starts vs 5,000-start inspection; hours vs 144,000/200,000 factored hours; GE end-of-life assessment status.
6. Records: full outage history with workscope, OEM vs non-OEM parts, TIL compliance list, Mark V/VI counters, borescope reports.
7. For a new unit: is it a firm order or a slot? Transferability, payment schedule, delivery year, scope level (equipment only vs EEP vs turnkey).
8. For a used unit: relocation is a project: foundations, heavy haul (generator up to 390–425 t class), cranes, steam side, permits at the new site.
9. Generator: starts and age (7EA rewind case), breaker vintage (Magne-Blast/PACS).
10. Price the remaining interval: subtract the next HGP/major (several $M) if due.

## Conflicts and gaps

- **Ratings by edition (2017 → 2025):** 9HA.01 446 → 448 MW; 7HA.01 289 → 290; 7HA.02 372 → 384; 9HA.02 544 → 571 (UKERC 2016: 519 MW); 6F.03 82 → 88; 6B.03 44 → 45; 7E.03 91 → 90; 7F.05 241 MW at 39.8% → 239 MW at 38.5%; 9E.03 34.6% → 34.3%; 9HA.01 1x1 CC 659 → 680 MW. Quote the 2025 catalog and name the edition (fact-check log harmonised course figures to 448/290).
- **GER-3620P internal:** 6B.03/7E.03 HGP 24,000 h (Fig. 7 example) vs 32,000 h (Fig. 36, PIP hardware). Use the shorter figure for unknown hardware.
- **6F.03 interval:** catalog/web "32k" (combustion and HGP) vs GER-3620P Fig. 36 24,000 h. Likely hardware or edition difference; ask which applies.
- **Rotor-life table:** 144,000 vs 200,000 factored hours assignment to F vs B/E is garbled in extraction; verify against GER-3620P Fig. 44.
- **Frame turndown:** Mariposa FDOC (2010, applicant/agency text) says frames cannot run below about 60%; GE 2025 catalog gives GT turndown of 20–49% and 2x1 plant minimum loads of 15–27%. Different eras, definitions (emissions-compliant vs mechanical) and plant configurations.
- **First GE H-class year:** 2002 (UKERC) vs 2003 (GE catalog milestone).
- **Catalog internal:** GT13E2 2x1 ramp 28 (p.51) vs 36 MW/min (p.75); 6F.03 bottoming "3PRH" (1x1) vs "3PNRH" (2x1); 9F fleet >450 vs >400; 7F "~175 GW in 11 countries" looks low for 950 units.
- **Efficiency records:** GE Bouchain 62.22% "world record" (2016) vs Siemens HL ">64%" (2025) vs Joetsu 63.62% (Mitsubishi, 2022). All time-stamped OEM claims.
- **9F efficiency:** "only about 34 percent" (NETL handbook, early-1990s 9F) vs 37.8–41.1% (UKERC 2016 for 9F.03–9F.06).
- **Overhaul costs:** vendor and search-summary figures only; low confidence.
- **Gaps:** prices for used GE frames; 7HA.03 interval row in GER-3620P (not in the extracted table); 9HA.02 2x1 data beyond the catalog; current 7E/7EA used-market values; slot resale prices.

## Sources

- GE Vernova, Gas Power Products and Services catalog, GEA35421, 10/2025 (pp.7–16, 35–55, 61–78).
- GE Vernova web pages, ©2026 (product selector, frame one-liners).
- GE Power, 2017 Offerings catalog, GEA32624, 12/2016.
- GE Vernova, GER-3620P "Heavy-Duty Gas Turbine Operating and Maintenance Considerations", rev P, 2021.
- Green Gas Turbines, aero vs heavy-duty comparison, 12/2025 (updated 08/2026), citing GE 2025.
- Combined Cycle Journal No.53 (2Q 2017, "2018 Outage Handbook"); No.81 (2025); CCJ column on factored hours, 2025.
- UKERC/ETI (J. Davison), gas turbine review, 09/2016. NETL Gas Turbine Handbook ch.1.1, c.2006. GE for DOE/NETL NGGT study, 12/2001. DOE/NETL hydrogen turbine literature review, 08/2022. KTH MSc thesis (Sudiasa), 10/2023.
- SNC-Lavalin for BC Ministry of Environment, turbine emissions report, 03/2013.
- BAAQMD, Mariposa FDOC, 11/2010, p.11.
- Sutherland, Barnes, McCourtie, "Conversion of a GE 7FA From 60 Cycle to 50 Cycle Generation", ASME IJPGC 2003 (abstract).
- GE US Patent 5,694,026, "Turbine generator set without a step-down gear box".
- Siemens Energy, SGen-3000W fact sheet, 2021.
- GE Vernova Q3 2026 earnings release (SEC 8-K Ex. 99), 28 Oct 2026; APPA, 16 Jul 2025; OilPrice.com, 22 Aug 2026; Turbomachinery Magazine, 29 Oct 2026; Utility Dive, 10/2026.
- Wood Mackenzie press release, 1 Apr 2026; Reuters via Magica News, 9 Nov 2026; Pipeline & Gas Journal, 09/2026.
- GridLab / Energy Futures Group / Halcyon, "Gas Turbine Costs Report", 09/2025.
- EIA / Sargent & Lundy, Capital Cost and Performance Characteristics (AEO2025), 01/2024.
- TWI, generic inspection interval guidance (accessed 11/2026).
- Fact-check log of the course, 29 Nov 2026.
