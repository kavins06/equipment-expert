---
id: A1
title: "A power plant in 10 minutes"
video_duration: "9:00"
type: course-lesson
---

# A1: A Power Plant in 10 Minutes

_Fuel to heat to shaft to electricity, and the difference between megawatts, megawatt-hours and capacity_

A power plant turns fuel into electricity. Every deal you do starts with three words: power, energy and capacity.
By the end of this video you'll follow any conversation about a plant, and you'll never confuse a megawatt with a megawatt-hour again.

## A 200 MW question

_Sources: C_permits_case_studies §2.2 (Mariposa: 4 × LM6000PC Sprint, 200 MW nominal, Alameda County CA, BAAQMD 2010); H5_datacenter §10 (on-site plants of 100–500 MW per phase)_

Here is a real plant from a California permit: Mariposa, four GE LM6000PC Sprint gas turbines, 200 megawatts.

Now imagine a data center calls and asks whether those 200 megawatts could run their campus.

To answer, you need three ideas that people mix up all the time: power, energy and capacity.

First, let's follow the fuel through the plant, from the gas pipe to the power line.

**On screen:**

Offer card: MARIPOSA ENERGY PROJECT · 4 × GE LM6000PC Sprint · 200 MW (four turbine-generator units)
- Data-center buyer: 200 MW for our campus?
- Questions: MW? · MWh? · capacity?
- Chapter map: power · energy · capacity


## Fuel, heat, shaft, electricity

_Sources: C_permits_case_studies §2.2 (Mariposa gas lateral to PG&E Line 2; 0.7-mile 230 kV line to Kelso substation); D_products §2.2 (LM6000 generator 13.8 kV, 60 Hz; LP rotor at 3,600 rpm drives the generator directly)_

Every fuel-burning plant does the same four things. It starts with fuel: at Mariposa, natural gas arrives through a short pipe from the utility's main line.

The fuel burns, and burning turns its chemical energy into heat: very hot, high-pressure gas.

That hot gas pushes on turbine blades and spins a shaft. Heat has become mechanical energy, rotation.

The shaft turns a generator, which turns rotation into electricity.

On an LM6000 the shaft spins at 3,600 revolutions per minute, and the generator's output is stepped up to 230,000 volts for the line to the grid.

**On screen:**

Diagram, how a plant works:
Fuel: pipeline gas → Heat → Shaft (3,600 rpm) → Electricity → transmission tower
- 13.8 kV → 230 kV line


## Most of the fuel becomes heat

_Sources: C_permits_case_studies §2.2 (Mariposa gross efficiency 40%, heat rate 8,591 Btu/kWh LHV at 59 °F)_

No machine turns all of its fuel into electricity. Picture 100 units of energy going in as gas.

At Mariposa, about 40 of them come out as electricity. Engineers call that a gross efficiency of 40 percent.

Most of the rest leaves through the stack as hot exhaust.

Plants that capture that heat are called combined-cycle plants. We cover them in A3 and A7. For now, remember: fuel in, electricity out, and a lot of heat in between.

**On screen:**

Sankey flow (fuel in = 100):
- Electricity ≈ 40
- Heat up the stack ≈ 60 · A3: catch this heat → combined cycle
- Gauge: 40% gross efficiency


## Three ways to spin a generator

_Sources: A_fundamentals §2.2 (a GT does all four processes continuously in separate components; a reciprocating engine does them intermittently, HB p.3–4); H1_models §5.1 (Wärtsilä 34SG four-stroke spark-ignited lean-burn gas engine, 750 rpm (50 Hz) / 720 rpm (60 Hz), about 48–49% at generator terminals); A3 (HRSG and steam turbine)_

The machine that spins the shaft is called the prime mover. In this business it's usually a gas turbine, which burns fuel in a continuous flow, like a jet engine.

The second kind is the reciprocating gas engine: a giant version of a car engine, with pistons. Wärtsilä's 34SG turns at 750 rpm and reaches about 49 percent efficiency at the generator.

The third is the steam turbine, driven by steam from a boiler. Coal and nuclear plants use them, and so does the steam half of a combined-cycle plant.

All three do the same job: they turn a shaft. The priority list centres on gas turbines and gas engines, and Part B covers both in depth.

**On screen:**

Diagram, three ways to spin a generator:
- Gas turbine: continuous flow · LM6000, SGT-800, Titan
- Gas engine: pistons · Wärtsilä 34SG ≈ 49% · 750/720 rpm
- Steam turbine: steam · coal, nuclear, or a combined cycle's HRSG
- All three: same job: turn a shaft


