---
id: B2
title: "GE LM2500 family and TM2500"
video_duration: "10:46"
type: course-lesson
---

# B2: GE LM2500 Family and TM2500

_LM2500, LM2500+, +G4, XPRESS and the trailer-mounted TM2500: how to tell the variants and vintages apart_

The LM2500 is one of the most common gas turbines on earth, and its trailer version, the TM2500, is a favourite for fast power.
By the end of this video you'll know which LM2500 you're being offered, what changed between generations, and what to ask before you quote it.

## "TM2500 Gen 8, ready to ship"

_Sources: H1_models §3.4 (APR Energy TM2500 GEN8 brochure, index only; no GE definition of "Gen 4/6/8")_

A broker sends you this: "TM2500 Gen 8, 35 megawatts, ready to ship." It sounds precise. It isn't.

"Gen 8" is a label used by a rental fleet operator. We found no GE document that defines a Gen 4, Gen 6 or Gen 8.

To know what you're looking at, you need five facts: the engine model, the combustor type, the generator, the number of trailers and the build year.

To read those facts, you need to understand the engine underneath: the LM2500.

**On screen:**

Broker email, subject: TM2500 Gen 8 – 35 MW – ready to ship (Gen 8 flagged with a question mark)
Checklist:
- Engine model?
- SAC or DLE?
- Generator model?
- Trailer count?
- Build year?

TM2500 two-trailer silhouette under the email.


## Inside the LM2500

_Sources: H1_models §3.1 (GE Aerospace 2006 backgrounder; Wikipedia LM2500 spec table); H3_electrical §1.2 (Baker Hughes 2025 PGT25/LM2500 brochure)_

The LM2500 is a land and marine version of GE's CF6 aircraft engine, with the big fan removed.

Air enters a 16-stage compressor. The inlet guide vanes and the first six stages of stators can swivel, to keep airflow right at different speeds.

It burns in an annular combustor with 30 fuel nozzles, then drives a two-stage high-pressure turbine. Compressor and turbine share one shaft: this part is called the gas generator.

Behind it sits a separate six-stage power turbine. There's no shaft between them. The hot gas alone turns it, which is why GE calls it aerodynamically coupled.

On 60 hertz generator sets the power turbine runs at 3,600 rpm and drives a two-pole generator directly, with no gearbox.

**On screen:**

Cutaway, LM2500:
- From a CF6 turbofan, big fan removed, core kept
- 16-stage compressor, first six stages marked as variable vanes
- Annular combustor (30 flame dots); 2-stage high-pressure turbine on a shaft back to the compressor: gas generator: one spool
- Separate 6-stage power turbine across a gap: aerodynamically coupled: gas only, no shaft
- Generator: 3,600 rpm → 60 Hz, 2-pole


## Fifty years of upgrades

_Sources: H1_models §3.2 (GE Aerospace 2006; Wikipedia); D_products §2.3 (scribd_2017_gps_product_catalog: LM2500 23.8/24.8 MW, G4 34.5/37.1 MW)_

The LM2500 first went to sea in 1969. Since then GE has kept upgrading the same basic engine.

Uprates in 1983 and the early 1990s each added about three percent more power.

The big jump came with the LM2500 plus. GE added an extra "zero stage" at the front of the compressor, making 17 stages, for 25 to 30 percent more power. The first unit ran in 1998.

In 2005 came the LM2500+G4, with about six percent more airflow and a redesigned turbine stage.

As generator sets, that's roughly 24 megawatts for a base LM2500 and 34 to 37 for a G4. Marine sheets quote shaft horsepower instead, so don't compare the two directly.

**On screen:**

Timeline 1969 → 2025:
- 1969 LM2500, first marine use, 16 stages
- 1983 / early 1990s uprates, about +3% each
- 1998 LM2500+ : zero stage added → 17 stages, +25–30% power
- Nov 2005 LM2500+G4: +6% airflow

Electrical ratings: LM2500 ≈ 24–25 MW; LM2500+G4 ≈ 34.5–37 MW (50/60 Hz, GE gross)
Warning: shp ≠ MW (marine rating 47,370 shp)


