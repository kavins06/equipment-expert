---
id: C1
title: "Powering data centers"
video_duration: "11:11"
type: course-lesson
---

# C1: Powering Data Centers

_Backup, bridge and prime power, N+1, fast load swings, start times, footprint and behind-the-meter: speak a data center buyer's language_

A developer calls. They need hundreds of megawatts for a new campus, and the utility says the grid connection is years away. That call now drives demand for the machines on the priority list.
By the end of this video you'll know the three jobs on-site power can do, and the questions a data center engineer will ask about any unit you offer.

## Waiting for the grid

_Sources: H5_datacenter §2 (POWER 15 Oct 2025: ERCOT delay 5–7 years; Wärtsilä 2026 study: 5–10% of capex, €1.1 bn per 12-month delay at 500 MW [OEM]); H2_market_value §1 (Modo Energy 10 Sep 2026: $9.7M to $20–25M per MW-year; Enverus via PGJ Sep 2026: 29.6 GW, ~88%)_

In West Texas, one campus for Oracle and Vantage was told its grid connection could take five to seven years.

For a data center, waiting is enormously expensive. Wärtsilä estimates that a one-year delay to a 500 megawatt site costs about 1.1 billion euros of lost revenue.

Meanwhile, on-site power may be only 5 to 10 percent of the cost of a fully fitted data center.

Public contracts put data center revenue at roughly 10 to 25 million dollars per megawatt each year. Against that, paying a premium for power that arrives this year is easy.

So developers build their own plants. Enverus expects about 30 gigawatts of behind-the-meter gas generation in the US through 2030, most of it for data centers.

**On screen:**

Map of Texas, data center campus in West Texas:
- Grid transmission line from a distant substation not yet connected: 5–7 years
- €1.1 bn lost per year of delay (500 MW site) · Wärtsilä estimate
- Donut chart, data center capital cost: on-site power 5–10%
- Contracted revenue: $10–25 M per MW-year
- 29.6 GW US behind-the-meter gas by 2030 (Enverus), ~88% data centers


## Behind the meter

_Sources: H5_datacenter §1 (SemiAnalysis 10 Sep 2026: meter boundary; islanded as an operating state; terms used loosely and interchangeably [ANALYST])_

The meter is the boundary. Everything on the utility's side is "front of the meter". The project's switchgear, batteries and generators are "behind the meter".

A behind-the-meter plant may export power to the grid, import a little, or run on its own.

When the breaker to the grid opens and the site runs on its own plant, that's called island mode.

Off-grid, islanded, co-located and microgrid are used loosely, often as if they meant the same thing. Ask the buyer exactly how the site connects.

Every design has to answer one question: what happens to the computers when a local generator trips?

**On screen:**

Single-line diagram: utility grid → meter → campus
- Grid side of the meter: front of the meter; campus side (switchgear, battery, two generators): behind the meter
- Power flow: import from grid, export, limited import
- Breaker at the meter open, grid side off, campus still powered: island mode
- Labels: off-grid, islanded, co-located, microgrid · used loosely
- Question: What happens when the local plant trips?


## Three jobs: backup, bridge, prime

_Sources: H5_datacenter §1 (three roles; SemiAnalysis: bridge-then-backup "the most popular approach", Colossus 1 example; ProEnergy: units become backup or are sold to the local utility); H2_market_value §6 (New APR Energy CEO: rentals run 2–5 years [MARKETING]; bridge fleets become used supply)_

On-site generation does one of three jobs. First, backup, also called standby: the grid feeds the site, and generators start only when the grid fails.

Second, bridge: generators run full-time until the utility connection arrives, then step down to backup, move to another site, or get sold.

Third, prime power: the plant is the main or only supply for the life of the site.

Bridge first, backup later, is the most popular approach right now. xAI's Colossus 1 campus in Memphis is one example.

The same machine can change jobs. Rental terms run two to five years, and today's bridge fleet becomes tomorrow's used-equipment supply.

**On screen:**

Timeline, 10-year axis, three jobs:
- Backup: grid runs full length; genset idle, runs only during outages
- Bridge: generator from year 0; grid arrives at year 4, generator removed · Colossus 1, Memphis
- Prime: generator runs the full 10 years; grid as backup, if any
- Bridge gensets move on to the used market · rental terms 2–5 years


## Standby is not prime

_Sources: H5_datacenter §1 (Kohler PST 143 citing ISO 8528: standby ≤200 h/yr typical, up to 500 on some models; prime unlimited hours variable load; continuous constant load, no overload [OEM]; Cummins PowerHour FAQ Oct 2019: Uptime Tier III concurrently maintainable, Tier IV fault tolerant [PRE-2020]; unlimited-runtime sizing [INDEX ONLY, taught qualitatively])_

