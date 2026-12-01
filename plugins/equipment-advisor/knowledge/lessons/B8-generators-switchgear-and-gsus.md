---
id: B8
title: "Generators, switchgear and GSUs"
video_duration: "11:43"
type: course-lesson
---

# B8: Generators, Switchgear and Transformers in the Deal

_Air versus hydrogen cooling, voltage classes, capability curves, generator breakers and step-up transformers: checking the electrical side of a package_

The turbine gets the attention, but the generator, the switchgear and the step-up transformer decide whether the power ever reaches the buyer.
By the end of this video you'll be able to check the electrical side of an offer, spot what's missing, and know which parts can take longer to get than the turbine.

## Two "complete" packages

_Sources: H3_electrical §4.4 (GSU ≈144 weeks, WoodMac Q2 2025 via EEPower 27 Aug 2025), §5 (scope varies; GSU often optional or eBOP); A5 script (chain and lead times introduced)_

Two offers for the same LM6000, both labelled "complete package".

Offer A includes the generator, the generator breaker and switchgear, and a step-up transformer. Offer B includes the generator and controls; the rest is "by others".

In A5 we saw that a step-up transformer could take nearly three years to arrive in 2025. For many buyers, offer B's missing line is the hardest part of the whole project to source.

So the electrical scope can be worth as much as the turbine. Let's go through it piece by piece, starting with the generator.

**On screen:**

Two offers, both LM6000 PF, 60 Hz, complete package (same turbine):
- Offer A scope: generator · generator breaker and MV switchgear · step-up transformer (GSU) · controls
- Offer B scope: generator · controls; switchgear and GSU by others
- GSU ≈ 144 weeks (WoodMac, Q2 2025), longer than the turbine lead time
- Value favours offer A


## How generators are cooled

_Sources: H3_electrical §3.2 (ODP, TEAAC/CACA, TEWAC); F_generators_misc §2.3 (H2-2008 p.2: ~14× cooling, 5–6 bar, carbon seal ring; water-cooled stator); G_products_supplement §4.4 (CAT p.66, p.78: GE ranges by cooling family)_

A generator's rating is limited by heat in its copper and iron. The better the cooling, the more power a frame of a given size can carry. The simplest generators breathe outside air.

Closed air designs recirculate their own air through a cooler. TEWAC uses a water-cooled heat exchanger, which means the site must supply cooling water. TEAAC uses an air-to-air cooler.

Bigger machines fill the casing with hydrogen at around 5 to 6 bar. Siemens says it cools about 14 times better than air, but it needs shaft seals, gas purity control and careful safety practice.

The largest add water flowing through hollow stator bars.

GE's ranges at 60 hertz show the ladder: air-cooled up to about 260 MVA, hydrogen from about 280 to 710, and water-cooled up to about 875.

**On screen:**

Diagram: generator cooling, smallest to largest:
1. air: open-ventilated (ODP)
2. TEAAC / CACA: closed air, air-to-air cooler · TEWAC: closed air, air-to-water cooler
3. hydrogen: 5–6 bar, shaft seal, ≈14× air
4. water-cooled stator bars (hollow conductors)
Range (MVA, 60 Hz): air 45–260 MVA · H2 282–710 · water 408–875 (GE)


## Which generator goes with which turbine

_Sources: G_products_supplement §4.4 (CAT p.78: air-cooled paired with LM/TM2500, LM6000, LMS100, B/E/F; H2 with F/H; water with H; terminal voltages up to 21/18 kV air, 23/26 kV H2); H3_electrical §3.2 (voltages: Titan 130 6.6–13.8 kV, LM6000 13.8 kV, TM2500 13.8/11.5 kV, small sets 480 V; 2-pole vs 4-pole); H1_models §5.1 (34SG 720/750 rpm direct)_

GE pairs air-cooled generators with the LM2500, TM2500, LM6000 and LMS100, and with B, E and F frames. That covers almost everything on the priority list.

Hydrogen cooling appears on F and H frames, and water cooling on the biggest H-class machines. A hydrogen-cooled generator brings its own systems to inspect.

The rotor depends on speed. Aeros and frames turn two-pole round rotors at 3,000 or 3,600 rpm. Solar's geared sets use four-pole salient-pole machines at 1,500 or 1,800.

Gas engines turn their generators directly at engine speed, such as 720 rpm for a Wärtsilä 34SG at 60 hertz.

