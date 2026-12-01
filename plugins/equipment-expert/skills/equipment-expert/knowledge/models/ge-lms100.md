---
id: models/ge-lms100
title: GE LMS100 (intercooled aeroderivative)
type: model
covers: [LMS100, LMS100 PA, LMS100 PA+, LMS100PB+, intercooled gas turbine, supercore, peaker 100 MW, CPV Sentinel, Groton]
as_of: 2026-11
related: [models/ge-lm6000, models/ge-heavy-duty, concepts/gas-turbine-principles, concepts/cycles-and-steam-side, concepts/maintenance-and-life, data/maintenance-intervals]
---

# GE LMS100

The LMS100 ("LM" aero core + "MS" heavy-duty parts) is GE's intercooled 100–118 MW class machine: a low-pressure compressor taken from the 6FA frame, an external intercooler, a CF6-based "supercore" and a free 5-stage power turbine that drives the generator directly at 50 or 60 Hz. It has the highest simple-cycle efficiency in GE's aero line (about 43–44% net), an 8-minute start, fired-hours maintenance with no start penalty, and a cool exhaust that makes combined cycle a weak add-on. Fleet about 81 units (2024), GE-only support. Not on the typical priority list, but it appears on the market.

## At a glance

| Rating / source | MW (basis) | Hz / drive | SC efficiency / heat rate | Combustor, NOx | Start | Role | Source | Label |
|---|---|---|---|---|---|---|---|---|
| LMS100 PA+ (2025) | 112.9 / 115.8 MW net (50 / 60 Hz), ISO, incl. inlet/exhaust losses, excl. BOP | PT direct, 3,000 / 3,600 rpm, no gearbox | 43.0 / 43.9%; 7,935 / 7,773 Btu/kWh LHV (7,935 Btu/kWh = 8,372 kJ/kWh) | DLE or SAC, 25 ppm; PR 44.6 | 8 min | Peaker, cycling, mid-merit | GE Vernova LMS100 factsheet GEA35742, 09/2025; GE Vernova catalog, 10/2025, p.56, p.77 | [OEM] |
| GE web 2026 | "~116 MW", "~44%"; table shows 50 Hz 112.9 MW at 43% | — | 7,935 Btu/kWh (50 Hz) | — | 8 min | — | GE Vernova LMS100 web page, ©2026 | [OEM] |
| 2019 factsheet (PA+) | 117 / 117 MW net | 50 / 60 Hz | 43.5 / 44.3%; 7,925 / 7,718 Btu/kWh | SAC, NOx 25 ppm, CO 95/250 ppm @15% O2 | 8 min | — | GE LMS100 Power Plants factsheet GEA34349, 09/2019 | [OEM-old] |
| 2017 catalog | SC net 112 / 115 MW; GT gross at terminals 115 / 118 MW | 50 / 60 Hz | net 42.6 / 43.3% (8,007 / 7,887 Btu/kWh); gross 43.4 / 44.1% | — | 8 min | — | GE 2017 catalog (12/2016) | [OEM-old] |
| 2013 fact sheet (60 Hz) | 105.8 MW SAC / 101.2 MW DLE (decoded); "up to 44%" SC; heat rate 7,877 (SAC) / 7,816 (DLE) Btu/kWh LHV (decoded) | PT 3,600 rpm, 2-pole | about 43.3% (derived) | SAC / DLE | 10 min | Peaking, mid-range, base load | GE Power & Water LMS100 (60 Hz) fact sheet GEA18632B, 10/2013, reproduced in an EIPC report appendix; text decoded from corrupted encoding | [unverified] |
| 2003 launch, DLE | 98.7 MW (60 Hz) / 99 MW (50 Hz) gross at terminals, 0/0 losses, 59 °F | — | 46% / 45%; 7,509 Btu/kWh / 7,921 kJ/kWh | DLE, 25 ppm | 10 min | — | GE brochure GEA13640, 11/2003, p.7 | [OEM-old] |
| 2003 launch, SAC (water) | 102.6 / 102.5 MW | — | 44% / 44%; 7,813 Btu/kWh / 8,247 kJ/kWh | SAC + water, 25 ppm | — | — | Same | [OEM-old] |
| 2003 launch, SAC (steam) | 102.1 / 102.2 MW | — | 48% / 47%; 7,167 Btu/kWh / 7,603 kJ/kWh | SAC + steam | — | — | Same | [OEM-old] |
| 2003 launch, STIG | 112.2 / 110.8 MW | — | 50% / 50%; 6,845 Btu/kWh / 7,263 kJ/kWh | STIG | — | — | Same | [OEM-old] |

