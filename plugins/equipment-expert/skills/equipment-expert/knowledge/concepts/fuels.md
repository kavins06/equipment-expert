---
id: concepts/fuels
title: Fuels - gas quality, Wobbe, pressure, dual fuel, diesel and hydrogen claims
type: concept
covers: [natural gas quality, Wobbe index, modified Wobbe index, heating value, LHV, HHV, fuel gas pressure, fuel gas compressor, superheat, dew point, Na K, vanadium, fuel variability, lean gas, sour gas, LPG, LNG, dual fuel, diesel backup, distillate, liquid fuel hours, residual oil, hydrogen blending, hydrogen-ready, flashback]
as_of: 2026-09
related: [concepts/emissions, concepts/data-center-power, concepts/site-fit, concepts/packages-and-scope, concepts/maintenance-and-life, models/ge-lm6000, models/ge-lm2500-tm2500, models/siemens-industrial, models/siemens-aero]
---

# Fuels

## Key facts

- **Get the unit's fuel specification and put it next to the buyer's gas analysis.** A real one (GE LM6000PD, 2008 contract for Peru): pipeline gas 850–1,200 Btu/scf, Wobbe 45–60; supply 675 ± 20 psig at the baseplate; at least 50 °F (28 °C) superheat; Na + K ≤0.2 ppm fuel-equivalent from all sources. (GE–Empresa Eléctrica Nueva Esperanza LM6000PD-SPRINT DLE contract, SEC Exhibit 10.11, 09/2008, spec MID-TD-0000-1, Att. 1 [OEM-old])
- **Wobbe index = heating value ÷ √(specific gravity).** Equal Wobbe means equal energy through the same fuel valve, so the engine treats the gases alike. (UKERC/ETI review, 09/2016, p.39 [independent])
- **Wobbe tolerance by machine:** E-class frames (6B.03, 9E) more than ±30%; LM6000PF ±25%; F/HA frames ±15%. Global LNGs fall within ±5.1% of nominal modified Wobbe. Beyond ±10% variation an LM6000 may need separate fuel trains. (UKERC, 09/2016, Table 7 [independent]; GE Vernova aero fuel-flex whitepaper GEA34108, 2024, Table 2 [OEM]; GE LM6000 spec, 09/2008 [OEM-old])
- **US EPA "natural gas" needs only ≥70% methane**, so pipeline gas varies by place and sometimes hour to hour. (GE Vernova whitepaper GEA34108, 2024, p.6 [OEM])
- **LHV vs HHV:** turbine datasheets use LHV, about 90% of HHV; emission factors and permits often use HHV. (BC MoE / SNC-Lavalin report, 03/2013, p.12 [gov])
- **Aeros need high gas pressure** (675 psig for the LM6000); industrial units less (SGT-600: 24.5 bar(a)). A shortfall means a fuel gas compressor in someone's scope; the Pico LM6000 plant built its own compressor station on a 0.26-acre parcel about 500 ft away. (GE spec 09/2008 [OEM-old]; Omterra OGT-600 page, 2026 [OEM]; Pico Staff Assessment, CEC, 03/2003, p.14 [permit])
- **DLE is fragile on bad gas:** liquids cause flashback; fast composition swings (methane 65–85% within hours offshore) outrun chromatographs and controls. Diffusion/SAC combustors are tolerant: two water-injected LM2500s in Argentina ran more than 200,000 h on 48–69% CO₂ fuel. (PI Ltd / Oil & Gas UK, 02/2015, p.5, p.19–20 [independent]; GE whitepaper GEA34108, 2024, p.12 [OEM])
- **Diesel costs life.** LM engine maintenance intervals are halved on diesel; GE frames count distillate at a fuel severity factor of 1.5 (residual 3–4, crude 2–3). (GE Vernova statement reported by CCJ, 2025 WTUI recap [trade-press]; GE GER-3620P, 2021 [OEM])
- **Diesel emits more NOx:** about 42 ppm with water injection vs 25 ppm on gas. Check the permit allows liquid firing and for how many hours. (GE LM6000 engine session deck, 2010, p.9 [OEM-old])
- **Aeros cannot burn vanadium-bearing fuel:** V <0.2 ppm and alkali <0.2 ppm. Ash deposits can derate a unit by up to 15%. (GE whitepaper GEA34108, 2024, p.10 [OEM]; NETL Gas Turbine Handbook, c.2006, p.64 [gov])
- **Hydrogen per volume is not hydrogen per energy:** CH₄ 35.91 MJ/Nm³ vs H₂ 10.78 MJ/Nm³ (LHV; ≈35.9 vs ≈10.8 MJ/m³), so 5 vol% H₂ ≈ 1.6% of fuel energy and 20 vol% ≈ 7%. 5 vol% cuts CO₂ by only about 1%. (UKERC, 09/2016, Table 6 [independent]; derived [course-synthesis]; KTH thesis, 2023, p.40, p.48 [independent])
- **Hydrogen flame speed:** 770 cm/s vs 54 cm/s for methane (other sources give ~6–10×): DLE premixers are the hardest to adapt (flashback). (UKERC, 09/2016, Table 6 [independent])
- **"Hydrogen-ready" headlines need footnotes:** LM2500XPRESS web "up to 75%" vs DLE fact sheet 35%; GE aero DLE still 5% in 2024; SGT-800 claims 75% capability but its real project runs at 30% (Leipzig Süd). (GE Vernova LM2500 page, ©2026 [vendor-claim]; GE Vernova whitepaper GEA34108, 2024 [OEM]; SimTurbo blog, 08/2026 [unverified])

