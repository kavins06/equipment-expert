---
id: A4
title: "The numbers on every datasheet"
video_duration: "9:37"
type: course-lesson
---

# A4: The Numbers on Every Datasheet

_Heat rate and efficiency, ISO versus site rating, gross versus net, and why hot days and altitude cost megawatts_

Every turbine datasheet leads with two numbers: megawatts and efficiency. Neither one is what the machine will do at your buyer's site.
By the end of this video you'll translate a brochure rating into real megawatts, and know exactly which questions to ask.

## Same engine, two numbers

_Sources: C_permits_case_studies §2.2 (Mariposa: LM6000PC Sprint, 50 MW nominal each), §2.4 (La Luz: LM6000PC Sprint, 42 MW each, at 5,175 ft), §3.2 (altitude effect: 395.5 vs 481 MMBtu/hr HHV)_

Here are two real plants built with exactly the same engine, the GE LM6000PC Sprint.

One sits near sea level in California. The other sits more than 5,000 feet up in New Mexico.

In California each unit is rated at about 50 megawatts. In New Mexico, about 42.

Same machine, eight megawatts apart. By the end of this video you'll know why, and you'll be able to estimate it yourself.

**On screen:**

Map, same LM6000PC Sprint at two sites:

| Site | Output |
|---|---|
| Mariposa, California · near sea level | ≈ 50 MW |
| La Luz, New Mexico · 5,175 ft | ≈ 42 MW |

Difference: –8 MW per unit (flagged)


## Heat rate and efficiency

_Sources: D_products §3.5 (efficiency = 3,412.14 / HR in Btu/kWh = 3,600 / HR in kJ/kWh; LMS100 7,935 Btu/kWh gives 43.0%); C_permits_case_studies §2.2 (Mariposa 8,591 Btu/kWh LHV, 40% gross)_

In the US, this business often talks in heat rate instead of efficiency: how much fuel energy, in Btu, the machine burns to make one kilowatt-hour.

Lower is better. To turn heat rate into efficiency, divide 3,412 by the heat rate in Btu per kilowatt-hour, or 3,600 by the heat rate in kilojoules.

GE's 2025 LMS100 sheet gives 7,935 Btu per kilowatt-hour at 50 hertz. Divide, and you get 43.0 percent, exactly what the sheet prints.

Mariposa's permit lists 8,591, which is about 40 percent. Do this check on every sheet you receive: it catches typos and mixed-up units.

**On screen:**

- heat rate = fuel in ÷ electricity out (Btu per kWh)
- efficiency = 3,412 ÷ heat rate (Btu/kWh) = 3,600 ÷ heat rate (kJ/kWh)
- 7,935 Btu/kWh → 43.0% (LMS100, 50 Hz)
- 8,591 Btu/kWh → ≈ 40% (Mariposa)
- lower heat rate = better


## Why heat rate is money

_Sources: D_products §2.2 and §3.5 (2008 GE contract, three LM6000PD-SPRINT DLE units, Peru: liquidated damages $785 per kW short and $13,550 per Btu/kWh over guaranteed heat rate); A_fundamentals §2.11 (fuel 50–80% of operating budget; $1/MMBtu on an LM2500 at 8,000 h ≈ $2.1M/yr, GEV p.16)_

Heat rate isn't an academic number. Here's a real 2008 contract for three LM6000 units in Peru, filed with the US Securities and Exchange Commission.

If the units missed their guaranteed heat rate, GE owed 13,550 dollars for every Btu per kilowatt-hour over the guarantee.

And 785 dollars for every kilowatt of output short.

The reason is fuel. Fuel is typically 50 to 80 percent of a plant's operating budget, and GE estimates that saving one dollar per million Btu on an LM2500 running 8,000 hours is worth about 2.1 million dollars a year.

**On screen:**

Guarantee sheet: LM6000PD-SPRINT · Caleta Cruz, Peru · 2008
- $13,550 per Btu/kWh above guarantee
- $785 per kW short
- Pie: fuel: 50–80% of operating budget
- $2.1M / year: $1/MMBtu saved · LM2500 · 8,000 h


