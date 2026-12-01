---
id: data/maintenance-intervals
title: Maintenance intervals, life limits and maintenance factors (all classes)
type: data
covers: [GE heavy-duty CI HGP major intervals, GER-3620P Figure 36, maintenance factors, trip factors, rotor life, LM6000 intervals, LM2500 intervals, LMS100 intervals, FT8 intervals, SGT-800 EOH, Siemens HL EBH, SGTx-2000E, SGT-750 TBO, SGT-A35 RB211 overhaul, LM6000 life-limited parts, borescope intervals, aero repair turnaround, generator inspection intervals, BRUSH, GEK 103566, reciprocating engine intervals, SCR catalyst life, preservation check intervals]
as_of: 2026-11
related: [concepts/maintenance-and-life, concepts/records-and-inspections, concepts/condition-and-storage, data/prices, models/ge-heavy-duty, models/ge-lm6000, models/ge-lms100, models/ge-lm2500-tm2500, models/siemens-industrial, models/siemens-aero, models/heavy-duty-non-ge, models/mitsubishi-aero-and-h25, models/reciprocating-engines]
---

# Maintenance intervals, life limits and maintenance factors

## How to use

- Intervals are **baselines**: natural gas, base load, no water or steam injection, current hardware — unless the row says otherwise. Real intervals shrink with liquid fuel, peak firing, trips and fast starts (factors table) and differ by hardware revision.
- GE frames: **whichever comes first** of factored hours and factored starts. Siemens/ex-Alstom: **EOH/EBH**, one counter, OEM-specific conversion. Aeros: hours for hot section/overhaul, **cycles** for life-limited parts.
- Vendor and secondhand figures are labelled; treat them as "typical, not guaranteed". For unknown or older hardware use the shorter figure.
- Explanations: [concepts/maintenance-and-life](../concepts/maintenance-and-life.md). Overhaul costs: [data/prices](prices.md).

## GE heavy-duty baseline intervals

Basis: factored hours / factored starts, natural gas, base load, no water or steam injection, current-production hardware. Older hardware may be shorter (footnote 13); upgrades (Extendor, PIP, DLN 2.6+, AGP) may be longer. Source for all rows: GE GER-3620P, Rev P, 03/2021, Figure 36, p.29 [OEM].

| Model | Combustion inspection (DLN) | Hot gas path | Major |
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

Other frame interval references:

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| 6B.03 / 7E.03 "typical" example | HGP 24,000 h or 1,200 starts; major 48,000 h or 2,400 starts | Fig. 7 example (no PIP qualifier) | 03/2021 | GER-3620P p.6 | [OEM] |
| Generic industry baseline | Combustor 8,000 EOH; HGP 24,000 EOH; major ~48,000–50,000 EOH | Each OEM counts EOH differently | undated | TWI FAQ | [independent] |
| Original 1989 GER-3620 | CI 8,000 h; HGP 24,000 h (CCJ text garbles labels as "major inspections at 8000 hr, major overhauls at 24k hr, and combustion inspections at 12k hr") | 1980s–90s frames | 2025 | CCJ factored-hours column | [trade-press] |
| Frame 5 MS5001PA (DLN-1) | CI every 8,000 h; hot-section hardware upgraded for 32k-hour service | One cogen plant | 2Q/2017 | CCJ No. 53 p.96 | [trade-press] |
| GE 7HA.03 | Factored hours/starts per GER-3620P; maintained in place | — | 12/2025, upd. 08/2026 | Green Gas Turbines, "Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison" | [independent] |

## Maintenance factors (GE frames)

