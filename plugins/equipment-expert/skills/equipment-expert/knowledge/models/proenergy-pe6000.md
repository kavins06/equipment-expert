---
id: models/proenergy-pe6000
title: ProEnergy PE6000 (rebuilt CF6-80C2 aeroderivative)
type: model
covers: [PE6000, ProEnergy, PROENERGY, CF6-80C2, converted jet engine, LM6000 look-alike, data-center bridge power, Crusoe, LM6000 depot services]
as_of: 2026-11
related: [models/ge-lm6000, models/ge-lm2500-tm2500, concepts/data-center-power, concepts/ratings-and-performance, concepts/maintenance-and-life, cases/data-center-projects, data/lead-times]
---

# ProEnergy PE6000

A US packager's answer to the LM6000 queue: ProEnergy takes retired CF6-80C2 airliner cores (the same core family as the GE LM6000), overhauls them, adds new low-pressure parts and packages them as about 48 MW gensets, sold in two-turbine blocks with generators, cooling and SCR. It sells mainly to data centers as bridge power. ProEnergy is also an independent LM6000 depot and lease-engine provider. Not a GE product: OEM support, parts pedigree and continuous-duty suitability are the diligence questions.

## At a glance

| Item | Value (basis) | Hz / drive | Efficiency | NOx control | Start | Role | Source | Label |
|---|---|---|---|---|---|---|---|---|
| PE6000 nominal | about 48 MW per unit | 60 Hz | — (no figure in inputs) | SCR included in blocks | — | Data-center bridge power | IEEE Spectrum, 20 Oct 2025; TechRepublic, 17 Dec 2025 | [trade-press] |
| PE6000 rated output | 48,972 kW net per unit, after auxiliary loads and GSU losses, measured at the high-voltage bushings; delivery voltage up to 500 kV | — | — | — | — | — | PROENERGY "Turnkey Projects" brochure, 01/2026 | [vendor-claim] |
| Packaging | Two-turbine blocks with generators, cooling and SCR | — | — | SCR | — | — | IEEE Spectrum, 20 Oct 2025 | [trade-press] |

