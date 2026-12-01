---
id: models/siemens-industrial
title: Siemens / Omterra industrial gas turbines (SGT-400, SGT-600, SGT-700, SGT-750, SGT-800)
type: model
covers: [SGT-400, SGT-600, SGT-700, SGT-750, SGT-800, OGT-400, OGT-600, OGT-700, OGT-800, Omterra, ABB GT10, ABB GTX100, SCC-800, SCC-750, SGT-300, SGT-100, SGT-500, Finspang]
as_of: 2026-11
related: [models/siemens-aero, models/heavy-duty-non-ge, models/solar-turbines, models/ge-lm6000, models/mitsubishi-aero-and-h25, data/model-ratings, concepts/ratings-and-performance, concepts/emissions, concepts/maintenance-and-life, concepts/frequency-conversion, concepts/technology-selection, data/prices]
---

# Siemens / Omterra industrial gas turbines

Five industrial machines from 13 to 62 MW. Four are twin-shaft (SGT-400, 600, 700, 750); the SGT-800 is single-shaft. All drive the generator through a gearbox, so each can be built for 50 or 60 Hz. From 2026 the range is being renamed OGT (Omterra). Siemens/Omterra simple-cycle ratings are **gross** at the generator terminals with no inlet or exhaust losses; GE aero package ratings are net. Never compare the two without converting (see [concepts/ratings-and-performance](../concepts/ratings-and-performance.md)).

## At a glance

All simple cycle, ISO, natural gas, gross, no intake/exhaust loss, 50/60 Hz via gearbox.

| Model / rating | MW (basis) | Efficiency / heat rate | Combustor, NOx | Start | Role | Source | Label |
|---|---|---|---|---|---|---|---|
| SGT-400, 13 MW version | 12.9 MW gross ISO | 35.0%; 10,294 kJ/kWh | Can-annular DLE, <10 ppmvd | not stated | Industry, oil and gas, CHP | Omterra OGT-400 page, ©2026 | [OEM] |
| SGT-400, 15 MW version | 14.3 MW gross ISO | 35.6%; 10,103 kJ/kWh | Can-annular DLE, <10 ppmvd | not stated | Industry, oil and gas, CHP | Omterra OGT-400 page, ©2026 | [OEM] |
| SGT-600 | 24.5 MW gross ISO | 33.6%; 10,720 kJ/kWh | 3rd-gen dual-fuel DLE, ≤9 ppmvd (older units <25 ppmv) | not stated | Industry, oil and gas, CHP | Omterra OGT-600 page, ©2026 | [OEM] |
| SGT-700, 33 MW rating | 32.6 MW gross ISO | 36.8%; 9,778 kJ/kWh | 3rd-gen dual-fuel DLE, ≤15 ppmvd | not stated | Industry, oil and gas, CHP | Omterra OGT-700 page, ©2026 | [OEM] |
| SGT-700, 35 MW rating | 35.2 MW gross ISO | 38.0%; 9,466 kJ/kWh | 3rd-gen dual-fuel DLE, ≤15 ppmvd | not stated | Industry, oil and gas, CHP | Omterra OGT-700 page, ©2026 | [OEM] |
| SGT-750 | 39.8 MW gross ISO | 40.3%; 8,922 kJ/kWh | DLE, <9 ppmvd | not stated | Industry, CHP, CC | Siemens portfolio catalog, 2019, p.39 | [OEM-old] |
| SGT-800, 45 MW | 45 MW gross ISO | 38.4%; 9,381 kJ/kWh | DLE; ≤15 ppmvd applies up to 54 MW (2017 brochure, 2019 catalog) | 10 min | Industry, CHP, CC, data centers | Siemens Energy SGT-800 poster, 2023 | [OEM] |
| SGT-800, 50 MW | 50 MW gross ISO | 39.4%; 9,147 kJ/kWh | DLE; ≤15 ppmvd applies up to 54 MW | 10 min | as above | Siemens Energy SGT-800 poster, 2023 | [OEM] |
| SGT-800, 56 MW | 56 MW gross ISO | 39.5%; 9,123 kJ/kWh | DLE (no ppm printed for this rating) | 10 min | as above | Siemens Energy SGT-800 poster, 2023 | [OEM] |
| SGT-800, 57 MW | 57 MW gross ISO | 40.1%; 8,970 kJ/kWh | DLE, ≤20 ppmvd (2017) / 15–18 ppmvd (2019) | 10 min | as above | Siemens Energy SGT-800 poster, 2023; Siemens SGT-800 brochure, 2017, p.2 | [OEM] |
| SGT-800, 62 MW | 62 MW gross ISO | 41.1%; 8,759 kJ/kWh | DLE (no ppm printed) | 10 min | as above | Siemens Energy SGT-800 poster, 2023 | [OEM] |

Start figure: "10-minute start capability", Siemens SGT-800 brochure, 2017, p.1 [OEM-old]. Siemens catalog span: about 4–593 MW per turbine, Siemens portfolio catalog, 2019 [OEM-old]; the 2017 SGT-800 brochure ladder shows 4–564 MW [OEM-old].

## Identity and variants

