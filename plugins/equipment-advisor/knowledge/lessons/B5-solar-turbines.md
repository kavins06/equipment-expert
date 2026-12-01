---
id: B5
title: "Solar Turbines"
video_duration: "9:43"
type: course-lesson
---

# B5: Solar Turbines

_Taurus, Mars and Titan 130, 250 and 350: the 5 to 39 megawatt class, and why data centers are buying them by the dozen_

Solar Turbines, part of Caterpillar, leads the small industrial turbine class, and its Titan 250 and 350 are on the priority list.
By the end of this video you'll know the Solar ladder, how the machines are built, and what to check on a used Solar listing.

## Seven Titans in Mississippi

_Sources: H5_datacenter §8 (Tom's Hardware, 18 Sep 2025: 7 Titan 350 at Southaven, SMT-130 ~16 MW at Colossus 1), §6; H1_models §1.7 (Stella Power, Business Wire 4 Aug 2026, index only; 90 s is a marketing claim)_

In 2025, xAI was running seven Solar Titan 350s, each over 35 megawatts, at a plant in Southaven, Mississippi, to power its data center across the state line in Memphis.

Its first Memphis site used Solar SMT-130 packages, about 16 megawatts each.

And in 2026 an independent power producer ordered a large fleet of Titan 130-based packages for data centers, advertised at over 16 megawatts each and about 90 seconds to full load. That last figure is a marketing claim.

Solar sells small blocks that buyers stack by the dozen. Let's see what's inside them.


## The Solar ladder

_Sources: H1_models §1.3 (Solar Turbines power-generation pages via search index, Nov 2026; efficiencies calculated from heat rate), §1.1 (source caveat)_

Solar's generator sets climb in steps. The Taurus 60, 65 and 70 cover roughly 6 to 8 megawatts.

The Mars 100 is about 11 megawatts.

The Titan 130 is about 16.5.

At the top sit the Titan 250 at about 23 megawatts and the Titan 350, offered at 34 or 38. Efficiency rises with size, from about 32 percent at the bottom to about 40 percent at the top.

Even Solar's own pages disagree in places: the Taurus 70 appears as 8,180 kilowatts on one page and 7,965 on another, probably different packages.

And Solar's website blocked our downloads, so these figures come from its product pages as indexed online. Always check the current datasheet before quoting one.


## One shaft or two?

_Sources: H1_models §1.2 (Solar ratings table, index only: Mars, Titan 250 and 350 two-shaft only; Taurus and Titan 130 single-shaft for power generation), §8_

Solar builds two kinds of engine. In a single-shaft engine, the compressor, the turbine and the drive to the generator all share one shaft. That suits a generator, which always turns at one speed.

Solar offers the Taurus models and the Titan 130 as single-shaft engines for power generation.

The Mars 100, Titan 250 and Titan 350 come only as two-shaft engines, with a free power turbine.

Two-shaft engines are built to drive pipeline compressors at varying speeds, and Solar uses the same engine in both markets. That's why so many used Solar units come out of oil and gas.

A compressor-drive history isn't bad in itself. But the package around the engine is different, so when a seller says "Titan 250", ask what it was driving before.


## The gearbox sets the frequency

_Sources: H1_models §1.2, §1.5 (gps_titan130: epicyclic gearbox 1,500/1,800 rpm, PT max 11,220 rpm); H3_electrical §1.2, §3.2 (Solar Titan 130 sheet ©2009: salient-pole 4-pole generator, 6,600–13,800 VAC, ODP/TEAAC/TEWAC, Class F/B rise, PMG exciter)_

Solar's turbines spin fast. The Titan 130's power turbine is rated up to about 11,000 rpm.

Every Solar generator set uses an epicyclic gearbox to bring that down to 1,500 rpm for 50 hertz or 1,800 for 60 hertz. So each model can be built for either frequency.

At those speeds the generator has four poles. On the Titan 130 it's a salient-pole machine, with its poles sticking out like the spokes of a wheel.

Generators run from 6.6 to 13.8 kilovolts, with open, air-to-air or air-to-water cooling, and a brushless exciter. B8 explains what those choices mean.

But "can be built for either" doesn't mean "can switch". The gearbox and generator are made for one frequency. C4 covers what a change involves.


## Inside the Titan 130

_Sources: H1_models §1.3, §1.5 (gps_titan130, undated, probably pre-2015; Solar page index only for 16,530 kWe); H5_datacenter §8 (SMT-130, PGM130 package names)_

The Titan 130 has a 14-stage compressor with a pressure ratio of about 17 to 1.

Its annular combustor comes in two versions: a conventional one with 21 fuel injectors, or Solar's low-emissions SoLoNOx with 14.

It runs on natural gas, or as a dual-fuel unit on gas and diesel.

Watch the rating. An older Solar sheet rates the Titan 130 at 15 megawatts; the current page says about 16.5. Used listings will show both, so ask which build and rating the unit has.

You'll also see package names like SMT-130 and PGM130. They're packages built around the same Titan 130 engine.


## Titan 250 and Titan 350

_Sources: H1_models §1.3, §1.4 (Turbomachinery Magazine 1 Jul 2014; Titan 250 spec 2008 preliminary; Solar pages index only), §1.7 (Titan 350 introduced 2022)_

The Titan 250 is a two-shaft engine with a 16-stage compressor and a pressure ratio of about 24 to 1.

A two-stage gas-producer turbine fires at about 1,200 °C, and a three-stage power turbine drives the load. The first unit started in 2009, driving a pipeline compressor in Tennessee.

Solar says it gives 50 percent more power than the Titan 130 in the same footprint. As a generator set, that's about 23 megawatts at roughly 39 percent.

The Titan 350 arrived in 2022. It's Solar's newest and largest engine.

Its generator ratings are 34 and 38 megawatts. You'll also see 35 and 39: those are shaft ratings for compressor drive, not a bigger machine.


## SoLoNOx and the half-load floor

_Sources: H1_models §1.6 (Solar pages index only: SoLoNOx 9/15/25 ppm); B_emissions §2.7 (PI p.12: SoLoNOx 60–100% load on gas, 65–100% liquid; BC p.64: Titan 130 minimum continuous load 7.7 of 14.8 MW); H5_datacenter §3 (DLE emissions floor ~half load)_

SoLoNOx is Solar's name for dry low emissions. On the Titan 250 and 350 it's offered in 9, 15 or 25 parts per million builds, and which one a unit has can decide a permit.

But it only stays in low-emission mode at higher loads. One industry guide puts that at 60 to 100 percent load on gas.

Below that, the controls go richer to keep the flame stable, and both NOx and carbon monoxide rise.

A British Columbia emissions report lists Solar minimum continuous loads of about half the rating. For a Titan 130, at an older 14.8-megawatt rating, that's 7.7 megawatts.

That matters for data centers. With spare units running in parallel, each machine may sit at part load, close to that floor. C2 covers what permits require.


## Why data centers like Solar

_Sources: H1_models §1.7 (Solar 'Data Center Power' line, index only); H5_datacenter §13 item 9 (bridge fleets return to market); H2_market_value §6 (popular, still-supported fleets incl. Solar Titan/Taurus easier to resell, service and finance); H5_datacenter §5 (N+1 logic), §6.1 (AOGR 2026: industrial turbines rugged, fuel tolerant, 5–10 min cold start, 32–38%); H1_models §1.7 (Cleanview tracker, index only, unverified), §1.1 (oil and gas uses)_

Unit size is the first reason. With 16 to 38 megawatt blocks, a buyer can add one spare unit for redundancy without buying a huge machine that sits idle.

Industrial turbines like Solar's are known as rugged and fuel-tolerant. One 2026 industry article puts them at 5 to 10 minutes from cold to full power, and 32 to 38 percent efficient.

Solar fleets are also widely supported after decades in oil and gas, and well-supported fleets are easier to service, resell and finance.

A third-party tracker lists 48 Titan 350s across four behind-the-meter plants, and a Titan 250 plant for Meta in Utah, expected in 2027. Treat tracker counts as unverified until you see a permit.

Solar now markets a dedicated data center power line. As bridge projects connect to the grid, expect some of these fleets to come back onto the secondary market.


## Reading a used Solar listing

_Sources: H2_market_value §5 (Taurus 65 listing: 80,200 package hours vs 2,700 engine hours); H1_models §1.3, §1.6, §8; H5_datacenter §13 (site rating)_

Here's a real pattern from a used listing: a Taurus 65 package with 80,200 hours, but only 2,700 on its engine. Solar engines get exchanged, so package hours and engine hours tell different stories.

Then ask four questions. Was it built as a generator set, or is it a compressor-drive unit? What rating is on the plate? Which SoLoNOx level? And what frequency are the gearbox and generator?

Check the generator nameplate for frequency and voltage. A 50 hertz, 11 kilovolt package is a different product for a 60 hertz buyer.

And quote the buyer's site rating, not the ISO number. Heat and altitude cut turbine output, as A4 and C5 explain.


## What it means for a deal

_Sources: synthesis of scenes 1–9 (H1_models §1, §8; B_emissions §2.7; H2_market_value §5)_

When a Solar offer arrives, name the model and the rating together. A Titan 130 might be 15 or 16.5 megawatts; a Titan 350 might be 34 or 38, or 39 if someone quoted shaft power.

Second, if it's a Mars, Titan 250 or 350, it's a two-shaft engine and may have driven a compressor. Confirm it's a generator package, with the right gearbox and generator.

Third, check the SoLoNOx build, 9, 15 or 25 parts per million, and remind the buyer that emissions only hold above roughly half load.

Then get the engine serial number and its hours separately from the package, and check every number against Solar's current datasheet.

Next, we scale up a hundredfold: heavy-duty frames, from the 6B to the H-class.


## Quick check

_Sources: scenes 3, 4, 7_

Quick check. Try to answer each question before the answer appears.

Q: Which Solar models are offered only as two-shaft engines?

A: The Mars 100, Titan 250 and Titan 350.

Q: How does one Solar model serve both 50 and 60 hertz?

A: Through its gearbox and generator: 1,500 rpm for 50 hertz, or 1,800 for 60 hertz.

Q: Why might a SoLoNOx unit break its emissions limits in a data center?

A: If it runs below roughly half load, NOx and carbon monoxide rise.

That's Solar Turbines. See you in the next video.
