---
id: A3
title: "Simple cycle, combined cycle and cogeneration"
video_duration: "7:58"
type: course-lesson
---

# A3: Simple Cycle, Combined Cycle and Cogeneration

_Three words on almost every offer sheet, and why they change the price, the scope and the buyer_

Simple cycle, combined cycle and cogeneration. These words show up on almost every offer sheet.
By the end of this video you'll know what each one means, and why it changes the price, the scope and the buyer.

## Two offers, one engine

_Sources: GE 09/2025 ratings, cited by Green Gas Turbines (`greengas_aero_vs_heavy.html`, see `sources/source-urls.md`)_

Here are two offers built around the same engine, a GE LM6000PF+.

Offer A is a simple-cycle package: about 57 megawatts at 41 percent efficiency.

Offer B is a 1x1 combined cycle: about 76 megawatts at 55 percent.

Same turbine, same fuel, a third more power. So why would anyone buy offer A? To answer that, follow the energy.

**On screen:**

Two offer cards, same engine (GE LM6000PF+), same fuel use:

| | Offer A · Simple cycle | Offer B · 1x1 combined cycle |
|---|---|---|
| Output | 56.9 MW | 75.8 MW |
| Efficiency | 41.0% | 54.9% |

Badge: +33% power. Caption: "Same turbine. Same fuel. Why buy A?" Source note: GE 09/2025 ratings, cited by Green Gas Turbines.


## Simple cycle: where the energy goes

_Sources: GE 09/2025 ratings, cited by Green Gas Turbines (LM6000PF+ SPRINT)_

In a simple cycle, the gas turbine works alone. Air comes in through the filters, fuel burns, the turbine spins the generator, and the exhaust goes straight up the stack.

Imagine 100 units of energy in the fuel.

On a modern aeroderivative like this LM6000, about 41 of them become electricity.

Almost all the rest leaves through the stack as hot exhaust, around 440 to 500 °C on an LM6000. That's hot enough to boil water many times over.

That wasted heat is the whole story of this video.

**On screen:** Energy-flow diagram (LM6000PF+ SPRINT, simple cycle): Fuel 100 → Electricity ≈ 41, Hot exhaust & losses ≈ 59. Gauge: simple-cycle efficiency 41%. Stack label: 440–500 °C LM6000 exhaust.


## Why simple cycle still wins

_Sources: GE LM6000 factsheet (start time)_

Simple cycle throws heat away, but it has big advantages.

It starts fast. An LM6000 can go from start to full power in about five minutes.

It's compact and quick to install, with no steam system and little or no cooling water.

And it costs much less to build, because there is simply less equipment.

That makes it the natural choice for peaking plants that run on hot afternoons, for backing up wind and solar, and for bridge power at data centers.

**On screen:**

Three advantage cards: Starts fast (counter to 5 min (LM6000), start to full power) · Compact, quick to install (no steam system, little water) · Cheaper to build (less equipment per MW).

Typical buyers: Peaking plants (hot afternoons) · Backing up wind & solar (fills the gaps) · Data center bridge power (power before the grid).


## Combined cycle: catch the heat

_Sources: GE 09/2025 ratings, cited by Green Gas Turbines (LM6000PF+ 1x1; GE 7HA.03 1x1)_

Combined cycle captures that heat.

The hot exhaust flows into a heat recovery steam generator, an HRSG. Think of it as a giant boiler whose fire is the gas turbine's exhaust.

Water in its tubes turns into high-pressure steam.

The steam drives a steam turbine, which spins a second generator. For this engine, that's about 19 more megawatts from the same fuel.

The exhaust that finally leaves the stack is much cooler, so far less heat is thrown away.

Plant efficiency climbs from 41 to about 55 percent. The largest heavy-duty machines go further: GE's 7HA.03 reaches about 64 percent in a one-by-one plant.

**On screen:** Combined-cycle diagram (LM6000PF+ 1x1): gas turbine 57 MW → HRSG → steam → steam turbine and Generator 2, +19 MW; Condenser & cooling; stack exhaust "much cooler". Gauge: plant efficiency 41% → 55%. Note: GE 7HA.03 (1x1): ≈ 64%.


## Topping and bottoming

Engineers call the gas turbine the topping cycle, and the steam side the bottoming cycle.

The gas turbine uses the energy at the highest temperatures, and the steam cycle uses what's left, starting from the turbine exhaust. One fuel, used twice.

You'll also hear these called the Brayton cycle and the Rankine cycle. Combined cycle simply means the two working together.

**On screen:**

- TOPPING CYCLE: Gas turbine · the Brayton cycle · uses the hottest energy first
- BOTTOMING CYCLE: HRSG + steam turbine · the Rankine cycle · uses what's left
- Turbine exhaust between them: ≈ 410–680 °C (aero lower, heavy frames higher)
- "One fuel, used twice"


## The price of combined cycle

_Sources: Start times: GE factsheets (LM6000; LMS100 1x1/2x1 hot start)_

So why isn't every plant combined cycle? Because the steam side brings a lot with it.

More equipment: the HRSG, a steam turbine, a second generator, a condenser, cooling towers or air coolers, water treatment, pumps and piping.

More time: a combined-cycle plant needs about 30 minutes for a hot start, instead of five, because the steam system has to warm up.

And more money, more space, often a lot of water, and a longer, more complex build.

**On screen:**

Scope comparison:

- Simple cycle scope: Gas turbine · Generator · Auxiliaries & controls
- Combined cycle adds: HRSG · Steam turbine · Second generator · Condenser · Cooling towers or air coolers · Water treatment · Pumps & piping
- Time to full power: ≈ 5 min simple cycle vs ≈ 30 min combined-cycle hot start (the steam side must warm up)
- Also: more capital · more space · often lots of water · longer build


## It comes down to running hours

So the choice comes down to how many hours a year the plant will run. Combined cycle pays off when it runs a lot, because every point of efficiency saves real fuel money.

Simple cycle wins when a plant runs only a few hundred hours a year, or must start in minutes.

**On screen:** Chart of total yearly cost against running hours per year (illustrative shape, not real costs): simple cycle is cheap to build but costly per MWh of fuel; combined cycle the reverse. Few hours: simple cycle wins (peakers, bridge power). Many hours: combined cycle wins (baseload, many hours).


## 1x1 and 2x1

_Sources: Pico Power Project, California Energy Commission staff assessment (2003) (`cec_pico_power.pdf`); C_permits_case_studies_

Combined-cycle plants are described by how many gas turbines feed each steam turbine.

1x1 means one gas turbine, one HRSG and one steam turbine.

2x1 means two gas turbines, each with its own HRSG, both feeding a single, larger steam turbine.

A real example: the Pico plant in Santa Clara, California, is a 2x1 built from two LM6000s, about 122 megawatts in total.

Many HRSGs also have duct burners, extra burners that make more steam on demand. At Pico they lift output from 122 to 147 megawatts, but efficiency drops from 48.4 to 45.7 percent.

So when a spec sheet says SCC-800 2x1, or 7HA.03 1x1, you now know exactly what's in it.

**On screen:**

- 1x1 ("one-by-one"): one gas turbine, one HRSG, one steam turbine
- 2x1 ("two-by-one"): two gas turbines, each with an HRSG, feeding one steam turbine
- Real example: Pico, Santa Clara (CA): 2 × GE LM6000 + 2 HRSGs + 1 steam turbine. About 122 MW total; 48.4% efficient (LHV).
- Duct burners (extra fire in the HRSG): more steam on demand. Pico goes 122 → 147 MW, but efficiency drops 48.4% → 45.7%. More power, less efficient.


## Cogeneration: use the heat directly

_Sources: EPA AP-42 §3.1 (`epa_ap42_3-1_gas_turbines.pdf`); B_emissions_

There's a third option. Instead of turning the exhaust heat into more electricity, use the heat itself.

This is cogeneration, also called combined heat and power, or C H P. The HRSG makes steam or hot water for a factory, a refinery, a hospital or a district heating network.

Because the heat is used directly, a much bigger share of the fuel does useful work. The EPA cites up to 84 percent for gas turbine cogeneration.

But it only works where someone next door needs heat all year, so these plants are usually tied to an industrial site.

**On screen:** Energy-flow diagram: Fuel → Electricity + Useful heat (steam / hot water for a factory, refinery, hospital or district heat); the split varies by plant. Gauge: fuel energy used, up to 84% (EPA AP-42 §3.1: gas turbine cogeneration up to 84%).


## Other cycles you'll see in brochures

You'll also meet a few other cycle names in brochures. Here's each one in a sentence.

Recuperated: exhaust heat preheats the compressed air before it burns, saving fuel. It's common in small machines, like Capstone microturbines or the Solar Mercury 50.

Intercooled: the air is cooled halfway through compression, so the compressor needs less power. GE's LMS100 is the best-known example.

Reheat: fuel is burned a second time partway through the turbine, as in the Ansaldo GT26.

And water or steam injection: water sprayed into the engine cuts NOx and adds some power. GE's SPRINT system on the LM6000 sprays water into the compressor to boost output on hot days.


## What it means for a deal

_Sources: Synthesis of the scenes above_

Now, what does all this mean when an offer lands on your desk?

First, check the scope. A combined-cycle offer should list the HRSG, the steam turbine and its generator, the condenser and the cooling. If those are missing, it's really just a gas turbine.

Second, match the cycle to the buyer. Data center bridge power and peakers usually want simple cycle: fast, compact and quick to deliver. That's why simple-cycle packages lead the priority list.

Utilities and independent power producers that run plants for many hours look at combined cycle, or at simple-cycle units that can add an HRSG later.

Third, compare like with like. The same engine's simple-cycle and combined-cycle efficiency can differ by about 14 points. Always check which one a sheet is quoting.

In the next video, we'll decode the numbers on every datasheet: heat rate, ISO ratings, and why a turbine never makes its brochure power on a hot day.

**On screen:**

Three deal cards:

1. Check the scope: a combined-cycle offer must list HRSG, steam turbine + generator, condenser and cooling. Missing? It's just a gas turbine.
2. Match the buyer: data center bridge power and peakers: simple cycle. Utilities running many hours: combined cycle, or simple cycle that can add an HRSG later.
3. Compare like with like: simple-cycle and combined-cycle efficiency for the same engine can differ by ~14 points. Check which one a sheet quotes.


## Quick check

Quick check. Try to answer each question before the answer appears.

Where does a simple-cycle gas turbine lose most of its fuel energy?

As hot exhaust going up the stack.

What does “2x1” mean on a combined-cycle spec sheet?

Two gas turbines, each with an HRSG, feeding one steam turbine.

Why does a data center bridge project usually want simple cycle?

Fast starts, compact, cheaper, and quicker to deliver.

That's simple cycle, combined cycle and cogeneration. See you in the next video.