### The Omterra rename (2026)
- Siemens Energy (with Siemens Gamesa) is rebranding as **Omterra** because its time-limited licence to use the Siemens name is expiring. The product pages say the "formerly licensed 'SGT' product portfolio is now offered under its new name, 'OGT'" — Omterra product pages, ©2026; Siemens Energy press release "Omterra brand announcement", 07/2026 [OEM]; POWER magazine, 07/2026 (index only) [trade-press].
- **SGT-400 = OGT-400, SGT-600 = OGT-600, SGT-700 = OGT-700.** The SGT-800 page also now reads "OGT-800 (formerly SGT-800)" — Omterra OGT-800 page, accessed 11/2026 [OEM]; one research note still marks the SGT-800 rename as "to confirm" [unverified]. The aero SGT-A35 is already sold as OGT-A35 ([models/siemens-aero](siemens-aero.md)).
- An "OGT-700" listing is not a copy or a new model. Brokers and records will use both names for years. Search maintenance records, bulletins and permits under both names (course synthesis).

### Lineage
| Model | Origin | Notes | Source | Label |
|---|---|---|---|---|
| SGT-600 | ABB GT10 → Alstom GT10 → Siemens SGT-600 | Built in Finspång, Sweden | NETL Gas Turbine Handbook ch.1.1, c.2006, p.8, p.34; course research note H1 §2 | [gov] |
| SGT-700 | Derived from the SGT-600, higher output and efficiency | Same package footprint as SGT-600 | Omterra OGT-700 page, ©2026 | [OEM] |
| SGT-800 | ABB GTX100: development started 1994, launched 1997 at 45 MW → Alstom → Siemens bought Alstom's industrial GT line in 2003, including Finspång | | SimTurbo blog, 08/2026; Raddum MSc thesis (Umeå Univ., at Siemens Finspång), 2020, p.10–11 | [unverified] / [independent] |
| SGT-400 | Twin-shaft, European-built | No earlier name given in inputs | course research note H1 §2 | [course-synthesis] |
| SGT-750 | Newer twin-shaft with free high-speed power turbine | | Siemens portfolio catalog, 2019, p.39 | [OEM-old] |

Rolls-Royce's aero power business also went to Siemens (see [models/siemens-aero](siemens-aero.md)); Alstom's heavy-duty business went to GE and the GT26 to Ansaldo (see [models/heavy-duty-non-ge](heavy-duty-non-ge.md)) — Davison, UKERC/ETI review, 09/2016, p.27 [independent].

### How to tell variants apart
- **SGT-800: the name covers at least nine ratings over 25 years.** Ask which rating it was built to or upgraded to. NOx, exhaust temperature and combined-cycle output change with the rating.

| Edition | Ratings (MW gross) | Efficiency | Heat rate (kJ/kWh) | Pressure ratio | Exhaust flow (kg/s) | Exhaust (°C) | Source | Label |
|---|---|---|---|---|---|---|---|---|
| Old poster, pre-2015 | 47.5 / 50.5 / 53.0 | 37.7 / 38.3 / 39.0% | 9,547 / 9,389 / 9,231 | 20.1 / 21.0 / 21.4 | 132.8 / 134.2 / 137.2 | 541 / 553 / 551 | Siemens SGT-800 poster, undated, p.1 | [OEM-old] |
| ~2015 catalog | 47.5 / 50.5 / 54.0 | 37.7 / 38.3 / 39.1% | 9,547 / 9,389 / 9,206 | 20.1 / 21.0 / 21.4 | 132.8 / 134.2 / 135.5 | 541 / 553 / 563 | Siemens gas turbine catalog, c.2015–16 (PGDG-B10006-04), p.33 | [OEM-old] |
| 2017 brochure | 47.5 / 50.5 / 54.0 / 57.0 | 37.7 / 38.3 / 39.1 / 40.1% | 9,547 / 9,389 / 9,206 / 8,970 | 20.1 / 21.0 / 21.4 / 21.8 | 132.8 / 134.2 / 135.5 / 136.6 | 541 / 553 / 563 / 565 | Siemens SGT-800 brochure, 2017 (PGDG-T10040-00-7600), p.2 | [OEM-old] |
| 2019 catalog | 47.5 / 50.5 / 54.0 / 57.0 | 37.7 / 38.3 / 39.1 / 40.1% | … / 8,970 | … / 21.8 | … / 136.6 | … / 565 | Siemens portfolio catalog, 2019, p.37 | [OEM-old] |
| 2019 interactive | 49.9 / 54.0 / 57.0 / 62.5 | 39.4 / 39.1 / 40.1 / 41.1% | 9,147 / 9,206 / 8,970 / 8,759 | 19.8 / 21.6 / 22.0 / 21.1 | 124.7 / 135.5 / 136.6 / 135.5 | 560 / 563 / 565 / 596 | Siemens portfolio, interactive edition 2019 (AMAS Energy copy), p.11, p.23 | [OEM-old] |
| 2023 poster | 45 / 50 / 56 / 57 / 62 | 38.4 / 39.4 / 39.5 / 40.1 / 41.1% | 9,381 / 9,147 / 9,123 / 8,970 / 8,759 | 18.3 / 19.8 / 22.0 / 22.0 / 21.1 | 115.1 / 124.7 / 137.7 / 136.6 / 135.5 | 547 / 560 / 564 / 565 / 596 | Siemens Energy SGT-800 poster, 2023, p.1 | [OEM] |

