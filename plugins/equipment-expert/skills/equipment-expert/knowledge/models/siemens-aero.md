---
id: models/siemens-aero
title: Siemens / Omterra aeroderivatives (SGT-A35 / RB211, SGT-A30, SGT-A65 / Trent 60, SGT-A45, SGT-A05 / Allison 501-K)
type: model
covers: [SGT-A35, OGT-A35, RB211, GT61, GT62, GT30, SGT-A30, SGT-A65, Trent 60, SGT-A45, SGT-A05, Allison 501-K, 501-KH5, Rolls-Royce industrial aero]
as_of: 2026-11
related: [models/siemens-industrial, models/ge-lm6000, models/ge-lm2500-tm2500, models/mitsubishi-aero-and-h25, data/model-ratings, concepts/emissions, concepts/fuels, concepts/maintenance-and-life, concepts/records-and-inspections, cases/data-center-projects, data/lead-times]
---

# Siemens / Omterra aeroderivatives

Siemens' aero line came from Rolls-Royce: the SGT-A35 is the industrial RB211, the SGT-A65 the industrial Trent 60, the SGT-A45 a mobile Trent-derived unit, and the small SGT-A05 the old Allison 501-K. All figures are Siemens/Omterra **gross** ratings at ISO with no intake or exhaust losses unless stated. The SGT-A35 is the one that matters most in trading: 900+ units, many offshore, now redeployed as about 30 MW bridge power.

## At a glance

| Model / variant | MW (basis) | Hz / drive | Efficiency / heat rate | Combustor, NOx | Start | Role | Source | Label |
|---|---|---|---|---|---|---|---|---|
| SGT-A35 GT61 34 MW | 34.5 MW gross ISO | High-speed PT 4,850 rpm + gearbox | 39.4%; 9,137 kJ/kWh | WLE/diffusion; NOx 15–25 ppmvd range for the line | No hot lockout (restart any time) | Offshore, pipeline, bridge power | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 GT61 34 MW DLE | 33.7 MW gross ISO | 4,850 rpm + gearbox | 39.1%; 9,199 kJ/kWh | DLE, NOx and CO 25 vppm | as above | as above | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 GT61 direct drive 60 Hz | 34.5 MW gross ISO | Synchronous PT 3,600 rpm, direct, no gearbox | 38.0%; 9,476 kJ/kWh | non-DLE | as above | as above | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 GT61 direct drive 60 Hz DLE | 32.2 MW gross ISO | 3,600 rpm direct | 37.8%; 9,529 kJ/kWh | DLE 25 vppm | as above | as above | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 GT62 | 32.1 MW gross ISO | 4,800 rpm + gearbox | 38.0%; 9,473 kJ/kWh | non-DLE | as above | as above | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 GT62 DLE | 31.8 MW gross ISO | 4,800 rpm + gearbox | 37.8%; 9,535 kJ/kWh | DLE 25 vppm | as above | as above | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 GT30 38 MW (2019) | 37.4 MW (60 Hz) / 36.6 MW (50 Hz) gross ISO | 3,000/3,600 rpm | 39.7% (60 Hz) | — | — | as above | Siemens portfolio catalog, 2019, p.57, p.66 | [OEM-old] |
| SGT-A65 (Trent 60) | 59.6–70.8 MW gross ISO (about 60–71 MW) | 3,000/3,600 rpm direct | 41.3–43.8% | DLE or WLE; ISI inlet spray intercooling option | Cold start to full power <7 min | Peakers, fast reserve | Siemens portfolio catalog, 2019, p.53 | [OEM-old] |
| SGT-A45 mobile | 41.0 MW (50 Hz) / 44.0 MW (60 Hz) gross ISO | 3,000/3,600 rpm | 38.9 / 40.4% | Water injection for NOx | — (installed in <2 weeks) | Mobile power | Siemens portfolio catalog, 2019, p.55 | [OEM-old] |
| SGT-A05 (Allison 501-K) | 4.0–5.8 MW gross ISO | Geared, 14,200–14,600 rpm output | 29.7–33.2% | — | Full power within 60 s; black start | Small power, black start | Siemens portfolio catalog, 2019, p.59 | [OEM-old] |

## Identity and variants

