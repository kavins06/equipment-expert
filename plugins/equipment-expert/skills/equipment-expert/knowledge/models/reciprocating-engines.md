---
id: models/reciprocating-engines
title: Reciprocating gas engines (Wärtsilä 34SG/50SG, Bergen B36:45, INNIO Jenbacher J620/J920/J624, Caterpillar G3516/G3520, mtu, others)
type: model
covers: [Wärtsilä 34SG, 34SG Balancer, Wärtsilä 50SG, Wärtsilä 31SG, Bergen B36:45, B35:40, Jenbacher J620, J612, J624, J920 FleXtra, Caterpillar G3516 Fast Response, G3520K, G3520H, mtu 20V4000 L64, ERock, Cummins GTA38, gas genset, recip, lean-burn, methane slip, SCR, ISO 8528]
as_of: 2026-11
related: [concepts/technology-selection, data/model-ratings, concepts/data-center-power, concepts/emissions, concepts/site-fit, concepts/maintenance-and-life, cases/data-center-projects, data/prices, data/lead-times, concepts/electrical-basics]
---

# Reciprocating gas engines: Wärtsilä, Bergen, INNIO Jenbacher, Caterpillar and others

Large spark-ignited gas engines (piston engines) driving a generator directly. They compete with small industrial turbines and aeroderivatives for 0.5–20 MW blocks, mostly for data-center bridge and prime power, peaking and grid balancing. Plants are built from many identical gensets.

**Rating basis for every engine figure below:** electrical output at the generator terminals, with about a 5% tolerance (Wärtsilä: 25 °C air, 5% tolerance, without engine-driven pumps; Jenbacher: natural gas, +5% tolerance). Turbine figures elsewhere in the KB are ISO 15 °C and may be net (GE aero packages) or gross (Siemens/Omterra). Do not rank engines against turbines on headline figures without stating the basis. — course research note H1 §0, §6 item 14, 11/2026 [course-synthesis]

## At a glance