## How it works

### What "natural gas" means

- Mostly methane, plus ethane, CO₂ and nitrogen. US EPA: ≥70% methane; EU: no more than 20% inerts. BC adds an alternative definition: gross calorific value 950–1,100 Btu/scf (35.4–41.0 MJ/m³). (GE whitepaper GEA34108, 2024, p.6 [OEM]; BC MoE report, 03/2013, p.15 [gov])
- AP-42 uses 1020 Btu/scf (HHV) as the standard heating value. (EPA AP-42 §3.1, 04/2000, p.10 [gov])
- **LNG** is gas cooled to –162 °C, shrinking to under 1/600 of its volume; regasified it is about 90% CH₄. (GE whitepaper GEA34108, 2024, p.6–7 [OEM])
- Gas quality differs between pipelines and can change hour to hour. Changes in methane number, heating value or Wobbe can force derating. (SemiAnalysis, 10 Sep 2026 [analyst])

### The Wobbe index

- Wobbe = heating value ÷ √(specific gravity). Fuels with equal Wobbe give the same fuel-system pressure drop for the same energy. **Modified Wobbe index** also divides by √(absolute fuel temperature). (UKERC, 09/2016, p.39 [independent]; Umeå thesis (Raddum), 2020, p.22 [independent]; GE whitepaper GEA34108, 2024, p.6 [OEM])
- Machine tolerances: see Key facts. LM6000 DLE requires modified Wobbe 40–60 and fuel LHV ≥18,000 Btu/lb; SAC needs ≥6,500 Btu/lb. Baker Hughes quotes LM6000PF fuel flexibility of 40–60 MWI with more than 10%/min rate of change. (GE spec MID-TD-0000-1, 09/2008 [OEM-old]; Baker Hughes LM6000PF overview, 2021, p.5 [OEM])
- Wobbe ignores flame speed and chemistry: reactive species such as H₂ can need hardware changes even when Wobbe matches. (UKERC, 09/2016, p.39 [independent])
- Most pipeline gas is fine. Trouble comes from field gas, high-N₂ or high-CO₂ gas, or sites that blend supplies: get the unit's fuel limits in writing. (Course synthesis [course-synthesis])

### Pressure and the fuel gas compressor