"a / b" in the 2003 rows = 60 Hz / 50 Hz as printed in the source table (60 Hz first); basis: generator terminals, 59 °F / 15 °C, 60% RH, zero inlet/exhaust losses, spec gas LHV 19,000 Btu/lb, NOx 25 ppm. Check: 3,412 ÷ 7,877 ≈ 43.3% (2013 SAC); 7,935 Btu/kWh → 43.0% as printed (2025, 50 Hz). Everywhere else "a / b" = 50 / 60 Hz.

## Identity and variants

- GE called it the first intercooled gas turbine system developed for power generation, combining frame and aeroderivative technology. Launch headline: 100 MW at 46% simple cycle, "10% higher than GE's highest simple cycle efficiency gas turbine available today"; also 39% at 50% power, 50% with STIG, 54% in CC (GE brochure GEA13640, 11/2003, p.2 [OEM-old]).
- Variants: four basic configurations (SAC water, SAC steam, SAC STIG, DLE); with intercooler type and duty GE counted 20 configuration choices. SAC is dual fuel; DLE gas only (GE 2003 brochure, p.5 [OEM-old]). Current product name PA+ (legacy name PA+ on the 2019 sheet). UKERC's 2016 database lists "LMS100PB+" at 43.9% (UKERC/ETI review, 09/2016, p.60–61 [independent]).
- First commercial operation: Groton, South Dakota, about 11 years before 2017 (CCJ No.53, 2Q 2017, p.80 [trade-press]).
- Naming trap: a BC regulatory report prints "GE LM100PA"; it means LMS100PA (SNC-Lavalin for BC Ministry of Environment, 03/2013, p.17 [gov]).
- New, unused 2008 LMS100PA units have been offered for resale ("Completa turbina de gas GE LMS100PA – disponibilidad inmediata") by Repowering Solutions; the flyer repeats GE launch claims without new data (Repowering Solutions flyer, undated [broker]).

## Design and package

| Module | Description | Source | Label |
|---|---|---|---|
| Low-pressure compressor (LPC) | First six stages of the MS6001FA heavy-duty compressor, with a volute sending air to the intercooler | GE 2003 brochure, p.3 | [OEM-old] |
| Intercooler | Air-to-air (finned-tube, A-frame, API 661; suits water-scarce sites) or air-to-water (shell-and-tube, API 660, TEMA C). Cooler air means less HPC work, and cooler turbine cooling air allows higher firing temperature | Same, p.2–3, p.5 | [OEM-old] |
| Supercore | HPC based on the CF6-80C2 compressor, strengthened for an overall pressure ratio of 42:1; combustor SAC or DLE2; HPT derived from CF6-80E1 (2-stage); 2-stage IPT drives the LPC through a mid-shaft and flexible coupling | Same, p.3–4 | [OEM-old] |
| Power turbine | 5-stage, aerodynamically coupled, designed for the LMS100; drives the generator from the hot end through an exhaust frame and aft shaft built to heavy-duty practice | Same, p.2–3 | [OEM-old] |
| Rotating systems | Three: LPC+IPT, HPC+HPT, free PT. 20 compressor stages, 9 turbine stages, 42.5:1 compression ratio (2017); PR 44.6 (2025) | GE 2017 catalog; GE Vernova catalog, 10/2025, p.77 | [OEM-old] / [OEM] |
| Frequency | Generator dual-rated 50 or 60 Hz with no gearbox; "very little power variation for up to 5% reduction in grid frequency" | GE 2003 brochure, p.5–6 | [OEM-old] |
| Controls | Dual-channel with cross-channel link, fiber-optic distributed I/O; GE claims 90% fewer site interconnects | Same, p.5 | [OEM-old] |
| Generator | 2-pole, 3-phase, brushless exciter with voltage regulator; 0.85 PF continuous; NEMA Class F insulation with Class B rise; air-cooled standard, TEWAC option | GE LMS100 fact sheet, 10/2013, p.3–4 (decoded) | [unverified] |
| Options | Synchronous condenser (with clutch), power system stabilizer, high-inertia generator, black-start diesel package | Same, p.4 (decoded) | [unverified] |
| Noise | Package 85 dBA average (2019); 80 dBA option planned (2003) | GE 2019 factsheet; 2003 brochure p.5 | [OEM-old] |
| Lineage comment | "Combines CF6-80E1 flight engine architecture with heavy frame components" | Engineering reference course R1 (not fact-checked) | [general-practice] |

