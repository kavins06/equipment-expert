---
id: C2
title: "Emissions for traders"
video_duration: "10:47"
type: course-lesson
---

# C2: Emissions for Traders

_NOx and CO, water injection versus DLE, SCR catalysts, what permits demand, and why the combustor can make or break a deal_

Two turbines of the same model can face very different futures. One gets a permit; the other sits in storage. Often the difference is the combustor and the catalyst behind it.
By the end of this video you'll know what comes out of the stack, how each control works, what permits demand, and when an offer's combustor kills the deal.

## Two parts per million

_Sources: H5_datacenter §8 (Greater Memphis Chamber 2 Jul 2025: 15 permanent turbines, SCR to 2 ppm [advocacy press release]); H5 §6.2, §9 (SemiAnalysis 10 Sep 2026: Oracle Jupiter 34 TM2500 + 20 FT8, withdrawn 27 Apr 2026 after 7,155 comments, switched to fuel cells [ANALYST])_

In July 2025, Shelby County in Tennessee approved 15 permanent turbines for xAI's Memphis data center, with catalysts holding NOx to 2 parts per million.

Two parts per million means two molecules of NOx in every million molecules of exhaust.

In New Mexico, Oracle filed for 54 turbines at a data center campus. After more than 7,000 public comments it withdrew, and switched to fuel cells.

For a trader, that's the point. Emissions decide whether a buyer can use a machine at all, and the combustor decides what emissions it starts with.

**On screen:**

- Memphis: 15 turbines behind a battery block · SCR · NOx 2 ppm
- 2 ppm = 2 molecules in a million (1,000,000)
- New Mexico: 54 turbines; 7,155 comments; replaced by fuel cells; withdrawn 27 Apr 2026
- permit + combustor locked together


## What comes out of the stack

_Sources: B_emissions §2.2 (EPA AP-42 p.2: two families, NOx from high temperature, CO/VOC from incomplete combustion; BC p.6–7: NOx = NO + NO2, not N2O); B §2.3–2.4 (thermal NOx rises with flame temperature; CO rises as temperature falls); B §2.12 and header (ppmvd at 15% O2)_

Burning natural gas makes mostly carbon dioxide and water. The pollutants a permit worries about come in much smaller amounts: NOx, carbon monoxide and unburned hydrocarbons.

NOx means nitric oxide plus nitrogen dioxide. It is not nitrous oxide, which is a separate greenhouse gas.

NOx and carbon monoxide behave in opposite ways. NOx rises steeply as the flame gets hotter, while CO rises as the flame gets cooler and burns less completely.

Limits are written in parts per million of dry exhaust, corrected to 15 percent oxygen, so dilution with extra air doesn't make a turbine look cleaner than it is.

**On screen:**

Stack exhaust:
- Mostly CO2 and water; smaller amounts of NOx, CO, VOC
- NOx = NO + NO2 ≠ N2O (nitrous oxide)
- Inset chart: higher flame temperature → more NOx; lower → more CO (curves cross)
- Units: ppm · dry · corrected to 15% O2


## Why a hot flame makes NOx

_Sources: B_emissions §2.3 (EPA p.3, p.6: thermal NOx exponential with temperature, dilution air downstream does not reduce NOx; WIKI: diffusion hot spots 1,871–1,927 °C, DLE peaks below 1,538 °C in some systems; PI p.11: significant above ~1,850 K); B §2.5 (diffusion vs lean premix)_

A conventional combustor mixes fuel and air as they burn. Where the mixture is just right, the flame reaches about 1,900 °C.

At those temperatures, nitrogen and oxygen from the air itself combine into NOx. Natural gas carries almost no nitrogen, so nearly all of it comes from the air.

The engine then adds lots of cooling air, so the overall mixture is very lean. But the NOx has already formed in the hot spots, and extra air afterwards doesn't remove it.

Every control works by keeping the flame cooler, or by cleaning the exhaust afterwards. There are three main tools.

**On screen:**

Combustor cross-section:
- Diffusion flame: 1,871–1,927 °C hot spots; N2 and O2 in the hot core form NOx
- Dilution air after the hot zone cools the gas but NOx remains: overall lean ≠ low NOx
- Lean premix (fuel and air mixed first): peak below ~1,538 °C; very little NOx


## Tool one: water injection

