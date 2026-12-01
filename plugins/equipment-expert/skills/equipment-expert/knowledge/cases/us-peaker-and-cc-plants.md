---
id: cases/us-peaker-and-cc-plants
title: US peaker and combined-cycle plants from public filings — Pico, Mariposa, Orange Grove, La Luz and others
type: case
covers: [Pico Power Project, Mariposa Energy Project, Orange Grove Energy Center, La Luz Energy Center, LM6000PC Sprint, permit limits, hours caps, starts caps, BACT, startup emissions, engine swap, black start, part-load heat rate, altitude derate, combined cycle in miniature, CEC licensing, Title V, Bristow SGT6-9000HL, GridLab plant costs, California DWR TM2500]
as_of: 2026-11
related: [models/ge-lm6000, data/emission-limits, concepts/emissions, concepts/ratings-and-performance, concepts/cycles-and-steam-side, concepts/site-fit, concepts/records-and-inspections, cases/transactions-and-offers, data/prices]
---

# US peaker and combined-cycle plants from public filings

Public permit filings are free intelligence: they name the engine, the combustor, serial numbers, hours and starts caps, emission limits and what the owner does with the machine. Four of them describe the same engine, the **GE LM6000PC Sprint** (water-injected SAC combustor plus SPRINT spray intercooling), in four jobs: a small combined-cycle plant (Pico), two California peakers (Mariposa, Orange Grove) and a high-altitude plant firming wind and solar (La Luz). Model details: [models/ge-lm6000](../models/ge-lm6000.md). Limits in table form: [data/emission-limits](../data/emission-limits.md).

Source keys (all [permit] unless marked):
- **PICO** = California Energy Commission (CEC), *Staff Assessment, Pico Power Project, Application for Certification 02-AFC-3, Part 1*, March 2003 (386 pp). Air quality and alternatives are not in Part 1.
- **MEP-FDOC** = Bay Area Air Quality Management District (BAAQMD), *Final Determination of Compliance, Mariposa Energy Project, Application 20737*, November 2010 (146 pp).
- **MEP-RTC** = *Mariposa Energy LLC's Response to Public Comments on the PDOC*, consultant letter to BAAQMD, 19 Oct 2010, docketed at the CEC 25 Oct 2010 under 09-AFC-3 (TN 58850). Applicant's positions.
- **OGEC** = *Petition for Minor Amendments to CEC Decision, Orange Grove Energy Project – Compliance (08-AFC-04C), TN 239305*, with revised San Diego APCD Permits to Operate, 11–13 Aug 2021.
- **LALUZ** = NMED Air Quality Title V Renewal Application, PNM La Luz Energy Center (Title V P-263, NSR 5041-M1), prepared by Trinity Consultants, Feb 2022. Includes GE brochure, guarantee sheet and performance decks.

Page numbers are PDF page markers in the converted text.

## The engine as filed

| Figure | Value | Basis | Source | Label |
|---|---|---|---|---|
| Output | 43,850 kW | ISO, GE brochure | LALUZ p.50 | [permit] |
| Heat rate | 8,468 kJ/kWh | ISO | LALUZ p.50 | [permit] |
| Pressure ratio / mass flow / speed / exhaust | 28.5:1; 275 lb/s; 3,600 rpm output; 851 °F | ISO | LALUZ p.50 | [permit] |
| Efficiency claim | "up to 42% thermal efficiency in simple cycle (over 52% in combined cycle)" | brochure | LALUZ p.50 | [permit] |
| Fleet claim | more than 1,000 units, 21 million operating hours | brochure | LALUZ p.50 | [permit] |
| Uncontrolled NOx (water injection) | 25 ppm | before SCR | LALUZ p.34 | [permit] |
| SPRINT effect | 4% gain in output and efficiency above 90 °F | — | PICO p.344 | [permit] |
| SPRINT effect, GE literature | about +15% output for water-injected models, +11% for DLE models | ISO | MEP-FDOC p.11–12 | [permit] |
| GTW rating, LM6000PC Sprint 1-on-1 combined cycle | 56 MW, 53% LHV | ISO, Gas Turbine World 2000–2002 | PICO p.344 | [permit] |

How SPRINT works: atomized water sprayed between the LP and HP compressors cools the air, cuts HP-compressor work and raises output and efficiency. The LM6000 is controlled mainly on compressor discharge temperature (CDT); lowering CDT lets the throttle advance. Water is fed through manifolds supplied by 8th-stage HP-compressor bleed air at the LPC and HPC inlets (LALUZ p.85).

PC vs PD vs PF, vendor data at 59 °F (Mariposa Table 1, MEP-FDOC p.13): PC (water-injected) 49.7 MW at 8,566 Btu/kWh; PD and PF (DLE) about 46.9 and 46.8 MW at about 8,276–8,283 Btu/kWh. Uncontrolled NOx 25 ppm (PC, PD) vs 15 ppm (PF); CO 15 ppm (PC) vs 25 (PD/PF); HC 2.1 vs 15 ppm. Trade-off: PC gives more MW and less CO/HC; DLE units give a better heat rate (and the PF lower NOx). Table 1 covers 17/46/59/93 °F with heat or evaporative inlet conditioning.

---

## Case 1: Pico Power Project — combined cycle in miniature (Santa Clara, CA; CEC 02-AFC-3, 2003)

**What it is.** City of Santa Clara Electric Utility Department, doing business as Silicon Valley Power (SVP). Filed 7 Oct 2002. Meant to supply about 25% of SVP's generation and replace a Western Area Power Administration contract expiring in 2005 (PICO p.4, p.13).

