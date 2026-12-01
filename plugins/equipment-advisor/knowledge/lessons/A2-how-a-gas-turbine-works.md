---
id: A2
title: "How a gas turbine works"
video_duration: "9:22"
type: course-lesson
---

# A2: How a Gas Turbine Works

_Compressor, combustor, turbine: why it spins itself, how the shafts are arranged, and what wears out_

Every turbine on the priority list, from a Solar Titan to a heavy-duty frame, is built from the same three parts.
By the end of this video you'll picture what's inside any turbine you're offered, and know which parts wear out and why that drives value.

## A jet engine on a truck

_Sources: G_products_supplement §2.4 (LM6000 bare marine engine 7,411 kg, 4.9 m long; PC 46,123 kW shaft; CF6-80C2 derived); A_fundamentals §2.1 (LM6000 6 tons for 40 MW vs Frame 9F about 400 tons for about 200 MW, HB p.35)_

This is the core of an LM6000 gas turbine. It weighs about seven tonnes and is less than five metres long.

It's derived from the CF6-80C2, the engine that powers wide-body airliners.

In its PC version, this engine delivers about 46 megawatts at the shaft, and that shaft drives the generator.

A heavy-duty frame turbine does the same job with far more steel: an older Frame 9F weighs about 400 tonnes for about 200 megawatts. Inside, though, both work the same way.

**On screen:**

- LM6000 bare engine · 7.4 t · 4.9 m (fits on a flatbed truck)
- Lineage: CF6-80C2 airliner engine → LM6000
- Output ≈ 46 MW
- For scale: Frame 9F ≈ 400 t, ≈ 200 MW; tons-per-MW shown under each


## Three parts, one flow

_Sources: A_fundamentals §2.1 (compressor, combustor and turbine together are the gas generator, HB p.1)_

A gas turbine does four things continuously: it pulls air in, squeezes it, burns fuel in it, and lets the hot gas expand.

The compressor at the front squeezes the air to many times atmospheric pressure.

In the combustor, fuel is sprayed into that compressed air and burns, so the gas gets very hot.

The hot, high-pressure gas then rushes through the turbine, spinning it, before leaving through the exhaust.

Engineers call these three together the gas generator. Everything else on a package exists to feed, cool, control or connect it.

**On screen:**

Cutaway, gas turbine (flow left to right):
intake → compressor → combustor → turbine → exhaust
- Compressor + combustor + turbine = gas generator


## The compressor

_Sources: G_products_supplement §2.4 (LM6000 5 LP + 14 HP compressor stages; PR 31.4 PC SAC to 35.4 PF+), §2.5 (LMS100 PR 44.6); A_fundamentals §2.3 (aeros up to 42 vs 12–24 for frames), §2.5 (IGVs, stall and surge)_

The compressor is rows of small blades, spinning rows alternating with fixed ones. Each row squeezes the air a little more.

An LM6000 has 19 compressor stages and raises the pressure about 30 to 35 times.

Heavy-duty frames run lower pressure ratios, about 12 to 24. The intercooled LMS100 goes past 40.

Movable vanes at the front, the inlet guide vanes, open and close to control how much air goes in.

If the airflow breaks down, the compressor can stall or even surge, a violent backflow. Surge events in a unit's history are a red flag you'll meet in D3.

**On screen:**

Compressor: alternating rotating and stationary blade rows
- Exit pressure: 1 → ≈ 30–35 × · 5 + 14 stages (LM6000)
- Pressure ratio: frames 12–24 · LM6000 ≈ 30–35 · LMS100 ≈ 42–45
- IGVs control airflow (variable inlet guide vanes)
- surge: reversed flow (flagged)


## The combustor

_Sources: A_fundamentals §2.1 (primary air about 25%, rest dilutes and cools; combustor types annular, can, can-annular, silo, HB p.21–25), §2.8 (KTH model: 274 kg/s stoichiometric of 642.95 kg/s total); A_fundamentals §2.6 (diffusion vs lean premixed DLE)_

The combustor is where the fuel burns, and it is surprisingly gentle with most of the air.

Only about a quarter of the air mixes with the fuel in the flame. The other three quarters flows around and into it, to cool the walls and dilute the hot gas.

In one modelled large plant, only 274 kilograms per second of air are needed to burn the fuel, out of 643 going through the machine.

Combustors come in a few shapes: one ring all the way round, a ring of separate cans, or one or two big silos on the side.

There are also two very different burning methods, wet with water injection or dry low emissions. They matter hugely for permits and value, so they get their own video, C2.

**On screen:**

Combustor cross-section: fuel nozzle, flame core
- Air split: ≈ 25% primary air into the flame · ≈ 75% around the liner
- Mass flow (one modelled large plant): air needed to burn the fuel: 274 kg/s vs total air: 643 kg/s
- Combustor types: annular · can-annular · silo
- NOx control: SAC + water · DLE (dry, premixed) → C2


