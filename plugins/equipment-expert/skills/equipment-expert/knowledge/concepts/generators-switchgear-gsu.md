---
id: concepts/generators-switchgear-gsu
title: Generators, switchgear, generator breakers and GSUs
type: concept
covers: [synchronous generator construction, round rotor, salient pole, generator cooling, ODP, TEAAC, CACA, TEWAC, hydrogen cooling, water-cooled stator, insulation class, generator nameplate, generator condition, rewind, rotor-out inspection, robotic inspection, retaining rings, MV switchgear, generator circuit breaker, GCB, IEEE C37.013, GSU, step-up transformer, transformer lead time, eBOP, electrical scope, measurement point, interconnection, protection, synchronous condenser, floating power plants]
as_of: 2026-11
related: [concepts/electrical-basics, concepts/frequency-conversion, data/electrical-equipment, concepts/packages-and-scope, concepts/maintenance-and-life, concepts/records-and-inspections, concepts/data-center-power, data/lead-times, data/prices, cases/us-peaker-and-cc-plants, models/ge-lm6000, models/ge-lm2500-tm2500, models/ge-lms100, models/proenergy-pe6000, checklists/documents-to-request, checklists/offer-screening]
---

# Generators, switchgear, generator breakers and GSUs

The generator, the medium-voltage switchgear with its generator breaker, and the generator step-up transformer (GSU) decide whether a turbine's power ever reaches the buyer. In 2025 a GSU took about 144 weeks to arrive and switchgear about 44 weeks, so the electrical scope can be worth as much as the turbine. A trader checks three things: what electrical equipment is in scope, whether its ratings match the buyer, and what the condition records say.

## Key facts

- **Chain from generator to grid:** generator terminals → bus duct (isolated-phase bus on large units) → generator circuit breaker (GCB) or MV switchgear breaker → GSU → HV breaker and disconnects → point of interconnection; a unit auxiliary transformer taps off between generator and GSU to feed plant motors. — course research note H3 §4.1; GE Digital Energy eBOP brochure GEA12798A, 2014 [OEM-old]
- **GSU lead time ≈ 144 weeks (≈ 2.8 years), power transformers 128 weeks**; both above 100 weeks since 2023. — Wood Mackenzie Q2 2025, via EEPower, 27 Aug 2025 [analyst]
- **MV switchgear average ≈ 44 weeks.** — Wood Mackenzie Q2 2025, via POWER, 2 Jan 2026 [analyst]
- **GSU demand +274% (2019–2025); prices +45% since 2019**; power transformers +116% demand, +77% price. — Wood Mackenzie via EEPower 27 Aug 2025 and POWER 2 Jan 2026 [analyst]
- **MV breaker prices +47% since 2021; MV switchgear +50%.** — Wood Mackenzie via POWER, 2 Jan 2026 [analyst]
- **Cooling ladder (GE, 60 Hz):** air-cooled 45–260 MVA, hydrogen 282–710 MVA, water-cooled 408–875 MVA. Air-cooled generators are paired with LM2500/TM2500, LM6000, LMS100 and B/E/F frames. — GE Vernova catalog GEA35421, 10/2025, p.66, p.78 [OEM]
- **Hydrogen cools about 14× better than air**, at 5–6 bar, with shaft seals. — Siemens SGen-3000W brochure, 2008, p.2 [OEM-old]
- **Air cooling reaches about 370 MVA** on Siemens SGen-100A-2P. — Siemens SGen-100A-2P brochure, c. 2016–18 [OEM-old]
- **Generator efficiency 98.5–99%.** — Siemens SGen brochures 2008–2021 [OEM-old]/[OEM]; GE catalog 10/2025 p.78 [OEM]
- **"Class F insulation, Class B rise"** is the common package combination; the gap is a life and overload reserve. — Solar Titan 130 sheet ©2009 [OEM-old]; GE LMS100 fact sheet 10/2013 (decoded) [unverified]
- **GCBs are tested to IEEE C37.013**, now dual-logo IEC/IEEE 62271-37-013:2021 (1–38 kV). — IEC webstore listing [independent]
- **Siemens GMSG-GCB:** 15 kV draw-out vacuum breaker in standard metal-clad switchgear, for 10–80 MW machines, up to 63 kA short-time, up to 4,000 A fan-cooled. — Siemens product page, accessed 11/2026 [OEM]
- **GE TM2500 packaged substation:** 2 × 42 MVA GSU containers (13.8 kV, 60 Hz) feeding 145 kV-class GIS; at 50 Hz, 35 MVA at 11.5 kV. — GE eBOP brochure GEA12798A, 2014 [OEM-old]
- **Measurement point changes "output" by several percent:** ProEnergy quotes PE6000 at 48,972 kW net, after auxiliaries and GSU losses, at the HV bushings. — PROENERGY Turnkey Projects brochure, Jan 2026 [OEM]
- **Starts age generators:** a 7EA generator needed a rewind at about 2,000 starts, under 15,000 hours and about 30 years old; running heaters while offline "seems to matter". — user forum in COMBINED CYCLE Journal No. 81, 2025, p.61–62 [trade-press]
- **Generator rotor-out intervals vary by philosophy:** GE GEK 103566 went from a 60-month major (1994) to repair-driven only (Rev L, 2017); BRUSH Level 3 (rotor out) at 100,000 hours. — CCJ No. 53 (2Q 2017) p.62–63 [trade-press]; CCJ No. 81 (2025) p.101–102 [trade-press]
- **Out-of-phase synchronizing damages GSUs:** one GSU faulted after a 180° event and was destroyed by a second. — IEEE PSRC WG J20, Apr 2024 [independent]

## How it works

### Generator types by speed

| Type | Speed | Typical drive | Examples | Source | Label |
|---|---|---|---|---|---|
| 2-pole round (cylindrical) rotor turbogenerator | 3,000 / 3,600 rpm | aeros (free PT or LP shaft) and heavy-duty frames | LM2500/TM2500, LM6000 (air-cooled, 2-pole, 13.8 kV, 60 Hz, brushless), LMS100, Siemens SGen-100A-2P, -1000A, -3000W | LM6000PD contract 2008 [OEM-old]; Siemens SGen brochures [OEM-old] | [OEM-old] |
| 4-pole salient-pole generator | 1,500 / 1,800 rpm | geared industrial turbines | Solar Titan ("salient pole, 3 phase, 6 wire, wye connected, synchronous"), Siemens SGen-100A-4P (solid salient-pole rotor, indirectly air-cooled, optional gearbox) | Solar Titan 130 sheet ©2009; SGen-100A-4P 2013 p.2–3 | [OEM-old] |
| Many-pole generator direct on engine | 720/750 rpm (34SG), 500/514 rpm (50SG) | reciprocating gas engines | Wärtsilä 34SG, 50SG; Bergen | Wärtsilä pages 11/2026, 50SG leaflet 2022 | [OEM] |

Gas engine detail: [models/reciprocating-engines](../models/reciprocating-engines.md).

### Inside a turbogenerator