**Equipment.** Two GE LM6000PC Sprint CTGs, two multi-pressure HRSGs with duct burners, one 2-pressure reheat condensing STG, a deaerating surface condenser and a 3-cell mechanical-draft plume-abated wet cooling tower, in a 2-on-1 train (PICO p.13–14, p.341–342). Water injection with standard combustors, SCR plus CO catalyst inside the HRSGs, inlet air chilling (PICO p.13–14).

| Figure | Value | Source |
|---|---|---|
| Output | 122 MW nominal; 147 MW with duct firing ("peak firing"); each CTG about 50 MW at base load; STG 47 MW with duct firing (2 × ≈50 + 47 = 122 MW) | PICO p.13 |
| Fuel burn | 859 MMBtu/hr LHV unfired; 1,100 MMBtu/hr with duct firing | PICO p.342 |
| Full-load efficiency | 48.4% LHV unfired; 45.7% fired; vs about 35% for a "typical utility company baseload power plant" (a dated 2003 comparison) | PICO p.342 |
| Water | tertiary recycled water from San Jose/Santa Clara WPCP: average 0.94 mgd (655 gpm), peak 1.8 mgd (1,260 gpm), about 1,057 AF/yr; backup on-site well limited to 45 days a year; California Water Code §13550 requires reclaimed water where available | PICO p.157, p.162, p.167 |
| Water balance (3 cycles of concentration) | annual average: supply 655 gpm, 465 gpm to the cooling tower, 364 gpm evaporated, 182 gpm blowdown to sewer; peak (summer, fully fired): supply 1,260 gpm, evaporation 770 gpm, blowdown 385 gpm; demineralized water to CTGs 110 gpm (93 gpm NOx water + 17 gpm Sprint), all lost up the stack; HRSG makeup 11–17 gpm | PICO p.162 |
| Backup well arithmetic | 57 million gallons/yr called "equivalent to 140 acre feet per year"; at about 325,851 gal/AF it is about 175 AF (course note calc): 140 AF questionable | PICO p.167 |
| Gas supply | 12-inch line from PG&E Line 132; gas compressor station on a 0.26-acre parcel about 500 ft away | PICO p.4, p.14 |
| Electrical | each CTG feeds a three-winding step-up transformer (STG ties into one) — but the TSE section says a dedicated 13.8/115 kV transformer per generator; new three-breaker 115 kV switchyard with SF₆ breakers looping in the Kifer–Scott 115 kV line; two 115 kV breakers at other substations overstressed and to be replaced | PICO p.14, p.355–356 |
| Redundancy | 2×100% HRSG feedwater pumps per HRSG, 3×50% condensate pumps, 3×50% circulating water pumps, 2×100% closed-cycle cooling pumps and heat exchangers; two-train design: one train down, the other runs | PICO p.349–350 |
| Availability | projected 94–96%, vs NERC GADS 1996–2000 combined-cycle availability of 90.96% | PICO p.351 |
| Structures | HRSGs 53 ft tall, 40 ft long; stacks 95 ft; cooling tower 62 ft tall, 126 ft long; CTGs 35 ft; sound walls 8–25 ft | PICO p.231 |
| Cost / schedule / jobs | $155–165 M capital; peak 206 construction jobs over 18–20 months; 15 operations staff; online target Q1 2005; 30-year life | PICO p.4, p.15 |
| Ammonia | 10,000 gal storage; a spill of only 8 gal could exceed 75 ppm at the fenceline, so secondary containment under the truck unloading pad was required | PICO p.66–67 |
| Noise | plant noise at nearby receptors 41–45 dBA (+2 dBA at residences); unmitigated boundary 78 dBA, mitigated to 60 dBA; city ordinance 55 dBA day / 50 dBA night at residences; NOISE-6: 45 dBA Leq at nearest apartments, 63.3 dBA Leq at the boundary; ≤5 dBA increase insignificant, >10 dBA clearly significant, 5–10 dBA "adverse" | PICO p.99–115 |
| Steam blows | traditional high-pressure blows up to 110 dBA at 100 ft (silencer −20–30 dBA); NOISE-4 ≤80 dBA at 100 ft, daytime only; low-pressure continuous blow about 36 h at about 80 dBA at 100 ft; predicted at receptors 71–75 dBA (HP) vs 45–49 dBA (LP) | PICO p.106–107, p.114 |
| Plumes | cooling tower plume-abated to 35 °F / 85% RH design point; predicted plumes 18.5% of all hours with duct firing, 5.5% without; Nov–Apr daylight 14.4% and 4.5%; CEC trigger 10% of seasonal daylight clear hours | PICO p.249, p.272 |
| Health risk | cancer risk 0.133 in a million; chronic HI 0.014; acute HI 0.205 | PICO p.132 |
| Operating range | baseload to load-following, 30–100% capacity factor | PICO p.348 |
| Mitigation | 40-acre serpentine habitat preserve for nitrogen deposition; landscaping for visual impacts | PICO p.6 |

**What happened.** Staff concluded impacts were less than significant with mitigation in all assessed areas (PICO p.6).

**Lessons for a trader.**
- Scope: in combined cycle the turbines are a fraction of the deal. The steam side adds HRSGs, STG, condenser, cooling tower, water treatment, pumps and switchyard. A combined-cycle price without them is a gas turbine price. See [concepts/cycles-and-steam-side](../concepts/cycles-and-steam-side.md).
- Duct firing raises output (122 → 147 MW) but lowers efficiency (48.4% → 45.7%) and increases heat rejection and plumes. One fully loaded CT beats two at 50% (PICO p.343).
- Water rules shape combined-cycle plants: most water leaves as cooling-tower evaporation.
- Inlet cooling options (PICO p.345): mechanical chiller (more output on hot humid days, parasitic power), absorption chiller (large ammonia inventory), evaporative cooler/fogger (best on dry days); efficiency differences "relatively insignificant".
- $155–165M (2003) is a sense of scale, not a current price.

