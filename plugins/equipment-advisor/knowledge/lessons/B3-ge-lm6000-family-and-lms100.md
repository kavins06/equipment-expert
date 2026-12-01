---
id: B3
title: "GE LM6000 family and LMS100"
video_duration: "11:51"
type: course-lesson
---

# B3: GE LM6000 Family and LMS100

_PA to PH, SPRINT, DLE versus water injection, and the big intercooled LMS100: the most-traded peaker engine, variant by variant_

More than 1,500 LM6000s have been sold. It's the engine you'll be offered most often, and the letters after its name matter more than any other detail.
By the end of this video you'll be able to decode an LM6000 variant, explain SPRINT and DLE, and know where the LMS100 fits.

## Two "LM6000s"

_Sources: G_products_supplement §2.4 (CAT p.76: LM6000 PC SAC Sprint 50.7/51.1 MW, 25 ppm; PF DLE 45.4/45.3 MW, 15 ppm)_

Here's an LM6000 PC SPRINT, rated about 51 megawatts at 60 hertz. It uses a conventional combustor with water injection to hold NOx to 25 parts per million.

And here's an LM6000 PF DLE, rated about 45 megawatts. It reaches 15 parts per million NOx with no water at all.

The first makes more power, but it needs a water-treatment plant and a permit that allows its emissions.

Same engine family, same broker phrase, "LM6000, about 50 megawatts". But they suit different buyers, and they're worth different money. Let's decode them.

**On screen:**

Two offer sheets:
- A: LM6000 PC SPRINT · SAC · 51.1 MW (60 Hz) · 25 ppm with water injection; plus water tank and pump, cost: water treatment, permits
- B: LM6000 PF DLE · 45.3 MW (60 Hz) · 15 ppm, no water

Same name? → different combustor · different permit · different buyer


## Inside the LM6000

_Sources: G_products_supplement §2.4 (LMA p.1: CF6-80C2 derived, LP turbine shaft at 3,600 rpm, no free PT, bare engine 7,411 kg; BH21 p.3 stage counts); D_products §2.2 (wiki_lm6000 "from either end"; sec_lm6000_exhibit Att. 1: 13.8 kV, 60 Hz, air-cooled, brushless); H3_electrical §2.5 (50 Hz LM6000 uses gearbox)_

The LM6000 comes from GE's CF6-80C2 airliner engine, again with its big fan removed.

It has two spools, one inside the other. The high-pressure spool has a 14-stage compressor and a two-stage turbine. The low-pressure spool has a five-stage compressor and a five-stage turbine.

Here's the clever part: the low-pressure shaft itself drives the generator, at 3,600 rpm. That's exactly right for a two-pole, 60 hertz generator, and power can be taken from either end of the shaft.

So unlike the LM2500, the classic LM6000 has no separate power turbine.

The bare engine weighs only a little over seven tonnes. A 50 hertz LM6000 needs a gearbox to reach 3,000 rpm at the generator.

**On screen:**

Cutaway, LM6000 (from a CF6-80C2 turbofan, fan removed):
- Outer high-pressure spool: 14-stage HP compressor, 2-stage HP turbine (fast)
- Inner low-pressure spool: 5-stage LP compressor, 5-stage LP turbine (slower)
- Generator on the front end of the LP shaft: LP shaft 3,600 rpm = 60 Hz, 2-pole
- LM2500 (free power turbine with gap) vs LM6000 (no separate power turbine)
- bare engine ≈ 7.4 t; 50 Hz: gearbox


## The letters: PA to PH

_Sources: D_products §2.2 (scribd_lm6000_engine_session p.115–121, p.148, p.173–174 lease pool list by combustor); G_products_supplement §2.4 (CAT p.77 PF+ ratings; BH25 p.3, p.5 PF+ 3,930 rpm)_

LM6000 variants are named with two letters. The first production versions, the PA and PB, made around 40 megawatts.

The PC and PD came next, around 43 to 45. A handy pattern: the PA, PC and PG use the conventional combustor with water injection, and the PB, PD, PF and PH are dry low emissions.

SPRINT lifted the PC and PD to about 50 megawatts, and the PF brought DLE down to 15 parts per million.

The PG and PH reach about 55 to 60 megawatts by spinning the low-pressure spool faster, at 3,930 rpm. That's no longer synchronous speed, so they need a gearbox at either frequency.

