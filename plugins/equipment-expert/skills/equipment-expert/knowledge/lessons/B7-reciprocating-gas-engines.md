---
id: B7
title: "Reciprocating gas engines"
video_duration: "10:05"
type: course-lesson
---

# B7: Reciprocating Gas Engines

_Wärtsilä 34SG and 50SG, Bergen B36:45 and Jenbacher: how big gas engines work, and when they beat turbines for data centers_

Some of the biggest data center power orders of 2026 went not to turbines but to engines: giant versions of the piston engine in a car.
By the end of this video you'll know how these engines work, the models on the priority list, and when an engine beats a turbine, and when it doesn't.

## 45 engines for one campus

_Sources: H1_models §5.3 (Powertrain International, 14 May 2026: Liberty Energy 45 × B36:45V20 AG1, 11.2 MWe, >500 MW; Crusoe ~750 MW, index only, unit count unclear); H5_datacenter §8 (Wärtsilä ~800 MW in 2025; Monarch 2 GW G3516; Joule 4 GW G3520K)_

In May 2026, Liberty Energy ordered 45 Bergen engines of 11.2 megawatts each, more than 500 megawatts in total, to power data centers.

Crusoe signed an agreement for about 750 megawatts of Bergen engines, and Wärtsilä booked about 800 megawatts of data center orders in 2025.

Caterpillar is supplying 2 gigawatts of engines to one West Virginia campus, and 4 gigawatts to another in Utah.

So why would a data center buy hundreds of engines instead of a few turbines? Start with how an engine works.

**On screen:**

Diagram: data center campus with 45 gensets (5 rows × 9).
- 45 × 11.2 MWe = 500+ MW · Liberty Energy + Bergen, May 2026
- Crusoe: ≈750 MW of Bergen engines (agreement)
- Wärtsilä: ≈800 MW of data center orders in 2025
- Caterpillar: 2 GW of G3516 for Monarch, WV
- 4 GW of G3520K for Joule, Utah
- Question: Why not turbines?


## How a big gas engine works

_Sources: H1_models §5.1 (Wärtsilä 34SG: four-stroke, spark-ignited, lean-burn; 340 mm bore, 400 mm stroke; 750/720 rpm, direct-coupled), §5.4 (Jenbacher pre-combustion chamber ignition)_

A gas engine is a piston engine. Each cylinder draws in a lean mix of gas and air.

The piston squeezes it, a spark lights it, often in a small pre-chamber first, and the burning gas drives the piston down. That's the power stroke.

The exhaust is pushed out through a turbocharger, which uses its energy to force more fresh air in.

A Wärtsilä 34SG has up to 20 cylinders, each 34 centimetres across. The crankshaft turns the generator directly, at 720 rpm for 60 hertz or 750 for 50.

A turbine burns continuously; an engine burns in thousands of separate pulses a minute. That difference explains most of what follows.

**On screen:**

Diagram: four-stroke gas engine cylinder.
- Intake (air-gas mix) → compression (pre-chamber, spark) → power → exhaust → turbocharger returns fresh air to intake
- 20 cylinders in a V, crankshaft direct-coupled to the generator: 720 rpm = 60 Hz · 750 rpm = 50 Hz
- Turbine: continuous flow vs engine: pulsed combustion


## The engines on the priority list

_Sources: H1_models §5.1–5.6 (Wärtsilä 34SG page and Balancer leaflet 04/2022; 50SG leaflet 05/2022; Bergen: Powertrain Intl 2026, Rolls-Royce release 4 Jan 2022; Jenbacher J620 and Type 9 pages ©2026)_

Wärtsilä's 34SG, from Finland, comes in 12, 16 and 20 cylinders: about 5.6 to 9.4 megawatts at 60 hertz, at close to 49 percent efficiency. A power-optimised Balancer version gives about 10 percent more output.

Its big brother, the 50SG, makes almost 19 megawatts per unit, at about 50 percent.

Bergen's B36:45, built in Norway, comes as a 20-cylinder set of 11.2 or 12.5 megawatts, depending on the version. We found no current public datasheet, so ask the seller for one.

Jenbacher, from Austria, makes the J620 at about 3.5 megawatts and the J920 at about 10.6, though the J920 drops to about 9.5 at 60 hertz.