---

## Case 2: Mariposa Energy Project — four-unit peaker (Alameda County, CA; BAAQMD App. 20737 / CEC 09-AFC-3, 2010)

**What it is.** Mariposa Energy LLC, owned by Diamond Generating Corp., a subsidiary of Mitsubishi Corp. (MEP-FDOC p.6, p.22). Near Byron/Livermore, on 10 acres of a 158-acre grazing parcel next to PG&E's Bethany Compressor Station and the 230 kV Kelso Substation; a 6.5 MW Byron cogen plant already sits on the parcel (MEP-FDOC p.6, p.14).

**Equipment.** S-1 to S-4: GE LM6000PC Sprint, 50 MW nominal and 481 MMBtu/hr HHV maximum each, high-efficiency inlet filtration, each abated by its own oxidation catalyst (A-1, A-3, A-5, A-7) and SCR (A-2, A-4, A-6, A-8). S-5: 220 bhp Cummins diesel fire pump (MEP-FDOC p.22). Linears: 0.7-mile 230 kV line; 4-inch, 580-ft gas lateral to PG&E Line 2; service water from Byron Bethany Irrigation District via a new pump station and 6-inch, 1.8-mile pipe (MEP-FDOC p.11).

| Figure | Value | Source |
|---|---|---|
| Size and flexibility | 200 MW nominal (194 MW net at 59 °F); load-following 25–200 MW; each turbine 25–48.5 MW | MEP-FDOC p.6 |
| Operating envelope | up to 24 h/day; up to 12 starts and shutdowns per day; up to 5,200 h/yr and 300 starts per turbine; 16,900 h/yr all four combined | MEP-FDOC p.19, p.96 |
| Why 5,200 h | keeps the plant below the 60% capacity-factor "baseload" definition (CA Title 20 §2900) = 5,256 h | MEP-FDOC p.19, p.82 |
| Hours arithmetic | 4 × 5,200 = 20,800 h exceeds the 16,900 h combined cap (intentional flexibility); 16,900 / 4 = 4,225 h = 4,000 steady + 150 startup + 75 shutdown | MEP-FDOC p.19, p.35, p.111 |
| Actual peaker use (CEC, from the Pastoria case) | about 600 h/yr and 200 starts | MEP-FDOC p.19 |
| Performance | gross efficiency 40% and heat rate 8,591 Btu/kWh LHV at 59 °F (p.87); Table 1: 8,566 Btu/kWh at 59 °F with evaporative cooling (p.13); exhaust above 863 °F | MEP-FDOC p.13, p.45, p.87 |
| Steady-state limits per turbine | NOx 2.5 ppmvd @15% O₂ (1-hr) and 4.4 lb/hr; CO 2.0 ppm (rolling 3-hr) and 2.14 lb/hr; POC 0.61 lb/hr (about 1 ppm); NH₃ slip 5 ppm (3-hr); SO₂ 1.35 lb/hr; PUC-quality gas ≤1 grain S/100 scf | MEP-FDOC p.95–97 |
| Startup / shutdown limits | startup ≤30 min: 14.2 lb NOx, 14.1 lb CO, 1.1 lb POC per event; shutdown ≤15 min: 3.2 / 2.7 / 0.12 lb; hour containing a startup: 18.5 lb NOx, 17.3 lb CO, 1.4 lb POC | MEP-FDOC p.68, p.97 |
| Startup definition | lesser of the first 30 minutes of fuel flow, or until two consecutive CEMS data points comply | MEP-FDOC p.91 |
| Facility caps (condition 20) | NOx 45.6 tpy, CO 27.2, POC 5.6, PM10 18.6, SO₂ 2.9; daily (condition 19) 1,100 / 934 / 95 lb | MEP-FDOC p.97–98 |
| Offsets | NOx 45.9 tpy × 1.15 = 52.8 tpy of ERCs, from Owens Corning furnace modifications in Santa Clara | MEP-FDOC p.75–76 |
| Offset thresholds (BAAQMD) | NOx and POC above 10 tpy, at 1.15:1 above 35 tpy; PM10 and SO₂ above 100 tpy | MEP-FDOC p.30–31, p.75 |
| Startups' share | startups add about 30% of annual NOx | MEP-FDOC p.29–31 |
| Health risk | cancer 0.3 in a million (resident), 1.3 (worker, mostly the diesel fire pump); chronic HI 0.015; acute HI 0.026 | MEP-FDOC p.77 |
| Toxics | ammonia largest TAC by mass (about 56,000 lb/yr for four turbines at 5 ppm slip); formaldehyde about 3,725 lb/yr; HAPs 4.27 tpy vs major-source thresholds of 10 and 25 tpy | MEP-FDOC p.32, p.34 |
| GHG | about 430,000 metric t CO₂e/yr for 8.13 million MMBtu; SF₆ 150 lb at 0.1% leak; GWP CH₄ 21, N₂O 310 | MEP-FDOC p.35, p.87 |
| CAM | turbines escape CAM because uncontrolled CO is about 70 tpy, under 100 tpy | MEP-FDOC p.84–85 |
| PM | almost all <1 µm (counts as PM10 and PM2.5); 41 LM6000 source tests average 0.0026 lb/MMBtu, max 0.0047, about 0.67–2.44 lb/hr (Table 26); same unit can differ ×3 between years; GE standard PM guarantee for LM6000PC Sprint 3.0 lb/hr (La Luz guarantee 4 lb/hr); catalysts can raise PM by converting SO₂ to SO₃; sulfuric acid mist capped at 7 tpy | MEP-FDOC p.24, p.61–63, p.101; MEP-RTC p.5; LALUZ p.53 |
| SNCR | needs 1,400–2,100 °F, too hot for turbine exhaust | MEP-FDOC p.40 |
| Test methods | EPA 7E (NOx), 10 (CO), 3A (O₂), 25A/18 (VOC), 5 plus 201A/202 (PM), BAAQMD ST-1B or EPA 320 (NH₃), 9 (opacity); pollutants not on CEMS (POC, PM10, SO₂) covered by source tests plus emission factors × fuel use | OGEC p.15; MEP-FDOC p.90, p.99 |
| HRA method | residents 24 h/day, 350 days/yr for 70 years; workers 8 h/day, 245 days/yr for 40 years | MEP-FDOC p.128 |
| Ramp | more than 12 MW/min; "as high as 25 MW per minute" for simple-cycle turbines (general footnote) | MEP-FDOC p.65–66 |
| Commissioning | phases: engine checkout (10% load, 4 h/day, 2 days); pre-catalyst tuning (50–100% load, 8 h/day, 9 days); post-catalyst tuning (8 h/day, 15 days); limits 51 lb/hr NOx, 45 lb/hr CO; ≤200 h unabated per turbine; one turbine at a time; plan due 4 weeks before first fire; four-turbine total 16.3 t NOx and 8.7 t CO over 800 hours | MEP-FDOC p.25–27, p.70–73, p.93–95 |
| Capital cost | $185 M | MEP-RTC p.3 |
| Stack | ≥79.5 ft | MEP-FDOC p.102 |
| Process | PDOC 18 Aug 2010; comment period to 27 Sep; FDOC Nov 2010 with some limits lowered after comments | MEP-FDOC p.8 |