## The turbine

_Sources: A_fundamentals §2.3 (TIT is the ruling parameter; +55 °C firing temperature gives +10–13% power and +2–4% efficiency, HB p.35; cooling, TBCs, alloys); D_products §2.2 (PG/PH HPT airfoils N5 single crystal, TBC, cooling holes), §3.7 (aero exhaust 414–500 °C, frames 599–680 °C)_

In the turbine, the hot gas expands through rows of fixed nozzles and spinning blades, and that pushes the shaft round.

The hotter the gas entering the turbine, the more power and efficiency you get. Engineers call this the ruling parameter.

A rule of thumb from the NETL handbook: 55 °C more firing temperature gives about 10 to 13 percent more power.

That's why the first turbine blades are expensive works of art: single-crystal metal, ceramic coatings, and hundreds of cooling holes fed with compressor air, because the gas is hotter than the metal can survive on its own.

The gas leaves the exhaust still very hot: about 440 to 500 °C on an LM6000, and around 600 °C or more on heavy-duty frames.

**On screen:**

Turbine stage: stationary nozzle vanes, then rotating blades
- turbine inlet temperature up → power up
- +55 °C firing → +10–13% power
- Blade cutaway: cooling holes · thermal barrier coating · single-crystal alloy
- Exhaust: LM6000 ≈ 440–500 °C · frames ≈ 600–680 °C


## Why it spins itself

_Sources: A_fundamentals §2.1 (a starter turns the rotor until the turbine can keep the compressor running by itself, HB p.1), §2.2 (compressor uses about 50% of turbine power, HB p.35; 50–70%, UKERC p.13); D_products §2.2 (LM6000 2010 start curve: purge, ignition, synchronous idle, warm-up, ramp; 10 min; 5 min in 2017 catalog)_

A gas turbine can't start by itself. A starter motor first spins the shaft to push air through.

Once air is flowing, fuel is lit, and the hot gas begins to drive the turbine.

The turbine is on the same shaft as the compressor, so soon it can keep the compressor spinning on its own, and the starter lets go.

Here's the surprise: half or more of the turbine's power goes straight back into driving its own compressor. Only what's left over reaches the generator.

A full start runs through a purge, ignition, idle, warm-up and loading. On an aeroderivative like the LM6000, that takes about five to ten minutes.

**On screen:**

Shaft linking compressor and turbine:
- Start: electric starter turns the shaft → ignition → starter disengages, shaft keeps spinning
- Turbine power split: ≈ 50–70% drives the compressor · net shaft power to the generator
- Sequence: purge → ignition → idle → warm-up → full load (≈ 5–10 min)


## Shafts, spools and speed

_Sources: A_fundamentals §2.1 (single vs twin shaft; largest frames single shaft at 3,000/3,600 rpm); D_products §2.2 (LM6000 LP rotor at 3,600 rpm drives 60 Hz generator directly; PG/PH LP spool at 3,930 rpm needs a gearbox), §2.5 (SGT-800 single shaft, about 6,600 rpm, gearbox), §2.6 (SGT-750 twin shaft free PT); H1_models §3.1 (LM2500 free power turbine), §1.4 (Titan 250 two-shaft)_

The simplest layout is a single shaft: compressor, turbine and generator drive all turn together. Big heavy-duty frames and the Siemens SGT-800 work this way.

The LM6000 has two spools, one inside the other. The low-pressure spool drives the generator directly at 3,600 rpm.

Others, like the LM2500, the SGT-750 and the Titan 250, use a free power turbine: a separate turbine, linked to the gas generator only by the gas flowing through it.

When the turbine's natural speed doesn't match the generator, a gearbox sits between them, as on the SGT-800 at about 6,600 rpm, or the newer LM6000 PG and PH.

This layout decides which grid frequency a unit can serve. We'll come back to it in A5 and C4.

**On screen:**

Schematics, shaft layouts:
- Single shaft (SGT-800 / heavy-duty frame): 3,000 or 3,600 rpm direct, or via gearbox
- Two spools driving the load (LM6000): LP shaft at 3,600 rpm
- Free power turbine (LM2500, SGT-750, Titan 250): gas generator and separate power turbine, no mechanical link
- Gearbox: SGT-800 6,600 rpm → generator speed · LM6000 PG/PH 3,930 rpm


## Aeroderivative or heavy-duty

_Sources: A_fundamentals §2.1 (frames have horizontally split casings opened on site; aeros swap the whole engine, UKERC p.10, HB p.12); D_products §2.4 (SGT-A35 gas generator exchanged on site within 24 hours), §3.1 (industrial middle group: SGT-800, SGT-750, 6B/6F)_

You'll hear turbines split into two families, and the difference is mostly about how they're built and maintained.

