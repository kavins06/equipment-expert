# Knowledge index

Everything the advisor knows is under this folder. Read this file first, then open the files that match the question.

The knowledge has four layers, from quickest to deepest:

1. **Core** (`core/`): glossary, model cheat-sheet, screening checklist, course index.
2. **Lessons** (`lessons/`): the 28 course videos, each scene with its full narration, its sources line and an **On screen** block holding the charts, tables and labels the video showed. Plus `R1`, a 32-minute engineering reference course.
3. **Research notes** (`research/H1` to `H5`): the five deep research sheets written for the course.
4. **Source notes** (`sources/A_` to `G_`): the study notes on the original public documents (permits, EPA and DOE reports, OEM catalogs and datasheets, trade press), with page-level citations. `sources/source-urls.md` links every document.

Answer from the shallowest layer that settles the question, and go deeper when a figure needs its basis, date or original source.

**Priority list** (used in several lessons): the models a data-center-focused used-equipment trader typically targets: GE LM6000 (PD/PF), LM2500 family and TM2500, Siemens SGT-800, SGT-600/700, Solar Titan 250/350, heavy-duty frames, and reciprocating gas engines.

## Quick-reference (small, high-value)

- `core/model-cheat-sheet.md`: MW, Hz, efficiency, combustor options per model
- `core/glossary.md`: every acronym that appears on a broker sheet
- `core/offer-screening-checklist.md`: the end-to-end screening checklist
- `core/course-index.md`: the 28 lessons with figures used

## Topic routing

| Question is about | Open |
|---|---|
| How a plant or turbine works, cycles, units, datasheet numbers | lessons A1 to A5, `core/glossary.md`; engineering depth in lesson R1 and `sources/A_fundamentals.md` |
| What is in a package, scope, what is often missing | lessons A6, B8, D1; `core/offer-screening-checklist.md` |
| Combined cycle, HRSG, steam side | lessons A3, A7; `sources/A_fundamentals.md`, `sources/E_om_outages.md` (steam turbine-generators) |
| A specific model or maker | lessons B1 to B8; `core/model-cheat-sheet.md`; `research/H1-models.md`; `sources/D_products.md`, `sources/G_products_supplement.md` |
| Generators, switchgear, GSUs, voltage, 50/60 Hz | lessons A5, B8, C4, R1; `research/H3-electrical.md`; `sources/F_generators_misc.md` |
| Data-center buyers and projects | lesson C1; `research/H5-data-centers.md` |
| Emissions, permits | lesson C2; `sources/B_emissions.md`; real permits in `sources/C_permits_case_studies.md` |
| Fuels | lesson C3; `sources/A_fundamentals.md` (fuels, hydrogen) |
| Does it fit the site | lesson C5 |
| Hours, starts, trips, life-limited parts, where a unit is in its cycle | lessons D2, D3; `research/H4-diligence.md`; `sources/E_om_outages.md` |
| Physical condition, storage, inspection | lesson D4 |
| Value and price, what drives it | lesson D5; `research/H2-market-and-value.md` |
| Deal mechanics, risk, origin, documents | lesson D6 |
| Worked examples, screening a real offer | lessons E1, E2; the four real plants in `sources/C_permits_case_studies.md` |
| Compressors, stall, combustion chemistry, blade metallurgy, exhaust-temperature diagnostics, failure cases | lesson R1; `sources/A_fundamentals.md`, `sources/B_emissions.md`, `sources/E_om_outages.md` |
| Is a claim verified? | `provenance/fact-check-log.md` |

## All lessons