**Startup arithmetic (MEP-FDOC p.115–116).** Minutes 0–10: manufacturer's typical start emissions 3.5 lb NOx, 3.0 lb CO, 0.058 lb POC. Minutes 10–24: uncontrolled at 0.733 lb/min NOx (43.95 lb/hr) and 1.113 lb/min CO (66.8 lb/hr). Minutes 24–30: controlled at 0.073 lb/min NOx (4.395 lb/hr). Result: 3.5 + 14 × 0.733 + 6 × 0.073 = **14.2 lb NOx per 30-min startup**. For CO the arithmetic gives 18.79 lb against a 14.1 lb limit; for POC 1.60 lb against 1.1 lb. Ammonia injection starts only when the catalyst reaches 600 °F (p.66).

**ppm to lb/hr (MEP-FDOC p.110).** 2.5 ppm @15% O₂ × 20.95/(20.95 − 15) = 8.80 ppm @0% O₂; × (46 lb/lbmol ÷ 385.54 dscf/lbmol) × 8,710 dscf/MMBtu (EPA F-factor) = 0.00915 lb/MMBtu; × 481 MMBtu/hr = **4.40 lb/hr**. Same method: CO 2.14 lb/hr, POC 0.612 lb/hr.

**Why the owner chose the LM6000PC (the most useful part for a trader).**

| Alternative | Why rejected | Source |
|---|---|---|
| Frame units (GE Frame 7, Siemens SGT6-5000, 80–190 MW) | "not capable of operating at less than 60% capacity"; Mariposa needed a single turbine at 25 MW. Aeroderivatives are 14.3–50 MW and run efficiently from 25 MW up | MEP-FDOC p.11 |
| LM6000 PF with 15 ppm DLN (pushed by a public commenter) | +$1.5 M per turbine, about $25,000/ton NOx vs the $17,500/ton threshold; little track record (31 sold by March 2010; "commercially available April 2010"); four PFs give 4 × 46.8 MW gross − 6 MW parasitic = 181.2 MW, short of the 184 MW July output requirement | MEP-RTC p.6–7, p.12, p.14 |
| Fast-start combined cycle (Siemens FP10, 259 MW) | about 8,000 Btu/kWh at about 75% load vs 8,566 for Mariposa (about 6% better), but about $234 M vs $185 M (+$49 M); fast-start CC startup limits ranged from 30 min (Blythe II, with auxiliary boiler) to 60 min or 3 hours for cold starts (El Segundo, Lodi, Carlsbad) | MEP-RTC p.2–3 |
| Tightening SCR from 2.5 to 2.3 ppm | $500k for 12–15% more catalyst volume, +1 inch w.c. back-pressure, about $151,000/ton | MEP-RTC p.8, p.16 |
| EMx (SCONOx) | at Redding Unit 5 (45 MW combined cycle) "not able to reliably and continuously operate" at 2.0 ppm; needs steam for regeneration; dampers unproven under cycling | MEP-FDOC p.40–41, p.43–44 |
| XONON catalytic combustion | demonstrated only up to 10 MW | MEP-FDOC p.39 |

These are the applicant's positions (interested party). The intervenor argued DLN is BACT and that water-injection water use should count against the PC (MEP-RTC p.7).

**How the limits were set (BACT).** "BACT 2" = achieved in practice; "BACT 1" = technologically feasible and cost-effective; triggered for each source and pollutant emitting 10 lb or more on the highest day (MEP-FDOC p.29, p.37). NOx survey (Table 19, p.45): Los Esteros 5.0 ppm (3-hr); Panoche, Walnut Creek, Sun Valley, CPV Sentinel, Lambie, Riverview, Wolfskill and Goosehaven 2.5 ppm (1-hr) → limit 2.5 ppm (1-hr), CEMS-demonstrated. CO survey 4–6 ppm (Table 20, p.49); the District set 2.0 ppm (3-hr), below achieved-in-practice; a 1-hr 2.0 ppm limit was rejected at $42,500/ton CO. POC survey 2 ppm (Table 23); a larger catalyst to reach 1 ppm was cost-effective (below $17,500/ton) → 0.616 lb/hr. PM: no add-on control feasible (baghouse outlet 0.0013–0.01 gr/scf vs turbine exhaust already 0.00118 gr/dscf). SO₂: fuel sulfur 1 grain/100 scf maximum (PG&E Rule 21), 0.25 grain annual average. Older floors: NSPS KKKK 25 ppm (or 1.2 lb/MWh); BAAQMD Reg 9-9 9 ppm — both about 10× looser than BACT (MEP-FDOC p.81, p.83).

