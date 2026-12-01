---
id: INDEX
title: Knowledge index
type: index
---

# Knowledge index

This knowledge base is the Power Equipment Trader's Course rebuilt for an AI expert: organised the way an expert thinks, with every figure carrying its value, unit, basis, date, original source and trust label. Read this file first, route the question, then read the files.

## How the knowledge is written

- **Figure format:** `45.4 MW net, ISO, 60 Hz — GE Vernova Gas Power catalog, 10/2025 [OEM]`. Basis (ISO or site, gross or net or shaft, 50 or 60 Hz, LHV or HHV, fired or factored hours, scope) is always stated when it matters.
- **Trust labels:** `[OEM]` current maker document · `[OEM-old]` maker document 2019 or earlier · `[permit]` regulatory filing · `[gov]` government or agency · `[independent]` academic, engineering body, insurer · `[trade-press]` industry news · `[analyst]` market analysts · `[broker]` broker or seller claim · `[vendor-claim]` unproven marketing claim · `[course-synthesis]` the course author's reasoning · `[general-practice]` standard engineering knowledge without a source · `[unverified]` single weak or garbled source · `[illustrative]` hypothetical.
- **Sources:** `sources.md` lists every original document with date and link. "Course research note H1–H5" refers to the course's internal research sheets (November 2026), cited where no original document was available.
- **Template headings:** concept files: Key facts, How it works, Figures, What it means for a deal, Traps and red flags, Questions to ask, Conflicts and gaps, Sources. Model files: At a glance, Identity and variants, Design and package, Performance details, Emissions and fuel, Maintenance and life, Fleet, market and value, Buyers and real projects, Trader's checklist, Conflicts and gaps, Sources.

## Question routing

| Question is about | Read first | Then |
|---|---|---|
| A specific model or family | its `models/` file ("At a glance") | `data/model-ratings.md`, `data/maintenance-intervals.md`, `data/prices.md` |
| Which technology or model suits a job | `concepts/technology-selection.md` | the model files; `concepts/data-center-power.md` |
| MW, MWh, capacity, plant and buyer types | `concepts/plant-basics.md` | `concepts/cycles-and-steam-side.md` |
| How a gas turbine works, compressors, combustors, blades, diagnostics | `concepts/gas-turbine-principles.md` | `cases/engineering-failure-cases.md` |
| Simple vs combined cycle, cogeneration, HRSG, steam turbine | `concepts/cycles-and-steam-side.md` | `concepts/packages-and-scope.md` |
| Heat rate, efficiency, ISO vs site, derates, gross vs net | `concepts/ratings-and-performance.md` | `data/rules-of-thumb.md`, `concepts/site-fit.md` |
| Hz, poles, voltage, MVA, power factor | `concepts/electrical-basics.md` | `concepts/generators-switchgear-gsu.md` |
| Generators, switchgear, breakers, GSUs | `concepts/generators-switchgear-gsu.md` | `data/electrical-equipment.md`, `data/lead-times.md` |
| A 50 Hz unit for a 60 Hz buyer (or the reverse) | `concepts/frequency-conversion.md` | the model file |
| Data-center buyers: backup, bridge, prime, N+1, island duty | `concepts/data-center-power.md` | `cases/data-center-projects.md` |
| NOx, CO, DLE, water injection, SCR, permits | `concepts/emissions.md` | `data/emission-limits.md`, `cases/us-peaker-and-cc-plants.md` |
| Fuel gas quality, pressure, dual fuel, hydrogen | `concepts/fuels.md` | the model file ("Emissions and fuel") |
| Will it work at this site (heat, altitude, water, noise, grid) | `concepts/site-fit.md` | `concepts/ratings-and-performance.md`, `data/rules-of-thumb.md` |
| What a "complete package" includes | `concepts/packages-and-scope.md` | `checklists/offer-screening.md` |
| Hours, starts, trips, intervals, life-limited parts, status labels | `concepts/maintenance-and-life.md` | `data/maintenance-intervals.md`, the model file |
| Maintenance records, borescopes, shop reports, OEM support | `concepts/records-and-inspections.md` | `checklists/documents-to-request.md` |
| Storage, preservation, physical inspection, tests | `concepts/condition-and-storage.md` | `checklists/site-inspection.md` |
| Title, origin, payment, scams, guarantees, tests, logistics, contracts | `concepts/deal-mechanics-and-risk.md` | `checklists/red-flags-and-scams.md` |
| Market conditions, backlogs, why prices rose | `concepts/market-2024-2026.md` | `data/lead-times.md` |
| Price, value, what a unit is worth | `concepts/value-and-pricing.md` | `data/prices.md` |
| Screening an offer | `checklists/offer-screening.md` | `cases/transactions-and-offers.md` (worked example) |
| What to ask a seller | `checklists/seller-question-bank.md` | the model file ("Trader's checklist") |
| Real plants and permits | `cases/us-peaker-and-cc-plants.md` | `data/emission-limits.md` |
| A term or acronym | `glossary.md` | the file it links to |
| Where a figure comes from | `sources.md` | `conflicts-and-gaps.md` |
| Learning the course, quizzes | `curriculum.md` | `quiz.md` |