- Pressure ratio "about 42 to 1" (2003, 42:1), 42.5:1 (2017, UKERC), 44.6 (2025). Overall PR above 40:1, lower compressor discharge temperature, higher firing temperature (engineering reference R1 [general-practice]).
- Package scope list for a complete LMS100 appears in the Repowering Solutions resale flyer (p.1–2) [broker]. Project noise and intercooler-fan engineering sheets from a 2007–08 LMS100 project (Sound Technologies 2008; Moore Fans 2007) exist in the source set (low relevance).
- **2013 fact sheet data (decoded from a corrupted text encoding; verify against the original PDF)** [unverified]: exhaust flow 497 lb/s (SAC) / 488 lb/s (DLE); NOx 25 ppm @15% O₂; 20-stage compressor (6 LP + 14 HP), 42:1 pressure ratio, 460 lb/s (209 kg/s) airflow; 2-stage HPT, 2-stage IPT, 5-stage PT; PT 3,600 rpm; 10-minute start; unrestricted daily starts; 15 kV-rated generator breaker option; black-start diesel option. **Package layout 73 ft (22.2 m) × 113 ft (34.4 m) [decoded]** (plan view with component list) — GE Power & Water LMS100 (60 Hz) fact sheet GEA18632B, 10/2013, p.3, reproduced as Appendix B of an EIPC report [unverified].

## Performance details

### Exhaust and combined cycle
| Item | Value | Source | Label |
|---|---|---|---|
| Exhaust temperature | 419 / 414 °C (2025; GT exhaust also printed 422/414 °C);  824 °F / 440 °C at 50 Hz and 810 °F / 432 °C at 60 Hz (2019); "below 800 °F (427 °C)" (2003) | GE Vernova catalog, 10/2025, p.56; GE 2019 factsheet; 2003 brochure p.5–6 | [OEM] / [OEM-old] |
| Exhaust mass flow | 234.5 kg/s (2019; sheet prints "516.9 lbs", per second, unit misprinted) | GE 2019 factsheet (repowering p.4) | [OEM-old] |
| Low exhaust benefit (GE 2003) | low-temperature SCR without tempering air, cheaper exhaust materials, smaller steam plant, up to 30 MW from duct firing | GE 2003 brochure, p.5–6 | [OEM-old] |
| 1x1 CC (2025) | 134.6 / 137.2 MW net at 51.4 / 52.0% | GE LMS100 factsheet, 09/2025 | [OEM] |
| 2x1 CC (2025) | 269.9 / 274.8 MW at 51.6 / 52.1% | Same | [OEM] |
| 1x1 / 2x1 CC (2019) | 142 / 140 MW at 51.6 / 52.1%; 284 / 281 MW at 51.6 / 52.1% | GE 2019 factsheet | [OEM-old] |
| 1x1 / 2x1 CC (2017) | 135 / 137 MW at 51.4 / 51.7%; 271 / 275 MW at 51.6 / 51.8% | GE 2017 catalog | [OEM-old] |
| CHP | >85% thermal efficiency using exhaust and air-to-water intercooler heat; intercooler waste heat can drive desalination at up to 3,000+ gpm | GE 2003 brochure p.6; 2019 factsheet | [OEM-old] |

