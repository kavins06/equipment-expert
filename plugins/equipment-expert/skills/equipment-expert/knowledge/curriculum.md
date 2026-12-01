---
id: curriculum
title: The Power Equipment Trader's Course mapped onto the knowledge base
type: curriculum
covers: [course structure, lesson list, lesson summaries, key takeaways, learning paths, teaching method, Part A Foundations, Part B Machine Families, Part C Will It Fit the Buyer, Part D Evaluating an Offer, Part E Putting It Together, R1 engineering reference]
as_of: 2026-11
related: [quiz, concepts/plant-basics, concepts/gas-turbine-principles, concepts/technology-selection, checklists/offer-screening, cases/transactions-and-offers]
---

# The Power Equipment Trader's Course, mapped onto the KB

## How to use this file

- The course had 28 lessons in five parts (A–E, 4 h 38 min in total) plus a 32:40 engineering reference course (R1). The KB no longer follows lessons; it is organised by what an expert knows. This file is the bridge: for each lesson it gives what the lesson taught, the takeaways, and where that content now lives.
- "KB home" lines list a file and the exact section headings that hold the content. Open those sections to teach or answer; do not teach from this summary alone, because the figures, bases and sources sit in the KB files.
- Figures in this file are short restatements. Their basis, date, source and trust label are in the KB file named next to them. Where a takeaway figure has been refined by the KB (basis, date, correction), the refined version is given.
- R1 was not fact-checked with the trader lessons. Treat its figures as textbook or general practice and prefer the dated, sourced figure where the KB gives one.
- Self-test: [quiz](quiz.md) holds the course's 84 recap questions plus new questions, all tagged to the lesson codes below.

## Course at a glance

| Part | Lessons | Run time | What the part builds |
|---|---|---|---|
| A Foundations | A1–A7 | 64:57 | Power and energy, how a gas turbine works, cycles, datasheet numbers, electricity, packages, the steam side |
| B Machine Families | B1–B8 | 86:36 | The market map, each major model family, recip engines, the electrical side |
| C Will It Fit the Buyer | C1–C5 | 51:45 | Data-center buyers, emissions, fuels, 50/60 Hz, site fit |
| D Evaluating an Offer | D1–D6 | 54:52 | Offer sheets, hours and life, records, condition, value, deal mechanics |
| E Putting It Together | E1–E2 | 20:03 | Four real plants from permit files; one offer screened end to end |
| R1 Engineering reference | R1 | 32:40 | Thermodynamics, compressors, combustion, blades, exhaust diagnostics, generators, auxiliaries, reliability |

Part run times are the sums of the lesson run times below.

---

## Part A: Foundations

### A1 · A power plant in 10 minutes · 9:00

**Summary.** Follows fuel through a real four-unit LM6000 peaker (Mariposa, California) from gas pipe to grid line: fuel to heat, heat to shaft, shaft to electricity. Separates power (MW, a rate) from energy (MWh, an amount) and from capacity, works out a capacity factor, shows why one plant carries several MW numbers (nominal, net, hot-day), compares many small units with one big one, traces the generator-to-customer chain, and introduces the three buyer duties.

**Key takeaways**
- A megawatt is a rate; a megawatt-hour is an amount (1 MW for 1 h). Equipment is sold in MW of capacity; power is often paid per MWh.
- Capacity factor = energy produced ÷ energy at full power all year. A peaker at about 600 h/yr sits near 7% (600 ÷ 8,760).
- One plant, several MW numbers: Mariposa 200 MW nominal, 194 MW net at 59 °F, less again on hot days or at altitude.
- About 40 of every 100 units of fuel energy become electricity in a simple-cycle peaker; the rest leaves as exhaust heat.
- Data centers use on-site generation as backup, bridge or prime power. Always ask how many hours a year the units will run.

**KB home**
- [concepts/plant-basics](concepts/plant-basics.md): Key facts · Power, energy and capacity · Capacity factor · Which megawatts · Prime movers · Multi-unit plants and part load · From the generator to the customer · Buyer duty types
- [concepts/data-center-power](concepts/data-center-power.md): The three jobs
- [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md): Case 2: Mariposa Energy Project — four-unit peaker (Alameda County, CA; BAAQMD App. 20737 / CEC 09-AFC-3, 2010)
- [data/rules-of-thumb](data/rules-of-thumb.md): 1. Units and conversions

### A2 · How a gas turbine works · 9:22

**Summary.** Opens a gas turbine into its three parts (compressor, combustor, turbine) and follows one flow of air through them. Explains why a starter is needed and why the machine then keeps itself turning, how shafts and spools are arranged (single shaft, two spools, free power turbine, gearbox), how aeroderivatives differ from heavy-duty frames, which parts wear fastest, and how inspections follow that wear.

**Key takeaways**
- Half or more of the turbine's work drives its own compressor; only the remainder reaches the generator.
- Shaft layout matters: single shaft (frames, SGT-800), two spools with the LP shaft driving the generator (classic LM6000), or a free power turbine (LM2500, SGT-750, Titan 250). A gearbox sits between turbine and generator when speeds differ.
- The hot section (combustor and first turbine stages) wears fastest; rotating disks are life-limited in cycles, and a trip counts as several normal cycles.
- Aeroderivatives are repaired by swapping the engine; frames are opened in place.
- LM6000 rhythm: borescope every 4,000 h, 450 cycles or once a year (GE, 2010); hot section about 25,000 h; major about 48,000–50,000 h (typical, not guaranteed).

**KB home**
- [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md): Key facts · The open Brayton cycle · Gas generator, power extraction and why it spins itself · Start sequence · Shaft layouts · Compressor · Combustor · Turbine, cooling and blade metallurgy · Aeroderivative, industrial and heavy-duty · What wears out, and why it drives value
- [concepts/maintenance-and-life](concepts/maintenance-and-life.md): The aeroderivative way: swap, don't open
- [data/maintenance-intervals](data/maintenance-intervals.md): Borescope intervals · Aeroderivatives (GE LM family, LMS100, FT8)
- [models/ge-lm6000](models/ge-lm6000.md): Intervals

### A3 · Simple cycle, combined cycle and cogeneration · 7:58

**Summary.** Takes one engine, the LM6000PF+, and shows it as a simple-cycle package and as a 1x1 combined cycle. Explains where simple cycle loses its energy, why it still wins for peakers and bridge power, how an HRSG and steam turbine catch the exhaust heat (topping and bottoming cycles), what combined cycle costs in time, water and money, what 1x1 and 2x1 mean, how cogeneration uses heat directly, and the other cycle names that appear in brochures.

**Key takeaways**
- Simple cycle throws away hot exhaust but starts in about 5 minutes, is compact and cheaper: it suits peakers and data-center bridge power.
- Same engine, two plants: LM6000PF+ SPRINT 56.9 MW at 41.0% simple cycle vs 75.8 MW at 54.9% in a 1x1 combined cycle (net ISO, GE 09/2025). The efficiency basis can differ by about 14 points.
- Combined cycle adds hot-start time (about 30 min 1x1, 40 min 2x1 per GE), water, space and money.
- 1x1 = one GT, one HRSG, one steam turbine; 2x1 = two GTs with their own HRSGs feeding one steam turbine.
- A combined-cycle offer must list HRSG, steam turbine and generator, condenser and cooling. Without them it is a gas turbine.

**KB home**
- [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md): Key facts · Simple cycle · Combined cycle · Duct firing (supplementary firing) · Cogeneration (CHP) · Other cycles seen in brochures · Simple vs combined cycle for the same engines (net unless stated; canonical ratings in model files)
- [models/ge-lm6000](models/ge-lm6000.md): Combined cycle (GE data)
- [data/rules-of-thumb](data/rules-of-thumb.md): 5. Combined cycle and steam side

### A4 · The numbers on every datasheet · 9:37