## LHV and HHV

_Sources: A_fundamentals §2.4 (ISO ratings with efficiency on an LHV basis, UKERC p.27), §4 (state LHV, the GT convention); C_permits_case_studies §2.2 (Mariposa 481 MMBtu/hr HHV maximum per turbine; heat rate 8,591 Btu/kWh LHV); D_products §3.4 (four bases to watch: net vs gross, LHV vs HHV, losses, SC vs CC)_

One more trap in the heat-rate number. Burning natural gas makes water vapour. The lower heating value, LHV, assumes that vapour leaves as steam and its heat is lost.

The higher heating value, HHV, counts the extra heat you'd get by condensing it. So the same fuel has a bigger HHV number.

Turbine makers quote LHV. Air permits and gas suppliers often use HHV. Mariposa's permit gives fuel input in HHV, but heat rate in LHV.

The same machine looks less efficient on an HHV basis, so always check which one a sheet uses before you compare.

**On screen:**

- LHV · lower heating value: steam in the exhaust escapes uncaptured
- HHV · higher heating value: steam condensed, small extra energy counted
- turbine datasheets: LHV · air permits & gas bills: often HHV (Mariposa example 481 MMBtu/hr HHV)
- Warning: same machine, two heat rates


## ISO conditions

_Sources: A_fundamentals §2.4 (ISO reference: 15 °C, 1.013 bar, 60% RH, LHV); D_products §3.4 (ISO: 15 °C (59 °F), 60% RH, sea level); G_products_supplement §2.4 (LM6000 PF+ headline ~57 MW, net ISO)_

Every rating on a turbine datasheet is quoted at ISO conditions, a standard day defined by the International Organization for Standardization.

That's 15 °C, sea-level pressure and 60 percent relative humidity.

Add natural gas fuel and a lower-heating-value basis, and you have what we can call brochure weather.

Your buyer's site will almost never have brochure weather, and the turbine's output changes with it.

**On screen:**

ISO conditions ("brochure weather"): 15 °C · 1.013 bar · 60% RH · sea level
- Rating box: LM6000PF+ · ≈ 57 MW · ISO · LHV · natural gas
- At 35 °C and altitude: rating = ?


## Hot days cost megawatts

_Sources: A_fundamentals §2.4 (GT swallows a roughly fixed volume of air; hot air weighs less; +10 °C ≈ –7% power and ≈ –2.5% efficiency (relative), simple cycle, UKERC p.28; humidity effect much smaller); D_products §3.6 (TM2500 ISO 33.6/35.9 MW net vs about 31 MW at 30 °C, 2017 catalog); G_products_supplement §2.3 (Algeria TM2500s with 113 °F summer peaks)_

A gas turbine swallows a roughly fixed volume of air every second.

Hot air is thinner, so each gulp holds less air, the machine can burn less fuel, and it makes less power.

A handy rule for simple cycle: every 10 °C hotter costs about seven percent of output, and about two and a half percent of efficiency. Humidity matters much less.

GE's own catalog shows it: a TM2500 rated about 36 megawatts at ISO drops to about 31 on a 30 °C day.

And the hottest hours are exactly when peakers are needed most. In Algeria, GE's TM2500s face summer peaks of 113 °F.

**On screen:**

Hot inlet air: fewer air particles, output bar shrinks
- Rule: +10 °C → about –7% power, –2.5% efficiency (simple cycle)
- TM2500 · ISO 35.9 MW vs 30 °C hot day ≈ 31 MW
- Algeria · 113 °F summer peaks


## Altitude

_Sources: A_fundamentals §2.4 (+100 m elevation ≈ –1.1% power, no change in efficiency, UKERC p.28); C_permits_case_studies §2.4 (La Luz 5,175 ft, 42 MW), §2.2 (Mariposa 50 MW nominal); [derived] 5,175 ft ≈ 1,580 m; 15.8 × 1.1% ≈ 17%; 42/50 = 0.84_

