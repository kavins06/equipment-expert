---
id: data/model-ratings
title: Master model-ratings lookup (gas turbines and gas engines)
type: data
covers: [ratings, MW, heat rate, efficiency, ISO rating, net vs gross, 50/60 Hz, LM2500, LM2500XPRESS, TM2500, LM6000, LMS100, PE6000, SGT-A05, SGT-A35, SGT-A45, SGT-A65, FT8, FT4000, SGT-400, SGT-600, SGT-700, SGT-750, SGT-800, Taurus, Mars, Titan, Mercury 50, H-25, 6B, 6F, 7E, 9E, 7F, 9F, GT13E2, 7HA, 9HA, SGT5, SGT6, GT24, GT26, M501, Wärtsilä 34SG, 50SG, Bergen B36:45, Jenbacher J620, J920, J624, Caterpillar, mtu]
as_of: 2026-11
related: [concepts/technology-selection, models/reciprocating-engines, models/ge-lm2500-tm2500, models/ge-lm6000, models/ge-lms100, models/ge-heavy-duty, models/proenergy-pe6000, models/siemens-industrial, models/siemens-aero, models/heavy-duty-non-ge, models/solar-turbines, models/mitsubishi-aero-and-h25, concepts/ratings-and-performance, data/maintenance-intervals]
---

# Master model-ratings lookup

## How to use

- **One row per model, rating version and frequency (or source edition).** The same model appears several times when sources or editions differ. Always quote the row's date and basis with the number.
- **Default basis:** gas turbine ratings are ISO (15 °C / 59 °F, sea level, 60% RH, natural gas, LHV) unless the Basis column says otherwise. **Net** = after inlet/exhaust losses (and, for some, auxiliaries); **gross** = at the generator terminals, usually with no inlet/exhaust loss; **shaft** = mechanical output (marine or mechanical drive), always higher than electrical. GE Vernova aero package figures are mostly net with inlet/exhaust losses and no balance of plant; GE Vernova heavy-duty figures are net plant; Siemens/Omterra simple-cycle figures are gross; engine figures are at the generator terminals with about 5% tolerance (Wärtsilä at 25 °C air).
- **"a / b" in one cell** = 50 Hz / 60 Hz unless marked. Efficiency = 3,412 ÷ heat rate (Btu/kWh) = 3,600 ÷ heat rate (kJ/kWh); 1 Btu/kWh = 1.055 kJ/kWh.
- **Labels:** Solar Turbines figures come from Solar product pages seen only in a search index (downloads blocked); they carry [OEM] but must be checked against a current datasheet before quoting. Rows labelled [unverified] are single weak sources, garbled or internally inconsistent.
- **These are reference ratings, not site ratings or guarantees.** Translate to the buyer's site ([concepts/ratings-and-performance](../concepts/ratings-and-performance.md)). Canonical detail lives in each model file; this table is the lookup.
- **"—"** = no figure in the sources; ask the seller for the datasheet.

## 1. GE aeroderivatives