## Machines (`models/`)

One file per family: variants and ratings, identity and naming traps, package, performance, emissions and fuel, maintenance and life, fleet and value, buyers and projects, trader's checklist.

| File | Title | Figures as of |
|---|---|---|
| `models/ge-heavy-duty.md` | GE heavy-duty frames (6B, 6F, 7E, 9E, 7F, 9F, 7HA, 9HA, GT13E2, Frame 5) | 2026-11 |
| `models/ge-lm2500-tm2500.md` | GE LM2500 family, LM2500XPRESS and TM2500 | 2026-11 |
| `models/ge-lm6000.md` | GE LM6000 family (PA to PH, PF+, SPRINT, VELOX) | 2026-11 |
| `models/ge-lms100.md` | GE LMS100 (intercooled aeroderivative) | 2026-11 |
| `models/heavy-duty-non-ge.md` | Non-GE heavy-duty frames (Siemens / Omterra SGT5 and SGT6, Mitsubishi M501 / M701 / J-class, Ansaldo and ex-Alstom GT24 / GT26 / GT36 / GT13E2, others) | 2026-11 |
| `models/mitsubishi-aero-and-h25.md` | Mitsubishi Power aeroderivatives (FT8 MOBILEPAC / SWIFTPAC, FT4000 SWIFTPAC) and the H-25 (plus ex-Hitachi H-50 / H-80) | 2026-11 |
| `models/proenergy-pe6000.md` | ProEnergy PE6000 (rebuilt CF6-80C2 aeroderivative) | 2026-11 |
| `models/reciprocating-engines.md` | Reciprocating gas engines (Wärtsilä 34SG/50SG, Bergen B36:45, INNIO Jenbacher J620/J920/J624, Caterpillar G3516/G3520, mtu, others) | 2026-11 |
| `models/siemens-aero.md` | Siemens / Omterra aeroderivatives (SGT-A35 / RB211, SGT-A30, SGT-A65 / Trent 60, SGT-A45, SGT-A05 / Allison 501-K) | 2026-11 |
| `models/siemens-industrial.md` | Siemens / Omterra industrial gas turbines (SGT-400, SGT-600, SGT-700, SGT-750, SGT-800) | 2026-11 |
| `models/solar-turbines.md` | Solar Turbines (Caterpillar) Taurus, Mars and Titan gensets | 2026-11 |

## Concepts (`concepts/`)

How things work from first principles and what they mean for a deal. Each opens with "Key facts".

| File | Title | Figures as of |
|---|---|---|
| `concepts/condition-and-storage.md` | Physical condition, preservation and condition testing | 2026-11 |
| `concepts/cycles-and-steam-side.md` | Cycles and the steam side - simple, combined, cogeneration, other cycles, HRSG, steam turbine, condenser, cooling | 2026-11 |
| `concepts/data-center-power.md` | Data-center power - backup, bridge, prime, island duty and buyer fit | 2026-11 |
| `concepts/deal-mechanics-and-risk.md` | Deal mechanics and risk (title, origin, payment, scams, guarantees, tests, logistics, slots, rentals, contracts) | 2026-11 |
| `concepts/electrical-basics.md` | Electrical basics for generation equipment | 2026-11 |
| `concepts/emissions.md` | Emissions for traders - NOx, CO, combustors, catalysts and permits | 2026-09 |
| `concepts/frequency-conversion.md` | 50 vs 60 Hz and frequency conversion | 2026-11 |
| `concepts/fuels.md` | Fuels - gas quality, Wobbe, pressure, dual fuel, diesel and hydrogen claims | 2026-09 |
| `concepts/gas-turbine-principles.md` | Gas turbine principles - Brayton cycle, components, shafts, compressors, combustors, blades, diagnostics | 2026-11 |
| `concepts/generators-switchgear-gsu.md` | Generators, switchgear, generator breakers and GSUs | 2026-11 |
| `concepts/maintenance-and-life.md` | Maintenance cycle and remaining life (hours, starts, trips, EOH, inspections, LLPs, status labels) | 2026-11 |
| `concepts/market-2024-2026.md` | The gas turbine market 2024–2026 — demand shock, OEM backlogs, why data centers pay up, whether demand holds | 2026-11 |
| `concepts/packages-and-scope.md` | Packages and scope - what a "complete package" contains | 2026-11 |
| `concepts/plant-basics.md` | Plant basics - power, energy, capacity, plant types and buyer duty | 2026-11 |
| `concepts/ratings-and-performance.md` | Ratings and performance - heat rate, LHV/HHV, ISO vs site, derates, inlet cooling, gross/net, degradation, part load | 2026-11 |
| `concepts/records-and-inspections.md` | Maintenance records, borescopes, shop reports, bulletins and after-sale support | 2026-11 |
| `concepts/site-fit.md` | Site fit - ambient, altitude, water, noise, grid, start time and minimum load | 2026-09 |
| `concepts/technology-selection.md` | Technology selection and the market map (aeroderivative vs industrial vs heavy-duty vs reciprocating engine vs fuel cell) | 2026-11 |
| `concepts/value-and-pricing.md` | Value and pricing of used power-generation equipment | 2026-11 |