- Other SGT-800 figures: 53 MW at 39% (UKERC/ETI review, 09/2016, p.62) [independent]; 57 MWe, 40.1%, 6,600 rpm, PR 21.6, 136.6 kg/s, 565 °C (Raddum thesis, 2020, p.10–11) [independent]. SimTurbo (08/2026) gives 55.6 MW for the "56 MW" rating and 574 °C exhaust for the 45 MW class (the 2023 poster says 547 °C; probably transposed digits) [unverified].
- **SGT-700: two ratings** (33 and 35 MW). **SGT-400: two versions** (13 and 15 MW, PR 17.1 vs 19.5). An Omterra FAQ calls the SGT-400 a "10–15 MW" engine [OEM].
- **Shaft (mechanical-drive) ratings are higher than generator ratings.** A listing may quote the bigger number.

| Model | Mechanical-drive (shaft) rating | Generator-set rating | Source | Label |
|---|---|---|---|---|
| SGT-400 | 13.4 / 14.9 MW at 36.4 / 37.0% | 12.9 / 14.3 MW | Omterra OGT-400 page, ©2026 | [OEM] |
| SGT-700 | 36.2 / 33.5 MW at 39.0 / 37.8% | 35.2 / 32.6 MW | Omterra OGT-700 page, ©2026 | [OEM] |
| SGT-750 | 41.0 MW (41.6%) or 34.0 MW (40.4%); shaft speed range 3,050–6,100–6,405 rpm; 41 MW at 6,121 Btu/hp·h = 8,209 Btu/kWh | 39.8 MW | Siemens portfolio catalog, 2019, p.39, p.63 | [OEM-old] |

- **SGT-750 older edition:** 39.81 MW, NOx <15 ppmvd (Siemens catalog c.2015–16, p.35) [OEM-old]; 38.15 MW at 40.2% (UKERC/ETI, 09/2016, p.62) [independent]. These are uprates, not errors.
- **Other Siemens industrials named in inputs, no figures extracted:** SGT-300 and SGT-100 (the 2019 catalog covers industrial machines of 5–33 MW on p.41–49 and p.62–65; tables did not extract) — Siemens portfolio catalog, 2019 [OEM-old]. SGT-500: one Spanish assessment of a unit needing a complete overhaul (see Fleet, market and value).

## Design and package

### Twin-shaft trio: SGT-400, SGT-600, SGT-700
A gas generator (compressor plus compressor turbine on one shaft) makes hot gas; a separate free power turbine on a second shaft turns the load; a gearbox steps the power-turbine speed down to generator speed. The same core serves generator and mechanical-drive (pipeline compressor) service, so many used units come out of oil and gas — Omterra product pages, ©2026 [OEM]; course research note H1 §8 [course-synthesis].

| Item | SGT-400 | SGT-600 | SGT-700 | Source | Label |
|---|---|---|---|---|---|
| Compressor | 11-stage transonic axial; two-bearing gas-generator rotor | 10-stage transonic, variable guide vanes | 11-stage transonic axial, variable guide vanes | Omterra pages, ©2026 | [OEM] |
| Compressor turbine | 2-stage, overhung | — | — | Omterra OGT-400 page, ©2026 | [OEM] |
| Power turbine | 2-stage overhung free PT; output speed up to 10,000 rpm (12,075 rpm in an 11 MW configuration) | 2-stage uncooled free PT, 7,700 rpm | 2-stage uncooled free PT, 6,500 rpm | Omterra pages, ©2026 | [OEM] |
| PT speed range | — | 50–105% (a mechanical-drive feature) | 50–105% | Omterra pages, ©2026 | [OEM] |
| Combustor | Can-annular: six reverse-flow tubular chambers, each with its own igniter | Annular DLE | Annular DLE | Omterra pages, ©2026; course research note H1 §2 | [OEM] |
| Pressure ratio | 17.1:1 (13 MW) / 19.5:1 (15 MW) | 14.0:1 | 19.7:1 (33 MW) / 20.4:1 (35 MW) | Omterra pages, ©2026 | [OEM] |
| Exhaust | 40.0 kg/s at 555 °C (13 MW) / 44.5 kg/s at 529 °C (15 MW) | 81.3 kg/s at 543 °C | 98.7 kg/s at 531 °C (35 MW) | Omterra pages, ©2026 | [OEM] |
| Power-generation package | 14.0 × 3.1 × 4.3 m, about 84 t | 18.8 × 4.6 × 4.0 m, about 152 t | 18.8 × 4.6 × 4.0 m, about 170 t | Omterra pages, ©2026 | [OEM] |

- The SGT-600 and SGT-700 share the same package footprint, so a site laid out for one can often take the other (course synthesis).
- Exhaust 529–555 °C suits CHP and combined cycle. Packages are modular for on-site or off-site maintenance — Omterra pages, ©2026 [OEM].
- Power per tonne: an SGT-700 package is about 170 t for 35 MW, roughly 5 t/MW, against about 13 t/MW for a 20V34SG (the 20V34SG Balancer ships at about 136 t for about 10 MW) and about 20 t/MW for an 18V50SG gas engine (derived, illustrative; see [models/reciprocating-engines](reciprocating-engines.md)) [illustrative].

### SGT-750
- Twin shaft, free high-speed power turbine at 6,100 rpm, geared to the generator; PR 24.3; exhaust 115.4 kg/s at 468 °C — Siemens portfolio catalog, 2019, p.39 [OEM-old].
- 13-stage compressor, can burners, 2-stage compressor turbine, 2-stage power turbine — Raddum thesis, 2020, p.10–11 [independent].