Voltage follows size. Package units of 10 to 60 megawatts usually generate at 11 to 13.8 kilovolts; small sets can be 480 volts; big frames go up to about 21 to 26 kilovolts.

**On screen:**

Matching: turbine → generator type.
- LM2500 / TM2500, LM6000, LMS100, B/E/F frames → air-cooled
- F and H frames → hydrogen-cooled; largest H-class → water-cooled
- Rotors: 2-pole round rotor, 3,000/3,600 rpm (aeros, frames) · 4-pole salient pole, 1,500/1,800 rpm (Solar and other geared sets)
- gas engines: many poles at 720/750 rpm (direct)
- Voltages: engines / small sets: 480 V–13.8 kV · package units 10–60 MW: 11–13.8 kV · large frames: up to 21–26 kV


## Is the generator healthy?

_Sources: H3_electrical §3.2 (Class F / Class B rise; brushless/PMG vs static), §3.3 (used-generator document list, standard practice); E_om_outages (7EA rewind at ~2,000 starts, <15,000 h, ~30 years; heaters); G_products_supplement §4.4 (CAT p.66: robotic rotor-in inspection)_

On a nameplate you'll often see "Class F insulation, Class B rise". The insulation is rated for a higher temperature than the machine normally reaches, and that gap is a reserve for long life.

Check the exciter type too. Brushless exciters need no brush maintenance; static exciters feed the rotor through slip rings and brushes.

For a used generator, ask for the paperwork: the data sheet and capability curve, test curves, recent insulation resistance and polarization index readings, any rewind history, the voltage regulator model and bearing records.

Starts matter for generators too. One 7EA generator needed a rewind after about 2,000 starts and under 15,000 hours, at about 30 years old. Users say keeping heaters on while it sits idle seems to matter.

Modern inspections can use robotic crawlers in the air gap, so the rotor doesn't have to come out. D3 and D4 cover how to brief an inspection.

**On screen:**

- Insulation: Class F insulation (rated hotter) vs Class B rise (runs cooler) = margin
- Exciters: brushless + PMG: no brushes · static: slip rings and brushes
- Documents: nameplate photo · data sheet + capability curve · open- and short-circuit curves · insulation resistance + PI readings · rewind history · AVR model · bearing records
- 7EA: rewind at ≈2,000 starts, <15,000 h, ≈30 years
- heaters while offline seem to matter
- rotor-in robotic inspection (crawler in the air gap)


## The capability curve

_Sources: H3_electrical §7.2 (capability curve boundaries; turbine limit moves with ambient), §7.3 (FERC pro forma LGIA 0.95/0.95 at POI; CAISO 0.95 leading / 0.90 lagging at terminals), §7.4 (PF 0.90/0.95 generator may not meet; GSU absorbs vars; islanded sites must supply reactive load); A5 script (MW, MVA and PF basics)_

A5 covered megawatts, MVA and power factor. Engineers draw the full story on a capability curve, sometimes called the D-curve. The outer arc is the limit set by current in the stator.

At the top, exporting reactive power, the limit is heating in the rotor's field winding.

At the bottom, absorbing reactive power, it's heating at the ends of the stator core.

Then there's the turbine's own limit, a straight line that moves left on hot days, as the turbine loses power.

Grid operators require a reactive range at full output: by default 0.95 leading to 0.95 lagging under US rules, or 0.90 lagging at the terminals in California. A generator rated at 0.95 power factor may not meet that without losing megawatts. Islanded data centers must supply all their own reactive power too.

**On screen:**

