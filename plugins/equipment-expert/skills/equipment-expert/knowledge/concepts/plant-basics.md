---
id: concepts/plant-basics
title: Plant basics - power, energy, capacity, plant types and buyer duty
type: concept
covers: [MW vs MWh, energy, capacity, capacity factor, nominal vs net vs site MW, prime movers, gas turbine vs recip vs steam turbine, unit size ladder, peaker, mid-merit, baseload, cogeneration, data center backup bridge prime, duty profiles, starts per year, multi-unit plants, part load, generator to grid, behind-the-meter, availability, reliability, forced outage rate, MTBF, starting reliability, floating power plants]
as_of: 2026-11
related: [concepts/gas-turbine-principles, concepts/cycles-and-steam-side, concepts/ratings-and-performance, concepts/data-center-power, concepts/technology-selection, concepts/electrical-basics, concepts/maintenance-and-life, cases/us-peaker-and-cc-plants, data/rules-of-thumb]
---

# Plant basics: power, energy, capacity, plant types and buyer duty

## Key facts

- **Power is a rate, energy is an amount.** 1 MW for 1 h = 1 MWh. A 200 MW plant at full power for 1 h makes 200 MWh; for 600 h, 120,000 MWh; for all 8,760 h of a year, 1,752,000 MWh [derived arithmetic].
- **Real peaker duty is small.** The California Energy Commission puts actual peaker use at about 600 h/yr with 200 starts (CEC figure from the Pastoria case, cited in Mariposa FDOC, BAAQMD, 11/2010, p.19) [permit]. 600 / 8,760 h is a capacity factor of about 7% [derived].
- **Legal baseload line in California:** capacity factor of 60% or more, equal to 5,256 h/yr (CA Title 20 §2900, cited in Mariposa FDOC, BAAQMD, 11/2010, p.19, p.82) [permit]. Mariposa caps each turbine at 5,200 h/yr and 300 starts so the plant stays a peaker [permit].
- **One plant has several MW numbers.** Mariposa (4 x GE LM6000PC Sprint): 200 MW nominal, 194 MW net at 59 °F (Mariposa FDOC, BAAQMD, 11/2010, p.6) [permit]. The same engine model is permitted at about 42 MW each at 5,175 ft (La Luz Title V application, NMED/PNM, 02/2022, p.4-5) [permit]. See [ratings-and-performance](ratings-and-performance.md).
- **Three prime movers turn a generator shaft:** gas turbine (continuous flow), reciprocating gas engine (pistons, intermittent strokes), steam turbine (steam from a boiler or HRSG). A gas turbine does intake, compression, combustion and expansion continuously in separate components; a recip does them in sequence in one cylinder (NETL Gas Turbine Handbook ch.1.1, c.2006, p.3-4) [gov].
- **Most fuel energy becomes heat, not electricity.** Mariposa: about 40 of 100 fuel energy units become electricity (40% gross efficiency, heat rate 8,591 Btu/kWh LHV at 59 °F; Mariposa FDOC, BAAQMD, 11/2010, p.87) [permit]; about 60 leave as exhaust heat [derived]. Capturing that heat is combined cycle or cogeneration; see [cycles-and-steam-side](cycles-and-steam-side.md).
- **Unit sizes span three orders of magnitude:** Jenbacher J620 about 3.3-3.5 MW; Wärtsilä 20V34SG 9,388 kW at 60 Hz; Solar Titan 130 16,530 kWe; TM2500 SAC 36.9 MW net ISO 60 Hz; LM6000PF+ about 57 MW; LMS100 112.9/115.8 MW (50/60 Hz); 7HA.03 430 MW; 9HA.02 571 MW (sources in the Figures table). Canonical ratings: [data/model-ratings](../data/model-ratings.md).
- **Data-center demand comes in big blocks:** named on-site projects cluster at 100-500 MW per phase and 1-4+ GW per campus (course research note H5 §10, compiling 2025-2026 project reports) [course-synthesis]. One 50 MW-class turbine is never the whole answer; buyers want several units plus spares (N+1).
- **Several small units give flexibility.** Mariposa load-follows from 25 MW to 200 MW; each turbine runs from 25 to 48.5 MW (Mariposa FDOC, BAAQMD, 11/2010, p.6) [permit]. Running one unit full beats two at half load: LM6000 heat rate is about 19% worse at 50% load (La Luz performance deck, NMED/PNM, 02/2022, p.60; Pico Staff Assessment, CEC, 03/2003, p.343) [permit].
- **Three buyer duties:** peakers (a few hundred h/yr, value fast starts and low price), mid-merit and baseload (thousands of h/yr, value efficiency), data centers (backup, bridge or prime). Definitions of backup/bridge/prime: SemiAnalysis, 09/2026 [analyst]; canonical home [data-center-power](data-center-power.md).
- **Real fleet duty (ORAP, 12 months to 01/2010):** LM2500 135 units averaging 5,014 h and 37 starts; LM6000 257 units averaging 2,945 h and 106 starts; LMS100 11 units averaging 1,308 h and 175 starts (GE LM6000 Engine Session deck, 2010, p.12) [OEM-old].
- **Permits allow far more than typical use:** 5,200 h/turbine at Mariposa; 6,400 h/yr for both units combined at Orange Grove (Orange Grove petition, CEC/SDAPCD, 08/2021, p.11-13); 8,760 h/yr with up to 1,000 starts and 1,000 shutdowns per turbine at La Luz to firm wind and solar (La Luz Title V application, NMED/PNM, 02/2022, p.85) [permit].
- **Generator to grid:** an LM6000 generator makes 13.8 kV, 60 Hz; a step-up transformer raises it to transmission voltage, 230 kV at Mariposa via a 0.7-mile line to PG&E's Kelso substation (Mariposa FDOC, BAAQMD, 11/2010, p.6, p.11) [permit]. Behind-the-meter means equipment on the project side of the utility meter (SemiAnalysis, 09/2026) [analyst].
- **Availability benchmarks:** NERC GADS 1996-2000 combined-cycle availability 90.96%; Pico projected 94-96% (Pico Staff Assessment, CEC, 03/2003, p.351, p.15) [permit]. "Typical power plants provide 88-90% availability" while some data-center operators want up to 99.999% supply reliability (WSP Q&A, about 2025) [independent].
- **Peaker forced outages come mostly from package and balance of plant, not the core engine.** 23 peaking LMS100s, 11/2015-10/2016: availability 95.7%, forced-outage factor 1.7%, service factor 12.3%, 4.5 service hours per start; forced-outage incidents 37% BOP, 33% package, 15% supercore (ORAP data in COMBINED CYCLE Journal No. 53, 2Q/2017, p.80-81) [trade-press].