## Telling them apart

_Sources: D_products §2.3 (2017 catalog: 16 vs 17 stages, PR 19:1 and ~24.6); H1_models §3.2; H3_electrical §1.2 (Baker Hughes PGT25/LM2500 2025: low-speed vs high-speed PT); H2_market_value §5 (package hours vs engine hours)_

On paper, the quickest tell is the compressor: 16 stages on a base LM2500, 17 on the plus and the G4.

Pressure ratio rises from about 19 to 1 on the base engine to about 25 to 1 on the G4, and output rises with it.

Watch for mechanical-drive builds. Baker Hughes sells the LM2500 plus with a high-speed power turbine, the PGT25 plus, made to drive compressors at up to about 6,400 rpm. It can't drive a 60 hertz generator directly.

And ask for both serial numbers, the engine's and the package's. Engines are swapped between packages, so the engine inside may not be the one on the original paperwork.

**On screen:**

Table:

| | LM2500 | LM2500+ | LM2500+G4 |
|---|---|---|---|
| compressor stages | 16 | 17 | 17 |
| pressure ratio | 19:1 | — | ≈24.6:1 |
| MW (60 Hz GT) | 24.8 | — | 37.1 |

Greyed: PGT25+ / high-speed PT: 3,050–6,405 rpm – mechanical drive (pipeline compressor instead of generator)
Nameplate fields: ENGINE S/N, PACKAGE S/N


## SAC or DLE

_Sources: G_products_supplement §2.3 (TMF p.1; CAT p.76: TM2500 SAC/DLE ratings, NOx 25 ppm; DLE package uses LM2500+G4); B_emissions (SAC single ring vs DLE two or three rings; WIKI; BC p.18); A_fundamentals (GEV p.16: LM2500 SAC ~1.5 MW more, DLE ~1.5 points more efficient); H1_models §3.4 (TM2500+ water injection to 25 ppm)_

Every LM2500 comes with one of two combustors. The older, simpler one is the single annular combustor, or SAC.

On its own, a SAC makes too much NOx for most permits, so it's paired with water injection. That needs a steady supply of demineralised water.

The other is dry low emissions, or DLE, which premixes fuel and air to keep the flame cooler. The TM2500 DLE reaches 25 parts per million NOx with no water.

There's a trade. At 60 hertz, GE rates the TM2500 SAC at 36.9 megawatts and 36.4 percent, and the DLE at 34.4 megawatts but 39.9 percent. More power, or better efficiency and no water.

Which one a buyer needs depends on the permit. We'll cover that properly in C2.

**On screen:**

Combustor cross-sections:
- SAC: single ring, one fuel nozzle passage per position; water sprayed in shrinks the flame; demineralised water tank
- DLE: double/triple ring of premixers; waterless

TM2500 ratings (60 Hz, net ISO):
- SAC: 36.9 MW · 36.4%
- DLE: 34.4 MW · 39.9%

Related: C2


## The TM2500 on wheels

_Sources: G_products_supplement §2.3 (TMB p.3, p.5 layout callouts; TMW dimensions); H1_models §3.4 (GE TM2500+ press release, 2 Dec 2008); H3_electrical §2.2 (GE eBOP brochure 2014: 13.8 kV / 11.5 kV)_

The TM2500 puts an LM2500-family engine and its generator on trailers. Today's version is two trailers, about 28 metres long in total.

The first trailer carries the air filter, the gas turbine, its ventilation fan and the exhaust silencer.

The second carries the generator, the switchgear and a control house, plus fuel skids. It's a whole small power plant, packed for the road.

The generator is typically 13.8 kilovolts at 60 hertz, or 11.5 at 50 hertz.

GE launched the TM2500 plus in 2008. It moved to the two-trailer layout and claimed 30 percent more power from a footprint 75 percent smaller than its predecessor.

**On screen:**