| Factor | Value | Applies to | Date | Source | Label |
|---|---|---|---|---|---|
| MF definition | Factored ÷ actual; MF 2 halves interval; MF 1 = gas, base load, no injection | Hours and starts | 03/2021 | GER-3620P p.5 | [OEM] |
| Fuel severity | Natural gas 1.0; distillate 1.5; crude 2–3; residual 3–4 | Hours | 03/2021 | GER-3620P Figs. 10, 41 | [OEM] |
| Peak firing | Ap = e^(0.018 × ΔTfire °F); +100 °F ≈ ×6 | B/E class hours | 03/2021 | GER-3620P worked example | [OEM] |
| Water/steam injection | Additional factor, depends on nozzle material | Hours | 03/2021 | GER-3620P | [OEM] |
| HGP factored starts | 0.5 × part-load + base-load + 1.3 × peak-load + fast-start factor × fast + Σ(trip factor − 1) × trips (+ load steps ≥ 20%) | Starts | 03/2021 | GER-3620P Fig. 42 | [OEM] |
| Trip severity | 8:1 from 80–100% load; 10:1 from peak; 2:1 from FSNL | Starts (hot section) | 03/2021 | GER-3620P Fig. 19, p.14 | [OEM] |
| CI starts factor As | 4.0 B/E class; 2.0 F class | Certain start types | 03/2021 | GER-3620P Fig. 40 area | [OEM] |
| DLN-1 extended lean-lean | Combustion MF 10 | CI | 03/2021 | GER-3620P p.18 | [OEM] |
| Worked example | 145 starts + 5 peaking-fast + 20 base-load trips/yr → starts MF 1.8 | HGP | 03/2021 | GER-3620P | [OEM] |
| OpFlex peak fire | Adds HGP MF penalty (AutoTune cold-day output does not) | HGP | 2Q/2017 | CCJ No. 53 p.20 | [trade-press] |
| Part-load running (owner view) | ~9% interval gain, 19 months data, 6B DLN-1; GE: "not applicable" | CI/HGP | 2025 | CCJ factored-hours column | [trade-press] |
| LM aeros on diesel | Intervals halved | LM engines | 2025 | GE Vernova via CCJ WTUI recap | [trade-press] |
| LMS100 on liquid fuel | Two extra hot sections over six years, at 12,500-h intervals | LMS100 | 2005 page (garbled) | GE page in 2010 LM6000 deck p.134 | [OEM-old] |

## Rotor life (frames)

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| GE B, E, F class baseline rotor inspection | 5,000 fired starts | 03/2021 | GER-3620P Figs. 44–46, p.35–36 | [OEM] |
| GE rotor hours table | 144,000 and 200,000 factored hours for F class and B/E class (assignment garbled in extraction; verify) | 03/2021 | GER-3620P Fig. 44 | [OEM] |
| B/E rotor life used in CCJ example | 200,000 h | 2025 | CCJ factored-hours column | [trade-press] |
| Ex-Alstom GT13 E1/E2 rotors | 144,000 OH minimum | 03/2021 | GER-3620P | [OEM] |
| Ex-Alstom GT24 / GT26 rotors | 150,000 OH | 03/2021 | GER-3620P | [OEM] |
| HA and FA.05 rotors | See unit-specific documents | 03/2021 | GER-3620P | [OEM] |
| OEM contact | 1–2 years before rotor end of life | 03/2021 | GER-3620P | [OEM] |
| Siemens SGTx-2000E RCIE | 100,000 EOH (working toward 200k EOH on base-load units); data from more than 100 SGTx-2000E and 48 SGTx-4000F overhauls since 2009 | 2Q/2017 | CCJ No. 53 p.60 | [trade-press] |

## Siemens / Omterra and other industrial and heavy-duty