| Model / variant | MW (basis) | Hz / drive | Efficiency / heat rate | Combustion + NOx | Start to full load | Role | Source | Label |
|---|---|---|---|---|---|---|---|---|
| Wärtsilä 12V34SG | 5.840 MW at 50 Hz; 5.580 MW at 60 Hz (gen. terminals, 25 °C, ±5%) | 750 rpm (50 Hz) / 720 rpm (60 Hz), direct-coupled | 48.0% / 47.8%; 7,501 / 7,538 kJ/kWh | 4-stroke lean-burn, spark ignited; NOx basis 90 ppm @15% O₂, SCR generally needed in US | <2 min fast, <5 min regular; grid in 30 s | Peaking, balancing, data centers | Wärtsilä 34SG web page, downloaded 11/2026 | [OEM] |
| Wärtsilä 16V34SG | 7.830 MW / 7.491 MW | as above | 48.9% / 48.7%; 7,367 / 7,396 kJ/kWh | as above | as above | as above | Wärtsilä 34SG web page, 11/2026 | [OEM] |
| Wärtsilä 20V34SG | 9.795 MW / 9.388 MW | as above | 48.9% / 48.8%; 7,363 / 7,374 kJ/kWh | as above | as above | as above | Wärtsilä 34SG web page, 11/2026 | [OEM] |
| Wärtsilä 20V34SG Balancer (power-optimised, 20V only) | 10.777 MW / 10.368 MW | 750 / 720 rpm direct | 47.6% / 47.5%; 7,560 kJ/kWh | NOx basis 90 ppm @15% O₂ | same as 34SG | as above | Wärtsilä 34SG Balancer leaflet, 04/2022 | [OEM] |
| Wärtsilä 18V50SG (18V only) | 18.434 MW at 50 Hz; 18.875 MW at 60 Hz | 500 rpm (50 Hz) / 514 rpm (60 Hz) direct | 50.2% / 50.0%; 7,165 / 7,207 kJ/kWh | 4-stroke spark ignited; NOx basis 90 ppm | <2 min fast, <5 min regular; grid in 30 s | Large engine plants, data centers | Wärtsilä 50SG leaflet, 05/2022 (same on 2026 web page) | [OEM] |
| Wärtsilä 50SG (launch figures) | 18.8 MW (50 Hz) / 19.2 MW (60 Hz) | — | "better than 48%" | — | — | — | POWER magazine, 50SG launch article, pre-2020 (index only) | [OEM-old] |
| Bergen B36:45V20 AG1 | 11.2 MWe | 720 rpm (60 Hz) / 750 rpm (50 Hz) | no current datasheet; "up to 50%" is a 2018 family claim | — | not found | Data centers (Liberty Energy) | Powertrain International, 14 May 2026 | [trade-press] |
| Bergen B36:45V20 AG2 | 12.5 MWe | as above | — | — | not found | Data centers (Crusoe) | Piller news page, 2026 (index only) | [unverified] |
| Bergen B36:45 20-cyl gas genset (2022 booklet) | 11.340 MWe at 720 rpm/60 Hz; 11.830 MWe at 750 rpm/50 Hz | as stated | — | — | — | — | Bergen Engines booklet, 2022 (index only, download failed) | [unverified] |
| Bergen B36:45 12-cyl vee | about 7.2 MW (about 600 kW per cylinder) | — | — | — | — | — | Rolls-Royce archived genset page (index only) | [unverified] |
| Bergen B36:45 family (launch) | 3.5–12 MW | — | "up to 50%"; CHP total "over 95%" | — | — | — | Rolls-Royce press release, 29 Nov 2018 | [vendor-claim] |
| Jenbacher J620 (Type 6), best version | up to 3.509 MW at 50 Hz; up to 3.485 MW at 60 Hz (gen. terminals, natural gas, +5%) | V20, 1,500 rpm; 50 Hz direct, 60 Hz via gearbox | 45.8% (50 Hz); 45.5% (60 Hz) | Pre-chamber spark ignition | not stated | Small plants, CHP | Jenbacher J620 page ©2026; INNIO Type 6 sheet (SEDA Malaysia upload 04/2026) | [OEM] |
| Jenbacher J620 standard (50 Hz) | 3.349 MW; thermal 3.396 MW | as above | 44.8%; 8,036 kJ/kWh; total 90.3% in CHP | as above | — | as above | as above | [OEM] |
| Jenbacher J620 Fast Start | 3.114 MW (overview) vs 3.043 MW (table) | — | 43.3% | — | "Fast Start" version, time not stated | — | Jenbacher J620 page ©2026 | [unverified] |
| Jenbacher J920 FleXtra (Type 9) | 10.606 MW at 50 Hz; 9.542 MW at 60 Hz; thermal 10.300 MW | 20-cyl, 1,000 rpm (50 Hz); 2-stage turbocharging | up to 48.7% electrical; total about 94% (CHP+) | — | 2–5 min depending on version (5 min in 2020, 2 min on 2026 page) | Data centers, CHP | Jenbacher Type 9 page ©2026 | [OEM] |
| Jenbacher J920 FleXtra CHP+ (2020 brochure, 50 Hz) | 10.400 MW | — | 48.7%; 7,393 kJ/kWh | — | "5-minute engine start-up" | CHP | INNIO J920 FleXtra brochure, 2020 | [OEM] |
| Jenbacher J920 PowerPack | 10.380 MWel (50 Hz); 9.340 MWel (60 Hz) | — | 49.1% / 49.9% (different basis) | — | — | — | INNIO PowerPack brochure (index only) | [unverified] |
| Jenbacher J624 | 4.25 MW | — | — | — | — | Off-grid data center (OpenAI/Oracle Shackelford County) | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Caterpillar G3516 Fast Response | no rating in sources | high-speed gas genset | — | SCR at Monarch | about 7 s zero to full load (advertised) | Data-center prime/backup | POWER, 2 Mar 2026; TechRepublic, 3 Mar 2026 | [vendor-claim] |
| Caterpillar G3520K | no rating in sources | — | — | — | — | CCHP for data centers (Joule, Utah) | Microgrid Knowledge, 7 Aug 2025 | [trade-press] |
| mtu 20V4000 L64 (60 Hz) | 2.8 MW | — | — | — | full output in 45 s | Data centers | POWER, 2 Mar 2026 (OEM claim reported) | [vendor-claim] |
| Wärtsilä 31SG | no rating in sources | — | — | — | full output in 2.5 min | Data centers | POWER, 2 Mar 2026 (OEM claim reported) | [vendor-claim] |
| ERock gensets | 0.5 MW (21.9-litre V12) | — | — | — | — | Data centers (Anthropic, Meta deals) | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Cummins GTA38-G2 (black-start engine) | 965 bhp, natural gas | — | — | Miratech catalytic converter + air-fuel ratio controller | — | Black start of an LM6000 peaker (Orange Grove) | Orange Grove petition / SDAPCD permits, CEC TN 239305, 2021, p.52–53 | [permit] |

Course summaries: the 34SG range is "about 5.6 to 9.4 MW at 60 Hz, close to 49%"; the 50SG "almost 19 MW at about 50%"; J620 "about 3.5 MW" (also shown as ~3.4); J920 "about 10.6 MW, about 9.5 MW at 60 Hz"; the engine band on the market map is 3.5–19 MW per unit (also "about 3 to 19 MW"); priority engines sit in blocks of roughly 6 to 12 MW (34SG 5.6–9.4, B36:45 11.2–12.5). — course synthesis of the rows above [course-synthesis]

## Identity and variants