Diagram, TM2500 two trailers: 27.9 m × 3.04 m, 8.2 m high
- Trailer 1: air filter, gas turbine, ventilation fan, exhaust silencer
- Trailer 2: generator, switchgear, control house, fuel skids
- Generator: 13.8 kV (60 Hz) / 11.5 kV (50 Hz)
- Older multi-trailer layout → TM2500+ (2008): two trailers, +30% power


## Decoding TM2500 vintages

_Sources: G_products_supplement §2.2 (CAT p.12 milestones: TM2500 unveiled, 1996 column); H1_models §3.4 (TM2500+ 2008 release; APR GEN8; gap: no GE generation definitions); G_products_supplement §2.3 (current SAC/DLE ratings)_

GE's own milestone list places the original TM2500 in the mid-1990s. It used more trailers than today's units.

The 2008 TM2500 plus was rated up to 34 megawatts, with water injection for 25 parts per million NOx.

Today GE sells SAC and DLE versions on two trailers, the DLE using the LM2500+G4 engine.

So when someone says "Gen 8", translate it into the five facts: engine model, SAC or DLE, generator model, trailer count and build year. Those, not the nickname, set the value.

**On screen:**

TM2500 generations:
- TM2500 (mid-1990s, per GE milestones): more trailers
- TM2500+ (2008): LM2500-family engine, up to 34 MW, water injection to 25 ppm, two trailers
- Today: SAC or DLE (LM2500+G4), two trailers, 34.4–36.9 MW net (60 Hz)

Note: Gen 4 / Gen 6 / Gen 8 = rental-fleet shorthand
Checklist: engine model, SAC or DLE, generator model, trailer count, build year


## Mobile or stationary: who buys which

_Sources: G_products_supplement §2.3 (TMB p.2–4; TMW install and Bahamas case; TMF); H5_datacenter §6.2 (Fermi America, Modern Power Systems 3 Nov 2025); H2_market_value §4 (PREPA purchase, closed 15 Mar 2024)_

Mobility is what buyers pay for. GE compares about three months from notice to proceed for a TM2500, with 18 to 24 months for a heavy-duty plant and 36 to 48 for combined cycle.

You'll see install claims from 14 days to 30 days, and one island project took 42. They measure different intervals, so always ask: from what, to what?

Data centers use TM2500s as bridge power, then move them to the next site when the grid connection arrives.

Two real deals: Fermi America leased seven TM2500s, listed at 22.5 megawatts each. Puerto Rico's utility bought fourteen, described as about 25 megawatts each.

Both are well below GE's 34 to 37 megawatt ISO ratings. Site conditions, fuel and the rating basis all matter, so never assume the brochure number.

**On screen:**

Time from contract (TMB p.4):
- TM2500: about 3 months
- heavy-duty GT plant: 18–24 months
- combined cycle: 36–48 months

Intervals: ≈14 days install; 30 days from contract; Bahamas case: 42 days
Diagram: trailer powers a data center, disconnects when the grid arrives, moves to a second site
Deals:
- Fermi America: 7 × TM2500, 157.5 MW nameplate (22.5 MW each), lease
- PREPA: 14 × TM2500 'approx. 25 MW each', closed Mar 2024

GE ISO: 34–37 MW vs 22.5 and 25: ask the basis


## LM2500XPRESS: a package, not an engine

_Sources: H1_models §3.3 (GE Vernova LM2500 page 2026; GE RWE release 3 Dec 2020; install-time conflicts); G_products_supplement §2.5 (CAT p.58, p.76); H5_datacenter §8 (Crusoe/Stargate, GE Vernova 24 Jul 2025)_

The LM2500XPRESS isn't a new engine. It's a modular package around the G4, built from ten modules, about 95 percent assembled in the factory.

GE says it needs 27 electrical interconnects on site, against more than 130 for a traditional plant. Fewer connections means less field work.

The current DLE version is rated about 37 megawatts at 60 hertz, about 39.5 percent efficient, with a five-minute start.

Crusoe ordered 29 of them, nearly a gigawatt, for the Stargate data center at Abilene, Texas. The first XPRESS plant was RWE's 11-unit grid-reserve plant at Biblis, Germany.