## Power is a rate

_Sources: H1_models §5.1 (20V34SG 9,388 kW at 60 Hz), §5.4 (J620 about 3.3–3.5 MW), §1.3 (Titan 130 16,530 kWe); G_products_supplement §2.3 (TM2500 SAC 36.9 MW, 60 Hz), §2.4 (LM6000 PF+ ~57 MW), §2.5 (LMS100 112.9/115.8 MW), §3.1 (7HA.03 430 MW, 9HA.02 571 MW); H5_datacenter §10 (100–500 MW per phase)_

Power is how fast energy is delivered, like the flow rate of water from a tap. We measure it in watts.

A thousand watts is a kilowatt. A thousand kilowatts is a megawatt, M W. And a thousand megawatts is a gigawatt.

The machines you'll trade span a huge range: a Jenbacher gas engine makes about three megawatts, an LM6000 about 57, and GE's biggest 50-hertz frame, the 9HA.02, about 571.

A single data-center phase today often needs 100 to 500 megawatts, so buyers usually want several units, not one.

**On screen:**

Power is a flow rate (meter at 1 MW).
Unit ladder: 1,000 W = 1 kW · 1,000 kW = 1 MW · 1,000 MW = 1 GW

Bar chart, log scale (MW):

| Machine | MW |
|---|---|
| Jenbacher J620 | ~3.4 |
| Wärtsilä 20V34SG | ~9.4 |
| Solar Titan 130 | ~16.5 |
| TM2500 | ~37 |
| LM6000PF+ | ~57 |
| LMS100 | ~116 |
| 7HA.03 | 430 |
| 9HA.02 | 571 |

Bracket: data-center phase: 100–500 MW


## Energy is power times time

_Sources: C_permits_case_studies §2.2 and §3.1 (CEC figure: actual peaker use about 600 h/yr with 200 starts); [derived] 200 MW × 600 h = 120,000 MWh; 200 MW × 8,760 h = 1,752,000 MWh_

Energy is the amount delivered: power multiplied by time. One megawatt running for one hour delivers one megawatt-hour.

So Mariposa at full power for one hour produces 200 megawatt-hours.

California's energy agency puts real peaker use at about 600 hours a year. At full power, that's about 120,000 megawatt-hours a year.

A year has 8,760 hours. If the plant never stopped, it would make more than 14 times as much.

Buyers pay for megawatts when they need capacity, and for megawatt-hours when they need energy. Never mix up the two units in a conversation.

**On screen:**

Plot, MW (y) vs time in hours (x). Tags: MW = rate · MWh = amount
- 1 MW × 1 h = 1 MWh
- 200 MW × 1 hour = 200 MWh
- 200 MW × 600 hours = 120,000 MWh
- 200 MW × 8,760 hours = 1,752,000 MWh (if it never stopped)


## Capacity and capacity factor

_Sources: C_permits_case_studies §2.2 and §3.1 (Mariposa cap 5,200 h/yr per turbine; CA Title 20 §2900 baseload = 60% capacity factor = 5,256 h; actual peaker use about 600 h/yr); [derived] 600/8,760 ≈ 7%_

Capacity is the most power a plant can deliver. It's the 200 megawatts on the offer sheet.

Capacity factor tells you how much of that capacity is really used: the energy produced in a year, divided by what full power all year would have produced. A peaker running 600 hours sits at about seven percent.

California law calls a plant baseload at a capacity factor of 60 percent or more. That's 5,256 hours a year.

Mariposa's permit caps each turbine at 5,200 hours, just under that line, so it stays legally a peaker.

So when someone says a plant has 200 megawatts of capacity, ask the next question: how many hours will it run?

**On screen:**

Bar: one year = 8,760 h (12 months)
- peaker ≈ 600 h ≈ 7% (late-afternoon summer slivers)
- baseload line: 60% = 5,256 h
- Mariposa permit cap: 5,200 h (just short of the 60% line)
- Capacity factor gauge: 7% → 60% → 59%


## Nameplate, net and the real number

_Sources: C_permits_case_studies §2.2 (Mariposa 200 MW nominal, 194 MW net at 59 °F); C_permits_case_studies §2.4 (La Luz LM6000PC Sprint rated about 42 MW at 5,175 ft)_

Even capacity has more than one number. Mariposa is called a 200 megawatt plant: that's its nominal size.

Its permit lists 194 megawatts net at 59 °F. Net means after the plant's own pumps, fans and controls take their share.

On a hot day, or at a high site, the same turbines make less. In New Mexico, at more than 5,000 feet, the same LM6000 model is rated at about 42 megawatts each.