Gensets carry rating classes defined by ISO 8528. Mix them up and you'll overpromise.

A standby rating covers outages on a varying load. Typical standby running is 200 hours a year or less, with some models allowed up to 500.

A prime rating allows unlimited hours on a varying load. A continuous rating allows unlimited hours at constant load, with no overload at all.

Data center designs often follow Uptime Institute tiers. Tier III means any part can be taken out for maintenance; Tier IV means no single fault interrupts power.

Backup units for those sites are sized on unlimited-runtime ratings. So when a seller quotes a standby number, ask for the prime or continuous rating at site conditions.

**On screen:**

Genset nameplate, ISO 8528-1 ratings:
- Standby (highest rating): typically ≤200 h/yr (some models 500)
- Prime: unlimited hours, variable load
- Continuous (lowest rating): unlimited hours, constant load, no overload
- Tier III: two parallel paths, one down for maintenance · concurrently maintainable
- Tier IV: a path survives a fault · fault tolerant
- For 24/7 use: Continuous/Prime OK; Standby flagged


## N+1 and unit size

_Sources: H5_datacenter §5 (WSP: up to 99.999% reliability wanted, typical plants 88–90% availability; Wärtsilä 2026 modelling 20–30% vs 85–95% [OEM]; GE Vernova ©2026: hundreds of units for 500 MW of 1–2 MW engines [OEM]; gap: no public N+2 rule)_

N is the number of units needed to carry the load. N plus 1 adds one spare. N plus 2 adds two, so one unit can be in maintenance while another fails.

In island mode there's no grid to lean on, so the spares must be on site. Some operators want 99.999 percent supply reliability, while a typical power plant offers 88 to 90 percent availability.

Unit size changes the arithmetic. With two big turbines, the spare is a whole big turbine. With a dozen small engines, the reserve is spread across the fleet.

Each side has its numbers. Wärtsilä claims engine plants need 20 to 30 percent extra capacity, against 85 to 95 for combined cycle. GE replies that hundreds of small units mean hundreds of maintenance events.

There's no published standard for the number of spares. Buyers size by reliability modelling, so expect them to ask for availability and outage records on every unit you offer.

**On screen:**

Redundancy diagram, N = load:
- Rows: N units, +1 spare, +2 spare
- N+2: one unit in maintenance, one tripped; load still fully covered
- Plant availability 88–90%; target up to 99.999%
- Layouts: 2 large turbines + 1 large spare vs 12 small engines + 2 small spares (spare size compared)
- OEM claim: Wärtsilä: engines need 20–30% extra; combined cycle 85–95%
- OEM claim: GE: hundreds of units = hundreds of maintenance events
- Reliability modelling


## AI loads swing

_Sources: H5_datacenter §3 (Choukse et al., arXiv 2508.14318, Aug 2025: swings of tens or hundreds of MW, ~2–3 Hz near shaft modes; SemiAnalysis 10 Sep 2026: Colossus 1 jitters 10–20 MW several times a second, 150 MW Megapacks [ANALYST]; The Register 8 May 2025: 150 MW batteries); H5 §12 (flywheels and synchronous condensers as alternatives)_

AI training is harder to power than an ordinary data center. Thousands of GPUs compute, pause to swap results, then compute again, all in lockstep.

So the site's load can drop and jump back within fractions of a second. At scale, those swings reach tens or hundreds of megawatts. A big grid barely notices; an island plant feels every one.

Researchers from NVIDIA and its partners flag swings around 2 to 3 hertz, close to the natural twisting frequencies of turbine-generator shafts.

At Colossus 1, analysts report jitters of 10 to 20 megawatts several times a second, wearing out shaft life. xAI added 150 megawatts of Tesla batteries.

So expect batteries, flywheels or synchronous condensers next to your unit, and expect the buyer's engineer to ask about torsional behaviour, not just megawatts.

**On screen:**

Oscilloscope traces of load:
- Conventional data center: flat, steady
- GPU racks: square wave, compute / exchange / compute; tens to hundreds of MW
- Big grid absorbs the swings; island plant hit by each step
- Turbine-generator shaft twisting: ~2–3 Hz, near shaft resonant modes
- Colossus 1: 10–20 MW jitters, several times a second; 150 MW Tesla batteries between load and turbine smooth the swings
- Mitigations: battery, flywheel, synchronous condenser


## Island duty: steps, starts and faults