GE's install claims range from 13 days to under 30. Treat those as best cases. Real projects run on schedules measured in months.

**On screen:**

LM2500XPRESS plant:
- 10 modules · 95% factory assembled
- Cables: 130+ (traditional plant) vs 27 (XPRESS)
- LM2500XPRESS+G5 DLE: 36.3 / 36.8 MW at 39.0 / 39.5% (50/60 Hz, net); 5 min start
- Abilene, Texas: Crusoe: 29 units, nearly 1 GW
- Biblis, Germany: RWE: 11 units, ~300 MW (first XPRESS plant, 2020)
- Claims 13 days, two weeks, <30 days greyed out; full project: months


## Life and the known weak spots

_Sources: H2_market_value §5 (CCJ 2025 WTUI recap: ~25,000 h hot section, ~48,000 h overhaul, halved on diesel; Taurus 65 package vs engine hours); E_om_outages §2.6 (AERO p.26: G4 HPT S1 oxidation, PT blade distress PB IND-328, spline wear); G_products_supplement §2.4 (BH: HGP 25,000 h, major 50,000 h)_

GE has described LM-engine intervals of about 25,000 hours to a hot-section overhaul and about 48,000 to a full overhaul.

Those intervals are halved when the engine runs on diesel. So ask how many hours were on liquid fuel, not just total hours.

User groups report known weak spots: oxidation on first-stage turbine blades of G4s, especially wet SAC units; power-turbine blade damage at start-up, now handled by a software fix; and spline wear when the oil-bath level is low.

And remember package hours versus engine hours. One Solar Taurus 65 listing showed 80,200 hours on the package but only 2,700 on its engine, and LM2500 engines move between packages in the same way. D2 and D3 show how to read those records.

**On screen:**

Life bar, hours axis 0 → 50,000 h:
- hot section ≈ 25,000 h; overhaul ≈ 48,000–50,000 h; halved on diesel

Borescope views:
- G4 HPT stage-1 blade: trailing-edge oxidation (wet SAC units)
- power-turbine blade distress at start-up → software fix
- spline wear from low oil-bath level

Nameplates (Taurus 65 example): Package: 80,200 h vs Engine: 2,700 h: different serial numbers, different hours


## What it means for a deal

_Sources: synthesis of scenes 1–10 (H1_models §3, §8; G_products_supplement §2.3; H5_datacenter §6.2)_

When an LM2500 or TM2500 offer arrives, pin down the variant first: the engine model and serial number, base, plus or G4, and whether it's a generator build or a mechanical-drive build.

Second, the combustor. A SAC unit needs a water-injection system and a water supply. A DLE unit avoids that and permits more easily, at a small cost in megawatts.

Third, value the mobility. Data center bridge buyers pay for trailers that can arrive soon and move later, but they'll check what the unit makes at their site, not at ISO conditions.

And replace every nickname, like "Gen 8", with the five facts: engine, combustor, generator, trailer count and build year.

Next: the most-traded peaker engine of all, the LM6000, and its big intercooled cousin, the LMS100.

**On screen:**

Deal cards:
1. Pin the variant: engine model + serial, stage count
2. SAC needs water; DLE is drier but makes a bit less MW
3. Mobile = bridge value; check site-rated MW

Offer edit: Gen 8 struck through → LM2500+G4 DLE, 2 trailers, [year]
Next: B3: LM6000 and LMS100


## Quick check

_Sources: scenes 2, 3, 5_

Quick check. Try to answer each question before the answer appears.

Q: What physical change made the LM2500+ different from the base LM2500?

A: An extra "zero stage" at the front of the compressor: 17 stages instead of 16.

Q: How does the LM2500's gas generator turn its power turbine?

A: Only through the hot gas. There's no shaft between them: they're aerodynamically coupled.

Q: A TM2500 SAC makes more megawatts than the DLE. What does the DLE offer instead?

A: Higher efficiency and low NOx without water injection.

That's the LM2500 family. See you in the next video.