**Lessons for a trader.**
- Buyers pick engines with permit math, hot-day output and cost. Screen offers the same way.
- A permit's hours cap is not real duty: permitted 5,200 h vs about 600 h actual peaker use.
- Startups carry a large share of annual NOx; a buyer with many starts needs the startup limits to fit.
- Frames are out where a single unit must run at low load.

---

**Operating fix reported later (Mariposa).** Ammonia injection needs the ammonia injection grid (AIG) at 540 °F and the ammonia at 350 °F; preheating cut SCR warm-up from 15 to 5 minutes — Combined Cycle Journal No. 81 (2025), p.56 [trade-press]. Faster SCR readiness shortens the uncontrolled part of each start.

## Case 3: Orange Grove Energy Center — the operating peaker with black start (Pala, San Diego County; CEC 08-AFC-04C; 2021 amendment)

**What it is.** Two GE LM6000PC Sprint simple-cycle units, 49.8 MW nominal each, serials **191-617** and **191-638**, with water injection, SCR, oxidation catalyst, DAHS and CEMS; operating since June 2010. Equipment owner on the PTO: J-POWER USA (OGEC p.2, p.10, p.35).

| Figure | Value | Source |
|---|---|---|
| Grid role | full power in about 10 minutes; black-start capability ("can start up with no external energy source using only its on-site power generator"); CAISO must-run contract | OGEC p.2–3, p.7 |
| Black-start engine | 965 bhp Cummins GTA38-G2, natural gas, Miratech catalytic converter and air-fuel ratio controller; limited to 0.5 h/day and 52 h/yr for testing | OGEC p.52–53 |
| Fire pump | Tier 2 (2008) diesel, limited to 50 h/yr for testing | OGEC p.54–56 |
| Chiller cooling tower | mist eliminator guaranteed at ≤0.001% of recirculation; annual TDS testing (implies inlet-air chilling; not described) | OGEC p.35 |
| Hours cap | both units combined ≤6,400 h/yr | OGEC p.11 |
| Limits per unit | NOx 2.5 ppm (clock hour), CO 6.0 ppm, VOC 2.0 ppm (CO/VOC surrogate), NH₃ 5 ppm; lb/hr NOx 4.3, CO 6.1, VOC 1.3; lb/day 141.2 / 182.2 / 36.5; tpy 8.6 / 11.3 / 2.3; PM10 3.0 lb/hr; stacks ≥80 ft | OGEC p.11–13, p.16 |
| Startup / shutdown | startup = first 30 min after fuel flow: 13.25 lb NOx, 12.05 lb CO, 1.95 lb VOC; shutdown = 15 min before fuel cut-off: 2.68 / 4.43 / 0.73 lb | OGEC p.11–12 |
| Construction-era offsets | Carl Moyer funding at $16,000/ton for NOx 6.86, PM10 3.76, SOx 0.40, VOC 1.70 tpy | OGEC p.33–34 |
| Monitoring | NOx, CO, O₂, fuel flow, firing hours, ammonia injection; also exhaust temperature, gross MW, water-injection rate, SCR inlet temperature; CEMS violation reported within 96 hours; records kept 5 years; CEMS software changes need 2 weeks' notice; source tests at ≥80% load | OGEC p.12–18 |
| Ammonia | solution under 20% required | OGEC p.14 |
| PTO snapshot | printed with expiry 31 Oct 2021 | OGEC p.10 |

**What the 2021 petition asked (the engine-swap clause).** Permission to install an **identical temporary replacement engine for up to 120 days per repair (and 120 days per rolling 12 months)** while an engine is overhauled off-site. During a swap NOx, CO, VOC, SOx and PM10 are each held to **≤100 lb/day**, keeping the change under the new-permit threshold (APCD Rules 10/11). It also deleted obsolete conditions AQ-59 and AQ-60 from a completed SCR repair project (OGEC p.3–5, p.10–11). Parcels within 1,000 ft were listed for the amendment (OGEC p.4).

**Lessons for a trader.**
- Because the permit was written around specific engines, even a like-for-like loaner needed a formal amendment. The engine in a package may not be the one on the paperwork: match engine serial numbers to the documents. GE notes some owners need the same serial back for permitting (GE Vernova aero repair page) [OEM].
- Permits list serials: a free way to verify a seller's claim about a unit from a known plant.
- Aero engines are periodically shipped off-site for overhaul; a loaner keeps capacity available (OGEC p.3–4, p.7).

---

## Case 4: La Luz Energy Center — firming wind and solar at altitude (Belen, NM; Title V P-263 renewal, 2022)

**What it is.** Owned and operated by Public Service Company of New Mexico (PNM). Permitted for two GE LM6000PC Sprint simple-cycle units at 42 MW each (84 MW facility), each with water injection, SCR, oxidation catalyst, inlet air filter and aqueous-ammonia tank; maximum facility input 791 MMBtu/hr (LALUZ p.4, p.26).