Chart: generator capability D-curve (MW horizontal, MVAr vertical, positive = exporting vars).
- Outer arc: stator current limit
- Top: field heating limit (over-excited)
- Bottom: under-excited limit: stator end heating
- Vertical line: turbine MW limit, lower on a hot day
- PF lines: 0.95 leading, 0.90 lagging (grid operator's requirement); a 0.95-PF generator's rated point falls short of the 0.90-lagging line


## The generator breaker

_Sources: H3_electrical §4.2 (GCB fault duty, IEC/IEEE 62271-37-013:2021; Siemens GMSG-GCB; standard-practice benefit), §4.3 (POWER 2 Jan 2026 citing WoodMac: breaker prices +47% since 2021, MV switchgear +50%)_

Between the generator and the transformer sits the generator breaker. It's a special breaker, because a fault fed by a generator carries a large one-sided, slowly decaying current that's hard to interrupt.

Generator breakers are tested to their own standard, IEEE C37.013, now a joint IEC and IEEE standard.

For units of 10 to 80 megawatts, they fit inside a normal-looking 15-kilovolt switchgear lineup. Siemens, for example, rates one such breaker to withstand fault currents of up to 63 kiloamps.

The practical benefit: the plant can trip or synchronize the generator on the medium-voltage side, while the transformer stays energised and keeps feeding the plant's own pumps and fans from the grid.

Prices have climbed: medium-voltage breakers were up 47 percent since 2021, and switchgear up 50 percent, according to Wood Mackenzie data.

**On screen:**

Metal-clad switchgear lineup (three cabinets), one breaker drawn out.
- Fault current: offset, decaying sine wave: large DC component
- Standards: IEEE C37.013 / IEC/IEEE 62271-37-013
- Siemens GMSG-GCB: 15 kV · for 10–80 MW machines · up to 63 kA · 4,000 A (fan-cooled)
- Single-line: generator breaker open; GSU stays energised from the grid and feeds plant motors back through an auxiliary transformer
- Prices: MV breakers +47% since 2021 · MV switchgear +50%


## The step-up transformer as a tradeable asset

_Sources: H3_electrical §4.4 (GSU role; GE eBOP brochure 2014: 2 × 42 MVA, 13.8 kV, 145 kV-class GIS; WoodMac via EEPower and POWER: demand +274%, prices +45%, ~144 weeks; brokers: remanufactured and stock units; tariffs up to 50%), §2.2 (13.8 kV vs 11.5 kV TM2500 pairing)_

The generator step-up transformer, the GSU, raises the generator's 11 to 13.8 kilovolts to transmission voltage, such as 115 or 138 kilovolts. Usually there's one per unit, or one per pair.

GE's packaged substation for TM2500s, for example, used two 42-MVA transformer containers feeding a high-voltage switchyard.

Demand for GSUs rose 274 percent between 2019 and 2025, prices rose about 45 percent, and lead times were around 144 weeks.

That makes them tradeable in their own right. Some brokers argue the shortage is partly about buyers' strict specs, because remanufactured and stock units exist for those willing to adapt.

When you match one, check four things: the low-voltage side matches the generator, the high-voltage side matches the grid, the MVA is at least the generator's, and the frequency is right.

**On screen:**

- GSU transformer: 13.8 kV in → 138 kV out
- Packaged substation: 2 × 42 MVA GSU containers for TM2500s → 145 kV-class GIS (GE 2014)
- Trends: GSU demand +274% (2019–2025) · GSU prices +45% since 2019 · lead time ≈ 144 weeks
- remanufactured and stock units · tariffs up to 50% on some imports
- Nameplate match: LV kV = generator kV · HV kV = grid kV · MVA ≥ generator MVA · Hz


## Frequency on the electrical side

_Sources: H3_electrical §2.2–2.3 (volts-per-hertz; 13.8 kV at 60 Hz vs 11.5 kV at 50 Hz; GE 2014 eBOP: 42 vs 35 MVA; 35/42 ≈ 5/6 derived; auxiliaries list; "dual frequency = two ratings")_

A generator built for 60 hertz can't simply run at 50 at full voltage. To keep the magnetic flux in its iron within limits, the voltage has to fall in step, from 13.8 to about 11.5 kilovolts.

GE's TM2500 substation shows the result: 42 MVA transformers at 60 hertz, but 35 MVA at 50. That's about five-sixths, as the physics predicts.

Every motor, fan, instrument transformer and relay setting in the package was also chosen for one frequency.

So "dual frequency" on a generator means two ratings, never the same output at both. C4 covers conversions.

**On screen:**

- Volts/hertz held constant: 13.8 kV · 60 Hz generator → ≈ 11.5 kV at 50 Hz
- GSUs: 60 Hz TM2500: 42 MVA, 13.8 kV vs 50 Hz TM2500: 35 MVA, 11.5 kV; 35/42 ≈ 5/6 (derived)
- Check auxiliaries: motors, fans, CTs, VTs, relays
- dual frequency nameplate = two ratings (C4)


## Matching scope, and where the megawatts are measured

_Sources: H3_electrical §5.1–5.4 (package vs eBOP vs turnkey; Titan 130 package list; GE "balance of plant equipment excluded"; PROENERGY Jan 2026 brochure: 48,972 kW net at HV bushings; measurement-point trap)_

Scope varies by vendor, so compare line by line. The generator, its exciter and regulator, the unit controls and generator protection are nearly always in the package.

The generator breaker, the switchgear, the step-up transformer, the high-voltage breaker and the auxiliary transformer are often optional, or sold separately as electrical balance of plant.

Turnkey offers bundle everything up to the grid connection, at a turnkey price.

Watch where the megawatts are measured: gross at the generator terminals, net after the plant's own auxiliaries, or net at the high-voltage side of the transformer, after its losses.

ProEnergy, for example, quotes its PE6000 at 48,972 kilowatts net, measured at the high-voltage bushings. That's a different number from a gross terminal rating, and the differences are several percent.

**On screen:**

Table: scope.

| Usually in the package | Often optional or electrical balance of plant | Turnkey |
|---|---|---|
| generator, exciter/AVR, unit controls, generator protection, auto-synchronizer, DC batteries | generator breaker / MV switchgear, GSU, HV breaker, auxiliary transformer, MCCs, grounding, cables | everything to the grid connection |
Measurement points (output slightly lower at each): gross at generator terminals → net of auxiliaries → net at GSU high side
- ProEnergy PE6000: 48,972 kW net, after auxiliaries and GSU losses, at the HV bushings


## Electrical history as a condition signal

_Sources: H3_electrical §6.3 (IEEE PSRC J20, Apr 2024: 6 pu vs 5 pu; GSU destroyed after second 180° event; increasing out-of-phase events); H5_datacenter §3 (SemiAnalysis: xAI Colossus 1 10–20 MW jitters, torsional modes, 150 MW Megapacks; GE Vernova: EMT studies, torsional protection, batteries); A5 script (synchronizing limits)_

A5 covered the synchronizing limits. Here's why the history matters. In an IEEE worked example, closing a breaker 180 degrees out of phase drives about six times rated current, more than the generator is braced for.

An IEEE working group reports a rising number of these events damaging generators and transformers. One transformer was damaged by one event and destroyed by a second.

Data centers add a new stress. At xAI's first Memphis site, analysts at SemiAnalysis reported AI loads jumping by 10 to 20 megawatts several times a second, twisting turbine-generator shafts and eating into their life.

xAI added batteries. GE recommends detailed electrical studies, torsional protection and monitoring for such sites.

So for any used unit, ask for event logs and the inspection reports that followed any trip, fault or bad synchronization, and ask what duty it served.

**On screen:**

- Event log: out-of-phase synchronization, 180°; current 6 per unit, above 5 per unit: design bracing (flagged)
- one GSU failed after a 180° event, destroyed by a second
- AI load: 10–20 MW jitters, several times a second (xAI Colossus 1); turbine-generator shaft torsion
- Battery smooths the load · EMT studies · torsional protection · monitoring
- Checklist: event logs · post-event inspection reports · torsional study


## What it means for a deal

_Sources: synthesis of scenes 1–10 (H3_electrical §8 key takeaways)_

When an offer lands, list the electrical scope line by line: generator, breaker, switchgear, step-up transformer, auxiliary transformer. "Complete" means nothing until you've seen that list.

Then match the generator to the buyer: kilovolts, frequency, MVA and power factor against the grid's requirements. A 0.95 power factor machine or a 50 hertz rating can kill an interconnection.

Ask for the documents that prove condition: the capability curve, test results, insulation readings, rewind history and event logs.

And price the electrical kit properly. A package that comes with its own documented transformer and switchgear can be worth far more than the turbine alone, because those can take longer to get than the turbine.

That completes the machine families. In Part C we turn to the buyer, starting with how data centers use on-site power.

**On screen:**

Deal checklist:
- Scope line by line: GCB? switchgear? GSU? aux transformer?
- Match kV, Hz, MVA, PF to the buyer's grid
- Documents: curves, test results, rewind and event history
- Offer A favoured: GSU included = schedule saved
- Next: C1: Powering data centers


## Quick check

_Sources: scenes 2, 6, 8_

Quick check. Try to answer each question before the answer appears.

Q: Why do large generators use hydrogen instead of air for cooling?

A: Hydrogen carries heat away far better, about 14 times better according to Siemens, so the same frame can carry more power.

Q: What's one practical benefit of a generator breaker?

A: The generator can be tripped or synchronized while the step-up transformer stays energised and keeps feeding the plant's auxiliaries.

Q: A 60 hertz, 13.8 kilovolt generator is run at 50 hertz. What happens to its voltage?

A: It must drop to about 11.5 kilovolts, and its MVA rating usually falls too, roughly to five-sixths, subject to the maker's re-rating.

That's generators, switchgear and transformers. See you in the next video.