### 1.1 LM2500 family

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| LM2500 (base) | GT | 50 / 60 | 23.8 / 24.8 MW | gross GT, ISO | 33.9 / 35.1% | PR 19:1; 16 compressor + 6 turbine stages; first marine use 1969; GT turndown 50%, ramp 30 MW/min, hot start 10 min | 12/2016 | GE "Gas Power Systems 2017 Offerings" catalog (GEA32624) | [OEM-old] |
| LM2500 (base) | DLE | 50 / 60 | 22.4 / 23.2 MW | gross GT, ISO | — | NOx 15 ppm | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM2500 (base) | lineup floor | — | 24 MW | catalog statement | — | "from a 24 MW LM2500 to a 1600+ MW 2x1 9HA.02" | 10/2025 | GE Vernova Gas Power catalog (GEA35421) p.16 | [OEM] |
| LM2500 (base) | marine, at launch | — | 27,500 shp | shaft | — | 16-stage compressor; 30 fuel nozzles; 2-stage HPT; 6-stage PT | 1969 (doc 2006) | GE "Technological Evolution of a Popular Aeroderivative", 11 May 2006 | [OEM-old] |
| LM2500 | 1983 uprate | — | 29,500 shp | shaft | better heat rate | +3% power; early-1990s uprate ~+3% more | 1983 (doc 2006) | GE 2006 backgrounder | [OEM-old] |
| LM2500 (base) | current marine | — | 33,600 shp (25.1 MW) | shaft | 37% | — | accessed 11/2026 | Wikipedia "General Electric LM2500" (citing GE data sheets) | [unverified] |
| LM2500 (base) | genset | 60 | about 24 MW | electrical | 36% | PT 3,600 rpm direct to 2-pole 60 Hz generator | accessed 11/2026 | Wikipedia | [unverified] |
| LM2500+ | marine | — | 40,500 shp (30.2 MW) | shaft | 39% | zero stage added → 17 stages; developed from 1995, first unit 1998 (Dordrecht); "25% to 30% more power"; SC eff. "in excess of 39%" | 2006 | GE 2006 backgrounder; Wikipedia | [OEM-old] |
| LM2500+ | genset | 60 | about 29 MW | electrical | 38% | 200 units operating by 2006 (170 industrial, 30 marine) | accessed 11/2026 | Wikipedia; GE 2006 | [unverified] |
| LM2500+G4 | marine | — | 47,370 shp (35.3 MW) | shaft | 39.3% | introduced Nov 2005; +6% airflow over the +; watch for PGT25+ mechanical-drive builds at ~6,400 rpm (high-speed PT 3,050–6,405 rpm) | 2006 | GE 2006 backgrounder; Wikipedia | [OEM-old] |
| LM2500+G4 | GT | 50 / 60 | 34.5 / 37.1 MW | gross GT, ISO | 35.3 / 37.2% | PR ≈24.6 / 24.7; 17 compressor + 6 turbine stages; hot start 10 min | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM2500XPRESS+G5 DLE (25 ppm) | SC | 50 / 60 | 36.3 / 36.8 MW | net, ISO, incl. inlet/exhaust losses, no BOP | 39.0 / 39.5% | PR 25.6 / 25.8; exhaust 552 / 549 °C; 5-min start; H₂ 35% | 10/2025 | GE Vernova catalog p.58, p.76 | [OEM] |
| LM2500XPRESS (G4/G5 DLE UPT) | SC range | — | 33.9–36.8 MW | net, ISO | 38.9–39.8% | 2x1 CC up to 104.3 MW at 56.2%; 10 modules, 95% factory-built; 27 vs 130+ interconnects | 10/2025 | GE Vernova catalog p.58 | [OEM] |
| LM2500XPRESS | headline | — | ~37 MW | SC | ~40% | 5-min start; "<30 days installation"; "up to 75% H₂" (SAC with package changes) | ©2026 | GE Vernova LM2500 web page | [vendor-claim] |
| LM2500XPRESS | 2022 release | — | — | SC / CC | up to 39.5% SC; 54.4% CC | — | 2022 | GE release (index only) | [unverified] |
| LM2500XPRESS | per unit as reported (Crusoe/Stargate) | — | ~35 MW (GE) vs 34 MW (Tom's Hardware) | as reported | — | 29 units "nearly 1 GW"; totals 986 MW vs 1.015 GW (DCD, index only) | 07/2025 | GE Vernova, 24 Jul 2025; Tom's Hardware, 25 Jul 2025 | [OEM] [trade-press] |

### 1.2 TM2500 (trailer-mounted LM2500 family)

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| TM2500 SAC | SC | 50 | 34.6 MW | net, ISO | 34.8%; 9,814 Btu/kWh (10,354 kJ/kWh) | PR 26.4; exhaust 530 °C, 96.9 kg/s; NOx 25 / CO 57 ppm (water injection); 5-min fast start; generator 11.5 kV | 09/2025 | GE Vernova TM2500 factsheet (GEA35745); catalog p.59, p.76 | [OEM] |
| TM2500 SAC | SC | 60 | 36.9 MW | net, ISO | 36.4%; 9,377 Btu/kWh (9,893 kJ/kWh) | PR 26.5; exhaust 526 °C, 96.5 kg/s; generator 13.8 kV; H₂ 75% (+G4 SAC, package changes) | 09/2025 | same | [OEM] |
| TM2500 DLE (LM2500+G4) | SC | 50 | 34.5 MW | net, ISO | 39.5%; 8,648 Btu/kWh (9,124 kJ/kWh) | PR 25.2; exhaust 525 °C, 92.5 kg/s; NOx 25 / CO 25 ppm, no water; H₂ 35% | 09/2025 | same | [OEM] |
| TM2500 DLE (LM2500+G4) | SC | 60 | 34.4 MW | net, ISO | 39.9%; 8,557 Btu/kWh (9,028 kJ/kWh) | PR 24.7; 90.4 kg/s | 09/2025 | same | [OEM] |
| TM2500 DLE | SC (older edition) | 50 / 60 | 34.2 / 34.3 MW | net; 0.90 PF, 13.8 kV (60 Hz) / 11.5 kV (50 Hz), 100% CH₄ at 80 °F | 39 / 39.6%; 8,707 / 8,584 Btu/kWh | ramp 20 MW/min; cold start 5 min | 03/2025 | GE Vernova TM2500 DLE brochure (GEA31885B) p.5 | [OEM] |
| TM2500 | GT (2017) | 50 / 60 | 34.3 / 37.1 MW | gross GT, ISO | 35.3 / 37.2% | PR 24.5 / 24.7; exhaust 517 / 510 °C; "5-minute start" (plant page) vs 10 min hot start (table) | 12/2016 | GE 2017 catalog | [OEM-old] |
| TM2500 | SC (2017) | 50 / 60 | 33.6 / 35.9 MW | net, ISO | — | about 31 MW on a 30 °C hot day (belongs to the 35.9 MW rating) | 12/2016 | GE 2017 catalog | [OEM-old] |
| TM2500 | headlines | — | "~37 MW", "up to 37 MW" (= SAC 60 Hz); "up to 36 MW" (GE Vernova catalog, 10/2025, p.16); ">34 MW" (GE TM2500 DLE brochure GEA31885B, 03/2025) | various | — | — | 2025 | GE Vernova catalog, factsheet, brochure | [OEM] |
| TM2500+ | launch | 50 / 60 | "up to 34 MW" | — | "41.1%" (inconsistent: do not use) | Brush 170ER generator; water injection to 25 ppm; <10 min; two trailers; +30% power from a 75% smaller footprint | 12/2008 | GE Energy press release, 2 Dec 2008 | [OEM-old] |
| TM2500 "GEN8" | rental-fleet label | 50 / 60 | "up to 35 MW" | — | — | gas, LPG, diesel; full capacity <10 min; not a GE model name | 2025 (upload path 2025-09) | APR Energy brochure (index only) | [vendor-claim] |
| TM2500 | as leased (Fermi America) | — | 22.5 MW each (7 units = 157.5 MW nameplate) | lessor nameplate | — | basis not stated: ask | 11/2025 | Modern Power Systems, 3 Nov 2025 | [trade-press] |
| TM2500 | as sold (PREPA) | — | "approximately 25 MW" each (14 units) | as stated in sale | — | closed 15 Mar 2024 | 08/2026 | Puerto Rico Energy Bureau Resolution and Order, Case MI2024-0005 | [gov] |

### 1.3 LM6000 family

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| LM6000 PC SAC | SC | 50 / 60 | 46.5 / 46.8 MW | net, ISO | 39.5 / 39.8% | PR 31.4; exhaust 444–447 °C, ~132 kg/s; NOx 25 / CO 89 ppm | 10/2025 | GE Vernova catalog p.76 | [OEM] |
| LM6000 PC SAC Sprint | SC | 50 / 60 | 50.7 / 51.1 MW | net, ISO | 39.6 / 39.7% | PR 32.8 / 32.6; exhaust 449 / 454 °C; NOx 25 ppm; H₂ up to 100% (SAC); 5-min start; GT turndown 25% (SAC) | 10/2025 | GE Vernova catalog p.57, p.76 | [OEM] |
| LM6000 PF DLE | SC | 50 / 60 | 45.4 / 45.3 MW | net, ISO | 43.1 / 43.5% | PR 31.7; exhaust 459–461 °C; NOx 15 ppm; GT turndown 50%; H₂ up to 35% (DLE) | 10/2025 | GE Vernova catalog p.76 | [OEM] |
| LM6000 PF DLE Sprint | SC | 50 / 60 | 49.0 / 49.2 MW | net, ISO | 41.2 / 41.4% | PR 33.0; exhaust 453–456 °C; NOx 15 ppm | 10/2025 | GE Vernova catalog p.77 | [OEM] |
| LM6000 PF+ Sprint (25 ppm) | SC | 50 / 60 | 54.0 / 53.8 MW | net, ISO | 41.4 / 41.3% | PR 34.3; exhaust 496 °C | 10/2025 | GE Vernova catalog p.77 | [OEM] |
| LM6000 PF+ DLE Sprint (25 ppm) | SC | 50 / 60 | 57.0 / 56.9 MW | net, ISO | 41.0% | PR 35.4; exhaust 488 °C, ~142–146 kg/s; "~57 MW", "41% SC" headline; sometimes sold as VELOX | 10/2025 | GE Vernova catalog p.57, p.77 | [OEM] |
| LM6000 PF+ SPRINT | SC | — | 56.9 MW | net | 41.0% | 5-min start; plant ramp 30 MW/min; 1x1 75.8 MW at 54.9% | 09/2025 | Green Gas Turbines 2026, citing GE 09/2025 factsheet | [trade-press] |
| LM6000PF | power generation | 50/60 (3,600 rpm) | 43.3 MWe | ISO 15 °C, no inlet/exhaust losses | 41.2% | DLE 1.5, 15 ppm; exhaust 457 °C | 2021 | Baker Hughes LM6000PF overview, p.5 | [OEM] |
| LM6000PF | mechanical drive | — | 44.1 MW (text says "44.5 MW shaft power") | shaft | 41.4% | exhaust 463 °C; 3,600 rpm | 2021 | Baker Hughes 2021 p.3, p.5 | [OEM] |
| LM6000PF+ | power generation | — | 52.5 MWe | ISO, no losses | 41% | DLE 1.5, 25 ppm; exhaust 496 °C; 3,930 rpm | 2025 | Baker Hughes LM6000PF+ overview, p.5 | [OEM] |
| LM6000PF+ | mechanical drive | — | 53.8 MW | shaft | 42% | exhaust 498 °C | 2025 | Baker Hughes 2025 | [OEM] |
| LM6000 PC (marine) | — | 60 (3,600 rpm) | 46,123 kW (61,851 shp) | shaft, 59 °F, sea level, no losses | 8,224 Btu/kWh; "42%" headline | exhaust 130 kg/s, 456 °C; bare engine 7,411 kg | ©2025 | GE Aerospace LM6000 marine datasheet p.1 | [OEM] |
| LM6000 PG (marine) | — | (3,850 rpm) | 52,689 kW (70,656 shp) | shaft, no losses | 8,279 Btu/kWh | exhaust 139 kg/s, 494 °C | ©2025 | GE Aerospace datasheet p.1 | [OEM] |
| LM6000 (52) SAC | GT / SC | — | GT 46 MW, 52 MW with SPRINT; SC net 45 / 50 MW | gross GT; net SC | GT 40.3% (8,458 Btu/kWh); SC net 39.4% | PR 29.6; exhaust 824 °F / 440 °C; NOx 25 | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM6000 (59) SAC | GT / SC | — | GT 56 / 59 MW; SC net 55 / 57 MW | gross GT; net SC | 40.0%; SC net 39.3% | PR 33.5; exhaust 879 °F / 470 °C | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM6000 DLE (50) | GT / SC | — | GT 45 / 50 MW; SC net 44 / 49 MW | gross GT; net SC | 42.1%; SC net 41.2% | PR 29.8; NOx 15 ppm | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM6000 DLE (57) | GT / SC | — | GT 53 / 57 MW; SC net 51 / 55 MW | gross GT; net SC | 41.7%; SC net 40.9% | PR 32.1; exhaust 932 °F / 500 °C; NOx 25 ppm | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM6000 PD SPRINT (DLE) | ISO | 60 | up to 50.0 MW | ISO, SPRINT on | — | SPRINT ≈22 gpm demin water; SPRINT water erodes stage-0 LPC blades (seen at ~55,000 h TSN) | 09/2008 | GE–Empresa Eléctrica Nueva Esperanza contract, SEC Exhibit 10.11, 26 Sep 2008, Att. 1 | [OEM-old] |
| LM6000 PD-SPRINT DLE | site guarantee | 60 | 47,925 kW | generator terminals; 89.8 °F, inlet chilled to 46 °F, 120 ft, 13.8 kV, new and clean | 8,355 Btu/kWh (8,815 kJ/kWh) LHV | LDs $785/kW short, $13,550 per Btu/kWh over | 09/2008 | same, Att. 6 | [OEM-old] |
| LM6000 PC | brochure, ISO | 60 (3,600 rpm) | 43,850 kW | ISO | 8,468 kJ/kWh; "up to 42%" SC, ">52%" CC | PR 28.5; 275 lb/s; exhaust 851 °F; >1,000 units, 21 M hours | 2022 | NMED La Luz Title V renewal application (Trinity for PNM), p.50 | [permit] |
| LM6000 PC | Wikipedia | — | >43 MW; LP rotor 54,610 shp (40,720 kW) at 3,600 rpm | ISO; shaft | ~42% LHV | — | edited 02/2026 | Wikipedia "General Electric LM6000" | [unverified] |
| LM6000 family heritage | PA, PB | — | ~40 MW | chart | — | PA/PC/PG = SAC; PB/PD/PF/PH = DLE | 2010 | GE LM6000 engine session deck, p.115 | [OEM-old] |
| LM6000 family heritage | PC, PD | — | ~43–45 MW | chart | — | — | 2010 | same | [OEM-old] |
| LM6000 family heritage | PC/PD SPRINT, PF SPRINT (15 ppm) | — | ~50 MW | chart | — | — | 2010 | same | [OEM-old] |
| LM6000 PG (SAC) / PH (DLE) | — | 50 / 60, gearbox at both (LP 3,930 rpm) | ~55–60 MW ("25% simple cycle power push to 55MW") | chart | — | >93% part commonality with PC | 2010 | GE deck p.115–118, p.148 | [OEM-old] |
| LM6000 PA/PB/PD flange-to-flange upgrade | — | — | 40–60 MW | — | 42% | start <5 min; CC 140 MW at +55%; SAC→DLE conversion | 10/2025 | GE Vernova catalog p.44 | [OEM] |
| LM6000 PC (vs LMS100) | 2005 service page | — | 43 MW | — | — | garbled source | 2005 (deck 2010) | GE deck p.134 | [unverified] |
| LM6000 | handbook figures | — | 40 MW (about 6 tons) | — | 40% (HB); 41.2% (2001); 40.1–42% by variant (UKERC) | — | c.2006 / 2001 / 2016 | NETL handbook p.35; GE NGGT study for DOE p.24; UKERC p.60 | [gov] [independent] |
| LM6000VELOX | Whyalla plant | — | 200 MW from four turbines (100% H₂ plant) | plant | — | TVA Kingston 16 units | 10/2025 | GE Vernova catalog p.11, p.13 | [OEM] |

### 1.4 LMS100 (intercooled)

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| LMS100 PA+ | SC | 50 / 60 | 112.9 / 115.8 MW | net plant, ISO, inlet/exhaust losses, no BOP | 43.0 / 43.9%; 7,935 / 7,773 Btu/kWh (7,935 = 8,372 kJ/kWh) | PR 44.6; exhaust 419 / 414 °C (cheat-sheet rounding ~415 °C; 1x1 CC only ~137 MW at 52%); 8-min start; ramp 50 MW/min SC (never 500); 2x1 100 MW/min; H₂ 30%+; synchronous-condenser clutch | 09/2025 | GE Vernova LMS100 factsheet (GEA35742); catalog p.56, p.77 | [OEM] |
| LMS100 | headline | — | "~116 MW" | SC | "~44%" | 8 min; supercore exchange "<4 days" | ©2026 | GE Vernova LMS100 web page | [OEM] |
| LMS100 | SC (2019) | 50 / 60 | 117 / 117 MW | net | 43.5 / 44.3%; 7,925 / 7,718 Btu/kWh | exhaust 440 / 432 °C (824 / 810 °F), 234.5 kg/s; NOx 25, CO 95/250 ppm; 85 dBA | 09/2019 | GE "LMS100 Power Plants" factsheet (GEA34349) | [OEM-old] |
| LMS100 | GT (2017) | 50 / 60 | 115 / 118 MW | gross GT at terminals | 43.4 / 44.1% | 20 compressor / 9 turbine stages; PR 42.5 | 12/2016 | GE 2017 catalog | [OEM-old] |
| LMS100 | SC (2017) | 50 / 60 | 112 / 115 MW | net plant | 42.6 / 43.3%; 8,007 / 7,887 Btu/kWh | GT turndown 15% | 12/2016 | GE 2017 catalog | [OEM-old] |
| LMS100 DLE | launch | 60 / 50 | 98.7 / 99 MW | gen. terminals, 59 °F, 60% RH, zero losses, NOx 25 ppm | 46% (7,509 Btu/kWh) / 45% (7,921 kJ/kWh) | 2003 headline "100 MW at 46%" | 11/2003 | GE LMS100 brochure (GEA13640) p.7 | [OEM-old] |
| LMS100 SAC (water) | launch | 60 / 50 | 102.6 / 102.5 MW | as above | 44% (7,813 Btu/kWh) / 44% (8,247 kJ/kWh) | — | 11/2003 | same | [OEM-old] |
| LMS100 SAC (steam) | launch | 60 / 50 | 102.1 / 102.2 MW | as above | 48% (7,167 Btu/kWh) / 47% (7,603 kJ/kWh) | — | 11/2003 | same | [OEM-old] |
| LMS100 STIG | launch | 60 / 50 | 112.2 / 110.8 MW | as above | 50% (6,845 Btu/kWh) / 50% (7,263 kJ/kWh) | — | 11/2003 | same | [OEM-old] |
| LMS100PB+ | database | — | — | SC | 43.9% | — | 2016 | UKERC p.60–61 | [independent] |

### 1.5 Other aero-class machines (GE-core derivatives and new entrants)

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| ProEnergy PE6000 | per unit | 60 | 48,972 kW | net, after auxiliaries and GSU losses, at HV bushings | — | overhauled CF6-80C2 cores + new LP parts; delivery voltage up to 500 kV | 01/2026 | PROENERGY turnkey brochure | [OEM] |
| ProEnergy PE6000 | per unit | — | about 48 MW | as reported | — | 75 packages since 2020; sold as two-turbine blocks; 13 units (650 MW) to Crusoe, Apr 2026 | 10/2025 | IEEE Spectrum, 20 Oct 2025; TechRepublic, 17 Dec 2025 | [trade-press] |
| Boom Supersonic "Superpower" | per unit | — | 42 MW | as announced | — | 1.21 GW signed with Crusoe | 04/2026 | Baxtel, 29 Apr 2026 | [vendor-claim] |
| GE LM1500 | historic | — | 13.3 MW | — | — | derived from the J79 | (milestone) | GE Vernova catalog p.12 | [OEM] |

## 2. Siemens / Omterra aeroderivatives

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| SGT-A35 (OGT-A35) | GT62 DLE | geared (4,800 rpm) | 31.8 MW | gross, ISO, no intake/exhaust loss | 37.8%; 9,535 kJ/kWh | PR 22.0; 97.7 kg/s; 487 °C; DLE NOx 25 ppm | ©2026 | Omterra OGT-A35 page | [OEM] |
| SGT-A35 | GT62 | geared (4,800 rpm) | 32.1 MW | as above | 38.0%; 9,473 kJ/kWh | PR 22.6; 98.6 kg/s; 483 °C | ©2026 | same | [OEM] |
| SGT-A35 | GT61 34 MW DLE | geared (4,850 rpm) | 33.7 MW | as above | 39.1%; 9,199 kJ/kWh | PR 22.4; 97.8 kg/s; 487 °C | ©2026 | same | [OEM] |
| SGT-A35 | GT61 34 MW | geared (4,850 rpm) | 34.5 MW | as above | 39.4%; 9,137 kJ/kWh | PR 23.0; 99.2 kg/s; 486 °C | ©2026 | same | [OEM] |
| SGT-A35 | GT61 34 MW direct drive DLE | 60 (3,600 rpm) | 32.2 MW | as above | 37.8%; 9,529 kJ/kWh | PR 22.3; 98.1 kg/s; 494 °C | ©2026 | same | [OEM] |
| SGT-A35 | GT61 34 MW direct drive | 60 (3,600 rpm) | 34.5 MW | as above | 38.0%; 9,476 kJ/kWh | PR 23.6; 101.0 kg/s; 506 °C | ©2026 | same | [OEM] |
| SGT-A35 | column labelled "GT61" (label looks wrong; headline 37.4 MW) | geared (4,850 rpm) | 38.1 MW | as above | 40.5%; 8,881 kJ/kWh | PR 24.5; 105.4 kg/s; 484 °C | ©2026 | same | [unverified] |
| SGT-A35 | mechanical drive | — | 33.1–39.5 MW | shaft | 39.4–42.0% (GT61 39 MW 42.0%) | package 72,500 kg | ©2026 | same | [OEM] |
| SGT-A35 | power-gen direct-drive package | — | — | — | — | about 165,700 kg; 18.9 × 3.4 × 4.5 m; >900 units, >50 M h (>15 M offshore) | ©2026 | same | [OEM] |
| SGT-A35 GT30 38 MW | 2019 catalog | 60 / 50 | 37.4 / 36.6 MW | gross, ISO | 39.7% (60 Hz) | PR 25.0; 109.1 kg/s; 487 °C; 3,000/3,600 rpm PT | 2019 | Siemens gas turbine portfolio p.57, p.66 | [OEM-old] |
| SGT-A35 range | 2019 catalog | — | 27.2–37.4 MW(e) PG; 27.9–38.1 MW MD | gross | — | — | 2019 | Siemens portfolio p.57 | [OEM-old] |
| SGT-A35 RB (ex-RB211-GT30) | DLE / non-DLE | (3,429 rpm) | 33.1 / 33.7 MW | textbook | 38.9 / 39.1% | PR 22.3 / 22.8 | — | R1 reference course ch. 9 | [general-practice] |
| SGT-A30 RB 27 MW | DLE / non-DLE | (4,800 rpm) | 27.9 / 29.1 MW | textbook | 37.3 / 37.7% | PR 20.6 / 21.3 | — | R1 ch. 9 | [general-practice] |
| SGT-A30 RB 30 MW | DLE / non-DLE | — | 30.6 / 30.9 MW | textbook | 38.5 / 38.6% | PR 21.7 / 22.0 | — | R1 ch. 9 | [general-practice] |
| SGT-A30 RB 32 MW | DLE / non-DLE | (4,850 rpm) | 33.0 / 33.8 MW | textbook | 40.3 / 40.4% | PR 21.6 / 22.1 | — | R1 ch. 9 | [general-practice] |
| RB211 mechanical drive | -6556 to -6762 | — | 26.0–33.2 MW | shaft | — | — | 11/2026 | SecondWatt RB211 dossier | [broker] |
| RB211-H63 | — | — | 44 MW | — | — | 2010, Trent components | 11/2026 | SecondWatt RB211 dossier | [broker] |
| RB211-G62 DLE | min. compliant load | — | 12.3 MW of 27.9 MW | vendor table | — | within 25 ppm NOx / 50 ppm CO | 03/2013 | SNC-Lavalin for BC Ministry of Environment, turbine emissions report, p.64 | [gov] |
| SGT-A35 (redeployed offshore unit) | bridge power | — | ~30 MW | broker estimate | — | — | 11/2026 | SecondWatt RB211 dossier | [broker] |
| SGT-A65 (Industrial Trent 60) | range | 50 / 60 (3,000 / 3,600 rpm direct) | 59.6–70.8 MW | gross, ISO | 41.3–43.8% | PR 36.6–39.9; exhaust 431–447 °C, 165–178 kg/s; DLE or WLE, ISI; cold start <7 min | 2019 | Siemens portfolio p.53 | [OEM-old] |
| SGT-A65 | ~2015 edition | — | 53.1–66.0 MW | gross | — | "under 10 minutes" | ~2015 | Siemens catalog PGDG-B10006-04 p.49 | [OEM-old] |
| Trent 60 DLE | min. compliant load | — | 25.8 MW of 52.5 MW | vendor table | — | — | 03/2013 | BC turbine emissions report p.64 | [gov] |
| SGT-A45 mobile | ISO 15 °C | 50 / 60 | 41.0 / 44.0 MW | gross | 38.9 / 40.4% | PR 27.7 / 27.9; exhaust 477 / 483 °C; 127 / 126 kg/s; 3 trailers; water injection | 2019 | Siemens portfolio p.55 | [OEM-old] |
| SGT-A45 mobile | 30 °C | 50 / 60 | 39.3 / 39.6 MW | gross | — | exhaust 501 / 498 °C | 2019 | Siemens portfolio p.55 | [OEM-old] |
| SGT-A05 (Allison 501-K) | range | geared (14,200–14,600 rpm) | 4.0–5.8 MW | gross | 29.7–33.2% | PR 10.3–14.1; exhaust 494–560 °C; 15.4–21.4 kg/s; full power ~60 s; black start; 1,690 units since 1963 | 2019 | Siemens portfolio p.59 | [OEM-old] |
| Rolls-Royce WR21 | intercooled-recuperated | — | about 25 MW | — | 42% | 50%-load efficiency equal to full load | 2016 | UKERC p.18–19 | [independent] |

## 3. Mitsubishi Power aeroderivatives

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| FT8 MOBILEPAC (JT8D-derived, developed in the 1980s, launched 1991; MOBILEPAC launched 2004) | SC | 60 | 30,941 kW | ISO base | 36.7%; 9,825 kJ/kWh | dual frequency, free PT at 3,000/3,600 rpm, no gearbox; water injection; 10-min cold start; exhaust 92 kg/s; >150 delivered | downloaded 11/2026 | Mitsubishi Power Aero FT8 MOBILEPAC page | [OEM] |
| FT8 MOBILEPAC | SC | 50 | 28,528 kW | ISO base | 34.7%; 10,376 kJ/kWh | as above | 11/2026 | same | [OEM] |
| FT4000 SWIFTPAC 70 (one engine) | SC | 60 | 71,928 kW | ISO base | 41.5%; 8,686 kJ/kWh | water injection; 3,000/3,600 rpm direct; 10-min start | 11/2026 | Mitsubishi Power FT4000 SWIFTPAC page | [OEM] |
| FT4000 SWIFTPAC 70 | SC | 50 | 70,154 kW | ISO base | 40.4% | — | 11/2026 | same | [OEM] |
| FT4000 SWIFTPAC 140 (two engines, one generator) | SC | 60 | 144,243 kW | with water injection and inlet air cooling | 41.6% | — | 11/2026 | same | [OEM] |
| FT4000 SWIFTPAC 140 | SC | 50 | 140,500 kW | with water injection and inlet air cooling | 40.5% | — | 11/2026 | same | [OEM] |
| FT4000 | first US contract | — | 120 MW simple cycle | plant | — | Aug 2013 | — | MHI history page (index only) | [unverified] |

## 4. Industrial turbines

### 4.1 Siemens / Omterra industrial

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| SGT-400 (OGT-400) | 13 MW version | 50/60 via gearbox | 12.9 MW | gross, ISO | 35.0%; 10,294 kJ/kWh | PR 17.1; 40.0 kg/s; 555 °C; NOx <10 ppmvd | ©2026 | Omterra OGT-400 page | [OEM] |
| SGT-400 (OGT-400) | 15 MW version | 50/60 via gearbox | 14.3 MW | gross, ISO | 35.6%; 10,103 kJ/kWh | PR 19.5; 44.5 kg/s; 529 °C; package 14.0 × 3.1 × 4.3 m, ~84 t; 507 sold | ©2026 | same | [OEM] |
| SGT-400 | mechanical drive | — | 13.4 / 14.9 MW | shaft | 36.4 / 37.0% | 11 MW configuration: output speed 12,075 rpm | ©2026 | same | [OEM] |
| SGT-600 (OGT-600) | PG | 50/60 via gearbox | 24.5 MW | gross, ISO | 33.6%; 10,720 kJ/kWh | PR 14.0; PT 7,700 rpm; 81.3 kg/s; 543 °C; NOx ≤9 ppmvd (3rd-gen DLE; older units <25 ppmv); gas pressure 24.5 bar(a); ~152 t; 363 sold; 96.2% average availability, 99.8% reliability | ©2026 | Omterra OGT-600 page | [OEM] |
| SGT-700 (OGT-700) | 35 MW rating | 50/60 via gearbox | 35.2 MW | gross, ISO | 38.0%; 9,466 kJ/kWh | PR 20.4; 98.7 kg/s; 531 °C; PT 6,500 rpm; NOx ≤15 ppmvd; ~170 t; 165 sold; fleet leader >162,000 h; 98.3% availability, 99.8% reliability | ©2026 | Omterra OGT-700 page | [OEM] |
| SGT-700 (OGT-700) | 33 MW rating | 50/60 via gearbox | 32.6 MW | gross, ISO | 36.8%; 9,778 kJ/kWh | PR 19.7 | ©2026 | same | [OEM] |
| SGT-700 | mechanical drive | — | 36.2 / 33.5 MW | shaft | 39.0 / 37.8% | — | ©2026 | same | [OEM] |
| SGT-750 | PG | geared (6,100 rpm) | 39.8 MW | gross, ISO | 40.3%; 8,922 kJ/kWh | PR 24.3; 115.4 kg/s; 468 °C; NOx <9 ppmvd; TBO printed 34/68 kOH and 45/90 kOH | 2019 | Siemens portfolio p.39 | [OEM-old] |
| SGT-750 | older edition | — | 39.81 MW | gross | — | NOx <15 ppmvd | ~2015 | Siemens catalog PGDG-B10006-04 p.35 | [OEM-old] |
| SGT-750 | database | — | 38.15 MW | — | 40.2% | — | 2016 | UKERC p.62 | [independent] |
| SGT-750 | mechanical drive | — | 41.0 MW (41.6%) or 34.0 MW (40.4%) | shaft | — | shaft 3,050–6,100–6,405 rpm | 2019 | Siemens portfolio p.39 | [OEM-old] |
| SGT-800 | 2023: 45 MW | 50/60 via gearbox (~6,600 rpm) | 45 MW | gross, ISO, no intake/exhaust loss | 38.4%; 9,381 kJ/kWh | PR 18.3; 115.1 kg/s; 547 °C | 2023 | Siemens Energy SGT-800 poster | [OEM] |
| SGT-800 | 2023: 50 MW | same | 50 MW | same | 39.4%; 9,147 kJ/kWh | PR 19.8; 124.7 kg/s; 560 °C | 2023 | same | [OEM] |
| SGT-800 | 2023: 56 MW | same | 56 MW | same | 39.5%; 9,123 kJ/kWh | PR 22.0; 137.7 kg/s; 564 °C | 2023 | same | [OEM] |
| SGT-800 | 2023: 57 MW | same | 57 MW | same | 40.1%; 8,970 kJ/kWh | PR 22.0; 136.6 kg/s; 565 °C; NOx ≤20 ppmvd (2017 brochure) / 15–18 ppmvd (2019 catalog) | 2023 | same; NOx from Siemens SGT-800 brochure 2017 p.2 and Siemens portfolio catalog 2019 p.37 | [OEM] |
| SGT-800 | 2023: 62 MW | same | 62 MW | same | 41.1%; 8,759 kJ/kWh | PR 21.1; 135.5 kg/s; 596 °C; 75% H₂ claim | 2023 | same | [OEM] |
| SGT-800 | 2019 interactive | — | 49.9 / 54.0 / 57.0 / 62.5 MW | gross, ISO | 39.4 / 39.1 / 40.1 / 41.1%; 9,147 / 9,206 / 8,970 / 8,759 kJ/kWh | PR 19.8 / 21.6 / 22.0 / 21.1; 124.7 / 135.5 / 136.6 / 135.5 kg/s; 560 / 563 / 565 / 596 °C | 2019 | Siemens catalog, AMAS Energy interactive edition, p.11, p.23 | [OEM-old] |
| SGT-800 | 2019 catalog | — | 47.5 / 50.5 / 54.0 / 57.0 MW | gross, ISO | 37.7 / 38.3 / 39.1 / 40.1% | 57 MW: 8,970 kJ/kWh, PR 21.8, 136.6 kg/s, 565 °C; NOx 15 ppmvd to 54 MW, 15–18 at 57 MW; package classic 285 t (20.8 × 7.3 × 6.6 m), single-lift 305 t (22.0 × 4.7 × 5.3 m) | 2019 | Siemens portfolio p.37 | [OEM-old] |
| SGT-800 | 2017 brochure | 50/60 (6,608 rpm, geared) | 47.5 / 50.5 / 54.0 / 57.0 MW | gross, ISO | 37.7 / 38.3 / 39.1 / 40.1%; 9,547 / 9,389 / 9,206 / 8,970 kJ/kWh | PR 20.1 / 21.0 / 21.4 / 21.8; 132.8 / 134.2 / 135.5 / 136.6 kg/s; 541 / 553 / 563 / 565 °C; NOx ≤15 / ≤15 / ≤15–17 / ≤20 ppmvd; 10-min start | 2017 | Siemens "Gas turbine SGT-800" brochure (PGDG-T10040-00) p.2 | [OEM-old] |
| SGT-800 | ~2015 catalog | — | 47.5 / 50.5 / 54.0 MW | gross | 37.7 / 38.3 / 39.1%; 9,547 / 9,389 / 9,206 kJ/kWh | PR 20.1 / 21.0 / 21.4; 541 / 553 / 563 °C | ~2015 | Siemens catalog PGDG-B10006-04 p.33 | [OEM-old] |
| SGT-800 | old poster | — | 47.5 / 50.5 / 53.0 MW | gross | 37.7 / 38.3 / 39.0%; 9,547 / 9,389 / 9,231 kJ/kWh | PR 20.1 / 21.0 / 21.4; 132.8 / 134.2 / 137.2 kg/s; 541 / 553 / 551 °C | pre-2015 | Siemens SGT-800 poster | [OEM-old] |
| SGT-800 | thesis / database | — | 57 MWe (2020); 53 MW (2016) | — | 40.1% (PR 21.6, 136.6 kg/s, 565 °C); 39% | originally GTX100 at 45 MW | 2020 / 2016 | Raddum, Umeå MSc thesis 2020 p.10–11; UKERC p.62 | [independent] |
| SGT-800 | SimTurbo blog | — | "55.6 MW" for the 56 MW rating; 574 °C for 45 MW class | — | — | likely transcription errors | 08/2026 | SimTurbo "SGT-800 Industrial Gas Turbine" blog | [unverified] |

### 4.2 Solar Turbines (Caterpillar) gensets

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| Taurus 60 | genset, single shaft | 50/60 via epicyclic gearbox ("Epicyclic type, 1500 rpm (50 Hz) or 1800 rpm (60 Hz)") | 5,670 kWe (5.67 MWe; ladder 5.7) | ISO, genset | 31.5% (calc.); 11,430 kJ/kWh (10,830 Btu/kWh) | PR not found | undated (index only) | Solar Turbines Taurus 60 PG page | [OEM] |
| Taurus 65 | genset, single shaft | as above | 6,500 kWe (6.5 MWe) | ISO | 32.9% (calc.); 10,945 kJ/kWh (10,375 Btu/kWh) | — | undated (index only) | Solar Taurus 65 page | [OEM] |
| Taurus 70 | genset, single shaft (power-gen page) | as above | 8,180 kWe (8.18 MWe; ladder 8.2) | ISO | 34.3% (calc.); 10,505 kJ/kWh (9,955 Btu/kWh) | PR 16.5:1, 14-stage (2009 mech-drive spec) | undated (index only) | Solar Taurus 70 PG page | [OEM] |
| Taurus 70 | genset (oil-and-gas page) | as above | 7,965 kWe (7.965 MWe) | ISO | same heat rate | conflict with 8,180 kWe | undated (index only) | Solar oil-and-gas page | [unverified] |
| Mars 100 | genset, two-shaft only | as above | 11,350 kWe (11.35 MWe; ladder 11.4) | ISO | 32.9% (calc.); 10,935 kJ/kWh (10,365 Btu/kWh) | keeps 67% of full-load efficiency at 50% load (UKERC 2016) | undated (index only) | Solar Mars 100 page | [OEM] |
| Titan 130 | genset, single shaft (current) | as above; 4-pole salient-pole generator 6.6–13.8 kV | 16,530 kWe (16.53 MWe; ladder 16.5) | ISO | 35.4% (calc.); 10,160 kJ/kWh (9,630 Btu/kWh) | 14-stage, PR 17.1:1, 49.8 kg/s; SoLoNOx 14 injectors / conventional 21; PT max 11,220 rpm | undated (index only) | Solar Titan 130 page; GPS/Solar Titan 130 sheet | [OEM] |
| Titan 130 | older oil-and-gas rating | as above | 15,000 kWe (15.0 MWe) | ISO | 10,230 kJ/kWe-hr | — | ©2009 / undated | Solar Titan 130 genset sheet (via Global Power Supply) | [OEM-old] |
| Titan 130 | older rating (emissions report) | — | 14.8 MW | vendor table | — | minimum continuous load 7.7 MW for emissions compliance | 03/2013 | BC turbine emissions report p.64 | [gov] |
| PGM130 (Titan 130 package) | Stella Power fleet | — | "over 16 MW" | ISO | — | full load "approximately 90 seconds" (marketing) | 08/2026 | Business Wire, 4 Aug 2026 (index only) | [vendor-claim] |
| SMT-130 (Titan 130 package) | xAI Colossus 1 | — | about 16 MW each | as reported | — | 12 vs 15 vs 35 units by date/source | 09/2025 | Tom's Hardware, 18 Sep 2025 | [trade-press] |
| Titan 250 | genset, two-shaft only | 50/60 via gearbox | 23,100 kWe | ISO | ~38.9% (calc.); 9,260 kJ/kWh (= about 8,777 Btu/kWh; third-party "8,775 Btu/hp-hr" label is a typo) | 16-stage, PR 24:1; 2-stage gas producer at 1,204 °C firing; 3-stage PT; SoLoNOx 9/15/25 ppm | undated (index only) | Solar Titan 250 page | [OEM] |
| Titan 250 | 2008 preliminary spec | — | — | — | "9000 kJ/kW-hr (6360 Btu/kW-hr)" (6,360 is per hp-hr) | — | 2008 | Solar Titan 250 TPS250GS/908 Preliminary | [OEM-old] |
| Titan 250 | launch unit (compressor drive) | — | 30,000 hp (22.3 MW) | shaft | 40% | first unit 2009, Tennessee pipeline | 07/2014 | Turbomachinery Magazine, "Titan 250", 1 Jul 2014 | [trade-press] |
| Titan 350 | 34 MW rating (genset) | 50/60 via gearbox | 34,000 kWe | ISO | 39.4% (calc.), listed 39.3%; 9,130 kJ/kWh (8,655 Btu/kWh) | two-shaft; introduced 2022; SoLoNOx 9/15/25 ppm | undated (index only) | Solar Titan 350 34 MW page | [OEM] |
| Titan 350 | 38 MW rating (genset) | as above | 38,000 kWe | ISO | 40.2%; 8,965 kJ/kWh (8,495 Btu/kWh) | — | undated (index only) | Solar Titan 350 38 MW page; DirectIndustry listing | [OEM] |
| Titan 350 | compressor drive | — | 35 / 39 MW | shaft | — | same machine as 34/38 MWe | undated (index only) | Solar ratings table, mech-drive pages | [OEM] |
| Titan 350 | as reported (xAI Southaven) | — | "more than 35 MW" each (7 units, Sep 2025) | as reported | — | Cleanview tracker: 38 MW each, 48 units across 4 plants (unverified) | 09/2025 | Tom's Hardware, 18 Sep 2025; Cleanview (index only) | [trade-press] |
| Titan 250 / PGM 130 | as reported (Meta Socrates, per plant) | — | 3 Titan 250 = 67 MW; 9 PGM 130 = 140 MW | as reported | — | conflicts with Williams "turbine and engine" | — | Cleanview (index only) | [unverified] |
| Solar (model not named) | used pair | — | 2 × 14.5 MW | as listed | — | sold $12.5M total (~$430k/MW) | — | ReflowX marketplace | [broker] |
| Mercury 50 | recuperated | — | 4.6 MW | — | 38.5% | PR 10; 4–7 points above non-recuperated siblings | 2016 | UKERC p.17–18 | [independent] |

### 4.3 Other industrial and small turbines

| Model | Variant / rating | Hz | Output | Basis | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| Mitsubishi H-25 | SC | 50/60 via gearbox (7,280 rpm) | 41.0 MW | ISO base | 36.2% LHV; 9,949 kJ/kWh | exhaust 114 kg/s, 569 °C; NOx 15 / CO 9 ppm; turndown 50%; ramp 3.4 MW/min; 22-min start; 17-stage compressor, 10 cans | downloaded 11/2026 | Mitsubishi Power H-25 page | [OEM] |
| Mitsubishi H-25 | older Hitachi build | — | about 29.9 MW | — | — | check the rating plate | — | Hitachi brochure (index only) | [unverified] |
| Mitsubishi H-25 | uprate | — | 42 MW | — | — | — | — | Turbomachinery article (index only) | [unverified] |
| Mitsubishi H-25 | class | — | "40 MW class" | rounded | — | — | — | Mitsubishi Americas page | [OEM] |
| Hitachi H-80 | — | — | 99.3 MW | vendor example in a regulatory review | — | PM2.5 about 0.8 kg/h | 03/2013 | SNC-Lavalin for BC Ministry of Environment, "Regulatory Overview of Natural Gas Fuelled Turbine Emissions", 03/2013, p.17 | [gov] |
| GE Frame 5 (MS5001PA) | DLN-1 cogen | — | 24.5 MW | — | — | ~115,000 fired hours, 1,500 starts since 1997; CIs at 8,000 h | 2017 | Combined Cycle Journal No. 53 (2Q/2017), "2018 Outage Handbook", p.95 | [trade-press] |
| Kawasaki M1T-21 (S&S GTS-3200 set) | — | 60 (output 1,800 rpm; turbine 22,000 rpm) | — | — | — | ±4.5% transient frequency for 100% block load (ISO 8528-5) | ©2023 | Stewart & Stevenson GTS-3200 spec sheet | [OEM] |
| PowerWorks 250 microturbine | single shaft | — (45,000 rpm) | 250 kW | textbook | — | PR 4:1; from Ingersoll-Rand KG-2 | — | R1 ch. 9 | [general-practice] |
| Capstone microturbine | recuperated | — | 200 kW | — | 33% | — | 2016 | UKERC p.17 | [independent] |

## 5. Heavy-duty frames

### 5.1 GE Vernova (current catalog, simple cycle, net plant, ISO, natural gas)

| Model | Hz / drive | SC output | SC eff.; heat rate | PR | Exhaust | GT turndown / ramp / start (conv./peak) | NOx | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|---|
| 9HA.02 | 50, direct | 571 MW | 44.0%; 7,740 Btu/kWh (8,166 kJ/kWh) | 23.8 | 640 °C, 1,039.9 kg/s | 25% / 88 MW/min / 23 min | 25 ppm | 10/2025 | GE Vernova catalog p.47, p.75 | [OEM] |
| 9HA.01 | 50, direct | 448 MW | 42.9%; 7,960 Btu/kWh (8,398 kJ/kWh) | 22.8 | 648 °C, 847.8 kg/s | 25% / 65 / 23 | 25 ppm | 10/2025 | same | [OEM] |
| 7HA.03 | 60, direct | 430 MW | 43.3%; 7,884 Btu/kWh | 23.7 | 658 °C, 779.3 kg/s | 20% / 75 / 21; 10 min to full GT load (Green Gas Turbines citing GE) | 25 ppm | 10/2025 | GE Vernova catalog p.48, p.75 | [OEM] |
| 7HA.02 | 60, direct | 384 MW | 42.6%; 8,009 Btu/kWh | 23.1 | 650 °C, 730.0 kg/s | 30% / 60 / 21 / 10 | 25 ppm | 10/2025 | same | [OEM] |
| 7HA.01 | 60, direct | 290 MW | 42.0%; 8,120 Btu/kWh | 21.6 | 626 °C, 586.8 kg/s | 25% / 55 / 21 / 10 | 25 ppm | 10/2025 | same | [OEM] |
| 9F.04 | 50, direct | 294 MW | 38.7%; 8,811 Btu/kWh | 17.4 | 623 °C, 678.8 kg/s | 35% / 23 / 23 / 20 | 15 ppm | 10/2025 | GE Vernova catalog p.49, p.75 | [OEM] |
| 7F.05 | 60, direct | 239 MW | 38.5%; 8,871 Btu/kWh | 18.8 | 652 °C, 527.9 kg/s | 43% / 40 / 21 / 11 | 12 ppm | 10/2025 | GE Vernova catalog p.50, p.75 | [OEM] |
| 7F.04 | 60, direct | 201 MW | 38.5%; 8,873 Btu/kWh | 17.0 | 626 °C, 466.6 kg/s | 49% / 30 / 21 / 11 | 9 ppm | 10/2025 | same | [OEM] |
| GT13E2-210 (ex-Alstom) | 50, direct | 210 MW | 38.0%; 8,980 Btu/kWh | 18.2 | 515 °C, 621.6 kg/s | 30% / 14/36 / 25 / 15 | 15 ppm | 10/2025 | GE Vernova catalog p.51, p.75 | [OEM] |
| 9E.04 | 50, direct | 147 MW | 36.9%; 9,238 Btu/kWh | 13.2 | 547 °C, 419.6 kg/s | 35% / 29 / 30 / 10 | 15 ppm | 10/2025 | GE Vernova catalog p.52, p.75 | [OEM] |
| 9E.03 | 50, direct | 132 MW | 34.3%; 9,960 Btu/kWh | 13.1 | 550 °C, 421.5 kg/s | 35% / 50 / 30 / 10 | 25 ppm | 10/2025 | same | [OEM] |
| 7E.03 | 60, direct | 90 MW | 33.8%; 10,107 Btu/kWh | 12.7 | 588 °C, 292.1 kg/s | 35% / 40 / 23 / 10 | 4 ppm | 10/2025 | GE Vernova catalog p.53, p.75 | [OEM] |
| 6F.03 | 50/60, geared | 88 MW | 36.8%; 9,277 Btu/kWh | 16.4 | 622 °C, 218.8 kg/s | 35% / 22 / 13 / 10 | 15 ppm | 10/2025 | GE Vernova catalog p.54, p.75 | [OEM] |
| 6B.03 | 50/60, geared | 45 MW | 33.4%; 10,216 Btu/kWh | 12.8 | 561 °C, 145.1 kg/s | 30% / 20 / 12 / 10 | 4 ppm | 10/2025 | GE Vernova catalog p.55, p.75 | [OEM] |

### 5.2 GE heavy-duty, older and other references

| Model | Hz | Output | Basis | Eff. | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|
| 9HA.02 | 50 | 544 MW | SC net, ISO | 43.9% | PR 23.8; 636 °C; GT ramp 88 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 9HA.01 | 50 | 446 MW | SC net | 43.1% | PR 23.5; 629 °C; 65 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 7HA.02 | 60 | 372 MW | SC net | 42.5% | PR 23.1; 638 °C; 50 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 7HA.01 | 60 | 289 MW | SC net | 41.9% | PR 21.6; 627 °C; 55 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 9F.06 | 50 | 359 MW | SC net | 41.9% | PR 19.5; 611 °C; 65 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 7F.05 | 60 | 241 MW | SC net | 39.8% | PR 18.6; 643 °C; 40 MW/min; start 21/11 min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 9E.03 | 50 | 132 MW | SC net | 34.6% | PR 13.1; 544 °C; 50 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 6F.03 | 50/60 geared | 82 MW | SC net | 36.2% | PR 16.4; 606 °C; 7 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 6B.03 | 50/60 geared | 44 MW | SC net | 33.5% | PR 12.7; 551 °C; 20 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 7E.03 | 60 | 91 MW | SC net | 33.9% | PR 13.0; 552 °C; 40 MW/min | 12/2016 | GE 2017 catalog | [OEM-old] |
| 9HA.02 | 50 | 519 MW | SC (database) | 42.7% | — | 2016 | UKERC p.60–61 | [independent] |
| 9F.03–9F.06 | 50 | — | SC (database) | 37.8–41.1% | — | 2016 | UKERC p.61 | [independent] |
| Frame 9F (older) | 50 | about 200 MW | — | "only about 34 percent" (early-1990s or low) | about 400 tons | c.2006 | NETL handbook p.35 | [gov] |
| GE Frame 6B | — | — | — | — | turbine must turn about 5,100 rpm, so a reduction gearbox sits between turbine and generator | undated | control.com forum (search excerpt) | [unverified] |
| GE Frame 3 | — | 3.5 MW | — | 17% | first GE gas turbine, 1949 | (milestone) | GE Vernova catalog p.12 | [OEM] |
| MS7000 Frame 7 | 60 | 47.2 MW | — | — | 1970 | (milestone) | GE Vernova catalog p.12 | [OEM] |
| 7F (first) | 60 | 147 MW | — | — | 1990, first F-class | (milestone) | GE Vernova catalog p.12 | [OEM] |
| 9H (Baglan Bay) | 50 | 480 MW | — | — | 2003, first H-class | (milestone) | GE Vernova catalog p.12 | [OEM] |

### 5.3 Siemens / Omterra heavy-duty (SGT5 = 50 Hz, 3,000 rpm; SGT6 = 60 Hz, 3,600 rpm)

| Model | Hz | Output | Basis | Eff.; heat rate | PR | Exhaust | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|---|---|
| SGT5-9000HL | 50 | 593 MW | SC gross, ISO | 42.8%; 8,411 kJ/kWh | 24.0 | 670 °C, 1,050 kg/s | 85 MW/min; GT turndown 30%; 33,000 EBH / 1,250 ES | 2019 | Siemens portfolio p.11 | [OEM-old] |
| SGT5-8000HL | 50 | 481 MW | SC gross | 42.6%; 8,447 kJ/kWh | 24.0 | 680 °C, 850 kg/s | as HL | 2019 | same | [OEM-old] |
| SGT6-9000HL | 60 | 405 MW | SC gross | 42.6%; 8,451 kJ/kWh | 24.0 | 670 °C, 725 kg/s | 305 t; 85 MW/min | 2019 | same | [OEM-old] |
| SGT6-9000HL | 60 | ~440 MW | SC | — | — | — | 655 MW CC >64%; selected for 420 MW Bristow peaker (Oklahoma, announced Jun 2026, COD 2029) | 2026 | Green Gas Turbines, citing Siemens | [trade-press] |
| SGT5-8000H | 50 | 450 MW | SC gross | >41%; <8,780 kJ/kWh | 21.0 | 630 °C, 935 kg/s | 445 t; >1 M fired hours (series) | 2019 | Siemens portfolio p.15 | [OEM-old] |
| SGT5-8000H | 50 | 425 MW | SC gross | — | — | — | older edition | ~2015 | Siemens catalog PGDG-B10006-04 | [OEM-old] |
| SGT6-8000H | 60 | 310 MW | SC gross | >40%; <9,000 kJ/kWh | 21.0 | 645 °C, 650 kg/s | 289 t | 2019 | Siemens portfolio | [OEM-old] |
| SGT5-4000F | 50 | 329 MW | SC gross | 41.0%; 8,780 kJ/kWh (40.7% in ~2015 edition) | 20.1 | 599 °C, 724 kg/s | annular walk-in combustor; 350+ sold, 17 M EOH | 2019 | Siemens portfolio p.21 | [OEM-old] |
| SGT5-4000F (385 MW version) | 50 | 385 MW | — | — | — | — | basis of the 570 MW 1x1 CC figure | 2025 | Siemens Energy CC technical data | [OEM] |
| SGT6-5000F | 60 | 215 / 260 MW (two ratings) | SC gross | 39.5 / 40.0%; 9,114 / 9,000 kJ/kWh | 17.0 / 19.5 | 612 / 592 °C; 478 / 586 kg/s | NOx ≤9 ppm; 200 MW in 10 min from turning gear; 40 MW/min; GT turndown 30% | 2019 | Siemens portfolio p.25 | [OEM-old] |
| SGT6-5000F | 60 | 250 MW | SC gross | — | — | — | older edition | ~2015 | Siemens catalog PGDG-B10006-04 | [OEM-old] |
| SGT5-2000E | 50 | 187 MW | SC gross | 36.5%; 9,863 kJ/kWh | 12.8 | 536 °C, 558 kg/s | two silo combustors; burns HFO/crude; ~300 sold + 270 licensed | 2019 | Siemens portfolio p.29 | [OEM-old] |
| SGT6-2000E | 60 | 117 MW | SC gross | 35.4%; 10,169 kJ/kWh | 12.0 | 532 °C, 368 kg/s | up to 27 MW/min | 2019 | Siemens portfolio p.31 | [OEM-old] |

### 5.4 Other heavy-duty frames

| Model | Hz | Output | Basis | Eff. | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|
| Ansaldo (ex-Alstom) GT24 | 60 | 187.7 MW | SC | 36.9% | PR 32; reheat (sequential) combustion | c.2006 | NETL handbook p.7 | [gov] |
| Ansaldo (ex-Alstom) GT26 | 50 | 281 MW | SC | 38.3% | PR 32 (UKERC gives 35); min load 10% SC / 15% CC; keeps 93% of efficiency at 50% load | c.2006 / 2016 | NETL handbook p.7; UKERC p.13, p.31–32 | [gov] [independent] |
| Mitsubishi M501DA | — | — | SC / CC | 34.9% / 51.4% | TIT 1,250 °C | c.2004 data | NETL handbook Table 5 (MHI data) | [OEM-old] |
| Mitsubishi M501F | — | — | SC / CC | 35.3% / 52.8% | 1,350 °C | c.2004 | same | [OEM-old] |
| Mitsubishi M501F3 | — | — | SC / CC | 37.0% / 57.1% | 1,400 °C | c.2004 | same | [OEM-old] |
| Mitsubishi M501G | — | — | SC / CC | 38.7% / 58.0% | 1,500 °C, steam-cooled combustor | c.2004 | same | [OEM-old] |
| Mitsubishi M501G1 | — | — | SC / CC | 39.1% / 58.4% | — | c.2004 | same | [OEM-old] |
| Mitsubishi H (steam-cooled turbine and combustor) | — | — | CC | 60.0% | — | c.2004 | same | [OEM-old] |
| Mitsubishi M701D | 50 | — | CC | below 50% | 1984; TIT 1,100 °C | 2016 | UKERC p.11–12 | [independent] |
| Mitsubishi J-class | 50 and 60 Hz models | no rating in sources | CC | >61% at 1,600 °C; Joetsu Unit 1 record 63.62% (572 MW, TIT 1,650 °C, 8 Dec 2022) | new deliveries around 2031; large-frame backlog 35 GW | 2016 / 2022 / 10/2026 | UKERC p.11–12; KTH thesis 2023 p.14–15; Energy Connects (Bloomberg), Oct 2026 | [independent] [trade-press] |

## 6. Combined-cycle plant ratings by gas turbine model

| GT model | 1x1 CC | 2x1 CC | Basis | Date | Source | Label |
|---|---|---|---|---|---|---|
| 9HA.02 | 838 MW, 64.1%; min load 33%; hot start <30 min | 1,680 MW, 64.3%; min load 15%; ramp 176 MW/min | net, ISO, 1.2 inHg once-through condenser | 10/2025 | GE Vernova catalog p.47, p.75 | [OEM] |
| 9HA.01 | 680 MW, 63.7% | 1,363 MW, 63.8%; 130 MW/min | same | 10/2025 | same | [OEM] |
| 7HA.03 | 640 MW, 63.9%; min load 26% | 1,282 MW, >64.0%; 150 MW/min | same | 10/2025 | GE Vernova catalog p.48 | [OEM] |
| 7HA.02 | 573 MW, 63.4%; min 37% | 1,148 MW, 63.6%; min 18%; 120 MW/min | same | 10/2025 | same | [OEM] |
| 7HA.01 | 438 MW, 62.3%; min 33% | 880 MW, 62.6%; min 15%; 110 MW/min (Towantic 2x1 805 MW multi-shaft) | same | 10/2025 | GE Vernova catalog p.48, p.63 | [OEM] |
| 9F.04 | 452 MW, 60.1%; min 48%; hot start 30 min | 908 MW, 60.3%; min 22%; hot start 39 min | same | 10/2025 | GE Vernova catalog p.49 | [OEM] |
| 7F.05 | 379 MW, 60.2%; min 46%; hot start 25 min | 762 MW, 60.5%; min 22% | same | 10/2025 | GE Vernova catalog p.50 | [OEM] |
| 7F.04 | 309 MW, 59.7%; min 58%; hot start 28 min | 622 MW, 60.1%; min 27% | same | 10/2025 | same | [OEM] |
| GT13E2-210 | 305 MW, 55.1%; min 40% | 613 MW, 55.5%; min 19% | same | 10/2025 | GE Vernova catalog p.51 | [OEM] |
| 9E.04 | 218 MW, 55.0%; min 46% | 439 MW, 55.3% | same | 10/2025 | GE Vernova catalog p.52 | [OEM] |
| 9E.03 | 205 MW, 53.1%; min 45% | 412 MW, 53.5% | same | 10/2025 | same | [OEM] |
| 7E.03 | 140 MW, 52.4%; min 45% | 283 MW, 52.9% | same | 10/2025 | GE Vernova catalog p.53 | [OEM] |
| 6F.03 | 135 MW, 56.9%; min 44%; hot start 45 min | 272 MW, 57.4%; min 21%; hot start 35 min | same | 10/2025 | GE Vernova catalog p.54 | [OEM] |
| 6B.03 | 70 MW, 51.9%; min 41% | 141 MW, 52.4%; min 20% | same | 10/2025 | GE Vernova catalog p.55 | [OEM] |
| 9HA.02 (2017) | 804 MW, 63.5% | 1,613 MW, 63.7% | net | 12/2016 | GE 2017 catalog | [OEM-old] |
| 9HA.01 (2017) | 659 MW, 63.4% | — | net | 12/2016 | same | [OEM-old] |
| 7HA.02 (2017) | 560 MW, 63.1% | — | net | 12/2016 | same | [OEM-old] |
| 7HA.01 (2017) | 436 MW, 62.1% | — | net | 12/2016 | same | [OEM-old] |
| 9F.06 (2017) | 532 MW, 62.2% | — | net | 12/2016 | same | [OEM-old] |
| 7F.05 (2017) | 376 MW, 60.3% | — | net | 12/2016 | same | [OEM-old] |
| 9E.03 (2017) | 204 MW, 53.3% | — | net | 12/2016 | same | [OEM-old] |
| 6F.03 (2017) | 125 MW, 56.0% | — | net | 12/2016 | same | [OEM-old] |
| 6B.03 (2017) | 68 MW, 51.5% | — | net | 12/2016 | same | [OEM-old] |
| 7E.03 (2017) | 142 MW, 52.5% | — | net | 12/2016 | same | [OEM-old] |
| 9HA.01 (Bouchain, EDF) | >605 MW, 62.22% (record 2016) | — | plant | 2016 | GE 2017 catalog; GE Vernova catalog p.12 | [OEM-old] |
| 9HA.02 (Net Zero Teesside, with EGR and capture) | up to 742 MW | — | plant | 10/2025 | GE Vernova catalog p.11 | [OEM] |
| LMS100 PA+ | 134.6 / 137.2 MW, 51.4 / 52.0% (50/60 Hz) | 269.9 / 274.8 MW, 51.6 / 52.1% | net | 09/2025 | GE LMS100 factsheet | [OEM] |
| LMS100 (2019) | 142 / 140 MW | 284 / 281 MW | net | 09/2019 | GE factsheet GEA34349 | [OEM-old] |
| LMS100 (2017) | 135 / 137 MW, 51.4 / 51.7% | 271 / 275 MW, 51.6 / 51.8% | net | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM6000 PF+ Sprint (25 ppm) | 72.2 MW, 55.6 / 55.7% | 145.6 / 144.9 MW, 56.0 / 55.8% | net | 10/2025 | GE Vernova catalog p.77 | [OEM] |
| LM6000 SAC (2017) | 59 / 66 MW, 51.9% | 118–133 MW, 52.1% | net | 12/2016 | GE 2017 catalog | [OEM-old] |
| LM6000 DLE (2017) | 70 / 74 MW, 55.9% | 140–149 MW, 56.1% | net | 12/2016 | same | [OEM-old] |
| LM6000PC Sprint 1-on-1 | 56 MW, 53% LHV, ISO | — | GTW rating | 03/2003 | CEC Pico Power Project staff assessment p.344 | [permit] |
| TM2500 SAC | 49.5 / 51.5 MW, 49.9 / 50.9% | 99.9 / 103.9 MW, 50.4 / 51.4% | net | 09/2025 | GE TM2500 factsheet | [OEM] |
| TM2500 DLE | 47.9 / 47.5 MW, 55.0 / 55.3% | 96.5 / 95.8 MW, 55.4 / 55.7% | net | 09/2025 | same | [OEM] |
| SGT-A35 GT62 DLE | 39.8 MW, 51.4%; 7,005 kJ/kWh | — | gross, 2-pressure non-reheat | 2025–26 | Omterra OGT-A35 page; Siemens Energy CC data p.3 | [OEM] |
| SGT-A35 GT61 34 MW DLE | 42.6 MW, 52.8%; 6,820 kJ/kWh | — | gross | 2025–26 | same | [OEM] |
| SGT-A65 (DLE with ISI) | — | 166.8 MW, 54.4% | net | 2019 | Siemens portfolio p.53 | [OEM-old] |
| SGT-600 | 36.5 MW, 50.7% | 74.2 MW, 51.6% (table says gross; text calls 51.6% net) | flagged | ©2026 | Omterra OGT-600 page | [unverified] |
| SGT-700 (35 / 33 MW ratings) | 49.8 MW, 54.5% / 46.8 MW, 53.6% | 100 MW, 54.7% / 92.6 MW, 53.7%; body text: 91.6 MW net at 53.1% | gross (third figure net) | ©2026 | Omterra OGT-700 page | [unverified] |
| SGT-750 | 51.55 MW net, 53.25% | 103.74 MW, 53.58% | net | 2019 | Siemens portfolio p.39 | [OEM-old] |
| SGT-750 | 53.9 MW, 54.1% | 108.1 MW, 54.3% | gross | 2025 | Siemens Energy CC data p.5 | [OEM] |
| SGT-800 (SCC-800) | 66.6–80.7 MW, 53.8–58.0%; 6,693–6,207 kJ/kWh | 135.4–163.1 MW, 54.7–58.6% (57 MW rating 163.1 net, 58.6%) | net | 2017–2019 | Siemens SGT-800 brochure 2017 p.2; portfolio p.37 | [OEM-old] |
| SGT-800 (SCC-800) | 66.5–89 MW, 57.2–59.6% (62 MW: 89 MW, 59.6%) | 134.5–182 MW, 57.8–60.6% (62 MW: 182 MW, 60.6%; 57 MW: 164.8 MW, 59.1%) | gross, 3PNRH | 2025 | Siemens Energy CC data p.6 | [OEM] |
| SGT-800 CC | 55.6% full load → 48.3% at 50% load (87%) | — | database | 2016 | UKERC p.31 | [independent] |
| SCC6-5000F (260 MW) | 391 MW, 60.5% (sheet heads it "2 × 1") | 790 MW, 60.7% | gross | 2025 | Siemens Energy CC data p.9 | [OEM] |
| SCC6-5000F (2019) | 325 / 387 MW, 59.5 / 59.6% | — | net | 2019 | Siemens portfolio | [OEM-old] |
| SCC5-8000H | 675 MW, 62.4% | 1,350 MW, 62.4% | gross | 2025 | Siemens Energy CC data p.12 | [OEM] |
| SCC5-8000H (2019) / SCC6-8000H | 665 MW, 61% / 460 MW, 61% (2025 gross: 472 MW, 61.9%) | — | net (2019) | 2019 / 2025 | Siemens portfolio; CC data | [OEM-old] [OEM] |
| SCC5-9000HL | 880 MW, >64% (2019 net: 870 MW, >63%) | 1,760 MW, >64% | gross (2025) | 2025 / 2019 | Siemens Energy CC data p.14; portfolio | [OEM] |
| SCC6-9000HL | 655 MW, >64% (2019 net: 595 MW) | 1,310 MW; turndown <40% | gross (2025) | 2025 / 2019 | same | [OEM] |
| SCC5-8000HL | 708 MW, >63% | — | net | 2019 | Siemens portfolio p.11 | [OEM-old] |
| SCC5-4000F | 570 MW, 62.0% (385 MW version; 329 MW version 485 MW); 2019 1S: 475 MW, 59.7% | — | gross (2025) / net (2019) | 2025 / 2019 | Siemens CC data; portfolio | [OEM] [OEM-old] |
| SCC5-2000E / SCC6-2000E | 290 MW, 55.6% / 174 MW, 52.2% (2019 net: 275 MW 53.3% / 174 MW 52.2%) | — | gross (2025) | 2025 / 2019 | Siemens CC data; portfolio | [OEM] |
| H-25 | 60.1 MW, 54.0%; CC start 55 min | 121.4 MW, 54.5% | ISO | 11/2026 | Mitsubishi H-25 page | [OEM] |

## 7. Reciprocating gas engines

All at the generator terminals. Wärtsilä: 25 °C air, 5% tolerance. Jenbacher: natural gas, +5% tolerance. Detail in [models/reciprocating-engines](../models/reciprocating-engines.md).

| Model | Variant / rating | Hz / rpm | Output | Eff. / heat rate | Other | Date | Source | Label |
|---|---|---|---|---|---|---|---|---|
| Wärtsilä 12V34SG | — | 50 / 750 | 5,840 kW | 48.0%; 7,501 kJ/kWh | NOx basis 90 ppm @15% O₂ | 11/2026 | Wärtsilä 34SG page | [OEM] |
| Wärtsilä 12V34SG | — | 60 / 720 | 5,580 kW | 47.8%; 7,538 kJ/kWh | — | 11/2026 | same | [OEM] |
| Wärtsilä 16V34SG | — | 50 / 750 | 7,830 kW | 48.9%; 7,367 kJ/kWh | — | 11/2026 | same | [OEM] |
| Wärtsilä 16V34SG | — | 60 / 720 | 7,491 kW | 48.7%; 7,396 kJ/kWh | — | 11/2026 | same | [OEM] |
| Wärtsilä 20V34SG | — | 50 / 750 | 9,795 kW (9.80 MW) | 48.9%; 7,363 kJ/kWh | grid 30 s; full load <2 min fast / <5 min regular | 11/2026 | same | [OEM] |
| Wärtsilä 20V34SG | — | 60 / 720 | 9,388 kW | 48.8%; 7,374 kJ/kWh | — | 11/2026 | same | [OEM] |
| Wärtsilä 20V34SG Balancer | — | 50 / 750 | 10,777 kW (10.78 MW) | 47.6%; 7,560 kJ/kWh | 13.1 × 3.35 × 4.6 m, 136 t | 04/2022 | Wärtsilä Balancer leaflet | [OEM] |
| Wärtsilä 20V34SG Balancer | — | 60 / 720 | 10,368 kW (10.37 MW) | 47.5%; 7,560 kJ/kWh | — | 04/2022 | same | [OEM] |
| Wärtsilä 18V50SG | — | 50 / 500 | 18,434 kW | 50.2%; 7,165 kJ/kWh | 18.7 × 5.5 × 6.3 m, 377 t | 05/2022 | Wärtsilä 50SG leaflet | [OEM] |
| Wärtsilä 18V50SG | — | 60 / 514 | 18,875 kW (18.88 MW) | 50.0%; 7,207 kJ/kWh | — | 05/2022 | same | [OEM] |
| Wärtsilä 50SG | launch | 50 / 60 | 18.8 / 19.2 MW | "better than 48%" | superseded | pre-2020 | POWER (index only) | [OEM-old] |
| Wärtsilä engine (floating plant) | *Osman Khan* | — | 18.32 MW each | about 50% (estimate, 4-stroke) | 24 units + 30 MW ST = 470 MW | 2022 | CE Delft floating power plants report p.54, p.81 | [independent] |
| Bergen B36:45V20 | AG1 | 60 / 720; 50 / 750 | 11.2 MWe | — | Liberty Energy 45 units | 05/2026 | Powertrain International, 14 May 2026 | [trade-press] |
| Bergen B36:45V20 | AG2 | as above | 12.5 MWe | — | Crusoe ~750 MW agreement | 2026 | Piller news (index only) | [unverified] |
| Bergen B36:45 20-cyl | 2022 booklet | 60 / 720 | 11,340 kWe | — | — | 2022 | Bergen booklet (index only) | [unverified] |
| Bergen B36:45 20-cyl | 2022 booklet | 50 / 750 | 11,830 kWe | — | — | 2022 | same | [unverified] |
| Bergen B36:45 12-cyl | — | — | about 7,200 kW (~600 kW/cylinder) | — | — | — | Rolls-Royce archived page (index only) | [unverified] |
| Bergen B36:45 family | launch | — | 3.5–12 MW | "up to 50%"; CHP "over 95%" | replaced B35:40 (3.9–9.6 MW), +~20% output | 11/2018 | Rolls-Royce release, 29 Nov 2018 | [vendor-claim] |
| Jenbacher J620 | best version | 50 / 1,500 direct | 3,509 kW (3.51 MW) | 45.8% | ~37 t; up to 60,000 h to first major | ©2026 | Jenbacher J620 page; INNIO Type 6 sheet 04/2026 | [OEM] |
| Jenbacher J620 | standard | 50 / 1,500 | 3,349 kW (thermal 3,396 kW) | 44.8%; 8,036 kJ/kWh; total 90.3% CHP | — | ©2026 | same | [OEM] |
| Jenbacher J620 | best version | 60 / 1,500 + gearbox | 3,485 kW (3.49 MW) | 45.5% | — | ©2026 | same | [OEM] |
| Jenbacher J620 | Fast Start | — | 3,114 kW (overview) / 3,043 kW (table) | 43.3% | inconsistent on same page | ©2026 | Jenbacher J620 page | [unverified] |
| Jenbacher J624 | — | — | 4.25 MW | — | >500 units, OpenAI/Oracle Shackelford County | 09/2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Jenbacher J920 FleXtra | — | 50 / 1,000 | 10,606 kW (thermal 10,300 kW) | up to 48.7%; total ~94% (CHP+) | start "2 minutes" (2026) | ©2026 | Jenbacher Type 9 page | [OEM] |
| Jenbacher J920 FleXtra | — | 60 | 9,542 kW | — | ~10% less than 50 Hz | ©2026 | same | [OEM] |
| Jenbacher J920 FleXtra CHP+ | 2020 brochure | 50 | 10,400 kW | 48.7%; 7,393 kJ/kWh | modules 91 t + 45 t + 30 t; "5-minute start-up" | 2020 | INNIO J920 brochure | [OEM] |
| Jenbacher J920 PowerPack | — | 50 / 60 | 10,380 / 9,340 kWel | 49.1 / 49.9% (different basis) | — | — | INNIO PowerPack brochure (index only) | [unverified] |
| Jenbacher (VoltaGrid power pack) | — | — | 25 MW per pack (92 packs = 2.3 GW) | — | model not confirmed | 10/2025 | POWER, 15 Oct 2025 | [trade-press] |
| Caterpillar G3516 Fast Response | — | — | no rating in sources | — | ≈7 s to full load (advertised) | 03/2026 | POWER 2 Mar 2026 | [vendor-claim] |
| Caterpillar G3520K | — | — | no rating in sources | — | CCHP, Joule 4 GW | 08/2025 | Microgrid Knowledge 7 Aug 2025 | [trade-press] |
| Caterpillar G3520H | — | — | no rating in sources | — | major 80,000 h; in-frame 40,000 h (snippet) | — | trade press citing Cat (index only) | [unverified] |
| mtu 20V4000 L64 | — | 60 | 2.8 MW | — | full output in 45 s | 03/2026 | POWER 2 Mar 2026 | [vendor-claim] |
| Wärtsilä 31SG | — | — | no rating in sources | — | full output in 2.5 min | 03/2026 | POWER 2 Mar 2026 | [vendor-claim] |
| ERock genset | — | — | 0.5 MW (21.9-litre V12) | — | — | 09/2026 | SemiAnalysis | [analyst] |
| Genset (unnamed), Kentucky data center | — | — | 420 kW (32 units) | — | — | 03/2026 | TechRepublic, 3 Mar 2026 | [trade-press] |
| Cummins GTA38-G2 | black-start engine | — | 965 bhp, natural gas | — | Orange Grove LM6000 plant | 2021 | CEC TN 239305 p.52–53 | [permit] |
| Cummins diesel fire pump | — | — | 220 bhp | — | Mariposa (S-5) | 11/2010 | BAAQMD Mariposa FDOC | [permit] |

## 8. Site-rated and plant-level reference figures (LM6000PC Sprint permits)

These show how one ISO rating becomes different site numbers. Canonical home: [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md).

| Plant / condition | Output | Heat rate | Conditions | Date | Source | Label |
|---|---|---|---|---|---|---|
| Mariposa, LM6000 PC (water injection), vendor Table 1 | 49.7 MW | 8,566 Btu/kWh | 59 °F, with evaporative/heat inlet conditioning | 11/2010 | BAAQMD Mariposa FDOC p.13 | [permit] |
| Mariposa, LM6000 PD (DLE) | about 46.9 MW | about 8,276–8,283 Btu/kWh | 59 °F | 11/2010 | same | [permit] |
| Mariposa, LM6000 PF (DLE 15 ppm) | about 46.8 MW | about 8,276–8,283 Btu/kWh | 59 °F; 4 × 46.8 − 6 MW parasitic = 181.2 MW < 184 MW July need | 11/2010 | same | [permit] |
| Mariposa plant | 200 MW nominal; 194 MW net at 59 °F; 4 units at 50 MW nominal, 481 MMBtu/hr HHV each | — | near sea level | 11/2010 | BAAQMD Mariposa FDOC p.6, p.22 | [permit] |
| Orange Grove | 2 × 49.8 MW nominal | — | water injection, SCR, black start | 2021 | CEC TN 239305 p.2 | [permit] |
| Pico (combined cycle) | ~50 MW per CTG; 122 MW plant (147 MW with duct firing) | 48.4% LHV unfired; 45.7% fired | 2-on-1 | 03/2003 | CEC Pico staff assessment p.13, p.342 | [permit] |
| La Luz, 5,175 ft, permitted | 42 MW each (84 MW facility); 395.5 MMBtu/hr HHV | — | 12.18 psia ambient | 2022 | NMED La Luz Title V renewal p.10, p.41 | [permit] |
| La Luz deck, 59 °F with evap cooling | 42,286 kW (100%); 31,721 kW (75%); 21,156 kW (50%) | 8,488 / 8,964 / 10,094 Btu/kWh LHV | 5,100 ft; Sprint off at 50% | 2022 | same p.60 | [permit] |
| La Luz deck, 38 °F no inlet conditioning | 42,378 kW | 8,482 (100%); 10,119 (50%) Btu/kWh | 5,100 ft | 2022 | same p.63 | [permit] |
| La Luz deck, 90 °F with evap cooling | 40,219 kW | 8,538 (100%); 9,075 (75%); 10,289 (50%) Btu/kWh | 5,100 ft | 2022 | same p.66 | [permit] |
| La Luz guarantee | 39,191 kW | 8,775 Btu/kWh LHV | 90 °F, 18% RH, evap cooling to 64.5 °F, 5,100 ft; 10-min start to base load | 2022 | same p.53–54 | [permit] |
| Altitude effect | 42.3 ÷ 49.7 MW ≈ −15% (La Luz vs Mariposa, both 59 °F with evap cooling) | — | 5,175 ft vs near sea level | — | course fact-check log, Nov 2026 | [course-synthesis] |

## 9. Interval cross-reference (canonical home: model files and [data/maintenance-intervals](maintenance-intervals.md))

| Model | Interval | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| LM2500 family (GE LM engines generally) | hot section ~25,000 h; overhaul ~48,000 h; halved on diesel | typical, not guaranteed; stated for LM engines, not LM2500 only | 2025 | GE Vernova statement reported in Combined Cycle Journal, "2025 WTUI Recap: LM Engine Breakout Sessions", 2025 | [trade-press] |
| LM6000 | borescope every 4,000 h / 450 cycles / annually; hot section ~25,000–30,000 h, major ~50,000–60,000 h (VBR); Baker Hughes LM6000PF 25,000 / 50,000 h; GE Vernova (LM engines, via CCJ) ~25,000 / ~48,000 h | hours and cycles | 2010; 2026; 2021/2025; 2025 | GE LM6000 deck p.57; VBR Turbine Partners page (accessed 2026); Baker Hughes LM6000PF overview 2021 and PF+ 2025; CCJ 2025 WTUI recap | [OEM-old] [vendor-claim] [OEM] [trade-press] |
| LMS100 | hot section 25,000 h; overhaul 50,000 h; fired hours, no start multipliers | fired hours | 2003 / 2019 | GE LMS100 brochure p.4; factsheet 2019 | [OEM-old] |
| SGT-A35 | gas generator swap ≤24 h; >3 years base load between overhauls (RR, via broker) | — | ©2026 / 11/2026 | Omterra page; SecondWatt | [OEM] [broker] |
| SGT-800 | up to 60,000 EOH between majors; optional 48-h core exchange | EOH | 2017 / ©2026 | Siemens SGT-800 brochure 2017; Omterra | [OEM-old] |
| FT8 | fixed 25,000 h hot section (users call it outdated for cycling) | hours | 2025 | CCJ Issue 81 (WTUI/FT8 user group 2024) | [trade-press] |
| 6B.03 | 12,000 h/450 s (DLN) · 32,000/1,200 (PIP) · 64,000/2,400; unknown hardware assume 24,000 · 48,000 | factored hours/starts, gas, base load | 2021 | GE GER-3620P rev. P | [OEM] |
| 6F.03 | 24,000/900 · 24,000/900 · 48,000/2,400; catalog "32k" intervals | same | 2021 / 10/2025 | GER-3620P; GE Vernova catalog p.54 | [OEM] |
| 7E.03 | 12,000/450 (DLN) · 32,000/1,200 (PIP) · 64,000/2,400 | same | 2021 | GER-3620P | [OEM] |
| 9E.03 / 9E.04 | 12,000/450 · 32,000/900 (AGP) · 64,000/2,400; 9E.04: 32,000/900 · 32,000/900 · 64,000/1,800 | same | 2021 | GER-3620P | [OEM] |
| 7F.03 / 7F.04 / 7F.05 | 7F.03: 24,000/900 · 24,000/900 · 48,000/2,400; 7F.04: 32,000/950 · 32,000/1,250 · 64,000/2,500; 7F.05 as 7F.03 | same | 2021 | GER-3620P | [OEM] |
| 7HA.01 / .02 (9HA.01 / .02 same) | .01: 25,000/900 · 25,000/900 · 50,000/1,800; .02: 25,000/720 · 25,000/720 · 50,000/1,440 | same | 2021 | GER-3620P | [OEM] |
| Siemens HL (SGT5/SGT6-9000HL) | 33,000 EBH / 1,250 equivalent starts | equivalent base hours/starts | 2019 | Siemens portfolio p.11 | [OEM-old] |
| SGTx-2000E with Si3D repaired parts | ≈41,000 EOH / 1,500 starts; rotor casing inspection (RCIE) at 100,000 EOH (Siemens working toward 200,000 EOH) | EOH/starts | 2017 | Combined Cycle Journal No. 53 (2Q/2017), Siemens V-frame user conference report, p.60–61 | [trade-press] |
| SGT-750 | TBO printed 34,000 / 68,000 OH and 45,000 / 90,000 OH (column layout unclear) | operating hours | 2019 | Siemens portfolio p.39 | [unverified] |
| Engines | Cat top-end ~20,000 h, major ~80,000 h; Jenbacher J620 up to 60,000 h to first major; J920 majors 60,000–80,000 h; Bergen up to 60,000 h | operating hours | 2026 | Jenbacher ©2026; SemiAnalysis via course research note H5 §7 | [OEM] [analyst] |

## Conflicts and gaps

- **Basis differences, not errors:** LM6000 PF 45.4 MW net (GE Vernova, 10/2025) vs 43.3 MWe no losses (Baker Hughes, 2021); LM6000 PC 46.1 MW shaft (GE Aerospace) vs 46.5/46.8 MW net (GE Vernova) vs 43,850 kW (older brochure in La Luz permit). Always name packager, basis and edition.
- **Edition growth:** SGT-800 47.5–53 → 47.5–54 → 47.5–57 → 49.9–62.5 → 45–62 MW; SGT5-8000H 425 → 450 MW; SGT6-5000F 250 → 215/260 MW; SGT6-9000HL 405 (2019) → ~440 MW (2026); SGT-A65 53.1–66.0 → 59.6–70.8 MW; LMS100 ~100 MW (2003) → 115/118 gross (2017) → 117 net (2019) → 112.9/115.8 net (2025); 9HA.01 446 → 448 MW; 7HA.01 289 → 290 MW; 6F.03 82 → 88 MW.
- **TM2500:** "~37 MW" headlines apply to the SAC at 60 Hz (36.9 MW); DLE is ~34.4–34.5 MW. TMB 03/2025 DLE 34.2/34.3 MW vs TMF 09/2025 34.5/34.4 MW (newer factsheet wins). The 2008 "41.1%" is an error. Lease/sale ratings of 22.5 MW (Fermi) and ~25 MW (PREPA) state no basis.
- **LMS100 ramp:** 50 MW/min; the "500 MW/min" in several GE documents is a typo (fact-check log).
- **LM6000 ramp:** 30 MW/min plant ramp (PF+ simple cycle) vs 50 MW/min (1x1 CC); use ≈30–50 MW/min.
- **SGT-A35 38.1 MW column** labelled "GT61 34 MW" on the 2026 page looks mislabelled (2019 GT30 = 37.4 MW at 60 Hz).
- **Siemens CC basis:** 2019 catalog CC net vs 2025 CC sheet gross (SCC-800 2x1 at 57 MW: 163.1 net vs 164.8 gross).
- **Solar:** all current ratings index-only; Taurus 70 8,180 vs 7,965 kWe; Titan 130 15,000 / 14.8 MW (older) vs 16,530 kWe (current); Titan 250 heat-rate unit labels wrong in several documents; Titan 350 34/38 MWe vs 35/39 MW shaft.
- **Omterra page inconsistencies:** SGT-600 CC gross vs net; SGT-700 three CC figures; SGT-600 H₂ 75% vs 60%.
- **Engines:** J620 Fast Start 3,114 vs 3,043 kW; J920 start 5 vs 2 min; Bergen Crusoe MW vs unit count; Bergen has no current public datasheet.
- **Gaps:** LM6000 PG/PH current ratings; Mitsubishi J-class and M701 ratings in MW; FT8 SWIFTPAC (fixed) ratings; Mars 100, Titan 350, Taurus 60/65 pressure ratios; Caterpillar G3516/G3520 ratings; Bergen heat rate; mtu ratings beyond the L64 claim; Ansaldo GT36 rating; Kawasaki M1T-21 MW.

## Sources

Original documents behind this table (dates as given): GE Vernova "Gas Power Products and Services" catalog GEA35421 (10/2025); GE Vernova TM2500 factsheet GEA35745 (09/2025); TM2500 DLE brochure GEA31885B (03/2025); LMS100 factsheet GEA35742 (09/2025); GE Vernova LM2500 and LMS100 web pages (©2026); GE "Gas Power Systems 2017 Offerings" catalog GEA32624 (12/2016); GE LMS100 brochure GEA13640 (11/2003); GE "LMS100 Power Plants" factsheet GEA34349 (09/2019); GE LM6000 engine session deck (2010); GE–Empresa Eléctrica Nueva Esperanza LM6000PD-SPRINT contract, SEC Exhibit 10.11 (26 Sep 2008); GE LM2500 evolution backgrounder (11 May 2006); GE TM2500+ release (2 Dec 2008); GE Aerospace LM6000 marine datasheet (©2025); GE GER-3620P rev. P (2021); Baker Hughes LM6000PF (2021) and PF+ (2025) overviews; PROENERGY turnkey brochure (01/2026); Omterra OGT-400/600/700/A35 pages (©2026); Siemens gas turbine portfolio (2019) and earlier edition (~2015); AMAS Energy interactive Siemens catalog (2019); Siemens SGT-800 brochure (2017), old poster (pre-2015), Siemens Energy SGT-800 poster (2023); Siemens Energy CC technical data (2025); Siemens Energy SGen-3000W fact sheet (2021); Solar Turbines product and ratings pages (undated, index only); Solar Titan 130 genset sheet (©2009); Solar Titan 250 preliminary spec (2008); Turbomachinery Magazine "Titan 250" (2014); Mitsubishi Power FT8 MOBILEPAC, FT4000 SWIFTPAC and H-25 pages (downloaded 11/2026); Wärtsilä 34SG page (2026), Balancer leaflet (04/2022), 50SG leaflet (05/2022); Jenbacher J620 and Type 9 pages (©2026), INNIO Type 6 sheet (04/2026), J920 brochure (2020); Rolls-Royce B36:45 release (29 Nov 2018); Powertrain International (14 May 2026); BAAQMD Mariposa FDOC (11/2010); CEC Pico staff assessment (03/2003); CEC Orange Grove petition TN 239305 (2021); NMED La Luz Title V renewal (2022); SNC-Lavalin BC turbine emissions report (03/2013); UKERC/ETI gas turbine review (09/2016); NETL Gas Turbine Handbook ch. 1.1 (c.2006); Raddum, Umeå MSc thesis (2020); CE Delft floating power plants (2022); Puerto Rico Energy Bureau Resolution MI2024-0005 (08/2026); Modern Power Systems (3 Nov 2025); Tom's Hardware (25 Jul and 18 Sep 2025); IEEE Spectrum (20 Oct 2025); Baxtel (29 Apr 2026); POWER (15 Oct 2025, 2 Mar 2026); TechRepublic (3 Mar 2026); SemiAnalysis (10 Sep 2026); Green Gas Turbines comparison (12/2025, upd. 08/2026); SecondWatt RB211 dossier (11/2026); Wikipedia LM2500 and LM6000 articles; Stewart & Stevenson GTS-3200 sheet (©2023); R1 reference course (textbook, 11/2026).