We'll learn to translate a brochure rating into real megawatts at a buyer's site in A4.

**On screen:**

Bars:
- nominal 200 MW
- net 194 MW at 59 °F (less plant's own use)
- hot day / high site: shrinks as temperature rises
Pointer: A4 · The numbers on every datasheet


## Many small units or one big one

_Sources: C_permits_case_studies §2.2 (Mariposa load-following 25–200 MW; each turbine 25 to 48.5 MW), §3.2 (La Luz: heat rate 8,488 → 10,094 Btu/kWh at 50% load, about 19% worse; Pico notes one fully loaded CT beats two at 50%); H5_datacenter §5 (N+1 redundancy)_

Mariposa is built from four turbines, not one. That gives the plant flexibility.

It can run anywhere from 25 megawatts, one turbine at low load, up to its full 200, by starting units one at a time.

Turbines burn fuel least efficiently at part load. An LM6000 at half load needs about 19 percent more fuel for each unit of electricity, so operators would rather run one machine fully than two at half.

Data centers think the same way, and add a spare unit so one can be down for maintenance. That's called N plus one, and we cover it in C1.

**On screen:**

Four gas turbine-generator units, each with its own gauge
- Plant output as units start one by one: 25 → 48.5 → 97 → 145 → 194 MW
- One unit at 50%: +19% fuel per kWh (flagged); a single full unit OK
- Spare fifth unit: N+1 · see C1


## From the generator to the customer

_Sources: C_permits_case_studies §2.2 (Mariposa 230 kV line to PG&E Kelso substation); D_products §2.2 (LM6000 generator 13.8 kV); H5_datacenter §1 (behind-the-meter definition: equipment on the project side of the meter)_

The generator produces electricity at medium voltage, about 13,800 volts on an LM6000.

A step-up transformer raises it to transmission voltage, 230,000 volts at Mariposa, so it can travel with low losses.

From there it joins the grid, and the utility or market pays for the energy and the capacity.

A data center may skip the grid entirely and take the power directly on its own side of the meter. That's called behind-the-meter. A5 covers the electrical side in more detail.

**On screen:**

Single-line diagram:
generator → step-up transformer (13.8 kV → 230 kV) → transmission line → grid
- Branch before the grid: short line straight to a data center, labelled behind the meter; the meter marked between the two branches


## Three kinds of buyer

_Sources: C_permits_case_studies §3.1 (why simple cycle for peaking; peaker duty); H5_datacenter §1 (backup, bridge and prime power definitions)_

Peakers run a few hundred hours a year, on hot afternoons or when wind and solar drop. They care most about fast starts and low purchase price.

Baseload and mid-merit plants run thousands of hours. For them, every point of efficiency is real fuel money, which is why they often choose combined cycle.

Data centers need power around the clock, and they use on-site generators in three ways.

As backup, idle until the grid fails; as bridge power, running full time until the grid connection arrives; or as prime power, the main supply for the life of the site.

**On screen:**

Three kinds of buyer (with running hours per year):
- Peaker: a thin sliver of the year · few hours, fast starts
- Baseload / combined cycle: mostly full · many hours, fuel cost rules
- Data center: backup · bridge · prime


## What it means for a deal

_Sources: synthesis of scenes 4–10_

So what does this mean when an offer or an enquiry lands on your desk? First, keep the units straight. Equipment is sold by megawatts of capacity; power contracts are often paid in megawatt-hours of energy.

A buyer who says "we need 200 megawatts" is talking about capacity. One who says "we need 1.5 million megawatt-hours a year" is talking about energy.

Second, always ask how many hours a year the units will run. A peaker, a bridge plant and a baseload plant want very different machines, and that drives which models on the priority list fit.

Third, ask which megawatts a sheet is quoting: nominal, net, or at site conditions. The gap is often several megawatts per unit.

Next, we open up the gas turbine itself, and see what's spinning inside.

**On screen:**

Deal cards:
1. Units: MW vs MWh
2. Ask about hours
3. Ask which MW
Next: A2 · How a gas turbine works


## Quick check

Quick check. Try to answer each question before the answer appears.

What's the difference between a megawatt and a megawatt-hour?

A megawatt is a rate of power. A megawatt-hour is an amount of energy: one megawatt for one hour.

A 200 megawatt peaker runs 600 hours. Roughly what is its capacity factor?

About seven percent: 600 of the 8,760 hours in a year.

Name the three ways a data center can use on-site generation.

Backup, bridge and prime power.

That's a power plant in ten minutes. See you in the next video.
