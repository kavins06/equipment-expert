---
id: C4
title: "50 vs 60 Hz conversion"
video_duration: "10:01"
type: course-lesson
---

# C4: 50 vs 60 Hz Conversion

_Gearbox change, generator swap, re-rating, frequency converters and power-turbine changes: what each involves, and when a 50 hertz unit is really an option_

Half the world runs at 50 hertz, and North America runs at 60. So some of the most attractive offers you'll see are built for the wrong frequency.
By the end of this video you'll know which machines can be converted, the five ways to do it, and how to judge the time, cost and risk before you promise anything.

## Two 50 hertz offers

_Sources: D_products §3.3 (2017 catalog: 9HA.01 446 MW, 50 Hz direct drive; G_products_supplement §3.1 2025 catalog 448 MW, 7HA.01 290 MW used for consistency with B1/B6); H1_models §1.3 (Titan 130 16,530 kWe); H1 §1.2 and H3_electrical §1.2 (Titan 130 epicyclic gearbox to 1,500/1,800 rpm, offered for 50 or 60 Hz)_

Two offers arrive from overseas. The first is a GE 9HA.01, a 448 megawatt heavy-duty frame built for 50 hertz.

The second is a Solar Titan 130, about 16 and a half megawatts, also set up for 50 hertz.

Your buyer is in Texas, on a 60 hertz grid.

One of these could be converted with real but manageable work. The other can't be converted at all. By the end of this video you'll know which, and why.

**On screen:**

Two 50 Hz offers for a 60 Hz buyer (Texas):
- GE 9HA.01 · 50 Hz · 448 MW (long frame) · flagged: no: buy a 60 Hz model
- Solar Titan 130 · 50 Hz · 16.5 MW (compact skid with gearbox) · possible: change the drive


## The speed lock

_Sources: H3_electrical §1.1 (N = 120 f / P; 2-pole 3,000/3,600, 4-pole 1,500/1,800; no slip; turbine blading designed for rated torque at one speed); F_generators_misc §2.1 via H3_

A synchronous generator's speed and frequency are locked together: rpm equals 120 times the frequency, divided by the number of poles.

A two-pole generator must turn at exactly 3,000 rpm for 50 hertz, or 3,600 for 60.

A four-pole generator turns at half those speeds: 1,500 or 1,800 rpm.

The turbine is speed-specific too. Its blades are designed to deliver their rated power at one speed, so you can't simply spin it 20 percent faster.

We covered the electrical basics in A5. Here the question is: how does each machine get its generator to the right speed?

**On screen:**

Generator speed lock:
- rpm = 120 × f ÷ poles
- 2-pole: 3,000 rpm → 50 Hz · 3,600 rpm → 60 Hz
- 4-pole: 1,500 → 50 Hz · 1,800 → 60 Hz
- Turbine: narrow design speed band; outside it flagged
- Tile: A5


## Three drive trains

_Sources: D_products §3.3 (frames built as separate 50/60 Hz models: 9HA.01 446 MW vs 7HA.01 289 MW; 6B.03 and 6F geared; LMS100 free PT dual-rated; SGT-A35 synchronous PT; SGT-800 6,600 rpm geared; LM6000 PC LP at 3,600 rpm; PG/PH LP at 3,930 rpm, gearbox regardless); H3_electrical §1.2 (Titan 130 PT 11,220 rpm, epicyclic gearbox; LM2500 free PT; 50 Hz LM6000 uses gearbox); A_fundamentals §2.1 (UKERC p.10: 50 Hz frames about 1.4–1.5× their 60 Hz siblings)_

Big heavy-duty frames drive the generator directly, so they're built as separate 50 and 60 hertz models. The 50 hertz 9HA.01 makes 448 megawatts in GE's current catalog; its 60 hertz sibling, the 7HA.01, makes 290.

Geared units run their turbine fast and let a gearbox set the generator speed. The Titan 130, the SGT-800 and GE's small 6B and 6F frames work this way.

Many aeroderivatives have a free power turbine that can be built to run at either 3,000 or 3,600 rpm and drive the generator directly. The LM2500, TM2500 and LMS100 are examples.