Bergen is now owned by Langley, which also owns a UPS maker and an alternator maker. That's why Bergen's data center offers often bundle all three.

**On screen:**

Bar chart, engine models (MW per unit, 60 Hz where available):

| Model | MW |
|---|---|
| Wärtsilä 12V34SG | 5.6 |
| Wärtsilä 16V | 7.5 |
| Wärtsilä 20V | 9.4 |
| Wärtsilä 20V Balancer | 10.4 |
| Wärtsilä 18V50SG | 18.9 |
| Bergen B36:45V20 AG1 | 11.2 |
| Bergen B36:45V20 AG2 | 12.5 |
| Jenbacher J620 | ≈3.5 |
| Jenbacher J920 | 10.6 at 50 Hz / 9.5 at 60 Hz |
- Origin labels: Finland / Norway-UK / Austria
- Bergen: datasheet not public
- Bergen: owned by Langley (UK) since end-2021, with Piller (UPS) and Marelli (alternators)


## Efficiency and hot days

_Sources: H1_models §5 intro (engines 45–50% vs 33–40% small turbines; little output loss in heat up to a point); H5_datacenter §6.3 (INNIO claim; AOGR: high-ambient options), §7 table (turbine derate ≈ −7% per +10 °C, citing A_fundamentals)_

The first advantage is efficiency. Large gas engines turn about 45 to 50 percent of the fuel into electricity in simple cycle, against about 33 to 40 for small turbines.

The second is heat. A turbine loses roughly 7 percent of its output for every 10 °C rise in air temperature. An engine holds its rating up to a design limit.

INNIO claims its engines keep full power up to 50 °C. That's a vendor claim, and engines for hot or high sites usually need upgraded turbochargers and coolers, ordered and paid for up front.

For a buyer who runs around the clock, those efficiency points add up to a lot of fuel money every year.

**On screen:**

- Efficiency: gas engines 45–50% vs small turbines 33–40%
- Ambient 15 °C → 40 °C: turbine output falls ≈ −7% per +10 °C (turbines, rule of thumb); engine output flat up to its design limit
- INNIO: full power up to 50 °C (claim); high-ambient turbo / aftercooler option: must be ordered
- Same MWh delivered: engine uses less fuel than turbine


## Starts, steps and batteries

_Sources: H1_models §5.1 (Wärtsilä 34SG start figures; "no start cost" OEM claim); H5_datacenter §6.3 (POWER 2 Mar 2026: G3516 ~7 s), §4 (Kohler PST 143 citing ISO 8528-5: gas engine G3 limits −15%/+10%; higher BMEP engines take smaller steps; Liberty CFO: battery power ~50% of gas capacity)_

Engines also start fast. Wärtsilä says the 34SG connects to the grid in 30 seconds and reaches full load in under two minutes on a fast start, and claims starts cost it nothing in maintenance.

Caterpillar's fast-response G3516 is advertised at about seven seconds from zero to full load.

But starting fast isn't the same as taking a sudden block of load. Lean-burn gas engines accept big load jumps in smaller steps than diesels, and their frequency can dip further while they do.

That's why engine plants for data centers usually add batteries to catch the fast swings. Liberty Energy says its clients' batteries average about half the gas capacity. C1 covers data center load in detail.

**On screen:**

- 34SG: grid in 30 s · full load < 2 min (fast) / < 5 min (regular) · stop in 1 min
- Cat G3516 Fast Response: ≈ 7 s to full load (claim)
- Load step: engine takes a large block load in several smaller steps; frequency dips and recovers within the band for gas engine, ISO 8528-5 G3: −15% / +10%
- Battery beside the engines smooths the load: batteries take the fast swings


## Part load and redundancy

_Sources: H1_models §5.1 (minimum load 10% per unit, 1% per plant); H5_datacenter §3 (SemiAnalysis: DLE emissions only above ~half load), §5 (Wärtsilä 2026 study: 20–30% thermal redundancy; AOGR; GE Vernova counter-argument)_

Engines shine at part load. When demand falls, an engine plant simply switches some units off and runs the rest near full power, where they're most efficient.

Wärtsilä quotes a minimum load of 10 percent per unit, and 1 percent for a whole plant.

