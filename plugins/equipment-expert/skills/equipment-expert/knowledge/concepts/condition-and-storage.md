---
id: concepts/condition-and-storage
title: Physical condition, preservation and condition testing
type: concept
covers: [idle decay, relative humidity, preservation, layup, dehumidification, nitrogen blanketing, space heaters, rotor turning, aero engine preservation, preservation log, recommissioning, Araucaria, mothballed HRSG, does it exist, walkdown, cannibalisation, controller counters, oil analysis, vibration, run test, exhaust spread, oil-debris monitoring, MetalSCAN, inlet filtration, compressor fouling and erosion, liquid-fuel system readiness, instrument drift, generator inspection, insulation resistance, polarization index, hipot, generator inspection intervals, SCR catalyst condition, transport damage, logistics, photo list, inspection report]
as_of: 2026-11
related: [concepts/maintenance-and-life, concepts/records-and-inspections, concepts/deal-mechanics-and-risk, checklists/site-inspection, checklists/documents-to-request, data/maintenance-intervals, concepts/generators-switchgear-gsu, concepts/emissions, concepts/packages-and-scope, models/ge-lm6000, models/ge-lm2500-tm2500, models/siemens-industrial]
---

# Physical condition, preservation and condition testing

## Key facts

- Storage is condition. A "new" or "unused" unit without a preservation log is an unknown and should be priced and warrantied that way — course research note H4 §4.3, §9 [course-synthesis].
- Idle machines corrode from moist air. Industry practice keeps relative humidity at or below about 40%; above about 40% pollutants such as SO2 speed corrosion; corrosion products form at an exponential rate above about 60% RH — Power Engineering (Bateman, Aggreko), 06/2018 [trade-press, vendor-authored]; CCJ "Equipment Layup", ~2008, citing an Alstom chart [trade-press].
- Lube oil is slightly hygroscopic: it absorbs water in storage, turns acidic and attacks casings; fuel-system contaminants settle out and corrode parts — Pratt & Whitney Airtime blog, 04/2020 [OEM].
- Success case: Araucaria (Brazil), 484 MW 2×1 501FD2, laid up four years after its 2002 acceptance tests, recommissioned in seven weeks, then above 98% availability — CCJ "Equipment Layup", ~2008 [trade-press].
- Failure case: a ~287 MW CCGT whose HRSGs were mothballed for 10 years showed header and tube cracks at pre-start inspection, diagnosed as stress corrosion cracking; fitness-for-service analysis accepted them only after a full engineering campaign — TWI South-East Asia news, 02/2021 [independent].
- Water/steam side layup: drain, back-fill with nitrogen at about 7 psig, check oxygen quarterly; motor and generator space heaters on automatic, checked quarterly; equipment exercised weekly to quarterly; pump shafts turned by hand quarterly — CCJ "Equipment Layup", ~2008 [trade-press].
- Standard OEM shipping packaging is typically good for only 6–12 months of safe storage; longer storage needs an enhanced package (nitrogen, heaters, inhibitors) — vendor blog via search snippet [unverified].
- Confirm the machine exists and who controls it before anyone travels: call the owner's site on a number you found yourself; visit with the owner's site staff, not only the broker; photograph nameplates and match serials to documents — FBI IC3 PSA, 01/2018 [gov]; FTC consumer alert, 09/2026 [gov]. A seller who refuses an inspection is giving you the answer.
- The turbine controller (e.g. GE Mark V/VI) keeps its own count of fired hours, starts and trips; pull counters and alarm/trip logs to cross-check the seller — course research note H4 §6.5, from GER-3620P and CCJ 2025 [course-synthesis].
- Run test where possible; agree method and acceptance tolerances in the contract before the test and have the buyer witness it — GER-3620P, 03/2021, p.29 [OEM]; Turbomachinery Magazine, 05/2017 [trade-press].
- Oil-debris monitoring (MetalSCAN) is a canary: it "will not avoid bearing damage, but will avoid secondary damage" — WTUI forum in CCJ No. 81, 2025, p.58–59 [trade-press]. Bearing surface fatigue is a leading cause of unplanned aero engine removals — CCJ No. 81, 2025, p.88 [trade-press].
- Inlet air: particles larger than 5 µm cause erosion that only repair recovers; smaller than 1 µm cause most fouling, partly (online) or largely (offline) reversed by washing; coastal salt is below 5 µm. Each extra inch H2O of inlet pressure drop cuts output about 0.3% and raises heat rate about 0.1% — EPRI filter study in CCJ No. 53, 2Q/2017, p.88–89 [trade-press].
- Generator: a skilled visual inspection taking a shift or more is the best single assessment; megger plus polarization index "at every convenient opportunity"; hipot is powerful but controversial because a failed test can force a long outage — C. Maughan in CCJ No. 53, 2Q/2017, p.41–42 [trade-press].
- Transport damage is real: an LM6000 No. 4B bearing showed deep outer-race flaking at 6 and 12 o'clock — damage done while not running, because no air-ride truck was used — CCJ No. 53, 2Q/2017, p.78 [trade-press].
- Logistics can cap value: a TM2500 package is 27.9 × 3.04 m and 8.2 m high (GE Vernova TM2500 page, undated [OEM]); an SGT-800 single-lift package weighs 305 t (Siemens SGT-800 brochure, 2017 [OEM-old]). A machine that cannot get out of the building is not worth its catalog price [course-synthesis].
- For peakers, most forced outages come from the package and balance of plant, not the core engine: 23 peaking LMS100s, 11/2015–10/2016, forced-outage incidents BOP 37%, package 33%, supercore 15% — ORAP via CCJ No. 53, 2Q/2017, p.80–81 [trade-press].