- Trade-off: the cool exhaust (about 415 °C) leaves little heat for a steam cycle, so 1x1 CC gains little (about 137 MW, 52%). In CC the hot-exhaust SGT-800 and the DLE TM2500 beat the much more efficient LMS100 (course note from GE catalog tables [course-synthesis]). A turbine that is best in simple cycle is not best in combined cycle.

### Start, ramp, turndown, part load
| Item | Value | Source | Label |
|---|---|---|---|
| Start to full load | 8 min (2017 onward); 10 min (2003 brochure; 2013 fact sheet) | GE factsheet 09/2025; 2017 catalog; 2003 brochure p.3 | [OEM] / [OEM-old] |
| Ramp | 50 MW/min SC and 1x1; 100 MW/min 2x1. Sheets printing "up to 500 MW/minute" emergency ramp (2017, 2019, 2026 web) are a typo; 2025 factsheet says 50 | GE factsheet 09/2025; GE Vernova catalog, 10/2025, p.56 | [OEM] |
| Ramp (2017) | from 15 MW to full load in under 25 seconds | GE 2017 catalog | [OEM-old] |
| Ramp (%/min) | LMS100 44–46%/min (aeros 87–120%/min SC; frames 5–33%/min) | UKERC/ETI review, 09/2016, p.32 | [independent] |
| CC hot start | 30 min (1x1 and 2x1, rapid response) | GE factsheet 09/2025 | [OEM] |
| Turndown | GT emissions-compliant to 15% (2017); plant minimum load 28% (1x1 and 2x1, 2025); 13% (1x1) and 6% (2x1) in 2017 | GE 2017 catalog; GE factsheet 09/2025 | [OEM-old] / [OEM] |
| Part load | keeps 84% of full-load efficiency at 50% load (simple cycle keeps about 80% generally) | UKERC/ETI review, 09/2016, p.31 (Table 1) | [independent] |
| Hot-day lapse | "low hot-day lapse rate", "sustained hot-day power" from the intercooler; evaporative cooling option | GE 2003 brochure, p.3, p.5–6 | [OEM-old] |
| Synchronous condenser | With clutch: zero fuel, 8-min return from reactive to 100% real power | GE factsheet 09/2025; catalog p.56 | [OEM] |
| Frequency difference | 112.9 MW at 50 Hz vs 115.8 MW at 60 Hz: dual-rated means two ratings | GE factsheet 09/2025 | [OEM] |
| Starts | "no cost penalty for starts and stops" (2003); "unrestricted daily starts and stops" (2013); "short 15-minute cycles several times per day without affecting maintenance intervals" (GE aeros) | 2003 brochure p.3; 2013 fact sheet; Green Gas Turbines, 12/2025 | [OEM-old] / [unverified] / [OEM] |

- California fleet: LMS100s provide "2.8 GW ... with more than 1,400 MW/minute of ramping capability" (2019, 2025); 3 GW in 2017 (GE factsheets; catalog p.56 [OEM]).
- Fuel: up to 30% H2 (2025; "30%+" in catalog); zero-water option; dual fuel with fuel switching at full power (GE factsheet 09/2025; 2019 factsheet [OEM]).

## Emissions and fuel

- NOx 25 ppm (SAC water or DLE2) at the stack before SCR; CO 95/250 ppm @15% O2 (2019 SAC) (GE 2019 factsheet [OEM-old]). DLE 25 ppm (GE brochure GEA13640, 11/2003, p.7 [OEM-old]); DLE2 named as the LMS100 combustor in GE LM6000 Engine Session deck, 2010, p.137 [OEM-old].
- 2003 claim: 7–18% lower mass emission rate (lb/kWh) than the LM6000 at 25 ppm (GE 2003 brochure, p.5 [OEM-old]).
- Water injection costs the LMS100 only 0.6 points of SC efficiency (vs 1.4–1.9 for LM2500/LM6000) (UKERC/ETI review, 09/2016, p.21 [independent]).
- Mariposa's BACT survey listed peer LM6000/LMS100 plants at 2.5 ppm NOx 1-hr (e.g. CPV Sentinel) (Mariposa FDOC, BAAQMD, 11/2010, p.45 [permit]). Limits: [data/emission-limits](../data/emission-limits.md).
- ORAP 2015–16: the hot SCR caused the most forced-outage incidents (66) on 23 peaking LMS100s, mostly at three sites that could not control emissions (CCJ No.53, p.80–81 [trade-press]).