The LM6000 is its own case. On the PC and PD, the low-pressure shaft drives a 60 hertz generator directly, so a 50 hertz version needs a gearbox. The PG and PH need one at either frequency.

**On screen:**

Three drive trains:

| Drive train | Examples |
|---|---|
| Direct drive (locked) | 9HA.01 448 MW · 50 Hz; 7HA.01 290 MW · 60 Hz (smaller) |
| Geared | Titan 130 PT 11,220 rpm; SGT-800 6,600 rpm; 6B.03 / 6F.03 50/60 geared |
| Free power turbine (3,000 or 3,600 rpm) | LM2500 / TM2500; LMS100; SGT-A35 synchronous PT |

- LM6000 PC/PD: LP shaft drives the generator at 3,600 rpm; 50 Hz version uses a gearbox
- LM6000 PG/PH: gearbox at both frequencies


## Option A: change the gearbox

_Sources: H3_electrical §2.1 (gearbox change: new ratio, keep turbine speed; often generator; auxiliaries list as standard practice; OEM approval and new guarantees; GE patent US 5,694,026: above ~60 MW gearboxes bulky and prohibitively costly); A_fundamentals §2.1 (HB p.4: gearbox costs about 2% of turbine power); H2_market_value §5.5 (trade story: Frame 6 package converted 60→50 Hz by changing the gearbox and modifying electric motors, via search summary)_

On a geared unit, the cleanest path is a new gearbox. The turbine keeps its design speed, and a different gear ratio gives the generator its new speed.

The generator then turns faster, so it must be rated for the new speed and voltage, or be replaced.

Then comes the long list of smaller things set up for 50 hertz: pump and fan motors, instrument transformers, protection settings, the voltage regulator and the governor.

And the paperwork: the manufacturer must approve the change, check torque and coupling limits, and issue new performance guarantees.

A gearbox costs about 2 percent of turbine power. Above roughly 60 megawatts, gearboxes become so bulky and costly that big machines skip them, which is why frames are frequency-specific.

**On screen:**

Option A, gearbox change (geared train):
- Output 1,500 rpm · 50 Hz → 1,800 rpm · 60 Hz; turbine speed stays in design band
- Generator: swap or re-rate?
- 60 Hz? checks: motors (lube pumps, fans), CTs/VTs, protection relays, AVR, governor speed setting
- OEM: approval · new guarantees · torque check
- Gearbox loss: 2% of power; above ~60 MW: bulky, costly (flagged)


## Option B: swap the generator

_Sources: H3_electrical §2.2 (60 Hz 13.8 kV machine makes ~11.5 kV at 50 Hz; GE eBOP brochure GEA12798A ©2014: TM2500 GSU 13.8 kV/42 MVA at 60 Hz vs 11.5 kV/35 MVA at 50 Hz [pre-2020]; no public generator lead time; risk medium-high on schedule); H3 §4.3–4.4 (WoodMac Q2 2025 via POWER and EEPower: switchgear ~44 weeks, GSUs ~144 weeks)_

Where the turbine can already deliver the right speed, the job moves to the generator. Fit a generator built for the target frequency and voltage.

Why not keep the old one? A 60 hertz, 13.8 kilovolt generator run at 50 hertz only makes about 11.5 kilovolts, and the local switchgear expects its own standard voltage.

GE's own packaged substation for the TM2500 shows the pairing: a 42 megavolt-amp transformer at 13.8 kilovolts for 60 hertz, but 35 at 11.5 kilovolts for 50.

So a frequency change can ripple into the switchgear and the step-up transformer. In 2025, step-up transformers were taking about 144 weeks to arrive, and switchgear about 44.

Technically this option is routine. The risk is the schedule.

**On screen:**

Option B, generator swap (free power turbine):
- Generator nameplate 60 Hz · 13.8 kV; run at 50 Hz: ≈11.5 kV
- GSU: TM2500 at 60 Hz: 42 MVA, 13.8 kV · at 50 Hz: 35 MVA, 11.5 kV
- Lead times: generator: no public lead time · switchgear ≈ 44 weeks · GSU ≈ 144 weeks (longest, flagged)
- schedule risk: high