- **Name the exact model, cylinder count and version.** A "34SG" can be 12V, 16V or 20V (5.58–9.39 MW at 60 Hz). A 20V34SG Balancer is a different rating (10.368 MW at 60 Hz). A Bergen B36:45V20 is AG1 (11.2 MWe) or AG2 (12.5 MWe). — Wärtsilä 34SG page 11/2026; Balancer leaflet 04/2022; Powertrain International 05/2026 [OEM]
- **Wärtsilä 34SG lineage:** based on the Wärtsilä 32 engine, "with a track record from the mid-1990s"; more than 1,000 generating sets delivered. — Wärtsilä 34SG page, 11/2026 [OEM]
- **34SG uprates:** Wärtsilä sells a performance upgrade of "up to 20%" output within alternator limits and up to 1% efficiency, so an older 34SG may carry a different rating from the current table. — Wärtsilä upgrade leaflet, 2016 (index only) [unverified]
- **18V34SG** exists in older plants (Plains End, Colorado). No rating in the sources. — Wärtsilä reference brochure in EPA Region 6 permit record, about 2015 [OEM-old]
- **Balancer:** trades about 1.3 points of efficiency for about 10% more output (20V only). — Wärtsilä Balancer leaflet, 04/2022 [OEM]
- **Bergen B36:45:** Norwegian gas engine series. Rolls-Royce introduced it for power generation in the US at POWER-GEN, November 2018, at 3.5–12 MW, replacing the B35:40 (3.9–9.6 MW) with about 20% more output. — Rolls-Royce press release, 29 Nov 2018 [OEM-old]
- **Bergen ownership:** Rolls-Royce sold Bergen Engines to Langley Holdings (UK); completed 31 Dec 2021 (reported 4 Jan 2022), enterprise value €63 million. An earlier sale to a Russian buyer was blocked by Norway. Langley also owns Piller (UPS) and Marelli Motori (alternators), so Bergen data-center offers often bundle all three. — Rolls-Royce press release, 4 Jan 2022 (index only) [OEM]
- **Jenbacher naming:** Type 6 = J612/J616/J620/J624; Type 9 = J920 FleXtra. The VoltaGrid/Oracle order is "Jenbacher" with no model confirmed: do not call it J620. — INNIO Type 6 sheet 04/2026; POWER 15 Oct 2025 [OEM] [trade-press]
- **Caterpillar:** G3516 Fast Response (high-speed), G3520K (CCHP at Joule), G3520H (overhaul data). Solar Turbines (small gas turbines) is also a Caterpillar company; do not confuse the two product lines. — POWER 03/2026; Microgrid Knowledge 08/2025; course research note H4 §7 [trade-press]
- **Origin:** Wärtsilä (Finland), Bergen (Norway; UK owner), Jenbacher (Austria), Caterpillar (USA). None is a Chinese maker. Still confirm where each unit was packaged and where major components came from. — course research note H1 §8 [course-synthesis]

## Design and package

### How a gas engine works
- Four-stroke cycle: intake of a lean gas-air mix, compression, spark ignition (often in a small pre-chamber first), power stroke, exhaust. A turbocharger uses exhaust energy to push more fresh air in. — Wärtsilä 34SG page 11/2026; Jenbacher J620 page ©2026 [OEM]
- A gas turbine does the same four processes continuously in separate components; an engine does them intermittently in one cylinder, in thousands of separate pulses a minute. — NETL Gas Turbine Handbook ch. 1.1, c.2006, p.3–4 [gov]
- Wärtsilä 34SG: up to 20 cylinders, 340 mm bore, 400 mm stroke. 50SG: 18V, 500 mm bore, 580 mm stroke. J920: 20 cylinders, 1,000 rpm (50 Hz), 2-stage turbocharging, built as three modules (engine, generator, turbocharger). J620: V20, 1,500 rpm, pre-combustion chamber ignition. — Wärtsilä 34SG page 11/2026; 50SG leaflet 05/2022; Jenbacher pages ©2026 [OEM]

### Speed, poles and frequency
- The crankshaft turns the generator directly at generator speed, so medium-speed engines need no gearbox: 34SG 750 rpm (50 Hz) / 720 rpm (60 Hz); 50SG 500 / 514 rpm; Bergen 750 / 720 rpm. — Wärtsilä 34SG page 11/2026; 50SG leaflet 05/2022; Bergen booklet 2022 (index only) [OEM]
- rpm = 120 × f ÷ poles. So a 34SG generator has 8 poles at 750 rpm/50 Hz and 10 poles at 720 rpm/60 Hz; a 50SG has 12 poles at 500 rpm/50 Hz and 14 poles at 514 rpm/60 Hz; a J920 at 1,000 rpm/50 Hz has 6 poles; a J620 at 1,500 rpm has 4 poles. — derived from the formula and the rated speeds [general-practice]
- The J620 runs 1,500 rpm at both frequencies: direct at 50 Hz, through a gearbox at 60 Hz. — INNIO Type 6 sheet, 04/2026 [OEM]
- Engine and small-set generator voltages run 480 V–13.8 kV; package units of 10–60 MW usually 11–13.8 kV. — course research note H3 §3.2 [course-synthesis]

### Size and weight

| Unit | Transport size | Weight | Output | Source | Label |
|---|---|---|---|---|---|
| 20V34SG Balancer genset | 13.1 × 3.35 × 4.6 m | 136 t dry | ≈10 MW | Wärtsilä Balancer leaflet, 04/2022 | [OEM] |
| 18V50SG genset | 18.7 × 5.5 × 6.3 m | 377 t dry | ≈19 MW | Wärtsilä 50SG leaflet, 05/2022 | [OEM] |
| J620 genset (50 Hz) | 9.5 × 2.2 × 3.0 m | about 37 t | ≈3.5 MW | Jenbacher J620 page ©2026 | [OEM] |
| J920 FleXtra modules | engine 8.4 × 3.0 × 3.5 m; generator 4.0 × 3.0 × 3.2 m; turbocharger 3.2 × 3.8 × 5.8 m | 91 t + 45 t + 30 t | 10.4 MW (CHP+) | INNIO J920 brochure, 2020 | [OEM] |
| Comparison: Siemens SGT-700 turbine package | 18.8 × 4.6 × 4.0 m | about 170 t | 35 MW (gross) | Omterra OGT-700 page ©2026 | [OEM] |