Aeroderivatives use a jet-engine core. When it needs a major repair, the whole gas generator is swapped for a spare. Siemens says an SGT-A35 gas generator can be exchanged on site within 24 hours.

Heavy-duty frames are built like steam turbines, with casings split horizontally, so crews open them up and repair them in place.

In between sits a group of industrial turbines, such as the SGT-800, SGT-750 and Solar Titans, with features of both. B1 maps every model on the priority list into these families.

**On screen:**

Comparison:
- Aeroderivative: engine module slides out on rails, replacement slides in · gas generator swap ≈ 24 h (SGT-A35)
- Heavy-duty frame: horizontally split casing; top half lifted by crane to reach the rotor
- Between them, Industrial: SGT-800, SGT-750, Titan, 6B/6F → B1


## What wears out

_Sources: D_products §2.2 (2010 depot findings: HPT stage-1 nozzle trailing-edge burning at about 28,000 h; SPRINT water erodes stage-0 LPC blades at about 55,000 h; VIGV bushing wear; oil seals; DLE premixer wear; critical parts counted in cycles; HPT stage-2 disk 6,200 cycles, trip Kt 2.67), §3.5 (water-washing restores compressor performance)_

Now the part that matters most to a trader: what wears out. The hottest parts suffer most. Combustor liners and the first turbine nozzles and blades oxidise, lose their coatings and crack.

On the LM6000, GE's depot found first-stage turbine nozzles burning at their trailing edges after about 28,000 hours.

The compressor gets dirty and eroded by what the air carries in. Water washing recovers much of the lost performance.

The spinning disks are counted differently, in cycles. Every start and stop uses up life. On one LM6000 disk, a trip from full power counts as 2.67 normal cycles.

Add bearings, seals and, on low-emission units, the fuel premixers, and you have the list an inspector checks.

**On screen:**

Wear map on the gas turbine:
- hot section (combustor, first turbine stages): oxidation, coating loss, cracking
- first HPT nozzle row: burned trailing edges · ≈ 28,000 h
- front compressor blades: erosion & fouling · water wash
- rotor disks: life bank −1 per start, −2.67 per TRIP
- also: bearings, seals, premixers


## Inspections follow the wear

_Sources: G_products_supplement §2.4 (Baker Hughes LM6000PF: hot gas path inspection 25,000 h, major 50,000 h); D_products §2.2 (LM6000 field inspection limits: 4,000 hours, 450 cycles or annually), §3.1 (heavy-duty life by factored hours and starts; Siemens HL 33,000 EBH / 1,250 equivalent starts); H4_diligence §1 (frame inspections CI, HGP, major; factored hours and starts)_

Maintenance is scheduled around that wear. An LM6000 gets a borescope look inside every 4,000 hours, 450 cycles or once a year, whichever comes first.

Its hot section is inspected at about 25,000 hours, and the engine gets a major overhaul at about 50,000.

Heavy-duty frames follow combustion, hot-gas-path and major inspections, counted in factored hours, where starts, trips and hard running add extra hours to the clock.

Where a unit sits in that cycle is a big part of its value. D2 and D3 show you how to read it.

**On screen:**

Timeline, fired hours 0 to 50,000:
- borescope: every 4,000 h, 450 cycles or yearly
- hot-section inspection: 25,000 h
- major overhaul: 50,000 h
- Heavy-duty frame: combustion · hot gas path · major; factored hours: starts and trips add hours
- See D2 · D3


## What it means for a deal

_Sources: synthesis of scenes 7–10_

What does this mean when a turbine is offered to you? First, know its layout: single shaft, two spools or a free power turbine, and whether there's a gearbox. That tells you which frequency it can serve, and what a buyer's engineer will ask next.

A 60-hertz LM6000PC with its 3,600 rpm drive is a very different conversation from a geared PG, even though both are called LM6000s.

Second, find the hot section. Ask for hours and cycles since the last hot-section inspection, and for every trip, because that's where the wear concentrates.

Third, remember that aeroderivatives are maintained by swapping engines, so a missing or leased-out engine, or a partial-life engine, changes the deal completely.

Next, we look at the different ways a gas turbine can be built into a plant: simple cycle, combined cycle and cogeneration.

**On screen:**

Deal cards:
1. Know the layout: single shaft / two-spool / free PT → frequency
2. Find the hot section: hours since hot-section inspection; trips
3. Aero vs frame maintenance: engine swap and lease engines vs in-place outages
Next: A3 · Simple cycle, combined cycle and cogeneration


## Quick check

Quick check. Try to answer each question before the answer appears.

What are the three main parts of a gas turbine?

The compressor, the combustor and the turbine.

Why does a gas turbine need a starter, and why can it then run by itself?

The starter gets air flowing; once fuel is burning, the turbine on the same shaft drives the compressor itself.

Which parts wear out fastest, and why?

The hot section: combustor and first turbine stages, because they face the hottest gas.

That's how a gas turbine works. See you in the next video.