### SGT-800
| Item | Value | Source | Label |
|---|---|---|---|
| Shaft layout | Single shaft, compressor and turbine on one rotor carried on **two bearings** | SimTurbo blog, 08/2026; Siemens SGT-800 brochure, 2017, p.1 | [unverified] / [OEM-old] |
| Compressor | 15 stages; variable guide vanes on the first 3 stages; PR 18.3–22:1 depending on rating; exit about 20 bar and 430 °C | Siemens SGT-800 brochure, 2017, p.1; SimTurbo, 08/2026 | [OEM-old] / [unverified] |
| Combustor | Annular, **30 third-generation DLE burners**, dual fuel with on-load changeover | SimTurbo, 08/2026; Siemens SGT-800 brochure, 2017, p.1 | [unverified] / [OEM-old] |
| Turbine | 3-stage reaction turbine, about 6,600 rpm (6,608 rpm in older documents) | Siemens SGT-800 brochure, 2017, p.1–2; SimTurbo, 08/2026 | [OEM-old] |
| Drive | Gearbox to generator speed; both 50 and 60 Hz packages include a gearbox | Siemens SGT-800 brochure, 2017, p.1–2 | [OEM-old] |
| Climate options | Hot-climate option (more power and efficiency) and cold-climate option | Siemens SGT-800 brochure, 2017, p.1 | [OEM-old] |
| Classic package | 285 t (285,000 kg); 20.8 × 7.3 × 6.6 m; auxiliaries on a separate skid inside the enclosure | Siemens SGT-800 brochure, 2017, p.2; Siemens portfolio catalog, 2019, p.37 | [OEM-old] |
| Single-lift package | 305 t (305,000 kg); 22.0 × 4.7 × 5.3 m; turbine, gearbox and auxiliaries on one base frame; 3-point mount (e.g. power barges) | Siemens SGT-800 brochure, 2017, p.2; Siemens portfolio catalog, 2019, p.37 | [OEM-old] |
| Dimensions basis | Exclude inlet filter house and stack; include the AC generator | Siemens SGT-800 brochure, 2017, p.2 | [OEM-old] |

A single-lift SGT-800 at about 305 t decides cranes, roads, bridges and ports; a single-lift LM6000 package is about 280 t for comparison (see [models/ge-lm6000](ge-lm6000.md)).

## Performance details

### Combined cycle (gross vs net changes by document year)
| Plant | Configuration | Output | Efficiency | Basis | Source | Label |
|---|---|---|---|---|---|---|
| SCC-600 | 1x1 | 36.5 MW | 50.7% | Gross (table) | Omterra OGT-600 page, ©2026 | [OEM] |
| SCC-600 | 2x1 | 74.2 MW | 51.6% | Table says gross; body text calls 51.6% "net" | Omterra OGT-600 page, ©2026 | [OEM] |
| SCC-700 (35 MW rating) | 1x1 / 2x1 | 49.8 MW / 100 MW | 54.5% / 54.7% | Gross | Omterra OGT-700 page, ©2026 | [OEM] |
| SCC-700 (33 MW rating) | 1x1 / 2x1 | 46.8 MW / 92.6 MW | 53.6% / 53.7% | Gross | Omterra OGT-700 page, ©2026 | [OEM] |
| SCC-700 | 2x1 | 91.6 MW | 53.1% | Net (body text) | Omterra OGT-700 page, ©2026 | [OEM] |
| SCC-750 | 1x1 / 2x1 | 51.55 MW / 103.74 MW | 53.25% / 53.58% | Net | Siemens portfolio catalog, 2019, p.39 | [OEM-old] |
| SCC-750 | 1x1 / 2x1 | 53.9 MW / 108.1 MW | 54.1% / 54.3% | Gross, 2PNRH | Siemens Energy CC technical data, ©2025, p.5 | [OEM] |
| SCC-800 | 1x1 | 66.6–80.7 MW | 53.8–58.0% (heat rate 6,693–6,207 kJ/kWh) | Net; 2-pressure non-reheat, 3PNRH for the 57 MW rating | Siemens SGT-800 brochure, 2017, p.2; Siemens portfolio catalog, 2019, p.37 | [OEM-old] |
| SCC-800 | 2x1 | 135.4–163.1 MW | 54.7–58.6% | Net | as above | [OEM-old] |
| SCC-800 | 1x1 | 66.5–89 MW (89 MW at 59.6% for the 62 MW rating) | 57.2–59.6% | Gross, 3PNRH | Siemens Energy CC technical data, ©2025, p.6 | [OEM] |
| SCC-800 | 2x1 | 134.5–182 MW (182 MW at 60.6% for the 62 MW rating) | 57.8–60.6% | Gross, 3PNRH | Siemens Energy CC technical data, ©2025, p.6 | [OEM] |
| SCC-800, 57 MW rating | 2x1 | 163.1 MW (2019) vs 164.8 MW (2025) | 58.6% vs 59.1% | Net (2019) vs gross (2025): same plant, two numbers | Siemens 2019 catalog; Siemens Energy CC data 2025 | [OEM-old] / [OEM] |

- In the 2025 SCC-800 2x1 at 182 MW, the steam side contributes about 182 − 2 × 62 = 58 MW, about a third (derived; course synthesis) [course-synthesis].
- The SGT-800's hot exhaust (541–596 °C) is why it beats the more efficient but cool-exhaust LMS100 in combined cycle (course synthesis from G tables) [course-synthesis].
- The feature poster says configurations up to 6x1 exist — Siemens Energy SGT-800 feature poster, undated [OEM].
- Headline claims vs tables: "> 40% simple cycle efficiency" vs a table maximum of 40.1% gross (net would be lower); "> 58.5%" combined cycle is reached only by the 2x1 upper bound (58.6%); 1x1 maximum is 58.0% — Siemens SGT-800 brochure, 2017, p.1–2 [OEM-old].