### SGT-A35 = industrial RB211 = OGT-A35
- **Rename:** the 2026 product page says Siemens Energy and Siemens Gamesa are now Omterra and the product is renamed OGT-A35 — Omterra OGT-A35 page, ©2026 [OEM].
- **Name history (all the same family):** SGT-A30 RB and SGT-A35 RB in the c.2015 Siemens catalog (the SGT-A35 RB being the former RB211-GT30); GT30, GT61, GT62, "G62", now OGT-A35 — Siemens catalog c.2015–16, p.50; Omterra OGT-A35 page, ©2026 [OEM-old] / [OEM].
- **Gas generators:** two-spool RB211 gas generator in two current versions, GT61 and GT62. Earlier gas generators: RB211-22, -24A/B/C, -24G, -24GT and -GZero. The GZero retrofit re-blades the IP compressor. Power turbines RT56 to RT62. The 44 MW RB211-H63 (2010) used Trent components. Mechanical-drive packages -6556 to -6762 cover 26.0–33.2 MW — SecondWatt RB211 broker dossier, 11/2026 [broker].
- **Power turbines:** a high-speed PT at about 4,800–4,850 rpm driving the generator through a gearbox, or a newer synchronous PT at 3,600 rpm that drives a 60 Hz generator directly; the 2019 catalog lists the GT30 at 3,000/3,600 rpm (50/60 Hz) — Omterra OGT-A35 page, ©2026; Siemens portfolio catalog, 2019, p.57, p.66 [OEM] / [OEM-old]. SecondWatt describes direct-drive 2-pole or 4-pole generators at 50/60 Hz with no gearbox [broker].
- **Modules move between packages:** gas generators and power turbines are swapped, so a package's history and each module's history differ. Check every serial number (course synthesis).

### SGT-A30 RB / SGT-A35 RB (older ratings, engineering reference)
Figures from an engineering reference guide used in the course; not fact-checked; treat as textbook values [general-practice]:

| Model | Output DLE / non-DLE | Efficiency DLE / non-DLE | Pressure ratio | Speed |
|---|---|---|---|---|
| SGT-A35 RB | 33.1 / 33.7 MW | 38.9 / 39.1% | 22.3 / 22.8:1 | 3,429 rpm |
| SGT-A30 RB 27 MW | 27.9 / 29.1 MW | 37.3 / 37.7% | 20.6 / 21.3:1 | 4,800 rpm |
| SGT-A30 RB 30 MW | 30.6 / 30.9 MW | 38.5 / 38.6% | 21.7 / 22.0:1 | not shown |
| SGT-A30 RB 32 MW | 33.0 / 33.8 MW | 40.3 / 40.4% | 21.6 / 22.1:1 | 4,850 rpm |

Pattern: in every class the non-DLE version gives slightly more output and efficiency at a slightly higher pressure ratio.

### Other Siemens aeros
- **SGT-A65 = industrial Trent 60.** Three shafts. Siemens markets it as the "only 3 shaft integrated machine on market" [vendor-claim]; the GE LMS100 also has three rotating systems — Siemens portfolio catalog, 2019, p.53 [OEM-old].
- **SGT-A45 mobile:** the A65 core with the LP compressor removed, on three trailers — Siemens portfolio catalog, 2019, p.55 [OEM-old].
- **SGT-A05 = Allison 501-K.** 1,690 units and 127 M hours since 1963 — Siemens portfolio catalog, 2019, p.59 [OEM-old]. The Siemens 501-KH5 STIG version reaches 41.9% vs 30.6% without steam — UKERC/ETI review, 09/2016, p.16 [independent].
- **Lineage:** Rolls-Royce's aero power business went to Siemens — UKERC/ETI, 09/2016, p.27 [independent]. The RR WR21 (intercooled-recuperated naval engine, about 25 MW, 42%) keeps its 50%-load efficiency equal to full load and about 80% of it at 20% load — UKERC/ETI, 09/2016, p.18–19 [independent]; not offered as a Siemens product in the inputs.

## Design and package

