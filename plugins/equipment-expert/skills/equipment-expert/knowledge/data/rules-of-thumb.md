---
id: data/rules-of-thumb
title: Rules of thumb and conversion factors
type: data
covers: [unit conversions, heat rate to efficiency, Btu/kWh to kJ/kWh, LHV HHV ratio, capacity factor, ISO conditions, ambient derate, altitude derate, gross to net, degradation, part load efficiency, inlet pressure drop, firing temperature effect, compressor work, gearbox loss, 50 Hz vs 60 Hz size, generator speed, MW from MVA, steam injection, SPRINT gain, hydrogen volume vs energy, gas use per MW, cycling cost, maintenance factors, start definitions, condenser vacuum, combined-cycle split, capex scaling, vibration severity, reliability formulas]
as_of: 2026-11
related: [concepts/ratings-and-performance, concepts/plant-basics, concepts/gas-turbine-principles, concepts/cycles-and-steam-side, concepts/electrical-basics, concepts/fuels, concepts/data-center-power, concepts/maintenance-and-life, data/prices]
---

# Rules of thumb and conversion factors

## How to use

- Use these to **screen** an offer or translate a brochure rating before engineers run exact numbers. They are not guarantees; site performance curves from the OEM or seller always win.
- Each row states its basis (simple vs combined cycle, LHV/HHV, generic vs one machine) and source date. Rules from the engineering reference guide (supplied 11/2026) were not fact-checked; they are labelled [general-practice].
- Worked examples in the concept files: [ratings-and-performance](../concepts/ratings-and-performance.md#translating-a-rating-to-a-site-worked-example).
- Price-type factors (capex scaling) are here for completeness; actual price signals live in [data/prices](prices.md).

## 1. Units and conversions

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Power ladder | 1,000 W = 1 kW; 1,000 kW = 1 MW; 1,000 MW = 1 GW | SI | n/a | standard | [general-practice] |
| Energy | MWh = MW x hours | | n/a | standard | [general-practice] |
| Hours per year | 8,760 h | non-leap year | n/a | standard | [general-practice] |
| Capacity factor | annual MWh / (MW x 8,760) | | n/a | standard; course example 600 h ≈ 7% | [general-practice] |
| CA baseload threshold | 60% capacity factor = 5,256 h/yr | CA Title 20 §2900 | cited 11/2010 | Mariposa FDOC, BAAQMD, p.19, p.82 | [permit] |
| Heat rate to efficiency | η = 3,412.14 / HR (Btu/kWh) = 3,600 / HR (kJ/kWh) | LHV or HHV consistently | 2026 | checked against GE Vernova LMS100 factsheet 09/2025, Siemens SGT-800 poster 2023 and Siemens Energy CC technical data ©2025 | [general-practice] |
| Btu/kWh to kJ/kWh | 1 Btu/kWh = 1.055 kJ/kWh (7,935 Btu/kWh = 8,372 kJ/kWh) | | 09/2025 | GE Vernova LMS100 factsheet GEA35742 | [OEM] |
| Mechanical-drive heat rate | Btu/hp·h to Btu/kWh: SGT-750 6,121 Btu/hph = 8,209 Btu/kWh | | 2019 | Siemens GT portfolio, p.63 | [OEM-old] |
| LHV vs HHV (natural gas) | LHV ≈ 90% of HHV | natural gas | 03/2013 | SNC-Lavalin for BC Ministry of Environment, p.12 | [gov] |
| GT rating convention | Efficiency and heat rate on LHV | | 09/2016 | UKERC/ETI GT review (Davison), p.27 | [independent] |
| ISO conditions | 15 °C (59 °F), 1.013 bar (sea level), 60% RH | | 09/2016 | UKERC, p.27; GE 2017 catalog | [independent] |
| Feet to metres (example) | 5,175 ft ≈ 1,580 m | | n/a | arithmetic | [general-practice] |
| Generator speed | rpm = 120 x f / poles; f = p·n/120. 2-pole: 3,000 rpm (50 Hz), 3,600 rpm (60 Hz) | synchronous machines | 2020 | Raddum thesis, p.23-25; canonical [electrical-basics](../concepts/electrical-basics.md) | [independent] |
| MW from MVA | MW = MVA x power factor (e.g. 82.974 MVA x 0.85 = 70.5 MW) | | 2026 | course research note H3 §3.1; canonical [electrical-basics](../concepts/electrical-basics.md) | [course-synthesis] |
| Vibration severity | velocity (in/s) = mils x π x rpm / 60,000; 0.5 mil at 1,800 rpm ≈ 0.047 in/s | displacement to velocity | 11/2026 | engineering reference guide | [general-practice] |
| Vibration example scale | < 0.02 in/s smooth; > 0.11 in/s rough/alarm (use OEM and standard limits) | guide's example only | 11/2026 | engineering reference guide | [general-practice] |
| Hydrogen % by volume vs energy | 5 vol% H2 ≈ 1.6% of fuel energy (CH4 35.91 MJ/Nm³, H2 10.78 MJ/Nm³ LHV) | LHV, volumetric | 09/2016 | UKERC/ETI review, p.39 (percentage derived) | [independent] |

## 2. Ambient, site and rating-basis rules

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Temperature, simple cycle | +10 °C -> ≈ -7% power, ≈ -2.5% efficiency (relative) | SC, vs ISO 15 °C | 09/2016 (citing Gas Turbine World 2016) | UKERC, p.28 | [independent] |
| Temperature, per degree (screening form) | ≈ 0.7% power per °C above 15 °C | SC; derived from above | course | course synthesis | [course-synthesis] |
| Temperature, combined cycle | +10 °C -> ≈ -4.5% power, ≈ -0.9% efficiency | CC | 09/2016 | UKERC, p.28 | [independent] |
| Altitude, simple cycle | +100 m -> ≈ -1.1% power; efficiency unchanged | SC | 09/2016 | UKERC, p.28 | [independent] |
| Altitude, combined cycle | +100 m -> ≈ -1.2% power; < -0.1% efficiency | CC | 09/2016 | UKERC, p.28 | [independent] |
| Humidity | much smaller effect than temperature or altitude | generic | c.2006 | NETL Gas Turbine Handbook ch.1.1, p.19, p.51 | [gov] |
| Hot and high anecdote | up to -40% at 2,700 ft on a 115 °F day | one claim | ~10-11/2026 | American Oil & Gas Reporter (HiVolt Energy) | [trade-press] |
| Check: TM2500 at 30 °C | rule 35.9 x 0.895 ≈ 32 MW vs GE ≈ 31 MW | SC, 60 Hz, net | 12/2016 | GE 2017 catalog; course synthesis | [OEM-old] |
| Check: La Luz altitude | rule ≈ -17% at 1,580 m vs actual 42.3/49.7 ≈ -15% at 59 °F | LM6000PC Sprint | 02/2022; 11/2010 | La Luz Title V application p.60; Mariposa FDOC p.13 | [permit] |
| Gross to net | ≈ 1.8% power; 0.6% relative efficiency | generic | 09/2016 | UKERC, p.28 | [independent] |
| Inlet pressure drop | +1 inH2O -> ≈ -0.3% output, ≈ +0.1% heat rate (use average of clean and dirty filter ΔP) | 7FA fleet | 2Q/2017 | EPRI study in COMBINED CYCLE Journal No. 53, p.89 | [trade-press] |
| Air swallowed by a base-load 7FA | 3.5 million lbm/h of air; more than 1,300 lb/yr of particles smaller than 10 µm enter with it | 7FA, base load | 2Q/2017 | Combined Cycle Journal No. 53, p.88 | [trade-press] |
| Gearbox loss | ≈ 2% of turbine power | generic | c.2006 | NETL Handbook, p.4 | [gov] |
| 50 Hz vs 60 Hz frame size | 50 Hz model ≈ 1.4-1.5x its 60 Hz sibling (SGT5-8000H 450 MW vs SGT6-8000H 310 MW) | direct-drive frames | 09/2016; 2019 | UKERC, p.10; Siemens GT portfolio, p.64 | [independent]/[OEM-old] |
| Frequency on dual-rated units | output differs (LMS100 112.9 vs 115.8 MW at 50/60 Hz) | | 09/2025 | GE LMS100 factsheet | [OEM] |

## 3. Performance, degradation and part load

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Firing temperature | +55 °C (100 °F) -> +10-13% power, +2-4% efficiency | generic GT | c.2006 | NETL Handbook, p.35 | [gov] |
| Compressor work | ≈ 50% of turbine power (handbook); 50-70% (UKERC); ≈ 48% modelled | generic | c.2006; 09/2016; 10/2023 | NETL Handbook p.35; UKERC p.13; KTH thesis p.36 | [gov]/[independent] |
| Primary air | ≈ 25% of air burns with fuel; ≈ 75% cools and dilutes | generic | c.2006 | NETL Handbook, p.23 | [gov] |
| Degradation | 2-3% from new; up to 5% between overhauls; recover to within 1-1.5% after overhaul | generic | 09/2016 | UKERC, p.28 | [independent] |
| Early degradation (contract) | -0.32% power, +0.15% heat rate by 801-1,000 h | LM6000PD contract | 09/2008 | GE–ENE Peru contract, SEC Exhibit 10.11, Att. 11 | [OEM-old] |
| Part load, simple cycle | ≈ 80% of full-load efficiency retained at 50% load | generic | 09/2016 | UKERC, p.6, p.31 | [independent] |
| Part load, combined cycle | ≈ 90% retained at 50% load | generic | 09/2016 | UKERC, p.6, p.31 | [independent] |
| Part load, LM6000 | heat rate ≈ 19% worse at 50% load (8,488 -> 10,094 Btu/kWh) | LM6000PC Sprint, 59 °F, 5,100 ft | 02/2022 | La Luz Title V application, p.60 | [permit] |
| Water injection penalty | 0.5-2 efficiency points (LM2500/LM6000 1.4-1.9; LMS100 0.6) | SAC vs DLE | 09/2016 | UKERC, p.6, p.21 | [independent] |
| SAC vs DLE (LM2500) | SAC ≈ +1.5 MW; DLE ≈ +1.5 points efficiency | GE example | 2024 | GE Vernova GEA34108, p.16 | [OEM] |
| Steam injection | steam ≈ 5% of compressor air -> ≈ +17.5% power (surge-margin limited) | generic | 09/2016 | UKERC, p.16 | [independent] |
| SPRINT | +4% output and efficiency above 90 °F; ≈ +15% (water-injected) / +11% (DLE) at ISO; +10-40% power (NGGT) | LM6000 | 03/2003; 11/2010; 12/2001 | Pico p.344; Mariposa FDOC p.11-12; NGGT p.23 | [permit]/[gov] |
| Inlet water spray threshold | no effect below ≈ 7 °C (Trent 60) | | 09/2016 | UKERC, p.14-15 | [independent] |

## 4. Starts, ramps, minimum load and cycling cost

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Start definitions | hot ≤ 8 h down; warm 8-48 h; cold > about 48-120 h | generic | 09/2016 | UKERC, p.29 | [independent] |
| SC hot start | frames 12-30 min; aeros 5-10 min | generic | 09/2016 | UKERC, p.32 | [independent] |
| CC hot start | 30-70 min; UK cold start ≈ 215 min (3.5x hot) | generic | 09/2016 | UKERC, p.6, p.32 | [independent] |
| Ramp | SC frames 5-33%/min (mostly 7-15); CC 7-45%/min (≈10 typical); aeros 87-120%/min SC, 62-88%/min CC | generic | 09/2016 | UKERC, p.32 | [independent] |
| Ramp (generic alternative) | GTs ≈ 20%/min vs steam plant ≈ 6%/min | generic | 2020 | Raddum thesis, p.8 | [independent] |
| Minimum load | SC frames 30-50% (some 85%); frame CC 38-60%; aero CC 19-42% | generic | 09/2016 | UKERC, p.32 | [independent] |
| 1x1 vs 2x1 | adding a second GT roughly halves plant minimum load (9HA 33% vs 15%) | GE catalog | 10/2025 | GE Vernova catalog GEA35421, p.75 | [OEM] |
| Cold vs hot start cost | cold ≈ 1.5-3x hot | generic | 09/2016 | UKERC, p.37 | [independent] |
| Cost per start per MW (capital + maintenance) | hot: $19 aero, $32 large frame SC, $35 CC; cold: $32, $103, $79 | generic | 09/2016 | UKERC, p.37 | [independent] |
| Maintenance factors | residual/crude fuel x3, distillate x1.5 vs gas; a start every fired hour vs every 1,000 h x3; peaking at 110% rating x3 | frames, generic | c.2006 | NETL Handbook, p.66 | [gov] |
| Trip penalty example | one trip = 2.67 cycles on LM6000 PC HPT stage-2 disk | one part | c.2007 | GE GEK 105059 Ch.13, p.4-5 | [OEM-old] |

## 5. Combined cycle and steam side

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| CC capacity split | ≈ 2/3 gas turbine, 1/3 steam turbine | generic | 12/2001 | GE for DOE/NETL, NGGT Systems Study, p.14 | [gov] |
| SC to CC uplift (aero) | LM6000PF+ +19 MW (≈ +33%), 41.0% -> 54.9% (≈ 14 points) | one engine | 09/2025 | GE factsheet via Green Gas Turbines | [OEM] |
| Condenser pressure | 0.034-0.051 bar, water-cooled at ISO | generic | 09/2016 | UKERC, p.28 | [independent] |
| Condenser sensitivity | +1 °C cooling water ≈ +0.59 kPa condenser pressure | modelled | 10/2023 | KTH thesis, p.15 | [independent] |
| Duct firing | more MW, less efficiency (Pico 122 -> 147 MW; 48.4% -> 45.7%) | one plant | 03/2003 | Pico Staff Assessment, CEC, p.13, p.342 | [permit] |
| HRSG pressure-part life | 25-30 years typical; cycling consumes it faster | generic | 10/2025 | GE Vernova catalog, p.30 | [OEM] |
| CC water use | most water leaves as cooling-tower evaporation (Pico: 364 of 655 gpm average) | wet tower | 03/2003 | Pico, p.162 | [permit] |
| Cogeneration fuel use | up to 84% | GT CHP | 04/2000 | EPA AP-42 §3.1, p.2 | [gov] |
| Build time | TM2500 ≈ 3 months; heavy-duty GT plant 18-24 months; CC 36-48 months | vendor comparison | 03/2025 | GE TM2500 DLE brochure GEA31885B, p.4 | [OEM] |

## 6. Fuel and gas supply

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Fuel share of operating cost | 50-80% of operating budget | generic | 2024 | GE Vernova GEA34108, p.16 | [OEM] |
| Value of fuel price | $1/MMBtu saved on an LM2500 at 8,000 h ≈ $2.1M/yr | one example | 2024 | GE Vernova GEA34108, p.16 | [OEM] |
| Value of heat rate (contract) | $13,550 per Btu/kWh over guarantee; $785 per kW short | 3 x LM6000PD contract | 09/2008 | GE–ENE Peru contract, SEC Exhibit 10.11, Art. 10 | [OEM-old] |
| Gas per MW | ≈ 0.2 MMcf/d per MW (150 MMcf/d for ≈ 750 MW of engines) | one contract, recip campus | 09/2026 | SemiAnalysis | [analyst] |
| Trucked gas | 100 MW ≈ 20 MMcf/d ≈ 42 CNG trailer loads/day (471,000 scf per trailer) | illustrative | 2026 calc; trailer 09/2019 | course research note H5 §11 | [illustrative] |
| CO2 per fuel energy | natural gas 56,100 g/GJ vs coal 94,600 g/GJ (World Bank 1994 data; relative comparison only) | fuel input | c.2006 | NETL Handbook, p.37 | [gov] |
| CO2 per kWh | gas plant ≈ 391 g/kWh vs coal ≈ 879 g/kWh; modelled CC 354.64 g/kWh | output | 10/2023 | KTH thesis, p.10, p.48 | [independent] |
| Wobbe index | heating value / √(specific gravity); equal Wobbe -> same fuel-system pressure drop for same energy | definition | 09/2016 | UKERC, p.39 | [independent] |

## 7. Capex scaling (dated; prices in data/prices)

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Equipment to power island to EPC | SC FOB equipment x2 = power island; x1.1 more = EPC | generic | 09/2016 | UKERC, p.33 | [independent] |
| Scale exponent | ≈ 0.75 | generic | 09/2016 | UKERC, p.34 | [independent] |
| Aero vs frame peaker cost | aero peaker plants ≈ 50% more than frame plants (New York studies) | | 09/2016 | UKERC, p.34 | [independent] |
| CC cost scale | per-kW costs level off above ≈ 400 MW | | 09/2016 | UKERC, p.6 | [independent] |

## 7b. Levelised cost structure

| Rule | Value | Source | Label |
|---|---|---|---|
| LCOE | LCOE = (CAPEX·FCF + FOM) / (MW·CF·8,760) + VOM + HR·FC (+ CO2 transport/storage); FCF = r(1+r)^T / ((1+r)^T - 1) | KTH thesis, 10/2023, p.34-35 | [independent] |
| Fuel share of LCOE (one model) | 76% | KTH thesis, p.39 | [independent] |
| 2001 DOE study basis | 20-year term, $4/MMBtu HHV gas, 16% fixed charge rate | NGGT Systems Study, 12/2001, p.41 | [gov] |

## 8. Reliability formulas

| Metric | Formula | Source | Label |
|---|---|---|---|
| Availability | available hours / period hours | IEEE 762 via NGGT Systems Study, 12/2001, p.37-38 | [gov] |
| Reliability | 1 - forced outage hours / period hours | same | [gov] |
| FR/MFH | forced outage trips / service fired hours x 1,000,000 | same; engineering reference guide 11/2026 | [gov] |
| MTBF | fired hours / trips from an operating state | same | [gov] |
| Starting reliability | successful synchronized starts / attempts x 100% | same | [gov] |

## Conflicts and gaps

- **Compressor work share** quoted as ~50%, 50-70% and ~48% by three sources; compatible, quote as "half or more".
- **Altitude rule vs permits:** rule gives about 17% at La Luz; permit-to-permit comparison gives about 15%. Rule is for screening only.
- **Temperature rule vs GE data:** rule gives about 32 MW for a TM2500 at 30 °C; GE says about 31 MW.
- **SPRINT gain** differs by source and condition (+4% above 90 °F; +11-15% at ISO; +10-40%).
- **Ramp rule** (20%/min generic) conflicts with UKERC class-specific ranges; always name the class.
- **Gas-per-MW rule** comes from one analyst-reported contract for a reciprocating-engine campus; turbine plants with different heat rates will differ.
- **Gaps:** no humidity correction rule; no rule for generator or GSU losses in the inputs beyond the gross-to-net 1.8%; no rule for wet vs air-cooled condenser output difference (only qualitative "gives up some output on hot days").