| Figure | Value | Source |
|---|---|---|
| Site | elevation 5,175 ft; 200 m to nearest residence; 82.5 km to Bosque del Apache Class I area | LALUZ p.5 |
| Build status | Unit 1 S/N **191-770**, manufactured 2013, installed 10/8/2015, SCR and oxidation catalyst installed Oct 2015; Unit 2 serial, install date, SCR, CEMS and tank all "TBD" (only Unit 1 appears built at application) | LALUZ p.10–12, p.23 |
| Operating profile | 8,760 h/yr per turbine, up to 1,000 startups and 1,000 shutdowns per year: morning and afternoon peaks, inclement weather, "quick start capability to support variable electrical output from wind and solar"; calculations assume 6,760 h steady + 1,000 h startup + 1,000 h shutdown | LALUZ p.36, p.41, p.43, p.85 |
| Controls | NOx 25 ppm uncontrolled → 2.5 ppm; CO 40 → 6 ppm; VOC 4 → 2 ppm; NH₃ slip 10 ppm | LALUZ p.34–35 |
| Allowables per unit | NOx 3.64 lb/hr, 12.31 tpy; CO 5.32 lb/hr, 17.98 tpy; VOC 1.01 lb/hr, 3.43 tpy; PM 4.0 lb/hr, 13.52 tpy | LALUZ p.14 |
| SSM | hourly SSM rates 20.03 lb/hr NOx and 20.39 lb/hr CO (half uncontrolled + half controlled); startup from first fire to >50% load with controls working, typically 10–20 min, up to 30 | LALUZ p.15, p.36 |
| CEMS | Teledyne T200M (NOx/CO/O₂) and T300M (CO), dual range NOx 10/150 ppm, CO 10/2,000 ppm, 1-hr averaging; Yokogawa fuel flowmeter | LALUZ p.23 |
| Stack | 45 ft tall, 10 ft diameter, 851 °F exhaust, 119.6 ft/s | LALUZ p.17, p.41 |
| Tests | initial test 11/10/2015 (Methods 7E, 10, 320); RATA 07/30/2021 | LALUZ p.95 |
| Ammonia | 19.5% aqueous; 6,000-gal tanks (TK-1 listed at 4,962 gal), weekly truck deliveries; typical SCR 800–1,000 °F | LALUZ p.11, p.34, p.85 |
| GHG | about 156,500 short tons CO₂e per turbine; NSPS TTTT <160 lb CO₂/MMBtu; SF₆ 85 lb at 1%; GWP CH₄ 25, N₂O 298; CO₂ factor 53.02 kg/MMBtu (text) vs 53.06 (table) | LALUZ p.35–36, p.42, p.91 |
| Regulatory | originally PSD major (GHGs), PSD-minor after the GHG Tailoring Rule was vacated; subject to NSPS KKKK and TTTT and Acid Rain; not subject to CAM, MACT YYYY or 40 CFR 68 | LALUZ p.87, p.90–91, p.98 |
| Emission calc method | F-factor 8,578 dscf/MMBtu at 60 °F and 379.5 scf/lbmol | LALUZ p.34 |

**Performance at site (GE decks at 5,100 ft, LALUZ p.53–66).**

| Condition | Load | Output | Heat rate (Btu/kWh LHV) | Other |
|---|---|---|---|---|
| 59 °F, evaporative cooling | 100% | 42,286 kW | 8,488 | exhaust 838 °F; water injection 15,608 lb/hr; Sprint 6,932 lb/hr; CO 13 ppm |
| same | 75% | 31,721 kW | 8,964 | exhaust 769 °F; CO 14 ppm |
| same | 50% | 21,156 kW | 10,094 | exhaust 735 °F; Sprint off; CO 19 ppm |
| 38 °F, no inlet conditioning | 100% / 50% | 42,378 kW at 100% | 8,482 / 10,119 | CO 27–34 ppm |
| 90 °F, evaporative cooling | 100% / 75% / 50% | 40,219 kW at 100% | 8,538 / 9,075 / 10,289 | CO 7–11 ppm |
| Guarantee: 90 °F, 18% RH, evap cooling to 64.5 °F, 5,100 ft | 100% | 39,191 kW | 8,775 | uncontrolled NOx 25 ppm, CO 110 ppm, VOC 6.3 ppm; PM10 4 lb/hr; 10-minute start to base load; NOx water 13,398 lb/hr; Sprint water ≤10,505 lb/hr; near-field noise 85 dBA at 3 ft |

Heat rate is about **19% worse at 50% load** than at full load (roughly 8,490 → 8,960 → 10,090 Btu/kWh at 100/75/50%). The ISO brochure rating of 43,850 kW is "about 43.9 MW". Guarantee-sheet water: about 13,400 lb/hr of NOx water and up to 10,505 lb/hr of Sprint water (LALUZ p.53). Altitude: La Luz heat input 395.5 MMBtu/hr HHV and about 42 MW at 12.18 psia ambient vs Mariposa 481 MMBtu/hr HHV and about 50 MW near sea level. At the same 59 °F (both with evaporative cooling), 42.3 MW (La Luz deck) vs 49.7 MW (Mariposa Table 1) is about 15% less (fact-check log correction). The 10-minute-start conditions add SCR/HRSG purge requirements (LALUZ p.58).

**Lessons for a trader.**
- 1,000 starts a year and long periods at part load use up life differently from steady base load: read the duty pattern as wear (see [concepts/maintenance-and-life](../concepts/maintenance-and-life.md)).
- A site guarantee (39.2 MW, 8,775 Btu/kWh at 90 °F and 5,100 ft) is the honest number for a buyer; the ISO 43,850 kW is not.
- A permit can list two units when only one was built: check build status, not just the permit.

---

## Side by side