### SGT-A35
- Two-spool aeroderivative gas generator "aerodynamically coupled" (gas flow only) to a free power turbine; two gas-generator variants and two or three power-turbine variants — Omterra OGT-A35 page, ©2026 [OEM].
- **No "hot lockout":** it can restart at any time after any shutdown, which Siemens attributes to the twin-spool design — Omterra OGT-A35 page, ©2026 [OEM].
- Aero bearings: anti-friction rolling-element bearings, like other flight-engine derivatives (engineering reference) [general-practice].
- **Package (2026):** power-generation direct-drive package about 165,700 kg, 18.9 × 3.4 × 4.5 m; mechanical-drive package 72,500 kg — Omterra OGT-A35 page, ©2026 [OEM]. About 166 t including the generator, which suits offshore and weight-limited sites — Green Gas Turbines blog, 08/2026 [trade-press].
- Optimised for hot climates, "delivering significantly more power at 30 °C than its predecessors" (no figure) — Omterra OGT-A35 page, ©2026 [OEM].

### SGT-A65, A45, A05
| Item | SGT-A65 | SGT-A45 | SGT-A05 | Source | Label |
|---|---|---|---|---|---|
| Pressure ratio | 36.6–39.9 | 27.7 / 27.9 | 10.3–14.1 | Siemens portfolio catalog, 2019, p.53, 55, 59 | [OEM-old] |
| Exhaust temperature | 431–447 °C | 477 / 483 °C (ISO, 50/60 Hz) | 494–560 °C | as above | [OEM-old] |
| Exhaust flow | 165–178 kg/s | 127 / 126 kg/s | 15.4–21.4 kg/s | as above | [OEM-old] |
| Drive | 3,000/3,600 rpm direct | 3,000/3,600 rpm | Geared, 14,200–14,600 rpm | as above | [OEM-old] |
| Package | — | Three trailers | — | as above | [OEM-old] |

## Performance details

### SGT-A35
| Variant | MW(e) | Gross eff. | Heat rate kJ/kWh | Speed rpm | PR | Exhaust flow kg/s | Exhaust °C |
|---|---|---|---|---|---|---|---|
| GT62 DLE | 31.8 | 37.8% | 9,535 | 4,800 | 22.0 | 97.7 | 487 |
| GT62 | 32.1 | 38.0% | 9,473 | 4,800 | 22.6 | 98.6 | 483 |
| GT61 34 MW DLE | 33.7 | 39.1% | 9,199 | 4,850 | 22.4 | 97.8 | 487 |
| GT61 34 MW | 34.5 | 39.4% | 9,137 | 4,850 | 23.0 | 99.2 | 486 |
| GT61 34 MW direct drive DLE 60 Hz | 32.2 | 37.8% | 9,529 | 3,600 | 22.3 | 98.1 | 494 |
| GT61 34 MW direct drive 60 Hz | 34.5 | 38.0% | 9,476 | 3,600 | 23.6 | 101.0 | 506 |
| "GT61" (column label as printed; probably the 38 MW GT30) | 38.1 | 40.5% | 8,881 | 4,850 | 24.5 | 105.4 | 484 |

Source: Omterra OGT-A35 page, ©2026, nominal gross, ISO, no intake/exhaust loss [OEM].

- **2019 catalog range:** 27.2–37.4 MW(e) power generation and 27.9–38.1 MW mechanical drive; GT30 38 MW at 60 Hz: 37.4 MW, 39.7%, PR 25.0, 109.1 kg/s, 487 °C — Siemens portfolio catalog, 2019, p.57, p.66 [OEM-old].
- **Mechanical drive (2026):** 33.1–39.5 MW at 39.4–42.0% (GT61 39 MW reaches 42.0%) — Omterra OGT-A35 page, ©2026 [OEM]. Shaft MW is not generator MW.
- **Combined cycle, 2-pressure non-reheat, gross:** GT62 DLE 39.8 MW at 51.4% (7,005 kJ/kWh); GT61 34 MW DLE 42.6 MW at 52.8% (6,820 kJ/kWh) — Omterra OGT-A35 page, ©2026; Siemens Energy CC technical data, ©2025, p.3 [OEM].
- The GT61 exhaust flow is about 98–99 kg/s at 486–487 °C (geared versions).
- Exhaust about 483–506 °C: cooler than an industrial turbine, so the CC gain is modest (51–53%) (course synthesis).