## Data tables (`data/`)

Lookup tables. Every row carries basis, date, source and trust label.

| File | Title | Figures as of |
|---|---|---|
| `data/electrical-equipment.md` | Electrical equipment figures (generators, switchgear, GCBs, GSUs) | 2026-11 |
| `data/emission-limits.md` | Emission limits, permit conditions and achievable levels | 2026-09 |
| `data/lead-times.md` | Lead times, delivery slots and schedule figures | 2026-11 |
| `data/maintenance-intervals.md` | Maintenance intervals, life limits and maintenance factors (all classes) | 2026-11 |
| `data/model-ratings.md` | Master model-ratings lookup (gas turbines and gas engines) | 2026-11 |
| `data/prices.md` | Price signals for gas turbines, engines, plants, overhauls and electrical gear | 2026-11 |
| `data/rules-of-thumb.md` | Rules of thumb and conversion factors | 2026-11 |

## Cases (`cases/`)

Real plants, projects, transactions and failures, with lessons for a trader.

| File | Title | Figures as of |
|---|---|---|
| `cases/data-center-projects.md` | Data-center power projects 2024-2026 | 2026-11 |
| `cases/engineering-failure-cases.md` | Engineering failure cases - what breaks in turbines, steam plants and their auxiliaries, and what a trader learns | 2026-11 |
| `cases/transactions-and-offers.md` | Transactions, fleet deals, slots and offers — PREPA TM2500, APR fleet, ReflowX, Fermi lease, SoftBank, the capstone LM6000 offer | 2026-11 |
| `cases/us-peaker-and-cc-plants.md` | US peaker and combined-cycle plants from public filings — Pico, Mariposa, Orange Grove, La Luz and others | 2026-11 |

## Checklists (`checklists/`)

Ordered, checkable lists for screening, questions, documents, inspection and red flags.

| File | Title | Figures as of |
|---|---|---|
| `checklists/documents-to-request.md` | Documents to request from a seller (used gas turbines and gensets) | 2026-11 |
| `checklists/offer-screening.md` | Offer-screening checklist (end to end) | 2026-11 |
| `checklists/red-flags-and-scams.md` | Red flags and scam patterns in power-equipment deals | 2026-11 |
| `checklists/seller-question-bank.md` | Seller question bank | 2026-11 |
| `checklists/site-inspection.md` | Site inspection checklist (used gas turbine or genset) | 2026-11 |

## Registers and learning

| File | What it holds |
|---|---|
| `glossary.md` | Every term and acronym, with the file that explains it |
| `sources.md` | Every original document cited, with publisher, date, type, trust label and link |
| `conflicts-and-gaps.md` | Where sources disagree and how it was resolved; what the knowledge does not cover |
| `curriculum.md` | The course (Parts A–E and the engineering reference) mapped to these files, with learning paths |
| `quiz.md` | Question bank with answers and the file that holds each answer |

## Entity index

Where each model, technology, plant or project is covered most (files ranked by mentions).