| Model | Interval | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| SGT-800 (OGT-800) | Up to 60,000 EOH between major overhauls; optional 48-hour core engine exchange; time- or cycle-based maintenance | Vendor marketing | 2017; accessed 11/2026 | Siemens SGT-800 brochure; Omterra OGT-800 page | [OEM] |
| SGT-800 cross-fleet (GE Vernova) | Extend intervals by up to 40,000 h / 900 starts | Third-party service claim | — | GE Vernova page via search snippet | [vendor-claim] |
| Siemens HL (e.g. SGT5-9000HL) | 33,000 EBH / 1,250 ES service interval; blades replaceable without rotor lift | Equivalent base-load hours / equivalent starts | 02/2019 | Siemens gas turbine portfolio catalog p.11–12 | [OEM-old] |
| Siemens SGTx-2000E | Inspection intervals to about 41k EOH and 1,500 starts with Si3D component repairs | — | 2Q/2017 | CCJ No. 53 p.61 | [trade-press] |
| SGT-750 | TBO 34/68 kOH; 45/90 kOH (as printed) | Operating hours | 02/2019 | Siemens portfolio catalog p.39 | [OEM-old] |
| SGT-A35 / RB211 | > 3 years base-load running between overhauls; gas-generator change in as little as 8 hours; one unit passed 187,000 h by 2010; RWG has serviced 1,300+ engines, about 80 overhauls a year, turnaround under 60 days | Rolls-Royce documents via broker dossier | 11/2026 | SecondWatt RB211 dossier | [broker] |
| SGT-A35 | Gas generator exchanged on site within 24 hours | OEM page | 2026 | Omterra OGT-A35 page | [OEM] |

## Aeroderivatives (GE LM family, LMS100, FT8)

| Model | Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|---|
| LM6000 | Hot section exchange / major overhaul | 25,000–30,000 h / 50,000–60,000 h | "OEM recommends", secondhand | accessed 11/2026 | VBR LM6000 page | [vendor-claim] |
| LM6000 | Combustor liner replacement | Every 50,000–60,000 h | Same | accessed 11/2026 | VBR | [vendor-claim] |
| LM engines | Hot section / overhaul | ~25,000 h / ~48,000 h; halved on diesel | GE Vernova statement | 2025 | CCJ "2025 WTUI Recap" | [trade-press] |
| LM6000PF / PF+ | HGP / major | 25,000 h / 50,000 h | Baker Hughes overview | 2021; 2025 | BH LM6000PF and PF+ overviews | [OEM] |
| LM6000 | RQM combustor life | 32,500 h at 25 ppm NOx | Upgrade offering | 10/2025 | GE Vernova Gas Power catalog p.44 | [OEM] |
| LM6000 | Field inspection limits (borescope) | 4,000 h, 450 cycles or annually, whichever first | — | 2010 | GE LM6000 Engine Session deck p.57 | [OEM-old] |
| LM6000 | Borescope | Every 4,000–8,000 h | Recommendation | accessed 11/2026 | VBR | [vendor-claim] |
| LM6000 | HPC S3–5 blades (SB 310) | 1,500-start limit; coating refresh every 1,500 starts | Bulletin | 2017; 2025 | CCJ No. 53 p.79; No. 81 p.30 | [trade-press] |
| LM engines | Milestones: borescope at 4k+ h; top-case at 16k h/starts; hot-section exchange at 25k h | Dry-ice vendor ad | 2025 | CCJ No. 81 p.53 | [vendor-claim] |
| LM2500(+) | Hot section / major overhaul | 3–4 years / 6–8 years | Year-based, assumes a particular duty | 01/2025 | VBR overhaul-process PDF | [vendor-claim] |
| LM6000 | Hot section / major overhaul | 3–4 years / 6–8 years | Same | 01/2025 | VBR | [vendor-claim] |
| LMS100 | On-site hot-section replacement 25,000 h; depot hot-section and PT overhaul 50,000 h; next on-site hot section 75,000 h; depot maintenance 100,000 h | Actual fired hours, "no multipliers for cycling" | 11/2003 | GE LMS100 brochure GEA13640 p.4 | [OEM-old] |
| LMS100 | Hot section 25,000 h; overhaul 50,000 h | — | 09/2019 | GE LMS100 factsheet GEA34349 | [OEM-old] |
| LMS100 | 50,000-hour cycle ≈ "about six years base load with 8,760 operating hours per year"; hot section and combustor refurbished after 25,000 h; whole engine overhauled after 50,000 h; "Frequent starts and stops do not affect repair or overhaul intervals" | 2005 GE service page (garbled) | 2010 deck | GE LM6000 deck p.134 | [OEM-old] |
| LMS100 | HPC S3–5 / VSV containment: first opportunity, then every 2,000 h or 225 starts, or annually | Fleet containment | 2Q/2017 | CCJ No. 53 p.84 | [trade-press] |
| LMS100 | Original SAC 25,000-hour life goal not met → G14 combustor (SB 133) | — | 2Q/2017 | CCJ No. 53 p.84 | [trade-press] |
| FT8 | Fixed 25,000-hour hot-section interval (users call it outdated for peaking and cyclic plants) | — | 2025 | CCJ No. 81 p.86 | [trade-press] |
| FT8, LMS100, LM6000, LM2500 | Interval-based inspections from 8,000 to 100,000 operating hours offered | Baseload Power service offer | 2025 | CCJ No. 81 p.90 | [vendor-claim] |
| LM2500 / TM2500 | GE "Xtend" life extension "up to 50,000 hours" (linked to LM2500/TM2500 hot section) | Search snippet | — | GE aero page | [unverified] |