### SGT-A65
- CC (DLE with ISI) 2x1: 166.8 MW at 54.4% net — Siemens portfolio catalog, 2019, p.53 [OEM-old].
- Inlet spray on a Trent 60 has no effect below about 7 °C ambient — UKERC/ETI, 09/2016, p.14–15 [independent].
- c.2015 version: 53.1–66.0 MW, cold start "under 10 minutes" — Siemens catalog c.2015–16, p.49 [OEM-old].

### SGT-A45 hot-day loss
| Condition | 50 Hz | 60 Hz | Source | Label |
|---|---|---|---|---|
| ISO 15 °C | 41.0 MW, exhaust 477 °C | 44.0 MW, exhaust 483 °C | Siemens portfolio catalog, 2019, p.55 | [OEM-old] |
| 30 °C | 39.3 MW, exhaust 501 °C | 39.6 MW, exhaust 498 °C | as above | [OEM-old] |
| Loss (calc.) | about −4% | about −10% | derived | [course-synthesis] |

Dual-rated units still have different ratings at 50 and 60 Hz because the power turbine runs at a different speed (course research note H3 §1.3) [course-synthesis].

## Emissions and fuel

| Item | Figure | Source | Label |
|---|---|---|---|
| SGT-A35 DLE | NOx and CO 25 vppm (DLE); NOx 15–25 ppmvd across the line; DLE option on all variants | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 fuels | Dual fuel, automatic changeover at any load; tested on high-inert offshore gases; methanol test run | Omterra OGT-A35 page, ©2026 | [OEM] |
| SGT-A35 hydrogen | Up to 100% H2 with WLE (wet low emission, water-injected) burners; only 15% with DLE | Omterra OGT-A35 page, ©2026 | [OEM] |
| Water for 100% H2 | Siemens aeros on 100% H2 with WLE need about 20 t/h of demineralised water for about 25 ppm NOx | NETL H2/NG turbine literature review, 08/2022, p.17 | [gov] |
| Water-injection penalty | Trent WLE vs DLE costs 1.0–1.8 efficiency points in simple cycle | UKERC/ETI, 09/2016, p.21 | [independent] |
| Wet systems on liquid | Typically 25 ppm on gas and 42 ppm on liquid (wet systems incl. SGT-A35 WLE, SGT-A65 WLE) | GE LM6000 Engine Session deck, 2010, p.9; Siemens gas turbine portfolio catalog, 2019, p.55 | [OEM-old] |
| DLE minimum compliant load (25 ppm NOx, 50 ppm CO) | RB211-G62 DLE: 12.3 MW of 27.9 MW; Trent 60 DLE: 25.8 MW of 52.5 MW (about 44–49% of rating) | Rolls-Royce note in BC Ministry of Environment / SNC-Lavalin turbine emissions report, 2013, p.64 | [gov] |
| First offshore DLE | Malampaya RB211 claimed the world's first offshore DLE (2001); another source dates offshore DLE in Norway to 1998 | Wikipedia "Dry low emission", 11/2026 | [unverified] |
| Siemens aero H2 range | Aero WLE 15–100% H2 (2019–2022 snapshot) | NETL H2/NG review, 08/2022, p.14–21 | [gov] |

- GE claims to be "the only" aero provider with dual-fuel DLE meeting 15 ppm on gas [vendor-claim]; the SGT-A35 DLE is rated 25 ppm, so the claim is narrow, not false (course synthesis).
- A DLE SGT-A35 holds 25 ppm only down to roughly half load; in an N+1 data-center plant each unit may sit near that floor (see [concepts/emissions](../concepts/emissions.md)).

## Maintenance and life

| Item | Figure | Basis | Source | Label |
|---|---|---|---|---|
| Gas-generator exchange | On site within 24 hours | Siemens statement | Omterra OGT-A35 page, ©2026 | [OEM] |
| Gas-generator change | "In as little as 8 hours" | Rolls-Royce documents cited by a broker | SecondWatt RB211 dossier, 11/2026 | [broker] |
| Time between overhauls | More than 3 years of base-load running | Rolls-Royce documents cited by a broker | SecondWatt, 11/2026 | [broker] |
| Long-life example | One unit passed 187,000 h by 2010 | — | SecondWatt, 11/2026 | [broker] |
| Overhaul shop | RWG has serviced 1,300+ engines, runs about 80 overhauls a year, turnaround under 60 days | — | SecondWatt, 11/2026 | [broker] |

