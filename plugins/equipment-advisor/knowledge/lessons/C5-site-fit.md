---
id: C5
title: "Site fit"
video_duration: "9:31"
type: course-lesson
---

# C5: Site Fit

_Heat, altitude, megawatts at site, water, noise, the grid connection, start time and minimum load: pre-screen fit before the engineers get involved_

The same turbine can make 50 megawatts at one site and 42 at another. Nothing is wrong with it. The air is different.
By the end of this video you'll be able to turn a brochure rating into a realistic site rating, and run a quick site-fit check before a buyer's engineers spend a day on it.

## One engine, two sites

_Sources: C_permits_case_studies §2.2 (Mariposa: LM6000PC Sprint ~50 MW nominal, 481 MMBtu/h); §2.4 (La Luz: 42 MW each at 5,175 ft); §3.2 (LALUZ p.50: ISO 43,850 kW; LALUZ p.53–54: guarantee 39,191 kW at 90 °F, 18% RH, 5,100 ft)_

The Mariposa peaker in California runs LM6000 PC Sprint units rated about 50 megawatts each, near sea level.

The La Luz plant in New Mexico uses the same model, permitted at 42 megawatts each, at 5,175 feet.

GE's brochure rates the engine at about 43.9 megawatts. Its guarantee for the New Mexico site, on a 90 °F day, is about 39.2.

Same machine, three different numbers. The difference is the air, and a buyer only cares about the number at their site.

**On screen:**

Same LM6000 package, two sites:
- Coastal California, near sea level: ≈50 MW
- High desert, 5,175 ft: 42 MW
- Brochure: ISO 43,850 kW · Site guarantee (high site): 39,191 kW · 90 °F · 5,100 ft
- MW at whose site?


## ISO is a lab condition

_Sources: A_fundamentals §2.4 (UKERC p.27: ISO 15 °C, 1.013 bar, 60% RH; HB p.19, p.51: a gas turbine swallows a roughly fixed volume of air; hot, high or humid air weighs less; humidity has a much smaller effect)_

Brochure ratings use ISO conditions: 15 °C, sea-level pressure and 60 percent humidity. Real sites rarely match.

A gas turbine swallows a roughly fixed volume of air every second. Its power depends on the mass of that air.

Hot air is thinner, so each gulp weighs less, less fuel can be burned, and less power comes out.

High-altitude air is thinner too, for the same reason.

Humidity matters much less. We introduced these corrections in A4; now let's put numbers on a real site.

**On screen:**

ISO conditions: 15 °C · 1.013 bar · 60% RH · sea level
- Fixed-volume inlet: hotter air → less air mass → lower output
- Higher altitude → less mass again
- Humidity: small effect
- Tile: A4


## Hot days

_Sources: A_fundamentals §2.4 (UKERC p.28 citing GTW 2016: simple cycle +10 °C ≈ −7% power, −2.5% relative efficiency); D_products §3.6 (2017 catalog: TM2500 ISO 33.6/35.9 MW net vs ~31 MW hot day at 30 °C; siemens_gt_portfolio p.55: SGT-A45 60 Hz 44.0 → 39.6 MW at 30 °C); H5_datacenter §5 (Wärtsilä 2026 modelling at 38 °C design ambient [OEM])_

A rule of thumb: in simple cycle, every 10 °C above ISO costs about 7 percent of output.

Efficiency slips too, by about 2.5 percent of its value for the same 10 degrees.

Real data agree. GE rates the TM2500 at about 34 to 36 megawatts at ISO, but about 31 on a 30 °C day.

And the hottest afternoon is usually when power is needed most. Peakers, and data center cooling loads, peak right when turbines are weakest.

So ask the buyer for their design temperature. One vendor's data center study used 38 °C, far above ISO.

**On screen:**

Temperature 15 °C → 35 °C:
- simple cycle: ≈ −7% power per +10 °C
- efficiency ≈ −2.5% (relative)
- TM2500: 33.6–35.9 MW ISO → ≈31 MW at 30 °C
- SGT-A45 60 Hz: 44.0 → 39.6 MW at 30 °C
- July afternoon: peak demand = peak heat
- Wärtsilä modelling used 38 °C design ambient