_Sources: H5_datacenter §4 (Kohler PST 143: ISO 8528-5 G3 limits, gas −15%/+10%, recovery ≤3 s, high-BMEP engines take smaller steps [OEM]; SemiAnalysis: fault current 5–10× vs 1.2–2× [ANALYST]); H3_electrical §6.4 (S&S GTS-3200 ±4.5% transient at 100% block load); H5 §6.3 (POWER 2 Mar 2026: G3516 Fast Response ~7 s); H1_models §5.1 (34SG fast start under 2 min); H5 §6.1–6.2 (LM2500XPRESS 5 min; TM2500 under 10 min [OEM]); C_permits_case_studies §2.3 (Orange Grove black start)_

In island mode, the site's own machines must hold frequency when a big block of load switches on. Under ISO 8528-5 class G3, a gas genset may dip 15 percent and must recover within three seconds.

A lean-burn gas engine takes load in more, smaller steps than a diesel. One turbine packager quotes a 4.5 percent frequency swing for a full block of load.

Start times vary widely. Caterpillar quotes about seven seconds for its G3516 Fast Response, a Wärtsilä 34SG fast start takes under two minutes, and an LM2500XPRESS about five.

Spinning machines push five to ten times their rated current into a short circuit, while batteries manage about one to two times. That big current lets protection relays find and clear a fault.

And someone must restart the site after a total blackout, which is called black start. We'll see a real black-start LM6000 plant in E1.

**On screen:**

Island duty, frequency gauge at 60 Hz:
- Load step: ISO 8528-5 class G3, gas: −15% / +10%; ≤3 s recovery
- Load steps: diesel = few tall steps; lean-burn gas engine = more, shorter steps
- Turbine, packager example: ±4.5% for a 100% block load

| Start time | |
|---|---|
| Cat G3516 Fast Response | ≈7 s |
| Wärtsilä 34SG fast start | <2 min |
| LM2500XPRESS | ≈5 min |
| TM2500 | <10 min |

- Fault current: spinning machine 5–10× rated; inverter 1.2–2× (relay trips only on the spinning machine)
- Black start: one small engine first, then the turbines


## The machines you'll see