- Maintenance is by module or gas-generator exchange, aero-style: the removed gas generator goes to a depot while a spare runs (see [concepts/maintenance-and-life](../concepts/maintenance-and-life.md)).
- **Known issues on used SGT-A35s** (SecondWatt RB211 dossier, 11/2026 [broker]):
  - IP compressor blade distress on high-hour -C/-G units: ask for an IP-compressor borescope.
  - HPT coating loss.
  - Offshore salt corrosion.
  - WLE water-train fouling on water-injected units.
  - Legacy control obsolescence (end of support), which may force a controls upgrade before anyone will finance or insure the unit.
- No published intervals for SGT-A65, A45 or A05 in the inputs (gap).

## Fleet, market and value

| Item | Figure | Source | Label |
|---|---|---|---|
| SGT-A35 units | 750 (c.2015) → 800 (2019) → more than 900 (2026) | Siemens catalogs c.2015, 2019; Omterra OGT-A35 page, ©2026 | [OEM-old] / [OEM] |
| SGT-A35 hours | 36 M → 38 M → more than 50 M operating hours; more than 15 M offshore | same | [OEM] |
| SGT-A05 | 1,690 units, 127 M hours since 1963 | Siemens portfolio catalog, 2019, p.59 | [OEM-old] |
| Lead time, new LM6000 and SGT-A35 | "Anywhere from three to five years" | IEEE Spectrum, "Data Centers Look to Old Airplane Engines for Power", 20 Oct 2025 | [trade-press] |
| Aero class lead time | About 40 months | Enverus via Pipeline & Gas Journal, 09/2026 | [analyst] |