Today GE sells the PF plus, rated about 54 to 57 megawatts depending on the configuration, sometimes under the VELOX name. Baker Hughes packages LM6000s too, with its own ratings.

**On screen:**

Stepped chart, output vs year (x: 1985–2025, y: 35–60 MW):
- PA, PB ~40 MW
- PC, PD ~43–45 MW
- SPRINT lifts PC/PD to ~50 MW; PF: 15 ppm
- PG (SAC) / PH (DLE) ~55–60 MW; LP 3,930 rpm; gearbox at 50 and 60 Hz
- PF+ 54–57 MW, VELOX

Legend: SAC (water): PA, PC, PG · DLE: PB, PD, PF, PH
Packagers: Baker Hughes, GE


## SPRINT: a hot-day booster

_Sources: D_products §2.2 (sec_lm6000_exhibit Att. 1 Option C: SPRINT spray locations, 8th-stage bleed air, up to 50.0 MW ISO, ~22 gpm; scribd_lm6000_engine_session p.25 stage-0 erosion at ~55,000 h TSN); A3 (SPRINT)_

A gas turbine loses power on hot days, because warm air is thinner. SPRINT is GE's answer for the LM6000.

It sprays a fine mist of demineralised water into the air at the engine inlet and between the two compressors. As the droplets evaporate they cool the air, so the compressor pushes more mass.

In GE's 2008 contract for three LM6000 PD SPRINT units, SPRINT raised the rating to up to 50 megawatts at ISO conditions, using about 22 gallons of water a minute.

The cost is wear. GE's depot found SPRINT water eroding the first compressor blades, seen at around 55,000 hours. On a used unit, ask whether it was run with SPRINT and how the blades looked at the last inspection.

**On screen:**

Diagram, SPRINT:
- Hot day: airflow thins, MW drops
- Mist nozzles at the inlet bellmouth and between the LP and HP compressors
- MW back up to 50.0 MW (ISO, PD SPRINT); ≈ 22 gpm demineralised water
- Stage-0 compressor blade leading-edge erosion: seen at ~55,000 h


## DLE versus water injection

_Sources: D_products §2.2 (scribd_lm6000_engine_session p.9, p.137; sec_lm6000_exhibit MID-TD-0000-1 fuel spec), §3.2 (2017 catalog GT turndown SAC 25%, DLE 50%); G_products_supplement §2.4 (CAT p.57 H2 35%/100%; CAT p.44 flange-to-flange SAC to DLE); A_fundamentals (UKERC p.21: water injection costs LM2500/LM6000 1.4–1.9 points)_

Water-injected units hold 25 parts per million NOx on gas. DLE units reach 25, or 15 on the PF, with no water. Water injection also costs about one and a half to two points of efficiency.

But DLE is fussier. GE's fuel spec for the LM6000 DLE asks for a tight Wobbe range and gas with at least 50 degrees Fahrenheit of superheat, so no liquids reach the premixers.

DLE also needs higher load to stay clean. GE lists turndown to 25 percent load for the water-injected engine, but only 50 percent for DLE.

On hydrogen, GE quotes up to 35 percent for DLE and up to 100 percent for the conventional combustor.

GE does offer conversions from water injection to DLE. Whether a buyer needs one depends on the permit, which is the subject of C2.

**On screen:**

Combustor comparison (LM6000):

| | SAC + water | DLE |
|---|---|---|
| NOx (gas) | 25 ppm | 15 ppm (PF) |
| Turndown | down to 25% load | down to 50% |
| Hydrogen | up to 100% H2 | up to 35% H2 |

DLE fuel-quality warning: Wobbe 40–60, ≥50 °F superheat
SAC → DLE conversion offered. Related: C2


## Why it's the peaker of choice

_Sources: D_products §2.2 (gev_lms100_page 2026 fleet; 2017 catalog 5-min start, 50 MW/min; scribd_lm6000_engine_session p.12 ORAP profiles, p.173–174 lease pool); H2_market_value §2 (IEEE Spectrum, 20 Oct 2025)_

Why is the LM6000 traded so much? Scale, to start: GE reports more than 1,500 units sold and about 60 million operating hours.

It starts in about five minutes and ramps at roughly 30 to 50 megawatts a minute, which is exactly what peaking plants and data centers want.

Fleet data from 2010 show a typical LM6000 running about 2,900 hours and 106 starts a year: classic peaking duty, with many starts and fewer hours.

