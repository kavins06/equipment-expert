---
id: concepts/cycles-and-steam-side
title: Cycles and the steam side - simple, combined, cogeneration, other cycles, HRSG, steam turbine, condenser, cooling
type: concept
covers: [simple cycle, combined cycle, topping cycle, bottoming cycle, Brayton, Rankine, 1x1, 2x1, single-shaft combined cycle, multi-shaft, bypass stack, phased construction, repowering, duct firing, supplementary firing, cogeneration, CHP, recuperation, intercooling, reheat sequential combustion, steam injection, STIG, humid air turbine, HRSG, economizer, evaporator, drum, superheater, reheater, 2PNRH, 3PRH, once-through HRSG, OTSG, flow-accelerated corrosion, layup, steam turbine, last-stage blades, extraction, water induction, overspeed, condenser vacuum, CDVD, cooling tower, once-through cooling, air-cooled condenser, water balance, water chemistry, combined-cycle start times, minimum load, combined-cycle scope, used HRSG]
as_of: 2026-11
related: [concepts/plant-basics, concepts/gas-turbine-principles, concepts/ratings-and-performance, concepts/emissions, concepts/site-fit, concepts/packages-and-scope, concepts/maintenance-and-life, cases/us-peaker-and-cc-plants, cases/engineering-failure-cases, models/ge-heavy-duty, models/ge-lm6000, models/ge-lms100, models/siemens-industrial, data/rules-of-thumb]
---

# Cycles and the steam side

## Key facts

- **Same engine, two plants.** GE LM6000PF+ SPRINT: 56.9 MW at 41.0% in simple cycle vs 75.8 MW at 54.9% in a 1x1 combined cycle, net ISO (GE factsheet 09/2025, cited by Green Gas Turbines, 12/2025) [OEM]. About +19 MW (+33%) from the same fuel; efficiency differs by about 14 points.
- **Simple cycle wastes most fuel energy as hot exhaust** (LM6000 exhaust about 440-500 °C) but starts in about 5 min, needs no steam system and little water, and costs less. It suits peakers, renewables backup and data-center bridge power.
- **Combined cycle = Brayton topping + Rankine bottoming.** Exhaust feeds an HRSG; its steam drives a steam turbine and second generator. In a CC about 2/3 of capacity is GT and 1/3 steam turbine (GE for DOE/NETL, NGGT Systems Study, 12/2001, p.14) [gov]. Two SGT-800s (62 MW each, 124 MW together) in a 2x1 give 182 MW at 60.6% gross: about 58 MW, roughly a third, from the steam side (Siemens Energy CC technical data, 2025, p.6) [OEM].
- **Exhaust temperature sets the HRSG.** Aeros (414-500 °C exhaust; rounded, the aero-to-frame band is about 410-680 °C) pair with 2-pressure non-reheat (2PNRH) at about 900 psia / 62 bar. F/H frames (599-680 °C) use 3-pressure reheat (3PRH) at about 2,400-2,685 psia (165-185 bar) and 585-600 °C (GE 2017 catalog appendix, 12/2016; Siemens Energy CC data, 2025) [OEM-old/OEM].
- **High simple-cycle efficiency means a small CC gain.** The intercooled LMS100 (43.9% SC) has only 414-419 °C exhaust, so its 1x1 CC reaches only 51.4/52.0%, below the hot-exhaust SGT-800 and the TM2500 DLE in CC (GE Vernova catalog GEA35421, 10/2025, p.56, p.76-77) [OEM].
- **CC efficiency records are time-stamped OEM claims:** 62.22% at Bouchain (EDF, 9HA.01; GE 2016) [OEM-old]; 63.62% at Joetsu Unit 1, Japan, 8 Dec 2022, 572 MW, TIT 1,650 °C (via Guinness, cited in KTH thesis, 10/2023, p.14-15) [independent]; Siemens HL "exceeding 64%" gross (Siemens Energy CC data, 2025, p.13-14) [OEM].
- **The steam side adds start time.** LM6000 alone about 5 min; CC hot start 30 min (1x1) and 40 min (2x1) (GE Vernova catalog, 10/2025, p.57, p.76-77) [OEM]. UK CC cold starts averaged about 215 min, 3.5x the hot start (UKERC/ETI GT review, 09/2016, p.32) [independent].
- **2x1 halves plant minimum load:** GE 9HA 1x1 33% vs 2x1 15%, because one GT can shut down (GE Vernova catalog, 10/2025, p.75) [OEM].
- **Duct firing trades efficiency for MW.** Pico (2 x LM6000PC Sprint, 2x1): 122 MW at 48.4% LHV unfired vs 147 MW at 45.7% with duct firing (Pico Staff Assessment, CEC, 03/2003, p.13, p.342) [permit].
- **Cogeneration** uses exhaust heat directly as steam or hot water: gas turbine cogeneration up to 84% of fuel energy used (EPA AP-42 §3.1, 04/2000, p.2) [gov]. Only works with a year-round heat user next door.
- **Condenser vacuum drives steam-turbine output.** Water-cooled condenser pressure 0.034-0.051 bar at ISO (UKERC, 09/2016, p.28) [independent]; +1 °C cooling-water temperature raises condenser pressure about 0.59 kPa (KTH thesis, 10/2023, p.15) [independent].
- **Cooling is the big water user.** Pico averages 655 gpm reclaimed water; the tower evaporates 364 gpm and blows down 182 gpm; peak 1,260 gpm; HRSG makeup only 11-17 gpm (Pico Staff Assessment, CEC, 03/2003, p.162) [permit].
- **Flow-accelerated corrosion is "the No. 1 problem in HRSGs"** (COMBINED CYCLE Journal No. 53, 2Q/2017, p.3) [trade-press]. A remote-field probe found 60-65% wall loss near an upper header (CCJ No. 81, 2025, p.77) [trade-press].
- **HRSG pressure parts have a typical engineering life of 25-30 years; cycling consumes it faster.** An HRSG needs a review after a GT upgrade because exhaust temperature and flow change (GE Vernova catalog, 10/2025, p.30) [OEM].
- **Schedule:** about 3 months for a TM2500 vs 18-24 months for a heavy-duty GT plant and 36-48 months for a CC plant (GE Vernova TM2500 DLE brochure GEA31885B, 03/2025, p.4) [OEM]. Phased build: GTs first (1-2 years), HRSG and ST 6-12 months later (NETL Gas Turbine Handbook ch.1.1, c.2006, p.60) [gov].
- **Steam turbines dominate steam-plant outages.** Up to 70% of planned outages at conventional steam plants involve turbine work; blade failures are "the single greatest threat" (EPRI steam turbine-generator research catalog 3002011414, 06/2017, p.17, p.65) [independent].

## How it works

### Simple cycle