| Code | Title | Run time | File |
|---|---|---|---|
| A1 | A power plant in 10 minutes | 9:00 | `lessons/A1-a-power-plant-in-10-minutes.md` |
| A2 | How a gas turbine works | 9:22 | `lessons/A2-how-a-gas-turbine-works.md` |
| A3 | Simple cycle, combined cycle and cogeneration | 7:58 | `lessons/A3-simple-cycle-combined-cycle-and-cogeneration.md` |
| A4 | The numbers on every datasheet | 9:37 | `lessons/A4-the-numbers-on-every-datasheet.md` |
| A5 | Electricity basics for equipment people | 9:42 | `lessons/A5-electricity-basics-for-equipment-people.md` |
| A6 | What's actually in a "package" | 9:01 | `lessons/A6-what-s-actually-in-a-package.md` |
| A7 | The steam side | 10:17 | `lessons/A7-the-steam-side.md` |
| B1 | The market map | 11:40 | `lessons/B1-the-market-map.md` |
| B2 | GE LM2500 family and TM2500 | 10:46 | `lessons/B2-ge-lm2500-family-and-tm2500.md` |
| B3 | GE LM6000 family and LMS100 | 11:51 | `lessons/B3-ge-lm6000-family-and-lms100.md` |
| B4 | Siemens industrials and aeros | 10:37 | `lessons/B4-siemens-industrials-and-aeros.md` |
| B5 | Solar Turbines | 9:43 | `lessons/B5-solar-turbines.md` |
| B6 | Heavy-duty frames | 10:11 | `lessons/B6-heavy-duty-frames.md` |
| B7 | Reciprocating gas engines | 10:05 | `lessons/B7-reciprocating-gas-engines.md` |
| B8 | Generators, switchgear and GSUs | 11:43 | `lessons/B8-generators-switchgear-and-gsus.md` |
| C1 | Powering data centers | 11:11 | `lessons/C1-powering-data-centers.md` |
| C2 | Emissions for traders | 10:47 | `lessons/C2-emissions-for-traders.md` |
| C3 | Fuels | 10:15 | `lessons/C3-fuels.md` |
| C4 | 50 vs 60 Hz conversion | 10:01 | `lessons/C4-50-vs-60-hz-conversion.md` |
| C5 | Site fit | 9:31 | `lessons/C5-site-fit.md` |
| D1 | Reading an offer sheet | 9:11 | `lessons/D1-reading-an-offer-sheet.md` |
| D2 | Hours, starts and life | 9:23 | `lessons/D2-hours-starts-and-life.md` |
| D3 | Maintenance records and inspections | 8:49 | `lessons/D3-maintenance-records-and-inspections.md` |
| D4 | Physical condition | 8:38 | `lessons/D4-physical-condition.md` |
| D5 | What drives value and price | 9:21 | `lessons/D5-what-drives-value-and-price.md` |
| D6 | Deal mechanics and risk | 9:30 | `lessons/D6-deal-mechanics-and-risk.md` |
| E1 | One engine, four real plants | 9:45 | `lessons/E1-one-engine-four-real-plants.md` |
| E2 | Screening an offer end to end | 10:18 | `lessons/E2-screening-an-offer-end-to-end.md` |
| R1 | Gas turbines and AC power (reference course) | 32:40 | `lessons/R1-gas-turbines-and-ac-power-reference.md` |

## Deep research (long)

- `research/H1-models.md`
- `research/H2-market-and-value.md`
- `research/H3-electrical.md`
- `research/H4-diligence.md`
- `research/H5-data-centers.md`

## Source notes (deepest layer)

| File | Covers |
|---|---|
| `sources/A_fundamentals.md` | Gas turbine fundamentals, cycles, fuels, hydrogen (NETL handbook, DOE NGGT study, UKERC, GE fuel-flex paper, theses) |
| `sources/B_emissions.md` | Combustion, NOx, SAC vs DLE, water injection, SCR (EPA AP-42, BC report, case studies) |
| `sources/C_permits_case_studies.md` | Real permits: Mariposa, Pico, Orange Grove, La Luz (CEC, BAAQMD, SDAPCD, NMED) |
| `sources/D_products.md` | Named products: LMS100, LM6000, LM2500/TM2500, SGT-A35/RB211, SGT-800, SGT-750, GE frames |
| `sources/E_om_outages.md` | O&M, outages, aero O&M user-group findings, steam turbine-generators (CCJ, EPRI) |
| `sources/F_generators_misc.md` | AC generators, generator cooling, floating plants, grid |
| `sources/G_products_supplement.md` | GE Vernova catalog, TM2500, LM6000PF, SGT-800 product documents |
| `sources/source-urls.md` | Original public URL of every document the notes cite |

## Resolving source tags

Lessons and core files cite their evidence with tags. Every tag resolves to a file in this folder:

| Tag in text | File |
|---|---|
| `A_fundamentals §x` (or `A §x`) | `sources/A_fundamentals.md` |
| `B_emissions §x` (or `B §x`) | `sources/B_emissions.md` |
| `C_permits_case_studies §x` (or `C §x`) | `sources/C_permits_case_studies.md` |
| `D_products §x` (or `D §x`) | `sources/D_products.md` |
| `E_om_outages §x` (or `E §x`) | `sources/E_om_outages.md` |
| `F_generators_misc §x` (or `F §x`) | `sources/F_generators_misc.md` |
| `G_products_supplement §x` (or `G §x`) | `sources/G_products_supplement.md` |
| `H1_models §x` | `research/H1-models.md` |
| `H2_market_value §x` | `research/H2-market-and-value.md` |
| `H3_electrical §x` | `research/H3-electrical.md` |
| `H4_diligence §x` | `research/H4-diligence.md` |
| `H5_datacenter §x` | `research/H5-data-centers.md` |
| Short keys in the cheat-sheet (`[GEV25]`, `[SE19]`, …) | the source table at the end of `core/model-cheat-sheet.md` |

When you cite one to the user, name the file and section (for example "source notes D §2.2, from the Mariposa permit"), not the bare tag.

## Self-test

- `exam/recap-questions.md`