Support is deep. There are lease-engine pools and several authorised service shops, so an LM6000 owner can swap an engine instead of waiting for a repair.

And new ones are hard to get. In late 2025, lead times for a new LM6000 were reported at three to five years. That's why a good used unit sells.

**On screen:**

- 1,500+ units sold · ~60 million hours (2026)
- Start curve: 0 to full in 5 minutes; ramp ≈30–50 MW/min

Scatter, starts per year vs hours per year (ORAP 2010):
- LM2500: 5,014 h, 37 starts
- LM6000: 2,945 h, 106 starts
- LMS100: 1,308 h, 175 starts

Lease-engine swap; lease pool: SAC PC 13 · DLE PD 5 · DLE PF 2 (2010)
new LM6000: 3–5 years (Oct 2025)


## A real contract, line by line

_Sources: D_products §2.2, §3.4–3.5 (sec_lm6000_exhibit Att. 1, Att. 6, Art. 10–14)_

A real contract shows how these engines are bought. In 2008 GE sold three LM6000 PD SPRINT DLE units for a plant in Peru, and the contract was filed publicly.

The guarantee was 47,925 kilowatts at a heat rate of 8,355, but at stated site conditions: 89.8 °F outside air, chilled to 46 °F at the inlet. That's different from the ISO rating of up to 50 megawatts.

If the units fell short, GE paid 785 dollars for every kilowatt missing, and 13,550 dollars for every Btu per kilowatt-hour of heat rate above the guarantee.

The warranty ran 12 months after the guarantees were met, 8,000 fired hours, or 30 months after the units were ready to ship, whichever came first.

So when a seller offers a "guarantee", ask: at what conditions, measured how, and with what remedy? D6 covers performance tests in detail.

**On screen:**

Guarantee sheet (Attachment 6):
- 3 × LM6000PD-SPRINT DLE · Caleta Cruz, Peru · 2008
- Guaranteed: 47,925 kW · 8,355 Btu/kWh at 89.8 °F ambient, inlet chilled to 46 °F, 120 ft (vs ISO: up to 50.0 MW)
- Penalties: $785 per kW short; $13,550 per Btu/kWh over
- Warranty: 12 months after guarantees · 8,000 fired hours · 30 months after ready-to-ship: whichever first

Related: D6


## Where LM6000s wear

_Sources: D_products §2.2 (scribd_lm6000_engine_session p.24–55, p.57, p.103–111: depot findings and field inspection limits); E_om_outages §2.6 (HB p.78–79; AERO p.30–32: HPC dovetails, 4B bearing transport damage, LPT mid-shaft)_

GE's own depot data show where LM6000s wear: guide-vane bushings around 31,000 hours, and burning on the first turbine nozzles around 28,000.

On some engines, last-stage low-pressure turbine blades separated around 40,000 hours.

Compressor blade dovetail problems in stages three to five led GE to change the blade material to Inconel 718. Ask whether a used engine has the updated parts.

One bearing story is worth remembering: an LM6000 bearing was damaged while the engine wasn't running, because it was trucked without an air-ride trailer. Transport history matters.

GE sets borescope limits so parts last to the next look: every 4,000 hours, 450 cycles or once a year, whichever comes first. Ask for those reports. D3 shows how to read them.

**On screen:**

