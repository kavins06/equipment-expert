---
id: A5
title: "Electricity basics for equipment people"
video_duration: "9:42"
type: course-lesson
---

# A5: Electricity Basics for Equipment People

_50 and 60 hertz, poles and rpm, voltage, MW versus MVA, and power factor, read straight off a generator nameplate_

The gas turbine makes shaft power. The generator turns it into electricity, and its nameplate is full of numbers a buyer's engineer will ask about.
By the end of this video you'll read a generator nameplate and a switchgear spec, and know which numbers can kill a deal.

## Read this nameplate

_Sources: H3_electrical §3.1 (Brush BDAX 72-290ER electrical data sheet, 21 Jun 2011: 13.80 kV, 60 Hz, 3,600 rev/min, PF 0.850, 70.528 MW, 82.974 MVA, IEEE C50.13)_

This is the data from a real generator, a Brush BDAX 72-290ER, the kind bolted to a gas turbine of about 70 megawatts.

It's rated 82.974 MVA, and 70.528 megawatts.

Its power factor is 0.85.

And it runs at 13.8 kilovolts, 60 hertz and 3,600 rpm.

Every one of those numbers has to match the buyer's grid and equipment. Let's decode them, starting with frequency.


## Alternating current

_Sources: F_generators_misc §2.1 (rotating field inside a stationary armature; three coil sets 120° apart give three waves; power stations spin the field); H3_electrical §1.1 (frequency fixed by speed and poles)_

A power-station generator spins a magnet, the rotor, inside fixed coils of copper, the stator.

As the magnet sweeps past, the voltage in the coils rises, falls and reverses. That's alternating current, A C.

Large generators have three sets of coils, spaced evenly round the stator. They give three overlapping waves: three-phase power, the standard for every generator you'll trade.

How many times per second the wave repeats is the frequency, in hertz. North America runs at 60 hertz. Europe, and much of the world, runs at 50.


## Poles set the speed

_Sources: H3_electrical §1.1 (N = 120 × f / P; 2-pole 3,000/3,600 rpm; 4-pole 1,500/1,800 rpm; no slip in a synchronous machine; once the breaker closes, grid frequency sets rotor speed); H1_models §5.1 (Wärtsilä 34SG 750 rpm at 50 Hz, 720 rpm at 60 Hz, direct-coupled); F_generators_misc §5.1 (the "slip" claim is wrong for synchronous generators)_

A generator's speed and its frequency are locked together by a simple formula: rpm equals 120 times the frequency, divided by the number of magnetic poles.

A two-pole generator must turn at exactly 3,000 rpm for 50 hertz, or 3,600 for 60.

A four-pole machine turns half as fast: 1,500 or 1,800 rpm. Many geared industrial gensets use these.

Slow gas engines use many more poles. A Wärtsilä 34SG turns at 750 rpm for 50 hertz and 720 for 60.

Once connected, the grid holds the generator at exactly that speed. There's no slip in this kind of machine, whatever some websites say.


## Frequency is a gating item

_Sources: H3_electrical §1.2 (three ways to reach generator speed: direct-drive frames built as separate 50/60 Hz models; geared units e.g. Titan 130, SGT-800; free power turbine aeros e.g. LM2500, TM2500), §1.3 (LMS100 112.9 vs 115.8 MW), §8 (frequency is a gating item; 7HA/9HA effectively not convertible); A_fundamentals §2.1 (50 Hz frames about 1.4–1.5× their 60 Hz siblings)_

So frequency is the first thing to check on any offer. Big heavy-duty frames turn the generator directly, so they're built as separate 50 and 60 hertz models, like GE's 9HA and 7HA. A 60 hertz frame can't simply be converted.

Smaller industrial units, such as the SGT-800 or Solar's Titans, drive the generator through a gearbox, and the gear sets the frequency.

Aeroderivatives with a free power turbine, like the LM2500 family and the LMS100, can be built for either frequency.

But dual-rated means two ratings, not one. GE rates the LMS100 at 112.9 megawatts at 50 hertz, and 115.8 at 60.

The priority list prefers 60 hertz for good reason. When a 50 hertz unit is offered, C4 explains the conversion options and their risks.


## Voltage and the step-up

_Sources: H3_electrical §3.1 (13.8 kV common at 60 Hz, 11 kV common at 50 Hz), §3.2 (Titan 130 6,600–13,800 VAC; TM2500 13.8 kV / 11.5 kV; small sets 480 V or 13.8 kV), §4.4 (GSU steps 11–13.8 kV up to e.g. 115–138 kV or up to 500 kV); F_generators_misc §2.1 (why AC: transformers; stepping up voltage lowers current; line loss goes as I²R)_

Voltage is the electrical pressure. Generators in the size range you trade usually make medium voltage: 13.8 kilovolts is common at 60 hertz, and around 11 kilovolts at 50.

A step-up transformer then raises it to transmission voltage, often 115 to 138 kilovolts or more.

Why bother? For the same power, higher voltage means less current, and line losses grow with the square of the current.

So check the generator voltage against the buyer's switchgear and transformer. GE's TM2500, for example, comes at 13.8 kilovolts for 60 hertz, but 11.5 for 50.


## MW, MVA and power factor

_Sources: H3_electrical §3.1 (82.974 × 0.85 = 70.53 MW), §7.1 (real vs reactive power; MVA² = MW² + MVAr²; ≈ 43.7 MVAr at 0.85 PF from the Brush sheet [derived]), §7.4 (islanded data-center generators must supply site reactive load: transformers, motors, UPS front ends [standard engineering])_

Now the number that confuses most newcomers: MVA. Real power, in megawatts, does the actual work. The turbine supplies it.