No current OEM-published LM6000, LM2500, TM2500 or Solar Titan schedule was found (gap).

## Aero repair routes and turnaround

| Route | Time | Date | Source | Label |
|---|---|---|---|---|
| GE engine exchange (new, refurbished or partial-life) | 2–3 day outage | accessed 11/2026 | GE Vernova aero repair page | [OEM] |
| GE on-site module exchange (keeps serial) | Up to 5 days | Same | Same | [OEM] |
| GE service-centre module exchange | Outage under 6 days; lease up to 60 days | Same | Same | [OEM] |
| GE firm fixed-price repair | Lease under 90 days | Same | Same | [OEM] |
| GE time-and-materials repair | Lease 90+ days | Same | Same | [OEM] |
| GE standard aero hot-section repair | "As little as four to six days" | current site | GE Vernova via search summary | [OEM] |
| GE major overhaul via engine exchange | "Less than 50 days" | current site | Same | [OEM] |
| ProEnergy own-engine major overhaul | 120 days after induction (guaranteed) | 02/2026 | ProEnergy Depot Services cut sheet | [vendor-claim] |
| ProEnergy LM6000PC HPT/LPT repair | 18 days vs 75–90 days typical full hot section | 2022 | ProEnergy case study via search summary | [vendor-claim] |
| Orange Grove loaner engine | Up to 120 days per repair, 120 days per rolling 12 months | 08/2021 | CEC petition TN 239305 | [permit] |
| LMS100 supercore + PT swap | 24 hours (2003); < 4 days (2026) | 2003; 2026 | GE LMS100 brochure; GE Vernova LMS100 page | [OEM-old]; [OEM] |
| LMS100 lease engine | Change-out 24–48 h; unscheduled lease engine within 72 h | 2005 page | GE page in 2010 deck p.134 | [OEM-old] |
| LMS100 engine swaps | 87 "over-the-wall" swaps in eight years | 2025 | Allied Power, CCJ No. 81 p.64 | [trade-press] |
| SGT-800 core engine exchange | 48 hours (optional) | 2017; 11/2026 | Siemens / Omterra | [OEM] |

## LM6000 PC life-limited parts

Basis: cycles (Kf × full + Kp × partial + Kt × trip; Kp = 0 for drops up to 50%, 0.1 for 50–75%, 0.75 for 75–100%). Source: GE GEK 105059 Vol. I Ch. 13, LM6000 PC Critical Parts Life Management, Change 9 (manual pages cite 8/15/2007), p.4–5 [OEM-old]. Many newer part numbers listed "TBD".