Engine cutaway, weak spots:
- variable inlet guide-vane bushings: ~31,000 h
- HPT stage-1 nozzle trailing-edge burning: ~28,000 h
- LPT stage-5 blade shank separation: ~40,000 h
- HPC stages 3–5 dovetails → blade material changed to Inconel 718
- No. 4B bearing (flaking at 6 and 12 o'clock): damaged in transport without an air-ride truck
- borescope: 4,000 h / 450 cycles / yearly


## The LMS100: frame meets aero

_Sources: D_products §2.1 (scribd_lms100_tech_specs p.2–6; gev_lms100_factsheet 2025; conflict note on 500 vs 50 MW/min); G_products_supplement §2.5 (CAT p.56, p.77: exhaust 419/414 °C)_

The LMS100 mixes the two families. Its first compressor comes from GE's 6FA heavy-duty frame, and its air then passes through an intercooler before the main compressor.

The core, which GE calls the supercore, uses a compressor based on the same CF6-80C2 as the LM6000, and pushes the overall pressure ratio to about 42 to 1. Cooler air means less compressor work.

A five-stage power turbine drives the generator at 50 or 60 hertz with no gearbox.

The result: about 113 to 116 megawatts at 43 to 44 percent net efficiency, an eight-minute start, and a ramp of 50 megawatts a minute. Some GE sheets print 500; that's a typo.

The trade-off is a cool exhaust, around 415 °C, so adding a steam cycle gains less: about 137 megawatts and 52 percent in a one-by-one plant.

Maintenance counts actual fired hours, with no multipliers for starts: hot section at 25,000 hours and overhaul at 50,000. It's not on your priority list, but you'll see them on the market.

**On screen:**

Schematic, LMS100 (parts coded heavy-duty vs aero origin):
- Low-pressure compressor (heavy-duty, from the 6FA frame) → intercooler → back
- Supercore (aero): HP compressor, combustor, HP turbine; pressure ratio ≈ 42:1
- 5-stage power turbine → generator: 3,000 or 3,600 rpm, no gearbox
- LMS100 PA+: 112.9 / 115.8 MW · 43.0 / 43.9% net (50/60 Hz, 2025); stopwatch 8 min; 50 MW/min
- Exhaust ≈ 414–419 °C; 1x1 combined cycle: 137 MW, 52%
- Supercore swap: hot section 25,000 h · overhaul 50,000 h, fired hours


## Cousins and look-alikes

_Sources: H2_market_value §8 (ProEnergy PE6000, IEEE Spectrum 20 Oct 2025; TechRepublic 17 Dec 2025); G_products_supplement §6.2 (CAT p.76 vs BH21 p.5); H3_electrical §6.5 (SSS Clutch TVA case study, 2022)_

You'll also meet look-alikes. ProEnergy's PE6000 takes retired CF6-80C2 airline cores, overhauls them and adds new low-pressure parts, for about 48 megawatts. It has built 75 packages since 2020.

Packagers rate the same engine differently. GE lists the PF DLE at 45.4 megawatts net; Baker Hughes lists its PF generator set at 43.3, on a different basis.

And some LM6000s have a clutch between turbine and generator, so the generator can keep spinning as a synchronous condenser, supporting grid voltage with the turbine shut down. TVA runs units this way.

So always ask who packaged the unit, and on what basis its rating is quoted.

**On screen:**

Cards:
- ProEnergy PE6000: rebuilt CF6-80C2 cores + new LP parts · ~48 MW · 75 packages since 2020
- Same PF, two numbers: GE 45.4 MW net vs Baker Hughes 43.3 MWe (no losses)
- LM6000 + clutch = synchronous condenser (TVA): clutch disengaged, generator keeps spinning

Basis checklist: packager · net or gross · losses · Hz


## What it means for a deal

_Sources: synthesis of scenes 1–10 (D_products §2.2; G_products_supplement §2.4; H2_market_value §5)_

When an LM6000 offer arrives, decode the letters first. PA, PC and PG mean water injection; PB, PD, PF and PH mean dry low emissions. Most data center permits today point toward DLE.

Second, if it has SPRINT or water injection, the buyer needs demineralised water on site, and you need the compressor blade history.

Third, check the drive train. PG, PH and PF plus units, and any 50 hertz unit, have a gearbox, which is one more component to inspect.

Then ask for the records that set value: engine serial number, hours and cycles, hours on liquid fuel, borescope reports and which service bulletins have been done.

Next, we cross to Siemens: the SGT-800, the SGT-600 and 700, and the RB211-based SGT-A35.

**On screen:**

Deal cards:
1. Decode the letters: SAC (PA/PC/PG) or DLE (PB/PD/PF/PH)
2. SPRINT or water injection = water supply + erosion history
3. PG/PH/PF+ and 50 Hz units have gearboxes

Checklist: engine S/N · hours & cycles · liquid-fuel hours · borescopes · SBs done
Next: B4: Siemens


## Quick check

_Sources: scenes 2, 3, 4_

Quick check. Try to answer each question before the answer appears.

Q: What drives the generator on a classic LM6000 PC or PD?

A: The low-pressure shaft itself, at 3,600 rpm. There's no separate power turbine.

Q: Which LM6000 letters indicate dry low emissions combustion?

A: PB, PD, PF and PH.

Q: What does SPRINT do, and what does it cost the engine?

A: It sprays water mist into the compressor to add power on hot days, but it can erode the front compressor blades.

That's the LM6000 and the LMS100. See you in the next video.