- **Redeployment as bridge power:** redeployed offshore SGT-A35s are being offered as roughly 30 MW bridge power for data centers — SecondWatt RB211 dossier, 11/2026 [broker] (single broker source).
- **Prices:** SecondWatt publishes RB211 price bands but labels them "low confidence" planning estimates; the course notes did not use them. No other SGT-A35 price in the inputs. General aero signals (2026: used aeros $1–1.5M/MW per an interviewer's remark, [unverified]; used units generally $1.5–1.7M/MW, broker) are in [data/prices](../data/prices.md).
- The SGT-A35 is a used-market workhorse because the fleet is large and modules are interchangeable; the risk sits in module pedigree and control obsolescence (course synthesis).

## Buyers and real projects

| Project / use | Equipment | Source | Label |
|---|---|---|---|
| Petrobras Lula/Guará FPSOs | 32 units of GT62 | Siemens portfolio catalog, 2019, p.56; Omterra OGT-A35 page, ©2026 | [OEM-old] / [OEM] |
| Petrobras P-78; Mero-3 | SGT-A35 | Omterra OGT-A35 page, ©2026 | [OEM] |
| West-East pipeline, China | 30+ units (compression) | Siemens portfolio catalog, 2019, p.56 | [OEM-old] |
| LNG plants and refineries | SGT-A35 | Siemens portfolio catalog, 2019, p.56 | [OEM-old] |
| Data-center bridge power | Redeployed offshore SGT-A35s, about 30 MW each | SecondWatt, 11/2026 | [broker] |

Typical buyers: offshore operators, pipelines, LNG, and now data-center bridge-power developers who need 30 MW blocks before 2030 (course synthesis). The SGT-A45 targets mobile and emergency power; the SGT-A65 peakers and fast reserve.

## Trader's checklist

1. **Module pedigree:** gas-generator and power-turbine serial tags and history, separately from the package. Modules move between packages.
2. **Which gas generator and power turbine:** GT61 or GT62 (or older -24G/-GT/-GZero); high-speed geared PT (4,800–4,850 rpm) or 3,600 rpm direct-drive PT. The latter serves 60 Hz only without a gearbox.
3. **Combustor:** DLE (25 ppm, max 15% H2) or WLE (needs demineralised water; 42 ppm on liquid typical).
4. **IP-compressor borescope** and HPT coating condition.
5. **Offshore history:** salt corrosion; ask for wash records and inlet filtration.
6. **Controls:** model and support status; budget a controls upgrade if obsolete.
7. **Rating basis:** Siemens gross, no inlet/exhaust losses; offshore and site ratings lower. Shaft (mechanical-drive) MW is higher than generator MW.
8. **Weight:** about 165.7 t power-generation package; 72.5 t mechanical-drive package (no generator).
9. **SGT-A45:** quote hot-day output (39.6 MW at 30 °C, 60 Hz), not 44 MW ISO.

Red flags: "OGT-A35" presented as a new model; no module serials; offshore unit with no corrosion inspection; 30 MW bridge-power claim without a site rating.

## Conflicts and gaps

**Conflicts**
- **SGT-A35 headline vs table:** the 2026 page headline says "37.4 MW(e)", but its table shows 38.1 MW(e) labelled "GT61 34 MW" at 4,850 rpm. In the 2019 catalog the 38 MW unit is the GT30 at 37.4 MW (60 Hz) or 36.6 MW (50 Hz). The 2026 column label looks wrong; treat 38.1 MW as a GT30-class rating.
- **Gas-generator change:** within 24 h (Siemens) vs as little as 8 h (Rolls-Royce via SecondWatt). Use 24 h for planning; 8 h is a best case from a broker source.
- **Fleet:** 750 → 800 → 900+ units; 36 M → 38 M → 50 M hours. Growth over time.
- **SGT-A65:** 53.1–66.0 MW, "under 10 minutes" (c.2015) vs 59.6–70.8 MW, "<7 minutes" (2019). Product uprate.
- **SGT-A35 RB older ratings** in the engineering reference (33.1/33.7 MW, 3,429 rpm) do not match current Omterra tables; they are older, unverified textbook values.
- **DLE minimum load:** about 44–49% of rating (Rolls-Royce note, 2013) vs "generally above 60%" for DLE in an offshore industry note (2015). Model-specific.
- **"Only 3-shaft machine"** (Siemens on SGT-A65) vs LMS100 three rotating systems.
- **Highest simple-cycle efficiency claims:** GE calls the LMS100 "the highest simple cycle efficiency gas turbine in the world" (2019, 2025 factsheets; "one of the highest" on the 2026 web page), but the SGT-A65 reaches 43.8% gross (2019) and the GE 9HA.02 43.9% net (2017) — same range; present each as the OEM's claim [vendor-claim].

**Gaps**
- No start time stated for the SGT-A35 (only "no hot lockout").
- No published SGT-A35 hot-section or overhaul interval from Siemens; only broker-quoted Rolls-Royce figures.
- No current ratings for older RB211 gas generators beyond the reference table.
- No SGT-A65/A45/A05 maintenance data, prices or US projects.
- SecondWatt price bands not used (low confidence).

## Sources
- Omterra (formerly Siemens Energy), "OGT-A35 Aeroderivative Gas Turbine" product page, ©2026 — [OEM]
- Siemens Power and Gas, "Siemens gas turbine portfolio", ©2017–2019 (PGDG-B10006-06-7600), p.53–59, p.66 — [OEM-old]
- Siemens, gas turbine catalog older edition (PGDG-B10006-04), c.2015–16, p.49–50 — [OEM-old]
- Siemens Energy, "Gas turbines at combined-cycle power plants – technical data", ©2025, p.3 — [OEM]
- SecondWatt, "Rolls-Royce RB211 Gas Turbine – Specs, Pricing & Inspection" dossier, as of 3 Nov 2026 — [broker]
- Green Gas Turbines, "Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison", 12/2025, updated 08/2026 — [trade-press]
- IEEE Spectrum, "Data Centers Look to Old Airplane Engines for Power", 20 Oct 2025 — [trade-press]
- Enverus via Pipeline & Gas Journal, 09/2026 — [analyst]
- J. Davison, UKERC/ETI review of gas turbines and hydrogen, 09/2016 — [independent]
- US DOE/NETL, "A Literature Review of Hydrogen and Natural Gas Turbines", 08/2022 — [gov]
- SNC-Lavalin for BC Ministry of Environment, "Regulatory Overview of Natural Gas Fuelled Turbine Emissions", 2013, p.64 — [gov]
- Wikipedia, "Dry low emission", edited 11/2026 — [unverified]
- Engineering reference guide on gas turbines and AC power (course R1), 11/2026, not fact-checked — [general-practice]