## Altitude

_Sources: A_fundamentals §2.4 (UKERC p.28: +100 m ≈ −1.1% power, no efficiency change); C_permits_case_studies §3.2 (altitude effect: La Luz 395.5 MMBtu/h HHV and ~42 MW at 12.18 psia vs Mariposa 481 MMBtu/h and ~50 MW; inference noted in source); H5_datacenter §7 (AOGR 2026: up to −40% at 2,700 ft on a 115 °F day [vendor-adjacent]); [CALC] 1,577 m × 1.1%/100 m ≈ 17%, illustrative; [CALC] 395.5 ÷ 481 = 0.82, i.e. about 18% less heat input_

Altitude costs about 1.1 percent of output for every 100 metres above sea level, with almost no change in efficiency.

La Luz sits about 1,580 metres up. By that rule of thumb, it should lose about 17 percent, close to the roughly 15 percent drop the permits show, from about 50 to 42 megawatts at the same temperature.

The permits show why: the New Mexico engine burns about 18 percent less fuel than its California twin, because there is less air to burn it with.

That matters for data centers going up in Utah, New Mexico and other high, sunny states.

Heat and height stack up. One trade article cites losses of up to 40 percent at 2,700 feet on a 115 °F day.

**On screen:**

Altitude:
- ≈ −1.1% power per +100 m
- 1,577 m (5,175 ft): 15.8 × 1.1% ≈ 17% (illustrative)
- Fuel flow, identical engines: Mariposa 481 MMBtu/h → ≈50 MW · La Luz 395.5 MMBtu/h → 42 MW
- High-elevation US regions with data centers: Utah, New Mexico, Colorado
- hot + high: up to −40% (2,700 ft, 115 °F) · trade press


## Getting megawatts back

_Sources: A_fundamentals §2.4 (HB p.49–50: evaporative cooler, fogging; chillers cool below wet bulb; inlet cooling mainly recovers hot-day output); C_permits_case_studies §3.3 (PICO p.345: chillers use parasitic power, evaporative coolers best on dry days); §3.2 (PICO p.344: SPRINT +4% output and efficiency above 90 °F); §2.3 (Orange Grove chiller cooling tower)_

Plants claw back hot-day output by cooling the inlet air. An evaporative cooler passes the air over wet pads; it works best in dry climates.

Foggers spray a fine mist, and mechanical chillers can cool even on humid days, but chillers eat some of the plant's own power.

The LM6000 adds its own trick, SPRINT, which sprays water between its two compressors. At the Pico plant, it added about 4 percent above 90 °F.

All of these use water, or power, or both.

So check whether a site rating assumes inlet cooling, and whether the buyer has the water and space for it.

**On screen:**

Inlet cooling and SPRINT:
- Evaporative cooler: best on dry days
- Fogging; chiller with small cooling tower (parasitic power draw)
- SPRINT (spray between low- and high-pressure compressors): +4% above 90 °F (Pico)
- all use water
- not free efficiency: recovers hot-day output


## Reading a site guarantee

_Sources: C_permits_case_studies §3.2 (LALUZ p.53–54: guarantee 39,191 kW, 8,775 Btu/kWh LHV at 90 °F, 18% RH, evaporative cooling to 64.5 °F, 5,100 ft); H3_electrical §5.4 (measurement-point trap: gross at terminals, net of auxiliaries, net at GSU high side); A_fundamentals §2.4 (UKERC p.28: gross vs net ~1.8% power; degradation 2–3% from new, up to 5% between overhauls)_

A proper site guarantee states the output and heat rate. For La Luz: about 39.2 megawatts, at a heat rate of 8,775 Btu per kilowatt-hour.

And it states the conditions: 90 °F, 18 percent humidity, inlet cooling to 64.5 °F, and 5,100 feet. Change any of them and the number changes.

Then check where the power is measured: at the generator terminals, after the plant's own auxiliary loads, or after the step-up transformer. Each step loses a little.

Age matters too. Output typically degrades 2 to 3 percent from new, and up to 5 percent between overhauls, before an overhaul recovers most of it.