- The GT works alone: air through filters, fuel burns, turbine spins the generator, exhaust goes up the stack.
- Energy flow for an LM6000PF+ SPRINT: fuel 100 -> electricity about 41, hot exhaust and losses about 59 (course synthesis from GE 09/2025 rating) [course-synthesis].
- Advantages: fast start (no HRSG or steam turbine to warm up), compact, little or no cooling water, less equipment per MW, short build. Typical buyers: peakers, wind/solar backup, data-center bridge power (Mariposa FDOC, BAAQMD, 11/2010, p.10) [permit].
- A typical US simple-cycle peaker contains: GT generator, water-injection skid, SPRINT skid, inlet filter house, SCR with ammonia injection grid, oxidation catalyst, stack with test ports, aqueous ammonia tank, CEMS shelter with DAHS, fuel flowmeter, fin-fan lube coolers, air compressors, water and wastewater tanks, SF6 breakers, diesel fire pump, and sometimes a black-start engine and an inlet chiller with its own cooling tower (La Luz Title V application, NMED/PNM, 02/2022, p.26, p.53-55; Orange Grove petition, CEC, 08/2021, p.35, p.52-56) [permit]. Scope detail: [packages-and-scope](packages-and-scope.md).

### Combined cycle

- **Topping cycle:** the GT (open Brayton) uses the hottest energy first. **Bottoming cycle:** HRSG + steam turbine (Rankine) uses what is left. "One fuel, used twice."
- **Why it works:** GT exhaust above 500 °C (about 930 °F) is still high-grade energy (high exergy) that can do useful work. Splitting the plant lets the topping cycle be optimised for the highest firing temperature and the bottoming cycle for recovering heat at lower temperature (engineering reference guide, supplied 11/2026) [general-practice].
- **Energy vs power split:** KTH says the GT converts about 40% of the energy and the HRSG captures 60%; that is an energy-flow simplification, not a power split. The power split is about 2/3 GT, 1/3 ST (NGGT 12/2001 p.14; KTH thesis 10/2023 p.14) [gov/independent].
- **Aero vs frame in CC.** Aeros have higher SC efficiency mainly from higher pressure ratio (up to 42 vs 12-24), but cooler exhaust (about 450 °C vs about 630 °C), so their CC efficiency is usually lower (UKERC, 09/2016, p.10, p.30) [independent]. Textbook ranges: aeros 50-53% CC vs frames 55-58% CC (engineering reference guide, 11/2026) [general-practice]; current OEM figures are higher (see Figures).
- **Efficiency trend:** 58-60% "now typical" (NETL Handbook, c.2006, p.60); 62% (UKERC, 2016, p.6); 63.62% record (2022). UKERC's forecast "toward 65% by early 2020s" was a 2016 vendor projection [independent].
- **Configurations:**
  - **1x1** ("one-by-one"): one GT, one HRSG, one ST.
  - **2x1**: two GTs, each with its own HRSG, feeding one larger ST. Commonly 2 GTs per ST, sometimes up to 4 (NETL Handbook, c.2006, p.56, p.60) [gov].
  - A 2+1 is slightly more efficient than a 1+1 (larger ST) and runs at lower minimum load by shutting one GT (UKERC, 09/2016, p.28) [independent].
  - **Single-shaft CC ("1S")**: GT and ST on one generator. Smallest footprint and highest MW/m², lower $/kW than multi-shaft, longer build than SC. **Multi-shaft CC**: redundancy, phased construction, large steam extractions, higher capex and $/kW (GE Vernova catalog, 10/2025, p.14-15; Siemens GT portfolio, 2019, p.21, p.25) [OEM/OEM-old].
- **Bypass stacks or flapper valves** let the GT run without the steam cycle, at the cost of leakage and maintenance (NETL Handbook, c.2006, p.60; UKERC, 09/2016, p.25) [gov/independent].
- **Phased construction:** GTs first (1-2 years), HRSG and ST 6-12 months later; a CC takes 2-3 years vs 4-5 years for a steam plant (NETL Handbook, c.2006, p.60-61) [gov]. Some data-center buyers leave space to add the steam side later.
- **Repowering:** Peterhead went from 38% to 50-55% with NOx down 85%; parallel repowering costs $300-500/kW with 1.5-2 months of downtime; Helsingborg's SGT-800 raised Västhamn from 64 to 126 MWe (NETL Handbook, c.2006, p.36, p.56, p.67) [gov].
- **Running hours decide.** CC pays off at many hours (fuel savings); SC wins at a few hundred hours or where minute-scale starts are needed. Mariposa's applicant compared a Siemens FP10 fast-start CC (259 MW) at about 8,000 Btu/kWh at about 75% load vs 8,566 Btu/kWh for the SC peaker (about 6% better), but incremental capital about $234 M vs $185 M (+$49 M) (Mariposa response to comments, applicant, CEC docket 09-AFC-3, 10/2010, p.2-3) [permit; applicant claim].

### Duct firing (supplementary firing)

- Burners in the HRSG inlet add heat to make more steam on demand. They replace output lost on hot days and support load following (Pico Staff Assessment, CEC, 03/2003, p.343-344) [permit].
- Pico: 122 -> 147 MW, efficiency 48.4% -> 45.7% LHV; fuel 859 MMBtu/hr LHV unfired vs 1,100 MMBtu/hr fired; STG gives 47 MW with duct firing (Pico, p.13, p.342) [permit].
- Duct firing raises heat rejection and therefore cooling-tower plumes (Pico plume model: 18.5% of hours with duct firing vs 5.5% without) [permit, inference from numbers].
- Duct burner elements and flame stabilisers deteriorate and sag; plan annual inspections by experienced people (CCJ No. 81, 2025, p.78) [trade-press].
- Duct firing adds flexibility but lowers power-only efficiency (UKERC, 09/2016, p.9-10) [independent].

### Cogeneration (CHP)

- The HRSG makes steam or hot water for a factory, refinery, hospital or district-heating network; a steam turbine can also extract steam partway through.
- EPA thermal-efficiency ranges: simple cycle 15-42%; regenerative about 35%; cogeneration up to 84%; combined cycle 38-60% (EPA AP-42 §3.1, 04/2000, p.2) [gov]. BC report (LHV): CT drivers 20-40%; CC 40-60%; cogeneration above 90% (SNC-Lavalin for BC Ministry of Environment, 03/2013, p.12-13) [gov].
- Applications share: about 20% of LM6000 units by count were in cogeneration and more than 15% in CC, with simple cycle the majority (GE LM6000 Engine Session deck, 2010, p.5) [OEM-old].

### Other cycles seen in brochures