## How it works

### Power, energy and capacity

- **Power** is how fast energy is delivered, like water flow from a tap. Unit ladder: 1,000 W = 1 kW; 1,000 kW = 1 MW; 1,000 MW = 1 GW.
- **Energy** is power multiplied by time, in MWh. Power contracts are often paid per MWh.
- **Capacity** is the most power a plant can deliver, in MW: the number on the offer sheet. Equipment is sold by MW of capacity.
- A buyer saying "we need 200 MW" talks capacity. A buyer saying "we need 1.5 million MWh a year" talks energy. The two are linked only through hours of running.

### Capacity factor

- Capacity factor = energy produced in a year / (capacity x 8,760 h).
- A 200 MW peaker running 600 h at full output: 120,000 MWh / 1,752,000 MWh, about 7% [derived].
- The 60% California baseload threshold is 0.60 x 8,760 = 5,256 h [permit, CA Title 20 §2900].
- Equivalent full-load hours, not calendar hours, set capacity factor. A unit running 1,000 h at half load has the energy of 500 full-load hours [general-practice].

### Which megawatts

| Number | What it means | Example |
|---|---|---|
| Nominal / nameplate | Marketing or permit headline size | Mariposa 200 MW |
| Gross | At the generator terminals | Mariposa 40% is a gross efficiency |
| Net | After the plant's own pumps, fans, controls (auxiliaries) | Mariposa 194 MW net at 59 °F |
| Net at HV side | Net after step-up transformer losses too | PROENERGY PE6000 48,972 kW per unit at the HV bushings (PROENERGY brochure, 01/2026) [OEM] |
| Site rating | At the buyer's temperature, altitude and humidity | La Luz LM6000PC Sprint about 42 MW at 5,175 ft |