### Part load, ambient and island duty
- SGT-800 CC efficiency at 50% load drops from 55.6% to 48.3% (keeps 87%) — UKERC/ETI review, 09/2016, p.31 [independent].
- The SGT-750 can run at lower load to extend maintenance intervals while efficiency stays above 40% — Siemens portfolio catalog, 2019, p.38 [OEM-old].
- The 2017 SGT-800 brochure carries power and heat-rate curves against compressor intake temperature from −40 °C to +50 °C for all four ratings and the hot-climate option (no values extracted) — Siemens SGT-800 brochure, 2017, p.2 [OEM-old].
- SGT-800 offers "fast load-following for grid support or island mode" — Siemens SGT-800 brochure, 2017, p.1 [OEM-old].
- Island-grid simulation (Raddum thesis at Siemens Finspång, 2020) [independent]:

| Test | SGT-800 (single shaft) | SGT-750 (twin shaft) |
|---|---|---|
| Largest load step from 10 MW initial load | 40 MW (more than 0.7 of rating) at all ambients, dip to about 0.95 f0; at −30 °C, 50 MW with 0.96 f0 dip | 20 MW (more than 0.5 of rating) at all ambients, 0.91 f0 dip at 30 °C; at −30 °C, 30 MW with 0.87 f0 dip |
| Trip of one of two units at 50% load | about 0.975 f0 | 0.919 f0 at ISO; 0.85 f0 at 30 °C, about 20 s recovery |
| Three-unit case | about 0.992 f0 | about 0.97 f0 |
| Sensitivity κ = Δn/ΔP (pu) | 0.052 | 0.19 |
| Limits reached | TIT and TOT | Gas-generator speed limit plus TIT |
| Control | Minimum-value selector of limiters incl. T52 (TIT), temperature controller with VGVs, bleed, maximum load | Limiters incl. frequency/load, start, gas-generator speed, temperature, pressure ratio, load-loss detection, flame sustain |

  Brief over-temperature (under 10 s) is tolerated. A twin shaft can overspeed ("rush") on load loss but keeps its gas generator at its design point (Raddum, 2020, p.13, p.16, p.29–31, p.43–49) [independent]. Meaning for a data-center island: the single-shaft SGT-800, with its large rotating inertia coupled to the generator, rides through load steps and trips far better than the twin-shaft SGT-750 (course synthesis).
- Fuel in transients: H2/natural-gas mixes with Wobbe close to natural gas (Wobbe 51.2, 47.7 and 48.3 for 25, 50 and 100% cases vs 53 for natural gas) behaved like natural gas in load steps; a low-Wobbe "75%" case (actually 82 wt% N2, Wobbe 17.6) could not take large steps because of fuel-system and valve capacity; raising fuel pressure 15% helped — Raddum, 2020, p.49–50, p.62 [independent].

### Repowering and floating plants
- Helsingborg: an SGT-800 repowering raised Västhamn from 64 to 126 MWe — NETL Gas Turbine Handbook ch.1.1, c.2006, p.56 [gov].
- Siemens SeaFloat barge: SGT-800 combined cycle, 150–300 MW, claimed 54.18% (false precision); a 600 MW version claimed 61% in text and Table 14 but 60% in Table 12; range 150 to more than 650 MW; NOx below 25 ppm; resulting CO2 estimate 482–641 g/kWh — CE Delft, floating power plants assessment, 07/2022, p.54–55 [independent].

## Emissions and fuel

| Model | NOx (ppmvd @15% O2 unless noted) | CO | Turndown / low-emission range | Fuel | H2 claim | Source | Label |
|---|---|---|---|---|---|---|---|
| SGT-400 | <10 (rating table); ≤15 down to 30% load (DLE description) | — | DLE to 30% load | True dual-fuel DLE, automatic changeover at any load | 30 vol% with DLE; 65% with diffusion burners (unabated NOx) | Omterra OGT-400 page, ©2026 | [OEM] |
| SGT-600 (current, 3rd-gen DLE) | ≤9 vppm | <9 vppm | 50% turndown; same DLE system for gas and liquid | Gas or dual fuel; up to 40% nitrogen; low gas supply pressure 24.5 bar(a) | 75% in one place, 60% in another (page inconsistent) | Omterra OGT-600 page, ©2026 | [OEM] |
| SGT-600 (older DLE) | <25 ppmv over 50–100% load; 18 EV cone burners | — | 50–100% load | — | — | NETL Gas Turbine Handbook ch.1.1, c.2006, p.25 | [gov] |
| SGT-700 | <15 vppm | <20 vppm | 50% turndown | Dual-fuel DLE | Up to 55% | Omterra OGT-700 page, ©2026 | [OEM] |
| SGT-750 | <9 (2019); <15 (c.2015 edition) | — | — | — | — | Siemens catalogs 2019 p.39 and c.2015 p.35 | [OEM-old] |
| SGT-800 47.5 / 50.5 MW | ≤15 | — | — | Natural gas, other gases in spec, diesel No. 2, dual fuel, on-load changeover; tolerates inerts, H2 and heavy hydrocarbons | — | Siemens SGT-800 brochure, 2017, p.1–2 | [OEM-old] |
| SGT-800 54 MW | ≤15–17 (2017); 15 (2019) | — | — | as above | — | Siemens SGT-800 brochure, 2017, p.2; Siemens portfolio catalog, 2019, p.37 | [OEM-old] |
| SGT-800 57 MW | ≤20 (2017); 15–18 (2019) | — | — | as above | — | as above | [OEM-old] |
| SGT-800 (general) | "capable of single-digit NOx and CO" (claim); 15–25 per SimTurbo | — | — | — | 75% vol capability (2023 poster); "targeting 100% by 2025" (poster and 2025 CC document); 30% in real projects (Leipzig Süd, 2 × 62 MW); all 30 burners rig-tested at 30% and 50% | Siemens SGT-800 brochure, 2017; Siemens Energy SGT-800 poster, 2023; Siemens Energy CC data, 2025; SimTurbo, 08/2026 | [vendor-claim] |

