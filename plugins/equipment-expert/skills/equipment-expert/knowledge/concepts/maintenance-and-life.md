---
id: concepts/maintenance-and-life
title: Maintenance cycle and remaining life (hours, starts, trips, EOH, inspections, LLPs, status labels)
type: concept
covers: [fired hours, operating hours, package vs engine hours, TSN, TSO, CSN, factored hours, factored starts, maintenance factor, trips, peak firing, fuel severity, EOH, EBH, combustion inspection, hot gas path inspection, major inspection, A/B/C inspection, aero hot section, depot overhaul, engine exchange, module exchange, lease engine, partial-life engine, life-limited parts, rotor life, new, unused, zero-hour, refurbished, reciprocating engine maintenance, cycling wear, duty matching]
as_of: 2026-11
related: [data/maintenance-intervals, concepts/records-and-inspections, concepts/condition-and-storage, concepts/deal-mechanics-and-risk, concepts/value-and-pricing, data/prices, models/ge-lm6000, models/ge-lms100, models/ge-lm2500-tm2500, models/ge-heavy-duty, models/siemens-industrial, models/reciprocating-engines, checklists/documents-to-request]
---

# Maintenance cycle and remaining life

## Key facts

- "Low hours" alone tells almost nothing. Hot parts wear on two clocks: hours (creep, oxidation, corrosion during steady hot running) and starts (thermal-mechanical fatigue from each hot-cold cycle). GE counts both and the inspection falls due when either limit is reached first — GE GER-3620P, 03/2021, p.5 [OEM].
- Same model, very different lives: ORAP fleet averages over 12 months to 01/2010 were LM2500 135 units, 5,014 h and 37 starts per year; LM6000 257 units, 2,945 h and 106 starts; LMS100 11 units, 1,308 h and 175 starts — GE LM6000 Engine Session deck, 2010, p.12 [OEM-old].
- Only fired hours (flame lit) wear hot parts; operating hours (rotor turning) are higher. Package hours and engine hours can differ sharply: one Solar Taurus 65 listing showed 80,200 package hours and 2,700 engine hours — Exapro listing via search summary, cited in course research note H2 §5 [broker].
- Maintenance factor MF = factored ÷ actual hours (or starts); MF 2 halves the interval. Baseline MF 1 = natural gas, base load, no water or steam injection — GE GER-3620P, 2021, p.5 [OEM].
- Fuel severity on GE frames: natural gas 1.0, distillate 1.5, crude 2–3, residual 3–4 — GE GER-3620P, 2021, Fig. 10/41 [OEM]. LM aeroderivative intervals are halved on diesel — GE Vernova via CCJ "2025 WTUI Recap", 2025 [trade-press].
- Peak firing on B/E-class frames: Ap = e^(0.018 × ΔTfire °F), so 100 °F of overfiring makes each hour count about 6 — GE GER-3620P, 2021, worked example [OEM].
- Trips: from 80–100% load one trip = 8 starts of hot-section life; from peak load 10; from full-speed-no-load 2 — GE GER-3620P, 2021, Fig. 19, p.14 [OEM]. GE's example unit (145 normal starts, 5 peaking-fast starts, 20 base-load trips a year) ends at a starts-based MF of 1.8: hot-section interval nearly halved, mostly by the trips — GER-3620P, 2021 [OEM].
- On an LM6000 PC one trip costs the HPT stage-2 disk 2.67 normal cycles (Kt 2.67; disk limit 6,200 cycles) — GE GEK 105059 LM6000 PC Critical Parts Life Management, Change 9, ~2007, p.4–5 [OEM-old].
- GE 7F.03 baseline: CI 24,000 / HGP 24,000 / major 48,000 factored hours, or 900 / 900 / 2,400 factored starts; 7HA.01: 25,000 / 25,000 / 50,000 h, 900 / 900 / 1,800 starts — GE GER-3620P, 2021, Fig. 36, p.29 [OEM]. Full table: [data/maintenance-intervals](../data/maintenance-intervals.md#ge-heavy-duty-baseline-intervals).
- LM6000 typical: hot section about 25,000–30,000 h, major overhaul about 50,000–60,000 h — VBR Turbine Partners LM6000 page, accessed 11/2026 [vendor-claim]; GE Vernova: about 25,000 h hot section and 48,000 h overhaul for LM engines — via CCJ, 2025 [trade-press]; Baker Hughes LM6000PF: HGP 25,000 h, major 50,000 h — Baker Hughes LM6000PF overview, 2021 and PF+ 2025 [OEM]. Treat all as typical, not guaranteed.
- Siemens and ex-Alstom units fold starts into equivalent operating hours (EOH). SGT-800 (now OGT-800): up to 60,000 EOH between majors — Omterra OGT-800 page, accessed 11/2026, and Siemens SGT-800 brochure, 2017 [OEM]; Siemens HL: 33,000 equivalent base-load hours (EBH) or 1,250 equivalent starts (ES) — Siemens gas turbine portfolio catalog, 02/2019 [OEM-old]. Every OEM counts equivalent hours differently — TWI FAQ, undated [independent].
- Aero rotating disks and shafts are life-limited parts (LLPs) with hard cycle limits: LM6000 PC HPT stage-2 disk 6,200 cycles, HPT stage-1 disk 10,100, LPC stage 0–4 disks 20,000 — GEK 105059, ~2007 [OEM-old]. At the limit the part is scrapped however good it looks.
- GE's baseline rotor inspection for B, E and F class frames is at 5,000 fired starts; GE asks owners to contact it 1–2 years before rotor end of life — GE GER-3620P, 2021, Figs. 44–46, p.35–36 [OEM].
- Aeros are maintained by swapping: GE whole-engine exchange in a 2–3 day outage; on-site module exchange (keeps serial) up to 5 days — GE Vernova aero repair page, accessed 11/2026 [OEM]; independent depot overhaul of your own engine about 120 days after induction — ProEnergy Depot Services cut sheet, 02/2026 [vendor-claim].
- "New", "unused", "zero-hour" and "refurbished" have no legal or industry definition for used turbines; there are no mandatory disclosure standards for used-turbine sellers — USP&E buyer guide via search snippet [broker]; CCJ due-diligence article, ~2016–2019 [trade-press]. Translate every label into counters since new, counters since overhaul, and who did the work.
- Position on the track is a large part of price: one overhaul consultant's table puts an LM6000 hot section at €1.3–2.2M and a major at €3.5–4.5M — VBR "Hot section and major overhaul process", 01/2025, no price year stated [vendor-claim]. Canonical cost table: [data/prices](../data/prices.md).
- A peaker with many trips can be "older" than its hours suggest; a data center near base load burns hours, a utility peaker burns starts — course synthesis of GER-3620P [course-synthesis].

## How it works

### Two clocks: why hours and starts are counted separately

- **Hours clock.** Steady running at high metal temperature slowly stretches blades (creep) and attacks their surfaces (oxidation, hot corrosion). Damage accumulates with time at temperature, so it scales with fired hours and rises steeply with firing temperature — GER-3620P, 2021, p.5 [OEM].
- **Starts clock.** Each start heats thick and thin sections at different rates; each stop cools them. The resulting thermal strain cycles crack metal by low-cycle fatigue, typically at stress concentrations such as blade roots and cooling holes — GER-3620P, 2021, p.5 [OEM]; mechanism wording [general-practice].
- **Whichever first.** GE frames have separate hours and starts limits for each inspection; the first one reached sets the date — GER-3620P, 2021, p.5 [OEM].
- **One clock instead of two (EOH).** Other OEMs and the ex-Alstom fleet convert each start into a number of equivalent hours and add them to the running hours, linearly or elliptically — GER-3620P, 2021, p.5 [OEM]. Conversion rules differ by OEM, so never compare one seller's "equivalent hours" with another's raw hours. Ask for raw counters and convert with the maker's rules — TWI FAQ, undated [independent].

### Which hours: the counter ledger

| Counter | Meaning | Note |
|---|---|---|
| Operating hours | Rotor turning | Higher than fired hours |
| Fired hours | Flame in the combustor | The number that wears hot parts |
| Package hours vs engine hours | Hour meter on the package vs on the engine serial | Engines move between packages; ask which serial the hours belong to |
| TSN / TSO | Time since new / since overhaul | Aviation labels; ask for them on aeroderivatives (course research note H4 §2.3, from GE Aerospace TRUEngine and IATA LLP guidance, 06/2020) |
| CSN | Cycles since new | Same source |
| Fired starts, fast starts | Number and type of starts | Feed factored starts |
| Trips by load band | Uncontrolled shutdowns from load | Each costs several starts |
| Hours by fuel; peak-fire hours; water/steam injection hours | Feed factored hours | GER-3620P, 2021, Figs. 41–42 [OEM] |

Ledger to request: since new, since the last major, since the last HGP or hot section, since the last CI — course research note H4 §1.3, §5 [course-synthesis].

### Factored hours (GE frames)

- Factored hours = actual hours × maintenance factor. Hours-side factors: fuel, peak firing, water or steam injection (the injection factor depends on nozzle material) — GER-3620P, 2021, Figs. 10, 41 [OEM].
- Peak firing grows exponentially with overfiring: Ap = e^(0.018 × ΔTfire), ΔT in °F, for B/E class. 100 °F hotter ≈ ×6 — GER-3620P, 2021, worked example [OEM]. The formula is the B/E-class rule, not a general rule for all frames — fact-check correction, 11/2026.
- OpFlex peak fire adds an HGP maintenance-factor penalty; OpFlex AutoTune cold-day output does not — CCJ No. 53 "2018 Outage Handbook", 2Q/2017, p.20 [trade-press].
- DLN-1 "extended lean-lean" operation carries a combustion maintenance factor of 10 — GER-3620P, 2021, p.18 [OEM].
- Owners argue the other way too: a 2025 CCJ column reports a 6B DLN-1 running below its exhaust-temperature control curve gaining about 9% calculated interval over 19 months of data, and argues part load should lengthen intervals; GE's position is that the part-load benefit is "not applicable" — CCJ "Updating calculations of maintenance intervals, factored hours", 2025 [trade-press] (owner/consultant view, not OEM policy).

### Factored starts and trips (GE frames)

- HGP starts formula: Factored starts = 0.5 × part-load starts + base-load starts + 1.3 × peak-load starts + fast-start factor × fast starts + Σ(trip factor − 1) × trips, plus a term for load steps of 20% or more — GER-3620P, 2021, Fig. 42 [OEM].
- Trip severity factors: 80–100% load 8:1; peak load 10:1; full-speed-no-load 2:1 — GER-3620P, 2021, Fig. 19, p.14 [OEM].
- Starts-based CI factor As = 4.0 for B/E class and 2.0 for F class, applied to certain start types — GER-3620P, 2021, Fig. 40 area [OEM].
- Worked example: 145 normal start-stops, 5 peaking-fast starts and 20 base-load trips per year → starts-based MF 1.8 — GER-3620P, 2021 [OEM].

### Aeroderivative cycles and trips

- Aero life-limited rotor parts are counted in cycles because stress comes from speed and temperature transients during starts, accelerations and decelerations — GEK 105059, ~2007, p.1–3 [OEM-old].
- Full cycle: zero gas-generator speed → power above synchronous idle with breaker closed → shutdown. Partial cycle: controlled power drop of more than X% followed by a rise of more than 10%; Kp = 0 for X up to 50%, 0.1 for 50–75%, 0.75 for 75–100%. Trip cycle: uncontrolled shutdown from power (for example the fuel metering valve slamming shut); a decel to minimum load or a step to idle is not a trip — GEK 105059, ~2007 [OEM-old].
- Accumulated cycles = Kf × full + Kp × partial + Kt × trip; each part is tracked by part number and serial number, including when it moves between engines as a rotable — GEK 105059, ~2007, p.2–3 [OEM-old].
- LM intervals are halved on diesel — GE Vernova via CCJ, 2025 [trade-press]. An LMS100 2005 GE service page says liquid fuel adds two extra hot sections over six years, at 12,500-hour intervals — GE LMS100 service page embedded in 2010 LM6000 deck, p.134, garbled [OEM-old].
- LMS100 intervals are stated in actual fired hours with "no multipliers for cycling" — GE LMS100 brochure GEA13640, 11/2003, p.4 [OEM-old]; the 2005 page says "Frequent starts and stops do not affect repair or overhaul intervals" [OEM-old]. Field data contradict a cycling-blind view for some parts (see cycling wear below).

### Cycling wear: what starts actually do (field evidence)

- Cycling effects reported on LM6000/LMS100: combustor thermal-barrier coatings crack and spall under rapid temperature changes; HPT stage 1–2 outer shrouds crack; blade tips and trailing edges erode; variable geometry and auxiliary skids wear sooner — Allied Power in CCJ No. 81, 2025, p.64 [trade-press].
- Peaking costs more: hardware takes a bigger toll and shop visits may come more often — CCJ No. 53, 2Q/2017, p.79 [trade-press].
- LM6000 VSV inner-shroud bushing wear appears in load-following and peaking engines, earliest after 13,000 hours and 1,600 starts — CCJ No. 81, 2025, p.30 [trade-press].
- FT8 users say the fixed 25,000-hour hot-section interval is outdated for peaking and cyclic plants; they want cycle-based intervals — FT8 Users Group 2024 in CCJ No. 81, 2025, p.86 [trade-press]. WTUI 2025 users complained 25,000 h was treated as a planning certainty when parts sometimes fell short — CCJ "2025 WTUI Recap", 2025 [trade-press].
- Annual operating hours per plant have risen 20–50%, increasing forced outages — ProEnergy PEC2024 in CCJ No. 81, 2025, p.96–100 [trade-press].
- Reducing starts extends intervals: the SCE Center hybrid (10 MW / 4.3 MWh Li-ion battery plus LM6000) was expected to cut LM6000 starts by 50% and run time by 60%, extending overhaul intervals; the site is allowed only 356 starts a year, and over-sensitive battery frequency response counted as unit "starts" — CCJ No. 53, 2Q/2017, p.68–71 [trade-press].
- Turning-gear operation is a life factor too: cycling units use turning gear far more than designed (EPRI 3002011414, 06/2017, p.37 [independent]); GER-3620P treats turning-gear time as a rotor-life factor for B/E class (GER Fig. 44 notes) [OEM].

### The frame inspection ladder

| Level | What is opened / done | Typical findings and actions | Source |
|---|---|---|---|
| Standby inspection | Unit idle: batteries, filters, oil and water levels, relays, calibrations, periodic test start | — | GER-3620P, 2021, p.29 [OEM] |
| Running inspection | Key parameters watched on line: load vs exhaust temperature, vibration, fuel flow and pressure, bearing metal temperature, lube oil pressure, exhaust temperatures and spread, start time, coast-down time | Deviations point to damage or calibration drift | GER-3620P, 2021, p.29 [OEM] |
| Combustion inspection (CI) | Combustion system only: liners, end covers, fuel nozzles, end caps, transition pieces, crossfire tubes, flow sleeves, purge and check valves, spark plugs, flame detectors, flex hoses, IGV/VSV bushings; borescope of compressor and turbine | FOD, cracking, plugged liner cooling holes, TBC condition, oxidation/corrosion/erosion, hot spots, missing hardware. Actions: strip and recoat, weld repair, flow and leak test nozzles, replace hula seals | GER-3620P, 2021, CI table [OEM] |
| Hot gas path (HGP) | CI scope plus turbine nozzles (stationary vanes), buckets (rotating blades) and stator shrouds of every stage; compressor borescope | Remaining coating life, cooling-hole plugging, nozzle deflection or distortion, oxidation, cracking | GER-3620P, 2021, HGP table [OEM] |
| Major | HGP scope plus the whole machine flange to flange: compressor, bearings, seals, casings, rotor | GE: compressor and bearing condition is the key driver in planning a major; do as much of the major workscope by borescope as possible | GER-3620P, 2021, p.28 [OEM] |
| Ex-Alstom A/B/C (GT13, GT24, GT26) | A = borescope and visual without opening; B = A plus functional checks; C = opening and major inspection | "C-inspection done" on a GT24/GT26 = full opening | GER-3620P, 2021, p.28 [OEM] |

Older frames ran far shorter intervals: CCJ quotes the original 1989 GER-3620 as CI at 8,000 h and HGP at 24,000 h (CCJ's text garbles the labels; do not quote it as written) — CCJ 2025 [trade-press]. The Frame 5 example ran CIs at 8,000-hour intervals — CCJ No. 53, 2Q/2017, p.96 [trade-press]. Generic industry baseline: combustor 8,000 EOH, HGP 24,000 EOH, major about 48,000–50,000 EOH — TWI FAQ, undated [independent].

### The aeroderivative way: swap, don't open

- Heavy work happens at a depot (OEM or independent). The owner swaps modules or whole engines instead of opening the engine on site for weeks — GE Vernova aero repair page, accessed 11/2026 [OEM]; ProEnergy cut sheet, 02/2026 [vendor-claim].
- Repair routes and outages (GE Vernova, accessed 11/2026 [OEM], marketing):

| Route | Outage / lease | Who carries parts risk | Serial |
|---|---|---|---|
| Engine exchange (new, refurbished or partial-life engine) | 2–3 day outage | GE takes parts-fallout risk | Changes |
| On-site module exchange | Up to 5 days | — | Kept (may matter for permits) |
| Service-centre module exchange | Outage under 6 days with lease engine; lease up to 60 days | — | Kept |
| Firm fixed-price repair | Lease engine under 90 days | GE takes large-parts risk | Kept |
| Time-and-materials repair | Lease 90+ days | Customer bears scrap and service-bulletin compliance at T&M rates | Kept |

- An engine has over 3,000 airfoils; airfoil prices total "multi-million U.S. dollars" — GE Vernova aero page, accessed 11/2026 [OEM].
- GE: standard aero hot-section repair "as little as four to six days"; major overhaul in "less than 50 days" via engine exchange — GE Vernova page via search summary, course research note H2 §7 [OEM]. ProEnergy guarantees a 120-day major overhaul after induction of your own engine — ProEnergy cut sheet, 02/2026 [vendor-claim]. These measure different things (pool swap vs own-engine return); do not compare them directly — course research note H4 §2.1 [course-synthesis].
- ProEnergy repaired the HPT and LPT of an LM6000PC in 18 days, against 75–90 days typical for a full hot-section overhaul; it claims about 80% savings from repairing instead of replacing and $600k–$1.2M of avoided lease-engine cost — ProEnergy case study, 2022, via search summary [vendor-claim; single project].
- Older and other swap figures: LMS100 lease or spare supercore plus PT module installed in 24 hours (GE LMS100 brochure, 11/2003 [OEM-old]); supercore exchanged in less than four days (GE Vernova LMS100 page, 2026 [OEM]); LMS100 lease-engine change-out 24–48 h, unscheduled lease engine delivered within 72 h (GE 2005 service page in 2010 deck, garbled [OEM-old]); SGT-800 optional 48-hour core engine exchange for single-lift packages (Omterra OGT-800 page, 11/2026; Siemens brochure 2017 [OEM]); SGT-A35 gas generator exchanged on site within 24 hours (Omterra OGT-A35 page, 2026 [OEM]) or "in as little as 8 hours" (Rolls-Royce documents via SecondWatt RB211 dossier, 11/2026 [broker]). Allied Power performed 87 "over-the-wall" LMS100 engine swaps in eight years — CCJ No. 81, 2025, p.64 [trade-press].
- Top-case work is an alternative to a full depot visit: TCT compared top-case repair with a full depot visit; GE suggests a top-case approach to exchange distressed HPC stage 14 hardware — CCJ No. 81, 2025, p.28, p.30 [trade-press].
- **Outage durations by class (textbook figures):** aero combustor and nozzle inspection about 4.5 h (9 man-h); modular combustor swap 4–30 h (8–75 man-h); complete core exchange 18–30 h (up to 75 man-h); heavy-duty frame standard hot-gas-path inspection about 80 h (480 man-h) — engineering reference course R1, supplied 11/2026, not fact-checked [general-practice]. Also in [concepts/gas-turbine-principles](gas-turbine-principles.md).

### Lease, pool and partial-life engines

- Leasing covers the time the owner's engine is at a depot. An "engine" in an offered package may be a pool asset, a leased engine or a partial-life engine (a recognised GE product category). GE notes some owners need the same serial number back for permitting — GE Vernova aero page, accessed 11/2026 [OEM].
- Permits can name the engine serial. The Orange Grove peaker (2 × LM6000PC Sprint, 49.8 MW each, serials 191-617 and 191-638) petitioned to run an identical temporary replacement engine for up to 120 days per repair and 120 days per rolling 12 months while an engine is overhauled off site, with NOx, CO, VOC, SOx and PM10 each held to ≤100 lb/day so the swap stays under the new-permit threshold (SDAPCD Rules 10/11) — CEC petition TN 239305, Orange Grove Energy, 08/2021, p.3–5, p.10–11 [permit].
- GE LM6000 lease pool, 07/2010: SAC PA 8, DLE PB 1, SAC PC 13, DLE PD 5, DLE PF 2 lease engines, plus rotable combustors, HPT nozzles and HPT rotors — GE LM6000 Engine Session deck, 2010, p.173–174 [OEM-old].
- A user with oil-debris monitoring saw a bearing failure developing and had a replacement engine ready before the unit came out of service — CCJ No. 81, 2025, p.58 [trade-press].

### Life-limited parts and rotor life

- LLPs are parts whose sudden failure "could threaten the structural integrity of the engine or its package" — GEK 105059, ~2007 [OEM-old]. They are scrapped at their cycle limit regardless of appearance.
- LM6000 PC declared limits (cycles; Kt = trip factor): LPC stage 0–4 disks and spool 20,000; fan forward shaft 8,500; HPC stage-1 disk 11,200 (Kt 1.97); HPC stage-2 disk 17,200 (Kt 1.96); HPC stage 3–9 spool 11,900 (Kt 1.76); CDP seal 11,300 (Kt 3.94); HPT stage-1 disk 10,100 (Kt 1.688); HPT stage-2 disk 6,200 (Kt 2.67); LPT stage-1 disk 20,000; LPT stage-2 disk 16,400. Many newer part numbers are listed "TBD" — GEK 105059, ~2007, p.4–5 [OEM-old].
- Back-to-birth (BtB): in aviation, LLP value depends on a record trail since manufacture. GE Aerospace's TRUEngine label marks LLPs whose records GE has verified since birth, tracked by TSN and CSN — GE Aerospace TRUEngine page, accessed 11/2026 [OEM]; IATA LLP traceability guidance, 06/2020, via search [independent]. No public source shows industrial LM owners applying BtB in practice; an LLP sheet (part number, serial, CSN, cycle limit, remaining cycles for each disk and shaft) is a sensible request, not an industrial standard — course research note H4 §2.3 [course-synthesis].
- Frame rotors: GE baseline rotor inspection for B, E and F class at 5,000 fired starts. The hours-based rotor table lists 144,000 and 200,000 factored hours for F class and B/E class (text extraction garbled; verify which belongs to which before quoting). Ex-Alstom GT13 E1/E2 rotors 144,000 OH minimum; GT24/GT26 rotors 150,000 OH. HA and FA.05: see unit documents. GE asks to be contacted 1–2 years before rotor end of life — GER-3620P, 2021, Figs. 44–46, p.35–36 [OEM]. CCJ uses 200,000 h as the B/E rotor life in its example — CCJ 2025 [trade-press].
- Siemens SGTx-2000E: rotor casing inspection and evaluation (RCIE) due at 100,000 EOH; Siemens working toward 200k EOH on base-load 2000E units — Siemens V-frame users in CCJ No. 53, 2Q/2017, p.60 [trade-press].
- An OEM end-of-life assessment that ends in a new 7FA rotor runs about $25 million — Sulzer-related article via search summary, course research note H2 §7 [unverified].

### Status labels: new, unused, zero-hour, refurbished

| Label | TSN / TSO | What it really means | What to ask |
|---|---|---|---|
| New | 0 / – | Factory-fresh; OEM warranty not started or just started | Warranty start date and transferability; factory test record |
| Unused | 0 / – | Never run, but may have sat in a yard for years; has age and storage history | Preservation log ([condition-and-storage](condition-and-storage.md)) |
| Zero-hour | e.g. TSN 40,000 h · TSO 0 h | Usually zero since overhaul, not since new | What was replaced vs only inspected; who did the work |
| Refurbished / overhauled | ? | Anything from an OEM depot overhaul to a wash and a coat of paint | OEM depot, independent shop or "as removed"? Shop visit report |

Source: course synthesis of course research note H4 §2.3, §4.3, §8.2 and H2 §5.2 [course-synthesis]; the TSN 40,000 h example is [illustrative]. A "new, never-run" or "zero-hour" unit that has sat for years is not automatically as good as new — course research note H4 §4.3 [course-synthesis].

### Reciprocating engines (gensets)

- Recip maintenance is mostly scheduled by operating hours; wear also depends on starts, loading, fuel type and oil and water quality. Peaking and standby units cost more per running hour (frequent starts, fast loading) but less per year — Power Engineering, 06/2004 [trade-press].
- Examples (2004, may be out of date): Wärtsilä 20V34SG redesigned spark plugs minimum 2,000 h, potential 4,000 h; pre-chamber check valves once cleaned every 1,000 h, redesign targets 4,000 h+; MAN overhauled standby units about every 5 years and base-load units about every 3 years — Power Engineering, 06/2004 [trade-press].
- Caterpillar G3520H: major overhaul 80,000 h, in-frame at 40,000 h — trade press citing Cat, via search snippet [unverified]. Cat says gas consumed (cubic metres or feet) is the best trigger for top-end and overhaul timing; landfill or digester gas shortens intervals — via search snippet [unverified].
- No public Wärtsilä 34SG or Bergen overhaul schedule exists; the 34SG schedule is in non-public instruction manuals. Say "varies by engine and service agreement" — course research note H4 §7 [course-synthesis].

## Figures

All interval tables (GE Figure 36, aero, Siemens, recip, generator, catalyst) are in [data/maintenance-intervals](../data/maintenance-intervals.md). Key figures used in this file:

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| ORAP LM2500 profile | 135 units; 5,014 h/yr; 37 starts/yr | Fleet average, 12 months | to 01/2010 | GE LM6000 Engine Session deck, p.12 | [OEM-old] |
| ORAP LM6000 profile | 257 units; 2,945 h/yr; 106 starts/yr | Same | to 01/2010 | Same | [OEM-old] |
| ORAP LMS100 profile | 11 units; 1,308 h/yr; 175 starts/yr | Same | to 01/2010 | Same | [OEM-old] |
| LMS100 peaking fleet | 4.5 service hours per start; service factor 12.3% | 23 peaking units | 11/2015–10/2016 | ORAP via CCJ No. 53, p.80–81 | [trade-press] |
| Fuel severity | Gas 1.0; distillate 1.5; crude 2–3; residual 3–4 | GE frames, hours factor | 2021 | GER-3620P | [OEM] |
| Peak firing | +100 °F → ×6 | B/E class, Ap = e^(0.018 × ΔT) | 2021 | GER-3620P | [OEM] |
| Trip severity | 8:1 (80–100% load); 10:1 (peak); 2:1 (FSNL) | GE frames, starts | 2021 | GER-3620P Fig. 19 | [OEM] |
| Worked example | 145 starts + 5 fast + 20 trips → MF 1.8 | Starts-based, per year | 2021 | GER-3620P | [OEM] |
| CI starts factor As | 4.0 (B/E); 2.0 (F) | Certain start types | 2021 | GER-3620P | [OEM] |
| DLN-1 extended lean-lean | Combustion MF 10 | — | 2021 | GER-3620P p.18 | [OEM] |
| Part-load interval gain (owner view) | about 9% over 19 months | 6B DLN-1 below exhaust temp control curve | 2025 | CCJ column | [trade-press] |
| LM on diesel | Intervals halved | LM aeros | 2025 | GE Vernova via CCJ | [trade-press] |
| LM6000 trip on HPT S2 disk | 2.67 cycles | Kt | ~2007 | GEK 105059 | [OEM-old] |
| Frame rotor inspection | 5,000 fired starts | GE B, E, F class baseline | 2021 | GER-3620P | [OEM] |
| VSV bushing wear onset | 13,000 h and 1,600 starts (earliest) | LM6000 load-following/peaking | 2025 | CCJ No. 81 p.30 | [trade-press] |

## What it means for a deal

1. **Ask for both clocks.** Fired hours, fired starts, trips by load band, fast starts, hours by fuel, peak-fire hours and water/steam injection hours, since new and since each CI, HGP/hot section and major. Then apply the OEM's factors — GER-3620P, 2021, Figs. 41–42 [OEM].
2. **Place the unit on its track.** Distance to the next hot section or major is a big part of price. A unit just past its HGP is worth more than one due tomorrow — course research note H4 §9 [course-synthesis]. On an LM6000 at about 23,000 h the hot section is due soon; the consultant's €1.3–2.2M hot-section range (VBR, 01/2025 [vendor-claim]) is the bill the buyer inherits. Valuation method: [concepts/value-and-pricing](value-and-pricing.md).
3. **Match wear to the buyer.** A data center near base load burns hours; a utility peaker burns starts. The same unit can fit one and be costly for the other [course-synthesis]. An inherited service agreement written for the wrong duty can make a cheap unit expensive — see [records-and-inspections](records-and-inspections.md#support-and-contracts-that-travel).
4. **Check the hard limits.** LLP sheet on an aero; rotor starts and hours on a frame. A part at its limit must be replaced however good it looks.
5. **For older or unknown hardware use the shorter interval.** For a used 6B or 7E assume HGP 24,000 h / 1,200 starts and major 48,000 h / 2,400 starts unless the seller proves PIP hardware (which gives 32,000 / 64,000 h) — GER-3620P, 2021, p.6 and p.29 [OEM].
6. **Translate labels into counters.** "Zero-hour" → zero since what? "Refurbished" → by whom, what workscope?
7. **Liquid fuel history lowers value.** Diesel halves LM intervals; distillate counts 1.5× on GE frames — so a unit run mostly on liquid fuel should be priced lower — course research note H2 §5 [course-synthesis].

### Worked screen of a "low hours" claim [illustrative]

Offer: LM6000 PD, 18,000 h, "low hours". Counters returned: 2,400 fired starts; 30 trips from full load; 0 h liquid fuel; no hot section yet. Reading: about 7.5 h per start = a peaker's life. The course illustration counts each of the 30 full-load trips as eight starts (GE's frame factor, used as an analogy; LM6000 disks use part-specific Kt such as 2.67): trips are severe on hot parts. The unit is older than its hours suggest; its first hot section may come sooner than hours alone say. Next questions: trip history by load, LLP sheet, and when the OEM or depot says the next shop visit is due. (Counter values hypothetical.)

## Traps and red flags

- **Hours without basis.** "18,000 hours" with no statement of fired vs operating, engine vs package, or since what.
- **Package hours quoted for a swapped engine** (the Taurus 65 example: 80,200 package h vs 2,700 engine h) — or the reverse, a low engine figure hiding a tired package.
- **High starts relative to hours, or very low hours on an old unit.** A USP&E buyer guide flags missing logbooks, hour counts that don't add up and high start counts relative to run hours as reasons to stop — via search summary [broker].
- **"Equivalent hours" from one seller compared with raw hours from another.**
- **Trips omitted.** Trips are the costliest events per occurrence on both frames and aeros.
- **Liquid-fuel or peak-fire hours not disclosed.**
- **"Zero-hour" meaning zero since overhaul** on a 40,000 h engine, with no workscope.
- **"Refurbished"** with no shop report, or an engine sold "as removed".
- **Lease or partial-life engine in the package** whose serial does not match the package documents or permit.
- **6B/7E HGP quoted at 32,000 h** without proof of PIP hardware.
- **LMS100 "cycling doesn't matter" claims** (2003/2005 GE literature) used to dismiss a high start count; field reports show cycling damage to combustor coatings, shrouds and VSVs on LM6000/LMS100 hardware.
- **Recip offers claiming a 34SG or Bergen overhaul schedule** — no public schedule exists; ask for the service agreement and the engine's own records.

## Questions to ask

1. Fired hours and fired starts since new, since the last major, since the last HGP/hot section, since the last CI? Which serial do they belong to?
2. Trips by load band (FSNL, part load, 80–100%, peak) since new and since the last shop visit?
3. Hours on each fuel; peak-fire hours; water, steam or SPRINT injection hours?
4. Fast starts and load steps of 20% or more?
5. (Frames) Rotor build date, fired starts and factored hours on the rotor; date of any rotor life assessment?
6. (Aeros) LLP sheet: part number, serial, CSN, limit, remaining cycles for each disk and shaft; is the engine original, exchanged, leased or partial-life?
7. (Siemens / ex-Alstom) Raw counters plus the OEM's EOH conversion rules, not just an EOH total.
8. When do the OEM or depot say the next shop visit is due, and on which limit (hours or starts)?
9. "Zero-hour", "refurbished": zero since what, what was replaced vs inspected, which shop (OEM depot, ASP level, independent)?
10. (Recips) Running hours, starts, oil-analysis history, top-end and overhaul records, fuel gas type (pipeline vs landfill/biogas) — course research note H4 §7 [course-synthesis].

## Conflicts and gaps

- **LM6000 hot section and major intervals.** VBR (vendor, accessed 11/2026): 25,000–30,000 h and 50,000–60,000 h. GE Vernova via CCJ 2025: about 25,000 h and 48,000 h. Baker Hughes LM6000PF 2021/2025: HGP 25,000 h, major 50,000 h (identical in both editions, possibly carried over). No current GE-published LM6000 schedule found. Trust the GE Vernova/CCJ figure as the most recent OEM statement; present all as typical.
- **Baker Hughes 25,000/50,000 h attribution.** Some course material calls it an "LM2500-class" figure; the source document is the Baker Hughes LM6000PF overview (2021) and PF+ overview (2025). Use it as an LM6000PF figure.
- **6B.03/7E.03 HGP.** GER-3620P Fig. 7 example: HGP 24,000 h / 1,200 starts, major 48,000 h / 2,400 starts; Fig. 36: 32,000 / 64,000 h with PIP hardware. Use the hardware-qualified figure only with proof of upgrade.
- **Rotor-life hours (144,000 vs 200,000).** Assignment to F vs B/E class is garbled in extraction; CCJ uses 200,000 h for B/E. Verify against GER-3620P Fig. 44 before quoting.
- **Engine-exchange vs own-engine overhaul turnaround.** GE "<50 days" (exchange) vs ProEnergy 120 days (own engine) measure different things.
- **GE Xtend life extension "up to 50,000 hours"** (GE aero page, search snippet) — linked in search material to the LM2500/TM2500 hot section, not the LM6000 [unverified].
- **GE Vernova cross-fleet claim** that it can extend SGT-800 intervals by up to 40,000 hours / 900 starts — search snippet [vendor-claim].
- **LMS100 "no multipliers for cycling"** (GE 2003/2005) vs field cycling damage and the LMS100 SAC failing its 25,000-hour life goal (CCJ 2017). Treat GE's statement as a launch-era claim.
- **Gaps:** no current OEM-published LM6000, LM2500, TM2500 or Solar Titan interval schedule; no SGT-600/700 figures; no 34SG or Bergen overhaul intervals; Cat G3520H figure secondhand; no public source on industrial back-to-birth practice.

## Sources

- GE Vernova, GER-3620P *Heavy-Duty Gas Turbine Operating and Maintenance Considerations*, Rev P, 03/2021 [OEM]
- Combined Cycle Journal, "Updating calculations of maintenance intervals, factored hours" (L. Williams), 2025 [trade-press]
- Combined Cycle Journal, "2025 WTUI Recap: LM Engine Breakout Sessions", 2025 [trade-press]
- Combined Cycle Journal No. 53, "2018 Outage Handbook", 2Q/2017 [trade-press]
- Combined Cycle Journal No. 81, aeroderivative O&M issue, 2025 [trade-press]
- TWI Ltd, FAQ on gas turbine maintenance intervals, undated [independent]
- Omterra (formerly Siemens Energy), OGT-800 and OGT-A35 product pages, accessed 11/2026 [OEM]
- Siemens AG, SGT-800 brochure, 2017 [OEM-old]; Siemens gas turbine portfolio catalog, 02/2019 [OEM-old]
- GE Vernova, aeroderivative repair and maintenance page, accessed 11/2026 [OEM]; LMS100 web page, 2026 [OEM]
- GE Aerospace, TRUEngine page, accessed 11/2026 [OEM]; IATA LLP traceability guidance, 06/2020 [independent]
- VBR Turbine Partners, LM6000 page, accessed 11/2026, and overhaul-process PDF, 01/2025 [vendor-claim]
- ProEnergy, Depot Services cut sheet, 02/2026; LM6000 HPT/LPT repair case study, 2022 [vendor-claim]
- GE, LM6000 Engine Session deck, 2010 [OEM-old]; GEK 105059 LM6000 PC Critical Parts Life Management, Change 9, ~2007 [OEM-old]
- GE, LMS100 brochure GEA13640, 11/2003 [OEM-old]
- Baker Hughes, LM6000PF overview, 2021; LM6000PF+ overview, 2025 [OEM]
- CEC, Orange Grove Energy petition for minor amendments, TN 239305, 08/2021 [permit]
- EPRI, Steam Turbines-Generators and Auxiliary Systems catalog 3002011414, 06/2017 [independent]
- Power Engineering, reciprocating engine maintenance article, 06/2004 [trade-press]
- USP&E, "How to Buy a Used Gas Turbine", 2025–26, via search summary [broker]; Exapro listing via search summary [broker]
- SecondWatt, RB211 dossier, 11/2026 [broker]