So for any rating, ask four things: measured where, at what ambient, at what power factor, and new or used?

**On screen:**

Site guarantee sheet:
- Output 39,191 kW · Heat rate 8,775 Btu/kWh LHV
- Conditions: 90 °F · 18% RH · evaporative cooling to 64.5 °F · 5,100 ft
- Measuring points (MW lower at each): generator terminals (gross) → after auxiliaries (net) → transformer high side
- Degradation from new: 2–3%; up to 5% between overhauls; recovers after overhaul
- MW measured where? at what ambient? at what PF? new or used?


## Water

_Sources: H5_datacenter §7 (DLE low water; water-injected units and inlet chilling use water; CCGT high; engines closed-loop radiators); C_permits_case_studies §3.11 (LALUZ p.53: NOx water ~13,400 lb/h, SPRINT up to 10,505 lb/h; PICO p.162: 655 gpm average supply, cooling tower evaporation dominates; California Water Code §13550 reclaimed water); [CALC] 13,398 + 10,505 ≈ 24,000 lb/h_

Water separates good site fits from bad ones. A DLE simple-cycle unit uses very little process water.

A water-injected unit with SPRINT is different. The La Luz guarantee allows roughly 24,000 pounds an hour per unit of demineralised water, all of it lost up the stack.

Combined cycle uses the most. The Pico plant averages about 655 gallons a minute, mostly evaporated in its cooling tower.

In dry regions, water may be scarce, regulated or required to come from recycled sources, as it was at Pico.

Reciprocating engines usually cool through closed radiators and need very little. That's one reason they win some desert data center sites.

**On screen:**

Water use:
- DLE simple-cycle: little process water
- Water-injected peaker, per unit (La Luz guarantee): NOx water ≈13,400 lb/h · SPRINT up to ≈10,500 lb/h · demineraliser skid
- Combined cycle with cooling tower (highest): Pico: 655 gpm average, most evaporated in the cooling tower
- Desert site, reclaimed-water pipe: source?
- Recip engine plant: closed-loop radiators, near-zero water


## Noise