- Tonnes per MW (derived, illustrative): 34SG ≈13, 50SG ≈20, SGT-700 ≈5. The 50SG weighs almost three times a 20V34SG for about twice the output: heavy-haul logistics. — derived from the rows above [illustrative]
- A 20 MW plant needs about six J620s, two J920s or one Titan 250. — INNIO Type 6 sheet 04/2026 / course research note H1 §5.4 [course-synthesis]
- Engine plants multiply foundations, exhaust stacks, cooling radiators and electrical connections: cost and site work a buyer will ask about. — course synthesis [course-synthesis]

## Performance details

### Starts and ramps
| Engine | Start / ramp figure | Source | Label |
|---|---|---|---|
| Wärtsilä 34SG and 50SG | Grid in 30 s; full load <2 min (fast start) or <5 min (regular); stop in 1 min; hot ramp >100% load per minute | Wärtsilä 34SG page 11/2026; 50SG leaflet 05/2022 | [OEM] |
| Wärtsilä 34SG | "No start cost, limitations nor degradation in number of starts" | Wärtsilä 34SG page 11/2026 | [vendor-claim] |
| Caterpillar G3516 Fast Response | "zero to full load in approximately seven seconds" | POWER 2 Mar 2026; TechRepublic 3 Mar 2026 | [vendor-claim] |
| mtu 20V4000 L64 (60 Hz) | full output of 2.8 MW in 45 s | POWER 2 Mar 2026 | [vendor-claim] |
| Jenbacher J920 FleXtra | 5 min (2020 brochure) vs "from the start in 2 minutes, depending on site conditions" (2026 page); use 2–5 min | INNIO 2020; Jenbacher page ©2026 | [OEM] |
| Wärtsilä 31SG | full output in 2.5 min | POWER 2 Mar 2026 | [vendor-claim] |
| AOGR view | "some engine configurations start from a full stop to full load in single-digit seconds" | AOGR (P. Gregg, HiVolt Energy), about Oct–Nov 2026 | [vendor-claim] |

### Part load and plant minimum load
- Minimum load 10% per unit and 1% per plant, because units are switched off one by one. — Wärtsilä 34SG page, 11/2026 [OEM]
- An engine plant keeps efficiency at part load by running fewer units near full load (illustration: load drops from 100% to 40%; of 12 units, 7 stop and 5 run at ~95%). A turbine plant usually turns all units down together; below roughly half load a DLE turbine's emissions climb and efficiency drops. — course illustration; SemiAnalysis 10 Sep 2026 on DLE floor [illustrative] [analyst]

### Heat, altitude and frequency
- Engine output stays flat with ambient temperature up to a design limit; turbines lose roughly 7% per +10 °C. — course research note H1 §5; UKERC 2016 p.28 for the turbine rule [course-synthesis] [independent]
- INNIO claims its VoltaGrid packs keep "full power and efficiency even at ambient temperatures up to 122F (50C)". — POWER, 2 Mar 2026 [vendor-claim]
- Hot or high sites usually need upgraded turbochargers and aftercoolers, which must be ordered and paid for up front. — AOGR, 2026 [trade-press]
- Frequency changes output: the J920 loses about 10% at 60 Hz (9.542 vs 10.606 MW); the 50SG gains slightly at 60 Hz (18.875 vs 18.434 MW); the 20V34SG drops from 9.795 MW (50 Hz) to 9.388 MW (60 Hz). — Jenbacher Type 9 page ©2026; Wärtsilä leaflets 2022 and page 2026 [OEM]
- Gas quality changes (methane number, heating value, Wobbe index) can force derating. — SemiAnalysis, 10 Sep 2026 [analyst]

### Load steps in island mode
- ISO 8528-5 transient class G3 (most industrial gensets meet G3): frequency limit −15%/+10% for gas engines vs ±7%/+10% for diesel; voltage −15%/+20%; frequency recovery ≤3 s, voltage recovery ≤4 s. Load acceptance is tested in steps sized by brake mean effective pressure (BMEP): "higher BMEP engines take smaller steps". Rejection is tested as 100% load in one step. — Kohler Power Systems Topics 143 (B. Wudtke), undated, citing ISO 8528-5:2022 [OEM]
- Caterpillar example (2,500 kVA diesel): steps 0–37%, 37–63%, 63–84%, 84–100%; typically 3–6 steps to full load. Non-ISO steps put the spec into class G4. — Caterpillar white paper, undated (index only) [unverified]
- So a lean-burn, high-BMEP gas engine takes a big block of load in more, smaller steps than a diesel, and its frequency dips further. That is one reason gas-engine island plants add batteries. — course synthesis of Kohler PST 143 [course-synthesis]
- AOGR (author from a recip-based power provider) says engines handle load transients "better than any gas generation technology compared here", because turbines must manage rotor thermal stress and compressor surge margin. — AOGR 2026 [vendor-claim]
- Spinning machines (engines and turbines) deliver 5–10× rated current into a fault; inverters about 1.2–2×. That lets relays clear faults. — SemiAnalysis, 10 Sep 2026 [analyst]