| Part | Life limit (cycles) | Trip factor Kt |
|---|---|---|
| LPC stage 0–4 disks and spool | 20,000 | — |
| Fan forward shaft | 8,500 | — |
| HPC stage-1 disk | 11,200 | 1.97 |
| HPC stage-2 disk | 17,200 | 1.96 |
| HPC stage 3–9 spool | 11,900 | 1.76 |
| CDP seal | 11,300 | 3.94 |
| HPT stage-1 disk | 10,100 | 1.688 |
| HPT stage-2 disk | 6,200 | 2.67 |
| LPT stage-1 disk | 20,000 | — |
| LPT stage-2 disk | 16,400 | — |

## Borescope intervals

| Machine | Interval | Date | Source | Label |
|---|---|---|---|---|
| GE heavy-duty, gas and distillate | At each CI or annually, whichever first | 03/2021 | GER-3620P Fig. 3 | [OEM] |
| GE heavy-duty, heavy fuel oil | At each CI or semi-annually | 03/2021 | GER-3620P Fig. 3 | [OEM] |
| GE heavy-duty, any | After severe trip, high vibration, high exhaust spread, compressor surge | 03/2021 | GER-3620P p.29 | [OEM] |
| LM6000 | 4,000 h / 450 cycles / annually | 2010 | GE LM6000 deck p.57 | [OEM-old] |
| LM6000 | 4,000–8,000 h | accessed 11/2026 | VBR | [vendor-claim] |

## Generator inspection intervals

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| GEK 103566 first issue | Minor outage every 30 months (end shields off); major every 60 months (field removed); first major one year after commissioning | 1994 | Ilie in CCJ No. 53 p.62 | [trade-press] |
| GEK 103566 | Robotic inspection allowed instead of field removal | 2002 | Same | [trade-press] |
| GEK 103566 | Up to two years flexibility on first major, by hours and starts | 2003 | Same | [trade-press] |
| GEK 103566 Rev J | Intervals tied to GT or ST hours and starts, whichever first; some plants 6–10 years between majors; turning-gear fretting acknowledged; flux probe preferred test for field shorted turns | 2014 | CCJ No. 53 p.63 | [trade-press] |
| GEK 103566 Rev L | Rotor removed only when a repair needs access; "minor/major" replaced by "borescopic" and "robotic" inspection | 2017 | CCJ No. 53 p.63 | [trade-press] |
| GEK 103566 | 23 years, about a dozen revisions | 2017 | CCJ No. 53 p.62–63 | [trade-press] |
| BRUSH ladder (aero/CT generators) | Annual or 8,000-h minor; Level 1 at 25,000 h (partial disassembly); Level 2 at 50,000 h (bearings, end windings); Level 3 at 100,000 h (full rotor removal, extensive stator testing); design life about 30 years | 2025 | ProEnergy PEC2024, CCJ No. 81 p.101–102 | [trade-press] |
| Brush BDAX (forum) | OEM specifies rotor-out at 50,000 h; robot crawler test might let the major slip to 100,000 h | 2025 | CCJ No. 81 p.61–62 | [trade-press] |
| Forum case | One site pulled all 8 rotors at 12 years (12–15k h, 5,500–6,000 starts): only needed cleaning | 2025 | Same | [trade-press] |
| Forum case | First rotor-out at 138k h after inspections at 50k and 100k with RoGIS; minimal findings | 2025 | Same | [trade-press] |
| Forum case | 7EA rewind at about 2,000 starts, under 15,000 h, about 30 years | 2025 | Same | [trade-press] |
| Forum rule | Turning-gear hours count; change jacking-oil hoses every five years minimum; exciter-frame bolts snapped after over-torquing on reassembly | 2025 | Same | [trade-press] |
| Generator rotor boresonic | Practice ranges from never to every 10 years | 06/2017 | EPRI 3002011414 p.219 | [independent] |