- Both an old and a new SGT-600 are honestly "DLE", but only the third-generation unit meets a ≤9 ppm permit. Ask which combustor generation is fitted and whether it was upgraded (course synthesis; see [concepts/emissions](../concepts/emissions.md)).
- Raddum (2020, p.10–11) lists SGT-750 and SGT-800 below 15 ppmvd [independent]. The course's summary: Siemens/Omterra DLE is 9–15 ppm across the industrial range (course research note H1 §8) [course-synthesis].
- Hydrogen history: in 2016 Siemens SGT-600/700/800 DLE ran stably on 30–40% H2, 15% vol was "accepted", and 100% H2 was shown at 10 MW load with NOx 60% higher — UKERC/ETI review, 09/2016, p.49–52 [independent]. The 100%-by-2025 target is not confirmed as met in any input. Treat every H2 percentage as a capability statement that may need hardware changes (see [concepts/fuels](../concepts/fuels.md)).
- The SGT-600's 24.5 bar(a) supply pressure is well below an aero's (an LM6000 needs 675 ± 20 psig at the baseplate), which can save a fuel-gas compressor (course synthesis; see [concepts/fuels](../concepts/fuels.md)).

## Maintenance and life

| Item | Figure | Basis | Source | Label |
|---|---|---|---|---|
| SGT-800 major overhaul interval | Up to 60,000 EOH between majors | Equivalent operating hours; maintenance based on time or cycles | Omterra OGT-800 page, accessed 11/2026; Siemens SGT-800 brochure, 2017, p.1 | [vendor-claim] |
| SGT-800 core exchange | Optional 48-hour core engine exchange (single-lift packages) | — | as above | [vendor-claim] |
| SGT-800 interval extension | Third-party (GE Vernova cross-fleet service) claims it can extend SGT-800 intervals by up to 40,000 hours / 900 starts | Search snippet | GE Vernova SGT-800 cross-fleet page (snippet) | [vendor-claim] |
| SGT-750 "maintenance interval (TBO)" | 34 kOH / 68 kOH and 45 kOH / 90 kOH (i.e. 34,000 / 68,000 OH and 45,000 / 90,000 OH), printed in the power-generation and mechanical-drive areas; layout does not say which belongs to which | Operating hours | Siemens portfolio catalog, 2019, p.39 | [OEM-old] |
| SGT-600 maintenance claim | "Only 14 scheduled maintenance days over a 17-year service cycle" | — | Omterra OGT-600 page, ©2026 | [vendor-claim] |
| SGT-400 / 600 / 700 intervals | No figures in any input | — | course research notes H4 §10, cheat-sheet gaps | — |

- **How Siemens counts life:** Siemens and the former Alstom fleet convert every start into equivalent hours and add them to running hours (EOH), linearly or elliptically; GE counts factored hours and starts separately. Each OEM counts differently, so an EOH figure cannot be compared with a GE factored-hours figure without the OEM formula — GE GER-3620P, 2021, p.5; TWI FAQ, undated [OEM] / [independent]. Generic baseline (TWI): combustor inspection 8,000 EOH, HGP 24,000 EOH, major about 48,000–50,000 EOH [independent]. See [concepts/maintenance-and-life](../concepts/maintenance-and-life.md).
- Present the SGT-750 interval as "34–45 kOH (first figure) and 68–90 kOH (second figure), depending on application" until a clearer source is found (the Siemens gas turbine portfolio catalog, 2019, p.39 prints "34 kOH / 68 kOH" and "45 kOH / 90 kOH" without clear column labels) [course-synthesis].
- **Bulletins:** ask for the Siemens/Omterra service-bulletin compliance list with status and dates, as for GE TILs (course research note H4 §7) [course-synthesis].
- **Known issues:** no model-specific failure history for the SGT-400/600/700/750/800 appears in the inputs (gap).

## Fleet, market and value

| Model | Units | Operating experience | Reliability / availability | Source | Label |
|---|---|---|---|---|---|
| SGT-400 | "Units sold 507"; "more than 500 units" | "over 12.7 million hours"; a key-facts box on the same page shows "Total operating hours > 165K" and "Total starts > 118K" (probably the fleet leader, mislabelled) | — | Omterra OGT-400 page, ©2026 | [OEM] |
| SGT-600 | 363 sold | >14 million operating hours | 96.2% average availability, 99.8% reliability | Omterra OGT-600 page, ©2026 | [OEM] |
| SGT-700 | 165 sold | >6.2 million EOH; fleet leader above 162,000 h | 98.3% average availability, 99.8% reliability | Omterra OGT-700 page, ©2026 | [OEM] |
| SGT-800 | >300 (c.2015); >325 (2017); >350 (2019); >370 (2019 interactive); 620 installations (2026, per SimTurbo citing Siemens) | >4 M EOH (c.2015); >5 M fleet hours (2017); 7 M EOH (2019); >20 M hours (2026) | Fleet reliability >99.4% (poster) | Siemens catalogs and brochures 2015–2019; Siemens Energy feature poster; SimTurbo 08/2026 | [OEM-old] / [vendor-claim] / [unverified] |