| Entity | Files |
|---|---|
| LM2500 | `models/ge-lm2500-tm2500.md`, `data/model-ratings.md`, `data/maintenance-intervals.md`, `concepts/records-and-inspections.md`, `concepts/packages-and-scope.md` |
| TM2500 | `models/ge-lm2500-tm2500.md`, `concepts/frequency-conversion.md`, `concepts/packages-and-scope.md`, `data/model-ratings.md`, `data/lead-times.md` |
| LM2500XPRESS | `models/ge-lm2500-tm2500.md`, `data/model-ratings.md`, `concepts/packages-and-scope.md`, `cases/data-center-projects.md`, `data/lead-times.md` |
| LM6000 | `models/ge-lm6000.md`, `data/model-ratings.md`, `concepts/records-and-inspections.md`, `data/maintenance-intervals.md`, `cases/engineering-failure-cases.md` |
| LMS100 | `models/ge-lms100.md`, `data/model-ratings.md`, `concepts/records-and-inspections.md`, `data/maintenance-intervals.md`, `cases/engineering-failure-cases.md` |
| PE6000 | `models/proenergy-pe6000.md`, `cases/data-center-projects.md`, `data/model-ratings.md`, `cases/transactions-and-offers.md`, `concepts/technology-selection.md` |
| 7HA | `models/ge-heavy-duty.md`, `data/model-ratings.md`, `concepts/frequency-conversion.md`, `concepts/technology-selection.md`, `data/maintenance-intervals.md` |
| 9HA | `models/ge-heavy-duty.md`, `data/model-ratings.md`, `concepts/frequency-conversion.md`, `concepts/gas-turbine-principles.md`, `concepts/technology-selection.md` |
| 7F | `models/ge-heavy-duty.md`, `data/model-ratings.md`, `concepts/records-and-inspections.md`, `cases/engineering-failure-cases.md`, `data/prices.md` |
| 6B | `models/ge-heavy-duty.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/maintenance-and-life.md`, `concepts/frequency-conversion.md` |
| 7E | `models/ge-heavy-duty.md`, `data/model-ratings.md`, `concepts/generators-switchgear-gsu.md`, `data/maintenance-intervals.md`, `concepts/emissions.md` |
| SGT-400 | `models/siemens-industrial.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/fuels.md`, `concepts/frequency-conversion.md` |
| SGT-600 | `models/siemens-industrial.md`, `data/model-ratings.md`, `checklists/seller-question-bank.md`, `concepts/fuels.md`, `concepts/technology-selection.md` |
| SGT-700 | `models/siemens-industrial.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `models/reciprocating-engines.md`, `cases/transactions-and-offers.md` |
| SGT-750 | `models/siemens-industrial.md`, `data/model-ratings.md`, `data/maintenance-intervals.md`, `concepts/gas-turbine-principles.md`, `concepts/data-center-power.md` |
| SGT-800 | `models/siemens-industrial.md`, `data/model-ratings.md`, `data/maintenance-intervals.md`, `concepts/gas-turbine-principles.md`, `concepts/technology-selection.md` |
| SGT-A35 | `models/siemens-aero.md`, `data/model-ratings.md`, `data/maintenance-intervals.md`, `cases/transactions-and-offers.md`, `concepts/technology-selection.md` |
| RB211 | `models/siemens-aero.md`, `data/maintenance-intervals.md`, `data/model-ratings.md`, `concepts/records-and-inspections.md`, `concepts/technology-selection.md` |
| SGT-A65 | `models/siemens-aero.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/frequency-conversion.md`, `models/ge-lms100.md` |
| SGT6 | `models/heavy-duty-non-ge.md`, `data/model-ratings.md`, `cases/us-peaker-and-cc-plants.md`, `concepts/technology-selection.md`, `concepts/market-2024-2026.md` |
| SGT5 | `models/heavy-duty-non-ge.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/frequency-conversion.md`, `data/rules-of-thumb.md` |
| Titan 130 | `models/solar-turbines.md`, `checklists/seller-question-bank.md`, `data/model-ratings.md`, `concepts/generators-switchgear-gsu.md`, `concepts/electrical-basics.md` |
| Titan 250 | `models/solar-turbines.md`, `data/model-ratings.md`, `cases/data-center-projects.md`, `concepts/technology-selection.md`, `concepts/market-2024-2026.md` |
| Titan 350 | `models/solar-turbines.md`, `cases/data-center-projects.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/value-and-pricing.md` |
| Taurus | `models/solar-turbines.md`, `data/model-ratings.md`, `cases/transactions-and-offers.md`, `concepts/technology-selection.md`, `concepts/value-and-pricing.md` |
| Mars 100 | `models/solar-turbines.md`, `concepts/technology-selection.md`, `data/model-ratings.md`, `concepts/ratings-and-performance.md` |
| FT8 | `models/mitsubishi-aero-and-h25.md`, `data/model-ratings.md`, `cases/data-center-projects.md`, `cases/engineering-failure-cases.md`, `data/maintenance-intervals.md` |
| FT4000 | `models/mitsubishi-aero-and-h25.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `data/emission-limits.md` |
| H-25 | `models/mitsubishi-aero-and-h25.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/frequency-conversion.md` |
| J-class | `models/heavy-duty-non-ge.md`, `concepts/technology-selection.md`, `data/model-ratings.md`, `models/mitsubishi-aero-and-h25.md`, `concepts/gas-turbine-principles.md` |
| GT26 | `models/heavy-duty-non-ge.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `models/ge-heavy-duty.md`, `concepts/maintenance-and-life.md` |
| 34SG | `models/reciprocating-engines.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/plant-basics.md`, `concepts/electrical-basics.md` |
| 50SG | `models/reciprocating-engines.md`, `data/model-ratings.md`, `cases/data-center-projects.md`, `concepts/data-center-power.md`, `concepts/technology-selection.md` |
| Bergen | `models/reciprocating-engines.md`, `data/model-ratings.md`, `cases/data-center-projects.md`, `cases/transactions-and-offers.md`, `concepts/technology-selection.md` |
| J620 | `models/reciprocating-engines.md`, `data/model-ratings.md`, `concepts/plant-basics.md`, `concepts/technology-selection.md`, `models/solar-turbines.md` |
| J920 | `models/reciprocating-engines.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/data-center-power.md`, `models/solar-turbines.md` |
| G3516 | `models/reciprocating-engines.md`, `cases/data-center-projects.md`, `concepts/data-center-power.md`, `concepts/technology-selection.md`, `data/model-ratings.md` |
| mtu | `models/reciprocating-engines.md`, `data/model-ratings.md`, `concepts/technology-selection.md`, `concepts/data-center-power.md` |
| SPRINT | `models/ge-lm6000.md`, `concepts/ratings-and-performance.md`, `concepts/site-fit.md`, `cases/transactions-and-offers.md`, `checklists/seller-question-bank.md` |
| DLE | `concepts/emissions.md`, `data/emission-limits.md`, `concepts/gas-turbine-principles.md`, `checklists/seller-question-bank.md`, `concepts/value-and-pricing.md` |
| SCR | `concepts/emissions.md`, `models/reciprocating-engines.md`, `concepts/value-and-pricing.md`, `concepts/condition-and-storage.md`, `data/maintenance-intervals.md` |
| HRSG | `concepts/cycles-and-steam-side.md`, `cases/engineering-failure-cases.md`, `concepts/condition-and-storage.md`, `cases/us-peaker-and-cc-plants.md`, `concepts/plant-basics.md` |
| GSU | `concepts/generators-switchgear-gsu.md`, `data/electrical-equipment.md`, `concepts/packages-and-scope.md`, `concepts/value-and-pricing.md`, `concepts/site-fit.md` |
| N+1 | `concepts/data-center-power.md`, `concepts/plant-basics.md`, `concepts/technology-selection.md`, `concepts/emissions.md`, `models/solar-turbines.md` |
| Mariposa | `data/emission-limits.md`, `models/ge-lm6000.md`, `cases/us-peaker-and-cc-plants.md`, `cases/engineering-failure-cases.md`, `concepts/emissions.md` |
| Pico | `models/ge-lm6000.md`, `cases/us-peaker-and-cc-plants.md`, `concepts/site-fit.md`, `concepts/cycles-and-steam-side.md`, `concepts/plant-basics.md` |
| Orange Grove | `models/ge-lm6000.md`, `data/emission-limits.md`, `cases/us-peaker-and-cc-plants.md`, `concepts/packages-and-scope.md`, `concepts/emissions.md` |
| La Luz | `models/ge-lm6000.md`, `data/emission-limits.md`, `cases/us-peaker-and-cc-plants.md`, `concepts/emissions.md`, `concepts/site-fit.md` |
| Colossus | `cases/data-center-projects.md`, `models/solar-turbines.md`, `concepts/data-center-power.md`, `data/model-ratings.md`, `data/emission-limits.md` |
| Stargate | `cases/data-center-projects.md`, `models/ge-lm2500-tm2500.md`, `models/solar-turbines.md`, `data/emission-limits.md`, `concepts/emissions.md` |
| PREPA | `models/ge-lm2500-tm2500.md`, `data/prices.md`, `cases/transactions-and-offers.md`, `concepts/value-and-pricing.md`, `data/model-ratings.md` |
| Omterra | `models/siemens-industrial.md`, `models/siemens-aero.md`, `concepts/technology-selection.md`, `models/heavy-duty-non-ge.md`, `concepts/market-2024-2026.md` |