- Aeroderivatives run high pressure ratios (LM6000 29.6–33.5:1), so fuel must arrive at high pressure: LM6000 675 ± 20 psig at the baseplate. (GE 2017 catalog, 12/2016 [OEM-old]; GE spec 09/2008 [OEM-old])
- Industrial twin-shaft units need less: SGT-600 low gas supply pressure 24.5 bar(a); it also handles up to 40% nitrogen. (Omterra OGT-600 page, 2026 [OEM])
- If the pipeline delivers less, the site needs a fuel gas compressor: extra equipment, extra parasitic power, extra maintenance, and a scope question. Pico (2 × LM6000PC Sprint): separate compressor station on a 0.26-acre parcel about 500 ft away; gas from a 12-inch line from PG&E Line 132 (2.0 miles in most sections, "approximately 3 miles" in the summary). (Pico SA, CEC, 03/2003, p.4, p.14 [permit]) Mariposa took gas through a 4-inch, 580-ft lateral from PG&E Line 2. (Mariposa FDOC, BAAQMD, 11/2010, p.11 [permit])
- Aeros need better fuel-gas conditioning than rugged industrial turbines. (AOGR, ~10/2026 [trade-press])
- Low-BTU process gases (steel-mill gas 100–190 BTU/scf, 80–90% below natural gas) need fuel compression to 12–30 bar, large passages and diffusion combustors. (GE whitepaper GEA34108, 2024, p.8 [OEM])

### Wet, dirty and changing gas