Altitude works the same way. Higher up, the air is thinner.

The rule of thumb: every 100 metres of elevation costs about 1.1 percent of output, but efficiency barely changes.

La Luz sits at about 1,580 metres. The rule predicts roughly 17 percent less power than at sea level.

Compare the two permits at the same 59 °F: about 42 megawatts against about 50, roughly 15 percent less. The rule gets you close enough to screen an offer, before engineers run the exact numbers.

**On screen:**

Altitude scale 0 to 2,000 m; air density falls with height
- Rule: every +100 m → about –1.1% power · efficiency unchanged
- La Luz · 5,175 ft ≈ 1,580 m: output 100% → about 83% (rule-of-thumb estimate ≈ –17%)
- Actual ratio: 42.3 ÷ 49.7 MW ≈ –15% (checked)


## Fighting the derate

_Sources: A_fundamentals §2.4 (evaporative cooler, fogging, chillers; inlet cooling mainly recovers hot-day output); D_products §3.6 (Peru LM6000s chilled 89.8 °F air to 46 °F; SPRINT recovers mass flow; LMS100 intercooler sustains hot-day output); C_permits_case_studies §3.3 (evaporative or fogger works best on dry days; chiller better on hot humid days), §3.2 (SPRINT sprays water between LP and HP compressors)_

Plants fight the hot-day loss by cooling the air before the turbine swallows it.

An evaporative cooler or fogging system sprays water into the inlet air. It's cheap and works best on hot, dry days.

A chiller cools the air with refrigeration. The Peru LM6000s chilled 89.8 °F air down to 46 °F.

And GE's SPRINT sprays fine water between the two compressors of an LM6000. Ask whether an offer includes these systems, because the rating may assume them.

**On screen:**

Inlet cooling options (each adds output on a hot day):
- evaporative cooler / fogging · best on dry days
- chiller: Peru LM6000s 89.8 °F → 46 °F
- SPRINT · spray between compressors


## Gross, net, and where it's measured

_Sources: H3_electrical §5.4 (gross at generator terminals; net of auxiliaries; net at GSU high side, e.g. PROENERGY PE6000); A_fundamentals §2.4 (gross vs net ≈ 1.8% power and 0.6% relative efficiency, UKERC p.28); D_products §2.1 (2017 catalog LMS100 GT gross 115/118 MW; SC net 112/115 MW), §3.4 (Siemens SC data gross with no intake/exhaust loss; GE 2025 LMS100 sheet net with inlet/exhaust losses); G_products_supplement §6.7 (GE aero ratings include inlet and exhaust losses, exclude BOP)_

The next question is where the megawatts are measured.

Gross output is measured at the generator terminals.

Net output subtracts what the plant uses itself: pumps, fans, controls. Some sellers go further and quote net at the high-voltage side of the step-up transformer, after its losses too.

GE's 2017 catalog shows the gap: the LMS100 turbine alone is rated 118 megawatts gross, while the simple-cycle plant is rated 115 net.

Makers also differ. Siemens quotes simple-cycle ratings gross, without inlet and exhaust losses. GE's aeroderivative sheets are net, with those losses included. Never compare two sheets until you've lined up the basis.

**On screen:**

Energy path with three meters:
turbine → generator terminals (meter 1: gross) → plant auxiliaries: pumps, fans, controls (meter 2: net) → step-up transformer losses (meter 3: net at high-voltage side)
- LMS100 (GE 2017): GT gross 118 MW · SC net 115 MW (60 Hz)
- Siemens simple cycle: gross · GE aero: net incl. inlet & exhaust losses


## New and clean, then the real world

_Sources: D_products §2.2 and §3.5 (Peru contract: test before 200 fired hours in new and clean condition; degradation table −0.32% power / +0.15% heat rate at 801–1,000 h; water wash restores compressor performance); A_fundamentals §2.4 (degradation about 2–3% from new rating, up to 5% between overhauls, recoverable to within 1–1.5% after overhaul, UKERC p.28); C_permits_case_studies §3.2 (La Luz heat rate about 19% worse at 50% load)_