But the grid also needs reactive power, measured in megavars. It doesn't do work, but it keeps voltage up across the network, and motors and transformers need it.

The generator has to carry both. The combination is apparent power, in MVA. Megawatts equal MVA times the power factor.

On our nameplate, 82.974 MVA times 0.85 gives 70.5 megawatts, with about 44 megavars of reactive power on top.

A data center running on its own power has no grid to lean on, so its generators must supply all the site's reactive power too.


## Who limits what

_Sources: H3_electrical §7.2 (capability curve: field heating limit, armature heating limit, under-excited limit, plus turbine limit that moves with ambient), §7.3 (FERC default 0.95 leading to 0.95 lagging at POI; CAISO 0.95 leading to 0.90 lagging at terminals; on screen "typically around 0.95 leading to 0.90–0.95 lagging"), §7.4 (a 0.90 or 0.95 PF generator has less var range than a 0.85 machine)_

Each part of the set has its own limit. The turbine limits the megawatts, and that limit moves with the weather, as we saw in A4.

The generator's stator current, and the heat it makes, limits the MVA.

The field winding sets how much reactive power the machine can export or absorb. Engineers draw all these limits on one chart, the capability curve.

Grid operators then require a range of power factor, typically around 0.95 leading to 0.90 or 0.95 lagging. A generator built for a power factor of 0.90 or 0.95 has less reactive range than a 0.85 machine, and may not meet the rule at full output.


## The rest of the nameplate

_Sources: H3_electrical §3.2 (brushless with PMG vs static excitation; ODP/TEAAC/TEWAC, hydrogen and water cooling; Class F insulation with Class B rise is common; Titan 130 PMG exciter), §3.3 (documents to ask for with a used generator); F_generators_misc §2.3 (air cooling up to 370 MVA on SGen-100A-2P; hydrogen ≈ 14× air cooling), §2.4 (efficiency up to 98.5–99%)_

A few more lines complete the nameplate. Excitation feeds the rotor's magnet. Package generators are usually brushless, often with a small permanent-magnet pilot generator, so there are no brushes to maintain.

Cooling sets how much a frame of a given size can carry. Package units are air-cooled, sometimes in a closed loop with a water cooler, called TEWAC; the biggest machines use hydrogen or water.

Insulation class F with class B temperature rise means the windings run cooler than their rating allows. That margin is a reserve of life.

And efficiency is very high, up to about 99 percent. On a used generator, what matters more is the condition of its windings, which the insulation tests reveal.

With a used generator, ask for the data sheet, the capability curve, test curves and recent insulation test results.


## Synchronizing to the grid

_Sources: H3_electrical §6.1 (match magnitude, frequency and phase; synchroscope; automatic synchronizer), §6.2 (IEEE C50.12/C50.13 limits: ±10°, 0 to +5% voltage, ±0.067 Hz), §6.3 (out-of-phase sync damages shafts, couplings, gearboxes, generators and GSUs; ask for event logs)_

Before a generator can feed the grid, it must be synchronized: its voltage wave lined up with the grid's.

The voltage, frequency and timing all have to match. The generator standards set tight limits: within ten degrees of angle, and a frequency difference of less than seven hundredths of a hertz.

Only then does the breaker close. Modern plants do it automatically, with an independent check relay.

Get it badly wrong, and the shaft, gearbox, generator and transformer take a huge mechanical and electrical shock. An out-of-phase event in a used unit's logs is a red flag. Ask for the inspection that followed it.


## Switchgear and the transformer

_Sources: H3_electrical §4.1 (chain: generator → GCB or MV switchgear breaker → GSU → HV breaker → point of interconnection; unit auxiliary transformer taps off), §4.2 (GCBs; Siemens GMSG-GCB 15 kV for 10–80 MW machines), §4.3 (switchgear lead times average 44 weeks, Q2 2025), §4.4 (GSU about 144 weeks, WoodMac Q2 2025)_

Between the generator and the grid sits a chain of electrical equipment. First comes the generator breaker, usually inside a lineup of medium-voltage switchgear with protection relays and meters.

A small auxiliary transformer taps off to feed the plant's own pumps and fans.

Then the generator step-up transformer, the GSU, and the high-voltage breaker at the grid connection.

Here's why traders care: in 2025, Wood Mackenzie put average lead times at about 44 weeks for switchgear, and about 144 weeks, nearly three years, for a GSU.

We'll look at generators, switchgear and transformers in a deal in B8.


## What it means for a deal

_Sources: synthesis of scenes 3–10; H3_electrical §8_

What does this mean for a deal? First, check frequency before anything else. Look at the generator's hertz and rpm, and how the turbine reaches that speed. A 50 hertz frame offered to a 60 hertz buyer is usually a dead end.

Second, match the nameplate to the buyer: the voltage to their switchgear and transformer, and the MVA and power factor to their grid rules or their own site loads.

Third, treat the electrical equipment as value, not an afterthought. A package that comes with its own step-up transformer and switchgear can be worth far more than the turbine alone, because those can take longer to get than the turbine.

And ask for the synchronizing and trip history, because electrical shocks damage mechanical parts too.

Next, we'll open up a complete package and see what should be in it, and what's often missing.


## Quick check

Quick check. Try to answer each question before the answer appears.

A two-pole generator runs at 3,600 rpm. What frequency does it make?

60 hertz.

A generator is rated 50 MVA at a power factor of 0.85. How many megawatts can it deliver?

About 42.5 megawatts: 50 times 0.85.

Why can't a 60 hertz heavy-duty frame simply be sold into a 50 hertz grid?

It drives its generator directly at 3,600 rpm, so it's built as a 60 hertz model and isn't practical to convert.

That's electricity basics for equipment people. See you in the next video.