## Maintenance and life

| Item | Interval / value | Basis | Source | Label |
|---|---|---|---|---|
| On-site hot-section replacement | 25,000 h | Actual fired hours; "no multipliers for cycling are needed" | GE 2003 brochure, p.4; 2019 factsheet | [OEM-old] |
| Depot hot-section and PT overhaul | 50,000 h | Fired hours | Same | [OEM-old] |
| Next on-site hot section | 75,000 h | Fired hours | GE 2003 brochure, p.4 | [OEM-old] |
| Depot maintenance | 100,000 h | Fired hours | Same | [OEM-old] |
| 2005 service page | 50,000-h cycle = "about six years base load with 8,760 operating hours per year"; hot section and combustor refurbished at 25,000 h; whole engine overhauled at 50,000 h; liquid fuel adds two extra hot sections over six years, at 12,500-h intervals; "frequent starts and stops do not affect repair or overhaul intervals" | Garbled page in LM6000 deck | GE 2005 LMS100 services page embedded in LM6000 engine session deck, 2010, p.134 | [unverified] |
| Supercore swap | lease or spare supercore plus PT module installed in 24 h (2003); "can be exchanged in less than four days" (2026) | — | GE 2003 brochure p.4; GE Vernova web, 2026 | [OEM-old] / [OEM] |
| Lease engine | change-out 24–48 h; unscheduled lease engine delivered within 72 h | 2005 | LM6000 deck p.134 (garbled) | [unverified] |
| VSV/HPC containment (2017) | at first opportunity, then every 2,000 h or 225 starts, or annually: inspect VSV hardware, lever arms, torque IGV lever-arm nuts (SB 184), inspect IGV, S1, S2 inner shrouds and bushings | Fleet containment | CCJ No.53, 2Q 2017, p.84 | [trade-press] |
| Generator (aero/CT, BRUSH ladder) | annual or 8,000 h minor; Level 1 at 25,000 h; Level 2 at 50,000 h; Level 3 at 100,000 h rotor out; design life about 30 years | Vendor ladder | CCJ No.81, 2025, p.101–102 | [trade-press] |

The 2005 page also compared an LM6000PC at 43 MW with an LMS100 at 102 MW (same source [unverified]).

### Known issues and bulletins
| Issue | Detail | Fix | Source | Label |
|---|---|---|---|---|
| SAC combustor life | Did not meet original 25,000-h life goal; outer and inner liner cracks from thermal fatigue, growing by HCF, force engine removal | G14 combustor (SB 133): thicker liners, better cooling | CCJ No.53, p.84 | [trade-press] |
| HPT stage-1 blades | Mid-span trailing-edge erosion and cracking | SB 175 blades (better cooling); SB 174 improved stage-2 nozzles | Same | [trade-press] |
| LPC (booster) airfoil distress and liberation | Impact damage after original carbon-steel vane rings corroded, reducing damping (also seen on some Frame 7s) | SB 147 software + SB 144 hardware; no liberation since SB 144 | Same | [trade-press] |
| HPC stages 3–5 and VSVs | See containment above | SB 184 | Same | [trade-press] |
| FOD | Usually found at periodic borescopes | — | CCJ No.53, p.83 | [trade-press] |
| Human error | A variable-geometry blade installed turned 180 degrees came loose and "trashed the engine" | — | CCJ No.53 | [trade-press] |