_Sources: B_emissions §2.8 (EPA p.6: water/fuel <1, NOx −60% or more, efficiency −2–3%, power +5–6%, CO and VOC rise; MAZ p.2 and WIKI: 25 ppm gas, 42 ppm liquid; demineralised water); C_permits_case_studies §3.2 (LALUZ p.53: NOx water 13,398 lb/h); A_fundamentals §2.6 (GEV p.16: LM2500 SAC ~1.5 MW more, DLE ~1.5 points more efficient)_

The oldest fix is to spray clean water or steam into the flame. The water soaks up heat and lowers the peak temperature. Engines built this way use a standard annular combustor, often called SAC.

It cuts NOx by 60 percent or more. Water-injected units typically reach about 25 parts per million on gas, and about 42 on liquid fuel.

There's a bonus and a cost. The extra mass flow adds about 5 to 6 percent power, but efficiency drops by 2 to 3 percent.

Carbon monoxide rises as more water goes in, because the cooler flame burns less completely.

And the water must be demineralised. One LM6000 site's guarantee calls for about 13,400 pounds of it an hour per unit, so the buyer needs a water supply and a treatment plant.

**On screen:**

SAC combustor (single ring of nozzles) with water injection:
- Water or steam, demineralised, sprayed into the flame
- NOx: 25 ppm on gas; liquid fuel 42 ppm
- +5–6% power; −2–3% efficiency
- CO rises slightly
- Water-treatment skid · La Luz guarantee: ~13,400 lb/h NOx water per unit
- LM2500 SAC: ~1.5 MW more, DLE: ~1.5 points more efficient


## Tool two: dry low emissions

_Sources: B_emissions §2.6 (PI p.11–12: narrow flame-temperature band, staging; WIKI: two or three premixer rings; BC p.65–67: LM6000PD DLE 25 ppm, PF 15 ppm); D_products §2.5 (SGT-800 15 ppmvd up to 54 MW); H1_models §1.6 (SoLoNOx 9, 15 and 25 ppm options, index only); B §2.7 (DLE avoids the water-injection heat-rate penalty)_

The second tool is dry low emissions, or DLE. Fuel and air are mixed thoroughly before they burn, so the flame burns lean and even, with no hot spots.

A DLE combustor has two or three rings of premixers that switch on in stages as load rises, under careful control.

It aims for a narrow window: hot enough to burn out carbon monoxide, cool enough to keep NOx down.

Results depend on the generation. An LM6000 PD is rated at 25 parts per million, a PF at 15, and Solar offers 9, 15 or 25 on its larger Titans.

And DLE needs no injection water at all, which matters on a desert data center site. Solar calls its version SoLoNOx; GE uses DLE and DLN.

**On screen:**

DLE combustor, two or three concentric rings of premixer tubes:
- premix first, then burn lean
- Staging: rings light in sequence (pilot, inner, outer) as load rises from 0 to 100%
- Emissions window chart: NOx rises on the hot side, CO on the cold side; operating band between
- NOx ratings: LM6000 PD 25 ppm · LM6000 PF 15 ppm · SGT-800 15 ppm · Titan 250/350 SoLoNOx 9/15/25 ppm options
- No water injection needed


## DLE's catch

_Sources: B_emissions §2.7 (PI p.12: SoLoNOx 60–100% load on gas; PI p.14–16: CO above 5,000 mg/Nm3 below 60% on a test unit; PI p.13–14, p.19–20: fuel variability, rumble, fuel mapping, 3 of 6 converted back; PI is an advocacy document); D_products §2.2 (2017 catalog: GT turndown 25% SAC, 50% DLE)_

DLE has a catch: it only works inside a load window. Solar's SoLoNOx, for example, stays in low-emission mode between about 60 and 100 percent load on gas.

Below that window the control logic leans on a pilot flame for stability. NOx climbs back up, and carbon monoxide can soar far beyond any limit.

GE's catalog shows the same pattern on the LM6000: the water-injected version turns down to 25 percent load, the DLE version only to 50.

DLE also dislikes fuel that changes quickly. Swings in gas quality can cause combustion rumble, flameouts and frequent re-tuning by specialists. C3 covers fuel quality.

One industry study of offshore units found that three of six DLE turbines were converted back to conventional combustors. That study argued against DLE, but the problems it lists are real.

**On screen:**

DLE NOx and CO vs load (0 to 100%):
- SoLoNOx low-emission range (gas): 60–100%
- Below 60%: NOx rises again, CO spikes · test unit: CO > 5,000 mg/Nm3 (far above limit)
- Turndown: LM6000 SAC: down to 25% · LM6000 DLE: down to 50%
- Fuel gas methane 65–85% → DLE flame unstable (warning): rumble, flameout, re-tuning by OEM
- offshore UK: 3 of 6 DLE units converted back to SAC (advocacy study)