| | Pico | Mariposa | Orange Grove | La Luz |
|---|---|---|---|---|
| Configuration | 2 × LM6000PC Sprint + STG, 2-on-1 combined cycle | 4 × LM6000PC Sprint, simple-cycle peaker | 2 × LM6000PC Sprint, simple-cycle peaker + black start | 2 × LM6000PC Sprint, simple cycle, renewables firming (Unit 2 TBD) |
| Size | 122 / 147 MW | 200 MW nominal (194 MW net at 59 °F) | 2 × 49.8 MW | 2 × 42 MW |
| Hours | baseload/load-following, 30–100% CF | 5,200 per turbine, 16,900 total; 300 starts per turbine | 6,400 combined | 8,760 + 1,000 starts |
| NOx limit | air section not in Part 1 | 2.5 ppm 1-hr | 2.5 ppm clock-hr | 2.5 ppm basis |
| CO limit | n/a | 2.0 ppm 3-hr | 6.0 ppm | 6 ppm basis |
| NH₃ slip | n/a | 5 ppm | 5 ppm | 10 ppm |
| Startup limit | n/a | ≤30 min, 14.2 lb NOx | ≤30 min, 13.25 lb NOx | 10–20 min typical, 30 max |
| Stack | 95 ft | ≥79.5 ft | ≥80 ft | 45 ft |
| Inlet conditioning | chilling | high-efficiency filtration; vendor data with evaporative/heat | chiller cooling tower | evaporative per GE data |
| Regulator | CEC + air district | CEC + BAAQMD | CEC + San Diego APCD | NMED (NSR + Title V) |
| Cost | $155–165 M (2003) | $185 M (2010) | — | — |

All sources as in the case sections [permit].

**How licensing differs.** California: the CEC has exclusive licensing authority for thermal plants of 50 MW or more (in place of local permits; CEQA-equivalent, no separate EIR). Applicant files an AFC; staff analyze 19 technical areas, each with Conditions of Certification; 6-month expedited track (one Staff Assessment + addendum) or 12-month track; workshops, evidentiary hearings, PMPD (≥15-day comment on the 6-month track), decision (≥30 days under advisement), 30-day reconsideration window. In parallel the air district issues a PDOC, then an FDOC; Authority to Construct only after the CEC license; Title V within 12 months of first fire; Acid Rain 24 months before first fire. Post-certification changes need a petition to amend; CAISO needs notice a week and a day before first synchronization (PICO p.3–12, p.359; MEP-FDOC p.7–8, p.78–80; OGEC p.2–5, p.35). New Mexico: no CEC-type agency; NSR construction permit plus Title V operating permit renewed through a "Universal Application" (LALUZ p.3, p.9).

**An air permit generally belongs to a site, not a machine.** A used unit moving to a new site needs a new permit there, sized to that site's rules [general-practice] (no input gives a transfer rule).

---

## Other US plants in the inputs

| Plant | Equipment | Figures | Date | Source | Label |
|---|---|---|---|---|---|
| Bristow, Oklahoma peaker | Siemens SGT6-9000HL (440 MW SC, 655 MW CC at >64%, 85 MW/min, per Siemens) | 420 MW peaking plant; announced 06/2026; COD 2029 | 06/2026 | Greengas Turbines blog citing Siemens, 2026 | [trade-press] |
| TVA (Kingston and other sites) | GE LM6000s with SSS 240T clutches in a speed-reducing gearbox (10 units); 16 more at Kingston | 2–4 units expected to run continuously as synchronous condensers when not generating; Kingston up to 850 MW | 2022 | SSS Clutch, Tennessee Valley case study, 2022 | [vendor-claim] |
| Poplar Hill, Alberta (ATCO Power; Canada, for comparison) | GE LM6000, first used as a synchronous condenser | clutch module retrofitted on site in about 30 days | 2003 | GE press release 2003, reported by Power Engineering (search excerpt only) | [OEM-old] |
| A.B. Brown, Indiana | simple cycle | 460 MW; $728/kW actual (2025) | 09/2025 | GridLab Gas Turbine Costs Report, Table 1 | [independent] |
| Castle Bluff, Missouri | simple cycle | 800 MW; $1,125/kW estimate (2027) | 09/2025 | same | [independent] |
| Chesterfield, Virginia | simple cycle | 944 MW; $1,557/kW estimate (2029) | 09/2025 | same | [independent] |
| Lone Star, Texas | simple cycle | 453 MW; $1,699/kW estimate (2028) | 09/2025 | same | [independent] |
| Aberdeen CT, South Dakota | simple cycle | $1,969/kW (2026) | 09/2025 | same | [independent] |
| Cayuga CCGT, Indiana (Duke Energy Indiana) | combined cycle | 1.5 GW; $3.3 billion, $900 million above 2024 generic assumption | 09/2026 | Pipeline & Gas Journal, Sep 2026 | [trade-press] |
| California DWR | four 30 MW TM2500 units with SCR | quoted at 2.5 ppm NOx | undated | GE Vernova TM2500 web page | [OEM] |
| Mariposa BACT peers | LM6000/LMS100 peakers: Los Esteros (5.0 ppm 3-hr); Panoche, Walnut Creek, Sun Valley, CPV Sentinel, Lambie, Riverview, Wolfskill, Goosehaven (2.5 ppm 1-hr) | NOx limits | 11/2010 | Mariposa FDOC Table 19, p.45 | [permit] |
| Redding Unit 5 | 45 MW combined cycle with EMx | could not reliably hold 2.0 ppm | 11/2010 | Mariposa FDOC p.40–44 | [permit] |
| Blythe II; El Segundo, Lodi, Carlsbad | fast-start combined cycle | startup limits 30 min (Blythe II, auxiliary boiler) to 60 min or 3 h cold | 10/2010 | MEP-RTC p.2–3 | [permit] |
| Byron cogen | cogeneration on the Mariposa parcel | 6.5 MW | 11/2010 | Mariposa FDOC p.14 | [permit] |

Data-center plants (xAI Memphis/Southaven, Stargate Abilene, Oracle/VoltaGrid, Project Jupiter and others): [cases/data-center-projects](data-center-projects.md). Puerto Rico's TM2500 fleet: [cases/transactions-and-offers](transactions-and-offers.md#prepa-buys-14-installed-tm2500s-puerto-rico-2024).