**Summary.** Reads the performance block of a datasheet: heat rate and efficiency and how to convert between them, why heat rate is money, LHV versus HHV, ISO conditions, why hot days and altitude cost megawatts, how inlet cooling and SPRINT fight the derate, gross versus net and where output is measured, new-and-clean versus degraded ratings. Ends by translating a TM2500 brochure rating to a hot site.

**Key takeaways**
- Efficiency = 3,412 ÷ heat rate in Btu/kWh (or 3,600 ÷ kJ/kWh). Check it on every sheet to catch typos and mixed bases.
- ISO conditions: 15 °C (59 °F), sea level (1.013 bar), 60% relative humidity, efficiency on LHV. Real sites rarely match.
- Simple-cycle rules of thumb: about −7% output per +10 °C above ISO, about −1.1% per +100 m of altitude (UKERC 2016).
- Gross is at the generator terminals; net subtracts the plant's own loads (about 1.8% gap). Siemens simple-cycle figures are gross without inlet/exhaust losses; GE aero sheets are net with those losses.
- Before passing a rating on, pin down ambient, elevation, gross or net, and whether inlet cooling or SPRINT is assumed. Worked check: TM2500 35.9 MW net ISO (GE 2017) → about 32 MW by rule at 30 °C vs GE's about 31 MW.

**KB home**
- [concepts/ratings-and-performance](concepts/ratings-and-performance.md): Key facts · Heat rate and efficiency · LHV and HHV · ISO conditions and rating bases · Hot days · Altitude · Inlet cooling and power augmentation · Gross, net and where it is measured · Degradation and recovery · Translating a rating to a site (worked example)
- [data/rules-of-thumb](data/rules-of-thumb.md): 1. Units and conversions · 2. Ambient, site and rating-basis rules · 3. Performance, degradation and part load
- [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md): Hot day and site

### A5 · Electricity basics for equipment people · 9:42

**Summary.** Reads a real generator nameplate line by line: alternating current, how poles set speed, why frequency is a gating item, generator voltage and the step-up to transmission, MW versus MVA and power factor, which component limits what, the rest of the nameplate, synchronizing to the grid, and the switchgear-and-transformer chain to the grid.

**Key takeaways**
- rpm = 120 × frequency ÷ poles. A 2-pole generator turns 3,000 rpm for 50 Hz or 3,600 rpm for 60 Hz; 4-pole 1,500/1,800 rpm.
- Frequency is a gate: direct-drive frames are built as separate 50 and 60 Hz models; geared units and free-power-turbine aeros can be built for either.
- MW = MVA × power factor. US grid rules typically ask for about 0.95 leading to 0.90–0.95 lagging (FERC Order 827; CAISO).
- Wood Mackenzie (Q2 2025): switchgear about 44 weeks, GSU about 144 weeks.
- Ask for synchronizing and trip history; an out-of-phase closing is a red flag (180° puts 2 per-unit voltage across the breaker).

**KB home**
- [concepts/electrical-basics](concepts/electrical-basics.md): Key facts · Alternating current and three phases · Poles set the speed · Voltage classes · Real power, reactive power and MVA · Grid rules on reactive power · Synchronizing to the grid
- [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md): Medium-voltage switchgear · The generator step-up transformer (GSU)
- [data/electrical-equipment](data/electrical-equipment.md): Grid and synchronizing limits · Supply chain: lead times, demand and prices
- [data/lead-times](data/lead-times.md): 4. Electrical equipment

### A6 · What's actually in a "package" · 9:01

**Summary.** Builds a gas turbine package piece by piece: base and engine, generator, gearbox and coupling, inlet and exhaust, enclosure and safety systems, fuel and water systems, lube oil, starting and auxiliaries, controls and the electrical package. Then separates the package from balance of plant, sets out GE's three scope levels, and shows how mobile and modular packages trade scope for speed.

**Key takeaways**
- "Complete package" can mean anything from a bare LM6000 engine of about 7.4 t to a 280 t single-lift LM6000PF package (Baker Hughes, 2021).
- Engine and package carry different serial numbers; engines move between packages.
- Read the scope and exclusions lists: engine, generator, gearbox, enclosure, inlet and exhaust, fuel, water and lube systems, controls, switchgear, transformer, emissions kit.
- The step-up transformer usually sits outside the package boundary; at about 144 weeks (2.8 years) lead time it can matter more than anything else on the sheet.
- Agree control software licences, spares, manuals and drawings in the contract. Most used offers sit at GE's "Equipment Only" scope level.

**KB home**
- [concepts/packages-and-scope](concepts/packages-and-scope.md): Key facts · The core: base and engine · Generator, gearbox and coupling · Air in, gas out · Enclosure and safety systems · Fuel and water systems · Lube oil, starting and auxiliaries · Controls and the electrical package · Balance of plant (not in the package) · Three levels of scope · Mobile and modular packages
- [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md): Electrical scope: package, eBOP, turnkey
- [checklists/documents-to-request](checklists/documents-to-request.md): H. Commercial and contracts

### A7 · The steam side · 10:17

**Summary.** Follows the water loop of a combined-cycle plant: inside the HRSG (economiser, evaporator and drum, superheater), pressure levels and HRSG codes, the steam turbine, the condenser and vacuum, cooling and water use, water chemistry, why the steam side adds start time and schedule, the extra scope it brings, and how to judge used steam-side equipment.

**Key takeaways**
- About a third of a combined cycle's output comes from the steam side: two SGT-800s in a 2x1 make about 182 MW at 60.6% gross (Siemens 2025), about 58 MW of it from steam.
- HRSG codes: 2PNRH = two pressures, no reheat (behind aeros); 3PRH = three pressures with reheat (behind F and H frames).
- Cooling is the big water user: Pico averages about 655 gpm with a wet tower; HRSG makeup is only 11–17 gpm.
- Combined cycle adds time: GE quotes about 30 min hot start for a 1x1 and 40 for a 2x1; GE's comparison puts a CC plant at 36–48 months against about 3 months for a TM2500.
- For a used HRSG ask for tube-thickness surveys, water-chemistry records and layup history; flow-accelerated corrosion is "the No. 1 problem in HRSGs". An HRSG must match its gas turbine's exhaust.