- SGT-800 market-share claim: more than 60% share of the 42–75 MW range over the last five years — Siemens Energy SGT-800 feature poster, undated [vendor-claim].
- **Resale and support:** popular, still-supported fleets (LM6000, LM2500, TM2500, SGT-800, Solar Titan/Taurus, 7FA/7EA) are easier to resell, service and finance — Pipeline & Gas Journal, 09/2026, via course research note H2 §5 [trade-press]. The SGT-800 is on that list; the SGT-600/700 have smaller fleets (363 and 165 units).
- **Low end:** one Spanish assessment of an SGT-500 needing a complete overhaul said it had "very limited residual value" and could not even be treated as a source of spare parts — SGT-500 report (cloudfront), date not confirmed, via search summary [unverified].
- **Supply:** Siemens Energy's medium gas-turbine capacity reportedly rose from about 50 to about 80 units a year — Utility Dive 11/2026; PGJ 09/2026; Turbomachinery Magazine 11/2026 [trade-press]. Siemens Energy order, backlog and data-center figures are in [models/heavy-duty-non-ge](heavy-duty-non-ge.md#fleet-market-and-value).
- **Prices:** no Siemens-industrial-specific price in the inputs. Use the general signals in [data/prices](../data/prices.md) (2026: used $1.5–1.7M/MW, refurbished about $1.3M/MW, both broker figures with no stated scope; new $2–2.5M/MW, Aurora — Reuters, 11/2026).
- **Priority status:** SGT-800 and SGT-600/700 are priority models for data-center-focused traders; the cluster of 20–60 MW machines is where bridge and prime power buys (course synthesis).

## Buyers and real projects

| Project | Equipment | Figures | Source | Label |
|---|---|---|---|---|
| Amata B.Grimm, Thailand | 18 × SGT-800 + 9 × SST-400 steam turbines | — | Siemens portfolio catalog, 2019, p.36 | [OEM-old] |
| Ende Andina, Bolivia | 14 × SGT-800 | More than 1 GW added | Siemens portfolio catalog, 2019, p.36; SimTurbo, 08/2026 | [OEM-old] |
| Near Colón, Panama | 6 × SGT-800 | About 440 MW combined cycle | SimTurbo, 08/2026 | [unverified] |
| Leipzig Süd, Germany | 2 × SGT-800, 62 MW | About 30% H2 in operation | SimTurbo, 08/2026 | [unverified] |
| Västhamn, Helsingborg, Sweden | SGT-800 repowering | 64 → 126 MWe | NETL Gas Turbine Handbook, c.2006, p.56 | [gov] |
| Siemens SeaFloat barges | SGT-800 combined cycle | 150–300 MW at a claimed 54.18% | CE Delft, 07/2022, p.54–55 | [independent] |