A turbine plant usually turns its units down together instead. Below roughly half load, a DLE turbine's emissions climb, and its efficiency drops.

Redundancy works the same way. With many small engines, the spare capacity is spread thin. Wärtsilä claims engine plants need only 20 to 30 percent redundancy, though that's a vendor figure.

GE's counter-argument: a 500-megawatt plant of very small engines could mean hundreds of units, each with its own controls and maintenance. Both sides sell something, so weigh the logic, not just the numbers.

**On screen:**

- Load drops from 100% to 40%: engine plant of 12 units has 7 off, remaining 5 at ~95%
- minimum load: 10% per unit · 1% per plant (Wärtsilä)
- Turbine plant of 3 big units at 40% load: all three near 40%; below 50% flagged: DLE emissions floor ≈ 50% load
- N+1: engine plant spare spread across many units (thin slice) vs big-unit plant spare = one whole big unit
- Wärtsilä: 20–30% redundancy for engines (claim)
- Counter-claim: GE: a 500 MW plant of 1–2 MW engines = hundreds of units to maintain


## Size, weight and logistics

_Sources: H1_models §5.1 (34SG Balancer transport size 13.1 × 3.35 × 4.6 m, 136 t), §5.2 (50SG 18.7 × 5.5 × 6.3 m, 377 t), §2.3 (SGT-700 package ~170 t), §5.4 (J620 ~37 t), §8 (turbines lighter per MW); tonnes-per-MW bars derived from these figures_

Engines are heavy. A 20-cylinder 34SG genset ships at about 136 tonnes for roughly 10 megawatts.

The 50SG weighs about 377 tonnes, almost three times as much, for about twice the output. That's heavy-haul territory.

By comparison, a Siemens SGT-700 turbine package weighs about 170 tonnes for 35 megawatts. Turbines give far more power per tonne.

And engine plants multiply everything: foundations, exhaust stacks, cooling radiators and connections. That's cost and site work a trader should expect the buyer to ask about.

**On screen:**

Table: size and weight.

| Unit | Dimensions | Weight | Output |
|---|---|---|---|
| 20V34SG Balancer genset | 13.1 × 3.35 × 4.6 m | 136 t | ≈10 MW |
| 18V50SG | 18.7 × 5.5 × 6.3 m | 377 t | ≈19 MW |
| SGT-700 package | | ≈170 t | 35 MW |
| J620 | | ≈37 t | 3.5 MW |
- Tonnes per MW (derived, illustrative): 34SG ≈ 13, 50SG ≈ 20, SGT-700 ≈ 5
- A 100 MW engine plant needs many foundations


## Maintenance and life

_Sources: H5_datacenter §7 table (SemiAnalysis; H1: Cat top-end 20,000 h and major 80,000 h; Jenbacher 60,000–80,000 h; Bergen up to 60,000 h; LM-family 25,000/50,000 h; AOGR: major turbine inspections take weeks); H1_models §5.4 (J620 up to 60,000 h before first major)_

Engine maintenance is frequent but predictable. Caterpillar's large engines get a top-end overhaul around 20,000 hours and a major around 80,000. Jenbacher and Bergen quote up to 60,000 hours before a first major.

For comparison, an LM-family turbine reaches its hot-section overhaul around 25,000 hours.

With dozens of engines, you service them one at a time and the plant keeps running.

With one or two big turbines, a major inspection takes a big block offline for weeks, unless you swap in a lease engine. D2 and D3 cover how to judge life left.

**On screen:**

Timeline, hours 0 → 80,000 h:
- Cat: top-end at 20,000 h, major at 80,000 h
- Jenbacher J620: up to 60,000 h to first major
- Bergen B36:45: up to 60,000 h
- Turbine comparison: LM-family hot section ≈ 25,000 h, overhaul ≈ 50,000 h
- Plant of 20 engines: units serviced one at a time while the rest run; single big turbine plant: one service stops all output for weeks


## Emissions and permits

_Sources: H1_models §5.1 (NOx basis 90 ppm at 15% O2; SCR generally needed in the US), §8 (DLE 9–15 ppm Siemens; SoLoNOx 9/15/25); H5_datacenter §7 (methane slip: GE claim; NOx needs SCR)_