## Reciprocating engines

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| Wärtsilä 20V34SG spark plugs (redesign) | Minimum 2,000 h, potential 4,000 h | 06/2004 | Power Engineering | [trade-press] |
| Wärtsilä pre-chamber check valves | Once cleaned every 1,000 h; redesign targets 4,000 h+ | 06/2004 | Power Engineering | [trade-press] |
| MAN overhauls | Standby units ~every 5 years; base-load ~every 3 years | 06/2004 | Power Engineering | [trade-press] |
| Caterpillar G3520H | Major overhaul 80,000 h; in-frame 40,000 h; gas consumed is the best trigger; landfill/digester gas shortens intervals | — | Trade press citing Cat, via snippet | [unverified] |
| Wärtsilä 34SG, Bergen | No public overhaul schedule | 11/2026 | course research note H4 §7 | [course-synthesis] |

## Emissions kit and auxiliaries

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| SCR catalyst life | 1,000–40,000 h depending on operation | 2025 | ProEnergy PEC2024, CCJ No. 81 p.101 | [trade-press] |
| Duct burners | Annual inspection by experienced people | 2025 | CCJ No. 81 p.78 | [trade-press] |
| Electric actuators | "Maintenance-free for up to 96,000 h" (advert) | 2Q/2017 | CCJ No. 53 p.31 | [vendor-claim] |
| Screw compressor | 6 years between overhauls (advert) | 2Q/2017 | CCJ No. 53 p.43 | [vendor-claim] |

Offshore DLE combustors: up to £300,000 extra cost per major overhaul, majors roughly every 24,000 fired hours (UK offshore experience) — PI Ltd for Oil & Gas UK, Technical Note ENV002 Rev 1, 02/2015, p.13–14 [independent]. Cost row: [data/prices](prices.md#5-overhaul-repair-and-refurbishment-costs).

## Preservation check intervals

| Check | Interval | Date | Source | Label |
|---|---|---|---|---|
| Oxygen in N2-blanketed water/steam side | Quarterly | ~2008 | CCJ Layup (Araucaria) | [trade-press] |
| Motor and generator space heaters | Quarterly check (on automatic) | ~2008 | Same | [trade-press] |
| Equipment exercise | Weekly to quarterly | ~2008 | Same | [trade-press] |
| Pump shafts turned by hand | Quarterly | ~2008 | Same | [trade-press] |
| Rotor turning | 180° every six months (one utility manual; OEM manual governs) | — | Search snippet | [unverified] |
| LM2500 formal layup trigger | Inactive > 90 days | FY24 | US Navy note via snippet | [unverified] |

## Conflicts and gaps

- **LM6000 hot section / major**: VBR 25,000–30,000 / 50,000–60,000 h [vendor-claim]; GE Vernova (CCJ 2025) ~25,000 / ~48,000 h; Baker Hughes LM6000PF 25,000 / 50,000 h. Trust the GE Vernova statement as the latest OEM word; all are "typical".
- **Baker Hughes 25,000/50,000 h** is sometimes cited as LM2500-class; the source is the Baker Hughes LM6000PF overview.
- **6B.03/7E.03 HGP**: 24,000 h (Fig. 7) vs 32,000 h (Fig. 36, PIP hardware). Unknown hardware → shorter figure.
- **Rotor hours 144,000 vs 200,000**: F vs B/E assignment garbled; verify.
- **Year-based vs hour-based aero intervals**: VBR years assume a duty; hour-based figures are more reliable.
- **SGT-750 "34/68 kOH; 45/90 kOH"** printed without explanation of the two pairs in the source notes; quote as printed.
- **Generator rotor-out intervals vary widely** (GEK 60 months in 1994 to repair-driven in 2017; BRUSH Level 3 at 100,000 h; Brush OEM 50,000 h on the forum). Model and philosophy difference, not an error; no single "correct" interval.
- **SCR catalyst 1,000–40,000 h** is "depends on duty", not a design number.
- **Gaps**: no OEM schedules for LM6000/LM2500/TM2500/Solar Titan; no SGT-600/700 intervals; no 34SG/Bergen overhaul intervals; Cat G3520H secondhand.