### Genset rating classes (ISO 8528-1)
| Class | Meaning | Source | Label |
|---|---|---|---|
| Standby | Variable load during outages; "typical standby operating time is 200 hours per year or less, with certain models capable of up to 500 hours" | Kohler PST 143, undated | [OEM] |
| Prime | Variable load, unlimited hours per year | Kohler PST 143 | [OEM] |
| Continuous | Constant load, unlimited hours, no overload ("use above the continuous rating is prohibited") | Kohler PST 143 | [OEM] |
Bridge and prime buyers need the prime or continuous rating at site conditions, never the standby number. Tier III/IV backup gensets are sized on unlimited-runtime capacity at site conditions (index-only Cummins/Uptime summaries; no derate percentage given). — Cummins PowerHour FAQ, Oct 2019 [OEM-old]

## Emissions and fuel

- **NOx:** Wärtsilä quotes engines on a 90 ppm @15% O₂ basis, so in the US they generally need an SCR in the exhaust. DLE turbines start at 9–25 ppm before any catalyst. — Wärtsilä Balancer leaflet 04/2022; 50SG leaflet 05/2022 [OEM]; course research note H1 §8 [course-synthesis]
- **Methane slip:** spark-ignited engines pass some unburned methane into the exhaust. GE claims engine methane slip is "almost 150 times that of a gas turbine" (TM2500 web page) and ~42% lower GHG (GWP20) for aeros vs high-speed engines at a 500 MW, 90% capacity-factor site (the % figure was in page graphics, index only). GWP20 magnifies methane. Engine makers dispute the size. — GE Vernova TM2500 page (undated, 2026); GE Vernova "Scaling power for AI", ©2026 [vendor-claim]
- Wärtsilä reports carbon usage effectiveness of 0.42–0.67 kg CO₂/kWh across all technologies, lowest for medium-speed engines and CCGT. — Wärtsilä "Power solutions for AI" study, 2026 [vendor-claim]
- Floating plants: Wärtsilä 4-stroke efficiency about 50% (estimate); CO₂ 578–695 g/kWh; Wärtsilä follows MARPOL Annex VI: NOx 7.7–14.4 g/kWh, or 2–3.4 g/kWh in ECAs; SOx 0.5% fuel sulphur (0.1% in ECAs); SCR/DeNOx added where land rules require. — CE Delft, floating power plants summary assessment, 2022, p.54–56 [independent]
- **Permits:** EPA guidance (2026) allows non-emergency use of reciprocating engines for data-center power, subject to the existing 100-hour annual limit for non-emergency operation (index only). — Columbia Sabin Center summary, 2026 [unverified]. A permit can assume a specific NOx (e.g. 2 ppm with SCR at xAI Memphis turbines); ask what the buyer's permit assumes. See [concepts/emissions](../concepts/emissions.md).
- **Water:** engine plants cool through closed-loop radiators and need very little process water, one reason they win some desert data-center sites. — Wärtsilä study 2026; SemiAnalysis 10 Sep 2026 [vendor-claim] [analyst]
- **Noise:** Wärtsilä cites 45–60 dBA limits at nearby homes; its 214 MW Texas engine plant models 40–45 dBA beyond the boundary. — Wärtsilä study, 2026 [vendor-claim]
- **Fuel supply:** about 0.2 MMcf/d of gas per MW (Energy Transfer: 150 MMcf/d to the Nexus Hubbard campus, "enough to run about 750 MW" of engines; the campus air permit covers 5,230 MW, about seven times the contracted gas). — SemiAnalysis, 10 Sep 2026 [analyst]
- Fuels seen: pipeline gas; trucked LNG (Mamuda Foods, Nigeria, 3 × J612 + 7 × J620 = 29.5 MW, commissioned 2020–2023); dual-fuel HFO/NG on floating plants. — INNIO Type 6 sheet 04/2026 [OEM]; CE Delft 2022 p.81 [independent]

## Maintenance and life

| Engine / item | Interval | Basis | Source | Label |
|---|---|---|---|---|
| Caterpillar large engines | top-end ~20,000 h; major ~80,000 h | operating hours, secondhand | SemiAnalysis (via course research note H5 §7) | [analyst] |
| Caterpillar G3520H | major overhaul 80,000 h; in-frame 40,000 h | trade press citing Cat (search snippets) | course research note H4 §7 | [unverified] |
| Jenbacher J620 | up to 60,000 h before first major overhaul | operating hours | Jenbacher J620 page ©2026 | [OEM] |
| Jenbacher (J920) | majors at 60,000–80,000 h | secondhand | course research note H5 §7 (SemiAnalysis) | [analyst] |
| Bergen B36:45 | up to 60,000 h before first major | secondhand | course research note H5 §7 | [analyst] |
| Wärtsilä 34SG | no public overhaul schedule (in non-public instruction manuals) | — | course research note H4 §7 | [course-synthesis] |
| Wärtsilä redesigned 20V34SG spark plugs | minimum 2,000 h, potential 4,000 h | operating hours | Power Engineering, 06/2004 | [unverified] |
| Wärtsilä pre-chamber check valves | cleaning every 1,000 h; redesign targets 4,000 h+ | operating hours | Power Engineering, 06/2004 | [unverified] |
| MAN engines | standby overhaul about every 5 years; base load about every 3 years | calendar | Power Engineering, 06/2004 | [unverified] |
| Comparison: LM-family aero | hot section ≈25,000 h; overhaul ≈50,000 h | fired hours | GE (course research note H5 §7) | [OEM] |