Engines make more NOx than DLE turbines. Wärtsilä quotes its engines on a basis of 90 parts per million, so in the US they generally need a selective catalytic reduction system, an SCR, in the exhaust.

Spark-ignited engines also let some methane pass through unburned, called methane slip. GE argues that's a big climate drawback; engine makers dispute how big.

DLE turbines typically start from 9 to 25 parts per million before any catalyst.

So an engine offer should always say whether the SCR is included. C2 covers the permits.

**On screen:**

- Engine NOx: 90 ppm @ 15% O2 (engine basis); SCR catalyst lowers it
- Methane slip (unburned methane); GE: much higher than turbines (claim)
- Turbine comparison: DLE 9–25 ppm before SCR
- Permit: SCR required (C2)


## Engines or turbines?

_Sources: H5_datacenter §7 table, §6.3 (AOGR; TechRepublic; SemiAnalysis "first slots past 2030"); H2_market_value §2 (lead-time table: engines "a year or two"; aeros ~40 months, Enverus Sep 2026); H1_models §5.5, §8 (J920 60 Hz penalty; 50SG gains)_

So when does an engine win? When the buyer wants blocks of 5 to 20 megawatts, fine-grained redundancy and high efficiency.

When the site is hot, starts are frequent, or the plant will often run at part load. Turbines win when the buyer wants more megawatts per unit, fewer machines and less weight.

Lead time has favoured engines. In 2025 and 2026, engines typically took a year or two, while aeros were quoted around 40 months, and one analyst put some turbine first slots past 2030.

On emissions, engines generally need an SCR and have more methane slip. Turbines with DLE start lower, though big plants add an SCR too.

And check the frequency rating. The Jenbacher J920 loses about 10 percent of its output at 60 hertz, while the Wärtsilä 50SG gains slightly.

**On screen:**

Table: engines vs turbines.

| | Engines win when… | Turbines win when… |
|---|---|---|
| unit size | 5–20 MW blocks, fine steps | 30–60 MW or more per unit |
| site | hot sites, frequent starts, part load | less weight and fewer units per MW |
| lead time (2025–26) | about 1–2 years, some faster | aeros ≈ 40 months; first slots past 2030 for some |
| emissions | SCR generally needed; methane slip | DLE + SCR; low methane slip |
- Frequency note (60 Hz): J920: −10% at 60 Hz · 50SG: slightly more at 60 Hz


## What it means for a deal

_Sources: synthesis of scenes 1–10 (H1_models §5.1 upgrade note "up to 20%", §5.3 AG1/AG2, §8; H5_datacenter §4, §13)_

When an engine offer arrives, nail the exact model: cylinder count and version. A 20-cylinder 34SG Balancer, or a Bergen V20 in its AG1 or AG2 rating, are different products with different outputs.

Second, get the 60 hertz rating, at the generator terminals, with its tolerance. Engine ratings carry about a 5 percent tolerance, and some models lose output at 60 hertz.

Third, check scope. Engines need an SCR in the US, and data center buyers usually want batteries alongside. Is either in the offer?

For used engines, ask for running hours and overhaul history for each engine, and whether any performance upgrade was fitted. Wärtsilä sells a 34SG upgrade of up to 20 percent more output, so older units may carry a different rating.

Next, we follow the power out of the machine: generators, switchgear and transformers.

**On screen:**

Deal checklist:
- Exact model + cylinder count + version (e.g. 20V34SG Balancer, B36:45V20 AG1 or AG2)
- 60 Hz rating at generator terminals, ± tolerance
- SCR included? battery in scope?
- Check: running hours per engine · overhauls done · upgrade history (34SG uprate up to 20%)
- Next: B8: Generators, switchgear and transformers


## Quick check

_Sources: scenes 2, 6, 9_

Quick check. Try to answer each question before the answer appears.

Q: Why can a 34SG drive its generator without a gearbox?

A: Its crankshaft turns at generator speed: 720 rpm for 60 hertz, 750 for 50.

Q: When demand falls, how does an engine plant stay efficient?

A: It switches some engines off and runs the rest near full load.

Q: What emissions equipment do gas engines generally need in the US?

A: An SCR, a selective catalytic reduction system, to cut NOx.

That's reciprocating gas engines. See you in the next video.