- Reliability data, 23 peaking LMS100s, ORAP 11/2015–10/2016: availability 95.7%; forced-outage factor 1.7%; maintenance-outage factor 0.3%; planned-outage factor 2.2%; service factor 12.3%; 4.5 service hours per start. Forced-outage incidents: balance of plant 37%, package 33%, supercore 15%, LPC 10%, generator 4%, power turbine 1%. Forced-outage hours: package 41%, station 31%, LPC 17%, supercore 10%, generator 1%. LPC caused the most hours (917 h), about half from VBV trips. Lesson: on peakers most forced outages come from the package and balance of plant, not the core engine (CCJ No.53, p.80–81 [trade-press]).
- Reliability claims: 99.6% reliability, 96.7% availability, 99.7% start reliability (2019); 2003 targets 97.5% availability and 98.5% reliability (GE factsheet 2019; 2003 brochure p.4 [OEM-old]).
- Support: GE only, no authorized service providers; GE works with the Aero Alliance JV with Baker Hughes (CCJ No.81, 2025, p.26, p.34 [trade-press]). Allied Power performed 87 "over-the-wall" LMS100 engine swaps in eight years (CCJ No.81, p.64 [trade-press]). Cycling wears VSV bushings, actuator guides and rub buttons (Allied Power, CCJ No.81, p.64–65 [trade-press]).
- WTUI forum covers the LMS100 intercooler (CCJ No.81, p.58–63 [trade-press]).

## Fleet, market and value

| Date | Fleet | Source | Label |
|---|---|---|---|
| 01/2010 (ORAP 12 months) | 11 units averaging 1,308 h and 175 starts per year | GE LM6000 engine session deck, 2010, p.12 | [OEM-old] |
| 01/2017 | 61 units; >525,000 fleet hours and 78,500 starts by 31 Dec 2016 | CCJ No.53, p.80 | [trade-press] |
| 2019 | fleet hours 742,897 | GE 2019 factsheet | [OEM-old] |
| start of 2024 | 81 units | CCJ No.81, p.26 | [trade-press] |

- Duty: the most start-heavy GE aero in the ORAP data (about 7.5 h per start in 2010 averages) [course-synthesis from GE 2010 data].
- Marketing claim: "highest simple cycle efficiency gas turbine in the world" (2019, 2025 factsheets; catalog p.56); 2026 web softens to "one of the highest". The SGT-A65 (43.8% gross, 2019) and 9HA.02 (43.9% net, 2017) are in the same range [vendor-claim].
- Value: GE-only support narrows service options and may affect financing and price (course synthesis). No public price signal specific to the LMS100 in the inputs. General price data: [data/prices](../data/prices.md).
- Lineage experience claimed in 2013: CF6-80 engines "more than 100 million hours"; F-technology units "more than eight million hours" — GE LMS100 (60 Hz) fact sheet GEA18632B, 10/2013 (decoded) [OEM-old]. Dated vendor figures.

## Buyers and real projects

| Project | Equipment | Facts | Source | Label |
|---|---|---|---|---|
| CPV Sentinel, California | 8 × LMS100, 800 MW simple cycle | Peaker | GE Vernova LMS100 web page; GE 2017 catalog | [OEM] |
| Groton, South Dakota | LMS100 | First commercial operation, about 2006 | CCJ No.53, p.80 | [trade-press] |
| California fleet | 2.8 GW | >1,400 MW/min ramping | GE factsheets 2019, 2025 | [OEM] |
| Users (GE 2013) | Utilities, municipalities and IPPs | Simple cycle, cogeneration, combined cycle; peaking, mid-range and base load | GE 2013 fact sheet (decoded) | [unverified] |

Applications per GE: peaking and mid-range, CC, CHP, STIG with variable steam split between turbine and process (GE 2003 brochure, p.6 [OEM-old]).

## Trader's checklist