- Recip maintenance is scheduled mostly by operating hours. Wear also depends on starts, loading, fuel type, and oil and water quality. Peaking and standby units cost more per running hour (frequent starts, fast loading) but less per year. — Power Engineering, "Design and operational changes are reducing the cost of reciprocating engine maintenance", 06/2004 [unverified]
- Caterpillar says gas consumed (cubic metres or feet) is the best trigger for top-end and overhaul timing; landfill or digester gas shortens intervals. — trade press citing Cat (snippet) [unverified]
- Engine maintenance is frequent but predictable. With dozens of engines, units are serviced one at a time and the plant keeps running. A major on one of one or two big turbines takes a large block offline for weeks unless a lease engine is swapped in. — course synthesis; AOGR 2026 [course-synthesis]
- Records to request: running hours and starts per engine, oil analysis history, top-end and overhaul records, upgrade history (34SG uprate), fuel gas type (pipeline vs landfill/biogas). — course research note H4 §7 [course-synthesis]

## Fleet, market and value

- **Installed base:** 34SG >1,000 gensets; 50SG "more than 4,000 MW installed" (05/2022). — Wärtsilä 34SG page 11/2026; 50SG leaflet 05/2022 [OEM]
- **Orders:** Wärtsilä booked close to 800 MW of data-center orders in 2025 plus a 429 MW US utility order (24 × 50SG) in early 2026; about 3 GW of US data-center orders since spring 2025 (Reuters, Nov 2026). — Wärtsilä investor blog, 12–18 Feb 2026 [OEM]; Magica/Reuters, 9 Nov 2026 [trade-press]
- Rolls-Royce said power-generation sales to data centers grew almost 50% in 2024. — TechRepublic, 17 Dec 2025 [trade-press]
- **Capacity build-out:** Caterpillar lifting large recip output to nearly 3× 2024 levels; INNIO from ~3.5 GW/yr (2025) to ~10 GW/yr by 2030 (SemiAnalysis, 10 Sep 2026) [analyst]. Wärtsilä investing €140 million for +35% Vaasa engine capacity, online Q1 2028 (POWER, 2 Mar 2026; Wärtsilä investor call, 12 Feb 2026) [trade-press].
- SemiAnalysis counted 22 manufacturers with multi-hundred-MW off-grid data-center orders, up from 12 a year earlier; orders have shifted "drastically" toward recips because turbine first slots are "now past 2030". — SemiAnalysis, 10 Sep 2026 [analyst]
- **Lead times (2025–2026):** typically "a year or two", some faster (TechRepublic, 17 Dec 2025) [trade-press]; Wärtsilä cites about 8–10 months factory delivery (marketing, via search summary) [vendor-claim]; AOGR: high-speed engines "two to three years, or longer for medium-speed" (2026) [trade-press]; TechRepublic: "a month to a year or more" (3 Mar 2026) [trade-press]. These are different products and dates. Canonical home: [data/lead-times](../data/lead-times.md).
- **Price signals ($/kW, all secondary):** Thunder Said Energy rule of thumb $1,500/kW for a 5 MW recip; USP&E $900–1,500/kW installed with 8–14 month lead time [vendor-claim]; Power Engineering EPC sample about $1,100/kW; USP&E: installed cost 40–80% above engine price [vendor-claim]. Use only as "roughly $1,000–1,500/kW installed, varies widely". — course research note H2 §3 (search summaries, unverified) [unverified]. Canonical home: [data/prices](../data/prices.md).
- Illustrative all-in recip-engine power cost $125/MWh puts on-site power at about 5–13% of compute revenue. — Modo Energy, 10 Sep 2026 [analyst]
- Fuel cells cost "roughly double the installed capital cost per kilowatt" of engine capacity. — AOGR, 2026 [trade-press]

## Buyers and real projects

Canonical home for data-center projects: [cases/data-center-projects](../cases/data-center-projects.md).