## How it works

### How idle machines decay

- Driver: moisture. Dry steel stays clean (about 30% RH in the course illustration); first rust and pollutant-accelerated corrosion past about 40%; corrosion rate bends sharply upward past about 60% — PE 06/2018; CCJ ~2008 [trade-press]. A sealed turbine in a humid coastal yard can rust from the inside [course-synthesis].
- Oil absorbs water, turns acidic and attacks the parts it should protect — Pratt & Whitney, 04/2020 [OEM].
- Generator windings: rainwater ingress causes arcing — Maughan, CCJ No. 53, p.36–40 [trade-press]; running heaters while offline "seems to matter" — WTUI forum, CCJ No. 81, 2025, p.61–62 [trade-press].
- So the first question about an idle unit is not how long it sat but how it was kept.

### Good storage (and its log)

| Element | Practice | Source | Label |
|---|---|---|---|
| Seal | Inlet closed (plastic curtain); stack closed (duct balloon); compressor bleed valves, manholes, inspection doors sealed | PE 06/2018; CCJ ~2008 | [trade-press] |
| Dry air | Desiccant dehumidifiers circulate dry air; can pull RH as low as 1%; target per OEM and owner policy; humidity indicator card (pink → blue) | PE 06/2018; CCJ ~2008 | [trade-press] |
| Nitrogen | Excellent protection but expensive, and an asphyxiation hazard for large volumes; grease/inhibitor coatings less effective and slow to clean off | PE 06/2018 (author's firm rents dehumidifiers) | [trade-press] |
| Water/steam side | Drain; N2 back-fill at about 7 psig; oxygen check quarterly | CCJ ~2008 | [trade-press] |
| Electrics | Motor and generator space heaters on automatic, checked quarterly | CCJ ~2008 | [trade-press] |
| Exercise | Equipment tested or run weekly to quarterly; pump shafts turned by hand quarterly per pump OEM | CCJ ~2008 (Araucaria) | [trade-press] |
| Rotor turning | Practice varies: a forum post says GE does not recommend long-term low-speed barring (blade roots rattle and wear); a utility manual calls for turning the rotor 180° every six months. Follow the OEM manual | Forum and manual via search | [unverified] |
| Aero engines, small units | Drain fuel, replace with preservation fluid; drain oil per manual; desiccant bags inside; seal openings (or vacuum-bag with desiccant); colour-change humidity indicator; desalination (fresh-water) wash first if near the sea | Pratt & Whitney, 04/2020 | [OEM] |
| LM2500 navy practice | Formal layup for inactive periods over 90 days in industrial environments, with water wash and stack covers | US Navy maintenance note, FY24, via search snippet | [unverified] |
| HRSG wet layup | Electrically heating the downcomers keeps HP drum pressure up during long wet layup, avoiding fatigue from cold starts, air intrusion and pitting | CCJ No. 81, 2025, p.75, p.80 | [trade-press] |

- Cost of good practice fell with experience: at Araucaria two people deploy the stack balloon in about an hour, against 4 people × 16 h for the old curtain; the program became cheap enough for outages of about a month — CCJ ~2008 [trade-press].
- Recommissioning: the Energy Institute publishes a CCGT preservation and recommissioning guide (1st ed. 06/2017; 2nd ed. listed 05/2026) covering systematic proof-testing of protection systems on restart; only the listing was seen — Energy Institute [independent].
- Preservation log fields to request: storage location (indoor or outdoor), method, humidity records (date, RH %), desiccant/nitrogen checks (N2 pressure), heater checks, rotor-turning records, and whether the OEM storage procedure was followed — course research note H4 §4.3 [course-synthesis].
- Without the log, budget for opening inspections, borescope and possibly OEM re-certification before warranty or LTSA cover. Forum reports describe OEMs requiring borescope and opening inspections before commissioning long-stored Frame 9 units — via search snippet [unverified].

### Before you travel: does it exist?

1. Call the owner's site office on a number found independently, not the broker's.
2. Ask for dated photos; reject photos reused from OEM brochures or other listings. Real units have real, messy, dated pictures.
3. Visit with the owner's site staff. If only the broker can show the machine, ask why.
4. No inspection access = no deal.
Sources: FBI IC3 PSA, 01/2018 [gov]; FTC consumer alert, 09/2026 [gov]; course research note H4 §6.1, §8.3–8.4 [course-synthesis]. Scam patterns: [checklists/red-flags-and-scams](../checklists/red-flags-and-scams.md).

### The walkdown

- Package and enclosure: corrosion, roof leaks, water ingress, missing parts or cannibalisation (stored units are sometimes stripped to keep other machines running), inlet filter house (torn filters, water stains), open or unsealed ports — course research note H4 §6.2 [course-synthesis].
- Preservation evidence: dehumidifier running? humidity card colour? heaters on? pressure on nitrogen gauges? logs on site? — course research note H4 §6.3, from CCJ ~2008 and Pratt & Whitney 2020 [course-synthesis].
- Transport history: was an aero engine moved on an air-ride truck? (No. 4B bearing case above.)
- Exhaust stack, skids, generator: see the full list in [checklists/site-inspection](../checklists/site-inspection.md).

### Look inside and read the controller

- Fresh borescope by an independent or OEM inspector, compressor and hot section, with video — GER-3620P, 2021, p.4 [OEM]. An old paper borescope says little about an idle unit today. Report contents: [records-and-inspections](records-and-inspections.md#the-borescope-report).
- Controller (e.g. GE Mark V/VI): counters for fired hours, fired starts, trips; alarm log entries such as high vibration and high exhaust spread point to history worth asking about; compare with the seller's sheet; photograph the screens with a date — course research note H4 §6.5 [course-synthesis].
- Instrument drift causes real trips: at Effingham the exhaust-duct pressure trip (two-out-of-three logic) tripped at 21.9 in H2O costing 100 MW and at 23.7 in costing 147 MW; switches had drifted down almost 2 in from their 23.6 in setpoint only 45 days after calibration. The plant is charged $150 per lost MW. Fix: isolation valves and calibration ports at about $100 per switch so switches can be checked weekly online — CCJ No. 53, 2Q/2017, p.8 [trade-press].
- Mark V communication overload above the recommended 10 commands per second shut down lube-oil pumps on an F-class unit (GE PSIB 20170519A) — CCJ No. 53, p.101 [trade-press]. Legacy controls are a condition item in their own right.

### Oil, vibration and a run test

- Oil sample to a lab: water, acid and metals show storage and bearing wear — course research note H4 §6.8, from Pratt & Whitney 2020 [course-synthesis].
- Vibration and bearing-temperature records: read the trend, not just today's number.
- **Convert vibration displacement to velocity** to rate severity on one scale across running speeds: velocity (in/s) = amplitude (mils) × π × rpm ÷ 60,000. Worked example: 0.5 mil at 1,800 rpm → 0.5 × 3.1416 × 1,800 ÷ 60,000 ≈ 0.047 in/s. The reference's example scale calls below 0.02 in/s smooth and above 0.11 in/s rough (alarm); always use the OEM's and the applicable standard's limits — engineering reference course R1, supplied 11/2026, not fact-checked [general-practice]. Spectrum reading (1X imbalance, 2X misalignment, 0.42X oil whirl): [concepts/gas-turbine-principles](gas-turbine-principles.md#exhaust-and-diagnostics).
- Run test parameters (GE minimum running-inspection list): exhaust temperature vs load, exhaust temperature spread, vibration, bearing temperatures, lube oil pressure, fuel flow and pressure, start time, coast-down time — GER-3620P, 2021, p.29 [OEM]. A wide exhaust spread (one thermocouple hot) can point to combustor trouble [course-synthesis].
- Contract first: test method, corrections and acceptance tolerances agreed before the test; buyer's engineer witnesses — GER-3620P p.29 [OEM]; Turbomachinery Magazine 05/2017 [trade-press]. Test protocol detail: [deal-mechanics-and-risk](deal-mechanics-and-risk.md#how-a-performance-test-works).
- Oil-debris monitor history (MetalSCAN debate, CCJ No. 81, 2025, p.58–59 [trade-press]): supporters say it flags trouble "days ahead of chip detectors" and gave time to bring in a replacement engine; critics report false positives on early versions and difficulty locating the source when several components are ferrous; choose the multi-sensor version to tell which bearing is failing.
- Temperature tell-tales: an AGB drain temperature jumped from about 200F to 300F within minutes and then stabilized; experienced users read the stabilization as a step change in cooling (cracked air ejector, failed No. 3 air seal) rather than a seizing bearing. Cool sumps show changes clearly; hot aft sumps barely move — CCJ No. 81, 2025, p.58 [trade-press].
- Remote monitoring for peakers: at Arizona Public Service, LM6000 starts rose 40% after Q4 2016; 831 events since 10/2016 caused failed starts or lost generation; top five common causes: vibration monitoring system, package instrumentation, ammonia system, gas regulating station, power-block gas delivery — CCJ No. 81, 2025, p.38–39 [trade-press].
- ORAP, 23 peaking LMS100s, 11/2015–10/2016: availability 95.7%; forced-outage factor 1.7%; maintenance-outage factor 0.3%; planned-outage factor 2.2%; service factor 12.3%; 4.5 service hours per start. Forced-outage incidents: BOP 37%, package 33%, supercore 15%, LPC 10%, generator 4%, power turbine 1%. Forced-outage hours: package 41%, station 31%, LPC 17%, supercore 10%, generator 1%. The hot SCR caused the most incidents (66), mostly at three sites that could not control emissions; the LPC caused the most hours (917 h), about half from VBV trips — CCJ No. 53, 2Q/2017, p.80–81 [trade-press]. Inspect the package and auxiliaries as hard as the core.

### Inlet, filters and compressor

- Scale: a base-load 7FA swallows 3.5 million lbm/h of air, bringing in more than 1,300 lb of particles smaller than 10 µm per year — CCJ No. 53, 2Q/2017, p.88 [trade-press].
- Damage types: > 5 µm erosion (repair only); < 1 µm fouling (washing); coastal salt < 5 µm passes poor filters → closer compressor look for units stored or run near the coast — p.88.
- Performance cost: +1 in H2O inlet pressure drop ≈ −0.3% output, +0.1% heat rate; use the average of initial and final filter pressure drop for estimates — p.89.
- EPRI 4-year study of 15 7FAs: sharp performance gain from F8 to E10 final filters, smaller gain from E10 to E12 — p.89–90. 10-year lifecycle model (Southeast US, 90% service factor): F8 → E10 removes online washing, halves offline washing and saves about $2 million; E12 units ran more than 12 months without washing — p.90–91. Filtration is proactive, washing reactive; re-check wash schedules after any filter change [trade-press].
- Vendor claim: dry-ice blasting gains of 3–4 MW — CCJ No. 81, 2025, p.53, advertising [vendor-claim].
- Degradation shows in capacity: Green Country (3 × 1×1 F-class) had lost about 20 MW of its 795 MW contract capacity to degradation; after OpFlex and added duct firing its capacity test measured 801 MW — CCJ No. 53, 2Q/2017, p.20–21 [trade-press].
- Check: filter class, element condition, washing records, coastal exposure.

### Liquid-fuel system readiness (dual-fuel units)

- Main cause of liquid-fuel failures on dual-fuel units: check valves that stick after long runs on gas — CCJ No. 81, 2025, p.94 [trade-press].
- At a refinery with two Frame 6s, only 2 of 50 fuel transfers succeeded in six years with standard check valves; with water-cooled valves the rate was 100% over two years — CCJ No. 81, p.94 [vendor-claim, vendor-linked account].
- A 7F site skipped monthly verification oil firings, which cost about $60,000 per month for two units, and saved more than $750,000 — CCJ No. 53, 2Q/2017, p.100 [trade-press]. Skipped verification firings save money but leave the liquid system unproven: test it if the buyer needs dual fuel [course-synthesis].
- The Frame 5 plant never burned oil successfully (it burned nozzles and liners) and converted to gas only — CCJ No. 53, p.96 [trade-press].

### Generator and electrics

- Inspection and tests (Maughan, CCJ No. 53, 2Q/2017, p.41–42 [trade-press]): skilled visual inspection (end windings), a shift or more = best single tool; megger plus polarization index (resistance over ten minutes) at every convenient opportunity — ask for the history, not one result; hipot powerful but controversial (leave it to the buyer's specialist); power factor and tan delta tests of limited use; PD and EMI need expert interpretation; robotic inspection with rotor in can do wedge-tightness and EL CID core tests but is expensive and may still lead to rotor removal; rewedging is often done when not needed — if only end wedges are loose, replace only end wedges.
- Generator, switchgear and transformer: insulation tests and records — course research note H4 §6.7 [course-synthesis]. Generator design and electrical checks: [concepts/generators-switchgear-gsu](generators-switchgear-gsu.md).
- Failure mechanisms with photos (Maughan, CCJ No. 53, p.36–40 [trade-press]): shorted strand groups → gross overheating; slot grounding paint destroyed by PD (worst at the hot end); burning at the junction of grading and grounding paints; PD at end-arm gaps narrower than about 0.375 in; loose-wedge, end-of-slot and side vibration with sparking; end-winding vibration, dusting and failed connections; loss of clamping on connection rings; cracks from a sudden short circuit (mica cracks like glass); rainwater ingress causing arcing; a lost lock plate damaging phase-joint insulation.
- Operating abuse to ask about (p.39–41): contamination and moisture; stator cooling-water purity, oxygen and leaks; overload (forces rise with the square of current); asynchronous operation; out-of-phase synchronizing (a few degrees harmless; at 120 degrees maximum torque can slip couplings; at 180 degrees maximum winding forces "almost certainly" destroy the stator); slot RTDs on indirectly cooled windings are inaccurate for loading decisions.
- Abnormal events: the industry sees inadvertent energization from standstill about every two years and core overfluxing needing partial lamination replacement about every three years; an EPRI guide covers 27 such events — EPRI 3002011414, 06/2017, p.41, p.223, p.228 [independent].
- Rotor issues (EPRI 06/2017 [independent]): retaining rings are "the most highly stressed components in the entire turbine and generator-rotor system" (p.96); 18Mn-5Cr rings (used until the mid-1980s) are susceptible to SCC with moisture; 18Mn-18Cr survey: about 10% of rings had some damage, nearly half of that arcing to the rotor or amortisseur, then fretting from torsional load swings; SCC about 0.5%, only in halogen or sulfur environments (p.96–97, p.217); a review of 172 rotors and 344 rings in Australia and New Zealand looked at a higher arc-damage rate there (p.94); near-bore regions fail by low-cycle fatigue from startups, boresonic practice ranges from never to every 10 years (p.219); shorted turns after a rewind are "not unusual" (p.95). Port Washington Unit 1 (1998): fretting-fatigue cracks at 45 degrees in an 18Mn-18Cr ring from sub-synchronous torsional interaction with a nearby steel mill (p.231). FT8 EM generators: SCC of 4340-steel magnetic retaining rings — a different ring type; do not merge (CCJ No. 81, p.90).
- More rotor items (EPRI 06/2017 [independent]): dovetail fretting-fatigue cracks at the wedge lands depend on rotor design, not on OEM (p.91); arcing mechanism is make-and-break contact driven by pulsating torque from negative-sequence current (p.93); shaft keyway cracks under shrunk-on couplings, found from high vibration on two nuclear units, can be inspected in place with phased-array UT (p.204); high-speed-balance facilities are preferred for rotor rewinds (p.95).
- Generator online monitors worth asking about (EPRI 06/2017, p.146–157, p.226 [independent]): flux probe, shaft voltage and current, rotor ground, partial discharge (PD), EMI, RF, end-winding vibration. EPRI logic rules combine monitors to confirm developing faults; shaft voltage-current monitors can detect shorted stator laminations; PD and EMI work best as trends against a baseline signature, noise is the main problem and two couplers per phase with time-of-flight discrimination helps; electromagnetic signature analysis covers 30 kHz to 100 MHz. A monitored history is better evidence than a one-off test.
- Core: the Deely #1 core (San Antonio) went from more than 90% of original tightness in 1992 to 80% of wedges loose and 45% tightness in 1998; after a rewedge many lamination shorts developed and the stator was retired in 2001 — EPRI 06/2017, p.87–89 [independent].
- Cycling ages generators: two-shift peakers may need rewinds (EPRI p.79 [independent]); a 7EA needed a rewind at about 2,000 starts, under 15,000 hours and about 30 years (CCJ No. 81, p.61–62 [trade-press]).
- Inspection intervals (GEK 103566 history, BRUSH ladder, Brush BDAX forum cases): see [data/maintenance-intervals](../data/maintenance-intervals.md#generator-inspection-intervals).
- FT8 generator vendor advice: leave dirt in place at the first inspection (it is diagnostic); end-winding resonance "bump" test with a calibrated hammer; EL CID for lamination shorts; DC leakage and polarization index — CCJ No. 81, 2025, p.87–90 [trade-press].
- Siemens generator notes: emergency starts from standstill without lift oil can damage bearings — inspect per number of emergency starts; bonded stator-core "donuts" cut restack time from more than 100 days to as few as 20; a compact loop-test kit needs only 480 V at 100 A instead of a plant-supplied 4,160 or 6,900 V at 100–700 A — CCJ No. 53, p.58 [trade-press].
- Brushes and excitation: brushes are among the most labour-intensive excitation components with a disproportionate share of safety issues (EPRI p.110 [independent]); Fairview 7HA chipping brushes cured by truing rings plus a quick-change brush system with monitoring (CCJ No. 81, p.73–74 [trade-press]). Excitation upgrades: EPRI collected 45 best practices and 29 lessons learned (EPRI p.108–109 [independent]). An FT8 AVR upgrade (Brush A30 to A3100) and synchronizer (SEL 700G) was planned at 37 days and done in 14 (CCJ No. 81, p.87 [trade-press]). Legacy excitation and AVRs on used units are upgrade candidates.
- Generator breakers: original GE Magne-Blast and PACS breakers on 7EAs were often under-rated with cooling problems; cheap glastic stand-offs caused tracking failures; a "retrofill" (cell plus breaker; "retrofit" = breaker only) installs a 5,000-A, 63-kA self-cooled breaker in less than a week per position — CCJ No. 81, 2025, p.104–106 [trade-press].

### Emissions kit condition (SCR, CO catalyst)

- SCR catalyst life ranges from 1,000 to 40,000 hours depending on operation; fouling, poisoning by sodium and sulfur, and sintering degrade it; over-injecting ammonia does not help and causes slip — ProEnergy PEC2024 in CCJ No. 81, 2025, p.101 [trade-press]. The range is "depends on duty", not a design number. Ask for catalyst age, hours and test results.
- Mariposa (4 × LM6000PC): the ammonia injection grid needs 540F and the ammonia 350F; preheating cut warm-up from 15 to 5 minutes; heating the band heater to 800F with no flow had warped the piping; ammonia cutoff moved from breaker-open to fuel-valve closure — CCJ No. 81, 2025, p.56 [trade-press]. Inspect ammonia piping and heaters on any SCR that travels with a unit.

### Logistics reality

- Confirm rigging access, weights and the export route before pricing — course research note H4 §6.9 [course-synthesis].

| Package | Dimensions / weight | Source | Label |
|---|---|---|---|
| TM2500 (SAC and DLE) | 27.9 × 3.04 m, 8.2 m high | GE Vernova TM2500 web page, undated | [OEM] |
| SGT-800 single lift | 305 t; 22.0 × 4.7 × 5.3 m (incl. generator, excl. filter house and stack) | Siemens SGT-800 brochure, 2017 | [OEM-old] |
| SGT-800 classic | 285 t; 20.8 × 7.3 × 6.6 m | Same | [OEM-old] |
| LM6000PF single-lift power-gen package | 20 × 5 m, 280 t (GT package 12 × 4.8 m, 160 t) | Baker Hughes LM6000PF overview, 2021 | [OEM] |
| SGT-A35 direct-drive power-gen package | about 165,700 kg; 18.9 × 3.4 × 4.5 m | Omterra OGT-A35 page, 2026 | [OEM] |

Model files hold the canonical package data. Route questions: crane reach, road permits, bridges, port crane, and whether the unit can leave its building.

### Photo list and inspection report

- If you cannot go, brief someone with a photo list: every nameplate (engine, generator, package), all four sides, filter house, control screen with counters, generator terminal box, every crate of loose parts; date stamps on every photo [general-practice].
- Write a short inspection report with a traffic light (green / amber / red) per area. It is the document the buyer's engineers read first. Use named, independent inspectors the buyer will accept [course-synthesis].

## Figures

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Storage RH target | ≤ 40% | Industry practice | 2018; ~2008 | PE (Aggreko-authored); CCJ Layup | [trade-press] |
| Corrosion knee | > 60% RH exponential | Same | Same | Same | [trade-press] |
| Desiccant capability | RH as low as 1% | Dehumidifier | 2018 | PE | [trade-press] |
| N2 back-fill | ~7 psig; O2 check quarterly | Water/steam side | ~2008 | CCJ Layup | [trade-press] |
| Araucaria | 484 MW 2×1 501FD2; 4 yr layup; 7 weeks to recommission; > 98% availability | After 2002 acceptance tests | ~2008 | CCJ Layup | [trade-press] |
| Mothballed HRSG | ~287 MW CCGT; 10 yr; SCC in headers and tubes | Pre-start inspection | 02/2021 | TWI SE Asia | [independent] |
| Shipping packaging life | 6–12 months | Standard OEM packaging | — | Vendor blog via snippet | [unverified] |
| LM2500 layup trigger | > 90 days inactive | US Navy, industrial environments | FY24 | Snippet | [unverified] |
| Inlet pressure drop | +1 in H2O → −0.3% output, +0.1% heat rate | Gas turbine inlet | 2017 | CCJ No. 53 p.89 | [trade-press] |
| F8 → E10 filters | ~$2 million saved over 10 years | SE US, 90% service factor | 2017 | CCJ No. 53 p.90–91 | [trade-press] |
| LMS100 peaker availability | 95.7% | 23 units, ORAP | 11/2015–10/2016 | CCJ No. 53 p.80–81 | [trade-press] |
| Effingham drift | ~2 in below 23.6 in setpoint in 45 days; $150 per lost MW | Exhaust-duct pressure switches | 2017 | CCJ No. 53 p.8 | [trade-press] |
| SCR catalyst life | 1,000–40,000 h | Depends on operation | 2025 | CCJ No. 81 p.101 | [trade-press] |
| Generator breaker retrofill | 5,000 A, 63 kA; < 1 week per position | 7EA | 2025 | CCJ No. 81 p.104–106 | [trade-press] |

## What it means for a deal

1. **Storage is condition.** No preservation log = unknown condition: price it and warranty it that way, and budget for opening inspections and possible OEM re-certification.
2. **See it and test it before money moves**: nameplates matched to documents, fresh borescope, controller counters, oil sample, run test if it can run.
3. **Agree tests in writing first** (method, corrections, pass marks, witness).
4. **Use inspectors the buyer trusts.** A data-center buyer will want an inspection report its own engineers accept.
5. **Inspect the whole package**, not just the core: for peakers the package and BOP cause most forced outages.
6. **Prove logistics early.** Weight, dimensions, rigging access and route can kill a deal or add large cost.
7. **Dual-fuel buyers: prove the liquid system** with a transfer test; skipped verification firings are common.

## Traps and red flags

- "New, never run" with no preservation log, or a log with no humidity readings.
- Unit stored outdoors in a humid or coastal yard with no dehumidification.
- Dehumidifier off, humidity card pink, heaters off, nitrogen gauges at zero on the day of inspection.
- Torn filters, water stains, roof leaks, open ports, missing parts (cannibalisation).
- Photos that look like brochure images; no dated photos of counters.
- Only the broker can show the machine; inspection refused or repeatedly delayed.
- Controller counters that differ from the seller's sheet.
- Aero engine moved without air-ride transport.
- Generator with no IR/PI history, heaters not run while idle, signs of water ingress.
- Run test offered with no agreed method or pass marks, or not witnessed.
- SCR "included" with no catalyst age or test data.
- Shipping preservation older than its rated life while the unit waits at a port.

## Questions to ask

1. Where has the unit been stored (indoor/outdoor, climate), since when, and by what method? Send the preservation log.
2. Humidity readings, desiccant/nitrogen checks, heater checks, rotor-turning records — dated?
3. Was the OEM storage procedure followed? Is OEM re-certification needed before warranty or LTSA cover?
4. When did it last run? Can it run for a witnessed test?
5. Can our independent inspector borescope the compressor and hot section, with video?
6. Can we pull controller counters, alarm and trip logs?
7. Oil analysis history and a fresh sample? Vibration and bearing-temperature trends?
8. Oil-debris monitor fitted? History?
9. Filter class, last filter change, wash records? Coastal exposure?
10. Generator IR/PI history, rewind history, heater operation while idle, any water ingress?
11. (Dual fuel) Date of last successful liquid-fuel transfer?
12. How was it transported last time (air-ride for aero)? Weights, dimensions, rigging access, route to port?

## Conflicts and gaps

- **Humidity thresholds (40% / 60% RH)** come from a 2018 vendor-authored article and a ~2008 CCJ case: consistent but old. The Energy Institute 2026 guide could not be read.
- **Rotor turning in storage**: forum (GE does not recommend long-term barring) vs a utility manual (turn 180° every six months). Both low-grade; follow the OEM manual.
- **Robotic vs rotor-out generator inspection**: EPRI (2000) found limited-access inspections "comparable and very often superior"; Ilie (2017) says a robot is "unlikely to meet the quality level" of a direct visual inspection; Maughan calls robotic inspection expensive and says it may lead to rotor removal anyway; forum users call RoGIS potentially "unreliable" while another site ran to 138k hours on RoGIS plus inspections — CCJ No. 53 p.42, p.63; CCJ No. 81 p.62; EPRI p.221. Present both sides.
- **Hipot**: Maughan "powerful but controversial"; EPRI notes questions remain after about 100 years of use and studies VLF equivalence (EPRI p.145, p.151). Judgment call.
- **Global VPI reliability**: Siemens reports no insulation-caused stator failures in more than 1,650 global-VPI windings since 1988 (25.5 million hours, 322,000 start/stop cycles) [OEM claim, CCJ No. 53 p.58]; an AGTServices advert says "Numerous VPI stator failures since 2017!!!" [vendor-claim, CCJ No. 81 p.31]. Both interested parties.
- **18Mn-18Cr ring inspection**: some OEMs recommend time-based inspection of all 18-18 rings; EPRI found damage event-driven, not time-based. GEK 103566J asks for replacement or more frequent inspection of 18Mn-5Cr rings, consistent with EPRI.
- **Shipping packaging 6–12 months** is a single unverified vendor-blog snippet.
- **Gaps:** no export-route or rigging cost benchmarks; no public standard for a used-turbine condition report; no current recip preservation guidance.

## Sources

- Combined Cycle Journal, "Equipment Layup: Preservation program works for outages from one month to several years" (Araucaria), ~2008 [trade-press]
- Power Engineering, "Cost Effective Turbine and Generator Dehumidification Strategies" (E. Bateman, Aggreko), 06/2018 [trade-press, vendor-authored]
- Pratt & Whitney (RTX), Airtime blog, "Preserving your engine during a period of inactivity", 04/2020 [OEM]
- TWI South-East Asia, "Total solution services for power utility", 02/2021 [independent]
- Energy Institute, *Guidance on the preservation and recommissioning of existing CCGT plant*, 1st ed. 06/2017; 2nd ed. listed 05/2026 (listing only) [independent]
- GE Vernova, GER-3620P, Rev P, 03/2021 [OEM]
- Turbomachinery Magazine, "When used turbomachinery is bought", 05/2017 (Ganesan 2004) [trade-press]
- Combined Cycle Journal No. 53, "2018 Outage Handbook", 2Q/2017 (EPRI filter study; Maughan on stator insulation; WTUI 2017; Effingham; Frame 5; Mark V) [trade-press]
- Combined Cycle Journal No. 81, aeroderivative O&M issue, 2025 (WTUI forum; Allied Power; ProEnergy PEC2024; EHF/ABHUG 2024; 7EA retrofill; Mariposa) [trade-press]
- EPRI, catalog 3002011414, 06/2017 [independent]
- FBI IC3 PSA, "Fraudulent online vehicle sales", 01/2018 [gov]; FTC consumer alert, 09/2026 [gov]
- GE Vernova, TM2500 web page, undated [OEM]; Siemens AG, SGT-800 brochure, 2017 [OEM-old]; Baker Hughes, LM6000PF overview, 2021 [OEM]; Omterra, OGT-A35 page, 2026 [OEM]