## Option C: re-rate at lower voltage

_Sources: H3_electrical §2.3 (volts-per-hertz principle: run at 5/6 frequency at 5/6 voltage, same current, about 5/6 kVA; self-ventilated generator moves less cooling air; forum figures conflict, OEM re-rating required); H3 §1.3 and D_products §3.3 (LMS100 112.9 vs 115.8 MW; SGT-A45 41 vs 44 MW)_

The cheapest option is to keep everything and accept a lower rating. Magnetic flux in a generator depends on volts per hertz, so at five-sixths of the frequency you run at five-sixths of the voltage.

With the same current, that gives roughly five-sixths of the power rating.

A self-cooled generator turning slower also moves less cooling air. Engineers disagree on the exact loss, so this always needs the manufacturer's re-rating.

Even machines sold as dual-frequency have two ratings. The LMS100 makes 112.9 megawatts at 50 hertz and 115.8 at 60.

So read "dual frequency" on a listing as "two ratings", never "same output at both". Ask for both rating sheets.

**On screen:**

Option C, re-rate at lower voltage:
- volts ÷ hertz held constant: frequency 60 → 50, voltage to 5/6
- Same current → MVA about 5/6
- Shaft fan slower → less cooling air
- Rating sheets: LMS100 · 50 Hz 112.9 MW · 60 Hz 115.8 MW; SGT-A45 · 41 MW vs 44 MW
- dual frequency = two ratings


## Option D: a frequency converter

_Sources: H3_electrical §2.4 (Hitachi Energy: four 20 MW PCS6000 SFCs converting Yamama Cement's 60 Hz generators to 50 Hz; ABB PCS100 on N'Kossa II offshore vessel; ABB SureWave ~96% full-load efficiency for 250 kVA–10 MVA [OEM marketing]; trade-offs as standard engineering)_

A static frequency converter leaves the turbine and generator alone. Power electronics turn the output into direct current, then back into alternating current at the other frequency.

They're used in industry and offshore. Hitachi Energy supplied four 20 megawatt converters so a cement plant's 60 hertz generators could feed a 50 hertz production line.

But you pay on every megawatt-hour. Vendors quote about 96 percent efficiency for small units, so a few percent is lost as heat, plus harmonics to manage and space to find.

That suits islands and industrial sites. For a plant selling power to the grid, it's rarely economic.

**On screen:**

Option D, frequency converter: 50 Hz → DC → 60 Hz
- Cement plant: 4 × 20 MW, 60 → 50 Hz (Hitachi Energy)
- Offshore vessel: ABB PCS100, 60 ↔ 50 Hz
- Efficiency ≈96% (small units, vendor figure); heat losses, harmonics, footprint
- Grid-export plant: rarely economic; island plants: OK


## Option E: aero power-turbine change

_Sources: H3_electrical §2.5 (aeros with synchronous free PT: frequency choice moves to generator and controls; work content, time and cost not described by OEMs; does not apply to LM6000 PC/PD); G_products_supplement §2.3 (TM2500 DLE 34.5/34.4 MW net at 50/60 Hz); H1_models §3.4 (APR "Gen 8" dual frequency; no GE document defines Gen numbers; ask for engine, generator, combustor, trailer count, build year); H3 §1.2 (reseller claim of conversion without gear: unverified)_

Aeros like the LM2500 and TM2500 have a power turbine designed for either 3,000 or 3,600 rpm, so the frequency choice moves to the generator and the controls.

The work still covers the speed setting, a generator suited to the new frequency and voltage, auxiliary motors, protection, and an official re-rating.

GE publishes separate ratings for each frequency. A TM2500 DLE, for example, is rated about 34.5 megawatts at 50 hertz and 34.4 at 60.

Some sellers advertise dual-frequency TM2500s with generation numbers like "Gen 8". GE doesn't define those names, so ask for the engine model, generator, combustor and build year.

And remember, this path doesn't exist on an LM6000 PC or PD, where the low-pressure shaft itself drives the generator.

**On screen:**