_Sources: H5_datacenter §8 (GE Vernova 24 Jul 2025: Crusoe 29 LM2500XPRESS, nearly 1 GW; Modern Power Systems 3 Nov 2025: Fermi 7 TM2500, 157.5 MW; Tom's Hardware 18 Sep 2025: Titan 350s at Southaven; Mississippi Free Press 10 Mar 2026: 41 permanent turbines; POWER 15 Oct 2025: VoltaGrid 2.3 GW Jenbacher; H1 Bergen: Liberty 45 × B36:45, 11.2 MWe); H5 §10 (phase and campus sizes)_

The same few models keep appearing. Crusoe ordered 29 LM2500XPRESS units, nearly a gigawatt, for the Stargate campus in Abilene, Texas.

Fermi America leased seven trailer-mounted TM2500s, 157.5 megawatts of nameplate, for its Texas campus.

xAI's plant in Southaven, Mississippi, uses Solar Titan 350s, and in March 2026 the state approved 41 permanent turbines there.

On the engine side, Oracle and VoltaGrid announced 2.3 gigawatts of Jenbacher engines, and Liberty Energy ordered 45 Bergen B36:45 gensets of 11.2 megawatts each.

Several of these sit on the priority list. Typical phases run 100 to 500 megawatts, and whole campuses reach one to four gigawatts.

**On screen:**

Project cards (US map):

| Project | Equipment | Size |
|---|---|---|
| Stargate, Abilene TX | 29 × LM2500XPRESS | ~1 GW |
| Fermi America, TX | 7 × TM2500 | 157.5 MW |
| xAI Southaven MS | Solar Titan 350s | 41 permanent turbines approved Mar 2026 |
| Oracle / VoltaGrid | Jenbacher | 2.3 GW |
| Liberty Energy | 45 × Bergen B36:45 | 11.2 MW each |

- Priority list models: TM2500, LM2500XPRESS, Titan 350, Bergen
- Phases 100–500 MW · campuses 1–4 GW


## Turbines or engines?

_Sources: H5_datacenter §6–7 (AOGR 2026; H1: 45–50% for large medium-speed engines; GE: LM-family engine swap 24–48 h; SemiAnalysis: DLE holds emissions only above roughly half load [ANALYST]; SemiAnalysis: turbine first slots past 2030 [ANALYST]; comparison sources are vendors); D_products §2.2 (LM6000 DLE GT turndown 50%)_

Buyers often weigh turbines against reciprocating engines. B7 covers engines in depth; here's how the trade-off sounds in a data center meeting.

Large engines reach about 45 to 50 percent efficiency, and they stay efficient at part load, because the plant simply switches units off one by one.

Turbines need far fewer units per megawatt, and an aero engine can be swapped in a day or two. But their DLE combustors hold emissions only above roughly half load.

Lead time has pushed many buyers toward engines; analysts say first slots for new turbines are now past 2030. That's exactly why a turbine available now commands a premium.

Almost every published comparison comes from Wärtsilä, GE or their allies. Teach the buyer the logic, and don't promise a winner.

**On screen:**

Balance, aero turbine vs engine gensets:
- Engines: 45–50% efficiency (large medium-speed); units switch off one by one at part load
- Turbines: fewer units per MW; engine swap in 24–48 h
- DLE emissions hold only above ~half load (floor band 0 to ~50% load)
- 2030+: first new turbine slots (analyst view) → used, available now
- Both sides: vendor data; scale balanced


## Gas supply and footprint

_Sources: H5_datacenter §11 (SemiAnalysis: firm vs interruptible; Energy Transfer contract 150 MMcf/d for ~750 MW ≈ 0.2 MMcf/d per MW [ANALYST]; Quantum VPLite 471,000 scf [PRE-2020]; [CALC] ~42 loads/day for 100 MW, illustrative); H5 §6.1 (GE Vernova 24 Jul 2025: one ~35 MW LM2500XPRESS ≈ 11 or 12 diesel gensets [OEM]); G_products_supplement §2.3 (TM2500 two trailers, 27.9 × 3.04 m); H5 §7 (land-use claims conflict, both OEM)_

No gas, no power. A big plant needs a pipeline with a firm transport contract. Interruptible gas can be cut off exactly when the pipe is busiest.

One real contract gives a handy rule: about 0.2 million cubic feet of gas a day for each megawatt.

Trucked gas can start a small plant. As a rough illustration, 100 megawatts would need about 42 compressed-gas trailer loads a day, so trucks can't feed a gigawatt. C3 covers fuel.

Space matters on a tight campus. A TM2500 travels on two trailers about 28 metres long, and GE says one 35 megawatt LM2500XPRESS replaces 11 or 12 diesel gensets.

Land-use claims conflict: Wärtsilä says turbine plants need more land once spares are counted, and GE says the opposite. Ask for the buyer's site plan instead.

**On screen:**

Gas supply and footprint:
- Pipeline gas: firm (steady flow) vs interruptible (flow stops)
- ≈0.2 MMcf/d per MW
- CNG by road for a 100 MW plant: ~42 trailer loads a day (illustrative); 1 GW: past 400 (flagged)
- TM2500 footprint: two trailers end to end, ≈28 m
- GE: one ~35 MW unit ≈ 11–12 diesel gensets (11 diesel gensets → one LM2500XPRESS)
- Land use: Wärtsilä vs GE conflict, each OEM claim; site plan ?


## What it means for a deal

_Sources: synthesis of scenes 1–10 (H5_datacenter §13 key takeaways; H2_market_value §1, §6)_

Now, what does this mean when a data center buyer calls?

First, ask which job the unit will do: backup, bridge or prime. Bridge buyers pay for speed and mobility, like trailer-mounted units. Prime buyers want efficiency, reliability and permits that last decades.

Second, quote the right rating. For gensets that means prime or continuous, and for turbines it means output at the buyer's site, never the brochure number alone. C5 shows how.

Third, be ready for island questions: block-load response, DLE turndown, black start, and the battery that will sit beside your unit.

Fourth, check the permit and the gas before you quote. A unit without low-emission combustion or catalysts has a smaller data center market.

That's the subject of the next video: emissions, and why the combustor can make or break a deal.

**On screen:**

Buyer request: 300 MW · bridge · Texas · 2027
- Which job? backup / bridge / prime
- Right rating: prime/continuous, site-rated MW
- Island questions: steps, turndown, black start, batteries
- Permit + gas: DLE/SCR? firm gas?
- Next: C2: Emissions


## Quick check

_Sources: scenes 3, 4, 5, 6_

Quick check. Try to answer each question before the answer appears.

Q: A seller lists a genset's standby rating. Why is that the wrong number for a bridge-power buyer?

A: Standby covers limited hours, typically 200 a year or less. Bridge power runs around the clock, so you need the prime or continuous rating.

Q: What does N plus 2 mean?

A: Two spare units beyond what the load needs, so one can be in maintenance while another fails.

Q: Why do AI training sites often put batteries beside their gas turbines?

A: GPU load swings by tens of megawatts in fractions of a second. Batteries absorb the swings that would otherwise stress the turbine shafts.

That's data center power. See you in the next video.