Ratings also assume a new, clean machine. The Peru contract required the performance test within the first 200 fired hours, straight after a water wash.

From then on, output slowly slips. The contract's own table allows about a third of a percent less power after 1,000 hours.

Between overhauls, performance can drop by up to five percent. An overhaul recovers most of it, to within one or one and a half percent of new.

A compressor water wash recovers part of the loss in between.

And part load costs efficiency too: at half load, an LM6000's heat rate is about 19 percent worse.

**On screen:**

Plot, output (%) vs operating hours:
- 100%: new and clean
- ≈ –0.3% by 1,000 h (Peru contract)
- up to –5% between overhauls
- overhaul: within 1–1.5% of new
- water wash: small step up
- Heat rate: 100% load vs 50% load: +19%


## Translate a rating

_Sources: G_products_supplement §2.3 (TM2500 SAC 36.9 MW net at 60 Hz, ISO); A_fundamentals §2.4 (+10 °C ≈ –7% power, simple cycle); D_products §3.6 (TM2500 about 31 MW hot day at 30 °C, 2017 catalog); [derived] 36.9 × (1 – 0.105) ≈ 33 MW_

Let's put it together. A seller offers a TM2500 rated about 36 megawatts net at ISO, 60 hertz, the figure in GE's 2017 catalog.

Your buyer's design day is 30 °C, near sea level.

That's 15 degrees hotter than ISO. At about seven percent per 10 degrees, expect roughly ten percent less: about 32 megawatts.

GE's own hot-day figure is about 31 megawatts, so the rule is a screening tool, not a guarantee. For a firm number, ask the seller or the maker for site performance curves.

And before you pass any rating to a buyer, pin down four things: the ambient temperature, the elevation, gross or net, and whether inlet cooling or SPRINT is assumed.

**On screen:**

Worked example:
- Rating: TM2500 · 60 Hz · 35.9 MW net ISO (GE 2017)
- Buyer site: 30 °C, near sea level
- 30 – 15 = +15 °C → 15 × 0.7% ≈ –10.5% → 35.9 × 0.895 ≈ 32 MW
- GE hot-day figure ≈ 31 MW · rule = screening only; ask for site curves
- Checklist: ambient · elevation · gross or net · inlet cooling / SPRINT


## What it means for a deal

_Sources: synthesis of scenes 2–11_

What does this mean when a datasheet lands on your desk? First, check the arithmetic. Divide 3,412 by the heat rate and see whether you get the printed efficiency. If you don't, the sheet mixes bases or contains an error.

Second, never pass an ISO rating to a buyer as if it were their megawatts. A data center in Texas or a peaker in the desert needs its hot-day number. Use the rules of thumb to screen, then ask for site curves.

Data-center buyers size their plant on guaranteed megawatts at their worst day, so the hot-day number decides how many units they need.

Third, line up the basis before you compare offers: gross or net, LHV or HHV, with or without inlet and exhaust losses, simple or combined cycle, 50 or 60 hertz.

Next, we'll look at the electrical side: frequency, voltage, and the difference between megawatts and MVA.

**On screen:**

Deal cards:
1. Check the arithmetic: 3,412 ÷ heat rate
2. Quote site MW, not ISO: hot day and altitude rules
3. Line up the basis: gross/net, LHV/HHV, losses, SC/CC, Hz
Next: A5 · Electricity basics for equipment people


## Quick check

Quick check. Try to answer each question before the answer appears.

A sheet shows a heat rate of 8,530 Btu per kilowatt-hour. What's the efficiency?

About 40 percent: 3,412 divided by 8,530.

What are ISO conditions?

15 °C, sea-level pressure and 60 percent relative humidity.

Why does a turbine make less power on a hot day?

Hot air is thinner, so the turbine swallows less air and can burn less fuel.

That's the numbers on every datasheet. See you in the next video.