## Tool three: clean the exhaust

_Sources: C_permits_case_studies §3.5 (MEP-FDOC p.39–46: SCR chemistry, standard catalyst >90% at 600–700 °F, simple-cycle exhaust >863 °F, high-temperature catalyst or dilution air; combined cycle ~2.0 vs simple cycle 2.5 ppm; slip 5 ppm in California; 19% aqueous ammonia; LALUZ p.85: SCR ~90% NOx, oxidation catalyst ~85% CO, 50% VOC)_

The third tool cleans the exhaust. Ammonia is sprayed into the gas ahead of a catalyst, and on its surface NOx and ammonia turn into harmless nitrogen and water. This is selective catalytic reduction, or SCR.

An SCR removes about 90 percent of the NOx that reaches it, which is how plants get from 25 parts per million down to 2 or 2.5.

The catch is temperature. Simple-cycle exhaust runs hotter than 860 °F, above a standard catalyst's sweet spot, so plants use high-temperature catalyst or blow in cooling air.

A little ammonia slips through unreacted, and California limits that slip to 5 parts per million. The plant also needs ammonia storage and deliveries.

A second catalyst, the oxidation catalyst, burns off about 85 percent of the carbon monoxide. Most US peakers now carry both.

**On screen:**

Simple-cycle exhaust path: turbine exit → ammonia injection grid → SCR catalyst (honeycomb) → oxidation catalyst → stack
- SCR: NOx + NH3 → N2 + water; NOx ~90% lower
- Simple-cycle exhaust > 863 °F vs standard catalyst 600–700 °F → dilution air, or high-temperature catalyst
- Ammonia slip limit: 5 ppm (California); 19% aqueous ammonia delivered by tanker
- Oxidation catalyst: CO ~85% lower


## What permits demand

_Sources: B_emissions §2.13 (BC p.27–28: NSPS KKKK 42/25/15 ppm by heat input; BC p.56: California BACT 2 ppm CC and 2.5 ppm SC); B §2.6 (BC p.22, WIKI: below 9 ppm hard with DLE alone, needs SCR); H5_datacenter §8 (Memphis 2 ppm); H5 §9 (SemiAnalysis summary of 40 CFR 52.21 etc.: 250 t/yr PSD for simple cycle, 100 t/yr Title V, non-attainment thresholds, Dallas and Houston 25 t, synthetic minor [ANALYST])_

The federal floor for new US turbines is NSPS Subpart KKKK. For mid-size units it allows 25 parts per million of NOx, and 15 for the largest.

DLE alone reaches roughly 9 to 25 parts per million. Getting below about 9 is hard without a catalyst.

But real permits are usually set by a best-available-control test, and those land far lower: 2.5 parts per million for California peakers, 2 for combined cycle, and 2 at Memphis.

Total tonnage matters too. Potential emissions above 250 tons a year push a US simple-cycle plant into full major-source review, and some ozone areas, like Dallas and Houston, draw the line at 25.

Many projects accept enforceable caps on hours or fuel to stay under those lines. That's called a synthetic minor permit, and it limits how hard the buyer can run your unit.

**On screen:**

NOx limits ladder (ppm, log-style spacing):

| ppm | Basis |
|---|---|
| 42 | NSPS KKKK, small units <50 MMBtu/h |
| 25 | NSPS KKKK, 50–850 MMBtu/h |
| 15 | >850 MMBtu/h |
| 9–25 | DLE alone (below 9: hard without SCR) |
| 2.5 | California BACT, simple cycle |
| 2.0 | combined cycle |
| 2 | Memphis |

- Tonnage: 100 t/yr: Title V · 250 t/yr: full major-source review (simple cycle) · Dallas / Houston ozone areas: 25 t
- synthetic minor: hour or fuel caps


## The dirtiest half-hour

_Sources: C_permits_case_studies §3.7 (MEP-FDOC p.115–116: 10 min manufacturer start 3.5 lb, 14 min uncontrolled at 0.733 lb/min, 6 min controlled, 14.2 lb NOx per 30-min startup; MEP-FDOC p.66: ammonia injection starts at 600 °F; visuals table item 13: startups add about 30% of annual NOx)_

Emissions are worst during startup, and permits count every pound. Mariposa, a four-unit LM6000 peaker in California, shows how.

In the first ten minutes, the manufacturer's start sequence releases about three and a half pounds of NOx.