Option E, TM2500 power turbine: 3,000 / 3,600 rpm
- Checklist: controls and speed setting · generator for that frequency and voltage · auxiliary motors · protection and metering · OEM re-rating
- GE rating, 60 Hz / 50 Hz: TM2500 DLE: 34.4 / 34.5 MW net
- Broker card: TM2500 Gen 8, dual frequency! → engine model? generator? combustor? year?
- LM6000 PC/PD flagged: doesn't apply: LP shaft is the generator drive


## Time, cost and risk

_Sources: H3_electrical §2.6 (qualitative summary table; relative column is engineering judgment, say "varies by unit and contract"; gap: no public cost/duration data); H3 §1.2 (direct-drive frames not convertible); H2_market_value §2 (lead times: LM6000 3–5 years; aeros ~40 months) and §5.5 (no public conversion cost)_

Here's the honest summary. No public source gives reliable costs or schedules for a frequency conversion on a named model. Every number must come from an OEM or packager quote.

A gearbox change is medium work with medium risk. A generator swap is technically routine, but it can be slow if a generator or transformer has to be built.

Re-rating is cheap but costs output. A frequency converter costs a lot per megawatt, and it keeps costing in losses.

An aero power-turbine change is medium work, but it needs the manufacturer's involvement from the start.

And for direct-drive frames, conversion simply isn't practical. Buy the right frequency.

Finally, compare the conversion time with the alternative. New LM6000s were quoted at three to five years in 2025, so a converted unit can still win if the discount covers the cost and the risk.

**On screen:**

Table (no public cost or schedule data · varies by unit and contract):

| Option | Work | Time | Risk |
|---|---|---|---|
| Gearbox change | medium | medium | medium |
| Generator swap | medium-high | long | schedule risk |
| Re-rate | low | short | lost output |
| Frequency converter | high per MW | medium | losses, harmonics |
| Aero power-turbine change | medium | medium | needs OEM |
| Direct-drive frame | not practical: buy the right frequency | | |

- conversion time vs new 60 Hz unit lead time: years
- discount vs conversion cost + risk


## What it means for a deal

_Sources: synthesis of scenes 2–9 (H3_electrical §8 key takeaways 1–3; H2_market_value §5.5)_

So when a 50 hertz unit is offered to a 60 hertz buyer, here's the routine.

First, identify the drive train: direct drive, geared, free power turbine, or LM6000. That alone tells you if conversion is even possible.

Second, list what has to change: gearbox, generator, auxiliary motors, and possibly the switchgear and step-up transformer.

Third, get the manufacturer to confirm the path in writing, and get the 60 hertz rating sheet. Treat any seller's "easy conversion" as a claim to verify.

Fourth, price it. The discount must cover conversion cost, extra time and risk, compared with a unit that's already 60 hertz. That's why the priority list prefers 60 hertz.

So, our two offers: the Titan 130 might work, with a gearbox change and its knock-on work. The 9HA.01 never will.

Next, we'll check whether a unit fits the buyer's actual site: heat, altitude, water, noise and the grid.

**On screen:**

- Drive train: direct, geared, free PT or LM6000?
- What changes: gearbox · generator · auxiliaries · GSU/switchgear
- OEM sign-off + 60 Hz rating sheet
- Price it: conversion cost + time vs a native 60 Hz unit
- Verdict: Titan 130: maybe · 9HA.01: no (flagged)
- Next: C5: Site fit


## Quick check

_Sources: scenes 3, 5, 6_

Quick check. Try to answer each question before the answer appears.

Q: Why can't a 50 hertz 9HA.01 simply be converted to 60 hertz?

A: It drives its generator directly at 3,000 rpm, and its turbine is designed for that speed. The 60 hertz market gets a separate, smaller model.

Q: A 60 hertz, 13.8 kilovolt generator is run at 50 hertz. Roughly what voltage can it make?

A: About 11.5 kilovolts, five-sixths of the original, because volts per hertz must stay the same.

Q: A listing says "dual frequency". What should you ask for?

A: Both rating sheets. Dual-frequency units have a different output at each frequency, and the change may still need a different generator.

That's frequency conversion. See you in the next video.