| Cycle | How it works | Examples and figures | Source | Label |
|---|---|---|---|---|
| Recuperated (regenerative) | Exhaust heat preheats compressor discharge air; less fuel to reach firing temperature. Helps SC, hurts CC | Capstone 200 kW at 33%; Solar Mercury 50 4.6 MW, 38.5%, PR 10, 4-7 points above non-recuperated siblings | UKERC, 09/2016, p.17-18 | [independent] |
| Intercooled-recuperated | Both | RR WR21 about 25 MW, 42%; 50%-load efficiency equal to full load; about 80% of it at 20% load | UKERC, 09/2016, p.18-19 | [independent] |
| Intercooled | Air cooled between LP and HP compressors; less compression work, higher pressure ratio (>40:1), colder cooling air | GE LMS100 (PR 42.5 in UKERC; 44.6 in GE 2025); A-frame air-to-air intercooler for water-scarce sites | UKERC p.13-15; engineering reference guide 11/2026 | [independent]/[general-practice] |
| Intercooling in CC (paradox) | Colder combustor inlet air needs more fuel | KTH model: combustor inlet 475.8 -> 339.1 °C, net output 443.61 -> 480.75 MW, but efficiency fell 56.34% -> 53.79% (fuel 15.78 -> 17.91 kg/s) | KTH thesis, 10/2023, p.36-37 | [independent] |
| Reheat / sequential combustion | Fuel burned again partway through the turbine | Ansaldo GT24/GT26, the only commercial example; PR 35, about 2x comparable single-combustor units; holds 93% of full-load efficiency at 50% load; minimum load 10% SC / 15% CC. NETL lists GT24 187.7 MW / 36.9% and GT26 281 MW / 38.3% at PR 32 | UKERC p.13, p.31-32; NETL Handbook c.2006 p.7 | [independent]/[gov] |
| Steam injection / STIG | Steam into the combustor adds mass flow and cuts NOx | Most GTs accept steam ≈5% of compressor air for about +17.5% power, limited by surge margin. Siemens 501-KH5 STIG 41.9% vs 30.6% without steam | UKERC, 09/2016, p.16 | [independent] |
| Water injection + regeneration | Regenerator preheats air; water adds mass flow through the power turbine | boosts net shaft output | engineering reference guide, 11/2026 | [general-practice] |
| Humid air turbine (HAT/AHAT) | Saturator evaporates water using low-grade heat | Heat rate flat to 60% load, +35% at 20% load (vs +70% for CC). Hitachi 40 MW demo (2013): hot/cold starts 30/60 min vs 60/180 for CC; ramp 8.3-10%/min vs 5%. MHPS Smart AHAT (H-50) 57 -> 70 MW and 37.8% -> 45% | UKERC, 09/2016, p.16, p.19-20 | [independent] |
| SPRINT spray intercooling | Water sprayed at the LM6000 inlet and between LPC and HPC | +10-40% power (NGGT 12/2001 p.23); details in [ratings-and-performance](ratings-and-performance.md#inlet-cooling-and-power-augmentation) | NGGT Systems Study | [gov] |
| Oxy-fuel / semi-closed CO2 (NET Power) | Mentioned only briefly in inputs | n/a | UKERC, 09/2016, p.20 | [independent] |

### Inside the HRSG

- A large box of tube banks. Exhaust flows outside the tubes; water and steam flow inside.
- **Gas path from hot end to cold end:** superheater (and reheater) -> evaporator with steam drum -> economiser. **Water path:** enters the economiser at the cold end, boils in the evaporator (drum separates steam from water), then superheats at the hot end.
- **Modelled temperatures:** exhaust 642.8 °C into the HRSG, stack 106 °C (KTH thesis, 10/2023, p.24) [independent].
- **Catalysts sit where temperature suits them:** conventional SCR 315-400 °C between tube banks (BC report, 03/2013, p.19) [gov]; traditional window 200-425 °C, easy inside an HRSG, harder in simple cycle; "hot" zeolite catalysts work up to about 580 °C (UKERC, 09/2016, p.22-23) [independent]. Canonical: [emissions](emissions.md).
- **Pressure levels and codes:** 2PNRH = two pressures, no reheat; 3PRH = three pressures with reheat. Large modern units use 3 pressures with reheat (UKERC, 09/2016, p.9) [independent].
- **Types** (GE Vernova catalog, 10/2025, p.63) [OEM]:
  - Horizontal drum: "most popular"; horizontal gas flow, vertical tubes, natural circulation.
  - Horizontal once-through (OT): no HP drum; more flexibility, efficiency and daily cycling; variable feedwater flow; higher HP pressure; needs only a 3% condensate polisher vs a typical 50%; 2.5M operating hours of OT experience.
  - Vertical drum: vertical gas flow across horizontal tubes; small sites and heavy fuel oil.
  - Single-row harp front end: "three times less stress than conventional multi-row harps" (vendor claim).
  - Options: supplementary firing, SCR and CO catalysts, noise abatement, exhaust bypass. Prefabrication levels: harp bundle, modules, C-frame, fully assembled.
  - GE claims more than 1,300 HRSGs installed and 100+ years of boiler experience [OEM].
- **Once-through steam generator (OTSG) example:** Pasadena GT-5, LM6000PG SPRINT + OTSG, 71 MW: 53 MW in 10 minutes, full CC output within 2 hours; range 18-53 MW SC and 19-71 MW CC; the OTSG can run dry and an OTSG trip does not take down the GT; challenges were dissolved O2 at startup and a 2-ppm NOx limit (CCJ No. 53, 2Q/2017, p.66-67) [trade-press].

### HRSG reliability and inspection

- **GT upgrades change the HRSG.** Low-load turndown lowers exhaust mass flow and raises exhaust temperature, affecting attemperator capability, superheat, temperature differences between bundles, and cold-end flow (steaming economiser) (CCJ No. 53, 2Q/2017, p.3) [trade-press].
- **Current concerns (European HRSG Forum 2024):** creep and fatigue in superheaters and reheaters; FAC and under-deposit corrosion in economisers and evaporators; attemperators and valves (CCJ No. 81, 2025, p.76, p.81) [trade-press].
- **Inspection technology:** a remote-field electromagnetic probe enters tubes through the header via a 203-mm hole; a crew can inspect every tube in a header in 3-4 shifts; a "Claw" tool inspects tube-to-header welds (CCJ No. 81, 2025, p.77) [trade-press].
- **Failure analysis** needs a metallurgist who understands how the plant was run, e.g., why fatigue started at a weld toe under the operating conditions of the time (CCJ No. 81, 2025, p.76) [trade-press].
- **Layup:** electrically heating the downcomers keeps HP drum pressure up during long wet layup, avoiding cold-start fatigue, air intrusion and pitting (CCJ No. 81, 2025, p.75, p.80) [trade-press]. Wet steel left unprotected corrodes quickly.
- **Re-rate (Vogt Power):** current ASME stress values for Grade 91 are much lower than 20 years ago, so reused parts may need thicker headers (Grade 92 is an alternative); use Grade 11 for replacement IP and LP evaporators to resist FAC; serpentine economiser return bends are a common failure point; use strongbacks when uprighting harps; a shop hydro counts as a Code hydro only if the Authorized Inspector witnesses it (CCJ No. 81, 2025, p.82-83) [trade-press].
- **Services:** PressureWave+ explosive cleaning takes about half the time of conventional cleaning, no scaffolding; pressure-part replacement can give up to 25 years of extended life (GE Vernova catalog, 10/2025, p.30) [OEM].
- **Stack case:** Grain (UK) stack folded at the 42-m level in Storm Eunice (2022), damaging safety-valve nozzles, deforming the LP drum and requiring new downcomers; back in service August 2023 (CCJ No. 81, 2025, p.78-79) [trade-press]. See [engineering-failure-cases](../cases/engineering-failure-cases.md).

### The steam turbine

- Steam expands through many blade rows, losing pressure and temperature. Larger machines split into HP, IP and LP sections. Steam volume grows as it expands, so last-stage blades are large: up to 48 in (50 Hz) and 50 in (60 Hz) on GE machines, delivering 10% or more of total ST output (GE Vernova catalog, 10/2025, p.61) [OEM].
- **GE product lines** (GE Vernova catalog, 10/2025, p.62; p.78 ranges differ, see Conflicts) [OEM]:

| Model | Type | Steam conditions | Output |
|---|---|---|---|
| STF-A200 | Non-reheat, single casing, axial exhaust, can be frame-mounted | 140 bar, 565 °C | 50-250 MW |
| STF-D200 | Non-reheat, two casings, dual LP flow | 140 bar, 565 °C | 150-400 MW |
| STF-A650 | Reheat, axial exhaust | 185 bar, 600/600 °C | 100-300 MW |
| STF-D600 | Reheat, side or down exhaust | 180 bar, 600/600 °C | 150-700 MW |
| STF-D650 | Reheat | 220 bar, 600/620 °C | 150-700 MW |

- Design features: high-reaction 3-D blading; welded and monobloc rotors; single bearing between sections; shrink-ring construction; brush seals and abradable coatings; axial or side exhaust for a lower centreline (down exhaust where space is tight); extractions for process steam, district heating or carbon capture (GE Vernova catalog, 10/2025, p.61) [OEM].
- GE claims its steam turbines equip about 40% of world CC steam-turbine capacity: more than 1,200 CC STs in 80+ countries, over 195 GW, and can be "installed and operational in eight months or less" [vendor-claim].
- **Maintenance intervals extended** from 3 to 6 years, or from 25k to 50k EOH; Opflex ST Agility cuts start time by 0.5-1 h; heat conservation gives up to 57% shorter starts and up to $9,000 fuel saved per start (GE Vernova catalog, 10/2025, p.26-27) [vendor-claim].
- **STGs supply more than one-third of CC generation** (EPRI catalog, 06/2017, p.236) [independent].
- **Generator layout:** matching generator lead direction (up or down) to an axial or side-exhaust ST lowers the foundation centreline, shrinking the turbine building and crane hook height, "up to $12 million" in civil savings (engineering reference guide, 11/2026) [unverified].

### Steam turbine damage mechanisms (what a buyer's engineer checks)

Source for this list: EPRI steam turbine-generator research catalog 3002011414, 06/2017 [independent], unless stated.

- **Scale:** up to 70% of planned outages at conventional steam plants involve turbine work (p.17, p.24). In 2013, coal steam plants averaged 42 years old and oil/gas steam plants 46 years (p.17).
- **Blade failures** are the single greatest threat (p.65). EPRI's reference *Turbine Steam Path Damage: Theory and Practice* (TR-108943, 1999) covers solid-particle erosion, corrosion and liquid-droplet erosion (p.67-69).
- **Corrosion fatigue in the phase transition zone:** LP blades and discs pit where steam first condenses; pits grow into fatigue cracks; a maximum allowable pit size can be set to schedule replacement (p.55-56).
- **Minimum-load operation:** lower reheat temperature can shift the Wilson line (where condensation starts), causing erosion in areas once thought immune; heat-rate loss is unavoidable; chemistry no worse than at full load (p.45-46).
- **SCC of LP disc attachments:** increasing in straddle-mount attachments; phased-array UT is the only practical way to inspect without removing blades; radial-axial cracks in L-2/L-3 steeples can be missed by standard UT (p.193, p.197).
- **Water induction:** water or cold steam entering a hot turbine through connected pipes or drains causes warping, rubs and thrust-bearing failures; CC STGs reported significantly bowed rotors from water ingress; turbine water induction protection must be tested regularly (p.42, p.234).
- **Overspeed:** the main historical cause is stop valves and actuators failing to close fully; better trip logic does not help if valve maintenance is inadequate; mechanical trip testing can itself cause overspeed by human error (p.128).
- **Valve stem binding:** magnetite builds up in three layers (average total 119, 246 and 621 µm on three stems) until stems stick; in-situ cleaning with 6%/3% hydroxyacetic-formic acid at 200 °F removes about 80% in 5 hours (p.134).
- **Casings and valve bodies:** cracks "sometimes well in excess of a foot" seldom propagate to failure, because crack driving force approaches zero at about 0.8 of wall thickness (p.179, p.208).
- **Rotors:** the 1974 Gallatin rotor failure started US boresonic programs; near-bore inclusions link by creep and grow by creep-fatigue; disc rims are among the most stressed areas (p.210, p.212).
- **Bearings and oil:** turbines have coasted down with no oil, wrecking bearings and steam path; test backup oil systems (p.43). Two CC plants using Group II base-stock oil lost demulsibility, each bought about 14,000 gal of new oil and both failed again within six months; adding as little as 5% Group I oil restored demulsibility in lab tests (p.114-115). More than a dozen fluid-film bearing damage categories exist (p.117).
- **Turning gear:** cycling units use it far more than designed; inspect and rebuild more often (p.37).
- **Cycling damage in CC STGs:** sites first reported "minimal" impact; when pressed, admitted damage to HRSGs, attemperators, generators, control valves, blade erosion and bowed rotors (p.233-236).
- **Torsional vibration:** grid disturbances and negative-sequence currents excite shaft modes, especially near twice grid frequency; most vulnerable are LP blades in four-pole machines, shaft keyways, radial holes and fillets, and generator retaining-ring shrink fits; insurers now require torsional testing and monitoring; "hybrid" trains from rotor replacements need torsional testing at startup (p.161-163, p.173).
- **Blade monitoring:** tip time-of-arrival sensors; change in blade lean is the most sensitive crack indicator, tip clearance a poor one; demonstrated on the last LP stage of a 425-MW unit (p.57, p.63).
- **Startup warming (vendor):** an ARNOLD/EPRI shell-warming system reportedly cut startup times by up to 75% in one study and startup parasitic load from 200 kW to 50 kW (CCJ No. 81, 2025, p.80) [vendor-claim].

### The condenser and vacuum

- A surface condenser under (or beside) the ST exhaust: thousands of tubes carry cooling water; exhaust steam condenses on them. Condensing shrinks the steam enormously and pulls a deep vacuum, about 0.03-0.05 bar at ISO with water cooling (UKERC, 09/2016, p.28) [independent]. That vacuum lets the last stages extract more work.
- Warmer cooling water weakens the vacuum and cuts ST MW: +1 °C ≈ +0.59 kPa condenser pressure (KTH thesis, 10/2023, p.15) [independent]. A steam plant, like a GT, does better on cool days.
- GE Vernova catalog CC ratings assume a once-through condenser at 1.2 inHg (GE Vernova catalog, 10/2025, p.75) [OEM]; a Siemens 2015-era catalog assumed 50 mbar (Siemens GT catalog, c.2015-16, p.5) [OEM-old].
- **Design goals:** high overall heat-transfer coefficient, no condensate subcooling, low dissolved oxygen, resistance to tube vibration and steam impingement erosion (engineering reference guide, 11/2026) [general-practice].
- **GE condenser line** (GE Vernova catalog, 10/2025, p.64) [OEM]: deaerating surface condensers for once-through or cooling-tower heat rejection; must accept full-flow desuperheated steam bypass; cylindrical shell up to about 50 MWe ST output with 5-14 m tubes; rectangular shell from 50 MWe up, tubes up to 18 m; standard bundles of 870-7,300 tubes; can be floor-mounted (axial or lateral).
- **Performance monitoring case (Nueces Bay / Barney Davis):** design curves of condenser pressure vs heat duty and circulating-water temperature became DCS formulas; the deviation between actual and expected vacuum (CDVD) is trended. Repairs moved vacuum from 2.77 to 1.02 in. Hg abs, CDVD from 2.03 to 0.24 in. Hg, vacuum-pump air flow from 90 to under 20 cfm, ST output from 109.4 to 118.3 MW, and CC heat rate from 8,546 to 8,200 Btu/kWh (CCJ No. 53, 2Q/2017, p.12-14) [trade-press].

### Cooling and water

| Option | How | Trade-off |
|---|---|---|
| Wet cooling tower | Cools circulating water by evaporating part of it | Biggest water user; visible plume; Legionella drift risk controlled by drift eliminators and biocide |
| Once-through | River or sea water in, returned slightly warmer | Only where permits allow |
| Air-cooled condenser (ACC) | Fans, no water | Saves water; generally gives up some output on hot days |

- **Pico water balance at 3 cycles of concentration** (Pico Staff Assessment, CEC, 03/2003, p.162) [permit]: annual average reclaimed supply 655 gpm, of which 465 gpm to the tower; tower evaporation 364 gpm; blowdown 182 gpm to sewer. Peak (summer, fully fired): supply 1,260 gpm; evaporation 770 gpm; blowdown 385 gpm. Demineralised water to the CTGs 110 gpm (93 gpm NOx water + 17 gpm SPRINT), all lost up the stack. HRSG makeup 11-17 gpm. Average 0.94 mgd (655 gpm), peak 1.8 mgd (1,260 gpm), about 1,057 acre-feet/yr; backup well limited to 45 days/yr (p.162, p.167).
- California Water Code §13550 requires reclaimed water where available (Pico, p.157) [permit].
- Pico tower is plume-abated to a design point of 35 °F and 85% RH; predicted plumes 18.5% of all hours with duct firing, 5.5% without; CEC trigger 10% of seasonal daylight clear hours (Pico, p.249, p.272) [permit].
- Water supply, discharge and visible plumes can be among the hardest parts of permitting a CC plant. Site-level water questions: [site-fit](site-fit.md).

### Water chemistry

- The steam loop must be extremely pure or it deposits scale and corrodes tubes. A CC plant needs water treatment (demineralisers, chemical dosing) and bleeds blowdown to hold impurities down.
- **FAC:** fast-moving water slowly thins tube walls, especially in economisers and evaporators; it is "the No. 1 problem in HRSGs" even though the solutions are well known (CCJ No. 53, 2Q/2017, p.3) [trade-press]. Inspectors measure wall thickness from inside the tubes.
- **RO pretreatment:** adding reverse osmosis ahead of ion exchange can cut regeneration chemical use 20-fold or more; polyamide membranes tolerate little free chlorine (remove with sodium bisulfite or activated carbon); keep residual sulfite above zero and below 2 mg/L; clean at up to about 60 psi and below 105 °F, acid for scale and metals, alkaline for organics and biofilm (CCJ No. 53, 2Q/2017, p.44-56) [trade-press].
- For a used HRSG, tube-thickness surveys and chemistry logs matter as much as a borescope report does on a turbine.

### The steam side adds time

| Start | Time | Basis | Source | Label |
|---|---|---|---|---|
| LM6000 GT alone | ~5 min | hot start to full power | GE Vernova catalog, 10/2025, p.57 | [OEM] |
| LM6000 CC hot start | 30 min (1x1), 40 min (2x1) | RR hot, purge credit | GE Vernova catalog, 10/2025, p.76-77 | [OEM] |
| LMS100 CC hot start | 30 min (1x1 and 2x1) | | GE LMS100 factsheet GEA35742, 09/2025 | [OEM] |
| HA-class CC hot start | under 30 min | RR hot | GE Vernova catalog, 10/2025, p.75 | [OEM] |
| CC hot starts (generic) | 30-70 min, roughly halved from early plants | | UKERC, 09/2016, p.6, p.32 | [independent] |
| UK CC cold start | ~215 min average, 3.5x hot start | | UKERC, 09/2016, p.32 | [independent] |
| Fast-start CC permit limits | 30 min (Blythe II, with auxiliary boiler) to 60 min, or 3 h for cold starts (El Segundo, Lodi, Carlsbad) | permit limits | Mariposa response to comments, 10/2010, p.2-3 | [permit] |
| Siemens hot restart within 12 h | >40% less CO, about 35% shorter startup | | CCJ No. 53, 2Q/2017, p.58 | [trade-press] |

- Start definitions: hot after 8 h or less down; warm 8-48 h; cold more than about 48-120 h (UKERC, 09/2016, p.29) [independent].
- Why slow: thick metal (drums, headers, ST casings and rotors) must heat evenly to limit thermal stress. Start-up techniques: hold points (low power, high CO), Benson once-through HRSGs, thinner drums, stack dampers, auxiliary steam (UKERC, 09/2016, p.24) [independent].
- Startup automation cut fuel 54% over 55 starts and 290 load transitions (>$1 million/yr) at one site and 26% over 50 starts ($250,000/yr) at another; model-based control can cut steam-temperature variation and spray-valve movement by up to 50% (CCJ No. 53, 2Q/2017, p.64-65) [trade-press].

### The extra scope

- A CC offer must add: HRSG(s), steam turbine and its generator, condenser, cooling tower or ACC, water treatment, feed and condensate pumps, piping, valves and controls.
- **Pico example** (Pico Staff Assessment, CEC, 03/2003) [permit]: each HRSG 53 ft tall and 40 ft long; stacks 95 ft; cooling tower 62 ft tall and 126 ft long (3-cell mechanical-draft, plume-abated); CTGs 35 ft; sound walls 8-25 ft (p.231). Redundancy: 2 x 100% HRSG feedwater pumps per HRSG, 3 x 50% condensate pumps, 3 x 50% circulating-water pumps, 2 x 100% closed-cycle cooling pumps and heat exchangers (p.349-350). Two multi-pressure HRSGs with duct burners, one 2-pressure reheat condensing STG, deaerating surface condenser (p.13-14, p.341-342). $155-165 M capital for 122 MW (2003); peak 206 construction jobs over 18-20 months; 15 operations staff; 30-year life (p.4, p.15). Treat cost as scale, not a current price; prices in [data/prices](../data/prices.md).
- **GE scope ladder:** Equipment Only (GE guarantees equipment performance); Engineered Equipment Package (GT + ST + generator + HRSG + controls + condenser; GE guarantees CC performance, operability and near-field acoustics); Turnkey (adds plant emissions, far-field acoustics and commercial operation date) (GE Vernova catalog, 10/2025, p.14-15) [OEM]. Canonical: [packages-and-scope](packages-and-scope.md).
- **Cost structure (dated):** per-kW CC costs level off above about 400 MW; an F-class 2+1 (2011 basis) cost $685/kW total plant, of which the GT was $214/kW; fixed plus variable O&M about $37-38/kW-yr (UKERC, 09/2016, p.6, p.36) [independent]. Current prices: [data/prices](../data/prices.md).

### Plant-integration lessons

- **Green Country (3 x 1x1 F-class):** lost about 20 MW of its 795-MW contract capacity to degradation; added OpFlex peak fire and AutoTune plus more duct firing (projected up to 3 MW per unit) after checking HRSG metal limits, pressure drop, attemperator and relief-valve capacity; capacity test 801 MW (CCJ No. 53, 2Q/2017, p.20-21) [trade-press]. OpFlex peak fire adds an HGP maintenance-factor penalty; AutoTune cold-day output does not (p.20).
- **Athens (1x1 G-class):** 100-ft drum-level legs with uneven heat tracing caused a 7.2-in. level deviation at 30 °F and forced outages; one DCS-controlled contactor for all tracing held deviation within ±1 in. (CCJ No. 53, p.16-19) [trade-press].
- **Silverhawk (2x1 501FD, 520 MW summer peak):** repeated cold-reheat tee cracks from feedwater leaking past an attemperator block valve; see [engineering-failure-cases](../cases/engineering-failure-cases.md).

## Figures

### Simple vs combined cycle for the same engines (net unless stated; canonical ratings in model files)

| Plant | SC | 1x1 CC | 2x1 CC | Basis | Date | Source | Label |
|---|---|---|---|---|---|---|---|
| LM6000PF+ SPRINT | 56.9 MW, 41.0% | 75.8 MW, 54.9% | n/a | net ISO | 09/2025 | GE factsheet via Green Gas Turbines | [OEM] |
| LM6000 PF+ Sprint (25 ppm) | 54.0/53.8 MW | 72.2 MW, 55.6/55.7% | 145.6/144.9 MW, 56.0/55.8% | net ISO 50/60 Hz | 10/2025 | GE Vernova catalog, p.76-77 | [OEM] |
| LM6000 DLE (57) | SC net 51/55 MW | 70/74 MW, 55.9% | 140-149 MW, 56.1% | net, 2PNRH | 12/2016 | GE 2017 catalog | [OEM-old] |
| LMS100 PA+ | 112.9/115.8 MW, 43.0/43.9% | 134.6/137.2 MW, 51.4/52.0% | 269.9/274.8 MW, 51.6/52.1% | net ISO, 2PNRH | 09/2025 | GE LMS100 factsheet GEA35742 | [OEM] |
| TM2500 DLE | 34.5/34.4 MW, 39.5/39.9% | 47.9/47.5 MW, 55.0/55.3% | 96.5/95.8 MW, 55.4/55.7% | net ISO | 09/2025 | GE TM2500 factsheet GEA35745 | [OEM] |
| SGT-800 (62 MW) | 62 MW, 41.1% gross (8,759 kJ/kWh) | 89 MW, 59.6% | 182 MW, 60.6% | gross, 3PNRH | 2023; 2025 | SC: Siemens Energy SGT-800 poster 2023; CC: Siemens Energy CC technical data 2025, p.6 | [OEM] |
| SGT-750 | n/a | 53.9 MW, 54.1% | 108.1 MW, 54.3% | gross, 2PNRH | 2025 | Siemens Energy CC technical data, p.5 | [OEM] |
| SGT-A35 GT61 DLE | n/a | 42.6 MW, 52.8% | n/a | gross, 2PNRH | ©2026 | Omterra SGT-A35 page | [OEM] |
| GE 7HA.03 | 430 MW, 43.3% | 640 MW, 63.9% | 1,282 MW, >64.0% | net ISO, 3PRH | 10/2025 | GE Vernova catalog, p.75 | [OEM] |
| GE 9HA.02 | 571 MW, 44.0% | 838 MW, 64.1% | 1,680 MW, 64.3% | net ISO, 3PRH | 10/2025 | GE Vernova catalog, p.75 | [OEM] |
| GE 9E.03 | 132 MW, 34.3% | 205 MW, 53.1% | 412 MW, 53.5% | net ISO, 2PNRH | 10/2025 | GE Vernova catalog, p.75 | [OEM] |
| Siemens SCC6-5000F | n/a | 391 MW, 60.5% | 790 MW, 60.7% | gross, 3PRH | 2025 | Siemens Energy CC technical data, p.9 | [OEM] |
| Siemens SCC5-8000H | n/a | 675 MW, 62.4% | 1,350 MW, 62.4% | gross, 3PRH | 2025 | same, p.12 | [OEM] |
| Siemens SCC5-9000HL | n/a | 880 MW, >64% | 1,760 MW, >64% | gross, 3PRH | 2025 | same, p.14 | [OEM] |
| LM6000PC Sprint 1-on-1 | n/a | 56 MW, 53% LHV | n/a | ISO, GTW rating | 2000-2002 | Pico Staff Assessment, CEC, 03/2003, p.344 | [permit] |
| Pico (2 x LM6000PC Sprint) | n/a | n/a | 122 MW at 48.4% LHV; 147 MW at 45.7% fired | site, full load | 03/2003 | Pico Staff Assessment, p.13, p.342 | [permit] |

### Minimum load and ramp, 1x1 vs 2x1 (GE Vernova catalog, 10/2025, p.75) [OEM]

| Model | 1x1 min load | 2x1 min load | 1x1 ramp MW/min | 2x1 ramp MW/min | 1x1 / 2x1 hot start (min) |
|---|---|---|---|---|---|
| 9HA.02 | 33% | 15% | 88 | 176 | <30 / <30 |
| 9HA.01 | 33% | 15% | 65 | 130 | <30 / <30 |
| 7HA.03 | 26% | 15% | 75 | 150 | <30 / <30 |
| 7F.05 | 46% | 22% | 40 | 80 | 25 / 25 |
| 9E.04 | 46% | 22% | 29 | 58 | 38 / 38 |
| 6B.03 | 41% | 20% | 20 | 40 | 30 / 30 |

Other minimum-load ranges: 38-60% for frame-based CC; 19-42% for aero-based CC; GT26 10% (SC) / 15% (CC) (UKERC, 09/2016, p.32) [independent]. CC ramp: 7-45%/min, typically about 10%/min; aeros in CC 62-88%/min (UKERC, 09/2016, p.32) [independent].

### CC efficiency ladder (assembled, mixed bases)

| Class | CC efficiency | Source | Label |
|---|---|---|---|
| SGT-600 CC | about 50-51% | assembled from Siemens gas turbine portfolio catalog (2019) and Siemens Energy CC technical data (2025) | [course-synthesis] |
| LMS100 CC | about 51-52% | same | [course-synthesis] |
| SGT-A35 CC | 51-53% | same | [course-synthesis] |
| LM6000 DLE CC | about 56% | same | [course-synthesis] |
| SGT-800 CC | 57-61% | same | [course-synthesis] |
| F class | about 60-62% | same | [course-synthesis] |
| H/HL | 62-64%+ | same | [course-synthesis] |
| MHI history | M501DA 51.4%; M501F 52.8%; F3 57.1%; G 58.0%; G1 58.4%; H 60.0% (c.2004) | NETL Handbook, c.2006, p.41 | [gov] |
| 2016 state of the art | 62% CC | UKERC, 09/2016, p.6 | [independent] |
| Records | 62.22% Bouchain 9HA.01, >605 MW, full power <30 min (2016); 63.62% Joetsu (12/2022); HL >64% gross (2025) | GE 2017 catalog; KTH thesis p.14-15; Siemens Energy 2025 | [OEM-old]/[independent]/[OEM] |
| Ilijan (MHI steam-cooled) | 57.8%, 1,285.7 MW net (test) | NETL Handbook, c.2006, p.44 | [gov] |

### HRSG and steam-cycle design points

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| Aero bottoming cycle | 2PNRH, about 900 psia / 62 bar | 12/2016 | GE 2017 catalog appendix | [OEM-old] |
| F/H bottoming cycle | 3PRH, about 2,400-2,685 psia (165-185 bar), 585-600 °C | 12/2016; 2025 | GE 2017 catalog; Siemens Energy CC data | [OEM-old]/[OEM] |
| Modelled 450 MW-class CC (KTH) | air 634.5 kg/s at 25 °C; PR 22; TIT 1,412 °C; fuel 15.78 kg/s (98% CH4, 2% C2H6) at LHV 49.9 MJ/kg = 787.42 MW input; exhaust 642.8 °C into HRSG, stack 106 °C; HP steam 615 °C / 86 bar / 93 kg/s; LP 283 °C / 7 bar / 30 kg/s; ST 61.3 (LP) + 63.33 (HP) MW; net 443.61 MW at 56.34%, heat rate 6,390 MJ/MWh | 10/2023 | KTH thesis, p.24, p.36 | [independent] (steam-side pressures unrepresentative; see Conflicts) |
| Steam cooling (MHI G/H) | about 5 MPa, up to about 600 °C | c.2006 | NETL Handbook, p.42-43 | [gov] |
| HRSG pressure-part life | 25-30 years typical; replacement adds up to 25 years | 10/2025 | GE Vernova catalog, p.30 | [OEM] |
| OT HRSG polisher | 3% condensate polisher vs typical 50% | 10/2025 | GE Vernova catalog, p.63 | [OEM] |
| Condenser pressure | 0.034-0.051 bar (water-cooled, ISO) | 09/2016 | UKERC, p.28 | [independent] |
| Condenser sensitivity | +1 °C cooling water ≈ +0.59 kPa | 10/2023 | KTH thesis, p.15 | [independent] |
| GE CC rating basis | once-through condenser at 1.2 inHg | 10/2025 | GE Vernova catalog, p.75 | [OEM] |
| ST last-stage blades | up to 48 in (50 Hz), 50 in (60 Hz); ≥10% of ST output | 10/2025 | GE Vernova catalog, p.61 | [OEM] |

### Schedules and costs (dated; current prices in data/prices)

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| Build time | TM2500 ~3 months; heavy-duty GT plant 18-24 months; CC plant 36-48 months | 03/2025 | GE TM2500 DLE brochure GEA31885B, p.4 | [OEM] |
| Phased CC | GTs 1-2 years; HRSG + ST 6-12 months later; CC 2-3 years vs steam plant 4-5 years | c.2006 | NETL Handbook, p.60-61 | [gov] |
| Pico capex | $155-165 M for 122 MW | 2003 | Pico Staff Assessment, CEC, p.4 | [permit] |
| Mariposa SC vs fast-start CC | $185 M vs about $234 M (+$49 M); CC about 8,000 vs 8,566 Btu/kWh | 10/2010 | Mariposa response to comments (applicant), p.2-3 | [permit] |
| F-class 2+1 cost | $685/kW total plant; GT $214/kW | 2011 basis | UKERC, 09/2016, p.36 | [independent] |
| CC O&M | about $37-38/kW-yr fixed + variable | 2016 | UKERC, 09/2016, p.36 | [independent] |
| Parallel repowering | $300-500/kW; 1.5-2 months downtime | c.2006 | NETL Handbook, p.67 | [gov] |

## What it means for a deal

- **Check the steam scope line by line.** HRSG, ST and its generator, condenser, cooling system, water treatment, pumps, piping and controls. A combined-cycle price without them is a gas-turbine price.
- **Match the cycle to the buyer.** Data-center bridge power and peakers usually want simple cycle: fast, compact, quick to deliver. Utilities and IPPs running many hours look at CC, or at SC units that can add an HRSG later. That is one reason simple-cycle packages lead the priority models.
- **Compare like with like.** SC and CC efficiency for the same engine differ by about 14 points; Siemens 2025 CC sheets are gross, GE's are net. Check whether MW includes duct firing.
- **Check the fit of used steam-side equipment.** An HRSG is designed for one GT exhaust temperature and flow; even an upgrade to the same GT needs an HRSG review. A used HRSG from a different GT model is a red flag until an engineer confirms it. The pressure code (2PNRH vs 3PRH) tells you what class of plant it was built for.
- **Check life, water and time.** HRSG pressure parts typically last 25-30 years and cycling uses that faster. A buyer without water rights may need an air-cooled condenser (less hot-day output). Every CC option adds months to the schedule (36-48 months for a CC plant) and minutes to every start (30-40 min hot, hours cold).
- **Minimum load and starts.** A 2x1 halves the plant minimum load; a peaking buyer may prefer several SC units instead.

## Traps and red flags

- "Combined-cycle package" that lists only the GT, or a CC MW figure quoted next to a GT-only price.
- CC efficiency quoted for a unit that will run simple cycle.
- MW headline that includes duct firing, quoted with unfired efficiency.
- Used HRSG without tube-thickness/FAC surveys, water-chemistry logs, or layup records (heater, nitrogen); wet layup without protection.
- HRSG or ST rerated with reused Grade 91 parts without a stress check against current ASME values.
- Steam turbine with no last inspection of rotor and blades, no water-induction protection test records, or history of overspeed or stop-valve problems.
- Cooling assumed to be wet tower at a site with no water rights.
- KTH's modelled steam-side numbers (0.3 bar condenser) used as typical.

## Questions to ask

1. Exactly which steam-side items are included: HRSG (pressure code, duct burners, SCR/CO catalyst housings, bypass), ST (model, exhaust direction, last-stage blade length), ST generator, condenser, cooling, water treatment, pumps, piping, DCS?
2. Which GT exhaust temperature and flow was the HRSG designed for? Has the GT been upgraded since?
3. HRSG operating hours, starts (hot/warm/cold) and years in service; FAC and tube-thickness surveys; chemistry logs; any tube leaks or repairs.
4. Steam turbine last major inspection date and findings (rotor, blades, valves); boresonic or phased-array results; any water induction, overspeed or bowed-rotor events.
5. How was the plant laid up and for how long (dry, nitrogen, heated wet layup)?
6. Is the rating quoted gross or net, with or without duct firing, at what condenser pressure and ambient?
7. What cooling does the buyer's site allow (water rights, discharge permits, plume limits)?
8. Start times (hot/warm/cold) and minimum emissions-compliant load for the plant as configured.

## Conflicts and gaps

- **Siemens CC basis:** 2019 catalog CC figures are net; the 2025 sheet is gross. SCC-800 2x1 at the 57 MW rating: 163.1 MW net at 58.6% (2019) vs 164.8 MW gross at 59.1% (2025). The "182 MW" 2x1 is at the 62 MW rating, gross (fact-check log, 11/2026).
- **Siemens 2025 CC sheet errors:** the SCC6-5000F single-GT block (391 MW) is headed "2 x 1"; the SGT-800 1x1 table columns are mislabelled "35 MW / 33 MW rating"; SCC5-4000F 1x1 overview 570 MW is the 385 MW-version figure (329 MW version is 485 MW) (Siemens Energy, "Gas turbines at combined-cycle power plants – Configurations and technical data", ©2025 [OEM]; errors noted in course review).
- **GE steam turbine ranges** differ inside the 10/2025 catalog: p.62 vs p.78 — STF-A650 100-300 vs 85-300 MW; STF-D600 150-700 vs 180-700 MW and 180 vs 185 bar; STF-A200 50-250 vs 70-220 MW; STF-D200 150-400 vs 150-340 MW. Use p.62 or "about" ranges.
- **GE 6F.03 bottoming code:** "3PRH" (1x1) vs "3PNRH" (2x1), and 2x1 start (35 min) quicker than 1x1 (45 min), both in the 10/2025 catalog. The 1x1 ST listed as "STF-A100" does not appear in the ST section.
- **GE condenser surface areas** in the 10/2025 catalog have mis-converted ft² values; use m² only.
- **SCR window:** BC (2013) 315-400 °C conventional; UKERC (2016) 200-425 °C traditional, zeolite to about 580 °C; Mariposa FDOC (2010) best at 600-700 °F with high-temperature catalysts above 800 °F; La Luz (2022) 800-1,000 °F. Simple-cycle plants use high-temperature formulations. Canonical: [emissions](emissions.md).
- **Efficiency claims dated:** NETL Handbook (c.2006) says ">60% CC now common" and "typically 58-60%" in the same chapter (internally inconsistent; 60%+ optimistic for 2006).
- **KTH thesis errors:** baseline condenser pressure 0.3 bar (p.24) far above typical 0.034-0.051 bar; condenser pressure 0.278 vs 0.287 bar; generator efficiency 90% vs 0.97; "compressor power 369.5 MW" is actually net GT work (compressor 270.8 MW); carbon-capture case implausible (354.64 -> 351.32 g/kWh, about 1%, with no efficiency penalty); abstract claims H2 blending gives the lowest LCOE but results show the baseline lowest (46.35 vs 46.97 USD/MWh); operating hours 95% / 8,332 h (text) vs 90% / 8,322 h (appendix). Use KTH only for GT-side mass/energy balance and the intercooling paradox.
- **Pico combustor type:** water injection with standard combustors (most sections, water balance shows NOx water) vs "dry low-NOx combustors" (efficiency section). Water injection is more credible.
- **Pico transformer arrangement:** three-winding step-up transformers with the STG sharing one (p.14) vs a dedicated 13.8/115 kV transformer per generator (p.355). Pico STG enclosure height 57 ft (AFC) vs about 25 ft (staff). Backup well "57 million gallons = 140 acre-feet" is questionable (about 175 AF).
- **Combustion start-time vendor claims** (shell warming up to 75%, heat conservation up to 57%) are vendor statements.
- **Gap:** inputs give no price or condition benchmarks for used HRSGs or steam turbines, and no generic CC inspection-interval table for HRSGs.

## Sources

- California Energy Commission, Pico Power Project Staff Assessment (02-AFC-3), 03/2003.
- BAAQMD, Mariposa Energy Project FDOC, 11/2010; Mariposa Energy LLC response to comments, CEC docket 09-AFC-3, 10/2010.
- PNM / Trinity Consultants, La Luz Title V renewal application, NMED, 02/2022; Orange Grove petition, CEC, 08/2021.
- EPA AP-42 §3.1 Stationary Gas Turbines, 04/2000.
- SNC-Lavalin for BC Ministry of Environment, Regulatory Overview of Natural Gas Fuelled Turbine Emissions, 03/2013.
- NETL/DOE Gas Turbine Handbook ch.1.1 (Soares), c.2006.
- GE Power Systems for DOE/NETL, NGGT Systems Study, 12/2001.
- UKERC/ETI, J. Davison, GT hydrogen review, 09/2016.
- I. W. Sudiasa, MSc thesis, KTH, 10/2023.
- EPRI, Steam Turbines-Generators and Auxiliary Systems research catalog 3002011414, 06/2017.
- COMBINED CYCLE Journal No. 53 (2Q/2017) and No. 81 (2025).
- GE Vernova Gas Power catalog GEA35421, 10/2025; LMS100 factsheet GEA35742, 09/2025; TM2500 factsheet GEA35745, 09/2025; TM2500 DLE brochure GEA31885B, 03/2025.
- GE Power 2017 Offerings catalog GEA32624, 12/2016; GE LM6000 Engine Session deck, 2010.
- Siemens Energy, Gas turbines at combined-cycle power plants: configurations and technical data, 2025; Siemens GT portfolio catalog, 2019; Siemens GT catalog, c.2015-16; Omterra OGT-A35 page, ©2026.
- Green Gas Turbines, Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison, 12/2025 (updated 08/2026), citing GE 09/2025 factsheets.
- Engineering reference guide on GT thermodynamic cycles and AC power generation (educational, supplied 11/2026; not fact-checked).