Full treatment of bases and derates: [ratings-and-performance](ratings-and-performance.md).

### Prime movers

- **Gas turbine.** Burns fuel in a continuous flow, like a jet engine. Compressor, combustor and turbine on one or more shafts. See [gas-turbine-principles](gas-turbine-principles.md).
- **Reciprocating gas engine.** A large piston engine. Example: Wärtsilä 34SG, four-stroke spark-ignited lean-burn, 750 rpm (50 Hz) or 720 rpm (60 Hz) direct-coupled; 20V34SG 9,795 kW at 48.9% (50 Hz) and 9,388 kW at 48.8% (60 Hz) at generator terminals, 25 °C air (Wärtsilä 34SG product page, downloaded 11/2026) [OEM]. See [reciprocating-engines](../models/reciprocating-engines.md).
- **Steam turbine.** Driven by steam from a boiler (coal, nuclear) or from an HRSG (the steam half of a combined cycle). See [cycles-and-steam-side](cycles-and-steam-side.md).
- All three do one job: turn a generator shaft at a speed set by grid frequency. See [electrical-basics](electrical-basics.md).

### Plant types

| Type | What it is | Typical duty | Why |
|---|---|---|---|
| Simple-cycle peaker | Gas turbine(s) exhausting straight to the stack, usually with SCR + CO catalyst in the US | Few hundred h/yr; many starts | Fast start (no HRSG or steam turbine to warm up), low capex; efficiency penalty matters less at low hours (Mariposa FDOC, BAAQMD, 11/2010, p.10) [permit] |
| Combined cycle (CC) | GT + HRSG + steam turbine | Mid-merit and baseload, thousands of h/yr | Every efficiency point is fuel money |
| Cogeneration (CHP) | GT + HRSG making process steam or hot water | Industrial sites with year-round heat demand | Up to 84% of fuel energy used (EPA AP-42 §3.1, 04/2000, p.2) [gov] |
| Recip engine plant | Many medium- or high-speed gas engines | Peaking, balancing, data centers | Modular; minimum load 10% per unit and 1% per plant claimed (Wärtsilä 34SG page, 11/2026) [OEM] |
| Floating plant | Gas turbines or engines on a ship or barge | Fast-deployed or temporary power | Powerships are self-propelled with IMO numbers and must meet ship rules plus power-plant rules; powerbarges have no propulsion and usually follow land site permits; inside Emission Control Areas MARPOL Annex VI limits SOx, NOx and PM (engineering reference guide, supplied 11/2026) [general-practice] |

### Buyer duty types

- **Peaker.** Runs on hot afternoons or when wind and solar drop. Peaks come in summer late afternoons; peakers also help integrate renewables (Mariposa FDOC, BAAQMD, 11/2010, p.10-11) [permit]. Values fast starts and low purchase price.
- **Renewables-firming flexible plant.** La Luz is permitted for 1,000 starts/yr for morning and afternoon peaks and "quick start capability to support variable electrical output from wind and solar" (La Luz Title V application, NMED/PNM, 02/2022, p.85) [permit].
- **Mid-merit / two-shifting.** Modern two-shift CC plants run about 4,000 h/yr with about 200 hot and 50 cold starts, versus about 5 hot, 4 warm, 3 cold starts and 2 trips per year for 1990s CC plants (UKERC/ETI GT review, Davison, 09/2016, p.24) [independent].
- **Baseload.** Thousands of hours, steady load; combined cycle usually chosen.
- **Data center.** Backup (idle until the grid fails), bridge (runs full time until the grid arrives, then moves, sells or steps down to backup), prime (main supply for the life of the site). The same machine can move between roles over its life (SemiAnalysis, 09/2026) [analyst]. Canonical: [data-center-power](data-center-power.md).

### Multi-unit plants and part load