- **Stator core:** thin stacked silicon-steel laminations limit eddy-current and hysteresis loss. Siemens mounts the core on springs so vibration at twice rotational frequency does not reach the casing and foundation; on SGen-100A-2P welded spring elements carry short-circuit forces to the base frame. An aluminium endplate acts as pressure plate and magnetic shield. — Siemens SGen-1000A 2012 p.2; SGen-100A-2P p.3 [OEM-old]
- **Stator winding:** rigid bars, not loose coils: transposed copper strands (some hollow for water cooling), mica insulation, resin-impregnated; wye-connected. — wymhacks.com, Dec 2025 [unverified]; Siemens brochures [OEM-old]
- **Insulation system:** Siemens uses Global Vacuum Pressure Impregnation (GVPI) with MICALASTIC epoxy-mica; Class F on SGen-1000A and SGen-3000W. Siemens reports more than 1,650 GVPI windings since 1988, 25.5 million hours and 322,000 start/stop cycles with "no stator failures attributed to insulation" (OEM claim). An AGTServices advertisement says "Numerous VPI stator failures since 2017!!!" (vendor ad). — Siemens update in CCJ No. 53, p.58 [vendor-claim]; CCJ No. 81, p.31 [vendor-claim]
- **End windings:** Siemens RIGI-FLEX bracing (in service since the 1980s) is rigid against fault forces and flexible for thermal cycling; GE uses Tetraloc and re-tightenable end-winding systems with sliding axial supports for cycling. — Siemens SGen-1000A 2012 p.2 [OEM-old]; GE catalog 10/2025 p.66 [OEM]
- **Rotor:** drive end (DE) coupled to the turbine; non-drive end (NDE) carries collector rings or brushless exciter; the NDE bearing allows axial thermal growth. Power leaves through main terminals and isolated-phase bus ducts (IPB) to the GSU. — wymhacks.com, Dec 2025 [unverified]
- **Modularity:** Siemens builds ranges from building blocks (rotor diameters × active lengths); air- and hydrogen-cooled lines share active parts. — Siemens SGen-1000A 2012 p.3 [OEM-old]
- **Design life and cycling:** SGen-100A-2P designed for up to 10,000 start/stop cycles, −20 °C to +50 °C ambient, C3 corrosion protection (C5-M optional); SGen-3000W 10,000 start/stops without removing the rotor, about 15% lower foundation loads, up to 425 t (50 Hz) / 390 t (60 Hz). BRUSH design life about 30 years. — Siemens SGen-100A-2P p.2–3 [OEM-old]; SGen-3000W 2021 p.2–3 [OEM]; CCJ No. 81 p.101–102 [trade-press]
- **Layout saving:** matching generator lead exit (up or down) to an axial or side-exhaust steam turbine lowers the foundation centreline, shrinking the building and crane hook height: up to $12 million civil savings. — reference course R1 ch. 10 (textbook, not fact-checked) [general-practice]
- **Insulation monitoring:** stator bar systems such as Micapal III claim high dielectric strength and thermal conductivity for higher power density; on-line partial discharge (PD) monitoring tracks insulation breakdown; collector brush monitoring catches arcing and flashovers. — reference course R1 ch. 10 [general-practice]

### Cooling sets the rating

Losses become heat in copper and iron. Better coolant means more MVA from a given frame. Even at 98.9% efficiency, losses are about 1.1% of output: on a 370 MVA machine at 0.8 PF (296 MW) that is roughly 3 MW of heat to remove [illustrative, derived arithmetic].

| Step | Method | What it is | Site impact | Source | Label |
|---|---|---|---|---|---|
| 1 | Open air: ODP (open drip-proof), OAC (open air-cooled) | takes in site air | cheapest; sensitive to dust and humidity [general-practice] | course research note H3 §3.2; SGen-100A-4P 2013 p.3 | [OEM-old] |
| 2a | TEAAC / CACA | closed air circuit, air-to-air cooler | no water needed | SGen-100A-4P 2013 p.3 | [OEM-old] |
| 2b | TEWAC | closed air circuit, air-to-water cooler | site must supply cooling water | SGen-100A-4P 2013 p.3 | [OEM-old] |
| 3 | Hydrogen (rotor and core) | H₂ at 5–6 bar; ≈14× air cooling; lower windage; needs shaft seals, gas purity control, safety practice | seal-oil system, H₂ supply | Siemens SGen-3000W 2008 p.2 | [OEM-old] |
| 4 | Water-cooled stator + hydrogen rotor | demineralized water through hollow stator conductors | water treatment; for 600–2,235 MVA class | R1 ch. 10; Siemens SGen-3000W 2021 | [general-practice] / [OEM] |

- **Why hydrogen works:** low density (less windage), high specific heat and high thermal conductivity. Siemens 2008 SGen-3000W: H₂ through axial core ducts; rotor winding directly cooled turn by turn; single multi-stage blower; four vertical coolers at the turbine end; carbon-ring "Performance Plus" shaft seal needing less seal oil. The 2021 design instead has a one-stage axisymmetric blower, axial coolers integral to the frame and low-maintenance gland seals. — Siemens SGen-3000W 2008 p.2 [OEM-old]; 2021 p.2 [OEM]
- **Why water:** higher conductivity and specific heat raise output per unit volume of winding. Siemens 2021 uses hollow **stainless-steel** conductors in a closed loop "less sensitive to water chemistry (no contact to copper)". — Siemens SGen-3000W 2021 p.2–3 [OEM]
- R1 example of an air/TEWAC package generator: GE 7A6 on the MS6001FA, 82 MVA at 0.85 PF. Largest hybrid water/hydrogen units 600–2,235 MVA: Siemens SGen-3000W, GE GEN-W. — reference course R1 ch. 10 [general-practice]
- **Cooling-family ranges:**

| Family | GE 60 Hz | GE 50 Hz | Siemens | Paired with (GE) | Source | Label |
|---|---|---|---|---|---|---|
| Air | 45–260 MVA | 45–400 MVA | SGen-100A-4P 25–70 MVA (50 Hz) / 25–65 MVA (60 Hz); SGen-100A-2P 25–370 MVA; SGen-1000A 165–350 / 165–310 MVA | LM/TM2500, LM6000, LMS100, B/E/F GTs, small STs (30–320 MW) | GE catalog 10/2025 p.66, p.78; Siemens brochures | [OEM] / [OEM-old] |
| Hydrogen | 282–710 MVA | 280–750 MVA | — (no hydrogen-only Siemens range in sources) | F/H-class (240–605 MW) | GE catalog 10/2025 | [OEM] |
| Water | 408–875 MVA | 670–1,100 MVA | SGen-3000W 540–1,300 MVA (2021) | H-class (530–920 MW) | GE catalog 10/2025; Siemens 2021 | [OEM] |