**KB home**
- [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md): Inside the HRSG · HRSG reliability and inspection · The steam turbine · Steam turbine damage mechanisms (what a buyer's engineer checks) · The condenser and vacuum · Cooling and water · Water chemistry · The steam side adds time · The extra scope · Plant-integration lessons
- [models/siemens-industrial](models/siemens-industrial.md): Combined cycle (gross vs net changes by document year)
- [cases/engineering-failure-cases](cases/engineering-failure-cases.md): 7. Steam side and HRSG
- [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md): Case 1: Pico Power Project — combined cycle in miniature (Santa Clara, CA; CEC 02-AFC-3, 2003)
- [concepts/condition-and-storage](concepts/condition-and-storage.md): Key facts (HRSG layup cases)

---

## Part B: Machine Families

### B1 · The market map · 11:40

**Summary.** Sorts every gas turbine into three families (aeroderivative, industrial, heavy-duty frame) and places them with recip engines on one megawatt ladder. Shows who makes what and how names move, what aeros and frames each do best, where the industrial middle sits, how frequency fingerprints a family, how speed of delivery costs money, and where the priority models sit.

**Key takeaways**
- Rough unit size bands: recips about 3.5–19 MW, small industrials about 6–38 MW, aeros about 25–116 MW, frames from about 45 MW (6B.03) to 571 MW (9HA.02).
- Aeros: high pressure ratio (up to about 42:1), cooler exhaust, fast starts, engine swaps. Frames: scale, hot exhaust, combined-cycle efficiency, maintained in place.
- Names move: Siemens Energy's gas turbines are being rebranded Omterra (SGT becomes OGT, from 2026); ABB's GT10 became the SGT-600.
- Late-2026 US lead times: recips about 1–2 years; aeros about 40 months; large frames and CC about 6 years.
- Confirm three fields first: exact model and variant, frequency, rating basis. Shaft power is not electrical output.
- Cost per kW: aero simple-cycle plant about $1,606/kW vs H-class simple cycle about $836/kW (EIA, 2023 dollars, pre-surge).

**KB home**
- [concepts/technology-selection](concepts/technology-selection.md): Key facts · Aeroderivatives: jet-engine cores · Heavy-duty frames: built like steam turbines · Industrial turbines: the middle · Who makes what, and lineage · Family comparison (textbook ranges vs dated OEM figures) · Where the priority models sit · Speed and money
- [data/model-ratings](data/model-ratings.md): How to use
- [data/lead-times](data/lead-times.md): 1. New generating equipment by class (US, indicative)
- [models/siemens-industrial](models/siemens-industrial.md): The Omterra rename (2026)
- [concepts/market-2024-2026](concepts/market-2024-2026.md): Placing an offer on the market map

### B2 · GE LM2500 family and TM2500 · 10:46

**Summary.** Decodes the LM2500 family: the CF6-derived gas generator and its aerodynamically coupled power turbine, fifty years of upgrades (LM2500, LM2500+, +G4, G5 in the XPRESS), how to tell variants apart, SAC versus DLE, the trailer-mounted TM2500 and its vintages, who buys mobile versus stationary units, the LM2500XPRESS as a package rather than an engine, and the known weak spots.

**Key takeaways**
- The LM2500+ added a "zero stage": 17 compressor stages instead of 16. The +G4 (2005) added about 6% more airflow.
- Genset sizes: about 24 MW for a base LM2500, about 34–37 MW for a G4.
- TM2500 at 60 Hz, net ISO (GE 09/2025): SAC 36.9 MW at 36.4%, or DLE 34.4 MW at 39.9% with no water.
- "Gen 8" is APR Energy's rental-fleet label, not a GE model. Ask for engine model, combustor, generator, trailer count and build year.
- LM intervals are halved on diesel; ask for liquid-fuel hours.

**KB home**
- [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md): At a glance · LM2500 lineage · TM2500 generations · Engine layout · TM2500 package · LM2500XPRESS package · Emissions and fuel · Known weak spots (WTUI 33, reported 2025) · Package hours vs engine hours · Trader's checklist
- [cases/transactions-and-offers](cases/transactions-and-offers.md): PREPA buys 14 installed TM2500s (Puerto Rico, 2024) · APR Energy mobile fleet changes hands (2024) · Fermi America leases seven TM2500s (Texas, 2025)

### B3 · GE LM6000 family and LMS100 · 11:51

**Summary.** Decodes the most-traded peaker engine: the two-spool LM6000 and its letters PA to PH, SPRINT spray intercooling, DLE versus water injection, why it became the peaker of choice, a real 2008 GE sales contract read line by line, where LM6000s wear, the intercooled LMS100 (frame meets aero), and look-alikes such as the ProEnergy PE6000.

**Key takeaways**
- PA, PC and PG are water-injected (SAC); PB, PD, PF and PH are DLE.
- Classic LM6000s (PC, PD, PF) drive a 60 Hz generator from the LP shaft at 3,600 rpm. PG, PH and PF+ (LP 3,930 rpm), and any 50 Hz unit, need a gearbox.
- SPRINT sprays demineralised water into the compressor for hot-day power but can erode stage-0 LPC blades (seen at about 55,000 h since new).
- DLE turns down to about 50% load (water-injected: 25%) and needs a tighter fuel spec.
- Ask for engine serial, hours and cycles, liquid-fuel hours, borescope reports and service-bulletin status. The LMS100 makes 112.9/115.8 MW net (50/60 Hz) at 43.0/43.9% (GE 09/2025), ramps 50 MW/min, and is supported only by GE.

**KB home**
- [models/ge-lm6000](models/ge-lm6000.md): At a glance · Lineage · Decoding the letters · Naming traps · Engine architecture · SPRINT (spray intercooling) · Start, ramp, turndown · NOx by combustor · Known issues and bulletins · Contract terms seen in a real GE sale (Peru, 2008) · Trader's checklist
- [models/ge-lms100](models/ge-lms100.md): At a glance · Design and package · Start, ramp, turndown, part load · Known issues and bulletins
- [models/proenergy-pe6000](models/proenergy-pe6000.md): Identity and variants
- [cases/transactions-and-offers](cases/transactions-and-offers.md): A real equipment contract: three LM6000PD-SPRINT DLE units, Peru (2008)

### B4 · Siemens industrials and aeros · 10:37

**Summary.** Maps the Siemens (now Omterra) range: the family tree from ABB, Alstom and Rolls-Royce roots, inside the single-shaft geared SGT-800 and its rating ladder, the twin-shaft SGT-400/600/700, the used-unit traps (DLE generation, shaft vs genset ratings), the RB211-based SGT-A35 and how to check one, the other Siemens aeros, and the Siemens gross-versus-net trap.

**Key takeaways**
- SGT and OGT are the same machines; search records under both names.
- SGT-800: single shaft at about 6,600 rpm with a gearbox; ratings from 45 to 62 MW gross ISO (Siemens 2023 poster). Ask which rating it was built or upgraded to.
- SGT-600: ask which DLE generation is fitted; older units below 25 ppm, current units 9 ppm or less (Omterra 2026).
- Quote generator MW, not compressor-drive shaft MW (SGT-700: 35.2 MW genset vs 36.2 MW shaft).
- SGT-A35 value sits in module pedigree, compressor borescopes, offshore history and control-system support; its gas generator can be exchanged on site within 24 h (Siemens).

**KB home**
- [models/siemens-industrial](models/siemens-industrial.md): At a glance · The Omterra rename (2026) · Lineage · How to tell variants apart · Twin-shaft trio: SGT-400, SGT-600, SGT-700 · SGT-800 · Emissions and fuel · Trader's checklist
- [models/siemens-aero](models/siemens-aero.md): At a glance · SGT-A35 = industrial RB211 = OGT-A35 · SGT-A65, A45, A05 · Maintenance and life · Trader's checklist
- [concepts/ratings-and-performance](concepts/ratings-and-performance.md): Gross, net and where it is measured

### B5 · Solar Turbines · 9:43

**Summary.** Climbs the Solar ladder from the Taurus to the Titan 350: single-shaft versus two-shaft engines, how the gearbox sets the frequency, inside the Titan 130, the Titan 250 and 350, SoLoNOx and its half-load floor, why data centers buy Solar units in dozens (xAI's Titans in Mississippi), and how to read a used Solar listing.

**Key takeaways**
- Genset ratings (ISO): Taurus 60 5.67 MWe to Taurus 70 about 8 MWe, Mars 100 about 11.35 MWe, Titan 130 16.53 MWe (older sheets 15.0), Titan 250 23.1 MWe, Titan 350 34 or 38 MWe; 35/39 MW are shaft ratings.
- Mars 100, Titan 250 and Titan 350 are two-shaft only and often come out of compressor-drive service.
- Every Solar genset uses a gearbox (1,500 rpm for 50 Hz, 1,800 for 60 Hz), so each model can be built for either frequency, but not switched freely.
- SoLoNOx comes in 9, 15 or 25 ppm builds and holds low emissions only in its load window (60–100% on gas).
- Solar figures come from indexed product pages; check the current datasheet before quoting.

**KB home**
- [models/solar-turbines](models/solar-turbines.md): At a glance · Identity and variants · Drive train and generator · Engines · Emissions and fuel · Buyers and real projects · Trader's checklist
- [cases/data-center-projects](cases/data-center-projects.md): xAI Colossus 1 (Memphis, Tennessee) · xAI Colossus 2 (Memphis, with plant in Southaven, Mississippi)
- [concepts/emissions](concepts/emissions.md): DLE's load window and fuel sensitivity

### B6 · Heavy-duty frames · 10:11

**Summary.** Explains what makes a frame a frame, what the E, F and H class letters mean, the GE ladder from 6B to 9HA, the 7/9 and SGT6/SGT5 frequency twins, the Siemens and Mitsubishi frames, how frames are maintained in place on factored hours and starts, how fast modern frames now start and ramp, and why frame deals (slots, relocations, utilities and IPPs) differ from aero deals.

**Key takeaways**
- Class letters are generations: E about 34–37% simple cycle, F about 38–39%, H about 42–44% (62–64%+ combined cycle).
- GE 7 = 60 Hz, 9 = 50 Hz; Siemens SGT6 = 60 Hz, SGT5 = 50 Hz. A 9HA cannot serve a 60 Hz grid; 6B and 6F are geared and serve both.
- Frames are inspected in place on factored hours or factored starts, whichever comes first (7F.03: CI/HGP 24,000, major 48,000 factored hours). Ask for rotor and wheel inspection history.
- New frames are sold as delivery slots years ahead; a used frame is a relocation project.
- "Frames for baseload" is only a first guess: a 7HA.03 reaches full GT load in about 10 min and ramps 75 MW/min; a 420 MW SGT6-9000HL is being built as a peaker (Bristow, Oklahoma).

**KB home**
- [models/ge-heavy-duty](models/ge-heavy-duty.md): At a glance · Frame classes (GE data) · Naming and frequency rules · Design and package · Maintenance and life · Inspection types (GE) · Known issues and cases · Buyers and real projects · Trader's checklist
- [models/heavy-duty-non-ge](models/heavy-duty-non-ge.md): At a glance · Model numbers tell the frequency · Class letters · Speed and flexibility · Mitsubishi efficiency ladder · Trader's checklist
- [data/maintenance-intervals](data/maintenance-intervals.md): GE heavy-duty baseline intervals · Maintenance factors (GE frames) · Rotor life (frames)

### B7 · Reciprocating gas engines · 10:05

**Summary.** Explains how a big gas engine works and why it competes with turbines for data centers: the Wärtsilä 34SG and 50SG, Bergen B36:45 and Jenbacher J620/J920, efficiency and hot-day behaviour, starts, load steps and batteries, part load by switching units off, size, weight and logistics, maintenance, emissions and permits, and when engines beat turbines.

**Key takeaways**
- Large gas engines reach about 45–50% efficiency in simple cycle (34SG about 48–49%, 18V50SG about 50%), against about 33–40% for small turbines.
- Engines hold rating in heat up to a design limit, start fast (34SG under 2 min fast start), and stay efficient at part load by switching units off (minimum load 10% per unit, 1% per plant, Wärtsilä).
- Engines generally need an SCR in the US (Wärtsilä quotes a 90 ppm NOx basis) and have higher methane slip than turbines.
- Engines are heavy: a 20V34SG Balancer ships at about 136 t for about 10 MW; an SGT-700 package is about 170 t for 35 MW.
- Nail cylinder count and version, get the 60 Hz rating with its tolerance (±5% on Wärtsilä sheets), and check SCR and battery scope.

**KB home**
- [models/reciprocating-engines](models/reciprocating-engines.md): At a glance · How a gas engine works · Speed, poles and frequency · Size and weight · Starts and ramps · Part load and plant minimum load · Heat, altitude and frequency · Load steps in island mode · Emissions and fuel · Maintenance and life · Trader's checklist
- [concepts/technology-selection](concepts/technology-selection.md): Reciprocating gas engines: pulsed combustion · Engines vs aero/small industrial turbines (data-center comparison) · Weight and power density
- [cases/data-center-projects](cases/data-center-projects.md): Liberty Energy (and PowerBridge)

### B8 · Generators, switchgear and GSUs · 11:43

**Summary.** Checks the electrical side of a package: how generators are cooled (air, hydrogen, water), which generator goes with which turbine, how to judge generator health, the capability curve, the generator breaker, the step-up transformer as a tradeable asset, what changes on the electrical side between 50 and 60 Hz, where the megawatts are measured, and electrical history as a condition signal.

**Key takeaways**
- GE pairs air-cooled generators (45–260 MVA at 60 Hz) with the LM2500/TM2500, LM6000, LMS100 and B/E/F frames; hydrogen (282–710 MVA) and water cooling appear on F and H frames. Hydrogen cools about 14× better than air (Siemens).
- For a used generator ask for the capability curve, test curves, insulation resistance and polarization index, rewind history and event logs.
- A 0.90 or 0.95 PF generator has less reactive range than a 0.85 machine and may fail a 0.90-lagging rule at full output.
- GSU demand rose 274% from 2019 to 2025; lead times about 144 weeks (Wood Mackenzie). A documented transformer is a tradeable asset.
- A 60 Hz, 13.8 kV generator at 50 Hz must drop to about 11.5 kV and roughly five-sixths of its MVA.

**KB home**
- [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md): Key facts · Cooling sets the rating · Which generator goes with which turbine · Reading a generator data sheet · Generator condition, failure modes and inspection · The generator circuit breaker (GCB) · The generator step-up transformer (GSU) · Where the megawatts are measured
- [concepts/electrical-basics](concepts/electrical-basics.md): The capability curve (D-curve) · Grid rules on reactive power
- [data/electrical-equipment](data/electrical-equipment.md): Generator ranges by cooling · GSUs and substations · Generator inspection and life data
- [concepts/frequency-conversion](concepts/frequency-conversion.md): Option C: re-rate at reduced voltage

---

## Part C: Will It Fit the Buyer

### C1 · Powering data centers · 11:11

**Summary.** Speaks the data-center buyer's language: why they wait years for the grid and build their own power, behind-the-meter and island mode, the three jobs (backup, bridge, prime), why standby ratings are not prime ratings, N+1 and unit size, fast AI load swings, island duty (load steps, starts, fault current), the machines buyers choose, turbines versus engines, gas supply and footprint.

**Key takeaways**
- On-site power does one of three jobs: backup, bridge or prime. Bridge first, backup later is now the most popular approach.
- Standby genset ratings cover limited hours (typically 200 h/yr or less, ISO 8528-1); bridge and prime buyers need prime or continuous ratings at site conditions.
- N+1 adds one spare unit, N+2 two; island sites need the spares on site. No public rule sets N+2.
- AI training loads swing by tens of MW within fractions of a second (10–20 MW jitters several times a second reported at Colossus 1); expect batteries, flywheels or synchronous condensers and torsional questions.
- Check gas supply (about 0.2 MMcf/day per MW in one contract) and the permit before quoting.

**KB home**
- [concepts/data-center-power](concepts/data-center-power.md): Key facts · Why data centers build their own power · Behind the meter and island mode · The three jobs · Genset rating classes (ISO 8528-1) and Uptime tiers · Redundancy and unit size · AI load swings · Island duty: load steps, starts and faults · Batteries, flywheels and synchronous condensers · Turbines or engines? · Gas supply · Footprint · Typical plant sizes and the models that recur
- [cases/data-center-projects](cases/data-center-projects.md): Summary table · Lessons for a trader (across cases)
- [models/reciprocating-engines](models/reciprocating-engines.md): Genset rating classes (ISO 8528-1)

### C2 · Emissions for traders · 10:47

**Summary.** Explains what comes out of the stack, why a hot flame makes NOx even in an overall lean mixture, the three tools (water injection, dry low emissions, exhaust catalysts), DLE's load-window catch, what permits demand and how tonnage lines drive them, why startups are the dirtiest half-hour, and why the combustor and catalyst configuration move a unit's value.

**Key takeaways**
- Water injection reaches about 25 ppm NOx on gas (42 on liquid) and needs demineralised water; DLE reaches about 9–25 ppm dry, but only inside its load window.
- An SCR removes about 90% of NOx; recent permits land at 2–2.5 ppm (California simple-cycle peakers 2.5; xAI Memphis 2).
- The federal floor (NSPS KKKK) is 25 ppm for 50–850 MMBtu/h units and 15 ppm above 850 MMBtu/h; real permits are far lower.
- Synthetic-minor permits cap hours or fuel to stay under tonnage lines (250 t/yr PSD for simple cycle), which limits how hard the buyer can run.
- A water-injected unit with no catalyst, offered to a buyer with a 2 ppm permit and no water, is a deal killer.

**KB home**
- [concepts/emissions](concepts/emissions.md): Key facts · What comes out of the stack · Why a hot flame makes NOx · Tool 1: water or steam injection (SAC / WLE) · Tool 2: dry low emissions (DLE / DLN / SoLoNOx) · DLE's load window and fuel sensitivity · Tool 3: clean the exhaust (SCR and oxidation catalyst) · Startup, shutdown and commissioning · Permits: what decides them · What it means for a deal
- [data/emission-limits](data/emission-limits.md): A1. United States, federal · B. Real plant permit limits (per turbine unless stated) · C. Startup, shutdown and commissioning limits · D3. DLE minimum compliant load

### C3 · Fuels · 10:15

**Summary.** Reads a real LM6000 fuel specification: what "natural gas" means, heating value and the Wobbe index, supply pressure and the fuel gas compressor, wet, dirty and fast-changing gas, dual fuel and diesel backup, what to ask about a unit's past fuel, why hydrogen behaves differently, and how to test a "hydrogen-ready" claim with three questions.

**Key takeaways**
- Put the unit's fuel spec beside the buyer's gas analysis: Wobbe index, heating value, dew-point margin (at least 50 °F superheat on the LM6000 spec) and contaminants.
- Aeros need high gas pressure (675 ± 20 psig for the LM6000); low pipeline pressure means a fuel gas compressor in someone's scope.
- Diesel halves LM maintenance intervals and counts 1.5× on GE frames. Ask for hours by fuel.
- DLE is sensitive to liquids (flashback) and fast-changing gas; conventional combustors are more forgiving.
- For any hydrogen claim ask: which combustor, by volume or by energy, demonstrated or not? 5 vol% is only about 1.6% of the energy; 20 vol% about 7%.

**KB home**
- [concepts/fuels](concepts/fuels.md): Key facts · What "natural gas" means · The Wobbe index · Pressure and the fuel gas compressor · Wet, dirty and changing gas · Dual fuel and diesel backup · Why hydrogen is different · Hydrogen capability snapshots (by date)
- [models/ge-lm6000](models/ge-lm6000.md): Fuel specification (GE MID-TD-0000-1, 2008)
- [data/rules-of-thumb](data/rules-of-thumb.md): 6. Fuel and gas supply

### C4 · 50 vs 60 Hz conversion · 10:01

**Summary.** Sets out the speed lock between rpm and frequency, the three drive trains (direct drive, geared, free power turbine, plus the LM6000's LP-shaft drive), and the five conversion routes: change the gearbox, swap the generator, re-rate at lower voltage, add a static frequency converter, or change an aero power turbine's speed. Closes on time, cost and risk, and when a 50 Hz unit is really an option for a 60 Hz buyer.

**Key takeaways**
- Direct-drive frames (9HA, SGT5) cannot practically be converted; buy the right frequency.
- Geared units (Solar, SGT-800, 6B/6F) can change gearbox, but generator, auxiliaries, protection and OEM approval follow.
- "Dual frequency" means two ratings, never the same output at both (LMS100: 112.9 MW at 50 Hz, 115.8 MW at 60 Hz, net).
- No public source gives reliable conversion costs or schedules; every number must come from an OEM or packager quote.
- The discount must cover conversion cost, time and risk compared with a unit that is already 60 Hz.

**KB home**
- [concepts/frequency-conversion](concepts/frequency-conversion.md): Key facts · Three drive trains (plus the LM6000) · How each family reaches generator speed · Dual-rated units still have two ratings · Option A: change the gearbox (geared units) · Option B: swap the generator · Option C: re-rate at reduced voltage · Option D: static frequency converter (SFC) · Option E: aero power-turbine speed change · Time, cost and risk (qualitative)
- [concepts/electrical-basics](concepts/electrical-basics.md): Poles set the speed
- [data/electrical-equipment](data/electrical-equipment.md): Frequency conversion references

### C5 · Site fit · 9:31

**Summary.** Turns a brochure rating into a site rating: ISO as a lab condition, the heat and altitude derates, getting megawatts back with inlet cooling and SPRINT, reading a site guarantee, then the other fit checks a trader can do before the engineers: water, noise, the grid connection, start time and minimum load.

**Key takeaways**
- The same LM6000PC Sprint is about 50 MW near sea level (Mariposa) and about 42 MW at 5,175 ft (La Luz); GE's site guarantee at La Luz is 39,191 kW at 90 °F, 18% RH, 5,100 ft.
- A site guarantee states output, heat rate and the conditions behind them; change a condition and the number changes.
- For any rating ask: measured where, at what ambient, at what power factor, new or used?
- Water-injected and SPRINT units need demineralised water (about 24,000 lb/h for a water-injected LM6000 with SPRINT); DLE simple cycle needs very little.
- Check the noise limit at the nearest homes, the transformer and grid requirements, start time and minimum load.

**KB home**
- [concepts/site-fit](concepts/site-fit.md): Key facts · ISO is a lab condition · Hot days · Altitude · Getting megawatts back: inlet cooling and SPRINT · Reading a site guarantee · Part load · Water · Noise · The grid connection · Start time and minimum load · One-page site-fit check (worked example: La Luz)
- [models/ge-lm6000](models/ge-lm6000.md): Site, hot-day and altitude data (PC SPRINT)
- [data/rules-of-thumb](data/rules-of-thumb.md): 2. Ambient, site and rating-basis rules

---

## Part D: Evaluating an Offer

### D1 · Reading an offer sheet · 9:11

**Summary.** Goes field by field through a typical first offer: identity (model, variant, serial numbers), the rating and its basis, frequency and drive train, combustor, emissions and fuel, condition fields, scope, location, availability and logistics, who is selling (owner or broker chain), then runs a five-minute traffic-light screen.

**Key takeaways**
- A good sheet answers five questions: what exactly is it, what will it do, what condition is it in, what comes with it, who can sell it.
- Ask for maker, model, variant, year and every serial number (engine, generator, package) with nameplate photos. No serials, stop.
- A megawatt figure without its basis is not a fact yet.
- Frequency, combustor/emissions and electrical scope are gates; check them before price.
- Proof of funds before details, or a refusal to allow inspection, should stop you cold.

**KB home**
- [checklists/offer-screening](checklists/offer-screening.md): How to use · 0. Place it (two minutes) · 1. Identity and seller chain · 2. Model, variant and rating basis · 3. Gates: frequency, combustor and electrical scope · 12. Red flags (any one: stop or walk away)
- [checklists/seller-question-bank](checklists/seller-question-bank.md): A. The first ten questions (every offer)
- [cases/transactions-and-offers](cases/transactions-and-offers.md): Listings and offer patterns · Typical first offer: the five-minute screen
- [models/ge-lm6000](models/ge-lm6000.md): Naming traps

### D2 · Hours, starts and life · 9:23

**Summary.** Explains why two units with the same name have different lives: the two clocks (hours and starts), which hours count, factored hours and the maintenance factor, starts and trips, Siemens-style equivalent operating hours, placing a unit on its maintenance track, life-limited parts with hard cycle limits, the labels "new", "unused", "zero-hour" and "refurbished", and how to screen a "low hours" claim.

**Key takeaways**
- Ask for fired hours, fired starts and trips by load, since new and since the last shop visit, plus liquid-fuel and peak-fire hours.
- On GE frames distillate counts 1.5× and a trip from 80–100% load uses about eight starts of hot-section life (GER-3620P, 2021).
- Place the unit on its maintenance track (7F.03: CI and HGP at 24,000, major at 48,000 factored hours, or 900/900/2,400 factored starts). Distance to the next event drives price.
- On an aero, get the life-limited parts sheet: every disk and shaft with cycles used and remaining (LM6000 PC HPT stage-2 disk 6,200 cycles, trip factor 2.67).
- No law or industry body defines "zero-hour" or "refurbished". Translate the label into counters and who did the work.

**KB home**
- [concepts/maintenance-and-life](concepts/maintenance-and-life.md): Key facts · Two clocks: why hours and starts are counted separately · Which hours: the counter ledger · Factored hours (GE frames) · Factored starts and trips (GE frames) · Aeroderivative cycles and trips · Life-limited parts and rotor life · Status labels: new, unused, zero-hour, refurbished · Worked screen of a "low hours" claim [illustrative]
- [data/maintenance-intervals](data/maintenance-intervals.md): GE heavy-duty baseline intervals · Maintenance factors (GE frames) · LM6000 PC life-limited parts · Siemens / Omterra and other industrial and heavy-duty
- [checklists/documents-to-request](checklists/documents-to-request.md): B. Counters (since new and since each CI, HGP/hot section and major)

### D3 · Maintenance records and inspections · 8:49

**Summary.** Shows what a complete maintenance file looks like (a Frame 5 cogeneration unit's), the frame inspection ladder, the aeroderivative way (swap, don't open; depots and lease engines), the borescope report and the shop-visit report, service bulletins as the maker's to-do list, why hardware revisions matter (the 7F wheel story), how to find gaps, and which support and contracts travel with a unit.

**Key takeaways**
- Frames climb from combustion inspection to hot gas path to major; aeros swap engines and overhaul at a depot.
- A useful borescope report has a date, engine serial number, named inspector and the video.
- Ask for a bulletin compliance list; open items are bills the next owner pays.
- Lay inspections on a timeline against hours and starts; cross-check against the controller's logs (the controller usually wins).
- Know who will support the unit after sale (LMS100: GE only, no ASPs) and whether a service agreement transfers.

**KB home**
- [concepts/records-and-inspections](concepts/records-and-inspections.md): Key facts · What a complete file contains · The Frame 5 file: what good records buy · The borescope report · Reading a shop visit report · Bulletins: the maker's to-do list · Hardware revisions: the 7F wheel story · Known field issues by model (from user groups and depot findings) · Finding the gaps · Support and contracts that travel
- [concepts/maintenance-and-life](concepts/maintenance-and-life.md): The frame inspection ladder · The aeroderivative way: swap, don't open · Lease, pool and partial-life engines
- [checklists/documents-to-request](checklists/documents-to-request.md): C. Maintenance file · D. Aeroderivative specifics
- [cases/engineering-failure-cases](cases/engineering-failure-cases.md): 1.2 GE 7F turbine-wheel cracking (GE TIL 1945) · 1.3 Frame 5 row-2 bucket liberation and turnkey recovery outage

### D4 · Physical condition · 8:38

**Summary.** Explains how idle machines decay (two plants that sat idle, one recovered and one cracked), what good storage and a preservation log look like, how to confirm a unit exists before travelling, and how to run or brief a site inspection: walkdown, looking inside, reading the controller, oil, vibration and run tests, inlet, filters and compressor, generator and electrics, photos, documents and the trip home.

**Key takeaways**
- Storage is condition: keep relative humidity at or below about 40%; corrosion accelerates sharply above about 60%.
- No preservation log means budget for opening inspections.
- Confirm the unit exists by calling the owner's site on a number you found yourself; match every nameplate to the documents.
- Pull the controller's counters and trip logs, take an oil sample, and agree run-test method and pass marks before the test.
- Check the trip home: weights, cranes, roads and ports (an LM6000 No. 4B bearing was ruined in transport without an air-ride truck). Write a traffic-light report.

**KB home**
- [concepts/condition-and-storage](concepts/condition-and-storage.md): Key facts · How idle machines decay · Good storage (and its log) · Before you travel: does it exist? · The walkdown · Look inside and read the controller · Oil, vibration and a run test · Inlet, filters and compressor · Generator and electrics · Logistics reality · Photo list and inspection report
- [checklists/site-inspection](checklists/site-inspection.md): Before travel · Walkdown (filter house, enclosure, generator, exhaust stack, skids) · Look inside · Controller and records on site · Tests · Logistics · Report
- [cases/engineering-failure-cases](cases/engineering-failure-cases.md): 3.1 LM6000 No. 4B bearing ruined in transport
- [data/maintenance-intervals](data/maintenance-intervals.md): Preservation check intervals

### D5 · What drives value and price · 9:21

**Summary.** Explains why two "LM6000s" differ by millions: a seller's market, the few public price signals, remaining life first, then model, vintage and support, completeness, combustor, frequency and fuel, location, dismantling and shipping, paper, support and warranty. Ends by building a dated price view.

**Key takeaways**
- Remaining life comes first: a unit due for a shop visit is worth a fresh one minus that bill (LM6000 hot section about €1.3–2.2M, major about €3.5–4.5M; one consultant, 01/2025, no price year).
- Public signals, 11/2026 (Reuters): new turbines about $2–2.5M/MW (Aurora); well-maintained used about $1.5–1.7M/MW and refurbished about $1.3M/MW (Origin Partners). Scope not stated.
- Completeness (transformer and switchgear), DLE plus SCR, and 60 Hz add value in the US.
- A unit already in North America, or installed, can be worth more than a cheaper one overseas; there is no public dismantling or shipping cost benchmark.
- Every price needs a date and a scope; it is a view, not a quote. There is no public used-turbine price index.

**KB home**
- [concepts/value-and-pricing](concepts/value-and-pricing.md): Key facts · Why two units with the same name differ by millions · Value drivers, in order of weight · Remaining-life adjustment · Building a price view (the waterfall) · Normalising a price
- [concepts/market-2024-2026](concepts/market-2024-2026.md): Why prices moved: supply met a demand shock · Where used supply comes from (channels)
- [data/prices](data/prices.md): 1. New gas turbine equipment · 4. Used and refurbished units · 5. Overhaul, repair and refurbishment costs
- [cases/transactions-and-offers](cases/transactions-and-offers.md): PREPA buys 14 installed TM2500s (Puerto Rico, 2024) · ReflowX: two used Solar units (2026)

### D6 · Deal mechanics and risk · 9:30

**Summary.** Covers the oldest trick (selling what you do not have), title and the ownership chain, origin and export papers, bank-instrument and advance-fee scams, paying safely, performance guarantees and how a performance test works, logistics and who carries the risk, slots, rentals and leases, and the contract that holds the deal together.

**Key takeaways**
- A turbine has no title certificate: follow the bill-of-sale chain from the OEM sale, run a lien search and get a written title warranty.
- Get a certificate of origin covering engine, generator and package; screen every party against sanctions lists.
- The FBI says standby letters of credit are not traded or bought and sold. Walk away from advance fees, bank-message (MT 760/799) demands and wire-only sellers.
- Use escrow or a verified letter of credit; confirm any change of bank details by phone with a known contact.
- Write scope, spares, inspection rights, test method and pass marks, delivery term and insurance into the contract. A slot reservation is a paid place in a queue, not a machine (LG&E/KU paid $25 million).

**KB home**
- [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md): Key facts · Sequence that protects the money · Title and the ownership chain · Origin, export and sanctions · Broker chains · Bank instruments and advance fees · Paying safely · Performance guarantees · How a performance test works · Logistics and who carries the risk · Slots, rentals and leases · The contract that holds it together
- [checklists/red-flags-and-scams](checklists/red-flags-and-scams.md): A. Money and bank-paper flags (stop) · B. Existence and identity flags (stop) · D. Verification habits that defeat most scams
- [cases/transactions-and-offers](cases/transactions-and-offers.md): Slots and reservations
- [checklists/seller-question-bank](checklists/seller-question-bank.md): G. Commercial and contract

---

## Part E: Putting It Together

### E1 · One engine, four real plants · 9:45

**Summary.** Follows the GE LM6000PC Sprint through four public permit files: Pico (a 2x1 combined cycle in miniature), Mariposa (a four-unit California peaker, and why it chose a PC over a PF and aeros over a frame), Orange Grove (an operating peaker with black start and an engine-swap clause), and La Luz (firming wind and solar at 5,175 ft). Reads the performance pages and lays the four side by side.

**Key takeaways**
- Permit filings are free intelligence: model, combustor, serial numbers, emission limits, permitted hours and starts.
- Mariposa chose aeros because frames "are not capable of operating at less than 60% capacity" and it needed one unit at 25 MW: buyers choose engines with permit arithmetic, hot-day output and cost.
- Orange Grove needed a permit amendment to run an identical loaner engine for up to 120 days; match engine serials to documents.
- La Luz's heat rate rises about 19% from full to half load (8,488 → 10,094 Btu/kWh at 59 °F). An air permit belongs to a site, not a machine.
- Read the duty pattern (starts, hours, part load) as wear.

**KB home**
- [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md): The engine as filed · Case 1: Pico Power Project — combined cycle in miniature (Santa Clara, CA; CEC 02-AFC-3, 2003) · Case 2: Mariposa Energy Project — four-unit peaker (Alameda County, CA; BAAQMD App. 20737 / CEC 09-AFC-3, 2010) · Case 3: Orange Grove Energy Center — the operating peaker with black start (Pala, San Diego County; CEC 08-AFC-04C; 2021 amendment) · Case 4: La Luz Energy Center — firming wind and solar at altitude (Belen, NM; Title V P-263 renewal, 2022) · Side by side · Lessons for a trader (all cases)
- [models/ge-lm6000](models/ge-lm6000.md): Buyers and real projects · Site, hot-day and altitude data (PC SPRINT)
- [data/emission-limits](data/emission-limits.md): B. Real plant permit limits (per turbine unless stated)
- [data/model-ratings](data/model-ratings.md): 8. Site-rated and plant-level reference figures (LM6000PC Sprint permits)

### E2 · Screening an offer end to end · 10:18

**Summary.** Works one training composite from start to finish: two LM6000 PD SPRINT DLE units in South America, offered through a broker to a Texas data-center developer needing bridge power in 2027. Nine steps: who is selling, decode the machine, fit to the buyer, fuel, water and wires, hours and life, condition after storage, what it is worth, the reply to the broker, and red flags and walk-away.

**Key takeaways**
- Verify who controls the equipment (owner, mandate, location, confirmed through contacts found independently) before any engineering.
- "Up to 50 MW" is ISO with SPRINT on; on a 38 °C design day the rule of thumb gives roughly 42 MW per unit (illustrative).
- Missing SCR and step-up transformer are real scope, money and time; a 144-week GSU can sink a 2027 date.
- Engine 1, 22,000 h past its hot section, has the next one close (about €1.3–2.2M off the price); Engine 2 with no hours cannot be valued.
- Send the broker a precise ten-point list, not "send more info". Walk away from mismatched counters, missing logbooks, refused inspections and changed bank details.

**KB home**
- [cases/transactions-and-offers](cases/transactions-and-offers.md): The capstone offer worked end to end · Step 1 — Who is selling? · Step 2 — Decode the machine · Step 3 — Will it fit the buyer? · Step 4 — Fuel, water and wires · Step 5 — Hours and life · Step 6 — Condition after storage · Step 7 — What is it worth? (valuation waterfall, indicative only) · Step 8 — The reply to the broker · Step 9 — Red flags and walk-away · Verdict
- [checklists/offer-screening](checklists/offer-screening.md): Before sending anything to the buyer
- [checklists/seller-question-bank](checklists/seller-question-bank.md): Reply templates · Answers that end the conversation

---

## R1: Engineering reference course

### R1 · Gas turbines and AC power (reference course) · 32:40

**Summary.** A 13-chapter engineering companion: plant architecture and why topping and bottoming cycles are split; the open Brayton cycle, gas generator and starter; cold-end versus hot-end drive; compressor types, pressure ratio through the eras, velocity triangles and stall; combustor geometries, thermal NOx, four NOx-suppression routes, ash-bearing fuels and hot corrosion; seventy years of blade metallurgy and the Curtis stage; exhaust-temperature diagnostics and an 800-hour failure; intercooling, steam cooling, regeneration, water injection and inlet cooling; aeroderivative versus frame engines; the synchronous generator and its cooling; plant auxiliaries (inlet filtration, silencers, condensers, floating plants); vibration, maintenance outages and reliability metrics. Figures are textbook or general practice, not fact-checked with the trader lessons.

**Key takeaways**
- Compressor pressure ratio is limited by aerodynamic stall, not metal strength; stall can grow into surge (violent flow reversal). Ratios climbed from about 5:1 (WWII era) to about 12:1 (industrial frames) and above 30:1 (modern aeros).
- Each blade-metallurgy step (equiaxed cast, directionally solidified, single crystal) added about 85 °F (30 °C) of capability; cooling air buys more but costs efficiency.
- Corrected EGT = T7 ÷ θ. Combustion swirl rotates a hot or cold streak from one can before it reaches the thermocouples; an unmonitored liner burn-through destroyed a turbine at 800 hours.
- Ash-bearing fuels cause hot corrosion and need treatment; aeros need vanadium and alkali below 0.2 ppm.
- Generator cooling is chosen by MVA rating (air, hydrogen, water); inlet particles above 5 µm erode permanently, those below 1 µm foul and partly wash off.
- Reliability is measured by standard metrics (availability, forced-outage rate, service factor); peaker forced outages come mostly from package and balance of plant.

**KB home**
- [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md): The open Brayton cycle · Gas generator, power extraction and why it spins itself · Shaft layouts · Compressor · Inlet filtration, fouling, erosion and washing · Combustor · Turbine, cooling and blade metallurgy · Exhaust and diagnostics · Aeroderivative, industrial and heavy-duty · History and lineage · Hot corrosion and fuel-treatment temperatures · Inlet and silencer figures
- [cases/engineering-failure-cases](cases/engineering-failure-cases.md): 1.1 The 800-hour failure: combustor liner burn-through to blade-root fatigue · 1.5 Hot corrosion from ash-bearing fuel
- [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md): Other cycles seen in brochures · The condenser and vacuum
- [concepts/ratings-and-performance](concepts/ratings-and-performance.md): Inlet cooling and power augmentation
- [concepts/emissions](concepts/emissions.md): Why a hot flame makes NOx
- [concepts/technology-selection](concepts/technology-selection.md): Family comparison (textbook ranges vs dated OEM figures)
- [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md): Inside a turbogenerator · Cooling sets the rating · Application note: floating power plants
- [concepts/plant-basics](concepts/plant-basics.md): Reliability and availability metrics
- [concepts/condition-and-storage](concepts/condition-and-storage.md): Inlet, filters and compressor
- [data/rules-of-thumb](data/rules-of-thumb.md): 8. Reliability formulas

---

## Learning paths by goal

Each path is an ordered reading list. Read the Key facts (or At a glance) first, then the sections the question needs.

### Complete beginner
1. [concepts/plant-basics](concepts/plant-basics.md): MW vs MWh, capacity factor, plant types and buyer duties: the vocabulary everything else uses.
2. [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md): compressor, combustor, turbine, shafts and what wears out.
3. [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md): simple vs combined cycle and why it changes buyer and price.
4. [concepts/ratings-and-performance](concepts/ratings-and-performance.md): heat rate, ISO vs site, gross vs net: how to read any datasheet.
5. [concepts/electrical-basics](concepts/electrical-basics.md): Hz, poles, MW vs MVA: why frequency is a gate.
6. [concepts/packages-and-scope](concepts/packages-and-scope.md): what a "package" contains and what is usually missing.
7. [concepts/technology-selection](concepts/technology-selection.md): the market map; where every family and model sits.
8. [checklists/offer-screening](checklists/offer-screening.md): the screen that ties it together.

### Screen data-center offers
1. [concepts/data-center-power](concepts/data-center-power.md): backup/bridge/prime, ratings, N+1, AI swings, island duty, gas supply: the buyer's language.
2. [cases/data-center-projects](cases/data-center-projects.md): what real campuses bought, at what size, with which permits.
3. [concepts/technology-selection](concepts/technology-selection.md): turbines vs engines and the 20–60 MW sweet spot.
4. [concepts/site-fit](concepts/site-fit.md): hot-day MW, water, noise, start time and minimum load at the buyer's site.
5. [concepts/emissions](concepts/emissions.md): DLE + SCR baseline and the DLE load floor under swinging AI load.
6. [concepts/fuels](concepts/fuels.md): gas pressure and quality against the unit's spec.
7. [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md): GSU and switchgear lead times that can sink a delivery date.
8. [checklists/offer-screening](checklists/offer-screening.md): run the gates in order.
9. [checklists/seller-question-bank](checklists/seller-question-bank.md): the first ten questions and the buyer-fit block (section I).

### Value a used aeroderivative
1. [models/ge-lm6000](models/ge-lm6000.md) (or [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md), [models/siemens-aero](models/siemens-aero.md)): decode the exact variant and its known issues.
2. [concepts/maintenance-and-life](concepts/maintenance-and-life.md): hours, cycles, trips, LLPs, swap-and-depot practice: place it on its track.
3. [data/maintenance-intervals](data/maintenance-intervals.md): the interval and LLP figures to measure distance to the next event.
4. [concepts/records-and-inspections](concepts/records-and-inspections.md): what the file must show; bulletins as deferred cost.
5. [concepts/value-and-pricing](concepts/value-and-pricing.md): value drivers in order and the price waterfall.
6. [data/prices](data/prices.md): dated public price and overhaul-cost signals, with scope caveats.
7. [concepts/market-2024-2026](concepts/market-2024-2026.md): why prices moved and whether demand holds.
8. [cases/transactions-and-offers](cases/transactions-and-offers.md): PREPA, ReflowX and the capstone waterfall worked through.

### Diligence before a purchase
1. [checklists/documents-to-request](checklists/documents-to-request.md): send one precise list early.
2. [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md): title, origin, sanctions, payment and the contract sequence.
3. [checklists/red-flags-and-scams](checklists/red-flags-and-scams.md): stop signs before money moves.
4. [concepts/records-and-inspections](concepts/records-and-inspections.md): read the file and find the gaps.
5. [concepts/maintenance-and-life](concepts/maintenance-and-life.md): check counters and labels ("zero-hour").
6. [concepts/condition-and-storage](concepts/condition-and-storage.md): storage, walkdown, controller data, oil, vibration, run test.
7. [checklists/site-inspection](checklists/site-inspection.md): the on-site list and the report.
8. [cases/engineering-failure-cases](cases/engineering-failure-cases.md): what goes wrong, so the inspector knows where to look.

### 50 Hz unit for a 60 Hz buyer
1. [concepts/electrical-basics](concepts/electrical-basics.md): the speed lock (rpm = 120 × f ÷ poles).
2. [concepts/frequency-conversion](concepts/frequency-conversion.md): drive trains, five conversion routes, time, cost and risk.
3. [concepts/technology-selection](concepts/technology-selection.md): which families are born 50 or 60 Hz.
4. The model file for the unit (for example [models/solar-turbines](models/solar-turbines.md), [models/siemens-industrial](models/siemens-industrial.md), [models/ge-lm6000](models/ge-lm6000.md), [models/ge-heavy-duty](models/ge-heavy-duty.md)): its drive train and both ratings.
5. [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md): voltage, MVA and GSU changes at the other frequency.
6. [data/electrical-equipment](data/electrical-equipment.md): reference figures for generators, GSUs and conversion.
7. [concepts/value-and-pricing](concepts/value-and-pricing.md): the discount must cover cost, time and risk.

### Heavy-duty frames
1. [models/ge-heavy-duty](models/ge-heavy-duty.md): GE ladder 6B to 9HA, classes, intervals, ratings.
2. [models/heavy-duty-non-ge](models/heavy-duty-non-ge.md): Siemens SGT5/SGT6, Mitsubishi, Ansaldo and ex-Alstom units.
3. [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md): frames earn their keep in combined cycle; HRSG and steam turbine scope.
4. [concepts/maintenance-and-life](concepts/maintenance-and-life.md): factored hours, factored starts, trips, rotor life.
5. [data/maintenance-intervals](data/maintenance-intervals.md): GER-3620P baseline table and maintenance factors.
6. [concepts/market-2024-2026](concepts/market-2024-2026.md): backlogs and slots: why new frames are years away.
7. [data/lead-times](data/lead-times.md): dated lead-time and slot statements.
8. [cases/engineering-failure-cases](cases/engineering-failure-cases.md): 7F wheel cracking, Frame 5 bucket, Towantic 7HA.01.

### Reciprocating engines vs turbines
1. [models/reciprocating-engines](models/reciprocating-engines.md): Wärtsilä, Bergen, Jenbacher, Caterpillar figures and checks.
2. [concepts/technology-selection](concepts/technology-selection.md): family comparison, weight, start, part load, redundancy arithmetic.
3. [concepts/data-center-power](concepts/data-center-power.md): island duty, load steps and rating classes that decide the choice.
4. [concepts/emissions](concepts/emissions.md): engines' 90 ppm basis, SCR and methane slip vs turbine combustors.
5. [concepts/site-fit](concepts/site-fit.md): heat and altitude behaviour, water use.
6. [cases/data-center-projects](cases/data-center-projects.md): VoltaGrid/Jenbacher, Liberty/Bergen, Monarch/Caterpillar alongside turbine projects.
7. [data/lead-times](data/lead-times.md): engines a year or two vs aeros about 40 months.

### Engineering depth
1. [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md): Brayton cycle, compressor stall, combustors, blade metallurgy, EGT diagnostics.
2. [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md): HRSG design, steam turbine, condenser, water chemistry.
3. [concepts/ratings-and-performance](concepts/ratings-and-performance.md): corrections, inlet cooling, degradation, part load.
4. [concepts/emissions](concepts/emissions.md): NOx formation, DLE physics, SCR chemistry and temperature window.
5. [concepts/electrical-basics](concepts/electrical-basics.md) then [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md): capability curve, excitation, synchronizing, protection.
6. [cases/engineering-failure-cases](cases/engineering-failure-cases.md): failure mechanisms with their sequence.
7. [data/rules-of-thumb](data/rules-of-thumb.md): all conversion factors and reliability formulas.

---

## How to teach from the KB

1. **Start from first principles.** Explain why the thing behaves as it does before giving numbers: a turbine swallows a fixed volume of air, so hot air means fewer MW; frequency is locked to rpm, so a direct-drive frame is born 50 or 60 Hz. The "How it works" sections are written for this.
2. **Then the figures.** Give the number with its basis, date and source, from the Key facts (concepts) or At a glance (models) table. Say the trust label when it matters ("a vendor claim", "a broker statement"). Never quote a figure without its basis.
3. **Then a real case.** Anchor each idea in a documented plant or deal: Mariposa, Orange Grove, La Luz and Pico for the LM6000; PREPA for price; Colossus and Stargate for data centers; the 7F wheel and the 800-hour failure for records and diagnostics. Cases live in `cases/`.
4. **Then the deal implication.** Close every topic with what it does to fit, value or risk, using the "What it means for a deal" and "Traps and red flags" sections, and the matching checklist item.
5. **Summaries.** For a short summary of a topic, use that file's Key facts or At a glance; for a lesson recap, use the takeaways above and point to the KB home sections.
6. **Check understanding.** Ask one question at a time from [quiz](quiz.md), starting with recall, then apply, then judge-an-offer scenarios. Mark, explain the reasoning, cite the KB file.
7. **Respect conflicts.** Where a file's "Conflicts and gaps" section shows two values, teach both with dates and say which to trust. Respect the fact-check corrections (for example LMS100 ramp 50 MW/min, not 500).
8. **Keep the voice neutral.** Teach to any trader; prices are dated indications, never quotes.