- A plant of several units starts them one at a time. Mariposa output as units come on: 25 -> 48.5 -> 97 -> 145 -> 194 MW (course synthesis from Mariposa FDOC figures) [course-synthesis].
- Gas turbines burn fuel least efficiently at part load. La Luz LM6000PC Sprint at 59 °F: 8,488 Btu/kWh at 100%, 8,964 at 75%, 10,094 at 50% load (La Luz performance deck, NMED/PNM, 02/2022, p.60) [permit]. Detail: [ratings-and-performance](ratings-and-performance.md#part-load).
- Operators prefer one fully loaded unit to two at half load (Pico Staff Assessment, CEC, 03/2003, p.343) [permit].
- A spare unit so one can be in maintenance is N+1. N+2 adds a second spare. See [data-center-power](data-center-power.md).

### From the generator to the customer

- Generator output is medium voltage (13.8 kV, i.e. 13,800 V, on an LM6000, 60 Hz; GE–Empresa Eléctrica Nueva Esperanza contract, SEC Exhibit 10.11, 09/2008, Att. 1) [OEM-old].
- A step-up transformer (GSU) raises it to transmission voltage for low-loss transport: 13.8 kV -> 230 kV (230,000 V) at Mariposa [permit].
- The utility or market pays for energy (MWh) and capacity (MW).
- A data center may take power on its own side of the meter (behind-the-meter). The meter is the boundary: utility side is "front of the meter"; switchgear, batteries and generators on the project side are "behind the meter" (SemiAnalysis, 09/2026) [analyst]. Electrical chain: [generators-switchgear-gsu](generators-switchgear-gsu.md).

### Reliability and availability metrics

Standard definitions (IEEE 762, as used in GE for DOE/NETL, NGGT Systems Study, 12/2001, p.37-38) [gov]:

| Metric | Formula |
|---|---|
| Availability | available hours / period hours |
| Reliability | 1 - forced outage hours / period hours |
| Forced outage rate per million fired hours (FR/MFH) | (forced outage trips / unit service fired hours) x 1,000,000 |
| Mean time between failures (MTBF) | fired hours / trips from an operating state |
| Starting reliability | successful (synchronized) starts / start attempts x 100% |

- Availability counts planned and forced outages; reliability means being available when called (Pico Staff Assessment, CEC, 03/2003, p.348) [permit].
- A two-train plant has inherent redundancy: a failure in one train leaves the other running (Pico Staff Assessment, CEC, 03/2003, p.349) [permit].
- Tracked over time, these metrics show whether a unit or fleet is becoming more or less dependable (engineering reference guide, supplied 11/2026) [general-practice].

## Figures

### Energy and hours

| Quantity | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Hours in a year | 8,760 h | calendar | n/a | arithmetic | [general-practice] |
| Actual peaker use | ~600 h/yr, 200 starts | CEC statistic (Pastoria case) | cited 11/2010 | Mariposa FDOC, BAAQMD, p.19 | [permit] |
| Peaker capacity factor | ~7% | 600 / 8,760 | derived | course arithmetic | [course-synthesis] |
| CA baseload threshold | 60% CF = 5,256 h | CA Title 20 §2900 | cited 11/2010 | Mariposa FDOC, BAAQMD, p.19, p.82 | [permit] |
| Mariposa permitted hours | 5,200 h/yr and 300 starts per turbine; 16,900 h/yr all four; up to 12 starts/shutdowns per day | permit | 11/2010 | Mariposa FDOC, BAAQMD, p.19, p.96 | [permit] |
| Mariposa 16,900 h split | 16,900/4 = 4,225 h = 4,000 steady + 150 startup + 75 shutdown | permit basis | 11/2010 | Mariposa FDOC, BAAQMD, p.35, p.111 | [permit] |
| Orange Grove hours | both units combined ≤6,400 h/yr | permit | 08/2021 | Orange Grove petition (SDAPCD PTO), CEC, p.11-13 | [permit] |
| La Luz hours | 8,760 h/yr per turbine incl. up to 1,000 starts + 1,000 shutdowns; calc basis 6,760 h steady + 1,000 h startup + 1,000 h shutdown | permit application | 02/2022 | La Luz Title V application, NMED/PNM, p.36, p.85 | [permit] |
| 200 MW x 600 h | 120,000 MWh | full load | derived | arithmetic | [course-synthesis] |
| 200 MW x 8,760 h | 1,752,000 MWh | full load all year | derived | arithmetic | [course-synthesis] |

### Example plant: Mariposa (reference peaker)

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| Equipment | 4 x GE LM6000PC Sprint, simple cycle, each 50 MW nominal, 481 MMBtu/hr HHV max | 11/2010 | Mariposa FDOC, BAAQMD, p.22 | [permit] |
| Plant size | 200 MW nominal; 194 MW net at 59 °F | 11/2010 | Mariposa FDOC, BAAQMD, p.6 | [permit] |
| Operating range | 25-200 MW plant; 25-48.5 MW per turbine | 11/2010 | Mariposa FDOC, BAAQMD, p.6 | [permit] |
| Efficiency | 40% gross; 8,591 Btu/kWh LHV at 59 °F (Table 1 gives 8,566 Btu/kWh at 59 °F with evaporative cooling) | 11/2010 | Mariposa FDOC, BAAQMD, p.87, p.13 | [permit] |
| Grid connection | 0.7-mile 230 kV line to PG&E Kelso substation; 4-inch, 580-ft gas lateral to PG&E Line 2 | 11/2010 | Mariposa FDOC, BAAQMD, p.11 | [permit] |
| Capital cost | $185 M | 10/2010 | Mariposa response to comments (applicant), CEC docket 09-AFC-3, p.3 | [permit] |

Full plant case: [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md).

### Unit size ladder (headline ratings; canonical values in model files)

| Machine | Rating | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Jenbacher J620 | about 3.3-3.5 MW | genset, varies by version | ©2026 | Jenbacher J620 page / Type 6 sheet | [OEM] |
| Wärtsilä 20V34SG | 9,388 kW (60 Hz), 9,795 kW (50 Hz) | generator terminals, 25 °C air | downloaded 11/2026 | Wärtsilä 34SG page | [OEM] |
| Solar Titan 130 | 16,530 kWe | ISO genset | undated (index only) | Solar power-generation page | [unverified] |
| GE TM2500 SAC | 36.9 MW (60 Hz), 34.6 MW (50 Hz) | net, ISO | 09/2025 | GE Vernova TM2500 factsheet GEA35745 | [OEM] |
| GE LM6000PF+ | ~57 MW (57.0/56.9 MW DLE Sprint) | net, ISO | 10/2025 | GE Vernova Gas Power catalog GEA35421, p.57, p.77 | [OEM] |
| GE LMS100 PA+ | 112.9 / 115.8 MW (50/60 Hz) | net, ISO | 09/2025 | GE Vernova LMS100 factsheet GEA35742 | [OEM] |
| GE 7HA.03 | 430 MW | SC net, ISO, 60 Hz | 10/2025 | GE Vernova Gas Power catalog, p.75 | [OEM] |
| GE 9HA.02 | 571 MW | SC net, ISO, 50 Hz | 10/2025 | GE Vernova Gas Power catalog, p.75 | [OEM] |
| Microturbine | from about 50 kW | historical size floor | c.2006 | NETL Gas Turbine Handbook ch.1.1, p.11 | [gov] |
| Data-center phase | 100-500 MW per phase; 1-4+ GW per campus | named projects | 2025-2026 | course research note H5 §10 | [course-synthesis] |

Rounded for comparison: ~3.4, ~9.4, ~16.5, ~37, ~57, ~116, 430 and 571 MW (J620, 20V34SG, Titan 130, TM2500, LM6000PF+, LMS100, 7HA.03, 9HA.02) [course-synthesis].
| Off-grid data-center demand | 50-400 MW size range "high demand" | vendor view | 02/2026 | Wärtsilä data-centre theme call | [OEM] |

### Fleet operating profiles

| Fleet | Units | Avg hours/yr | Avg starts/yr | Period | Source | Label |
|---|---|---|---|---|---|---|
| LM2500 | 135 | 5,014 | 37 | 12 months to 01/2010 | GE LM6000 Engine Session deck (ORAP), 2010, p.12 | [OEM-old] |
| LM6000 | 257 | 2,945 | 106 | same | same | [OEM-old] |
| LMS100 | 11 | 1,308 | 175 | same | same | [OEM-old] |
| 23 peaking LMS100s | 23 | service factor 12.3%; 4.5 service h per start | n/a | 11/2015-10/2016 | ORAP via COMBINED CYCLE Journal No. 53, 2Q/2017, p.80-81 | [trade-press] |
| Two-shift CC (modern) | n/a | ~4,000 | ~200 hot + 50 cold | 2016 | UKERC/ETI GT review, 09/2016, p.24 | [independent] |
| 1990s CC | n/a | n/a | ~5 hot, 4 warm, 3 cold + 2 trips | 2016 (historical) | UKERC/ETI GT review, 09/2016, p.24 | [independent] |
| APS LM6000 peakers | n/a | starts +40% after Q4 2016; 831 events since 10/2016 caused failed starts or lost generation | n/a | to 2024 | COMBINED CYCLE Journal No. 81, 2025, p.38 | [trade-press] |

### Availability and reliability

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| NERC GADS CC availability | 90.96% | 1996-2000 | Pico Staff Assessment, CEC, 03/2003, p.351 | [permit] |
| Pico projected availability | 94-96% | 03/2003 | Pico Staff Assessment, CEC, p.15 | [permit] |
| Typical power plant availability vs data-center requirement | 88-90% vs up to 99.999% supply reliability | about 2025 | WSP Q&A (A. Benson) | [independent] |
| 23 peaking LMS100s | availability 95.7%; forced-outage factor 1.7%; maintenance-outage factor 0.3%; planned-outage factor 2.2% | 11/2015-10/2016 | ORAP via CCJ No. 53, 2Q/2017, p.80-81 | [trade-press] |
| LMS100 forced-outage incidents by subsystem | BOP 37%, package 33%, supercore 15%, LPC 10%, generator 4%, power turbine 1% | same | same | [trade-press] |
| LMS100 forced-outage hours by subsystem | package 41%, station 31%, LPC 17%, supercore 10%, generator 1% | same | same | [trade-press] |
| Top single cause | hot SCR: 66 incidents, mostly at three sites; LPC: most hours (917 h), about half from VBV trips | same | same | [trade-press] |
| LM6000 starting reliability | P50 100%, P10 99% (LMS100, LM6000, LM2500) | 12 months to 01/2010 | GE LM6000 Engine Session deck (ORAP), 2010, p.7 | [OEM-old] |
| APS peaker top-5 common causes | vibration monitoring system, package instrumentation, ammonia system, gas regulating station, power-block gas delivery | 2024 | CCJ No. 81, 2025, p.39 | [trade-press] |

## What it means for a deal

- **Keep units straight.** Equipment is priced per MW (or $/kW); revenue may be per MWh. Never mix MW and MWh in a conversation.
- **Ask how many hours a year the units will run, and how many starts.** A peaker (hundreds of hours, hundreds of starts), a bridge plant (near 8,760 h) and a baseload plant want different machines and wear differently. Starts drive aero life-limited parts; hours drive hot-section intervals. See [maintenance-and-life](maintenance-and-life.md).
- **Ask which MW the sheet quotes:** nominal, gross, net, net at HV side, or site. The gap is often several MW per unit (Mariposa: 200 nominal vs 194 net at 59 °F).
- **Count units, not just MW.** A data-center phase of 100-500 MW needs several units plus N+1 spares. Several mid-size units also give a wide load range and good part-load economics.
- **Permit hours are a ceiling, not a duty.** A peaker permitted for 5,200 h may have run 600 h. Ask for actual hours and starts per year; see [records-and-inspections](records-and-inspections.md).
- **Peaker reliability problems sit in the package and balance of plant.** Diligence on a used package must cover controls, instrumentation, SCR/ammonia, gas regulation and vibration monitoring, not only the engine (ORAP LMS100 data, 2015-2016).

## Traps and red flags

- "200 MW plant" quoted to a data center as if it were 200 MW at their site on their hottest day. Nominal is not net, and net at 59 °F is not hot-day net.
- Energy figures (MWh/yr) quoted without the hours assumption.
- Capacity factor confused with availability. A peaker can be 95% available and run at 7% capacity factor.
- Permit hour caps read as proof of light use. Mariposa's cap is 5,200 h but typical peaker use is about 600 h.
- A combined-cycle "MW" headline that includes duct firing (Pico 147 MW fired vs 122 MW unfired; see [cycles-and-steam-side](cycles-and-steam-side.md)).
- Standby genset ratings offered for prime or continuous duty. Standby is "typically 200 hours per year or less" (Kohler, citing ISO 8528, undated) [OEM]; see [data-center-power](data-center-power.md).

## Questions to ask

1. What MW is this: nominal, gross at terminals, net of auxiliaries, or net at the HV side of the GSU? At what ambient, elevation and humidity?
2. How many operating hours and starts per year has each unit run, year by year? How many trips?
3. What duty will the buyer run: peaking, bridge, prime or baseload? How many starts per day?
4. How many units does the buyer need at their design day, including N+1?
5. What is the plant's permitted hours and starts cap, and what did it actually run?
6. What are the unit's availability, forced-outage and starting-reliability records (ORAP or equivalent)?

## Conflicts and gaps

- **Peaker hours statistic is old.** The "600 h/yr, 200 starts" CEC figure comes from the Pastoria case and was cited in 2010. Use it as an order of magnitude, not a current statistic.
- **Mariposa heat rate:** 8,591 Btu/kWh LHV (FDOC p.87) vs 8,566 Btu/kWh at 59 °F with evaporative cooling (FDOC Table 1, p.13). Both from the same permit; different conditions or tables. Quote with page.
- **Mariposa hours:** 4 x 5,200 = 20,800 h exceeds the 16,900 h combined cap. This is intentional flexibility in the permit, not an error.
- **Typical availability:** WSP "88-90%" vs AOGR "low-to-mid 90% range" for turbines (AOGR, ~10-11/2026, vendor-adjacent) vs NERC 1996-2000 CC 90.96%. Different scopes (plant vs turbine) and dates. Quote with source.
- **Gap:** inputs give no current (post-2020) fleet-wide capacity-factor statistics for US peakers.

## Sources

- BAAQMD, Mariposa Energy Project Final Determination of Compliance, Application 20737, 11/2010.
- Mariposa Energy LLC, Response to public comments on the PDOC, CEC docket 09-AFC-3, 10/2010.
- California Energy Commission, Pico Power Project Staff Assessment (02-AFC-3), 03/2003.
- Orange Grove Energy, Petition for Minor Amendments (08-AFC-04C) with SDAPCD permits, CEC, 08/2021.
- PNM / Trinity Consultants, La Luz Energy Center Title V renewal application (P-263), NMED, 02/2022.
- NETL/DOE Gas Turbine Handbook ch.1.1 (Soares), c.2006.
- GE Power Systems for DOE/NETL, Next Generation Gas Turbine Systems Study, 12/2001.
- UKERC/ETI, J. Davison, A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas, 09/2016.
- EPA AP-42 §3.1 Stationary Gas Turbines, 04/2000.
- GE, LM6000 Engine Session customer deck, 2010.
- GE–Empresa Eléctrica Nueva Esperanza equipment contract, SEC Exhibit 10.11, 09/2008.
- GE Vernova Gas Power catalog GEA35421, 10/2025; TM2500 factsheet GEA35745, 09/2025; LMS100 factsheet GEA35742, 09/2025.
- Wärtsilä 34SG product page, downloaded 11/2026; Wärtsilä data-centre theme call, 02/2026.
- INNIO Jenbacher J620 page and Type 6 sheet, 2026.
- Solar Turbines power-generation ratings page (index only, undated).
- PROENERGY turnkey brochure, 01/2026.
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 09/2026.
- WSP, "Engineering near-perfect uptime for the next generation of data centers", about 2025.
- Kohler, ISO 8528-5 and Generator Transient Performance, undated.
- COMBINED CYCLE Journal No. 53 (2Q/2017) and No. 81 (2025).
- Engineering reference guide on GT thermodynamic cycles and AC power generation (educational, supplied 11/2026; not fact-checked).