Full model tables: [data/electrical-equipment](../data/electrical-equipment.md#generator-ranges-by-cooling).

### Which generator goes with which turbine

- Air-cooled: LM2500, TM2500, LM6000, LMS100, B, E and F frames: almost every unit on a 10–60 MW trader's list. Hydrogen: F and H frames. Water: largest H-class. — GE catalog 10/2025 p.78 [OEM]
- LMS100 package generator: 2-pole, 0.85 PF continuous, brushless, NEMA Class F with Class B rise, air-cooled standard with TEWAC option; options for synchronous condenser, PSS, high-inertia generator, black-start diesel package; a 15 kV-rated generator breaker option. — GE LMS100 fact sheet GEA18632B, 10/2013 (decoded) [unverified]
- TM2500 DLE rating assumptions: air-cooled generator, brushless excitation, 0.90 PF, 13.8 kV (60 Hz) / 11.5 kV (50 Hz). TM2500 trailers carry the switchgear and a control house. The TM2500+ (launched 2008) used a Brush 170ER generator, "up to 34 megawatts", 50 or 60 Hz. — GE TM2500 DLE brochure GEA31885B, 03/2025, p.5 [OEM]; GE Energy press release "TM2500+", 2 Dec 2008 [OEM-old]
- Titan 130 offers ODP, TEAAC and TEWAC enclosures. — Solar Titan 130 sheet ©2009 [OEM-old]

### Reading a generator data sheet

Template: Brush BDAX 72-290ER (60 Hz), filed with CAISO. — Brush data sheet, 21 Jun 2011 [OEM-old]

| Item | Value | What it tells a trader |
|---|---|---|
| Frame | BDAX 72-290ER | lets an engineer find drawings and spares |
| Terminal voltage | 13.80 kV | sets switchgear and GSU LV side |
| Frequency / speed | 60 Hz / 3,600 rev/min | 2-pole, must match grid |
| Power factor | 0.850 | MW = MVA × PF |
| Rated output | 70.528 MW, 82.974 MVA | 82.974 × 0.85 = 70.53 MW (derived check) |
| Standard | IEEE C50.13 (IEC 60034-3 counterpart) | design and test basis |
| Rated air inlet temperature | 15.0 °C | rating basis; output vs inlet-air curve supplied |
| Reactances | Xd 240%, X'd 24.6%, X''d 17.6% | fault and stability studies; X''d sets fault current and breaker duty |
| Short-circuit ratio | 0.45 | stability margin |
| Inertia H | 0.83 kW·s/kVA | grid studies |
| Excitation at rated load | 1,040 A at 213 V | exciter/AVR sizing |
| Curves listed | output vs air inlet temperature, capability diagram, efficiency, open- and short-circuit curves, V-curves, negative sequence | should come with any used generator |

IEC 60034-3 has "base capability" and "peak capability" ratings for combustion-turbine generators, tied to coolant temperature. — IEC 60034-3 contents via search [independent]

### Generator condition, failure modes and inspection

**Insulation history and stress** — C. Maughan, CCJ No. 53 (2Q 2017), p.32–36 [trade-press]:
- 1900–1915 natural materials (shellac, mica flake, paper), adequate to about 10–15 MW; 1915–1950 asphalt-mica, which puffed above roughly 95C copper temperature and ended above about 25 MW in the 1950s; thermosets (polyester, then epoxy) from the 1950s.
- Slot electromagnetic force rose from 2–3 lb/in. before 1950 to about 110 lb/in.; electrical stress from about 45 V/mil to more than 90 V/mil. Electrical duty scales roughly with the ninth power of stress: doubling stress ≈ 512× duty.
- Groundwall mica tape about 7 mils; global VPI popular since the mid-1990s for machines up to about 500 MW. A good groundwall fails in hundreds of hours above about 200 V/mil in the lab; most designs run below about 70 V/mil and "will not fail in 100 years".
- Hard thermosets need tight slot wedging, crack under sudden short circuits, tolerate over-temperature better.
- Overload forces rise with the square of current. Slot RTDs on indirectly cooled windings are inaccurate for loading decisions.

**Failure mechanisms** (photo gallery) — Maughan, CCJ No. 53, p.36–40 [trade-press]: shorted strand groups; slot grounding paint destroyed by PD (worst at the hot end); burning at grading/grounding paint junctions; PD at end-arm gaps narrower than about 0.375 in.; loose wedges and slot vibration with sparking; end-winding vibration, dusting, failed connections; loss of clamping on connection rings; mica cracks after a sudden short circuit; rainwater arcing; a lost lock plate damaging phase-joint insulation.

**Tests** — Maughan, CCJ No. 53, p.41–42 [trade-press]; EPRI 2017 [independent]:
- Skilled visual inspection (a shift or more) is the best single tool.
- Megger (insulation resistance) plus polarization index (PI) "at every convenient opportunity".
- Hipot is powerful but controversial: a failed test can force a long outage; EPRI notes open questions after about 100 years of use and studies VLF equivalence (EPRI p.145, p.151).
- Power factor/tan delta of limited use; PD and EMI need expert interpretation and work best as trends against a baseline (two couplers per phase with time-of-flight discrimination help; EM signature analysis covers 30 kHz to 100 MHz). — EPRI p.157, p.226 [independent]
- On-line monitors: flux probe, shaft voltage and current (detects shorted stator laminations), rotor ground, PD, EMI, RF, end-winding vibration. — EPRI p.146–157 [independent]
- Robotic rotor-in inspection can do wedge-tightness and EL CID core tests, but is expensive and may still lead to rotor removal. Rewedging is often done when not needed; if only end wedges are loose, replace only those. — Maughan p.42 [trade-press]
- GE services: robotic air-gap and retaining-ring scans with rotor in place, bump test (end-winding vibration), UT stator cooling-water flow test, CUPROPLEX online copper-oxide removal, APLETEC water-box leak repair, FlexPACKs for cycling duty; service range 20 to 1,090+ MVA; 1,000+ rewinds in the last decade; units ship with rotor installed; rotor need not come out for planned maintenance. — GE catalog 10/2025 p.22, p.28–29, p.66 [OEM]
- FT8 generator vendor advice: leave dirt in place at the first inspection (it is diagnostic); calibrated-hammer bump test; EL CID; DC leakage and PI. — CCJ No. 81 (2025) p.87–90 [trade-press]

**Inspection intervals: a philosophy, not one number**

| Scheme | Interval | Date | Source | Label |
|---|---|---|---|---|
| GE GEK 103566, first issue | minor every 30 months (end shields off); major every 60 months (field removed); first major one year after commissioning | 1994 | R. Ilie in CCJ No. 53, p.62 | [trade-press] |
| GEK 103566 | robotic inspection allowed instead of field removal | 2002 | same | [trade-press] |
| GEK 103566 | up to two years flexibility on first major, by hours and starts | 2003 | same | [trade-press] |
| GEK 103566 Rev J | intervals tied to GT/ST hours and starts, whichever first; some plants 6–10 years between majors; turning-gear fretting acknowledged; flux probe preferred for shorted turns | 2014 | same, p.63 | [trade-press] |
| GEK 103566 Rev L | rotor removed only when a repair needs access; "borescopic" (manhole/cooler opening) and "robotic" inspections replace minor/major | 2017 | same, p.63 | [trade-press] |
| BRUSH ladder | annual or 8,000-h minor; Level 1 at 25,000 h (partial disassembly); Level 2 at 50,000 h (bearings, end windings); Level 3 at 100,000 h (rotor out, full stator tests) | 2024–25 | ProEnergy PEC2024 via CCJ No. 81, p.101–102 | [trade-press] |
| Brush OEM (forum quote) | rotor-out at 50,000 h; robot crawler test might let the major slip to 100,000 h | 2024–25 | user forum, CCJ No. 81, p.61–62 | [trade-press] |

Field data from the same forum (CCJ No. 81, p.61–62) [trade-press]:
- One site pulled all 8 rotors at 12 years (12–15k hours, 5,500–6,000 starts); they only needed cleaning.
- One site did its first rotor-out at 138k hours after inspections at 50k and 100k with a robotic generator inspection system (RoGIS); findings were minimal. Others call RoGIS potentially "unreliable".
- 7EA rewind at about 2,000 starts, under 15,000 hours, about 30 years; heaters offline "seems to matter"; turning-gear hours also count.
- Change jacking-oil hoses every five years at minimum. Exciter-frame bolts snapped after over-torquing on reassembly after one rotor-out.
- Ilie warns a defect cheap to fix at five years may fail catastrophically before ten. — CCJ No. 53, p.63 [trade-press]

**Rotor and core issues** — EPRI catalog, June 2017 [independent]:
- Retaining rings are "the most highly stressed components in the entire turbine and generator-rotor system" (p.96). 18Mn-5Cr rings (used until the mid-1980s) are prone to stress-corrosion cracking with moisture; GEK 103566J asks for replacement or more frequent inspection (CCJ No. 53 p.63). 18Mn-18Cr rings: no time-based generic issues; about 10% had some damage, nearly half arcing to rotor or amortisseur (driven by negative-sequence pulsating torque), then fretting; SCC about 0.5%, only in halogen or sulfur environments (p.93, p.96–97, p.217). A review of 172 rotors and 344 rings in Australia and New Zealand studied higher arc damage there (p.94).
- Separate issue: SCC of magnetic 4340-steel retaining rings on EM generators (FT8 slide, CCJ No. 81 p.90) [trade-press]. Do not merge with 18-5/18-18 rings.
- Port Washington Unit 1, 1998: turbine-end 18Mn-18Cr ring cracked by fretting fatigue from sub-synchronous torsional interaction with a nearby steel mill; similar failure at Comanche Unit 2 (p.231).
- Near-bore regions of generator rotors fail by low-cycle fatigue from startups, not creep; boresonic practice ranges from never to every 10 years (p.219). Shorted turns after a rewind are "not unusual"; high-speed-balance facilities preferred (p.95). Dovetail fretting cracks depend on rotor design, not OEM (p.91). Shaft keyway cracks under shrunk-on couplings can be inspected in place with phased-array UT (p.204).
- Deely #1 core (San Antonio): over 90% tightness in 1992 to 80% of wedges loose and 45% tightness in 1998; lamination shorts after rewedge; stator retired 2001 (p.87–89).
- Stator cooling water: H₂ into water, leaks out, internal plugging; keep H₂ purity above 98% if gas-to-water leaks; low-DO systems below 50 ppb, high-DO above 2 ppm; the intermediate range releases plugging copper oxide (p.27–28, p.80–85).
- Cycling speeds generator ageing; two-shift peakers may need rewinds (p.79).
- Siemens: emergency starts without lift oil can damage bearings; bonded core "donuts" cut restack time from more than 100 days to as few as 20; a compact loop-test kit needs 480 V at 100 A instead of 4,160 or 6,900 V at 100–700 A. — Siemens update in CCJ No. 53, p.58 [vendor-claim]
- Peaker reliability context: across 23 peaking LMS100s (Nov 2015–Oct 2016), the generator caused 4% of forced-outage incidents and 1% of forced-outage hours. — ORAP data in CCJ No. 53, p.80–81 [trade-press]

Generic outage structure and records: [concepts/maintenance-and-life](maintenance-and-life.md), [concepts/records-and-inspections](records-and-inspections.md).

### Medium-voltage switchgear

- Metal-clad cabinets holding breakers, protection relays, CTs/VTs and metering, usually 5–38 kV class. On a package it carries the generator breaker, auxiliary feeders and protection relays. — course research note H3 §4.3 [general-practice]
- Supply: switchgear ≈ 44 weeks average (Q2 2025); HV switchgear and MV breakers "are running short, too". Siemens Energy's new North Carolina grid-equipment hub is sold out for its first two years. — Wood Mackenzie via POWER, 2 Jan 2026 [analyst]; Utility Dive, 17 Nov 2026 [trade-press]
- **7EA lesson:** original GE Magne-Blast and PACS generator breakers on 7EAs were often under-rated with cooling problems; cheap glastic stand-offs caused tracking failures in bus ducts and accessory compartments. A "retrofill" (new cell plus breaker; "retrofit" = breaker only) installs a 5,000-A, 63-kA self-cooled breaker in under a week per position. — CCJ No. 81 (2025), p.104–106 [trade-press]
- Plant HV breakers in permits are SF₆-insulated; SF₆ leakage counts in GHG totals: 150 lb at 0.1% leak (Mariposa), 85 lb at 1% (La Luz). — Mariposa FDOC, BAAQMD, Nov 2010, p.35 [permit]; La Luz Title V application, NMED, Feb 2022, p.36 [permit]

### The generator circuit breaker (GCB)

- **Why special:** between generator and GSU, fault currents are very high and carry a large DC component (high X/R, because generator reactance is mostly inductive), so current zeros are delayed and interruption is hard. — course research note H3 §4.2 [general-practice]
- **Standard:** IEEE C37.013, now IEC/IEEE 62271-37-013:2021, covering generator breakers from 1 kV to 38 kV. — IEC webstore [independent]
- **Practical benefit:** the plant synchronizes and trips the generator on the MV side while the GSU stays energized and keeps feeding auxiliaries through the unit auxiliary transformer; it also clears generator-fed faults faster, protecting the GSU. — [general-practice]
- **Sizes:**

| Breaker | Rating | Application | Source | Label |
|---|---|---|---|---|
| Siemens GMSG-GCB | 15 kV, up to 63 kA short-time, up to 4,000 A fan-cooled, IEEE C37.013 | 10–80 MW machines, standard metal-clad switchgear | Siemens page, accessed 11/2026 | [OEM] |
| Siemens 3AH36/37/38 | up to 500 MVA and 110 kA | larger units | Siemens page, accessed 11/2026 | [OEM] |
| GE Vernova GCBs | to 30,000 A naturally cooled, 40,000 A enhanced cooling; "3,000+ GCB installations" | plants 50–1,500 MW | GE Vernova Grid Solutions page, accessed 11/2026 | [OEM]; benefits "increased availability, enhanced protection and simplified operations" [vendor-claim] |
| 7EA retrofill breaker | 5,000 A, 63 kA, self-cooled | 7EA generator cells | CCJ No. 81, 2025 | [trade-press] |
| LMS100 option | 15 kV-rated generator breaker | LMS100 package | GE LMS100 fact sheet 10/2013 (decoded) | [unverified] |

So a 10–80 MW aero or industrial unit can use a GCB inside a normal-looking 15 kV lineup; large frames need dedicated high-current GCBs. — course research note H3 §4.2 [course-synthesis]

### The generator step-up transformer (GSU)

- **Role:** steps package generator voltage (11–13.8 kV) to transmission (for example 115–138 kV, or up to 500 kV). One per unit, or one per pair. — course research note H3 §4.4 [general-practice]
- **Example:** GE TM2500 packaged substation: 2 × 42 MVA GSU containers at 60 Hz (13.8 kV secondary) feeding a 145 kV-class GIS (138/115 kV at 60 Hz; 132/110 kV at 50 Hz), 40 kA short-circuit, 650 kV BIL; at 50 Hz the GSU is 35 MVA at 11.5 kV. GE claims site installation and commissioning fall "from 3-4 months to 3-4 weeks" and installation cost by "up to 50%". A "conventional" TM2500 substation lists PCR control building, collector bus, MV auxiliary transformer, GSU with monitoring, HV breaker, disconnect, PTs and surge arrester. — GE eBOP brochure GEA12798A, 2014 [OEM-old]; time/cost claims [vendor-claim]
- **Real plants:** Pico (2×LM6000PC Sprint combined cycle): three-winding step-up transformers with the STG sharing one (CEC Pico Staff Assessment, 03/2003, p.14), but the TSE section describes a dedicated 13.8/115 kV transformer per generator (p.355); a new three-breaker 115 kV SF₆ switchyard loops in the Kifer–Scott 115 kV line. Mariposa: 13.8 kV → 230 kV, 0.7-mile line to Kelso. — Pico CEC Staff Assessment, Mar 2003 [permit]; Mariposa FDOC, Nov 2010 [permit]. Full plant data: [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md).
- **Market (Wood Mackenzie data):**

| Metric | Value | Period | Source | Label |
|---|---|---|---|---|
| GSU lead time | ≈144 weeks (≈2.8 years) | Q2 2025 | WoodMac via EEPower, 27 Aug 2025 | [analyst] |
| Power transformer lead time | 128 weeks (≈2.5 years) | Q2 2025 | same | [analyst] |
| GSU demand growth | +274% | 2019–2025 | EEPower 2025; POWER 2026 | [analyst] |
| Power transformer demand growth | +116% | 2019–2025 | same | [analyst] |
| Power transformer supply deficit | 30% (projection) | 2025 | same | [analyst] |
| GSU price | +45% | since 2019 | POWER, 2 Jan 2026 | [analyst] |
| Power transformer price | +77% | since 2019 | POWER, 2 Jan 2026 | [analyst] |
| Tariffs | up to 50% on some transformer imports; expanded Section 232 steel and aluminium duties | 2025–26 | POWER, 2 Jan 2026 | [trade-press] |

- **Counter-view:** "some brokers suggest there is no real shortage and that, if there is a crisis, it stems from procurement blinders": remanufactured and stock units exist for buyers willing to adapt specs. Used and refurbished GSUs are tradeable items. — POWER, 2 Jan 2026 [trade-press]
- **Utility tenders specify GSUs separately** (Entergy 2020 CCGT RFP scope book, "Attachment A-21 – GSU Transformer Specification"). — Entergy RFP Appendix B-5, 2020 [independent]
- **Supply strategies:** PROENERGY says it keeps a "continual 2 GW slot reservation for generators, generator step-up transformers, and switchgear". — PROENERGY Turnkey Projects brochure, Jan 2026 [vendor-claim]
- **Matching a GSU (four checks):** LV kV = generator kV; HV kV = grid kV; MVA ≥ generator MVA; right frequency. — [course-synthesis]
- Lead-time canonical home: [data/lead-times](../data/lead-times.md); prices: [data/prices](../data/prices.md).

### Electrical scope: package, eBOP, turnkey

No standard industry scope matrix exists; read the scope and exclusions lists. — course research note H3 §5 [course-synthesis]

| Usually in the package | Often optional or electrical balance of plant (eBOP) | Turnkey |
|---|---|---|
| generator with exciter/AVR; unit controls; generator protection relays; auto-synchronizer; DC batteries | GCB / MV switchgear lineup; GSU; HV breaker, disconnects, surge arresters; auxiliary transformer; MCCs and LV switchgear; plant DC system; grounding; cable; control building | everything to the grid connection |

- Titan 130 package includes: generator, solid-state voltage regulation, generator control with automatic synchronization (manual optional), kW control option, bearing and winding temperature monitoring, 120 VDC battery and charger, direct-drive AC start system. — Solar Titan 130 sheet ©2009 [OEM-old]
- GE LM6000 ratings state "balance of plant equipment excluded", showing how narrow the core package is. — GE LM6000 product page (search excerpt) [OEM]
- GE sells eBOP as a "packaged substation" (GSU, GIS, CTs/VTs, disconnects, protection and control, HMI). — GE eBOP brochure 2014 [OEM-old]
- GE scope ladder: Equipment Only (equipment performance guaranteed) → Engineered Equipment Package (CC performance, operability, near-field acoustics) → Turnkey (plant emissions, far-field acoustics, commercial operation date). — GE catalog 10/2025 p.14–15 [OEM]
- PROENERGY turnkey bundles aero engine, generator package, GSUs, switchgear and BOP, with delivery voltage up to 500 kV. — PROENERGY brochure, Jan 2026 [OEM]
- LM2500XPRESS: 27 electrical interconnects vs 130+ for a traditional plant. — GE catalog 10/2025 p.58 [OEM]
- Whole-package scope: [concepts/packages-and-scope](packages-and-scope.md).

### Where the megawatts are measured

1. **Gross at generator terminals:** Solar quotes Titan 130 efficiency "measured at generator terminals"; GE 2017 catalog aero GT ratings are gross at terminals (unity PF, no inlet/exhaust losses).
2. **Net of auxiliaries:** GE LMS100 factsheet (net plant); GE Vernova aero package ratings are net ISO including inlet/exhaust losses, excluding BOP.
3. **Net at the GSU high side**, after transformer losses: ProEnergy PE6000 48,972 kW net per unit, with "auxiliary loads ... and generator step-up transformer (GSU) losses measured at the high-voltage bushings".

Output falls at each step; differences are several percent. — Solar ©2009 [OEM-old]; GE 2017 catalog [OEM-old]; GE Vernova catalog 10/2025 [OEM]; PROENERGY Jan 2026 [OEM]. Gross vs net detail: [concepts/ratings-and-performance](ratings-and-performance.md).

### Protection and interconnection

- Protection relays sit in the MV switchgear; generator protection and auto-synchronizer are normally in the package; the sync-check relay is device 25. — course research note H3 §5.1, §6.1 [general-practice]. No sourced relay function list or settings exist in the inputs (gap).
- Interconnection studies: power flow, N-1 and short circuit. Pico's System Impact Study found no new overloads, but two 115 kV breakers at other substations would be overstressed and need replacement. — Pico CEC Staff Assessment, Mar 2003, p.14, p.355–356 [permit]
- Reactive requirements and capability curve: [concepts/electrical-basics](electrical-basics.md#grid-rules-on-reactive-power). Generator PF must be wider than the POI requirement because the GSU absorbs vars. — CAISO white paper, 4 Oct 2019 [gov]
- Black start: Orange Grove (2×LM6000PC Sprint) can start "with no external energy source using only its on-site power generator", via a 965 bhp Cummins GTA38-G2 gas engine limited to 0.5 h/day and 52 h/yr testing. — Orange Grove CEC petition, Aug 2021, p.2–3, p.52–53 [permit]
- Generator X''d, short-circuit ratio and inertia H feed the buyer's fault and stability studies (Brush sheet values above).

### Synchronous condenser duty

- TVA put 10 LM6000 units in service with SSS 240T clutches integrated into the speed-reducing gearbox; TVA expects 2–4 units to run continuously as synchronous condensers when not generating, and 16 more units at Kingston (up to 850 MW). — SSS Clutch case study, 2022 [vendor-claim]. GE lists 16 LM6000VELOX units at Kingston. — GE catalog 10/2025 p.11, p.13 [OEM]
- First LM6000 synchronous condenser: ATCO Power's Poplar Hill, Alberta; GE retrofitted the clutch module on site in about 30 days. — GE press release 2003, via Power Engineering (search excerpt) [OEM-old]
- LMS100: clutch allows synchronous-condenser operation at zero fuel and an 8-min return to full real power. — GE catalog 10/2025 p.56 [OEM]
- Failure case: FT8 units suffered rotor lock-ups and tie-rod failures from poor lubrication during synchronous condensing (windmilling); fixes include SSS clutches, supplemental lube, seal replacement at every hot-section inspection. — CCJ No. 81 (2025), p.85–86 [trade-press]

### Data-center electrical stresses

- SemiAnalysis reported AI loads at xAI's Colossus 1 jumping 10–20 MW several times a second, exciting torsional modes and "eating up turbine-generator shaft life"; xAI added a first phase of 150 MW of Tesla Megapacks. — SemiAnalysis, 10 Sep 2026 [analyst]; The Register, 8 May 2025 [trade-press]
- NVIDIA and partners flag GPU swings around 2–3 Hz, "close to known resonant modes of turbine-generator shafts", and utility specs capping oscillation energy in the 0.1–20 Hz band. — Choukse et al., arXiv 2508.14318, Aug 2025 [independent]
- GE Vernova recommends EMT studies, damping, torsional protection and monitoring, plus batteries. — GE Vernova "Scaling power for AI", ©2026 [OEM]
- Sub-synchronous torsional interaction already cracked a retaining ring at Port Washington (1998, steel-mill load). Insurers now require torsional testing and monitoring; rotor replacements creating "hybrid" trains need torsional testing at startup. EPRI's wireless strain-based torsional sensor ran 10 unit-months on two units with no significant reliability problems. — EPRI 2017, p.161–163, p.173, p.231 [independent]
- Full data-center context: [concepts/data-center-power](data-center-power.md), [cases/data-center-projects](../cases/data-center-projects.md).

### Application note: floating power plants

Gensets and gas turbines on ships and barges are a niche export market where frequency, voltage and shore connection must be matched. — CE Delft, "Summary assessment of the status of floating powerplants" (for Oceankind), July 2022 [independent]
- **Types:** powerships (self-propelled, mostly converted bulk carriers, carry IMO numbers, must meet ship rules plus plant rules) and powerbarges (no propulsion, usually purpose-built, no IMO number, local land permits). Shallow draft; moor near coasts, ports, cities, rivers (p.16–17, p.26).
- **Scale:** 24 powerships, 69 powerbarges and 2 nuclear FPPs; typical 30–500 MWe; median 125 MWe (powerships) and 70 MWe (barges); just under 10 GW fossil, about 0.1% of global capacity (p.5, p.21–24). Karpowership: 24 units, more than 4,100 MW, 25 more in the pipeline totalling 4,400 MW; orderbook would raise global FPP capacity about 50% (p.5, p.21, p.24). Power Barge Corporation (Houston, founded 2000): 58 owned barges, more than 4,400 MW (Table 3 counts 68: 58 owned, 4 for sale, 6 recently sold) (p.21, p.23). Cuba's whole installed capacity in 2020 was 6,661 MW (p.21).
- **History:** SS Jacona 1931 (two 10 MW generators, New England storms and peaks); USS Saranac (1942 oiler, converted after WWII); Sturgis (Liberty ship converted in the 1960s into the first floating nuclear plant, MH-1A; Panama Canal Zone 1968–1976, or 1968–77 in the report's Table 9; scrapped 2015–2019); Karpowership fleet from 2007 (p.19).
- **Technology:** each engine drives its own generator (genset); large Karpowerships carry up to 21 gensets; ABB a regular generator supplier, GE supplies transformers; auxiliaries include transformers plus cable to shore (p.22, p.27–28).
- **Electrical examples:** Osman Khan: 24 × 18.32 MW Wärtsilä engines plus 30 MW steam turbines, 470 MW; dual-fuel HFO/NG; about 8 weeks of fuel; substation 100–420 kV; supplied 450 MW (about 26% of Ghana's generation) at Tema 2017–2019 under a 10-year 450 MW PPA, then moved to Sekondi (p.81–82). Shark class: 6 to 19 gensets, 115–216 MW, about 2 weeks fuel, 70–170 kV, "50/60 Hz" (p.86–99). Seal class: 2 gensets, 35–40 MW, 36–170 kV (p.108–119). Converted supply ships list shaft generators at 440 V / 60 Hz or 400 V / 50 Hz (p.94, p.111).
- **Data error:** Khan-class sheets list "Frequency 42 Hz" (p.81–86). Not real.
- **Efficiency claims:** Wärtsilä 4-stroke about 50%; E-cap 45%; MAN engines plus ST about 60%; Siemens SeaFloat SGT-800 combined cycle 150–300 MW 54.18% (false precision), 600 MW 61% (60% in Table 12); SeaFloat 150 to more than 650 MW with NOx below 25 ppm (p.54–55) [vendor-claim].
- **CO₂ (g/kWh):** floating Wärtsilä 578–695, E-cap 601–642, MAN 482–579, Siemens 482–641; land benchmarks coal 947–965, best NGCC about 400, island diesel gensets 533 (at 49%), 2018 grid averages about 600 (China, India, SE Asia), 400 (US), 250 (Europe). Conclusion: FPPs roughly equal land fossil plants per kWh (p.47–56). Report's diesel genset CO₂ "0.710~0.932 gCO₂/kWh" should read kg (710–932 g/kWh, consistent with Table 14's 533–930); its Table 11 fuel factors (3,762 / 3,436 / 3,651 kgCO₂/kg for HFO, MGO, LNG) are implausible against typical factors of about 3.1–3.2 (oil fuels) and about 2.75 (LNG) [general-practice]. Coal is quoted three ways: 947–965 (p.47), 500–965 (Table 14) and 500–964 (p.54).
- **Local emissions:** Wärtsilä follows MARPOL Annex VI: SOx 0.5% fuel sulphur (0.1% in ECAs); NOx 7.7–14.4 g/kWh (2–3.4 g/kWh in ECAs); SCR where land rules require (p.55–56). MARPOL sulphur caps 4.50% before 2012, 3.50% from 2012, 0.50% from 2020, 0.10% in ECAs from 2015; NOx Tier I/II/III 9.8 / 7.7 / 1.96 g/kWh for engines of 2,000 rpm and above (p.35). ECAs: Baltic, North Sea, North America, US Caribbean.
- **Regulation:** no global FPP rule; World Bank ESS #3 and WBG EHS Guidelines as minimum; IMO-numbered ships (often above 400 GT) under MARPOL (Annex I 15 ppm OWS limit; Annex VI) and SOLAS (stated above 300 GT); class rules (BV, ABS) still evolving and exclude power equipment unless requested. Underwater noise 120–170 dB disturbs, above 170 dB injures; a cargo ship is about 192 dB (p.32–37).
- **Cases and accidents:** Dominican Republic Ozama river barges since 1989, plus a ~280 MW barge at Boca Chica; South Africa RMIPPP Karpowership projects refused environmental authorisation; Pakistan Kaya Bey and Alican Bey (2010–11, five-year term) contracts annulled, 2017 ICSID award to Karpowership, settled 2019 (p.37–40). Iloilo barge explosion July 2020 spilled about 12,000 gallons; Typhoon Haiyan 2013: a 32 MW NAPOCOR barge with 1,400 m³ HFO broke loose (p.59).
- **Fuels and future:** LNG via FSRU ("power island"); Karpowership first LNG-to-power in Indonesia 2020, aiming to lift gas/LNG share from 50% to 80% by 2025; Siemens Energy's Estrella del Mar III reached Santo Domingo April 2021; e-ammonia first commercial use around 2030 and most abundant marine fuel around 2040 per UMAS (p.30–31).
- **Floating nuclear:** SMRs 10–300 MWe, refuel every 2 to 10 years; Akademik Lomonosov commercial May 2020, two KLT-40S on a 21,500 t barge ("two 35 MW(e)" in text vs "38.5 MWe" in table); 14 concepts listed (p.39–44).
- **Screening tools:** a 12-item criteria checklist and 19 warning signs (e.g. older than 20 years, HFO without exhaust treatment, no oily-water separator, visible smoke, dead fish, long lock-in contracts) (p.6–10). Data are 2021–22; statuses have moved on. Client is an ocean philanthropy (environmental-risk framing).

## Figures

Core numbers (more in [data/electrical-equipment](../data/electrical-equipment.md)):

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| GSU lead time | ≈144 weeks | US average, new | Q2 2025 | WoodMac via EEPower 27 Aug 2025 | [analyst] |
| MV switchgear lead time | ≈44 weeks | average | Q2 2025 | WoodMac via POWER 2 Jan 2026 | [analyst] |
| GE air-cooled generator | 45–260 MVA (60 Hz), 45–400 MVA (50 Hz); up to 98.9%/98.8% eff. (50/60 Hz); up to 21/18 kV | family range | 10/2025 | GE catalog p.66, p.78 | [OEM] |
| GE H₂-cooled generator | 282–710 MVA (60 Hz), 280–750 (50 Hz); up to 99.0%/99.02%; up to 23/26 kV | family range | 10/2025 | GE catalog | [OEM] |
| GE water-cooled generator | 408–875 MVA (60 Hz), 670–1,100 (50 Hz); up to 99.08%/98.98%; up to 24/25 kV | family range | 10/2025 | GE catalog | [OEM] |
| GE installed base | more than 12,200 turbine generators; availability "0.38% above the industry average" | — | 10/2025 | GE catalog p.66–67 | [OEM]; availability [vendor-claim] |
| Siemens SGen-100A-2P | 25–370 MVA air-cooled; up to 98.9%; more than 1,900 references | — | c. 2016–18 | Siemens brochure | [OEM-old] |
| Siemens SGen-3000W | up to 1,300 MVA, up to 99%, up to 27 kV | — | 2021 | Siemens Energy fact sheet | [OEM] |
| Siemens GMSG-GCB | 15 kV, 10–80 MW, 63 kA, 4,000 A | — | accessed 11/2026 | Siemens page | [OEM] |
| TM2500 GSU | 42 MVA / 13.8 kV (60 Hz); 35 MVA / 11.5 kV (50 Hz) | per TM2500 | 2014 | GE eBOP brochure | [OEM-old] |
| PE6000 net | 48,972 kW | net at HV bushings | Jan 2026 | PROENERGY brochure | [OEM] |
| 7EA generator rewind | ≈2,000 starts, <15,000 h, ≈30 years | one forum case | 2025 | CCJ No. 81 | [trade-press] |

## What it means for a deal

1. **List electrical scope line by line:** generator, GCB, MV switchgear, GSU, auxiliary transformer, HV breaker. "Complete package" means nothing until you see that list. — [course-synthesis]
2. **Electrical scope is value.** A package with its own documented GSU and switchgear can be worth far more than the turbine alone, because those items can take longer to get than the turbine (GSU ≈144 weeks; new LM6000 3–5 years quoted in 2025, aeros about 40 months in 2026). — WoodMac Q2 2025 [analyst]; IEEE Spectrum, 20 Oct 2025 [trade-press]; Enverus via PGJ, Sep 2026 [analyst]
3. **Two "complete" LM6000 PF offers** [illustrative]: A includes generator, GCB and MV switchgear, GSU and controls; B includes generator and controls, switchgear and GSU "by others". For many buyers B's missing line is the hardest part of the project to source. Value favours A.
4. **A missing GSU can sink a schedule:** in a 2027 delivery plan, a 144-week GSU ordered at contract arrives too late. — [course-synthesis]
5. **Used or remanufactured GSUs are tradeable on their own** for buyers willing to adapt specs. — POWER, 2 Jan 2026 [trade-press]
6. **Generator condition is a value item:** rewind or rotor-out costs and outage time land on the buyer; starts and idle storage (heaters off) age windings. — CCJ No. 81 [trade-press]; [course-synthesis]
7. **Clutch-equipped units** can earn as synchronous condensers (TVA LM6000s), adding value for some buyers. — SSS Clutch 2022 [vendor-claim]

## Traps and red flags

- **"Complete package" with "switchgear and GSU by others".** — [course-synthesis]
- **MW measured at the wrong point:** gross terminal MW compared with a net-at-HV-bushings figure. Ask "MW measured where, at what ambient, at what PF?" — course research note H3 §5.4 [course-synthesis]
- **GSU that does not match:** wrong LV kV (11.5 vs 13.8 kV), HV kV, MVA below the generator's, or 50 Hz design. A 50 Hz TM2500 GSU is 35 MVA, not 42. — GE eBOP 2014 [OEM-old]
- **Hydrogen-cooled generator offered as a simple swap:** it brings seal-oil, gas purity and safety systems to inspect. — Siemens 2008 [OEM-old]; [course-synthesis]
- **TEWAC generator for a dry site:** needs site cooling water. — Siemens SGen-100A-4P 2013 [OEM-old]
- **No insulation test history or rewind record** on a used generator, or a unit stored without heaters. — CCJ No. 81 [trade-press]
- **Out-of-phase or 180° sync events** in the log without post-event inspection of generator, coupling, gearbox and GSU. — IEEE PSRC J20, 2024 [independent]
- **Old 7EA-era generator breakers** (Magne-Blast, PACS): often under-rated; budget a retrofill. — CCJ No. 81 [trade-press]
- **18Mn-5Cr retaining rings** on an old generator: stress-corrosion prone; needs inspection or replacement. — EPRI 2017; GEK 103566J [independent]/[trade-press]
- **Broker GSU "shortage" pitch:** stock and remanufactured units exist; price against them. — POWER, 2 Jan 2026 [trade-press]

## Questions to ask

1. Scope and exclusions list naming generator, exciter/AVR, GCB, MV switchgear (voltage class, interrupting rating), GSU (MVA, LV/HV kV, Hz, impedance, cooling, age), auxiliary transformer, HV breaker, protection relays.
2. Generator nameplate photo and electrical data sheet; capability curve; open- and short-circuit test curves; V-curves; output vs air-inlet temperature curve.
3. Latest insulation resistance and PI readings, PD or hipot results, rewind history, rotor-out history and findings, retaining-ring material.
4. Starts and hours on the generator (not just the turbine), turning-gear hours, storage conditions (were heaters on?).
5. Exciter and AVR model; brushless or static; brush and collector condition if static.
6. Cooling type (ODP/TEAAC/TEWAC/H₂); for TEWAC, cooling-water requirement; for H₂, seal-oil and purity system records.
7. Event logs: trips, faults, out-of-phase or failed synchronizations, with inspection reports.
8. GSU: oil test (dissolved gas) history and nameplate [general-practice]; is it new, used, remanufactured?
9. Where is net MW measured in the seller's rating, and at what PF?
10. Is a clutch fitted (synchronous condenser capability)?

## Conflicts and gaps

- **GSU lead time:** 144 weeks (WoodMac Q2 2025, EEPower) vs a search summary of 143 weeks (slight quarter-on-quarter fall) vs one article claiming "surpassed 160 weeks by Q1 2026" (uncorroborated). Use "about 2.5–3 years (WoodMac, Q2 2025)".
- **Robotic vs rotor-out inspection:** EPRI (2000) found limited-access inspections "comparable and very often superior" to rotor-out; Ilie (2017) says a robot is "unlikely to meet the quality level of a direct visual inspection"; Maughan calls it expensive and possibly leading to rotor removal anyway. Present both sides.
- **Rotor-out interval:** 50,000 h (Brush recommendation quoted on forum) vs BRUSH Level 3 at 100,000 h vs GEK 103566 repair-driven only. Model and philosophy differences; quote no single "correct" interval.
- **Global VPI reliability:** Siemens claim of no insulation-caused failures vs AGTServices ad; both interested parties.
- **Hipot:** a judgment call (Maughan, EPRI).
- **Resin choice:** Maughan's labelled-controversial opinion that resin type matters little.
- **18Mn-18Cr inspection:** some OEMs want time-based inspection; EPRI found damage event-driven.
- **SGen-3000W 2008 vs 2021:** ratings 600–1,270 MVA vs up to 1,300 MVA (540 MVA lower bound on cover); voltages, PF, blower, coolers, seals and excitation all changed. Cite 2021 as current.
- **SGen-1000A 2008 vs 2012:** PF 0.85 vs 0.8–0.9; efficiency "up to 98.94%" (2008 "world record") vs ">98.8%". The 1000A band (165–350 MVA) is fully covered by SGen-100A-2P (25–370 MVA), suggesting rebranding (inference).
- **Stator cooling conductor:** hollow copper (wymhacks) vs hollow stainless steel (Siemens 2021). Both exist; for SGen-3000W follow Siemens.
- **SGen-3000W dimensions** 4.2–4.5 m by 10–12 m (wymhacks) are unpublished by Siemens: unverified.
- **Pico transformers:** three-winding units shared with the STG (p.14) vs a dedicated 13.8/115 kV transformer per generator (p.355).
- **Gaps:** no dated public lead time or price for 30–60 MVA turbine generators; no sourced relay function list, isolated-phase bus or auxiliary-transformer sizing figures; no acceptance values for insulation tests; no GSU condition-test guidance in the inputs.

## Sources

- Wood Mackenzie Q2 2025 data via EEPower, "Transformer supply chain woes persist as energy demand grows", 27 Aug 2025 [analyst]
- POWER magazine, S. C. Patel, "Transformers in 2026: Shortage, Scramble, or Self-Inflicted Crisis?", 2 Jan 2026 (citing WoodMac/ACP Sep 2025) [trade-press]
- Utility Dive, 17 Nov 2026 (Siemens Energy North Carolina hub sold out) [trade-press]
- GE Vernova, "Gas Power Products and Services" catalog GEA35421, 10/2025 [OEM]
- GE Digital Energy, "Packaged Substations for TM-2500 Application" GEA12798A, 2014 [OEM-old]
- GE Vernova, TM2500 DLE brochure GEA31885B, 03/2025 [OEM]
- GE LMS100 (60 Hz) fact sheet GEA18632B, 10/2013, decoded from EIPC report appendix [unverified]
- GE 2017 "Gas Power Systems" catalog, 12/2016 [OEM-old]; GE LM6000 product page (search excerpt) [OEM]
- GE press release on Poplar Hill LM6000 clutch, 2003, via Power Engineering [OEM-old]
- GE Vernova, "Scaling power for AI", ©2026 [OEM]
- Siemens, GMSG-GCB product page, accessed 11/2026 [OEM]
- GE Vernova Grid Solutions, "Generator Circuit Breakers" page, accessed 11/2026 [OEM]
- IEC/IEEE 62271-37-013:2021 listing [independent]
- Siemens SGen-100A-2P (c. 2016–18), SGen-100A-4P (2013), SGen-1000A (2012; 2008), SGen-3000W (2008) brochures [OEM-old]; Siemens Energy SGen-3000W fact sheet, 2021 [OEM]
- Brush Electrical Machines, BDAX 72-290ER data sheet, 21 Jun 2011 [OEM-old]
- Solar Turbines, Titan 130 generator set data sheet, ©2009 [OEM-old]
- GE / Empresa Eléctrica Nueva Esperanza LM6000PD contract, SEC Exhibit 10.11, 26 Sep 2008 [OEM-old]
- PROENERGY, "Turnkey Projects" brochure, Jan 2026 [OEM]/[vendor-claim]
- SSS Clutch, "Case Studies: Tennessee Valley", 2022 [vendor-claim]
- COMBINED CYCLE Journal No. 53 (2Q 2017, "2018 Outage Handbook"): C. Maughan on stator insulation; R. Ilie on GEK 103566; Siemens generator update; ORAP LMS100 data [trade-press]
- COMBINED CYCLE Journal No. 81 (2025), aero O&M: WTUI forum, ProEnergy PEC2024, FT8 users, 7EA breaker retrofill [trade-press]
- EPRI, "Descriptions of Past Research: Steam Turbines-Generators and Auxiliary Systems – 2017", June 2017 [independent]
- IEEE PES PSRC WG J20, "Practices for Generator Synchronizing Systems", Apr 2024 [independent]
- CAISO, "Evaluation of Generator Reactive Capability", 4 Oct 2019 [gov]
- Entergy 2020 CCGT RFP, Appendix B-5 BOT Scope Book [independent]
- Pico Power Project, CEC Staff Assessment, Mar 2003 [permit]; Mariposa FDOC, BAAQMD, Nov 2010 [permit]; Orange Grove CEC petition, Aug 2021 [permit]; La Luz Title V application, NMED, Feb 2022 [permit]
- SemiAnalysis, 10 Sep 2026 [analyst]; The Register, 8 May 2025 [trade-press]; Choukse et al., arXiv 2508.14318, Aug 2025 [independent]
- IEEE Spectrum, "Data Centers Look to Old Airplane Engines for Power", 20 Oct 2025 [trade-press]; Enverus via PGJ, Sep 2026 [analyst]
- CE Delft, "Summary assessment of the status of floating powerplants", July 2022 [independent]
- Reference course R1, ch. 10 (educational guide supplied 11/2026; not fact-checked) [general-practice]
- wymhacks.com, "Alternating Current (AC) Generation", Dec 2025 [unverified]