_Sources: C_permits_case_studies §3.12 (LALUZ p.54: 85 dBA near-field at 3 ft; PICO p.101: 55 dBA day / 50 dBA night ordinance; PICO p.109: boundary 78 dBA unmitigated, 60 mitigated; PICO p.231: sound walls 8–25 ft); H5_datacenter §9 (Wärtsilä: 45–60 dBA limits at nearby homes [OEM]; Southaven residents' complaints of droning noise)_

Turbines are loud up close. GE guarantees an LM6000 package at about 85 decibels, measured one metre away.

What matters is the level at the nearest homes. Santa Clara's ordinance for the Pico plant allowed 55 decibels by day and 50 at night.

Pico met it with sound walls up to 25 feet high, cutting the noise at its boundary from 78 to 60 decibels.

Data center plants face the same rules. Limits at nearby homes typically fall between 45 and 60 decibels, and residents near xAI's Southaven plant complained of a constant drone.

So ask where the nearest homes are and whether the plant will run at night. Enclosures and silencers on a used unit may need upgrading.

**On screen:**

Noise:
- LM6000 package: 85 dBA at 3 ft
- Pico ordinance: 55 dBA day, 50 night at homes
- Sound walls 8–25 ft: boundary 78 dBA → 60 dBA
- 45–60 dBA limits at nearby homes (Wärtsilä); complaint: droning
- Checklist: nearest home? local limit? night running?


## The grid connection

_Sources: H3_electrical §3.2 and §4.4 (package generators 13.8 kV at 60 Hz; GSU up to transmission voltage, e.g. 115–138 kV; WoodMac Q2 2025: GSU ~144 weeks); H3 §7.3 (FERC 0.95/0.95 at POI; CAISO 0.95 leading / 0.90 lagging at terminals; say "typically around 0.95 leading to 0.90–0.95 lagging"); C_permits_case_studies §2.1 (PICO p.355–356: system impact study found two 115 kV breakers at other substations overstressed, needing replacement)_

Then the power has to reach the grid, or the campus. Package generators usually make about 13.8 kilovolts, and a step-up transformer raises that to transmission voltage.

That transformer can be the longest lead item on the whole project. In 2025, step-up transformers were taking around 144 weeks.

The grid operator also sets how much reactive power the plant must supply, typically a power factor range around 0.95 leading to 0.90 or 0.95 lagging. Check the generator can meet it.

And the connection study can find work far away. Pico's study found two breakers at other substations that had to be replaced.

A5 and B8 cover the electrical side in detail. For site fit, ask: what voltage, what transformer, and what does the grid operator require?

**On screen:**

Single-line diagram: generator → breaker → step-up transformer → substation → grid
- 13.8 kV (60 Hz package) → 115–138 kV
- Transformer lead time ≈144 weeks (2025)
- Capability D-curve: 0.95 leading to 0.90–0.95 lagging, set by grid operator
- Pico study: two breakers elsewhere overstressed → replaced
- Tiles: A5, B8


## Start time and minimum load

_Sources: A_fundamentals §2.9 (UKERC p.32: simple-cycle hot starts 12–30 min for frames, 5–10 min for aeros; CC hot starts 30–70 min); C_permits_case_studies §2.3 (OGEC p.2–3: full power in about 10 minutes); §3.1 (MEP-FDOC p.11: frames "not capable of operating at less than 60% capacity", aeros efficient from 25 MW, Mariposa needed a 25 MW minimum); D_products §2.2 (LM6000 DLE GT turndown 50%)_

Start time is part of site fit. Aeroderivatives in simple cycle typically make a hot start in 5 to 10 minutes; simple-cycle frames take 12 to 30.

Combined-cycle plants need 30 to 70 minutes for a hot start, because the steam side has to warm up. The Orange Grove peaker in California reaches full power in about 10.

Minimum load matters just as much. Mariposa's filing says frame units can't run below about 60 percent, while its aeros run efficiently from 25 megawatts.

And remember the DLE emissions floor from C2: around half load on many units.

So ask the buyer how often they'll start, how fast they need full power, and how low they'll run.

**On screen:**

Start time:
- aero simple cycle: 5–10 min hot start · Orange Grove: full power in about 10 min
- frame simple cycle: 12–30 min
- combined cycle hot start: 30–70 min

Minimum load:
- frame units: not below 60% capacity (Mariposa filing)
- aero: 25 MW of 50 (Mariposa needed a 25 MW minimum)
- DLE emissions floor at ~50%
- Buyer profile: starts per day? lowest load?


## What it means for a deal

_Sources: synthesis of scenes 1–10 (A_fundamentals §2.4; C_permits_case_studies §3.2, §3.11–3.12; H3_electrical §4.4, §7.3; H5_datacenter §13 takeaway 6)_

Before a buyer's engineers get involved, run a one-page site-fit check.

First, estimate megawatts at site from the design temperature and elevation. Quote that number, labelled as an estimate, and never the brochure figure alone.

Second, check water and noise: where water comes from, whether the unit needs injection or inlet-cooling water, and the noise limit at the nearest homes.

Third, check the grid side, start time and minimum load against what the buyer needs.

A unit that passes this check is worth an engineer's time. One that fails saves everyone a wasted week.

That completes Part C. Next, in Part D, we screen the offer itself, starting with every field on an offer sheet.

**On screen:**

Site-fit card (worked example: La Luz):
- Site rating: design temp + elevation
- Water + noise: source? limits?
- Grid: voltage, GSU, PF; start time; minimum load
- Stamp: pre-screened (OK)
- Next: D1: Reading an offer sheet


## Quick check

_Sources: scenes 3, 4, 6_

Quick check. Try to answer each question before the answer appears.

Q: About how much simple-cycle output is lost for every 10 °C above ISO?

A: About 7 percent.

Q: A buyer's site sits at 1,000 metres. Roughly how much output will a turbine lose from altitude alone?

A: About 11 percent, at roughly 1.1 percent per 100 metres.

Q: Two offers quote 40 megawatts. What four things do you ask before comparing them?

A: Where it's measured, at what ambient, at what power factor, and whether it's a new or used rating.

That's site fit. See you in the next video.