## Lessons for a trader (all cases)

1. Permit filings are free, public data: model, combustor, serials, emission limits, permitted hours, build year.
2. Use them to check a seller: if a unit is offered from a known plant, its filings show the build year, serials and how hard it was run.
3. Match engine serials to permits and package documents; loaner and lease engines move.
4. Permitted hours are a ceiling, not a duty record. Ask for actual hours and starts.
5. Read the duty pattern as wear: starts per year, hours, part load.
6. Recent US peaker limits cluster at 2.5 ppm NOx with SCR; combined cycle about 2.0 ppm because the HRSG cools exhaust into the ideal SCR window (MEP-FDOC p.45). Ammonia slip 5 ppm in California vs 10 ppm in New Mexico.
7. The permit stays with the site; the buyer needs its own.

## Conflicts and gaps

- **Pico internal inconsistencies:** pipeline "approximately 3 miles" (p.4) vs 2.0 miles elsewhere; combustor "dry low-NOx" (p.342) vs water injection with standard combustors (p.13, p.249, p.272; water balance shows NOx water, so water injection is more credible); AFC "submitted October 2001" (p.15) vs filed 7 Oct 2002; backup well 140 AF vs calc about 175 AF; STG enclosure 57 ft (AFC) vs about 25 ft (staff); transformer arrangement (three-winding shared vs dedicated 13.8/115 kV per generator).
- **Mariposa:** text startup limits 14.2 / 17.3 / 1.4 lb vs per-event 14.1 lb CO and 1.1 lb POC (17.3 and 1.4 are hourly); Appendix arithmetic 18.79 lb CO / 1.60 lb POC vs proposed 14.1 / 1.1; shutdown values (3.2 / 2.7 / 0.12 lb are 15-minute limits; manufacturer 8-minute values 2.7 / 2.4 / 0.047 lb); Appendix footnote says 2.5 ppm reflects DLN (contradicts the chosen PC); POC cost-effectiveness $8,822/ton (text) vs $13,339/ton (worksheet); NOx 45.9 vs 45.6 tpy and CO 27.3 vs 27.2; daily 1,130 / 949 / 97 lb (Table 12) vs 1,100 / 934 / 95 lb (condition 19); commissioning PM10/SOx 17.6 vs 20 lb/day, and 0.91/2.5 vs 1.35/2.2 lb/hr; heat rate 8,591 vs 8,566 Btu/kWh; PDOC 2.5 lb/hr PM10 replaced by an annual limit 2.53 tpy lower; HRA memo dated 2009 vs 2010; minor typos (e.g. SO₂ footnote 0.034 for 0.34). Trust the permit conditions (the FDOC lowered some limits after comments).
- **Orange Grove:** petition cites "Title 22 Section 1769" — CEC siting rules are Title 20 (§1701 et seq., PICO p.9); condition 56(o) cross-reference error; duplicate conditions.
- **La Luz:** uncontrolled CO 40 ppm in calculations (34 ppm max + 17.65% margin) vs 110 ppm on the guarantee sheet vs 7–34 ppm in decks — uncontrolled CO depends on conditions; ammonia tank 6,000 vs 4,962 gal; CO₂ factor 53.02 vs 53.06 kg/MMBtu.
- **LM6000 rating differs by condition, not error:** 43,850 kW ISO; 42 MW permitted at La Luz; 39,191 kW guaranteed at 90 °F and 5,100 ft; 48.5–50 MW in California.
- **SCR temperature framing:** La Luz "800–1,000 °F typical" vs Mariposa "standard catalysts best at 600–700 °F; high-temperature catalysts <90% above 800 °F". Both true: simple-cycle plants use high-temperature formulations.
- **Ramp rate:** >12 MW/min (plant) vs up to 25 MW/min (general footnote).
- **GWP vintages:** 21/310 (Mariposa) vs 25/298 (La Luz).
- **Dated content:** Pico (2003) Cal-ISO protocols, NERC 1996–2000 data, GTW 2000–2002 ratings, "typical baseload ~35%"; Mariposa (2010) EMx/XONON status, PF availability, 2003/2009-dollar costs, CEC 600 h / 200 starts statistic from the Pastoria case; Orange Grove PTO snapshot (Oct 2021 expiry); La Luz Unit 2 TBD — current build status unknown.
- **Inference:** Mariposa's offsets came from Owens Corning furnace modifications in Santa Clara; Pico's noise survey names an Owens Corning plant next to its site — probably the same facility, not stated.

## Sources

- California Energy Commission, Staff Assessment, Pico Power Project (02-AFC-3), Part 1, March 2003.
- BAAQMD, Final Determination of Compliance, Mariposa Energy Project, Application 20737, November 2010.
- Mariposa Energy LLC, Response to Public Comments on the PDOC, 19 Oct 2010 (CEC docket 09-AFC-3, TN 58850, docketed 25 Oct 2010).
- Orange Grove Energy, L.P., Petition for Minor Amendments, CEC 08-AFC-04C, TN 239305, with San Diego APCD Permits to Operate, 11–13 Aug 2021.
- NMED, Title V Renewal Application P-263 (NSR 5041-M1), PNM La Luz Energy Center, Trinity Consultants, Feb 2022 (incl. GE LM6000 brochure, guarantee sheet and performance decks).
- GridLab / Energy Futures Group / Halcyon, "Gas Turbine Costs Report", Sep 2025.
- Pipeline & Gas Journal, "Dash for small gas turbines set to impact data center costs", Sep 2026.
- Greengas Turbines blog, aeroderivative vs heavy-duty, 2026 (citing Siemens on Bristow).
- GE Vernova TM2500 product web page (undated).
- GE Vernova aeroderivative repair and maintenance page (accessed 11/2026).
