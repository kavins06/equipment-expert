---
id: concepts/data-center-power
title: Data-center power - backup, bridge, prime, island duty and buyer fit
type: concept
covers: [data center buyers, behind the meter, BTM, grid delay, backup, standby, bridge power, prime power, ISO 8528 ratings, Uptime Tier III, Tier IV, N+1, N+2, redundancy, availability, AI load swings, torsional, batteries, BESS, flywheels, synchronous condensers, island mode, block load, ISO 8528-5 G3, fault current, black start, turbines vs engines, fuel cells, gas supply, firm transport, CNG virtual pipeline, LNG, footprint, plant sizes, permitting, rental terms]
as_of: 2026-11
related: [cases/data-center-projects, concepts/emissions, concepts/fuels, concepts/site-fit, concepts/packages-and-scope, concepts/technology-selection, concepts/market-2024-2026, data/emission-limits, data/lead-times, models/ge-lm2500-tm2500, models/solar-turbines, models/reciprocating-engines, models/proenergy-pe6000]
---

# Data-center power

## Key facts

- **Grid delay drives demand.** One West Texas Oracle/Vantage campus was told ERCOT interconnection could take five to seven years. (POWER, 15 Oct 2025 [trade-press])
- **Time is worth far more than power cost.** Wärtsilä: on-site primary power may be only 5–10% of a fully fitted data center's capital cost; a 12-month delay to a 500 MW site costs about €1.1 billion of revenue (colocation leases above €180/kW/month). Public contracts put revenue at $9.7M/MW-year (IREN–Microsoft) to $20–25M/MW-year (Nebius). (Wärtsilä "Power solutions for AI" study, 2026 [vendor-claim]; Modo Energy, 10 Sep 2026 [analyst])
- **Scale:** Enverus expects 29.6 GW of US behind-the-meter gas additions through 2030, about 88% for data centers. Counts of orders, announcements and operating plants differ widely (see Figures). (Enverus via Pipeline & Gas Journal, 09/2026 [analyst])
- **Three jobs:** backup (standby; grid feeds the site), bridge (run full-time until the utility arrives, then step down to backup, move or be sold), prime (main or only supply for the site's life). Bridge-then-backup is "the most popular approach" (xAI Colossus 1). Rental terms run 2–5 years; bridge fleets become used supply. (SemiAnalysis, 10 Sep 2026 [analyst]; New APR Energy CEO via Construction Briefing, 26 Mar 2025 [vendor-claim])
- **Standby is not prime (ISO 8528-1):** standby typically ≤200 h/yr (some models up to 500); prime unlimited hours, variable load; continuous unlimited hours, constant load, no overload. Quote prime/continuous at site conditions for 24/7 duty. (Kohler Power Systems Topics 143, undated, citing ISO 8528-5:2022 [OEM])
- **Redundancy:** some operators want up to 99.999% supply reliability; typical plants give 88–90% availability (WSP); turbines realistically "low-to-mid 90%" (AOGR). Wärtsilä claims engine plants need 20–30% thermal redundancy vs 85–95% oversizing for CCGT; GE counters that 500 MW of 1–2 MW engines means hundreds of units and maintenance events. No public N+2 rule exists. (WSP, ~2025 [independent]; AOGR, ~10/2026 [trade-press]; Wärtsilä study, 2026 [vendor-claim]; GE Vernova, ©2026 [vendor-claim])
- **AI load swings:** GPU training swings of tens or hundreds of MW, around 2–3 Hz, near turbine-generator shaft torsional modes. At Colossus 1 analysts reported 10–20 MW jitters several times a second "eating up turbine-generator shaft life"; xAI added 150 MW of Tesla Megapacks. (Choukse et al., arXiv 2508.14318, 08/2025 [independent]; SemiAnalysis, 10 Sep 2026 [analyst]; The Register, 8 May 2025 [trade-press])
- **Island duty:** ISO 8528-5 class G3 allows a gas genset −15%/+10% transient frequency with ≤3 s recovery; a turbine packager quotes ±4.5% for a 100% block load; spinning machines deliver 5–10× rated current into a fault vs 1.2–2× for inverters; someone must black-start the site. (Kohler PST 143 [OEM]; Stewart & Stevenson GTS-3200 sheet, 2023 [OEM]; SemiAnalysis, 10 Sep 2026 [analyst])
- **Start times:** Cat G3516 Fast Response ≈7 s; Wärtsilä 34SG fast start <2 min; LM2500XPRESS ≈5 min; TM2500 <10 min. (POWER, 2 Mar 2026 [trade-press]; Wärtsilä 34SG page [OEM]; GE Vernova LM2500 page [OEM]; ProEnergy [vendor-claim])
- **DLE floor:** DLE holds emissions only above roughly half load (about 35% with turndown upgrades); fast AI swings can push turbines below it. (SemiAnalysis, 10 Sep 2026 [analyst]) See [concepts/emissions](emissions.md).
- **Gas supply is a deal-breaker:** firm transport contract, delivery pressure, backup fuel. Rule from a real contract: ≈0.2 MMcf/d per MW (150 MMcf/d for ~750 MW). Trucked CNG can start a small plant but not a gigawatt (~42 trailer loads/day for 100 MW, illustrative). (SemiAnalysis, 10 Sep 2026 [analyst]; course calculation [illustrative])
- **Permits decide which units can be used:** data-center permits have demanded SCR and DLE (2 ppm at xAI Memphis). Projects stay under tonnage lines (250 t/yr PSD) with synthetic-minor caps or temporary/mobile exemptions. (Greater Memphis Chamber, 2 Jul 2025 [unverified]; SemiAnalysis, 10 Sep 2026 [analyst])
- **Sizes:** phases 100–500 MW; campuses 1–4+ GW; Wärtsilä sees high demand at 50–400 MW for off-grid plants. (course research note H5 §10 [course-synthesis]; Wärtsilä investor call, 12 Feb 2026 [vendor-claim])
- **Speed sells:** analysts say first slots for new turbines are now past 2030 and orders have shifted "drastically" to recips; a unit that can deliver and be permitted this year commands a premium. (SemiAnalysis, 10 Sep 2026 [analyst])

## How it works

### Why data centers build their own power

- **Grid delay:** ERCOT interconnection for one West Texas Oracle/Vantage campus estimated at five to seven years. Utilities "can't deliver the power they need for several years"; Omdia expects more than 35 GW of data-center power to be self-generated by 2030. (POWER, 15 Oct 2025 [trade-press]; TechRepublic, 17 Dec 2025 [trade-press])
- **Economics:** Modo Energy: at an illustrative all-in recip power cost of $125/MWh, on-site power costs about 5–13% of compute revenue; the premium over grid power is only about 2–6% of revenue. SemiAnalysis puts a power plant for an islanded 1 GW IT data center at "~$5B" and argues inference revenue can reach "$100B per GW per year" (aggressive), so paying more or accepting 30% lower efficiency for speed is rational. (Modo Energy, 10 Sep 2026 [analyst]; SemiAnalysis, 10 Sep 2026 [analyst])
- Siemens Energy said in 2025 more than 60% of its US gas turbine orders were linked to AI data centers; data-center customers are about €15 bn of its backlog, "less than 10% of the total". (Tom's Hardware, 27 Oct 2025; Utility Dive, 17 Nov 2026 [trade-press]) Market context: [concepts/market-2024-2026](market-2024-2026.md).

### Behind the meter and island mode

- The **meter** is the boundary: utility side is "front of the meter"; the project's switchgear, batteries and generators are "behind the meter". A BTM plant may export, import a little, or run alone. **Islanded** is an operating state: the breaker to the grid opens and the site runs on its own plant. "Behind-the-meter", "off-grid", "islanded", "co-located" and "micro-grid" are used loosely and often interchangeably: ask exactly how the site connects. (SemiAnalysis, 10 Sep 2026 [analyst])
- SemiAnalysis classifies ERCOT set-ups by generation vs import limit, e.g. "Plant-led, limited import connection: 1,200 MW of local generation and a 250 MW import limit", where losing local generation requires at least 750 MW of load reduction. "Grid-supplied" means on-site generation is backup only. (SemiAnalysis, 10 Sep 2026 [analyst])
- Every design must answer: what happens to the computers when a local generator trips?

### The three jobs

| Job | What runs | Buyer wants | Typical units | Source | Label |
|---|---|---|---|---|---|
| Backup (standby) | grid feeds the site; generators start only on grid failure | ratings for unlimited runtime at site conditions (Tier III/IV) | diesel gensets traditionally; gas units after bridge duty | SemiAnalysis, 10 Sep 2026; Cummins FAQ, 10/2019 | [analyst] / [OEM-old] |
| Bridge | generators run full-time until the grid arrives, then become backup, sell to grid, move, or are sold (ProEnergy: "sold to the local utility") | speed and mobility (trailer-mounted, modular) | TM2500, trailer-mounted SMT-130/Titan, PE6000, LM2500XPRESS | SemiAnalysis; ProEnergy via course research note H2 §6 | [analyst] / [vendor-claim] |
| Prime | plant is main or only supply for the site's life; grid as backup if any ("an additional nine") | efficiency, reliability, permits that last decades | larger aeros, industrials, medium-speed engines | SemiAnalysis; AOGR, ~10/2026 | [analyst] / [trade-press] |

- Some projects plan the reverse of bridge-then-backup: on-site prime with a later grid tie as backup. SemiAnalysis has seen designs planning "2 or 3 nines" of uptime in full island mode. (SemiAnalysis, 10 Sep 2026 [analyst])
- Bridge life: rental agreements "tend to run for between two and five years" (New APR Energy CEO); search summaries cite a planned bridge life of about five to seven years. (Construction Briefing, 26 Mar 2025 [vendor-claim]; IEEE Spectrum, 20 Oct 2025 [trade-press])
- No public $/kW-month rental rate exists; rates are negotiated. (course research note H2 §6 [course-synthesis])

### Genset rating classes (ISO 8528-1) and Uptime tiers

- **Standby:** variable load during outages, 100% of rating available; "typical standby operating time is 200 hours per year or less, with certain models capable of up to 500 hours". **Prime:** variable load, unlimited hours. **Continuous:** constant load, unlimited hours, no overload; "use above the continuous rating is prohibited". (Kohler PST 143, undated, citing ISO 8528-5:2022 [OEM])
- **Uptime Institute Tier III** = "concurrently maintainable" (any single component can be taken offline for maintenance); **Tier IV** = "fault tolerant" (no single fault interrupts power). Uptime sets topology, not an availability number; a Cummins-reported Uptime study found Tier III sites at 99.98% and Tier IV at 99.99%; neither reached 99.999%. Certification is chosen by owners, not code. (Cummins PowerHour FAQ, 10/2019 [OEM-old])
- Search summaries say Tier III/IV generator capacity must be based on the manufacturer's unlimited-runtime capacity at site conditions, so only a Continuous rating (or derated Prime, or a vendor "data center" rating without runtime limit) qualifies at 100%. No specific derate percentage is sourced. (Cummins/Uptime material, index only [unverified])

### Redundancy and unit size

- N = units needed to carry the load; N+1 adds one spare; N+2 adds two so one can be in maintenance while another fails. In island mode spares must be on site. (WSP, ~2025 [independent])
- WSP: operators may need "up to 99.999 percent reliability"; "typical power plants provide 88-90% percent availability"; islanded plants need standby units and Monte Carlo sizing of planned and forced outages; outages can trigger liquidated damages owed by the plant owner. (WSP Q&A, ~2025 [independent])
- AOGR: turbine availability "low-to-mid 90% range" (major inspections take units offline for "multiple weeks" every few years); a plant on one or two big turbines must duplicate a large block for N+1; an engine fleet spreads reserve "across the whole fleet". (AOGR, ~10/2026 [trade-press, vendor-adjacent])
- Wärtsilä modelling (Texas, Southern England, Victoria; 20-year PLEXOS; 38 °C design ambient): engines need ~20–30% of peak demand as thermal redundancy; CCGT 85–95% oversizing. For a 400 MW Texas case, medium-speed engines need ~€450 million less capital than CCGT (€590 million including extra storage); Wärtsilä argues € per kW of data-center capacity is the right metric. (Wärtsilä study, 2026 [vendor-claim])
- GE Vernova: a 500 MW plant of 1–2 MW high-speed engines "could require hundreds of individual generating units", each adding controls, interfaces, spares and maintenance events. (GE Vernova, ©2026 [vendor-claim])
- Availability benchmarks from power plants: NERC GADS 1996–2000 combined-cycle availability 90.96%; the two-train Pico LM6000 plant projected 94–96% (availability counts planned and forced outages; reliability means available when called). LM6000 GT availability P50 about 98.7% (ORAP 2010). (Pico Staff Assessment, CEC, 03/2003, p.348–351 [permit]; GE LM6000 engine session deck, 2010, p.15–16 [OEM-old])
- Lower-redundancy trend: Microsoft's Fairwater Atlanta site is "capable of achieving 4x9 availability at 3x9 cost", skipping on-site generation, UPS and dual-corded distribution for the GPU fleet (S. Guthrie, 12 Nov 2025, quoted by SemiAnalysis). SemiAnalysis measures average US grid availability at about 99.93% (~three nines). (SemiAnalysis, 10 Sep 2026 [analyst])
- Offshore analogy: N+1 load-share keeps turbines at low load (offshore average 53%), which pushes DLE out of its window. (PI Ltd / Oil & Gas UK, 02/2015 [independent])
- Expect buyers to size by reliability modelling and to ask for availability and outage records on every unit.

### AI load swings

- GPUs exceed 50% of server provisioned power. Synchronous compute/communication phases cause swings that "at scale ... can amount to tens or hundreds of megawatts", around 2–3 Hz, "close to known resonant modes of turbine-generator shafts and long transmission lines". Utility specs limit ramp rates (MW/s) and cap oscillation energy in the 0.1–20 Hz band. Mitigations: dummy work, GPU firmware ramp limits and power floors, rack-level storage. (Choukse et al. (NVIDIA, Microsoft, OpenAI), arXiv 2508.14318, 08/2025 [independent])
- NERC Large Loads Task Force (formed 08/2024) white paper 07/2025 flags "rapid fluctuations in demand and cyclical ramping". NERC Level 2 alert (9 Sep 2025): "multiple events during which 1,000+ MW of unexpected Large Loads output reduction occurred", mostly in 2024–2025; asks utilities for load ramp limits in MW/min and ride-through rules for loads ≥20 MW. (NERC, 9 Sep 2025 [gov])
- Grid load-loss events: July 2024, 1,500 MW of data-center load in Loudoun County, VA, dropped across 60 load points and 25 substations during a normal 230 kV fault clearing; February 2025, 1,800 MW in Loudoun and Fairfax. 22 July 2026: after a 230 kV fault in Northern Virginia, numerous data centers transferred to backup, a sudden drop of "roughly 3,000 MW" and a frequency spike across the Eastern Interconnection. ERCOT NOGRR282 ride-through rules are proposed as the NERC-wide baseline. (NERC/M. Lauby at FERC, 17 Apr 2025 [gov]; Texas Reliability Entity, 08/2026 [gov])
- PNNL (with Dominion) published a method to assess large-load-induced oscillations; a Dominion case near 14.7–14.8 Hz (index only). (PNNL-39459, 06/2026 [unverified])
- Colossus 1: "matching gas turbines to GPU load proved harder than expected, with jitters of 10 to 20MW several times a second", exciting torsional modes and "eating up turbine-generator shaft life"; first phase of 150 MW Megapacks added. (SemiAnalysis, 10 Sep 2026 [analyst])
- GE Vernova: rapid AI load changes can interact with "electromechanical and torsional modes"; recommends EMT studies, damping, torsional protection and monitoring, plus batteries. (GE Vernova, ©2026 [vendor-claim])
- Aeros "turn on and off so rapidly they function almost like a battery" (GE). (GE Vernova, 24 Jul 2025 [vendor-claim])

### Island duty: load steps, starts and faults

- On the grid thousands of generators share load changes. In island mode the site's machines must (a) hold frequency and voltage when blocks switch on or off, (b) supply fault current so relays trip, (c) black-start the site. (course research note H5 §4 [course-synthesis])
- **ISO 8528-5 transient classes:** G1–G3 progressively stricter, G4 user-defined; "most industrial generator sets meet G3". G3: frequency ±7%/+10% diesel, **−15%/+10% gas**; voltage −15%/+20%; frequency recovery ≤3 s, voltage ≤4 s. Load acceptance is tested in steps sized by BMEP ("higher BMEP engines take smaller steps"); rejection as 100% in one step. Caterpillar's 2,500 kVA diesel example: steps 0–37%, 37–63%, 63–84%, 84–100%, typically 3–6 steps to full load; non-ISO steps fall under G4 (index only). (Kohler PST 143 [OEM]; Caterpillar white paper, undated [unverified])
- A high-BMEP lean-burn gas engine takes load in more, smaller steps than a diesel: one reason gas-engine island plants add batteries. (course research note H5 §4 [course-synthesis])
- Turbine example: S&S GTS-3200 holds ±4.5% transient for a 100% block load and ±0.3% steady state (ISO 8528-5). (Stewart & Stevenson GTS-3200 sheet, 2023 [OEM])
- Industrial-turbine island simulations: from 10 MW initial load the SGT-800 accepted 40 MW steps (>0.7 Prated) with frequency dipping to about 0.95 f0; SGT-750 20 MW (>0.5 Prated) with a 0.91 f0 dip at 30 °C. Losing one of two units at 50% load: SGT-750 0.919 f0 at ISO, 0.85 f0 at 30 °C (~20 s recovery); SGT-800 ~0.975 f0. (Raddum, Umeå University thesis at Siemens, 2020, p.43–47 [independent])
- Engines vs turbines on transients (vendor-leaning): AOGR says recips handle transients "better than any gas generation technology compared here" because turbines must manage rotor thermal stress and compressor surge margin; "some engine configurations start from a full stop to full load in single-digit seconds". (AOGR, ~10/2026 [trade-press, vendor-adjacent])
- **Fault current:** "Engines and turbines deliver five to ten times rated current into a fault; batteries, solar and fuel cells are clamped ... to roughly 1.2–2x." An all-inverter island "can fail to clear its own short circuits", so solar/battery islands need grid-forming inverters plus synchronous condensers. (SemiAnalysis, 10 Sep 2026 [analyst])
- **Black start:** Orange Grove (2 × LM6000PC Sprint) "can start up with no external energy source using only its on-site power generator", with a 965 bhp Cummins gas black-start engine. Pattern: one small engine first, then the turbines. (Orange Grove petition, CEC, 08/2021, p.2–3, p.52–53 [permit])
- **Start times to full load:**

| Unit | Start | Date | Source | Label |
|---|---|---|---|---|
| Cat G3516 Fast Response | ≈7 s (zero to full load) | 03/2026 | POWER, 2 Mar 2026; TechRepublic, 3 Mar 2026 | [vendor-claim] |
| mtu 20V4000 L64 (60 Hz) | 2.8 MW in 45 s | 03/2026 | same | [vendor-claim] |
| Solar PGM130 (Titan 130) | ~90 s to full load | 08/2026 | Business Wire (Stella Power), 4 Aug 2026 | [vendor-claim] |
| Wärtsilä 34SG / 50SG | grid in 30 s; full load <2 min (fast) / <5 min (regular) | 2022–2026 | Wärtsilä 34SG page; 50SG leaflet | [OEM] |
| Jenbacher J920 FleXtra | within 2 min (2026 web) vs 5-min start (2020 brochure) | 2020 / 2026 | Jenbacher pages | [OEM] |
| Wärtsilä 31SG | full output in 2.5 min | 03/2026 | POWER / TechRepublic | [vendor-claim] |
| LM2500XPRESS | ≈5 min | 2026 | GE Vernova LM2500 page | [OEM] |
| TM2500 | <10 min (ProEnergy; APR GEN8 brochure); 5 min (GE factsheet) | 2025 | ProEnergy (index only); APR Energy; GE TM2500 factsheet 09/2025 | [vendor-claim] / [OEM] |
| Industrial small turbines (Solar class) | 5–10 min cold to full | ~10/2026 | AOGR | [trade-press] |

### Batteries, flywheels and synchronous condensers

- Roles: absorb fast AI swings, cover a unit trip (spinning-reserve-like), ride-through, black-start support. Alternatives: flywheels and synchronous condensers ("BESS vs Flywheels / SynCons"). (SemiAnalysis, 10 Sep 2026 [analyst]; Wärtsilä; GE)
- Sizes seen: Colossus 1 150 MW Megapacks with 150 MW of grid supply (05/2025); Colossus 2 720 Megapacks counted (≈2.8 GWh; 720–1,400 MW depending on model) vs 3.3 GWh (company) vs "2,000 MW of batteries" (MLGW CEO) (09/2026); Joule Utah 1.1 GWh grid-forming BESS for 4 GW; Monarch WV BESS with 2 GW of G3516s; Liberty Energy's battery power "averages 50% of gas capacity" across its data-center clients (CFO, 23 Jul 2026). (The Register, 8 May 2025; Canary Media, 11 Sep 2026; Microgrid Knowledge, 7 Aug 2025; TechRepublic, 3 Mar 2026 [trade-press]; SemiAnalysis [analyst])
- Fuel cells (Bloom) rely on supercapacitors for step loads, ratio near 3:2 on a power basis (channel checks). Wärtsilä assumes "sub-second disturbances are ... managed by the UPS". Engine vendors argue engines need less storage; VoltaGrid markets "zero reliance on battery storage" (contrast Joule 1.1 GWh, Monarch BESS). (SemiAnalysis [analyst]; Wärtsilä study, 2026 [vendor-claim]; POWER, 15 Oct 2025 [vendor-claim])
- Solar + battery island example: Crusoe and Redwood Materials, Sparks, NV: 12 MW solar, 63 MWh second-life EV batteries, grid backup; 99.2% availability over seven months (24 Mar 2026 release). Small scale; shows why gas dominates large loads. (SemiAnalysis quoting Crusoe [analyst])
- GE's LM6000 "hybrid EGT" pairs a 10 MW battery that covers response until the turbine is online (SCE, 2017); GE catalog calls the start "0 minutes" with EGT. (Green Gas Turbines, 2026, citing GE [trade-press]; GE Vernova catalog, 10/2025, p.44, p.57 [vendor-claim])

### Turbines or engines?

| Factor | Reciprocating gas engines | Aero / small industrial turbines | Source and flags | Label |
|---|---|---|---|---|
| Unit size | 0.5–20 MW (high-speed 1–4.5 MW; medium-speed 10–20 MW) | aero 22–60 MW; small industrial 5–40 MW | course research note H5 §6–7; H1 | [course-synthesis] |
| Simple-cycle efficiency | 40–48% (high-speed); ~45–50% (medium-speed) | industrial 32–38%; aero ~37–41% | AOGR ~10/2026; H1; GE | [trade-press] |
| Part load | holds efficiency; shut units, run the rest near full load | heat rate rises more steeply below ~50–70%; DLE compliance only above ~50% (35% with upgrades) | AOGR (vendor-adjacent); SemiAnalysis | [analyst] |
| Start to full load | 7 s (G3516 FR) to 2–5 min (medium-speed) | LM2500XPRESS 5 min; TM2500 <10 min; industrial 5–10 min | POWER 2026; GE; AOGR | [trade-press] |
| Load steps (island) | fast, but high-BMEP lean-burn takes smaller steps; often with BESS | rotor thermal stress, surge margin, torsional interaction; usually with BESS | Kohler; AOGR; GE; SemiAnalysis | [analyst] |
| Heat / altitude | small derate up to a design limit; high-ambient turbo/aftercooler options | ≈−7% per +10 °C, −1.1% per +100 m; up to −40% at 2,700 ft on a 115 °F day | UKERC 2016; AOGR | [independent] |
| Maintenance | many units, frequent service; Cat top-end 20,000 h, major 80,000 h; Jenbacher majors 60,000–80,000 h; Bergen B36:45 up to 60,000 h | fewer units; LM hot section 25,000 h, overhaul 50,000 h; lease-engine swap 24–48 h; majors take weeks | SemiAnalysis; H1; GE/Baker Hughes; AOGR | [analyst] / [OEM] |
| Availability approach | reserve spread over many units; Wärtsilä 20–30% redundancy | spare is a whole big unit; CCGT 85–95% oversizing (Wärtsilä) | Wärtsilä 2026 | [vendor-claim] |
| Footprint | Wärtsilä: ~72,700 m² for 400 MW engine plant vs ~187,700 m² CCGT; turbine plants need "two and a half times more land" with redundancy and storage | GE: higher power density per unit, fewer foundations; one ~35 MW LM2500XPRESS ≈ 11 or 12 diesel gensets | Wärtsilä 2026; GE 24 Jul 2025 | [vendor-claim] (direct conflict) |
| Capex / O&M | lowest installed capex, higher O&M per MWh | higher capex per kW for small units; lower O&M per MW | AOGR (vendor-adjacent) | [trade-press] |
| Emissions | more methane slip; NOx needs SCR | less methane slip; NOx needs DLE + SCR (2 ppm at xAI Memphis) | GE; Memphis Chamber | [vendor-claim] |
| Water | closed-loop radiators, very low process water | DLE low; water-injected units and inlet chilling use water; CCGT high | Wärtsilä; SemiAnalysis | [vendor-claim] |
| Lifecycle | Wärtsilä: medium-speed LCOE 15–30% below turbines (€110,000–340,000 per MW per year) | GE: ~42% lower GHG (GWP20) for aeros vs high-speed engines at 500 MW, 90% CF (figure index only) | both OEM | [vendor-claim] |

- Aeros (AOGR): lighter, more power-dense, more efficient than industrials in simple cycle, full load in minutes; tighter tolerances, more fuel-quality sensitive, shorter major-overhaul intervals; mobile packages common for bridge and emergency, larger aeros widely used as permanent prime. Industrial small turbines (Solar Titan family): rugged, fuel-tolerant, heavier. (AOGR, ~10/2026 [trade-press])
- GE cites aviation-style modular maintenance; some aero configurations transfer between gas and diesel online. (GE Vernova, ©2026 [vendor-claim])
- Engine supply build-out: Caterpillar lifting large recip output to nearly 3× 2024; INNIO from ~3.5 GW/yr (2025) to ~10 GW/yr by 2030; Wärtsilä investing €140 million for +35% Vaasa capacity, online Q1 2028. SemiAnalysis counted 22 manufacturers with multi-hundred-MW off-grid data-center orders, up from 12 a year earlier. Unit sizes from 0.5 MW (ERock gensets on a 21.9-litre V12) to about 20 MW (Wärtsilä 18V50SG, "more than 18 MW"). (SemiAnalysis, 10 Sep 2026 [analyst]; POWER, 2 Mar 2026 [trade-press]; Wärtsilä investor call, 12 Feb 2026 [OEM])
- Engine lead times: high-speed "two to three years, or longer for medium-speed" (AOGR) vs "a month to a year or more" (TechRepublic); different products and dates. (AOGR, ~10/2026; TechRepublic, 3 Mar 2026 [trade-press]) See [data/lead-times](../data/lead-times.md).
- Almost every comparison comes from Wärtsilä, GE or allies; Thunder Said Energy concluded no single gas technology is best (index only). Teach the logic (unit density vs redundancy overhead), don't promise a winner. Technology selection: [concepts/technology-selection](technology-selection.md).

### Fuel cells (competitor for the same buyer)

- Bloom solid-oxide fuel cells take most fuel-cell orders (3.8 GW tracked vs 0.03 GW for FuelCell Energy), chosen mainly to ease air permitting. Examples: Nebius 328 MW of Bloom replacing combustion plans; AEP Ohio 72.9 MW Bloom at an AWS site; Oracle Jupiter redesign; a 560 MW Bloom plant in Texas permitted in under a month. AOGR: fuel cells commonly cost "roughly double the installed capital cost per kilowatt" of engines. (SemiAnalysis, 10 Sep 2026 [analyst]; AOGR, ~10/2026 [trade-press])

### Gas supply

- **Firm vs interruptible:** a firm contract has a maximum daily quantity, defined receipt and delivery points and, where agreed, minimum delivery pressure; interruptible service can be curtailed when the pipe is tight. "A line on the map is therefore weak." Fuel systems need redundancy: independent feeds, redundant piping, stored LNG or dual fuel, redundant boost compression. (SemiAnalysis, 10 Sep 2026 [analyst])
- **Sizing rule:** Energy Transfer contracted 150 MMcf/d to the Nexus Hubbard campus, "enough to run about 750 MW" of engines: ≈0.2 MMcf/d per MW. That campus's air permit covers 5,230 MW, about seven times the contracted gas. (SemiAnalysis [analyst])
- **Pipelines take time:** Texas private laterals need only Railroad Commission approval (plus water crossings) but have no condemnation power; one developer budgets $120 million for a 31-mile extension. ETC Tiger's 13.2-mile, 36-inch Franklin Farms lateral (1 Bcf/d) for Entergy's plants serving Meta Hyperion: 19 months from federal filing (Jul 2026) to service (Feb 2028). Oracle Jupiter's pipeline slipped about six months. Crusoe filed for its own 16-inch line to the Duroc plant at Abilene. (SemiAnalysis [analyst])
- Williams is building a pipeline to Meta's Eagle Mountain, Utah plant; Energy Transfer agreed firm intrastate transport to a central Texas BTM campus (index only); Oracle/VoltaGrid is "backed by firm fuel from Energy Transfer's 140,000-mile pipeline and storage network". (S&P Global, 27 May 2026 [unverified]; POWER, 15 Oct 2025 [trade-press])
- **Virtual pipelines:** energy-as-a-service firms truck CNG "as 'virtual pipelines' while permanent power plants and actual pipelines are permitted". One Quantum VPLite 45/40' trailer holds about 471,000 scf. Illustrative: 100 MW × 0.2 MMcf/d ≈ 20 million scf/day ÷ 471,000 ≈ 42 trailer loads a day, around the clock; 1 GW would need over 400. Kinder Morgan's Midwest LNG plants make up to 125,000 gallons a day each and load 48 trucks a day. On-site LNG storage can act as a "hydraulic decoupler" (index only). (SemiAnalysis [analyst]; Fleet Maintenance listing, 12 Sep 2019 [OEM-old]; course calculation [illustrative]; Kinder Morgan, 2026 [vendor-claim]; DCD on CPC, 2026 [unverified])
- Gas quality changes (methane number, heating value, Wobbe) can force derating; aeros need tighter gas conditioning than industrials. Fuel details: [concepts/fuels](fuels.md).

### Footprint

- TM2500 travels on two trailers, about 27.9 m end to end (3.04 m wide); GE says one ~35 MW LM2500XPRESS ≈ 11 or 12 diesel gensets. Land-use claims conflict (Wärtsilä vs GE, both OEM): ask for the buyer's site plan. Meta's Socrates plants occupy ~20 acres each for 200 MW. (GE Vernova, 2025 [OEM]/[vendor-claim]; Williams fact sheet, 08/2025 [vendor-claim]) See [concepts/packages-and-scope](packages-and-scope.md#mobile-and-modular-packages).

### Permitting

- Any gas-burning plant needs a state or county air permit; potential emissions decide difficulty. Speed-driven projects stay under thresholds (synthetic minor), use "temporary"/"mobile" exemptions, or switch to lower-emission technology. Thresholds and limits: [concepts/emissions](emissions.md#permits-what-decides-them) and [data/emission-limits](../data/emission-limits.md).
- Case lessons: xAI Memphis unpermitted "temporary" turbines brought legal action and a permit appeal; Mississippi treated trailer-mounted turbines as "temporary-mobile" (challenged in federal court); Oracle Jupiter's caps were not "practically enforceable", then 7,155 comments and withdrawal to fuel cells; a 560 MW Bloom plant went from application (19 Dec 2025) to authorization (14 Jan 2026) on a $900 standard-permit fee, but "permitted" does not prove tenant, finance, equipment or gas. An air permit "can take a year or more even in the fastest states". (SemiAnalysis, 10 Sep 2026 [analyst]) Project details: [cases/data-center-projects](../cases/data-center-projects.md).
- Community issues: noise (Wärtsilä cites 45–60 dBA limits at nearby homes), water, local air quality (Southaven residents' complaints of droning noise). (Wärtsilä, 2026 [vendor-claim]; Mississippi Free Press [trade-press])

### Typical plant sizes and the models that recur

- Named examples: 100–500 MW per phase (Socrates 2 × 200 MW; xAI ~460 MW in 2025; Wärtsilä 429 MW; Liberty >500 MW); 1–4+ GW per campus (Stargate ~1 GW of aeros; VoltaGrid 2.3 GW; Monarch 2 GW; Joule 4 GW; xAI Southaven ~1.2 GW). Microsoft and Amazon were "experimenting with 100-200MW on-site projects" (Sep 2025). Wärtsilä's modelled AI data center: 400 MW in Texas. Small deals exist: 32 × 420 kW gensets for a Kentucky data center. (course research note H5 §10 [course-synthesis]; Tom's Hardware, 18 Sep 2025; TechRepublic, 3 Mar 2026 [trade-press])
- Recurring models: Solar SMT-130/PGM130/Titan 250/350; GE LM2500XPRESS/TM2500; Mitsubishi FT8; ProEnergy PE6000; Cat G3516/G3520; Jenbacher J624/J920; Wärtsilä 50SG; Bergen B36:45. Several are priority models (TM2500, LM2500XPRESS, Titan 250/350, Wärtsilä 50SG/34SG, Bergen).

### Secondary market from data centers

- Failed or redesigned projects release turbines and slots (Jupiter dropped 34 TM2500 + 20 FT8). SemiAnalysis cites one slot assignment at 16% above fixed price (46% all-in). Bridge fleets return to the market when grid connections arrive; rental fleets trade (20 TM2500 + 10 FT8 MobilePacs, ~850 MW, deal completed 31 Dec 2024). (SemiAnalysis, 10 Sep 2026 [analyst]; Construction Briefing, 26 Mar 2025 [trade-press]) See [concepts/market-2024-2026](market-2024-2026.md).

## Figures

### Scale of the trend (they count different things)

| Measure | Value | Date | Source | Label |
|---|---|---|---|---|
| US BTM gas additions through 2030 | 29.6 GW, ~88% data centers | 09/2026 | Enverus via Pipeline & Gas Journal | [analyst] |
| Firm binding equipment orders for BTM AI compute | 75 GW (~20 GW ordered in Q2 2026); ~3 GW of US IT capacity powered BTM operating by end-2026 | 09/2026 | SemiAnalysis | [analyst] |
| Data-center capacity using on-site generation, operating or under construction | "nearly 10 GW" | 2026 | Wärtsilä study | [vendor-claim] |
| BTM projects (S&P 451) | 100+ projects; only "six operational data centers" drawing ~1 GW from on-site gas; CERA: 130 North American projects planning on-site generation through Q1 2026 | 05/2026 | S&P Global, 27 May 2026 (index only) | [unverified] |
| Self-generated data-center power by 2030 | >35 GW | 12/2025 | Omdia via TechRepublic | [analyst] |

### Data-center figures at a glance

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Grid delay, West Texas | 5–7 years | ERCOT interconnection | 10/2025 | POWER, 15 Oct 2025 | [trade-press] |
| Cost of delay | ~€1.1 bn per 12 months at 500 MW | lease >€180/kW/month | 2026 | Wärtsilä study | [vendor-claim] |
| On-site power share of capex | 5–10% | fully fitted data center | 2026 | Wärtsilä study | [vendor-claim] |
| Revenue | $9.7M to $20–25M per MW-year | public contracts | 09/2026 | Modo Energy | [analyst] |
| Standby hours | ≤200 h/yr typical, up to 500 on some | ISO 8528-1 | undated (cites 2022 std) | Kohler PST 143 | [OEM] |
| Tier III / IV availability | 99.98% / 99.99% | Uptime study via Cummins | 10/2019 | Cummins FAQ | [OEM-old] |
| Reliability target vs plant availability | up to 99.999% vs 88–90% | — | ~2025 | WSP | [independent] |
| US grid availability | ~99.93% | — | 09/2026 | SemiAnalysis | [analyst] |
| AI swing frequency | ~2–3 Hz | near shaft torsional modes | 08/2025 | Choukse et al. | [independent] |
| Colossus 1 jitter | 10–20 MW several times a second | — | 09/2026 | SemiAnalysis | [analyst] |
| ISO 8528-5 G3 gas | −15%/+10% freq; ≤3 s recovery; voltage −15%/+20%, ≤4 s | — | undated | Kohler PST 143 | [OEM] |
| Fault current | 5–10× (rotating) vs 1.2–2× (inverter) | — | 09/2026 | SemiAnalysis | [analyst] |
| Battery ratio | battery power ~50% of gas capacity | Liberty clients | 07/2026 | SemiAnalysis quoting CFO | [analyst] |
| Gas per MW | ≈0.2 MMcf/d per MW | 150 MMcf/d for ~750 MW | 09/2026 | SemiAnalysis | [analyst] |
| CNG trailer | ~471,000 scf | Quantum VPLite 45/40' | 09/2019 | Fleet Maintenance listing | [OEM-old] |
| CNG loads for 100 MW | ~42 per day | 20,000,000 ÷ 471,000 | — | course calculation | [illustrative] |
| Phase / campus size | 100–500 MW / 1–4 GW | named projects | 2024–2026 | course research note H5 §10 | [course-synthesis] |

## What it means for a deal

1. **Ask which job the unit will do:** backup, bridge or prime. Bridge buyers pay for speed and mobility (TM2500, trailer-mounted SMT-130/Titan, PE6000, XPRESS modules). Prime buyers want efficiency, reliability and permits that last decades.
2. **Quote the right rating:** gensets at prime or continuous (never standby) at site conditions; turbines at site MW, never the brochure number alone. See [concepts/site-fit](site-fit.md).
3. **Be ready for island questions:** block-load response, torsional behaviour under AI swings, DLE turndown (~50%), black start, fault current, and the battery/flywheel/synchronous condenser that will sit beside the unit.
4. **Check the permit and the gas before quoting:** DLE/SCR? NOx ppm and tons assumed? Firm gas, delivery pressure, backup fuel? A unit without low-emission combustion or catalysts has a smaller data-center market.
5. **Redundancy changes the count.** Large units mean large spares; small units mean many to maintain. Expect requests for availability and outage records.
6. **Speed is the premium.** A unit that can be delivered and permitted this year is worth more; bridge buyers will pay for it. Read announcements critically: orders, permits and operating plants differ; Jupiter's turbines were dropped.
7. **Watch the secondary market:** bridge fleets, cancelled projects and slot assignments will release units. Know where each recurring model fits. (course research note H5 §13 [course-synthesis])

Worked prompt (illustrative): "300 MW, bridge, Texas, 2027". Ask: which job? site-rated MW at Texas summer design temperature? prime/continuous? island or grid-tied? DLE/SCR and permit tons? firm gas and pressure? batteries? delivery and permit dates? [illustrative]

## Traps and red flags

- Genset offered on its **standby** rating for 24/7 bridge or prime duty.
- ISO MW quoted for a Texas summer or Utah/New Mexico altitude site.
- "Off-grid", "islanded" or "BTM" used without saying how the site connects.
- Turbine count or MW for a project quoted without date and source (xAI counts range 12, 15, 27, 35, 41, 69).
- "Permitted" treated as proof of tenant, finance, equipment or gas.
- Vendor comparisons (land, LCOE, redundancy, GHG) presented as neutral.
- Unit with no SCR/DLE offered for long-term data-center use.
- Assuming trucked gas can feed a large plant.

## Questions to ask

1. Which job: backup, bridge or prime? For how long? Grid arrival date?
2. How does the site connect (import/export limits, island capability)? N+1 or N+2? Reliability target?
3. Design ambient and elevation; required MW at site; prime/continuous rating basis?
4. Load profile: AI training swings? Battery, flywheel or synchronous condenser planned? Torsional study (EMT) required?
5. Block-load and start-time requirements; black-start plan; fault-current needs?
6. Permit: NOx ppm, tons/yr, synthetic-minor caps, startup limits, attainment status, temporary/mobile status?
7. Gas: firm contract, MMcf/d, delivery pressure, backup fuel (diesel, LNG), timeline for pipeline?
8. Delivery date needed, site plan and footprint limits, noise limits at nearby homes, water availability?

## Conflicts and gaps

- **Trend size:** 29.6 GW (Enverus additions by 2030), 75 GW (SemiAnalysis orders), ~10 GW (Wärtsilä operating/under construction), six operational data centers ~1 GW (S&P), >35 GW by 2030 (Omdia). Different measures; quote with basis.
- **Revenue per MW:** SemiAnalysis "$100B per GW per year" (aggressive) vs Modo $10–25M per MW-year; prefer Modo.
- **Load-loss event July 2026:** ~3,000 MW (Texas RE) vs ~3,800 MW (NRC-hosted deck summary). Use about 3,000 MW (Texas RE).
- **Engine lead times:** 2–3 years high-speed (AOGR) vs a month to a year+ (TechRepublic).
- **Footprint, LCOE, GHG, redundancy:** Wärtsilä vs GE, both OEM; no neutral study.
- **VoltaGrid "zero reliance on battery storage"** vs Joule (1.1 GWh) and Monarch (BESS): marketing claim.
- **Colossus 2 batteries:** 720 Megapacks ≈2.8 GWh (Canary) vs 3.3 GWh (company) vs "2,000 MW" (MLGW CEO).
- **EPA January 2026 turbine rule** text not read; interpretations conflict.
- **Gaps:** no public N+2 rule; no neutral engine-vs-turbine study; no public rental rates, PPA prices or $/kW for BTM plants (only ~$5B per GW of IT capacity, SemiAnalysis); start-time and load-step data for Solar SMT-130/PGM130 and Titan 350 only from Stella's "~90 s" claim; NERC white paper not read; Cleanview pages index-only; SemiAnalysis is a paid-research teaser and the main source for several sections; pre-2020 sources (Cummins FAQ 10/2019, Quantum listing 09/2019).

## Sources

- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026.
- Wärtsilä, "Power solutions for AI" study, 2026; Wärtsilä data-centre theme call, 12 Feb 2026; Wärtsilä 34SG page and 50SG leaflet (05/2022).
- Modo Energy, "The $10-billion case for on-site gas at data centers", 10 Sep 2026; Enverus via Pipeline & Gas Journal, 09/2026.
- Kohler, Power Systems Topics 143 "ISO 8528-5 and Generator Transient Performance" (B. Wudtke), undated, citing ISO 8528-5:2022; Cummins PowerHour FAQ "Generator Set Ratings for Data Centers", 10/2019; Caterpillar transient-performance white paper, undated (index only); Stewart & Stevenson GTS-3200 sheet, 2023.
- WSP, "Engineering near-perfect uptime..." (A. Benson), ~2025; AOGR (P. Gregg, HiVolt Energy), ~Oct–Nov 2026.
- Choukse et al., "Power Stabilization for AI Training Datacenters", arXiv 2508.14318, 08/2025; NERC Level 2 Alert on Large Loads, 9 Sep 2025; NERC (M. Lauby) at FERC, 17 Apr 2025; Texas Reliability Entity newsletter, 08/2026; PNNL-39459, 06/2026.
- GE Vernova, "Scaling power for AI", ©2026; GE Vernova Crusoe article, 24 Jul 2025; GE Vernova LM2500 page ©2026; GE Vernova TM2500 factsheet 09/2025; GE Vernova Gas Power catalog, 10/2025.
- POWER, 15 Oct 2025 and 2 Mar 2026; TechRepublic, 17 Dec 2025 and 3 Mar 2026; Tom's Hardware, 25 Jul 2025, 18 Sep 2025, 27 Oct 2025; The Register, 8 May 2025; Canary Media, 11 Sep 2026; Mississippi Free Press, 10 Mar 2026; Microgrid Knowledge, 7 Aug 2025; Utility Dive, 17 Nov 2026; Construction Briefing, 26 Mar 2025; IEEE Spectrum, 20 Oct 2025; Business Wire (Stella Power), 4 Aug 2026.
- Greater Memphis Chamber press release, 2 Jul 2025; Williams Socrates fact sheet, 08/2025; Kinder Morgan LNG page, 2026; Fleet Maintenance (Quantum VPLite listing), 12 Sep 2019; S&P Global, 27 May 2026 (index only).
- Raddum, Umeå University MSc thesis on SGT-750/800 island transients, 2020; PI Ltd / Oil & Gas UK, 02/2015; Orange Grove petition with SDAPCD PTO, CEC, 08/2021.