- Typical buyers: industry, CHP, combined cycle and oil and gas (all four); data-center bridge and prime power (SGT-800, SGT-600/700 in the 20–60 MW cluster) — Siemens/Omterra role statements; course synthesis.
- No named data-center project using a Siemens industrial turbine appears in the inputs (gap). Siemens Energy says more than 60% of its US gas-turbine orders in 2025 were linked to AI data centers (see [models/heavy-duty-non-ge](heavy-duty-non-ge.md#fleet-market-and-value)).

## Trader's checklist

1. **Name:** treat SGT and OGT as the same machine; search records, bulletins and permits under both.
2. **SGT-800 rating:** which of 45 / 50 / 56 / 57 / 62 MW (or older 47.5 / 50.5 / 53 / 54 / 49.9 / 62.5)? Built or upgraded? Get the rating plate and the edition of the datasheet. NOx and CC output follow the rating.
3. **Basis:** Siemens simple-cycle numbers are gross, ISO, no inlet/exhaust losses. Siemens CC numbers are net in 2019 documents and gross in 2025. Net site output will be lower. Note the edition year next to every figure.
4. **SGT-600/700 combustor generation:** older SGT-600 DLE (18 EV burners) <25 ppm vs third-gen ≤9 ppm. Ask for the combustor hardware list and upgrade records.
5. **Genset or mechanical drive:** twin-shaft units often come from pipelines. Quote generator MW (SGT-700 35.2 MW), not shaft MW (36.2 MW). A converted mechanical-drive unit needs a gearbox, generator and controls.
6. **Frequency:** gearbox and generator are built for one frequency; "offered at 50 or 60 Hz" does not mean switchable. See [concepts/frequency-conversion](../concepts/frequency-conversion.md).
7. **Life:** EOH since last major against the 60,000 EOH claim (SGT-800); for SGT-400/600/700 ask for the OEM interval schedule, since no public figure exists. Ask whether a core exchange was done and which core serial is in the package.
8. **Logistics:** single-lift SGT-800 305 t; classic 285 t; SGT-700 package about 170 t; SGT-600 about 152 t.
9. **Fuel:** SGT-600 needs only about 24.5 bar(a) gas; check the buyer's supply pressure for the others.
10. **Hydrogen claims:** separate equipment capability (SGT-800 75%) from operating practice (30% at Leipzig Süd).

Red flags: shaft MW quoted as electrical MW; "DLE" without a generation or ppm; "OGT" presented as a different or newer machine; SGT-800 rating not stated; SimTurbo-type third-party numbers used as datasheet figures.

## Conflicts and gaps

**Conflicts**
- SGT-800 ratings change by edition: 47.5–53 → 47.5–54 → 47.5–57 → 49.9–62.5 → 45–62 MW. Trust the 2023 poster for current ratings; older units may carry older ratings.
- SGT-800 speed 6,608 rpm (older documents) vs 6,600 rpm. Same machine; use "about 6,600 rpm".
- SGT-800 54 MW PR: 21.4 (2017 brochure / 2019 catalog) vs 21.6 (2019 interactive; Raddum 2020 gives 21.6 for the 57 MW rating). Unresolved.
- SGT-800 45 MW exhaust: 547 °C (2023 OEM poster) vs 574 °C (SimTurbo 2026). Trust the OEM poster.
- SGT-800 NOx at 57 MW: ≤20 ppm (2017 brochure) vs 15–18 ppm (2019 catalog). Trust the newer catalog for 2019-build hardware, but ask.
- SGT-800 fleet: 300 → 325 → 350 → 370 → 620 units. Growth over time plus different counting (units sold vs installations).
- SGT-800 hydrogen: 75% capability (2023), "targeting 100% by 2025" (poster and 2025 CC document), 30% in operation. The 2025 target is not confirmed as met.
- SCC-800 2x1 at the 57 MW rating: 163.1 MW net at 58.6% (2019) vs 164.8 MW gross at 59.1% (2025). Basis change, not a plant change.
- SGT-400 fleet: 507 units / 12.7 M hours vs "165K hours / 118K starts" on the same Omterra page. Trust the 12.7 M fleet figure; the 165K is probably the fleet leader.
- SGT-600 H2: 75% vs 60% on the same page; SCC-600 2x1 51.6% labelled gross in the table and net in the text.
- SGT-700 CC: 100 MW at 54.7% gross vs 91.6 MW at 53.1% net vs 92.6 MW at 53.7% gross (33 MW rating) on one page.
- SGT-600 DLE NOx: <25 ppmv (c.2006 handbook) vs ≤9 ppm (2026). A generation change, not an error.
- SGT-750: 38.15 MW / 40.2% (2016) and 39.81 MW, NOx <15 (c.2015) vs 39.8 MW, NOx <9 (2019). Uprates.
- 2025 Siemens CC sheet: the SGT-800 1x1 table columns are headed "35 MW / 33 MW rating" (copied from the SGT-700 page); the values match the 62/57/56/50/45 MW ratings.

**Gaps**
- No maintenance intervals for SGT-400/600/700 in any input; SGT-750 interval layout unclear.
- No start times for SGT-400/600/700/750.
- No model-specific known issues or bulletins.
- No price signals specific to Siemens industrial units.
- No named data-center project using a Siemens industrial turbine.
- SGT-300, SGT-100 and SGT-500 ratings not extracted.
- SGT-800 ambient derate curve exists (2017 brochure) but no values were extracted.

## Sources
- Omterra (formerly Siemens Energy), OGT-400, OGT-600, OGT-700 product pages, ©2026, downloaded 11/2026 — [OEM]
- Omterra, OGT-800 (formerly SGT-800) product page, accessed 11/2026 — [OEM]
- Siemens Energy press release "Omterra brand announcement", 07/2026 — [OEM]; POWER magazine, "Siemens Energy will shed the Siemens name, rebrand as Omterra", 07/2026 (index only) — [trade-press]
- Siemens Power and Gas, "Siemens gas turbine portfolio" catalog, ©2017–2019 (PGDG-B10006-06-7600, 0219), and its interactive edition hosted by AMAS Energy — [OEM-old]
- Siemens, gas turbine catalog, older edition (PGDG-B10006-04), c.2015–16 — [OEM-old]
- Siemens AG, "Gas turbine SGT-800. For power generation applications", 2017 (PGDG-T10040-00-7600) — [OEM-old]
- Siemens, SGT-800 poster (47.5/50.5/53.0 MW), undated, pre-2015 — [OEM-old]
- Siemens Energy, "Industrial gas turbine SGT-800" poster, 2023; SGT-800 feature poster, undated (Siemens Energy branding) — [OEM] / [vendor-claim]
- Siemens Energy, "Gas turbines at combined-cycle power plants – Configurations and technical data", ©2025 — [OEM]
- SimTurbo, "SGT-800 Industrial Gas Turbine" blog, 28 Aug 2026 — [unverified]
- A. Raddum, "Transient Performance of Siemens SGT-750 and SGT-800", MSc thesis, Umeå University (at Siemens Industrial Turbomachinery, Finspång), 2020 — [independent]
- J. Davison, "A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas", UKERC/ETI, 09/2016 — [independent]
- NETL / C. Soares, Gas Turbine Handbook ch.1.1, c.2006 — [gov]
- CE Delft, summary assessment of floating power plants, 07/2022 — [independent]
- GE Vernova, GER-3620P, 2021 (EOH definition) — [OEM]; TWI Ltd FAQ on maintenance intervals, undated — [independent]
- Pipeline & Gas Journal, 09/2026; Utility Dive, 17 Nov 2026; Turbomachinery Magazine, 13 Nov 2026 — [trade-press]
- SGT-500 assessment report (cloudfront), date unknown, via search summary — [unverified]
- Reuters / Magica, 9 Nov 2026 (general price signals) — [broker] / [analyst]