| Project / buyer | Engines | Size, date | Source | Label |
|---|---|---|---|---|
| Liberty Energy (data centers) | 45 × Bergen B36:45V20 AG1, 11.2 MWe each, island-mode capable, Piller SHIELD | >500 MW; ordered May 2026 | Powertrain International, 14 May 2026 | [trade-press] |
| Crusoe (US) | Bergen B36:45V20 AG2, 12.5 MWe | "approximately 750 MW" agreement; one snippet says 27 units (only ~340 MW): count/scope unclear | Piller news page (index only) | [unverified] |
| East Coast AI data center | 36 × 11.2 MW Bergen engines | 400 MW | Piller news page (index only) | [unverified] |
| Oracle / VoltaGrid, Texas | INNIO Jenbacher (model not confirmed), ABB automation, firm gas from Energy Transfer | 2,300 MW; 92 power packs of 25 MW (INNIO's largest order); announced 15 Oct 2025; VoltaGrid also 1 GW+ BTM across Vantage campuses (Feb 2025) | POWER, 15 Oct 2025; POWER, 2 Mar 2026 | [trade-press] |
| OpenAI / Oracle, Shackelford County, Texas | "over five hundred 4.25 MW Jenbacher J624" | off-grid 1.4 GW (IT) | SemiAnalysis, 10 Sep 2026 | [analyst] |
| American Intelligence & Power "Monarch", West Virginia | Caterpillar G3516 Fast Response + BESS + SCR | 2 GW, deliveries from 2026, 2 GW by 2027, up to 6 GW more; 2,380-acre site; announced late Jan 2026 | TechRepublic 3 Mar 2026; POWER 2 Mar 2026 | [trade-press] |
| Joule Capital, Millard County, Utah | Caterpillar G3520K CCHP (dealer Wheeler) + 1.1 GWh grid-forming BESS | 4 GW; 4,000-acre campus; first capacity targeted 2026 | Microgrid Knowledge 7 Aug 2025; Data Center Frontier 2 Sep 2025 | [trade-press] |
| US investor-owned utility serving a data center | 24 × Wärtsilä 50SG | 429 MW (early 2026) | POWER 2 Mar 2026; Wärtsilä investor blog Feb 2026 | [trade-press] |
| Ohio data center | Wärtsilä 18V50SG | almost 300 MW planned | TechRepublic, 3 Mar 2026 | [trade-press] |
| Liberty / PowerBridge, West Texas | engines (type not stated) | 2 GW campus; >300 MW first phase Q4 2027 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Anthropic and Meta | ERock 0.5 MW gensets | 300–500 MW deals each | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Kentucky data center | 32 × 420 kW gensets | smaller on-site deal | TechRepublic, 3 Mar 2026 | [trade-press] |
| STEC Pearsall, Texas | 24 × 20V34SG | 203 MW, 2009; peaking and grid stability | Wärtsilä brochure in EPA Region 6 record, about 2015 | [OEM-old] |
| Plains End I & II, Colorado | 20 × 18V34SG + 14 × 20V34SG | 231 MW, 2001 and 2006 | same | [OEM-old] |
| Barrick Goldstrike, Nevada | 14 × 20V34SG | 116 MW, 2005 | same | [OEM-old] |
| Arun, Indonesia | 19 × 20V34SG | 184 MW | same | [OEM-old] |
| McArthur River Mine, Australia | 6 × 20V34SG | 53 MW | Wärtsilä 34SG page, 2026 | [OEM] |
| Mamuda Foods, Nigeria | 3 × J612 + 7 × J620, trucked LNG | 29.5 MW, 2020–2023 | INNIO Type 6 sheet, 04/2026 | [OEM] |
| Karpowership *Osman Khan* (floating) | 24 × 18.32 MW Wärtsilä engines + 30 MW steam turbines | 470 MW; dual-fuel HFO/NG; Ghana (Tema 2017–2019, 450 MW PPA, then Sekondi) | CE Delft 2022, p.81–82 | [independent] |
| Orange Grove Energy Center, California | Cummins GTA38-G2 965 bhp gas engine for black start of 2 × LM6000PC Sprint; testing limited to 0.5 h/day, 52 h/yr | operating since June 2010 | CEC TN 239305 (2021), p.52–53 | [permit] |

Summary of the 2026 engine wave: Liberty 45 × 11.2 MW; Crusoe ~750 MW Bergen; Wärtsilä ~800 MW in 2025; Caterpillar 2 GW (Monarch) and 4 GW (Joule); VoltaGrid 2.3 GW Jenbacher. — course synthesis [course-synthesis]

## Trader's checklist

1. **Exact model, cylinder count, version.** 12V/16V/20V34SG, 20V34SG Balancer, 18V50SG, B36:45V20 AG1 vs AG2, J620 standard vs Fast Start, J920 FleXtra. Different products, different outputs.
2. **60 Hz rating at the generator terminals, with tolerance (about ±5%) and ambient basis (Wärtsilä 25 °C).** Some models lose output at 60 Hz (J920 −10%); some gain (50SG).
3. **Upgrade history.** A 34SG may carry an uprate of up to 20%. Ask which rating the nameplate and the alternator support.
4. **Rating class.** For bridge or prime duty, get the prime or continuous rating at site conditions, never standby.
5. **SCR and battery scope.** Engines generally need an SCR in the US (90 ppm basis). Data-center buyers usually want batteries alongside (Liberty clients average ~50% battery power vs gas capacity). Is either in the offer?
6. **Per-engine records:** running hours, starts, oil analysis, top-end and overhaul records, fuel type. Many identical units means many logbooks.
7. **Bergen:** there is no current public datasheet; get the seller's datasheet for heat rate, start time, footprint and weight. Expect bundled Piller UPS and Marelli alternators.
8. **Hot or high site:** were high-ambient turbochargers and aftercoolers ordered? INNIO's 50 °C claim assumes the right options.
9. **Logistics:** a 50SG is 377 t (heavy haul); a 20V34SG Balancer 136 t. Count foundations, stacks and radiators.
10. **Origin:** packager and component origin, even though none of the OEMs is Chinese.
11. **Red flags:** a standby rating quoted for 24/7 use; 50 Hz output quoted for a 60 Hz buyer; "up to 50%" efficiency (family marketing) offered as a guarantee; unit counts that do not match the MW total.

## Conflicts and gaps

- **J920 start:** 5 min (2020 brochure) vs 2 min (2026 page). Use "2–5 min depending on version". — INNIO 2020 vs Jenbacher ©2026
- **J620 Fast Start:** 3,114 kW (overview line) vs 3,043 kW (table) on the same page. Unresolved.
- **J920 efficiency:** 48.7% headline vs 49.1% / 49.9% on the PowerPack brochure (different basis, index only). Trust 48.7% as the headline.
- **50SG:** 18.8/19.2 MW at >48% (pre-2020 launch article) vs 18.434/18.875 MW at 50.2/50.0% (2022 leaflet). Trust the 2022 leaflet.
- **Bergen Crusoe deal:** ~750 MW of AG2 at 12.5 MWe vs a 27-unit snippet (~340 MW). Unit count or scope unclear; flagged in the fact-check log.
- **Bergen efficiency:** "up to 50%" is a 2018 family-level marketing maximum, not a model figure.
- **Engine lead times** conflict across sources (8–10 months factory, a year or two, two to three years for high-speed, a month to a year): different products and dates.
- **Redundancy, land and lifecycle-cost claims** come from Wärtsilä or GE (see [concepts/technology-selection](../concepts/technology-selection.md)); no neutral study.
- **Gaps:** Bergen heat rate, start time, footprint and weight; Wärtsilä 34SG and Bergen overhaul intervals; Caterpillar G3516/G3520 ratings and efficiency; J620 start time; mtu ratings other than the 20V4000 L64 start claim; current public data on engine methane slip.

## Sources

- Wärtsilä, "Wärtsilä 34SG gas engine" web page, downloaded 11/2026.
- Wärtsilä, "Wärtsilä 34SG Balancer" product leaflet, 04/2022.
- Wärtsilä, "Wärtsilä 50SG" leaflet, 05/2022, and 50SG web page, 2026.
- Wärtsilä gas power plant reference brochure, in an EPA Region 6 permit record (STEC Red Gate), about 2015.
- Wärtsilä, 34SG upgrade leaflet, 2016 (index only).
- Wärtsilä, "Power solutions for AI" study, about 11/2026; Wärtsilä investor blog, "Highlights from the data centre theme call", 12–18 Feb 2026.
- Rolls-Royce press releases: B36:45 launch, 29 Nov 2018; sale of Bergen Engines, 4 Jan 2022 (index only).
- Bergen Engines 2022 booklet (index only); Rolls-Royce archived genset page (index only); Piller news pages, 2026 (index only).
- Powertrain International, "Bergen and Liberty Energy to Support Large-Scale Data Center", 14 May 2026.
- INNIO Jenbacher J620 page ©2026; INNIO Type 6 sheet (SEDA Malaysia upload, 04/2026); Jenbacher Type 9 J920 FleXtra page ©2026; INNIO J920 FleXtra brochure, 2020; INNIO PowerPack brochure (index only).
- POWER, "Engine Power Plants Surge as Data Centers Drive Unprecedented Demand", 2 Mar 2026; POWER, "Oracle Taps VoltaGrid for 2.3-GW Modular Gas Fleet", 15 Oct 2025; POWER, 50SG launch article, pre-2020 (index only).
- TechRepublic (D. Robb), "Inside the Gas Engine Strategy Powering AI's Next Wave", 3 Mar 2026; TechRepublic, 17 Dec 2025.
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026.
- The American Oil & Gas Reporter (P. Gregg, HiVolt Energy), "Project Specifics Determine Best Way to Generate Electricity", about Oct–Nov 2026.
- Microgrid Knowledge, 7 Aug 2025; Data Center Frontier, 2 Sep 2025 (Caterpillar–Joule).
- Kohler Energy, Power Systems Topics 143, "ISO 8528-5 and Generator Transient Performance", undated; Caterpillar transient-performance white paper, undated (index only); Cummins PowerHour FAQ, Oct 2019.
- GE Vernova, TM2500 web page (2026); GE Vernova, "Scaling power for AI: Choosing the right generation architecture", ©2026.
- Power Engineering, "Design and operational changes are reducing the cost of reciprocating engine maintenance", 06/2004.
- Modo Energy, "The $10-billion case for on-site gas at data centers", 10 Sep 2026; Magica/Reuters, 9 Nov 2026.
- CE Delft, summary assessment of floating power plants, 2022.
- CEC, Orange Grove Energy Project petition for minor amendments (TN 239305) with SDAPCD permits, 2021.
- NETL Gas Turbine Handbook ch. 1.1 (Soares), c.2006.
- Columbia Sabin Center EPA-guidance summary, 2026 (index only).