1. Which rating and basis: PA vs PA+, 2003 gross vs 2025 net; SAC (water or steam), STIG or DLE2; 50 or 60 Hz (two different ratings, same hardware family, no gearbox).
2. Intercooler type (air-to-air vs air-to-water) and its condition; site water for air-to-water and for water injection.
3. Fired hours since hot section and since depot overhaul (25,000 / 50,000 h); liquid-fuel hours (extra hot sections at 12,500 h intervals on liquid per the 2005 page).
4. Bulletins: SAC replaced by G14 combustor (SB 133)? SB 175/174 HPT parts? SB 144/147 LPC fix? SB 184 VSV checks?
5. Supercore and PT serials vs package and permit; lease-supercore history.
6. Support: GE-only. Confirm GE will contract service on the unit before quoting.
7. Clutch / synchronous condenser option fitted? Adds grid-service value.
8. CC offers: expect only about 52%; compare with alternatives before paying for a steam side.
9. Reject any ramp figure of 500 MW/min.

## Conflicts and gaps

- **Ratings over time:** 2003 about 100 MW at 46% (DLE 98.7 MW, gross, zero losses); 2017 GT 115/118 MW gross, SC net 112/115 MW; 2019 117/117 MW net at 43.5/44.3%; 2025 112.9/115.8 MW net at 43.0/43.9%. Differences come from basis (gross vs net, losses) and product updates (PA → PA+). The 46% DLE figure was never repeated.
- **1x1 CC at 50 vs 60 Hz:** 2019 shows 50 Hz higher (142 vs 140 MW); 2017 and 2025 show 60 Hz higher. Likely a 2019 sheet quirk.
- **Ramp 500 vs 50 MW/min:** 500 is a long-running typo (2017, 2019, 2026 web); use 50 (fact-check log).
- **Start:** 10 min (2003, 2013) vs 8 min (2017 onward).
- **Plant minimum load:** 13% (1x1) / 6% (2x1) in 2017 vs 28% in 2025; possibly a definition change (emissions-compliant or not).
- **California fleet:** 3 GW (2017) vs 2.8 GW (2019, 2025).
- **Supercore swap:** 24 h (2003, with PT module) vs under four days (2026 web).
- **Pressure ratio:** 42:1 (2003), 42.5:1 (2017), 44.6 (2025).
- **Exhaust temperature:** <427 °C (2003), 440/432 °C (2019), 419/414 °C (2025).
- **2013 fact sheet data** were decoded from a corrupted text encoding; verify against the original PDF before quoting.
- **Gaps:** price signals specific to the LMS100; current hot-section cost; DLE2 current NOx and turndown; generator data from a current (non-decoded) document.

## Sources

- GE Vernova, LMS100 Aeroderivative Package factsheet (PA+), GEA35742, 09/2025.
- GE Vernova, Gas Power Products and Services catalog, GEA35421, 10/2025 (p.56, p.77).
- GE Vernova, LMS100 web page, ©2026.
- GE, "LMS100 Power Plants" factsheet, GEA34349, 09/2019 (in Repowering Solutions resale flyer, p.4).
- GE Power, 2017 Offerings catalog, GEA32624, 12/2016.
- GE Power & Water, LMS100 Gas Turbine (60 Hz) fact sheet, GEA18632B, 10/2013 (reproduced as Appendix B of an EIPC report; decoded).
- GE Power Systems, "GE's New Gas Turbine System: Designed to Change the Game in Power Generation", GEA13640, 11/2003.
- GE LMS100 services page (2005), embedded in GE LM6000 Engine Session deck, 2010, p.134.
- GE LM6000 Engine Session deck, 2010, p.12 (ORAP).
- Combined Cycle Journal No.53 (2Q 2017), p.72–84; No.81 (2025), p.26, p.34, p.58–65, p.101–102.
- UKERC/ETI (J. Davison), gas turbine review, 09/2016.
- Green Gas Turbines, aero vs heavy-duty comparison, 12/2025 (updated 08/2026).
- BAAQMD, Mariposa FDOC, 11/2010, p.45.
- SNC-Lavalin for BC Ministry of Environment, 03/2013, p.17.
- Repowering Solutions, LMS100PA resale flyer (undated).
- Fact-check log of the course, 29 Nov 2026.