- **Liquids:** a slug of liquid can let the flame race back into a DLE premixer (flashback). Hence the ≥50 °F superheat rule. DLE is intolerant of heavy ends (C10+); LM6000 DLE gas-manifold braze failures were traced to deposits. (GE spec 09/2008 [OEM-old]; PI Ltd, 02/2015, p.13 [independent]; GE LM6000 engine session deck, 2010, p.80–86 [OEM-old])
- **Variability:** on one platform CH₄ swung between 65% and 85% and heating value between roughly 1000 and 1350 BTU in the hours after a shutdown; chromatographs respond in several minutes, too slowly for DLE. Results: rumble, flameouts, trips, OEM re-tuning. (PI Ltd, 02/2015, p.5, p.19–20 [independent]) See [concepts/emissions](emissions.md#dles-load-window-and-fuel-sensitivity).
- **Salts:** sodium and potassium corrode hot blades. The 0.2 ppm Na+K limit counts every source: fuel, air, injection water and steam. (GE spec 09/2008 [OEM-old])
- **Diffusion (SAC) combustors** have maximum flame stability and wide fuel tolerance. Example: two LM2500s in Argentina, >200,000 h on 48–69% CO₂ gas. Lean methane: up to 60% CO₂/N₂, 360–640 BTU/scf vs 911 for CH₄. (Wikipedia "Dry low emission" [unverified]; GE whitepaper GEA34108, 2024, p.7, p.12 [OEM])
- **Sour gas:** more than 314 ppmv sulfur or 4 ppmv H₂S; H₂S above 100 ppm can kill within minutes; exhaust must stay above the acid dew point. (GE whitepaper GEA34108, 2024, p.7 [OEM])
- **NGL, ethane, propane, LPG:** storable as liquids but need a vaporiser; aeros run on anything from 100% propane to 100% butane. (same, p.7–8, p.11 [OEM])
- **Blending / bi-fuel:** used for supply shortfalls, to bring off-spec fuel into spec, or for cost. (same, p.14–15 [OEM])
- **Same LHV, different Wobbe:** two gases with equal LHV can have different Wobbe indexes; low Wobbe gives combustion instability, high Wobbe gives instability and higher NOx; more heavy hydrocarbons can cause coking; H₂S causes clogging and corrosion (Combined Cycle Journal No. 53, 2Q/2017, p.58 [trade-press]).
- **Oil carry-over case (REO Cogen):** compressor oil fouled the fuel-gas pipeline, forcing accelerated nozzle replacement and frequent DLE remapping; hydrolazing and chemical cleaning took CO from 24.8 ppm to 5.8–9 ppm (Combined Cycle Journal No. 81, 2025, p.48 [trade-press]). See [cases/engineering-failure-cases](../cases/engineering-failure-cases.md#52-fuel-gas-contamination-reo-cogen).

### Dual fuel and diesel backup

- Many buyers want a second fuel, usually diesel stored on site, in case gas fails. Best systems switch while running: SGT-A35 automatic changeover at any load; SGT-400 true dual-fuel DLE with changeover at any load; SGT-600/700 third-generation dual-fuel DLE (same DLE system for gas and liquid). Some GE aero configurations offer online gas–diesel transfer without shutdown. (Omterra OGT-A35 and OGT-400/600/700 pages, 2026 [OEM]; GE Vernova, ©2026 [vendor-claim])
- Hardware to look for: liquid fuel skid (pumps) for dual fuel; on the GE TM2500 DLE trailer, a diesel fuel boost skid and a diesel fuel purge skid. (GE TM2500 DLE brochure GEA31885B, 03/2025, p.5 [OEM])
- TM2500 runs gas, LPG and/or distillate; its DLE is dual fuel and needs no water injection. GE claims "the only" dual-fuel aero DLE meeting 15 ppm on gas (LM2500XPRESS). (GE Vernova TM2500 page and brochure, 2025 [OEM]; GE Vernova LM2500 page, ©2026 [vendor-claim])
- **Life cost:** LM engines: hot section ~25,000 h and overhaul ~48,000 h, halved on diesel. GE frames: fuel severity factor 1.0 gas, 1.5 distillate, 2–3 crude, 3–4 residual (each distillate hour counts as 1.5 hours). Older handbook: residual or crude ×3, distillate ×1.5. (GE Vernova via CCJ, 2025 [trade-press]; GE GER-3620P, 2021 [OEM]; NETL Gas Turbine Handbook, c.2006, p.66 [gov])
- **Emissions cost:** NOx about 42 ppm on liquid with water injection vs 25 on gas; AP-42 uncontrolled NOx 0.88 lb/MMBtu distillate vs 0.32 gas; PM higher. SoLoNOx low-emission range narrows to 65–100% load on liquid. (GE LM6000 session deck, 2010, p.9 [OEM-old]; EPA AP-42, 04/2000 [gov]; PI Ltd, 02/2015, p.12 [independent])
- **Operating history:** offshore dual-fuel DLE units suffered burner cracking from diesel nozzle "caking"; one could not run long on diesel; gas/diesel changeover trips were common even on SAC dual-fuel units. (PI Ltd, 02/2015, p.14, p.20 [independent])
- **Data-center fuel redundancy:** independent feeds, redundant piping, stored LNG or dual fuel, redundant boost compression; diesel storage is the usual fallback. (SemiAnalysis, 10 Sep 2026 [analyst])

### Liquid fuels beyond diesel

- Residual and crude oil need Na/K removal by water washing plus a magnesium additive for vanadium; TIT is held below 900 °C and blades washed every 100–120 h. Shunde (China): TIT held at 990 °C because the Mg additive limit is 1105 °C (MgO hardens and V₂O₅ corrodes at 1120 °C); water injection at 1.3× fuel flow adds 9–10 MW; residual-oil savings $22M per year at 0.5 capacity factor (1995 dollars). (NETL Gas Turbine Handbook, c.2006, p.35, p.40–41, p.64 [gov])
- Biodiesel and ethanol work; ethanol in Brazil (2010) matched natural-gas performance; alcohols cannot be water-washed. (GE whitepaper GEA34108, 2024, p.13–14 [OEM])

### Fuel economics

- Fuel is 50–80% of the operating budget; a $1/MMBtu saving on an LM2500 running 8000 h is about $2.1M per year. In the KTH LCOE model fuel is 76%; in BC's LNG case fuel is 73–92% of total cost. (GE whitepaper GEA34108, 2024, p.16 [OEM]; KTH thesis, 2023, p.39 [independent]; BC MoE report, 03/2013, p.53 [gov])

### Why hydrogen is different

| Property (18 bar, 420 °C air, 200 °C fuel) | CH₄ | H₂ | CO |
|---|---|---|---|
| LHV, MJ/Nm³ | 35.91 | 10.78 | 12.63 |
| LHV, MJ/kg | 50.06 | 119.97 | 10.10 |
| Stoichiometric temperature, K | 2206 | 2376 | 2370 |
| Max laminar flame speed, cm/s | 54 | 770 | 2.7 |
| Autoignition delay at 1000 °C, s | 1×10⁻³ | 2×10⁻⁵ | 4×10⁻² |
| Flammability, vol% | 5–15 | 4–75 | 12.5–74 |
| Wobbe, MJ/m³ | 48.21 | 40.9 | 12.85 |

Source: UKERC/ETI review, 09/2016, p.39, Table 6 [independent]. Other sources: KTH (2023) CH₄ 50 vs H₂ 119.78 MJ/kg, 32.44 vs 9.72 MJ/m³, flame velocity 0.45 vs 2.82 m/s; NETL (2022) 141.86 vs 55.53 MJ/kg and 10,050 vs 32,560 kJ/m³ (HHV-type, unlabelled); adiabatic flame 2254 °C vs 1963 °C. (KTH p.18 [independent]; NETL H2 review, 08/2022, p.3–4 [gov])

- **Flashback:** turbulent flame speed exceeds flow velocity (often in the boundary layer, or by vortex breakdown in swirl flows). H₂ makes flashback worse and blowout less likely. Laminar flame speed rises non-linearly: little change until H₂ dominates; roughly triples at a 70% blend. (UKERC p.40 [independent]; NETL p.4–5 [gov])
- **Autoignition:** much shorter delay; reheat (SEV) combustors in the GT26 are sensitive (about 10% H₂ on existing hardware). (UKERC p.41, p.51 [independent])
- **Autoignition temperature vs autoignition delay (two different properties):** autoignition *temperature* is CH₄ 539 °C vs H₂ 585 °C (I W. Sudiasa, MSc thesis, KTH, 10/2023, p.18 [independent]); the UKERC table above gives autoignition *delay* at 1000 °C, where H₂ is far faster (2×10⁻⁵ s vs 1×10⁻³ s for methane) (UKERC/ETI review, 09/2016, p.39 [independent]). A higher ignition temperature does not make H₂ "harder to autoignite" in a premixer: the short delay is what drives flashback and autoignition risk.
- **NOx:** stoichiometric flame about 150 K hotter; uncontrolled H₂ flames can make more than 8× the NOx of natural gas; in lean premix little change up to about 35 vol% H₂; a 10% blend raises NOx about 4%. (UKERC p.7, p.41 [independent]; NETL p.9, p.22 [gov]; KTH p.18 [independent])
- **Whole-package impacts:** fuel accessories (larger volumes, welded piping, leak detection), enclosure ventilation and H₂ detection for low-luminosity flames, controls (combustion dynamics), HRSG/SCR (NOx, duct burners). Leaked H₂ rises and collects; the flame is non-luminous; ignition energy is very low. LM6000 spec: above 5% H₂ a separate start fuel may be needed; above 30% H₂, Group B electrical classification. Higher flue-gas dew point raises HRSG cold-end condensation risk. (GE Vernova catalog, 10/2025, p.9 [OEM]; UKERC p.44 [independent]; GE spec 09/2008 [OEM-old]; KTH p.18 [independent])
- **Diluent effects:** N₂ or steam raise turbine flow and pressure, threatening surge margin; steam dilution raises blade heat flux and speeds TBC oxidation. Grazzani (F-class for H₂, CC): premix 58.47%; diffusion + N₂ 56.49% (–1.98 points); diffusion + steam 55.76% (–2.71); <20 ppm NOx needs N₂:H₂ ~16:1 or steam:H₂ ~7.5:1. Chiesa (V94.3A): H₂ undiluted +0.75 points CC, +1.36 points SC; pressure ratio 17 → 18.5 (steam) or 19.7 (N₂); output up by up to a third. Siemens aeros at 100% H₂ with WLE need about 20 t/h demineralised water for about 25 ppm NOx. (UKERC p.42–48 [independent]; NETL p.17 [gov])
- H₂/NG mixes with Wobbe near natural gas (51.2, 47.7, 48.3 vs NG 53) behaved like NG in SGT load-step simulations; a high-N₂ case (Wobbe 17.6) could not take large steps because of valve capacity; +15% fuel pressure helped. (Umeå thesis, 2020, p.49–50, p.62 [independent])

### Hydrogen capability snapshots (by date)

| Date | Claim | Source | Label |
|---|---|---|---|
| 2016 | Diffusion combustors to 95% H₂; GE 6B.03 to 95% (DLN to 30%); Daesan (Korea) 85–97% since 1997; GE aero DLE 5%, SAC 35–85%; Siemens SGT-600/700/800 DLE stable at 30–40%, 15 vol% "accepted", 100% H₂ at 10 MW load with NOx 60% higher; Solar Titan 130 DLN 65% H₂ coke-oven gas in rig tests | UKERC/ETI, 09/2016, p.49–52 | [independent] |
| 2019–2022 | MHI diffusion to 100%, DLN ~30%, multi-cluster 100% (target 2024); GE DLN 2.6e (9HA) to 50%, DLN 2.6+ ~15%; Siemens DLE E/F/H to 30%, aero WLE 15–100%, H2DeCarb 50–60%; Ansaldo FlameSheet retrofit to 40%; Solar SoLoNOx 20%; MAN DLE 20%, diffusion 60%; Kawasaki micro-mix 100% (2020 demo) | NETL H2 review, 08/2022, p.14–21 | [gov] |
| 2023 | GE retrofit to 35% for 6B/7E/9E; Ansaldo GT36 0–50% | KTH thesis, 2023, p.18 | [independent] |
| 2024 | GE aero DLE still 5%, SAC 35–85%; an LM5000 in Germany ran up to 50% H₂ from 1986 | GE whitepaper GEA34108, 2024, p.11 | [OEM] |
| 2025 | LM6000 H₂ up to 35% (DLE), 100% (SAC); TM2500 up to 35% (factsheet) vs 75% for +G4 SAC "package changes required"; LM2500XPRESS 35%; LMS100 30%+; Whyalla, South Australia: four LM6000VELOX, 200 MW, 100% H₂ plant; Brigalow: 12 LM2500XPRESS, ~400 MW, 35% H₂ initially | GE Vernova catalog, 10/2025, p.11–13, p.56–59; TM2500 factsheet 09/2025 | [OEM] |
| 2021–2025 | Baker Hughes LM6000PF "experienced burning 9% vol H₂" | Baker Hughes LM6000PF overviews, 2021/2025 | [OEM] |
| 2026 | LM2500XPRESS "up to 75% H₂" (web) | GE Vernova LM2500 page, ©2026 | [vendor-claim] |
| 2026 | SGT-A35: 100% H₂ with WLE, only 15% with DLE | Omterra OGT-A35 page, 2026 | [OEM] |
| 2026 | SGT-400: 30 vol% DLE, 65% diffusion (unabated NOx); SGT-600: 75% in one place, 60% in another; SGT-700: 55% | Omterra pages, 2026 | [OEM] |
| 2023 / 2025 | SGT-800 "capable to burn 75% hydrogen" (2023 poster); "targeting 100% by 2025" (2025 CC document); SimTurbo: 75% equipment capability, 30% in real projects (Leipzig Süd, 2 × 62 MW), all 30 burners rig-tested at 30% and 50% | Siemens Energy poster 2023; Siemens Energy CC data 2025; SimTurbo 08/2026 | [OEM] / [unverified] |

- **Blend tiers (ETN):** 0–10% needs no modification; 10–30% no substantial changes; up to 100% a broader refit. (KTH thesis, 2023, p.18–19 [independent])
- **Ammonia as fuel:** liquefies at –33 °C vs –253 °C for H₂; GE and IHI developing a 100% ammonia combustor for 6F/7F/9F, targeted 2030. (GE Vernova catalog, 10/2025, p.10 [OEM])

## Figures

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| LM6000 pipeline gas heating value | 850–1,200 Btu/scf | fuel spec | 09/2008 | GE LM6000 contract spec MID-TD-0000-1 | [OEM-old] |
| LM6000 Wobbe | 45–60 (DLE modified Wobbe 40–60) | — | 09/2008 | same | [OEM-old] |
| LM6000 fuel LHV minimum | DLE ≥18,000 Btu/lb; SAC ≥6,500 Btu/lb | — | 09/2008 | same | [OEM-old] |
| LM6000 gas pressure | 675 ± 20 psig at baseplate | — | 09/2008 | same, Att. 1 | [OEM-old] |
| LM6000 superheat | ≥50 °F (28 °C) | above dew point | 09/2008 | same | [OEM-old] |
| Na + K (all sources) | ≤0.2 ppm fuel-equivalent | — | 09/2008 | same | [OEM-old] |
| Aero liquid fuel V / alkali | <0.2 ppm each | — | 2024 | GE whitepaper GEA34108, p.10 | [OEM] |
| SGT-600 gas supply | 24.5 bar(a); up to 40% N₂ | — | 2026 | Omterra OGT-600 page | [OEM] |
| Wobbe tolerance | E-class >±30%; LM6000PF ±25%; F/HA ±15% | — | 2016 | UKERC Table 7 | [independent] |
| Global LNG spread | ±5.1% of nominal MWI | — | 2024 | GE whitepaper Table 2 | [OEM] |
| Separate fuel trains | Wobbe variation beyond ±10% | LM6000 | 09/2008 | GE LM6000 spec | [OEM-old] |
| Diesel effect on LM intervals | halved | — | 2025 | GE Vernova via CCJ WTUI recap | [trade-press] |
| Fuel severity factor (GE frames) | gas 1.0; distillate 1.5; crude 2–3; residual 3–4 | hours-side maintenance factor | 2021 | GE GER-3620P | [OEM] |
| NOx on liquid (water injection) | 42 ppm vs 25 ppm gas | — | 2010 | GE LM6000 session deck p.9 | [OEM-old] |
| Ash deposit derate | up to 15% | — | c.2006 | NETL GT Handbook p.64 | [gov] |
| 5 vol% H₂ | ≈1.6% of fuel energy; CO₂ −1% (43.70 → 43.28 kg/s; 354.64 → 351.23 g/kWh) | derived from LHVs; KTH model | 2016 / 2023 | UKERC Table 6; KTH p.40, p.48 | [course-synthesis] / [independent] |
| 20 vol% H₂ | ≈7% of fuel energy | derived from 10.78 and 35.91 MJ/Nm³ | — | course derivation | [course-synthesis] |

## What it means for a deal

1. **Fuel spec vs gas analysis first.** Compare Wobbe, heating value, contaminants, dew point and variability before price. Most pipeline gas fits; field, blended or high-inert gas may not, especially for DLE.
2. **Pressure:** if site gas arrives below the engine requirement, someone supplies and pays for a compressor (equipment, power, maintenance, space, permits). Ask early.
3. **Dual fuel:** confirm hardware is fitted (liquid skid, boost and purge skids), the permit allows liquid firing and how many hours, and the liquid-fuel hours to date.
4. **Price used units on fuel history:** a unit that ran half its life on diesel has used more life than its hour meter shows (intervals halved on LM engines). (course research note H2 §5.10 [course-synthesis])
5. **Hydrogen:** treat as marketing until you know the combustor the claim applies to, volume vs energy basis, and whether it was demonstrated or is a "capability" after package changes. Claims describe the newest build; a used unit's limit depends on the combustor and fuel system it actually has.
6. **Data-center buyers** care about fuel redundancy (firm gas plus backup); see [concepts/data-center-power](data-center-power.md#gas-supply).

## Traps and red flags

- Offer sheet says "natural gas" with no fuel spec.
- "Hydrogen-ready" or "up to 75% H₂" without combustor type, basis or demonstration; percentages by volume sound bigger.
- "Dual fuel" without the liquid skid, or a permit that forbids liquid firing.
- Hour meter quoted without hours by fuel type.
- High-H₂S, high-CO₂, NGL-rich or variable field gas offered to a DLE unit.
- Ignoring the compressor: an LM6000 needs 675 psig at the baseplate.
- Mixing LHV and HHV when comparing heat rate or emissions.

## Questions to ask

1. The unit's fuel specification (heating value, Wobbe/MWI range, pressure, superheat, contaminant limits, allowed rate of change)?
2. Buyer's gas analysis, delivery pressure at the fence, and variability (chromatograph data)? Firm or interruptible?
3. Fuel gas compressor: needed? In whose scope? Who maintains it?
4. Hours by fuel type since new and since last overhaul? Fuel analyses on file?
5. Dual-fuel hardware fitted and tested? Changeover at load or only at shutdown? Liquid storage and permit hours?
6. Last combustor and fuel-nozzle inspection; any nozzle caking, burner cracking, premixer damage?
7. For hydrogen: which combustor, what % by volume and by energy, demonstrated where, which package changes?

## Conflicts and gaps

- **H₂ flame speed ratio:** 770 vs 54 cm/s (≈14×, UKERC), ~3 vs ~0.3 m/s (10×), 2.82 vs 0.45 m/s (≈6×, KTH). Say "roughly ten times faster". (Course fact-check log, 11/2026)
- **TM2500 H₂:** 35% (factsheet) vs 75% (+G4 SAC with package changes; web case). **LM2500XPRESS:** 75% web vs 35% DLE fact sheet. **SGT-600:** 75% vs 60% on the same page. **SGT-800:** 75% capability vs 30% real project; 100%-by-2025 target unconfirmed.
- **Steam/H₂ NOx data** are model-specific and dated; no current used-unit H₂ data.
- **Gaps:** no source gives Solar or Wärtsilä fuel specs; no public cost for a fuel gas compressor; no source on gas compression parasitic load.

## Sources

- GE / Empresa Eléctrica Nueva Esperanza, LM6000PD-SPRINT DLE supply contract with specs MID-TD-0000-1/-3, SEC EDGAR Exhibit 10.11, 26 Sep 2008.
- GE Vernova (Goldmeer et al.), "Gas to Power: The Art of the Possible" aero fuel-flexibility whitepaper GEA34108, 2024.
- UKERC/ETI (J. Davison), "A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas", 09/2016.
- US DOE/NETL, "A Literature Review of Hydrogen and Natural Gas Turbines", 08/2022; NETL Gas Turbine Handbook ch.1.1, c.2006.
- KTH MSc thesis (Sudiasa), 10/2023; Umeå University MSc thesis (Raddum), 2020.
- PI Ltd for Oil & Gas UK, Technical Note ENV002 Rev01, 02/2015.
- BC Ministry of Environment / SNC-Lavalin regulatory overview, 03/2013; US EPA AP-42 §3.1, 04/2000.
- GE GER-3620P, Heavy-Duty GT O&M Considerations, rev. P, 2021; Combined Cycle Journal, 2025 WTUI recap (LM engines), 2025.
- GE Vernova Gas Power catalog, 10/2025; TM2500 factsheet 09/2025; TM2500 DLE brochure 03/2025; LM2500 web page ©2026; GE LM6000 Engine Session deck, 2010; GE 2017 catalog.
- Omterra (ex-Siemens Energy) OGT-400/600/700/A35 pages, 2026; Siemens Energy SGT-800 poster 2023 and CC data 2025; SimTurbo SGT-800 blog, 08/2026; Baker Hughes LM6000PF/PF+ overviews 2021/2025.
- CEC Pico Staff Assessment, 03/2003; BAAQMD Mariposa FDOC, 11/2010.
- SemiAnalysis, 10 Sep 2026; AOGR (P. Gregg, HiVolt Energy), ~Oct–Nov 2026.