For the next fourteen minutes, the catalyst is still too cold, so the exhaust is essentially uncontrolled.

Only when the catalyst passes 600 °F does ammonia go in. The permit allows 14.2 pounds of NOx per startup.

For that plant, startups and shutdowns add about 30 percent to annual NOx. A buyer planning many starts a day must fit them inside the permit.

**On screen:**

Stacked-area chart, cumulative lb NOx over a 30-minute startup:
- Minutes 0–10: manufacturer start: 3.5 lb
- Minutes 10–24: uncontrolled: 0.73 lb/min (steep)
- Minute 24: catalyst reaches 600 °F, ammonia on
- Minutes 24–30: controlled (shallow slope)
- Total: 14.2 lb per startup
- Annual NOx: with startups and shutdowns ~30% higher than steady state


## Why DLE matters for value

_Sources: H2_market_value §5.4 (DLE or SCR/CO catalyst worth more where permits demand low NOx; EIA Jan 2024 reference aero plant assumes DLE + SCR + CO catalyst); C_permits_case_studies §3.6 (MEP-RTC p.6–7: PF with 15 ppm DLN +$1.5 M per turbine, ~$25,000/ton vs $17,500 threshold, 2010); H5_datacenter §6.2 (water-injected units create continuing water demand [ANALYST]); B_emissions §2.6 (WIKI: DLE is bulkier, swapping may require repositioning equipment)_

So how does all this show up in price? Where permits demand low NOx, a DLE unit, or a unit with SCR and an oxidation catalyst, is worth more.

The US government's own reference cost study assumes an aero peaker comes with DLE, SCR and a CO catalyst. That's the baseline a US buyer expects.

Combustor choices carry real money. In 2010, upgrading Mariposa's turbines to LM6000 PF DLE would have cost about 1.5 million dollars more per unit.

A water-injected unit is cheaper to buy but needs water for life, which counts against it on dry sites and with cost-conscious buyers.

And converting a unit from SAC to DLE isn't a bolt-on. DLE combustors are bulkier, need new controls and fuel systems, and need the OEM's involvement.

**On screen:**

Two offers, same model and MW:
- A: SAC + water, no catalyst · lower price · demin water, ongoing
- B: DLE + SCR + CO catalyst · higher price · EIA reference aero plant: DLE + SCR + CO catalyst
- +$1.5 M per turbine for PF DLE (2010); $25,000 per ton vs $17,500 threshold
- Retrofitting DLE onto A: bulkier, re-engineering, OEM


## What it means for a deal

_Sources: synthesis of scenes 1–10 (B_emissions; C_permits_case_studies §3.5–3.7; H5_datacenter §9 teaching point; H2_market_value §5.4)_

Here's how to use this when an offer lands.

First, find the combustor. Is it SAC with water injection, or DLE, and which DLE generation? Older and newer DLE systems on the same model can differ a lot.

Second, check the emissions kit. Is there an SCR and an oxidation catalyst, what condition are they in, and do they travel with the unit?

Third, ask the buyer what their permit assumes: the NOx limit, the number of starts, the annual tons and the minimum load they'll run at.

A water-injected unit with no catalyst, offered to a buyer with a 2 ppm permit and no water, is a deal killer. Better to know in five minutes than five weeks.

Next, we follow the fuel: pipeline gas quality, dual fuel, diesel backup and hydrogen-ready claims.

**On screen:**

Offer sheet fields: Combustor: ___ · NOx: ___ ppm · Emissions kit: ___
- Combustor: SAC + water or DLE? Which generation?
- Catalysts: SCR + CO cat included? Condition?
- Buyer's permit: ppm, starts, tons, minimum load
- Deal killer (flagged): SAC, no water system, no SCR → 2 ppm site
- Next: C3: Fuels


## Quick check

_Sources: scenes 3, 6, 7_

Quick check. Try to answer each question before the answer appears.

Q: A diffusion flame runs with lots of excess air overall. Why does it still make high NOx?

A: The NOx forms in near-perfect-mixture hot spots at the flame. The extra air is added afterwards and can't undo it.

Q: Why might a DLE unit be a poor fit for a site that runs mostly at 40 percent load?

A: DLE only holds low emissions inside its load window, often above about half load. Below it, NOx and carbon monoxide climb.

Q: Why do simple-cycle plants need special SCR catalysts or cooling air?

A: Their exhaust is hotter than a standard catalyst's best temperature range, so the catalyst must tolerate heat or the gas must be cooled.

That's emissions for traders. See you in the next video.
