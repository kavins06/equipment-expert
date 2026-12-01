---
id: glossary
title: Glossary of trade and engineering terms
type: glossary
covers: [acronyms, broker-sheet jargon, rating bases, maintenance counters, emissions and permit terms, electrical terms, fuel terms, deal and payment terms, model and family names, renames]
as_of: 2026-11
related: [conflicts-and-gaps, concepts/plant-basics, concepts/ratings-and-performance, concepts/maintenance-and-life, concepts/emissions, concepts/electrical-basics, concepts/deal-mechanics-and-risk, data/model-ratings]
---

# Glossary

Every term and acronym a trader meets on a broker sheet or in this knowledge base, A to Z. Each entry: **Term** (expansion) — plain definition, a figure where it helps (value, basis, date, source, trust label) — the trap, if there is one — the canonical file and heading. Figures are restated from the canonical file; if a figure here and there ever differ, the canonical file wins. Where sources disagree, see [conflicts-and-gaps](conflicts-and-gaps.md).

How to read a model name: GE frame numbers starting 6 are geared (50/60 Hz), 7 are 60 Hz, 9 are 50 Hz; Siemens SGT5 = 50 Hz, SGT6 = 60 Hz; "OGT" = renamed SGT (2026). See [models/ge-heavy-duty](models/ge-heavy-duty.md#naming-and-frequency-rules) and [models/heavy-duty-non-ge](models/heavy-duty-non-ge.md#model-numbers-tell-the-frequency).

## 0–9

**18-18 / 18-5 retaining rings** (18Mn-18Cr and 18Mn-5Cr generator rotor retaining rings) — Steel rings holding the rotor end windings. 18Mn-5Cr rings suffer intergranular stress corrosion cracking; GEK 103566J asks for their replacement or more frequent inspection; EPRI found 18-18 ring damage event-driven, not time-based. Trap: some OEMs still want time-based 18-18 inspection; do not merge with magnetic 4340-steel rings (an FT8 issue). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#generator-condition-failure-modes-and-inspection)

**1x1, 2x1** (combined-cycle layouts) — Number of gas turbines (each with its own HRSG) feeding one steam turbine. A 2x1 halves plant minimum load because one GT can shut down: GE 9HA 1x1 33% vs 2x1 15% (GE Vernova catalog, 10/2025, p.75 [OEM]). Two SGT-800s (62 MW each) in a 2x1 give 182 MW gross at 60.6% (Siemens Energy CC data, 2025 [OEM]). Trap: Siemens CC figures are net in 2019 documents and gross in 2025 ones. → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#combined-cycle)

**2PNRH, 3PRH** (HRSG design codes) — 2PNRH: two steam pressures, no reheat, about 900 psia / 62 bar, typical behind aeros (414–500 °C exhaust). 3PRH: three pressures with reheat, about 2,400–2,685 psia (165–185 bar) and 585–600 °C, behind F and H frames (GE 2017 catalog, 12/2016 [OEM-old]; Siemens Energy CC data, 2025 [OEM]). → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#inside-the-hrsg)

**6B, 6F, 7E, 9E, 7F, 9F, 7HA, 9HA** (GE heavy-duty frame names) — First digit gives frequency (6 geared 50/60 Hz; 7 = 60 Hz direct; 9 = 50 Hz direct); letter gives class; ".01/.02/.03" the iteration. Range 45 MW (6B.03) to 571 MW (9HA.02), net ISO simple cycle (GE Vernova catalog, 10/2025 [OEM]). Old names on broker sheets: MS5001 = Frame 5, PG6581B = Frame 6B, 7EA/7FA/9FA = older E/F ratings. → [models/ge-heavy-duty](models/ge-heavy-duty.md#at-a-glance)

## A

**A/B/C inspection** (ex-Alstom inspection scheme) — On ex-Alstom GT13, GT24 and GT26: A = borescope and visual without opening; B = A plus functional checks; C = opening and major inspection (GE GER-3620P, 2021, p.28 [OEM]). Trap: "C-inspection done" on a GT24/GT26 means a full opening, not a minor check. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-frame-inspection-ladder)

**ACC** (air-cooled condenser) — Condenses steam-turbine exhaust with fans instead of cooling water. Saves water, generally gives up some output on hot days; no input gives a numeric penalty. → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#cooling-and-water)

**Advance-fee fraud** — Scam that asks for fees, "proof of funds" or "blocking of funds" before a deal is funded. FBI red flags: returns out of proportion to risk, advance fees, improper use of real banks' names (FBI IC3 PSA, 03/2019 [gov]). → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#bank-instruments-and-advance-fees)

**Aeroderivative (aero)** — Gas turbine built from a jet-engine core: light, high pressure ratio (up to about 42 vs 12–24 for frames; UKERC/ETI review, 09/2016, p.10 [independent]), starts in about 5 min, maintained by swapping the engine or modules at a depot. Units about 25–116 MW. Trap: hot-section intervals are shorter and parts are life-limited in cycles. → [concepts/technology-selection](concepts/technology-selection.md#aeroderivatives-jet-engine-cores)

**AFC** (Application for Certification) — The California Energy Commission (CEC) siting application for a power plant (e.g. Pico 02-AFC-3, Mariposa 09-AFC-3). → [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#the-engine-as-filed)

**Air-ride trailer** — Truck trailer with air suspension. An LM6000 No. 4B bearing showed deep outer-race flaking at 6 and 12 o'clock after transport without one (COMBINED CYCLE Journal No. 53, 2Q/2017, p.78 [trade-press]). → [concepts/condition-and-storage](concepts/condition-and-storage.md#logistics-reality)

**Ammonia slip** — Unreacted ammonia leaving an SCR. Limit 5 ppm in California (Mariposa FDOC, BAAQMD, 11/2010 [permit]); 10 ppm at La Luz, NM (La Luz Title V application, NMED, 02/2022 [permit]). Trap: 5 ppm is an ammonia limit, not a NOx limit; recent NOx permits are 2–2.5 ppm. → [concepts/emissions](concepts/emissions.md#tool-3-clean-the-exhaust-scr-and-oxidation-catalyst)

**Annular, can-annular, silo combustor** — Annular: one continuous ring (LM6000). Can-annular: a ring of separate cans (FT8, H-25 with 10 cans, Siemens H/HL with 12 or 16). Silo: one or two large external chambers (Siemens SGT5/SGT6-2000E). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#combustor)

**AP-42** (US EPA Compilation of Air Pollutant Emission Factors) — EPA's emission-factor manual; §3.1 covers gas turbines (04/2000 [gov]). Its factors are per MMBtu HHV. Used where a pollutant is not on CEMS. → [concepts/emissions](concepts/emissions.md#emission-factors-ap-42)

**Apparent power (MVA)** — Total power a generator carries, combining real power (MW) and reactive power (Mvar). MW = MVA × power factor: a Brush BDAX 72-290ER, 82.974 MVA × 0.850 = 70.528 MW (Brush data sheet, 06/2011 [OEM-old]). Trap: a generator rated in MVA is not that many MW. → [concepts/electrical-basics](concepts/electrical-basics.md#real-power-reactive-power-and-mva)

**As is, where is** — Sale with no performance guarantee or warranty, at the unit's current location. Protection then rests on inspection, a run test and any transferable OEM warranty [general-practice]. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#performance-guarantees)

**ASME PTC 22** (ASME Performance Test Code for gas turbines) — Test code for measured output and heat rate. The 2008 GE Peru LM6000 test used PTC 22-1997, before 200 fired hours, within 3 days after an off-line water wash, SPRINT on (GE–Empresa Eléctrica Nueva Esperanza contract, SEC Exhibit 10.11, 09/2008 [OEM-old]). Trap: a used unit will not match "new and clean" numbers; agree corrections and pass marks first. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#how-a-performance-test-works)

**ASP** (Authorized Service Provider) — GE-licensed aero depot. Level 4 shops do full overhauls (2017: IHI, MTU Germany, TCT Airdrie); Level 2 centers do quick-response work, rotable exchanges and lease engines (COMBINED CYCLE Journal No. 53, 2Q/2017, p.72–77 [trade-press]). The LMS100 has no ASPs; GE only. → [concepts/records-and-inspections](concepts/records-and-inspections.md#support-and-contracts-that-travel)

**"As removed"** — An engine sold as it came out of service, with no shop workscope. Treat as unknown condition (course research note H2 §5.2 [course-synthesis]). → [concepts/records-and-inspections](concepts/records-and-inspections.md#reading-a-shop-visit-report)

**Auxiliary transformer (unit auxiliary transformer)** — Small transformer tapped between generator and GSU that feeds the plant's own motors, pumps and controls. No input gives sizing figures (gap). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#electrical-scope-package-ebop-turnkey)

**Availability** — Share of time a unit can run when needed. Typical plants 88–90% (WSP Q&A, about 2025 [independent]); NERC GADS 1996–2000 combined cycle 90.96% (Pico Staff Assessment, CEC, 03/2003 [permit]); some data-center operators want 99.999% supply reliability (WSP). Trap: plant vs turbine availability and different years are not comparable. → [concepts/plant-basics](concepts/plant-basics.md#reliability-and-availability-metrics)

**AVR** (automatic voltage regulator) — Controls generator excitation to hold voltage or reactive output. Part of the generator scope in a package. → [concepts/electrical-basics](concepts/electrical-basics.md#excitation-and-voltage-control)

## B

**Back-to-birth (BtB)** — An unbroken record trail for a life-limited part since manufacture. GE Aerospace's TRUEngine label marks LLPs with GE-verified records, tracked by TSN and CSN (GE Aerospace TRUEngine page, accessed 11/2026 [OEM]). Trap: no public source describes industrial back-to-birth practice (gap); missing trail cuts LLP value. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#life-limited-parts-and-rotor-life)

**Backup (standby) power** — On-site generation that starts only when the grid fails; the grid feeds the site. → [concepts/data-center-power](concepts/data-center-power.md#the-three-jobs)

**BACT** (Best Available Control Technology) — The emission limit a US permit sets as the best achievable for a new source. California BACT is 2.5 ppm NOx for simple cycle and 2 ppm for combined cycle (BC MoE / SNC-Lavalin report, 03/2013 [gov]). At BAAQMD "BACT 2" = achieved in practice, "BACT 1" = feasible and cost-effective, triggered at 10 lb/day per pollutant (Mariposa FDOC, 11/2010, p.29, p.37 [permit]). → [concepts/emissions](concepts/emissions.md#permits-what-decides-them)

**Balance of plant (BOP)** — Everything around the turbine package: foundations, gas and water supply, transformers, switchyard, emissions monitoring. OEM ratings exclude it ("balance of plant equipment excluded", GE LM6000 product information [OEM]). In 23 peaking LMS100s, 37% of forced-outage incidents came from BOP (ORAP via COMBINED CYCLE Journal No. 53, 2Q/2017 [trade-press]). → [concepts/packages-and-scope](concepts/packages-and-scope.md#balance-of-plant-not-in-the-package)

**Balancer** (Wärtsilä 34SG Balancer) — Power-optimised 20V34SG: 10.777 MW (50 Hz) / 10.368 MW (60 Hz) at generator terminals, 47.6/47.5%, 136 t dry (Wärtsilä leaflet, 04/2022 [OEM]). → [models/reciprocating-engines](models/reciprocating-engines.md#at-a-glance)

**Baseload** — Running most hours of the year. California treats a capacity factor of 60% or more (5,256 h/yr) as baseload (CA Title 20 §2900, cited in Mariposa FDOC, 11/2010 [permit]). → [concepts/plant-basics](concepts/plant-basics.md#plant-types)

**Behind-the-meter (BTM)** — Generation on the customer's side of the utility meter, such as a data center's own plant. Enverus expects 29.6 GW of US BTM gas additions through 2030, about 88% for data centers (Enverus via Pipeline & Gas Journal, 09/2026 [analyst]). → [concepts/data-center-power](concepts/data-center-power.md#behind-the-meter-and-island-mode)

**Bergen B36:45** — Medium-speed gas engine (Bergen Engines, ex-Rolls-Royce). B36:45V20 AG1 11.2 MWe (Powertrain International, 05/2026 [trade-press]); AG2 12.5 MWe (index only [unverified]); 720 rpm at 60 Hz. Trap: no current public datasheet; the Crusoe "about 750 MW" deal does not reconcile with a 27-unit snippet. → [models/reciprocating-engines](models/reciprocating-engines.md#at-a-glance)

**BESS** (battery energy storage system) — Batteries beside turbines or engines to absorb fast load swings. xAI Colossus 1 added 150 MW of Tesla Megapacks (SemiAnalysis, 09/2026 [analyst]). → [concepts/data-center-power](concepts/data-center-power.md#batteries-flywheels-and-synchronous-condensers)

**Black start** — Starting a plant with no outside power, then helping restart the grid. Orange Grove (2 × LM6000) uses a Cummins GTA38-G2 gas engine, 965 bhp, for black start (Orange Grove petition, CEC, 2021 [permit]). An island data center must black-start itself. → [concepts/data-center-power](concepts/data-center-power.md#island-duty-load-steps-starts-and-faults)

**Blanket lien** — A lender's lien over all of a company's assets, which covers a turbine without naming it. Run a UCC lien search and get a written lien-free warranty. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#title-and-the-ownership-chain)

**Block load (load step)** — Sudden application of a large share of rated load in one step. A turbine packager quotes ±4.5% transient frequency for a 100% block load and ±0.3% steady state (Stewart & Stevenson GTS-3200 sheet, ©2023 [OEM]). Trap: island data centers need the unit's load-step capability in writing. → [concepts/data-center-power](concepts/data-center-power.md#island-duty-load-steps-starts-and-faults)

**Boom Supersonic "Superpower"** — New-entrant 42 MW turbine; 1.21 GW signed with Crusoe (Baxtel, 04/2026 [vendor-claim]). No operating record in the inputs. → [concepts/market-2024-2026](concepts/market-2024-2026.md#how-the-market-is-filling-the-gap)

**Borescope** — Thin camera fed through casing ports to see inside without disassembly. Sees surfaces only; sub-surface cracks need NDT. LM6000 field inspection every 4,000 h, 450 cycles or annually (GE LM6000 Engine Session deck, 2010, p.57 [OEM-old]). The most useful single condition document on a used unit: a recent video plus written report tied to the engine serial. → [concepts/records-and-inspections](concepts/records-and-inspections.md#the-borescope-report)

**Brayton cycle, Rankine cycle** — Brayton: the gas turbine cycle (compress, burn, expand) running continuously. Rankine: the steam cycle (boil, expand, condense, pump). A combined cycle is Brayton topping plus Rankine bottoming. → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#the-open-brayton-cycle)

**Bridge power** — On-site generation that runs full time until the grid connection arrives, then moves, is sold or steps down to backup. Rentals "tend to run for between two and five years" (New APR Energy CEO, 03/2025 [vendor-claim]). Bridge fleets become used supply. → [concepts/data-center-power](concepts/data-center-power.md#the-three-jobs)

**Brushless exciter** — See **Exciter**.

**Btu** (British thermal unit) — US heat unit used in heat rates (Btu/kWh) and gas heating values (Btu/scf). 1 Btu/kWh = 1.055 kJ/kWh. → [data/rules-of-thumb](data/rules-of-thumb.md#1-units-and-conversions)

**Buckets** — GE's name for rotating turbine blades on its frames (nozzles are the stationary vanes). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-frame-inspection-ladder)

**Bulletin (Service Bulletin SB, Product Bulletin PB, TIL)** — Maker's notice of required or recommended work. GE aeros: SBs cover the engine, PBs the package; categories Alert, Campaign, Routine, Optional; eight timing codes from "prior to startup" to "at first depot visit". GE frames: Technical Information Letters (COMBINED CYCLE Journal No. 81, 2025, p.28 [trade-press]). Trap: open bulletins are deferred cost the next owner pays. → [concepts/records-and-inspections](concepts/records-and-inspections.md#bulletins-the-makers-to-do-list)

**Business email compromise (BEC)** — Fraudster intercepts or spoofs email to change wiring instructions. Confirm by phone with someone you already know before any money moves (FBI 2020 PSA via search snippet [gov]). → [checklists/red-flags-and-scams](checklists/red-flags-and-scams.md#a-money-and-bank-paper-flags-stop)

**Bypass stack** — A stack with a damper (or flapper valve) that lets a gas turbine run without its steam cycle, at the cost of leakage and maintenance (NETL Gas Turbine Handbook, c.2006, p.60 [gov]; UKERC, 09/2016, p.25 [independent]). Enables phased construction: GTs first, HRSG and ST 6–12 months later. → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#combined-cycle)

## C

**CACA, TEAAC** (closed air circuit air cooled; totally enclosed air-to-air cooled) — Closed-loop generator air cooling with an air-to-air cooler; needs no water. See also **TEWAC**, **ODP**. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#cooling-sets-the-rating)

**CAISO, ERCOT, FERC, NERC** — California grid operator; Texas grid operator; US Federal Energy Regulatory Commission; North American Electric Reliability Corporation. They set reactive-power, interconnection and reliability rules; one West Texas campus was told ERCOT interconnection could take five to seven years (POWER, 10/2025 [trade-press]). → [concepts/electrical-basics](concepts/electrical-basics.md#grid-rules-on-reactive-power)

**Capability curve (D-curve)** — Chart of a generator's real and reactive power limits: stator current caps MVA (outer arc), field heating caps vars exported, stator end-core heating caps vars absorbed, and the turbine caps MW (that line moves left on hot days). → [concepts/electrical-basics](concepts/electrical-basics.md#the-capability-curve-d-curve)

**Capacity** — The most power a plant can deliver, in MW. → [concepts/plant-basics](concepts/plant-basics.md#power-energy-and-capacity)

**Capacity factor** — Energy produced in a year ÷ energy at full power all year (8,760 h). A peaker at about 600 h/yr is about 7% (CEC figure from the Pastoria case, cited in Mariposa FDOC, 11/2010, p.19 [permit]). Trap: the 600 h statistic is pre-2010; use as an order of magnitude. → [concepts/plant-basics](concepts/plant-basics.md#capacity-factor)

**Capital lease** — A lease that works like a financed purchase. Fermi America signed one for seven GE TM2500s, 157.5 MW nameplate (22.5 MW each, basis not stated) (Power Technology / Modern Power Systems, 11/2025 [trade-press]). → [cases/transactions-and-offers](cases/transactions-and-offers.md#fermi-america-leases-seven-tm2500s-texas-2025)

**CEC** (California Energy Commission) — Licenses thermal plants of 50 MW or more in California (siting under Title 20). Its filings (AFC, Staff Assessment) are strong plant-level sources [permit]. → [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#the-engine-as-filed)

**CEMS, PEMS** (continuous / predictive emissions monitoring system) — CEMS measures NOx plus O₂ or CO₂ (often CO and NH₃) at least every 15 min and rolls data into hourly to 12-month values; PEMS predicts emissions from process data, cheaper but "perceived as less sensitive" to upsets (BC MoE report, 03/2013 [gov]). → [concepts/emissions](concepts/emissions.md#monitoring-cems-pems-and-source-tests)

**Certificate of origin** — Document stating where equipment was made. Get one for engine, generator and package separately: buyers' no-Chinese-equipment rules apply to each. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#origin-export-and-sanctions)

**CF6-80C2** — GE aircraft engine whose core the LM6000 derives from. ProEnergy's PE6000 uses overhauled CF6-80C2 cores with new LP parts. → [models/proenergy-pe6000](models/proenergy-pe6000.md#identity-and-variants)

**Chiller (inlet chiller)** — Mechanical or absorption refrigeration that cools inlet air; works on humid days but costs parasitic power. The 2008 Peru LM6000 contract chilled 89.8 °F inlet air to 46 °F (GE contract, 09/2008 [OEM-old]). → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#inlet-cooling-and-power-augmentation)

**CI** (combustion inspection) — First and smallest frame inspection: liners, end covers, fuel nozzles, transition pieces, crossfire tubes and related parts, plus a borescope. GE 7F.03 CI at 24,000 factored hours or 900 factored starts (GE GER-3620P, 2021, Fig. 36 [OEM]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-frame-inspection-ladder)

**Class F insulation, class B rise** — Generator winding insulation rated for class F temperature but run at class B temperature rise; the gap is a life and overload reserve. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#reading-a-generator-data-sheet)

**Clutch (SSS clutch) and synchronous condenser** — A self-synchronizing clutch lets the generator keep spinning with the turbine stopped, so it supports grid voltage as a synchronous condenser. TVA runs LM6000s with SSS clutches; 16 LM6000VELOX at Kingston (GE Vernova catalog, 10/2025, p.11 [OEM]). Trap: FT8 units windmilling in condenser mode suffered rotor lock-ups from poor lubrication. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#synchronous-condenser-duty)

**CO** (carbon monoxide) — Pollutant from incomplete burning; rises as the flame cools, the opposite of NOx. → [concepts/emissions](concepts/emissions.md#co-and-the-emissions-window)

**COD** (commercial operation date) — Date a plant starts commercial service. LG&E/KU paid a $25 million reservation fee to hold a GE turbine for a 2030 COD (Kentucky PSC Case 2025-00045 via GridLab, 09/2025 [permit]). → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#slots-rentals-and-leases)

**Cogeneration (CHP)** — Combined heat and power: using exhaust heat directly for steam or hot water. Up to 84% of fuel energy used (EPA AP-42 §3.1, 04/2000 [gov]). Only works with a year-round heat user. → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#cogeneration-chp)

**Combined cycle (CC)** — Gas turbine exhaust feeds an HRSG whose steam drives a steam turbine: Brayton topping plus Rankine bottoming. About 2/3 GT and 1/3 steam (GE for DOE/NETL NGGT study, 12/2001 [gov]). LM6000PF+ SPRINT: 56.9 MW at 41.0% simple cycle vs 75.8 MW at 54.9% in a 1x1 (GE factsheet 09/2025 via Green Gas Turbines [OEM]). → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#combined-cycle)

**Combustion dynamics ("rumble")** — Pressure oscillations in lean premix combustors; can crack hardware and cause flameouts, especially when fuel composition swings. → [concepts/emissions](concepts/emissions.md#dles-load-window-and-fuel-sensitivity)

**Combustion inspection** — See **CI**.

**Combustor** — Section where fuel burns in compressed air. Its type (SAC with water injection, or DLE) decides emissions and permits. → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#combustor)

**Compressor** — Front section of a gas turbine that squeezes the air. It uses about half or more of the turbine's work: about 50% (NETL Gas Turbine Handbook, c.2006 [gov]); 50–70% (UKERC, 09/2016 [independent]). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#compressor)

**Condenser** — Heat exchanger under the steam turbine where spent steam turns back to water, pulling a vacuum. Water-cooled condenser 0.034–0.051 bar at ISO (UKERC, 09/2016 [independent]). Trap: GE's 10/2025 catalog mis-converts condenser areas to ft²; use m². → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#the-condenser-and-vacuum)

**Continuous rating** — ISO 8528-1 genset rating for unlimited hours at constant load, no overload. → [concepts/data-center-power](concepts/data-center-power.md#genset-rating-classes-iso-8528-1-and-uptime-tiers)

**Cooling tower** — Evaporates water to cool condenser water; the big water user in a CC. Pico evaporates 364 gpm and blows down 182 gpm of a 655 gpm average (Pico Staff Assessment, CEC, 03/2003, p.162 [permit]). → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#cooling-and-water)

**CO (oxidation) catalyst** — Exhaust catalyst that burns off CO and VOC: about 85% CO and 50% VOC (La Luz application, 02/2022 [permit]); >90% CO and 85–90% formaldehyde (EPA AP-42, 04/2000 [gov]). US HAP rules effectively require one on new turbines. → [concepts/emissions](concepts/emissions.md#tool-3-clean-the-exhaust-scr-and-oxidation-catalyst)

**CSA** (contractual service agreement) — GE's term for a long-term service contract; see **LTSA**. → [concepts/records-and-inspections](concepts/records-and-inspections.md#support-and-contracts-that-travel)

**CSN, CSO** (cycles since new / since overhaul) — Aviation-style cycle counters for aero engines and LLPs. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#which-hours-the-counter-ledger)

**Cycle (life-limited parts)** — One start, run to load and stop. Aero disks and shafts have hard cycle limits; a trip counts as several cycles (LM6000 PC HPT stage-2 disk: Kt 2.67; GEK 105059, ~2007 [OEM-old]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#aeroderivative-cycles-and-trips)

## D

**Daisy chain** — String of brokers between buyer and owner, each adding margin and none able to deliver. Ask for the signed mandate and talk to the owner. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#broker-chains)

**Degradation** — Gradual loss of output and efficiency in service: about 2–3% from the new rating, up to 5% between overhauls, recoverable to within 1–1.5% after overhaul (UKERC, 09/2016, p.28 [independent]). → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#degradation-and-recovery)

**Demineralised (demin) water** — Very pure water with minerals removed; needed for water injection, SPRINT and steam cycles. A water-injected LM6000 with SPRINT can use about 24,000 lb/h (13,398 + 10,505) (La Luz application, 02/2022, p.53 [permit]). → [concepts/site-fit](concepts/site-fit.md#water)

**Depot** — Shop where removed aero engines are overhauled. Independent depot overhaul of the owner's own engine about 120 days after induction (ProEnergy cut sheet, 02/2026 [vendor-claim]); GE major via exchange "<50 days". Trap: these measure different services (own engine vs pool swap). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-aeroderivative-way-swap-dont-open)

**Design day (design temperature)** — Hottest condition a buyer sizes for; output then sets how many units are needed. → [concepts/site-fit](concepts/site-fit.md#hot-days)

**Diffusion flame** — Fuel and air meet at the flame front and burn hot near stoichiometric, making high NOx unless water or steam is injected (SAC). → [concepts/emissions](concepts/emissions.md#why-a-hot-flame-makes-nox)

**DLE** (dry low emissions) — Combustor that premixes fuel and air lean so the flame burns cooler, cutting NOx without water, typically about 9–25 ppm before SCR. Works only inside a load window: LM6000 GT turndown 50% DLE vs 25% SAC (GE 2017 catalog [OEM-old]); analysts put the DLE floor near half load, about 35% with upgrades (SemiAnalysis, 09/2026 [analyst]). Trap: SAC→DLE is not a bolt-on; DLE dislikes changing fuel. → [concepts/emissions](concepts/emissions.md#tool-2-dry-low-emissions-dle--dln--solonox)

**DLN** (dry low NOx) — GE's frame term for DLE (e.g. DLN-1, DLN 2.6). Same principle. → [concepts/emissions](concepts/emissions.md#tool-2-dry-low-emissions-dle--dln--solonox)

**Droop, isochronous** — Speed-control modes. Isochronous holds frequency, but only one unit per island can do it; droop (δ = Δf/ΔP) shares load among units (Raddum, MSc thesis, Umeå/Siemens, 2020 [independent]). → [concepts/electrical-basics](concepts/electrical-basics.md#frequency-control-inertia-and-island-grids)

**Dual fuel** — Unit that can burn two fuels, usually gas and diesel, via a liquid fuel skid; best systems switch while running. LM aero intervals are halved on diesel (GE Vernova via CCJ 2025 [trade-press]); GE frames count distillate at fuel severity 1.5 (GER-3620P, 2021 [OEM]). Trap: liquid systems often fail when needed; check permit hours on liquid. → [concepts/fuels](concepts/fuels.md#dual-fuel-and-diesel-backup)

**Duct burner (duct firing, supplementary firing)** — Extra burners in the HRSG for more steam on demand: more MW, lower efficiency. Pico: 122 MW at 48.4% LHV unfired vs 147 MW at 45.7% fired (Pico Staff Assessment, CEC, 03/2003 [permit]). → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#duct-firing-supplementary-firing)

## E

**EBH, ES** (equivalent base-load hours, equivalent starts) — Siemens HL-class counters: inspection at 33,000 EBH or 1,250 ES (Siemens gas turbine portfolio, 02/2019 [OEM-old]). See **EOH**. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#factored-hours-ge-frames)

**eBOP** (electrical balance of plant) — Electrical scope outside the generator package: GCB or MV switchgear, GSU, HV breaker, auxiliary transformer, MCCs, DC system, grounding, cable. GE's TM2500 packaged substation: 2 × 42 MVA GSUs at 13.8 kV (60 Hz) feeding 145 kV-class GIS (GE eBOP brochure GEA12798A, 2014 [OEM-old]). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#electrical-scope-package-ebop-turnkey)

**Economiser, evaporator, superheater, reheater** — HRSG heat-exchange sections from the cold end to the hot end; reheat appears on 3PRH units behind F/H frames. → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#inside-the-hrsg)

**Efficiency (LHV)** — Share of fuel energy that becomes electricity. Efficiency = 3,412.14 ÷ heat rate (Btu/kWh) = 3,600 ÷ heat rate (kJ/kWh). LMS100: 7,935 Btu/kWh = 43.0% at 50 Hz (GE Vernova LMS100 factsheet, 09/2025 [OEM]). Trap: always check LHV vs HHV and gross vs net. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#heat-rate-and-efficiency)

**E, F, H, HL, J class** (heavy-duty frame generations) — Each step fires hotter and compresses harder. Simple-cycle net ISO examples: 9E.03 34.3%, 7F.05 38.5%, 9HA.02 44.0% (GE Vernova catalog, 10/2025 [OEM]); Siemens HL 42.6–42.8% gross (Siemens portfolio, 2019 [OEM-old]). Mitsubishi J-class holds the Joetsu CC record, 63.62% (12/2022, via Guinness in KTH thesis 2023 [independent]); no J-class MW ratings in the inputs (gap). → [concepts/technology-selection](concepts/technology-selection.md#heavy-duty-frames-built-like-steam-turbines)

**EGT, T7, exhaust spread** (exhaust gas temperature) — Exhaust thermocouple readings; corrected EGT = T7 ÷ θ (ambient temperature ratio). Spread between thermocouples shows a hot or cold combustor; combustion swirl rotates the streak before it reaches the thermocouples. An unnoticed liner burn-through destroyed a turbine at 800 h (engineering reference guide [unverified]). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#exhaust-and-diagnostics)

**EIA reference costs** (US Energy Information Administration) — Pre-surge capital-cost baselines: aero simple-cycle plant ≈$1,606/kW, H-class simple cycle ≈$836/kW, 2023 dollars (EIA / Sargent & Lundy, 01/2024 [gov]). Trap: 2026 market prices are well above them; use only as a 2023 baseline and for the aero ≈ 2× frame ratio. → [data/prices](data/prices.md#2-installed-plant-cost-kw)

**EMx (SCONOx), XONON** — Alternatives to SCR seen in 2010 permits. EMx at Redding Unit 5 (45 MW CC) "not able to reliably and continuously operate" at 2.0 ppm; XONON catalytic combustion demonstrated only up to 10 MW (Mariposa FDOC, BAAQMD, 11/2010, p.39–44 [permit]). → [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#case-2-mariposa-energy-project--four-unit-peaker-alameda-county-ca-baaqmd-app-20737--cec-09-afc-3-2010)

**Engine exchange** — Replacing an aero engine with a spare or lease engine instead of repairing it on site: GE whole-engine exchange in a 2–3 day outage (GE Vernova aero repair page, accessed 11/2026 [OEM]). Trap: check which engine serial is now in the package. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-aeroderivative-way-swap-dont-open)

**EOH** (equivalent operating hours) — One counter that converts each start (and trips, fuel effects) into equivalent hours and adds them to running hours; used by Siemens and the ex-Alstom fleet. SGT-800 (OGT-800): up to 60,000 EOH between majors (Omterra OGT-800 page, 11/2026; Siemens brochure 2017 [OEM]). Trap: every OEM counts differently (TWI FAQ [independent]); never compare EOH with GE factored hours directly. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#factored-hours-ge-frames)

**Equipment Only, Engineered Equipment Package, Turnkey** (GE scope levels) — Equipment Only: GE guarantees the equipment. Engineered Equipment Package: GT + ST + generator + HRSG + controls + condenser, with CC performance, operability and near-field acoustics guarantees. Turnkey: plant emissions, far-field acoustics and commercial operation date (GE Vernova Gas Power catalog, 10/2025, p.14–15 [OEM]). Most used offers sit at Equipment Only. → [concepts/packages-and-scope](concepts/packages-and-scope.md#three-levels-of-scope)

**Erosion, fouling** — Inlet particles larger than 5 µm erode blades permanently; smaller than 1 µm cause most fouling, partly (online) or largely (offline) reversed by washing (EPRI study in CCJ No. 53, 2Q/2017 [trade-press]). → [concepts/condition-and-storage](concepts/condition-and-storage.md#inlet-filters-and-compressor)

**Escrow** — A third party holds payment until agreed conditions are met. With a bank-verified letter of credit, the safe way to pay. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#paying-safely)

**Evaporative cooler, fogging** — Inlet cooling by adding water to the air. Evaporative media: 1.5–3 mbar pressure drop, best on dry days. Fogging: nozzles at about 140 bar bring air to 90–95% RH with negligible pressure drop (NETL Handbook c.2006; UKERC 09/2016 [gov/independent]). Trap: a rating may assume it is on. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#inlet-cooling-and-power-augmentation)

**Exciter (brushless, static)** — Feeds the generator rotor's magnetic field. Package generators are usually brushless, often with a permanent-magnet generator (PMG) pilot; large frames often use static excitation through slip rings and brushes. → [concepts/electrical-basics](concepts/electrical-basics.md#excitation-and-voltage-control)

**Export control, sanctions screening** — Screen every party against sanctions lists; export-control classification for turbines was not researched (gap). → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#origin-export-and-sanctions)

## F

**FAC** (flow-accelerated corrosion) — Thinning of HRSG tube and pipe walls by fast-moving water; "the No. 1 problem in HRSGs" (COMBINED CYCLE Journal No. 53, 2Q/2017 [trade-press]). A probe found 60–65% wall loss near an upper header (CCJ No. 81, 2025 [trade-press]). → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#hrsg-reliability-and-inspection)

**Factored hours, factored starts** — GE frame counters adjusted for how hard the unit ran (fuel, peak firing, water injection, trips). Inspection falls due when either factored count reaches its limit: 7F.03 CI/HGP 24,000 h or 900 starts; major 48,000 h or 2,400 starts (GE GER-3620P, 2021, Fig. 36 [OEM]). Trap: a peaker with many trips can be "older" than its hours suggest. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#factored-hours-ge-frames)

**Fault current** — Current a source delivers into a short circuit. Engines and turbines deliver 5–10× rated current; inverter sources about 1.2–2× (SemiAnalysis, 09/2026 [analyst]). Island sites need enough to trip protection. → [concepts/data-center-power](concepts/data-center-power.md#island-duty-load-steps-starts-and-faults)

**FDOC, PDOC** (Final / Preliminary Determination of Compliance) — California air-district permit decisions for a CEC-licensed plant; the Mariposa FDOC (BAAQMD, 11/2010) is a core source. Trap: text and tables inside one FDOC disagree; trust the permit conditions. → [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#the-engine-as-filed)

**Fired hours** — Hours with flame in the combustor; the number that wears hot parts. Operating hours (rotor turning) are higher. Trap: package hours and engine hours differ when engines move; one Solar Taurus 65 listing showed 80,200 package hours and 2,700 engine hours (Exapro listing via course research note H2 §5 [broker]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#which-hours-the-counter-ledger)

**Firing temperature, TIT** (turbine inlet temperature) — Gas temperature entering the turbine; the ruling design parameter. +55 °C (100 °F) gives about +10–13% power and +2–4% efficiency (NETL Gas Turbine Handbook, c.2006, p.35 [gov]). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#turbine-cooling-and-blade-metallurgy)

**Firm transport** — A pipeline contract that guarantees gas delivery capacity. Rule from a real contract: about 0.2 MMcf/d per MW (150 MMcf/d for about 750 MW) (SemiAnalysis, 09/2026 [analyst]). → [concepts/data-center-power](concepts/data-center-power.md#gas-supply)

**Flashback** — Flame running back into a DLE premixer, caused by liquids in the gas or by hydrogen. Hydrogen flame speed 770 cm/s vs 54 cm/s for methane (UKERC, 09/2016 [independent]); say "roughly ten times faster" (sources give 6–14×). → [concepts/fuels](concepts/fuels.md#why-hydrogen-is-different)

**Frame (heavy-duty)** — Large industrial gas turbine with horizontally split casings, opened and maintained in place; exhaust about 630 °C vs about 450 °C for aeros (UKERC, 09/2016 [independent]). Big frames are separate 50 and 60 Hz models; 50 Hz frames are about 1.4–1.5× their 60 Hz siblings. → [concepts/technology-selection](concepts/technology-selection.md#heavy-duty-frames-built-like-steam-turbines)

**Free power turbine** — Separate turbine, linked to the gas generator only by gas flow, that drives the load at its own speed (LM2500, SGT-750, Solar Titan 250, FT8). One core can serve both frequencies; better part load; can overspeed ("rush") on load loss (UKERC 09/2016; Raddum 2020 [independent]). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#shaft-layouts)

**Frequency (Hz)** — Cycles per second of alternating current: 60 Hz in North America, 50 Hz in Europe and much of the world. A gate for US, Canadian and Mexican buyers. → [concepts/electrical-basics](concepts/electrical-basics.md#alternating-current-and-three-phases)

**FT8, FT4000, MOBILEPAC, SWIFTPAC** (Mitsubishi Power Aero, ex-Pratt & Whitney) — FT8 (JT8D-derived): MOBILEPAC 30,941 kW at 60 Hz / 28,528 kW at 50 Hz, ISO base, dual frequency with free PT and no gearbox. FT4000 SWIFTPAC 70: 71,928 kW at 60 Hz; SWIFTPAC 140 (two engines, one generator) 144,243 kW (Mitsubishi Power pages, 11/2026 [OEM]). Trap: FT8 hot section on a fixed 25,000 h, which users say understates wear on peakers. → [models/mitsubishi-aero-and-h25](models/mitsubishi-aero-and-h25.md#at-a-glance)

**Fuel cell** — Electrochemical generator competing for the same data-center buyer (e.g. Bloom; Oracle's New Mexico switch reported by SemiAnalysis [analyst]). No ratings, prices or lead times in the inputs beyond analyst figures. → [concepts/technology-selection](concepts/technology-selection.md#fuel-cells-and-microturbines-context)

**Fuel gas compressor** — Raises pipeline gas to the pressure a turbine needs: LM6000 675 ± 20 psig at the baseplate (GE spec MID-TD-0000-1, 2008 contract [OEM-old]); SGT-600 24.5 bar(a) (Omterra page, 2026 [OEM]). Trap: someone must own it in the scope; no input gives its cost. → [concepts/fuels](concepts/fuels.md#pressure-and-the-fuel-gas-compressor)

**Fuel severity factor** — GE frame multiplier on hours by fuel: natural gas 1.0, distillate 1.5, crude 2–3, residual 3–4 (GE GER-3620P, 2021 [OEM]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#factored-hours-ge-frames)

## G

**G3** (ISO 8528-5 transient performance class) — Strictest common genset class: a gas genset may swing −15%/+10% in frequency on a load step, recovering within ≤3 s (Kohler Power Systems Topics 143, undated [OEM]). Trap: the limits come from a vendor summary, not the standard text. → [concepts/data-center-power](concepts/data-center-power.md#island-duty-load-steps-starts-and-faults)

**Gas generator** — Compressor, combustor and the turbine that drives the compressor; makes the hot gas. On aeros it can be swapped as a unit: SGT-A35 gas generator change within 24 h (Omterra OGT-A35 page, ©2026 [OEM]). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#gas-generator-power-extraction-and-why-it-spins-itself)

**GCB** (generator circuit breaker) — Breaker between generator and GSU, tested to IEEE C37.013 (now IEC/IEEE 62271-37-013:2021, 1–38 kV). Lets the plant trip or synchronize the generator while the GSU stays energised. Example: Siemens GMSG-GCB, 15 kV vacuum, for 10–80 MW machines, up to 63 kA (Siemens product page, 11/2026 [OEM]). Trap: an ordinary MV feeder breaker is not a GCB. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#the-generator-circuit-breaker-gcb)

**Gearbox** — Sits between turbine and generator where speeds differ; on geared units the gearbox and generator set the frequency. Costs about 2% of turbine power (NETL Handbook, c.2006 [gov]); above about 60 MW gearboxes become bulky and prohibitively costly (GE US Patent 5,694,026 [OEM-old]). → [concepts/frequency-conversion](concepts/frequency-conversion.md#option-a-change-the-gearbox-geared-units)

**"Gen 4 / Gen 6 / Gen 8"** (TM2500 generation labels) — Rental-fleet shorthand (APR Energy "GEN8", "up to 35 MW"), not a GE model name; no GE definition found (gap). Trap: ask for engine model (LM2500, LM2500+ or +G4), SAC or DLE, generator model and build year. → [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#tm2500-generations)

**Generator breaker** — See **GCB** (generator circuit breaker).

**GER-3620** (GE "Heavy-Duty Gas Turbine Operating and Maintenance Considerations", Rev P, 2021) — GE's frame maintenance guide: inspection intervals, maintenance factors, trip and peak-firing factors, rotor life [OEM]. → [data/maintenance-intervals](data/maintenance-intervals.md#ge-heavy-duty-baseline-intervals)

**GIS** (gas-insulated switchgear) — Compact HV switchgear in gas-filled metal enclosures [general-practice]; GE's TM2500 substation feeds 145 kV-class GIS (GE eBOP brochure, 2014 [OEM-old]). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#electrical-scope-package-ebop-turnkey)

**Gross output** — Output at the generator terminals before the plant's own loads. Gross-to-net gap about 1.8% power (UKERC, 09/2016 [independent]). Trap: Siemens simple-cycle data are gross; GE aero sheets are net. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#gross-net-and-where-it-is-measured)

**GSU** (generator step-up transformer) — Raises generator voltage (11–13.8 kV) to transmission voltage (115–230 kV and above). Lead time about 144 weeks; prices +45% since 2019 (Wood Mackenzie Q2 2025 via EEPower, 08/2025 [analyst]). Trap: usually outside the package; can take longer than the turbine. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#the-generator-step-up-transformer-gsu)

**GVPI** (global vacuum pressure impregnation) — Stator insulation process (Siemens MICALASTIC). Siemens claims >1,650 GVPI windings since 1988 with no insulation-caused stator failures [OEM claim]; an AGTServices advert claims numerous failures since 2017 [vendor-claim]. Both are interested parties. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#inside-a-turbogenerator)

## H

**H-25** (Mitsubishi Power, ex-Hitachi) — Single-shaft industrial turbine, 41.0 MW ISO simple cycle, 36.2%, gearbox for 50/60 Hz, 22-min start (Mitsubishi Power H-25 page [OEM]). Trap: older builds about 29.9 MW and a 42 MW uprate exist; check the plate. → [models/mitsubishi-aero-and-h25](models/mitsubishi-aero-and-h25.md#at-a-glance)

**HAP, TAC** (hazardous air pollutant; toxic air contaminant) — Toxics such as formaldehyde and ammonia. Mariposa HAPs 4.27 t/yr vs major-source thresholds of 10 and 25 t/yr (Mariposa FDOC, 11/2010 [permit]). → [concepts/emissions](concepts/emissions.md#toxics-ghg-and-plant-level-emissions)

**Heat rate** — Fuel energy per kWh of electricity, in Btu/kWh or kJ/kWh; lower is better. Worth money: the 2008 Peru LM6000 contract charged $13,550 per Btu/kWh over guarantee (GE contract, SEC Exhibit 10.11, 09/2008 [OEM-old]). → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#heat-rate-and-efficiency)

**HGP** (hot gas path inspection) — Frame inspection that adds turbine nozzles, buckets and shrouds to the CI. 7F.03 at 24,000 factored hours / 900 starts; 6B.03/7E.03 24,000 h / 1,200 starts, or 32,000 h only with PIP hardware (GE GER-3620P, 2021 [OEM]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-frame-inspection-ladder)

**HHV, LHV** (higher / lower heating value) — LHV assumes water vapour leaves as steam. Turbine makers quote LHV; permits and gas suppliers often HHV. LHV ≈ 90% of HHV for natural gas (BC MoE / SNC-Lavalin report, 03/2013 [gov]). Trap: Mariposa's permit gives fuel input in HHV but heat rate in LHV. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#lhv-and-hhv)

**Hipot test** (high-potential test) — High-voltage insulation test on a generator; "powerful but controversial", because a failed test can force a long repair (C. Maughan in CCJ No. 53, 2Q/2017 [trade-press]). → [concepts/condition-and-storage](concepts/condition-and-storage.md#generator-and-electrics)

**Hot corrosion** — Attack on hot-section metal by sodium, potassium and vanadium compounds from fuel or air. Aeros need V < 0.2 ppm and alkali < 0.2 ppm (GE whitepaper GEA34108, 2024 [OEM]); ash deposits can derate a unit by up to 15% (NETL Handbook, c.2006 [gov]). → [concepts/fuels](concepts/fuels.md#liquid-fuels-beyond-diesel)

**Hot section** — Hottest parts of an aero engine (combustor and HP turbine) and the overhaul that renews them. LM engines: about 25,000 h hot section, 48,000 h overhaul, halved on diesel (GE Vernova via CCJ 2025 [trade-press]); VBR 25,000–30,000 h for the LM6000 [vendor-claim]. LM6000 hot section €1.3–2.2M (VBR table, 01/2025, no price year [vendor-claim]). Trap: these are typical, not guaranteed. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-aeroderivative-way-swap-dont-open)

**HPC, HPT, LPC, LPT, PT** (high/low-pressure compressor and turbine; power turbine) — Module names on aero engines. LM6000 PC life-limited disks: HPT stage-2 6,200 cycles, HPT stage-1 10,100, LPC stages 0–4 20,000 (GEK 105059, ~2007 [OEM-old]). → [data/maintenance-intervals](data/maintenance-intervals.md#lm6000-pc-life-limited-parts)

**HRSG** (heat recovery steam generator) — Boiler heated by turbine exhaust; makes steam for a steam turbine or process. Pressure parts last typically 25–30 years; cycling uses that faster (GE Vernova catalog, 10/2025 [OEM]). See **OTSG**. → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#inside-the-hrsg)

**Hydrogen cooling (generators)** — Large generators cooled by hydrogen at 5–6 bar, which cools about 14× better than air but needs shaft seals (Siemens SGen-3000W brochure, 2008 [OEM-old]). GE 60 Hz ladder: air-cooled 45–260 MVA, hydrogen 282–710 MVA, water-cooled 408–875 MVA (GE Vernova catalog, 10/2025 [OEM]). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#cooling-sets-the-rating)

**Hydrogen-ready** — Marketing claim that a unit can burn a hydrogen blend. 5 vol% H₂ ≈ 1.6% of fuel energy and cuts CO₂ only about 1% (UKERC 2016; KTH thesis 2023 [independent]). Trap: LM2500XPRESS web "up to 75%" vs DLE fact sheet 35%; SGT-800 claims 75% but its real project runs 30%. Ask which combustor, by volume or energy, and whether demonstrated. → [concepts/fuels](concepts/fuels.md#hydrogen-capability-snapshots-by-date)

## I

**IEEE C37.013** — Test standard for generator circuit breakers; see **GCB**. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#the-generator-circuit-breaker-gcb)

**IGV, VSV, VBV** (inlet guide vanes, variable stator vanes, variable bleed valves) — Variable compressor geometry that controls airflow and protects against stall. On peaking LMS100s about half of 917 LPC forced-outage hours came from VBV trips (ORAP via CCJ No. 53, 2017 [trade-press]); LM6000 VSV bushing wear is a known issue. → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#compressor)

**Incoterms** (ICC International Commercial Terms) — Standard delivery terms (e.g. ex works, FOB, DAP) that say where risk passes from seller to buyer and who insures and pays each leg [general-practice]. Trap: no input documents turbine-specific practice; a price without its delivery term cannot be compared. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#logistics-and-who-carries-the-risk)

**Inertia constant (H)** — Stored rotating energy per unit rating, in seconds (kW·s/kVA); slows frequency change after a load step. A real 70 MW-class generator: H = 0.83 (Brush data sheet, 06/2011 [OEM-old]). → [concepts/electrical-basics](concepts/electrical-basics.md#frequency-control-inertia-and-island-grids)

**Inlet cooling** — Cooling air before the compressor (evaporative, fogging, chillers, wet compression) to recover hot-day output, not free efficiency. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#inlet-cooling-and-power-augmentation)

**Inlet guide vanes (IGV)** — See **IGV, VSV, VBV**.

**Inlet pressure drop** — Loss across the filter house. Each extra inch H₂O costs about 0.3% output and adds about 0.1% heat rate (EPRI study in CCJ No. 53, 2Q/2017 [trade-press]). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#inlet-filtration-fouling-erosion-and-washing)

**Insulation resistance (megger), polarization index (PI)** — Basic generator winding tests; PI (a reading over time) shows whether windings are clean and dry. Do them "at every convenient opportunity" and ask for the history (Maughan in CCJ No. 53 [trade-press]). No input gives acceptance values (gap). → [concepts/condition-and-storage](concepts/condition-and-storage.md#generator-and-electrics)

**Intercooled** — Cycle that cools air partway through compression so the compressor needs less work. GE LMS100: 43.9% simple cycle at 60 Hz, pressure ratio 44.6, but exhaust only 414–419 °C, so its 1x1 CC reaches only 51.4/52.0% (GE Vernova catalog, 10/2025 [OEM]). → [models/ge-lms100](models/ge-lms100.md#design-and-package)

**Island mode** — Running a site on its own plant with no grid. The site's units must set frequency, supply all reactive power and fault current, cover spares and black start. → [concepts/data-center-power](concepts/data-center-power.md#behind-the-meter-and-island-mode)

**ISO 8528** — Genset standard. Part 1 rating classes: standby (outages only, typically ≤200 h/yr, some up to 500), prime (unlimited hours, variable load), continuous (unlimited hours, constant load); part 5 transient classes such as G3 (Kohler PST 143, citing ISO 8528-5:2022 [OEM]). Trap: a standby rating is the wrong number for bridge or prime power. → [concepts/data-center-power](concepts/data-center-power.md#genset-rating-classes-iso-8528-1-and-uptime-tiers)

**ISO conditions (ISO rating)** — Standard day for turbine ratings: 15 °C (59 °F), 1.013 bar (sea level), 60% RH, LHV (UKERC, 09/2016 [independent]). Trap: real sites rarely match; LM6000PC Sprint makes about 50 MW at Mariposa vs 42 MW permitted at La Luz (5,175 ft). → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#iso-conditions-and-rating-bases)

**Isolated-phase bus (IPB)** — Bus duct with each phase in its own enclosure, linking large generators to the GCB and GSU. No sizing figures in the inputs (gap). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#key-facts)

## J

**Jenbacher J620, J920** (INNIO) — High/medium-speed gas engines. J620 up to 3.509 MW at 50 Hz, 45.8%; J920 FleXtra 10.606 MW at 50 Hz / 9.542 MW at 60 Hz, up to 48.7% electrical (Jenbacher pages ©2026 [OEM]). Trap: J920 start 5 min (2020) vs 2 min (2026 page). → [models/reciprocating-engines](models/reciprocating-engines.md#at-a-glance)

## K

**KKKK** — See **NSPS Subpart KKKK**.

**Kt** (trip factor, aero LLPs) — Number of normal cycles one trip consumes on a life-limited part: LM6000 PC HPT stage-2 disk Kt 2.67 (GEK 105059, ~2007 [OEM-old]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#aeroderivative-cycles-and-trips)

**kV, kW, MW, GW** — 1 kV = 1,000 volts; 1 kW = 1,000 W; 1 MW = 1,000 kW; 1 GW = 1,000 MW. Package generators usually make 11–13.8 kV; large frames about 21–26 kV (GE Vernova catalog, 10/2025 [OEM]). → [concepts/electrical-basics](concepts/electrical-basics.md#voltage-classes)

## L

**LCOE** (levelised cost of electricity) — Lifetime cost per MWh. Wärtsilä claims medium-speed engines are 15–30% below turbines [vendor-claim]; GE counters with emissions and unit-count arguments. No neutral study (gap). → [concepts/data-center-power](concepts/data-center-power.md#turbines-or-engines)

**Lead time** — Time from order to delivery. Late 2026, US, indicative: aeros about 40 months (Enverus via PGJ, 09/2026 [analyst]); LM6000 3–5 years (IEEE Spectrum, 10/2025 [trade-press]); heavy-duty / large CC about 6 years (Wood Mackenzie, 11/2026 [analyst]); recips about 1–2 years; GSU about 144 weeks; MV switchgear about 44 weeks (Wood Mackenzie Q2 2025 [analyst]). → [data/lead-times](data/lead-times.md#1-new-generating-equipment-by-class-us-indicative)

**Lean premix** — Fuel and air mixed before the flame, burning lean and cool: the principle of DLE/DLN/SoLoNOx. → [concepts/emissions](concepts/emissions.md#tool-2-dry-low-emissions-dle--dln--solonox)

**Lease engine** — Spare aero engine installed while the owner's is at a depot. Orange Grove may run an identical borrowed engine for up to 120 days (Orange Grove petition, CEC, 08/2021 [permit]). Trap: check which engine serial is actually in the package being sold. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#lease-pool-and-partial-life-engines)

**Letter of credit (LC)** — Bank's promise to pay when documented conditions are met. Verify it bank to bank. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#paying-safely)

**Lien search (UCC search)** — Search of public filings for claims against a seller's assets; in the US run it in the seller's state of incorporation. Finds most liens but cannot guarantee clean title. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#title-and-the-ownership-chain)

**Liquidated damages (LDs)** — Pre-agreed payments for missing a guarantee. 2008 GE Peru LM6000 contract: $785 per kW short and $13,550 per Btu/kWh over guaranteed heat rate; minimum guarantees 95% output, 105% heat rate (SEC Exhibit 10.11, 09/2008 [OEM-old]). → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#performance-guarantees)

**LLP** (life-limited part) — Rotating part (disk, shaft) with a hard cycle limit; scrapped at its limit however good it looks. Ask for the LLP sheet with part number, serial, CSN, limit and remaining cycles. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#life-limited-parts-and-rotor-life)

**LM2500, LM2500+, LM2500+G4, LM2500XPRESS, PGT25** (GE; Baker Hughes packages the PGT25) — The smaller GE aero family with a free power turbine; PGT25+ is a mechanical-drive build. Base LM2500 23.8/24.8 MW gross at 50/60 Hz (GE 2017 catalog [OEM-old]); LM2500XPRESS+G5 DLE 36.3/36.8 MW net ISO, 10 modules, 95% factory-built, 5-min start (GE Vernova catalog, 10/2025 [OEM]). Trap: XPRESS "13-day install" vs about 10 months for a real 180 MW project. → [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#at-a-glance)

**LM5000** — Older GE aero; no longer supported as an integral unit by the OEM or ASPs (CCJ No. 81, 2025 [trade-press]). An orphan: worth far less. → [concepts/value-and-pricing](concepts/value-and-pricing.md#value-drivers-in-order-of-weight)

**LM6000 letters (PA, PB, PC, PD, PF, PF+, PG, PH)** — Variant codes: PA/PC/PG = SAC (water-injected); PB/PD/PF/PH = DLE (GE LM6000 deck, 2010 [OEM-old]); PF+ is the current DLE product. PC SAC 46.5/46.8 MW; PF DLE 45.4/45.3 MW; PF+ DLE Sprint 57.0/56.9 MW (net ISO, 50/60 Hz, GE Vernova catalog, 10/2025 [OEM]). Trap: classic PC/PD drive a 60 Hz generator directly at 3,600 rpm, so 50 Hz needs a gearbox; PG/PH (LP 3,930 rpm) need one at either frequency. → [models/ge-lm6000](models/ge-lm6000.md#decoding-the-letters)

**LMS100** (GE intercooled aero) — 112.9/115.8 MW net ISO at 50/60 Hz, 43.0/43.9%, 8-min start, ramp 50 MW/min (GE Vernova factsheet, 09/2025 [OEM]). Trap: "500 MW/min" in GE documents is a typo; the 81-unit fleet (start of 2024) is supported only by GE. → [models/ge-lms100](models/ge-lms100.md#at-a-glance)

**LTSA** (long-term service agreement) — Maker's service contract, often with a starts allowance and overage charges; may transfer to a new owner. Trap: terms written for an old duty cycle can be costly for a new owner (CCJ "Due diligence gotchas", ~2016–2019 [trade-press]). → [concepts/records-and-inspections](concepts/records-and-inspections.md#support-and-contracts-that-travel)

## M

**Maintenance factor (MF)** — GE's ratio of factored to actual hours or starts; MF 2 halves the interval. Baseline MF 1 = natural gas, base load, no water or steam injection (GE GER-3620P, 2021 [OEM]). GE's example unit with 20 base-load trips a year reaches a starts-based MF of 1.8. → [data/maintenance-intervals](data/maintenance-intervals.md#maintenance-factors-ge-frames)

**Major inspection (major overhaul)** — Full opening of a machine, flange to flange, including compressor, bearings and rotor. GE 7F.03 at 48,000 factored hours or 2,400 starts (GER-3620P, 2021 [OEM]); LM6000 major €3.5–4.5M (VBR table, 01/2025, no price year [vendor-claim]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-frame-inspection-ladder)

**Mandate** — Signed authority from the owner letting a broker sell the equipment. No mandate, no deal: ask for it before anything else. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#broker-chains)

**Mark V / Mark VI** (GE turbine control systems) — The controller keeps its own count of fired hours, starts and trips; pull counters and alarm/trip logs to check the seller. If the controller says more hours, it usually wins. Trap: Mark V command traffic above 10 commands per second shut down lube-oil pumps on an F-class unit (GE PSIB 20170519A via CCJ 2017 [trade-press]). → [concepts/condition-and-storage](concepts/condition-and-storage.md#look-inside-and-read-the-controller)

**Mechanical drive** — Turbine built to drive a compressor or pump, not a generator. Its shaft rating is higher than the genset's electrical rating: SGT-700 36.2 MW mechanical drive vs 35.2 MW genset (Omterra OGT-700 page, ©2026 [OEM]). Trap: a mechanical-drive unit needs a generator, gearbox and controls to make power. → [concepts/frequency-conversion](concepts/frequency-conversion.md#mechanical-drive-units)

**MetalSCAN** (oil-debris monitor) — Counts metal particles in lube oil. It "will not avoid bearing damage, but will avoid secondary damage" (WTUI forum in CCJ No. 81, 2025 [trade-press]). → [concepts/condition-and-storage](concepts/condition-and-storage.md#oil-vibration-and-a-run-test)

**Methane slip** — Unburned methane passing through a gas engine into the exhaust. GE claims engines slip more than turbines [vendor-claim]; no current public measurements in the inputs (gap). → [models/reciprocating-engines](models/reciprocating-engines.md#emissions-and-fuel)

**Microturbine** — Very small gas turbine (kW class). Inputs carry only reference-guide data (PowerWorks 250, [unverified]). → [concepts/technology-selection](concepts/technology-selection.md#fuel-cells-and-microturbines-context)

**Minimum load (turndown)** — Lowest load a unit can hold stably or within emissions limits. LM6000 GT turndown 25% (SAC) vs 50% (DLE) (GE 2017 catalog [OEM-old]); Solar SoLoNOx 60–100% on gas (PI Ltd, 02/2015 [independent]). Trap: mechanical minimum and emissions-compliant minimum are different numbers. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#starts-ramps-and-minimum-load)

**MMBtu, MMcf/d, scf** — Million Btu; million cubic feet per day; standard cubic foot. Permits state fuel input in MMBtu/h (HHV): Mariposa 481 MMBtu/h max per turbine (Mariposa FDOC, 11/2010 [permit]). → [data/rules-of-thumb](data/rules-of-thumb.md#6-fuel-and-gas-supply)

**Module exchange** — Swapping only part of an aero engine on site so the owner keeps the engine serial: up to 5 days (GE Vernova aero repair page, 11/2026 [OEM]). → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-aeroderivative-way-swap-dont-open)

**MT 760, MT 799** (SWIFT bank message types) — Bank messages fraudsters fake or demand early in power-equipment deals. The FBI warns of fake SWIFT MT 799/MT 760 messages and fictitious SBLCs (FBI IC3 PSA, 03/2019 [gov]). Trap: a demand for POF/MT760 before inventory details is a scam pattern. → [checklists/red-flags-and-scams](checklists/red-flags-and-scams.md#a-money-and-bank-paper-flags-stop)

**mtu 20V4000 L64** (Rolls-Royce Power Systems) — High-speed gas genset, 2.8 MW at 60 Hz, full output in 45 s (OEM claim reported in POWER, 03/2026 [vendor-claim]). → [models/reciprocating-engines](models/reciprocating-engines.md#at-a-glance)

**MVA, Mvar** — See **Apparent power** and **Reactive power**.

**MWh** (megawatt-hour) — Energy: one megawatt for one hour. A 200 MW plant running 600 h makes 120,000 MWh. → [concepts/plant-basics](concepts/plant-basics.md#power-energy-and-capacity)

## N

**N+1, N+2** — Redundancy: N units carry the load, plus one or two spares so one can be in maintenance while another fails; in island mode spares must be on site (WSP, ~2025 [independent]). No public N+2 rule exists (gap). → [concepts/data-center-power](concepts/data-center-power.md#redundancy-and-unit-size)

**Nameplate** — Data plate on an engine, generator, gearbox or package with model, serial and ratings. Photograph every one and match serials to documents. Trap: lease and nameplate ratings (e.g. Fermi TM2500s at 22.5 MW) often state no basis. → [checklists/site-inspection](checklists/site-inspection.md#identity)

**Net output** — Output after the plant's own auxiliary loads. Some sellers quote net at the GSU high side: ProEnergy PE6000 48,972 kW net, after auxiliaries and GSU losses, at the HV bushings (PROENERGY brochure, 01/2026 [OEM]). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#where-the-megawatts-are-measured)

**New, unused, zero-hour, refurbished** — Labels with no legal or industry definition for used turbines; no mandatory disclosure standard exists (USP&E guide via search [broker]; CCJ ~2016–2019 [trade-press]). Zero-hour usually means zero since overhaul. Trap: translate every label into counters since new, since overhaul, and who did the work. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#status-labels-new-unused-zero-hour-refurbished)

**NOx** (nitric oxide plus nitrogen dioxide) — Main pollutant permits limit; rises exponentially with flame temperature. Not nitrous oxide (N₂O). → [concepts/emissions](concepts/emissions.md#why-a-hot-flame-makes-nox)

**NSPS Subpart KKKK** (US New Source Performance Standards for stationary combustion turbines) — Federal floor for new turbines: 25 ppm NOx for 50–850 MMBtu/h units, 15 ppm above 850 MMBtu/h (BC MoE report, 03/2013 [gov]). Trap: real permits are far lower (2–2.5 ppm). NSPS TTTT limits CO₂. → [data/emission-limits](data/emission-limits.md#a1-united-states-federal)

**NTP** (notice to proceed) — Contract milestone that starts a supplier's clock. GE quotes TM2500 "<3 months NTP to commissioning" (GE Vernova TM2500 materials, 2025 [OEM]). Trap: TM2500 time-to-power claims measure different intervals. → [concepts/packages-and-scope](concepts/packages-and-scope.md#mobile-and-modular-packages)

## O

**ODP, OAC** (open drip-proof; open air-cooled) — Generator enclosures that draw in site air: cheapest, sensitive to dust and humidity. Titan 130 offers ODP, TEAAC and TEWAC (Solar Titan 130 sheet, ©2009 [OEM-old]). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#cooling-sets-the-rating)

**OEM** (original equipment manufacturer) — The maker (GE Vernova, Siemens Energy/Omterra, Mitsubishi Power, Solar, Wärtsilä, INNIO). OEM-approved parts and practices condition warranties (GE GER-3620P, 2021 [OEM]). → [concepts/records-and-inspections](concepts/records-and-inspections.md#bulletins-the-makers-to-do-list)

**Omterra, OGT** — Siemens Energy (with Siemens Gamesa) renamed Omterra from 2026; the SGT product line becomes OGT, so an OGT-700 is an SGT-700 (Omterra product pages, 2026 [OEM]). Trap: a broker sheet saying "OGT-xxx" is the same machine; check datasheet year and gross vs net. → [models/siemens-industrial](models/siemens-industrial.md#the-omterra-rename-2026)

**ORAP** (Operational Reliability Analysis Program) — Fleet reliability database used in GE and trade-press statistics. ORAP 12 months to 01/2010: LM6000 257 units averaging 2,945 h and 106 starts (GE LM6000 deck, 2010 [OEM-old]). → [concepts/plant-basics](concepts/plant-basics.md#figures)

**Orphan model** — Unit no longer supported by its maker or service network (e.g. LM5000 as an integral unit). Worth far less: hard to service, finance and resell (CCJ No. 81, 2025 [trade-press]). → [concepts/value-and-pricing](concepts/value-and-pricing.md#value-drivers-in-order-of-weight)

**OTSG** (once-through steam generator) — HRSG without drums that can run dry; an OTSG trip does not take down the GT. Pasadena GT-5: LM6000PG SPRINT + OTSG, 71 MW (CCJ No. 53, 2Q/2017 [trade-press]). → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#inside-the-hrsg)

**Out-of-phase synchronizing** — Closing the breaker with generator and grid out of step. At 180° the breaker sees 2 per-unit voltage; IEEE's worked example gives 6 pu current, above the 5 pu terminal-fault bracing; one GSU was destroyed after a second event (IEEE PSRC WG J20, 04/2024 [independent]). → [concepts/electrical-basics](concepts/electrical-basics.md#synchronizing-to-the-grid)

## P

**Package** — The turbine plus what is built around it on one base: generator, enclosure, inlet and exhaust, fuel and lube systems, controls. A bare LM6000 marine engine is 7,411 kg; a Baker Hughes LM6000PF single-lift package is 20 × 5 m and 280 t (GE Aerospace 2025; Baker Hughes 2021 [OEM]). Trap: "complete package" can mean a ready plant or an engine on a stand. → [concepts/packages-and-scope](concepts/packages-and-scope.md#the-core-base-and-engine)

**Partial-life engine** — Exchange engine without full life to its next shop visit; it changes a deal's value. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#lease-pool-and-partial-life-engines)

**PE6000** (ProEnergy) — LM6000-class package built on overhauled CF6-80C2 cores with new LP parts: 48,972 kW net at the HV bushings (PROENERGY, 01/2026 [OEM]); 75 packages since 2020 (IEEE Spectrum, 10/2025 [trade-press]). Trap: not a GE product; heat rate, start time, combustor and NOx not published (gap). → [models/proenergy-pe6000](models/proenergy-pe6000.md#at-a-glance)

**Peaker** — Plant that runs a few hundred hours a year on peak demand; values fast starts and a low price. Real use about 600 h/yr and 200 starts (CEC, cited 2010 [permit]). → [concepts/plant-basics](concepts/plant-basics.md#plant-types)

**Peak firing** — Running hotter than normal for more power. GE B/E frames: Ap = e^(0.018 × ΔT °F), so 100 °F hotter makes each hour count about 6 (GE GER-3620P, 2021 [OEM]). Trap: the formula is for B/E-class frames only. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#factored-hours-ge-frames)

**Performance guarantee** — Promise of output and heat rate at stated conditions, with a remedy such as liquidated damages. Trap: holds only at those conditions; used units are usually sold without one. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#performance-guarantees)

**Performance test** — See **ASME PTC 22**.

**PIP** (performance improvement package, GE frames) — Upgraded hot-gas-path hardware that extends 6B.03/7E.03 HGP from 24,000 to 32,000 h and major from 48,000 to 64,000 h (GER-3620P, 2021 [OEM]). Trap: use the longer interval only with proof of the upgrade. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#the-frame-inspection-ladder)

**POC, VOC, PM10** (precursor organic compounds, volatile organic compounds, particulate matter ≤10 µm) — Other permitted pollutants. Mariposa: POC 0.61 lb/hr per turbine, about 1 ppm (Mariposa FDOC, 11/2010 [permit]). → [concepts/emissions](concepts/emissions.md#what-comes-out-of-the-stack)

**POI** (point of interconnection) — Where the plant meets the grid. FERC's default reactive range, 0.95 leading to 0.95 lagging, applies at the POI (FERC Order 827, 06/2016 [gov]). → [concepts/electrical-basics](concepts/electrical-basics.md#grid-rules-on-reactive-power)

**Poles** — Magnetic poles on a generator rotor. rpm = 120 × f ÷ poles: 2-pole 3,000/3,600 rpm, 4-pole 1,500/1,800 rpm (SEL/Thompson, IEEE CPRE 2012 [independent]). → [concepts/electrical-basics](concepts/electrical-basics.md#poles-set-the-speed)

**Power factor (PF)** — Real power ÷ apparent power. Typical rated PF 0.85 at 60 Hz, 0.80 at 50 Hz (GE Vernova catalog, 10/2025 [OEM]). Grid rules: FERC 0.95 leading–0.95 lagging at the POI; CAISO 0.95 leading–0.90 lagging at the terminals (CAISO, 10/2019 [gov]). Trap: a 0.90 PF machine (e.g. TM2500 DLE) has less reactive range than a 0.85 machine. → [concepts/electrical-basics](concepts/electrical-basics.md#grid-rules-on-reactive-power)

**ppm, ppmvd @15% O₂** — Emissions concentration as parts per million by volume, dry, corrected to 15% oxygen, so dilution with extra air cannot make a turbine look cleaner. 2 ppm = 2 molecules in every 1,000,000. → [concepts/emissions](concepts/emissions.md#how-limits-are-written-and-converted)

**Preservation log** — Record of how a stored unit was kept: method, location, humidity readings, checks. Industry practice keeps RH at or below about 40%; corrosion accelerates above about 60% (Power Engineering, 06/2018 [trade-press]; CCJ ~2008 [trade-press]). Trap: a "new" unit without one is an unknown. → [concepts/condition-and-storage](concepts/condition-and-storage.md#good-storage-and-its-log)

**Pressure ratio (PR)** — How many times the compressor squeezes the air. Frames 12–24; aeros up to about 42 (UKERC, 09/2016 [independent]); LMS100 44.6 (GE Vernova, 10/2025 [OEM]). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#compressor)

**Price basis ($/kW, $M/MW)** — Price per unit of capacity; meaningless without date and scope. Public signals 11/2026: new turbines $2–2.5M/MW (Aurora [analyst]); used $1.5–1.7M/MW and refurbished about $1.3M/MW (Origin Partners [broker]); two used 14.5 MW Solar units about $0.43M/MW (ReflowX [broker]), all via Reuters; none states scope. PREPA paid about $880/kW for installed TM2500s with BOP (PREB, 03/2024 [permit]). → [data/prices](data/prices.md#4-used-and-refurbished-units)

**Prime mover** — Machine that spins the generator shaft: gas turbine, gas engine or steam turbine. → [concepts/plant-basics](concepts/plant-basics.md#prime-movers)

**Prime power** — On-site generation that is the main or only supply for the site's life; also an ISO 8528-1 rating for unlimited hours on a varying load. → [concepts/data-center-power](concepts/data-center-power.md#the-three-jobs)

**Proof of funds (POF)** — Evidence a buyer can pay. A demand for it (or for MT 760 / "blocking of funds") before any details is a red flag (FBI IC3 PSA, 03/2019 [gov]). → [checklists/red-flags-and-scams](checklists/red-flags-and-scams.md#a-money-and-bank-paper-flags-stop)

**PSD** (Prevention of Significant Deterioration) — US major-source air permitting review. A simple-cycle plant with potential to emit (PTE) above 250 t/yr enters PSD (100 t/yr for combined cycle as "steam electric") (SemiAnalysis, 09/2026 [analyst]). Trap: synthetic-minor caps avoid it but limit running. → [concepts/emissions](concepts/emissions.md#permits-what-decides-them)

**PTE** (potential to emit) — Maximum annual emissions a source could emit under its permit limits; decides PSD and Title V applicability. → [concepts/emissions](concepts/emissions.md#permits-what-decides-them)

## R

**Ramp rate** — How fast output changes, in MW/min. LM6000 about 30–50 MW/min (30 PF+ simple-cycle plant; 50 1x1 CC; GE [OEM]); LMS100 50 MW/min; 7HA.03 75 MW/min; Siemens HL 85 MW/min. Trap: LMS100 "500 MW/min" is a GE typo. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#starts-ramps-and-minimum-load)

**RB211, SGT-A35** (Rolls-Royce industrial aero, now Siemens/Omterra) — Two-spool RB211 gas generator (GT61, GT62) with a power turbine; SGT-A35 31.8–34.5 MW gross ISO on current tables; the 2019 GT30 38 MW unit 37.4/36.6 MW at 60/50 Hz (Omterra page ©2026; Siemens portfolio 2019 [OEM/OEM-old]). Trap: a 2026 column labelled "GT61 34 MW" at 38.1 MW looks mislabelled. → [models/siemens-aero](models/siemens-aero.md#sgt-a35--industrial-rb211--ogt-a35)

**Reactive power (Mvar)** — Power that does no work but holds voltage up. Islanded sites must supply all their own. → [concepts/electrical-basics](concepts/electrical-basics.md#real-power-reactive-power-and-mva)

**Reciprocating gas engine (recip)** — Piston engine burning gas, e.g. Wärtsilä 34SG, Jenbacher J920. Plants are built from many identical gensets, about 3.5–19 MW each; large engines reach about 45–50% at the terminals and hold it at part load by switching units off (course research note H1 §5 [course-synthesis]). Rated at a 90 ppm NOx basis; SCR generally needed in the US. → [concepts/technology-selection](concepts/technology-selection.md#reciprocating-gas-engines-pulsed-combustion)

**Rental (bridge rental)** — Leased mobile or modular generation; terms "tend to run for between two and five years" (New APR Energy CEO, 03/2025 [vendor-claim]). No public $/kW-month rate exists (gap). → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#slots-rentals-and-leases)

**Rewind** — Replacing generator stator windings. A 7EA generator needed one at about 2,000 starts, under 15,000 h (user forum in CCJ No. 81, 2025 [trade-press]). Starts age generators. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#generator-condition-failure-modes-and-inspection)

**RoGIS, rotor-out inspection** — Robotic generator inspection vs pulling the rotor. Intervals vary by philosophy: GE GEK 103566 went from a 60-month major (1994) to repair-driven only (2017); BRUSH Level 3 (rotor out) at 100,000 h (CCJ No. 53 and No. 81 [trade-press]). EPRI (2000) found limited-access inspections "comparable and very often superior"; Ilie (2017) disagrees. → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#generator-condition-failure-modes-and-inspection)

**Rotor life** — Frame rotor end of life in factored hours and starts; GE's baseline rotor inspection for B, E and F class is at 5,000 fired starts, and GE asks owners to call 1–2 years before rotor end of life (GER-3620P, 2021 [OEM]). Trap: the 144,000 vs 200,000 h assignment is garbled in the extracted table. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#life-limited-parts-and-rotor-life)

## S

**SAC** (single annular combustor) — GE's conventional diffusion combustor, normally paired with water injection: about 25 ppm NOx on gas and 42 ppm on liquid (GE LM6000 deck, 2010 [OEM-old]). Tolerant of poor fuel and wide turndown. → [concepts/emissions](concepts/emissions.md#tool-1-water-or-steam-injection-sac--wle)

**SBLC** (standby letter of credit) — Bank guarantee instrument. The FBI says SBLCs "are not traded or bought and sold"; offers to sell them are a scam pattern (FBI IC3 PSA, 03/2019 [gov]). → [checklists/red-flags-and-scams](checklists/red-flags-and-scams.md#a-money-and-bank-paper-flags-stop)

**SCR** (selective catalytic reduction) — Ammonia plus catalyst turns NOx into nitrogen and water, removing about 90% (65–90% EPA 2000; >90% BC 2013; ~90% La Luz 2022). Recent permits at 2–2.5 ppm need it. Trap: simple-cycle exhaust (above 863 °F) exceeds a standard catalyst's 600–700 °F best range, so high-temperature catalyst or dilution air is used (Mariposa FDOC, 11/2010 [permit]). → [concepts/emissions](concepts/emissions.md#tool-3-clean-the-exhaust-scr-and-oxidation-catalyst)

**SFC** (static frequency converter) — Power electronics converting 50 ↔ 60 Hz. About 96% efficiency at full load for small units, 250 kVA–10 MVA (ABB SureWave brochure [OEM], marketing). → [concepts/frequency-conversion](concepts/frequency-conversion.md#option-d-static-frequency-converter-sfc)

**SGT-400, -600, -700, -750, -800** (Siemens/Omterra industrial) — 13–62 MW, all geared for 50 or 60 Hz; SGT-400/600/700/750 twin-shaft, SGT-800 single-shaft. SGT-800 45–62 MW gross ISO (Siemens Energy poster, 2023 [OEM]); SGT-700 35.2 MW; SGT-600 24.5 MW (Omterra pages ©2026 [OEM]). Trap: SGT-800 ratings changed with every edition; older units carry older ratings. → [models/siemens-industrial](models/siemens-industrial.md#at-a-glance)

**SGT5, SGT6, SCC5, SCC6** (Siemens heavy-duty and combined-cycle names) — SGT5 = 50 Hz, SGT6 = 60 Hz; SCC = Siemens combined cycle. SGT6-9000HL 405 MW gross (2019) to about 440 MW (2026, secondary source); 85 MW/min. → [models/heavy-duty-non-ge](models/heavy-duty-non-ge.md#at-a-glance)

**Shaft power** — Mechanical output at the turbine shaft, higher than electrical output at the generator terminals: LM6000 PC 46,123 kW shaft (GE Aerospace datasheet, 2025 [OEM]). Trap: do not compare shaft and electrical MW. → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#gross-net-and-where-it-is-measured)

**Simple cycle (SC)** — A gas turbine alone, exhaust straight up the stack: fast (about 5 min for aeros), compact, cheaper, lower efficiency. → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#simple-cycle)

**Single shaft** — Compressor, turbine and generator drive on one shaft (large frames at 3,000 or 3,600 rpm; SGT-800; Solar Taurus/Titan 130). → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#shaft-layouts)

**Site rating** — Output at the buyer's ambient, altitude and humidity. GE's site guarantee at La Luz: 39,191 kW at 90 °F, 18% RH, 5,100 ft vs 43,850 kW ISO brochure (La Luz application, NMED, 02/2022 [permit]). → [concepts/site-fit](concepts/site-fit.md#reading-a-site-guarantee)

**Slip** — In induction machines, the gap between rotor speed and synchronous speed. Trap: there is no slip in a synchronous generator (SEL/Thompson, IEEE CPRE 2012 [independent]); a source saying otherwise is wrong. The "slip" in synchronizing limits (±0.067 Hz) is the frequency difference across the breaker. See also **Ammonia slip**, **Methane slip**. → [concepts/electrical-basics](concepts/electrical-basics.md#poles-set-the-speed)

**Slot reservation (SRA)** — A paid place in an OEM's production queue, not a firm order or a machine. LG&E/KU paid GE Vernova $25 million for a 2030 COD (via GridLab, 09/2025 [permit]); GE Vernova backlog plus reservations 122 GW in Q3 2026 (GE Vernova 8-K, 10/2026 [OEM]). Trap: rights may not be transferable; cancelled slots usually return to the OEM. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#slots-rentals-and-leases)

**Solar Taurus, Mars, Titan; SMT-130, PGM130** (Solar Turbines, Caterpillar) — Gensets from Taurus 60 5.7 MW to Titan 350 38 MW, all through an epicyclic gearbox to a 4-pole generator. Titan 130 16.53 MWe ISO current, 15.0 MWe older (Solar pages, index only [OEM]). SMT-130 and PGM130 are Titan 130 packages used at data centers. Trap: all current Solar ratings are index-only; Titan 350 34/38 MWe vs 35/39 MW shaft. → [models/solar-turbines](models/solar-turbines.md#at-a-glance)

**SoLoNOx** — Solar Turbines' DLE combustion, offered in 9, 15 or 25 ppm builds; load window 60–100% on gas, 65–100% on liquid (PI Ltd, 02/2015 [independent]). → [concepts/emissions](concepts/emissions.md#tool-2-dry-low-emissions-dle--dln--solonox)

**Spool** — A compressor and turbine joined by one shaft. The LM6000 has two spools, one inside the other. → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#shaft-layouts)

**SPRINT** (GE spray intercooling) — Demineralised water mist at the LM6000 inlet and between compressors, about 22 gpm per unit (GE Peru contract, 09/2008 [OEM-old]). About +15% output (water-injected) and +11% (DLE) at ISO (GE literature via Mariposa FDOC, 11/2010 [permit]); +4% above 90 °F at Pico (CEC, 03/2003 [permit]). Trap: costs stage-0 LPC blade erosion (seen at about 55,000 h TSN); many headline ratings assume it is on. → [models/ge-lm6000](models/ge-lm6000.md#sprint-spray-intercooling)

**Standby rating** — ISO 8528-1 rating for outages only, typically ≤200 h/yr (some models up to 500). Trap: wrong number for bridge or prime duty. → [concepts/data-center-power](concepts/data-center-power.md#genset-rating-classes-iso-8528-1-and-uptime-tiers)

**Starts** — Count of start-stop cycles; each heats and cools hot parts and uses fatigue life. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#two-clocks-why-hours-and-starts-are-counted-separately)

**Steam turbine (ST)** — Turbine driven by HRSG steam in a combined cycle, driving a second generator. Up to 70% of planned outages at conventional steam plants involve turbine work; blade failures are "the single greatest threat" (EPRI catalog, 06/2017 [independent]). → [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#the-steam-turbine)

**STIG, steam injection** (steam-injected gas turbine) — Steam into the combustor or turbine for power: steam ≈5% of compressor air gives about +17.5% power, limited by surge margin (UKERC, 09/2016 [independent]). → [concepts/ratings-and-performance](concepts/ratings-and-performance.md#inlet-cooling-and-power-augmentation)

**Supercore** — LMS100's high-pressure core module (HPC, combustor, HPT [general-practice]), swapped as a unit: under four days (GE Vernova LMS100 page, 2026 [OEM]); 24 h with the PT module in 2003 materials [OEM-old]. → [models/ge-lms100](models/ge-lms100.md#maintenance-and-life)

**Superheat (fuel gas)** — Margin of gas temperature above its dew point so no liquid forms. LM6000PD spec: at least 50 °F (28 °C) superheat (GE spec, 2008 contract [OEM-old]). Trap: liquids cause DLE flashback. → [concepts/fuels](concepts/fuels.md#wet-dirty-and-changing-gas)

**Surge, stall** (compressor) — Stall is a local breakdown of airflow over blades; surge is violent breakdown and reversal of flow through the whole compressor. Surge events in a unit's history are a red flag. → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#compressor)

**Switchgear (MV switchgear)** — Medium-voltage breakers, protection relays and meters between generator and transformer. Average lead time about 44 weeks; prices +50% since 2021 (Wood Mackenzie via POWER, 01/2026 [analyst]). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#medium-voltage-switchgear)

**Synchronizing** — Matching generator voltage, frequency and phase to the grid before closing the breaker. IEEE limits: closing angle ±10°, voltage 0 to +5% of system, slip ±0.067 Hz (IEEE PSRC WG J20, 04/2024 [independent]). → [concepts/electrical-basics](concepts/electrical-basics.md#synchronizing-to-the-grid)

**Synchronous condenser** — A generator spinning without producing real power to supply reactive power and inertia. See **Clutch**. → [concepts/electrical-basics](concepts/electrical-basics.md#synchronous-condenser-mode)

**Synthetic minor permit** — Air permit with enforceable caps on hours or fuel that keep a plant's PTE below major-source lines. Trap: it limits how hard the buyer can run; changing the cap later triggers full review. → [concepts/emissions](concepts/emissions.md#permits-what-decides-them)

## T

**TBC** (thermal barrier coating) — Ceramic coating on hot blades and vanes; with single-crystal alloys and internal air cooling it lets blades survive gas hotter than their metal. Each metallurgy step added about 85 °F (30 °C) of capability (engineering reference guide [general-practice]). Cyclic duty cracks and spalls TBC. → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#turbine-cooling-and-blade-metallurgy)

**TBO** (time between overhauls) — Interval between major shop visits. Siemens SGT-750 printed as "34/68 kOH; 45/90 kOH" (Siemens portfolio, 2019 [OEM-old]); the meaning of the two pairs is not explained in the inputs. → [data/maintenance-intervals](data/maintenance-intervals.md#siemens--omterra-and-other-industrial-and-heavy-duty)

**TEWAC, TEAAC** (totally enclosed water-to-air cooled; totally enclosed air-to-air cooled) — Closed-loop generator cooling with a water cooler (needs site cooling water) or an air-to-air cooler (no water). → [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#cooling-sets-the-rating)

**TIL** (Technical Information Letter) — GE frame bulletin. TIL 1945 covers 7F turbine-wheel cracking: 16 cracks from 0.04 in to more than 2 in since 2013; three units had wheels condemned in 2017 (CCJ No. 53, 2Q/2017 [trade-press]). → [concepts/records-and-inspections](concepts/records-and-inspections.md#hardware-revisions-the-7f-wheel-story)

**Title (chain of title)** — Ownership, proved for a turbine by a paper trail from the maker's original sale through each bill of sale; there is no title certificate. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#title-and-the-ownership-chain)

**Title V** (US Clean Air Act operating permit) — Required at PTE above 100 t/yr; five-year term (SemiAnalysis, 09/2026 [analyst]; BC MoE report [gov]). La Luz runs under Title V P-263 (NMED, 02/2022 [permit]). → [concepts/emissions](concepts/emissions.md#permits-what-decides-them)

**TM2500** (GE trailer-mounted LM2500) — Mobile aero on two trailers, 27.9 × 3.04 m, 8.2 m high. SAC 36.9 MW net ISO at 60 Hz; DLE (LM2500+G4) 34.4–34.5 MW (GE Vernova factsheet, 09/2025 [OEM]). PREPA bought 14 installed units for $306,598,756.47, closed 03/2024 (PREB Case MI2024-0005 [permit]). Trap: "~37 MW" headlines are the SAC at 60 Hz; GE's 31 MW hot-day figure belongs to the 2017 35.9 MW rating. → [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#at-a-glance)

**Torsional stress** — Twisting of the turbine-generator shaft. GPU training load swings around 2–3 Hz sit near shaft torsional modes (Choukse et al., arXiv, 08/2025 [independent]); analysts reported 10–20 MW jitters several times a second at xAI Colossus 1 (SemiAnalysis, 09/2026 [analyst]). → [concepts/data-center-power](concepts/data-center-power.md#ai-load-swings)

**Trip** — Uncontrolled shutdown from load. GE frames: from 80–100% load one trip = 8 starts of hot-section life; from peak load 10; from full-speed-no-load 2 (GE GER-3620P, 2021, Fig. 19 [OEM]). See **Kt** for aeros. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#factored-starts-and-trips-ge-frames)

**TSN, TSO** (time since new / since overhaul) — Aviation-style hour counters; ask for them on aeros. → [concepts/maintenance-and-life](concepts/maintenance-and-life.md#which-hours-the-counter-ledger)

**Turnkey** — One contractor delivers a working plant and guarantees plant emissions, far-field acoustics and commercial operation date. See **Equipment Only**. → [concepts/packages-and-scope](concepts/packages-and-scope.md#three-levels-of-scope)

## U

**Uptime Institute tiers** — Data-center topology levels. Tier III "concurrently maintainable"; Tier IV "fault tolerant". A Cummins-reported Uptime study found Tier III sites at 99.98% and Tier IV at 99.99%; neither reached 99.999% (Cummins FAQ, 10/2019 [OEM-old]). Trap: tiers set topology, not an availability number. → [concepts/data-center-power](concepts/data-center-power.md#genset-rating-classes-iso-8528-1-and-uptime-tiers)

## V

**Valuation waterfall** — Building a price view: start from a reference value for a fresh, complete unit, then deduct the next shop visit, missing scope, conversion, logistics and risk items [course-synthesis]. Every price needs a date and a scope; it is a view, not a quote. → [concepts/value-and-pricing](concepts/value-and-pricing.md#building-a-price-view-the-waterfall)

**VELOX** — GE marketing name for LM6000 packages ("VELOX PC/PF+ Sprint"). 16 LM6000VELOX at TVA Kingston; four at Whyalla, South Australia, 200 MW, a 100% hydrogen plant (GE Vernova catalog, 10/2025, p.11, p.13 [OEM]). Trap: a name, not a new engine; decode the variant. → [models/ge-lm6000](models/ge-lm6000.md#identity-and-variants)

**Volts per hertz (V/Hz)** — A generator's flux limit: a 60 Hz, 13.8 kV machine run at 50 Hz makes about 11.5 kV (5/6) and about 5/6 of its MVA at the same current (course research note H3 §2.3 [general-practice]). GE's TM2500 substation pairs 42 MVA at 13.8 kV (60 Hz) with 35 MVA at 11.5 kV (50 Hz). Trap: re-rating needs OEM confirmation. → [concepts/frequency-conversion](concepts/frequency-conversion.md#option-c-re-rate-at-reduced-voltage)

## W

**Warranty** — Maker's repair promise. 2008 GE Peru LM6000 contract: 12 months after meeting guarantees, 8,000 fired hours, or 30 months after readiness to ship, whichever first (SEC Exhibit 10.11, 09/2008 [OEM-old]). Trap: depends on OEM-approved parts and practices; check transferability on used units. → [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#performance-guarantees)

**Water injection (WLE)** — Clean water or steam sprayed into the flame to cut NOx: NOx −60% or more, power +5–6%, efficiency −2–3%, CO and VOC rise (EPA AP-42, 04/2000 [gov]). La Luz guarantee: 13,398 lb/h NOx water per LM6000 (02/2022 [permit]). WLE = wet low emissions (Rolls-Royce/Siemens aero term). → [concepts/emissions](concepts/emissions.md#tool-1-water-or-steam-injection-sac--wle)

**Water wash** — Cleaning the compressor with water to recover fouling losses: online (partial) or offline (largely). Erosion is permanent; fouling is partly washable. → [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#inlet-filtration-fouling-erosion-and-washing)

**Wobbe index** — Heating value ÷ √(specific gravity). Equal Wobbe = equal energy through the same fuel valve. Tolerance: E-class frames >±30%, LM6000PF ±25%, F/HA frames ±15% (UKERC 2016; GE whitepaper 2024 [independent/OEM]). The 2008 LM6000PD spec allowed Wobbe 45–60. → [concepts/fuels](concepts/fuels.md#the-wobbe-index)

**Wärtsilä 34SG, 50SG** — Medium-speed spark-ignited gas engines, direct-coupled. 20V34SG 9.795/9.388 MW at 50/60 Hz, 48.9/48.8%, 750/720 rpm, <2 min fast start (Wärtsilä page, 11/2026 [OEM]); 18V50SG 18.434/18.875 MW, 50.2/50.0% (Wärtsilä leaflet, 2022 [OEM]). → [models/reciprocating-engines](models/reciprocating-engines.md#at-a-glance)

**WTUI** (Western Turbine Users Inc.) — Aero user group. The three GE ASPs stopped presenting shop findings after WTUI 33 (2024) (CCJ No. 81, 2025 [trade-press]). → [concepts/records-and-inspections](concepts/records-and-inspections.md#known-field-issues-by-model-from-user-groups-and-depot-findings)

## Z

**Zero-hour** — See **New, unused, zero-hour, refurbished**.