Basis warning: 48,972 kW is net at the GSU high side. A GE LM6000 catalog figure is net of inlet/exhaust losses but before GSU losses; a Baker Hughes figure has no losses at all. Differences between these bases are several percent (course synthesis). Compare on one basis before ranking a PE6000 against an LM6000 PF (45.3 MW net, 60 Hz) or PF+ (56.9 MW net): see [models/ge-lm6000](ge-lm6000.md#at-a-glance).

## Identity and variants

- Core: retired CF6-80C2 airline engines, overhauled, with new LP parts (IEEE Spectrum, 20 Oct 2025 [trade-press]). The LM6000 is also CF6-80C2 derived (GE Aerospace LM6000 marine datasheet, 2025 [OEM]), so the PE6000 is an LM6000 look-alike, not a GE-built LM6000.
- Production: 75 PE6000 packages fabricated since 2020 (IEEE Spectrum, 20 Oct 2025; TechRepublic, 17 Dec 2025 [trade-press]).
- Feedstock claim: ProEnergy expects about 1,000 CF6-80C2 engines to retire over the next decade (same sources [vendor-claim]).
- Variants: no public variant table in the inputs (gap). Ask for the exact core serials, LP hardware standard, combustor type and generator model.

## Design and package

- Turnkey scope per ProEnergy: aero engine, generator package, GSUs, switchgear and balance of plant bundled (PROENERGY Turnkey Projects brochure, 01/2026 [vendor-claim]).
- Supply chain: ProEnergy says it keeps a "continual 2 GW slot reservation for generators, generator step-up transformers, and switchgear" (same brochure [vendor-claim]). This is why its delivery claims can beat OEM queues; verify the slot covers the specific order.
- Drive and frequency: listed as 60 Hz (course cheat sheet from ProEnergy figures [course-synthesis]). The underlying LM6000-type two-spool engine drives a 60 Hz generator directly from the LP shaft at 3,600 rpm [general-practice from the LM6000 design]; whether the PE6000 uses the same arrangement is not stated in the inputs (gap).
- Generator inspection practice presented at ProEnergy's PEC2024 conference (BRUSH ladder for aero/CT generators): annual or 8,000-hour minor checks; Level 1 at 25,000 h (partial disassembly); Level 2 at 50,000 h (bearings, end windings); Level 3 at 100,000 h (rotor out, extensive stator testing); design life about 30 years (CCJ No.81, 2025, p.101–102 [trade-press]). PEC2024 also covered the PE6000, SCR and filtration (CCJ No.81, p.96–102); its market and policy commentary is opinion.

## Performance details

- No ISO/site performance curve, heat rate, start time or ramp rate for the PE6000 appears in the inputs (gap). Ask the seller for ProEnergy's performance guarantee sheet at the buyer's site, with basis (gross/net, before or after GSU).
- For reference, ProEnergy advertises its TM2500 offering as starting in "less than 10 minutes" and deployable for urgent needs in "30 days or less" (ProEnergy, index only [vendor-claim]); do not transfer these to the PE6000 without a document.

## Emissions and fuel

- SCR is part of the standard block (IEEE Spectrum, 20 Oct 2025 [trade-press]). Combustor type (water-injected SAC vs DLE) is not stated in the inputs: ask. The LM6000 family reference: SAC + water 25 ppm, DLE 15–25 ppm before SCR ([models/ge-lm6000](ge-lm6000.md#emissions-and-fuel)).

## Maintenance and life

- Engine life depends on the pedigree of the rebuilt core: ask for back-to-birth records and cycles since new for each life-limited part (CF6-80C2 parts in aviation are tracked by TSN and CSN; GE Aerospace TRUEngine marks LLPs whose records GE has verified) (course research note H4 §2.3 [course-synthesis]).
- Wood Mackenzie's Aurora Tenorio warned that converted jet engines raise questions about suitability for continuous duty, and overhauled turbines can have "uncertain maintenance histories, limited remaining life and weak long-term servicing" (Reuters via Magica News, 9 Nov 2026 [analyst]).

### ProEnergy as LM6000 depot and lease provider
| Item | Value | Source | Label |
|---|---|---|---|
| Major overhaul turnaround | 120 days guaranteed after induction (returns your own engine) | ProEnergy Depot Services cut sheet, 02/2026 | [vendor-claim] |
| Lease engines | LM6000 PC, PD and PF | Same | [vendor-claim] |
| Experience | 150+ overhauls and hot sections; overhauled LM6000 PC/PD engines string-tested on a load bank | Same | [vendor-claim] |
| Process | 5-stage gates: induction/disassembly; cleaning plus fluorescent penetrant and dimensional inspection; component repair/recoat; assembly and balancing | Same | [vendor-claim] |
| Repair case (2022) | LM6000PC HPT and LPT repaired in 18 days vs 75–90 days typical for a full hot-section overhaul; about 80% savings from repair vs replace; $600k–$1.2M avoided lease-engine cost | ProEnergy, "Northern US 2022 LM6000 HPT and LPT Repairs Save 1.2M" (search summary; PDF not downloaded) | [vendor-claim] |

- ProEnergy's 120-day own-engine overhaul and GE's "less than 50 days" engine-exchange major measure different things; do not compare directly (course research note H4 §2.1 [course-synthesis]).

## Fleet, market and value

| Signal | Value | Date | Source | Label |
|---|---|---|---|---|
| Packages built | 75 since 2020 | 10/2025 | IEEE Spectrum | [trade-press] |
| Data-center sales | 21 units sold to two data-center projects, more than 1 GW in total | 10–12/2025 | IEEE Spectrum; TechRepublic | [trade-press] |
| Delivery | "Can be delivered in 2027" | 10/2025 | IEEE Spectrum | [vendor-claim] |
| Comparison: new LM6000 | "anywhere from three to five years" | 10/2025 | IEEE Spectrum | [trade-press] |
| Crusoe order | 13 PE6000 sets, 650 MW, announced 16 Apr 2026 | 04/2026 | Reuters via Magica News, 9 Nov 2026 | [trade-press] |

- Value logic: the PE6000 sells availability (2027 delivery vs 3–5 years for a new LM6000). Price per MW is not public in the inputs. General aero price signals: [data/prices](../data/prices.md).
- Resale: ProEnergy says some data centers run PE6000s through construction and the first years of operation; when grid power arrives the units become backup, supplement the grid, or "are sold to the local utility". Search summaries cite a planned bridge life of about five to seven years (IEEE Spectrum, 20 Oct 2025 [vendor-claim]). These fleets are future used supply.

## Buyers and real projects

| Buyer / project | Equipment | Facts | Source | Label |
|---|---|---|---|---|
| Two data-center projects (unnamed) | 21 × PE6000 | >1 GW total | IEEE Spectrum, 20 Oct 2025; TechRepublic, 17 Dec 2025 | [trade-press] |
| Crusoe (Stargate developer) | 13 PE6000 sets, 650 MW | Announced 16 Apr 2026; Crusoe also ordered 29 LM2500XPRESS for Abilene | Reuters via Magica, 9 Nov 2026; SemiAnalysis, 09/2026 | [trade-press] / [analyst] |

The same few models recur in data-center orders: Solar SMT-130/PGM130/Titan 250/350, GE LM2500XPRESS/TM2500, Mitsubishi FT8, ProEnergy PE6000, Cat G3516/G3520, Jenbacher J624/J920, Wärtsilä 50SG, Bergen B36:45 (SemiAnalysis, 10 Sep 2026, via course research note H5 §8 [analyst]). Bridge buyers want speed and mobility (TM2500, trailer-mounted Solar units, PE6000) (course synthesis). Projects: [cases/data-center-projects](../cases/data-center-projects.md).

## Trader's checklist

1. Is it a PE6000 (rebuilt CF6-80C2) or a GE LM6000? Read the data plate; do not let "LM6000-class" blur the two.
2. Core pedigree: original airline serials, back-to-birth LLP records, cycles since new and remaining per disk/shaft, overhaul shop and date.
3. Rating basis: 48,972 kW net at HV bushings vs GE net at terminals vs Baker Hughes no-loss. Get a site-specific guarantee.
4. Support: who services it for 20 years? ProEnergy depot and lease pool vs GE ASPs. Parts availability for the new LP parts.
5. Combustor and NOx before SCR; water needs if water-injected.
6. Block scope: two turbines + generators + cooling + SCR; GSU and switchgear in or out; voltage.
7. Delivery date and what backs it (ProEnergy's 2 GW generator/GSU/switchgear reservation).
8. Bridge-to-resale plan: contract term, buy-back or sale to utility, title.
9. Continuous duty: check suitability if the buyer wants prime power (Wood Mackenzie caution).

## Conflicts and gaps

- **Crusoe order arithmetic:** 13 "sets" for 650 MW implies 50 MW per set; at about 48 MW per unit that fits single units (13 × 48 = 624 MW), not two-turbine blocks (which would be about 1.25 GW). The source does not define "set". Ask.
- **"About 48 MW" vs 48,972 kW net:** consistent if the 48 MW is the rounded net HV-bushing figure; no gross rating published in the inputs.
- **Delivery claims:** "can be delivered in 2027" is ProEnergy's own statement (marketing).
- **Gaps:** heat rate/efficiency, start time, ramp, combustor type, NOx before SCR, generator model, footprint and weight, price, service intervals specific to the PE6000, frequency arrangement (direct vs geared), any 50 Hz offer.

## Sources

- IEEE Spectrum, "Data Centers Look to Old Airplane Engines for Power", 20 Oct 2025.
- TechRepublic, "Power Is the New Gold Rush for AI Data Centers", 17 Dec 2025.
- PROENERGY, "Turnkey Projects" brochure, 01/2026.
- ProEnergy, Depot Services cut sheet, 02/2026; "Northern US 2022 LM6000 HPT and LPT Repairs Save 1.2M" case study, 2022.
- Reuters via Magica News, "AI developers seek used turbines amid six-year waits", 9 Nov 2026.
- Combined Cycle Journal No.81 (2025), ProEnergy PEC2024 coverage, p.96–102.
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026.
- GE Aerospace, LM6000 Marine Gas Turbine datasheet, 2025 (lineage reference).
