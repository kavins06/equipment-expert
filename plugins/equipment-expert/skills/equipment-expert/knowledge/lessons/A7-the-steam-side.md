---
id: A7
title: "The steam side"
video_duration: "10:17"
type: course-lesson
---

# A7: The Steam Side

_HRSG, steam turbine, condenser and cooling: what a combined-cycle package adds, and how to evaluate it_

In A3 we saw that combined cycle catches the gas turbine's hot exhaust and makes more power from it. Now we open up the steam side itself.
By the end of this video you'll know what each piece does, what it needs, and how to judge the extra scope in a combined-cycle offer.

## Where the extra third comes from

_Sources: D_products §2.5 and §4.3 (SGT-800 62 MW, 41.1% gross; 2025 SCC-800 2x1 182 MW at 60.6% gross, 3PNRH); A_fundamentals §2.8 (in a CC about 2/3 of capacity is GT and 1/3 ST, NGGT p.14); [derived] 182 – 2 × 62 = 58 MW_

Siemens' SGT-800, number two on the priority list, makes about 62 megawatts in its top rating.

Put two of them into a two-by-one combined cycle, and Siemens' 2025 sheet gives about 182 megawatts at just over 60 percent efficiency, quoted gross.

That's about 58 extra megawatts, roughly a third of the plant, made from heat that would otherwise go up the stack.

That third comes from four pieces of equipment: the HRSG, the steam turbine, the condenser and the cooling system. Let's follow the water through them.

**On screen:**

Combined cycle, SGT-800:
- two gas turbines, 62 MW each
- + two HRSGs, one steam turbine, one generator → 182 MW · 60.6% (gross, 2x1)
- Stacked bar: gas turbines 124 MW + steam ≈ 58 MW (≈ one third)
- Steam side: HRSG, steam turbine, condenser, cooling


## A closed loop of water

_Sources: A_fundamentals §2.8 (GT feeds HRSG which drives ST; Rankine bottoming cycle); G_products_supplement §4.3 (deaerating surface condensers for once-through or cooling-tower heat rejection); C_permits_case_studies §3.11 (Pico HRSG makeup 11–17 gpm)_

The steam side is a closed loop of very pure water. Start at the condenser, at the bottom of the loop.

A pump pushes the water at high pressure into the HRSG, where the turbine's exhaust boils it into steam.

The steam drives the steam turbine, which spins a generator.

The spent steam flows into the condenser, where cooling water turns it back into liquid, and the loop starts again.

A little water is always lost and topped up. At the Pico plant in California, that make-up was only 11 to 17 gallons a minute. The big water user is the cooling, as we'll see.

**On screen:**

Diagram, closed water loop:
condenser → feed pump → HRSG (gas turbine exhaust turns water to steam) → steam turbine + generator → condenser (steam back to water)
- Separate cooling loop to a cooling tower
- make-up water added to the loop


## Inside the HRSG

_Sources: A_fundamentals §2.8 (KTH modelled plant: exhaust 642.8 °C into HRSG, stack 106 °C; duct firing adds flexibility but lowers efficiency); G_products_supplement §4.2 (HRSG options: supplementary firing, SCR and CO catalysts, exhaust bypass); B_emissions (BC p.19: conventional SCR 315–400 °C inside the HRSG temperature profile); E_om_outages §2.11 (superheaters, economizers, evaporators named as HRSG failure areas)_

The HRSG is a large box of tubes. The hot exhaust flows past the outside of the tubes, and water and steam flow inside.

The water enters first at the cold end, in the economiser, where the coolest exhaust warms it up.

Then it reaches the evaporator, where it boils. A steam drum on top separates the steam from the water.

Finally the steam passes through the superheater, at the hot end, where the hottest gas heats it far above boiling. In one modelled plant, gas enters at about 640 °C and leaves the stack at about 106.

Many HRSGs also hold duct burners for extra steam, and the catalysts that clean the exhaust, placed where the gas temperature suits them.

**On screen:**

HRSG, gas path from hot end to cold end:
- superheater (hot end) → evaporator + drum → economiser (cold end)
- gas in ≈ 640 °C → stack ≈ 106 °C (one modelled plant)
- duct burner at the inlet · SCR, 315–400 °C zone between tube banks


## Pressure levels and HRSG types

_Sources: D_products §3.7 (aero exhaust 414–500 °C, frames 599–680 °C; aeros pair with 2-pressure non-reheat at about 900 psia / 62 bar; F/H frames use 3-pressure reheat at about 2,400–2,685 psia (165–185 bar) and 585–600 °C); G_products_supplement §4.2 (horizontal drum most popular; horizontal once-through with no HP drum for daily cycling; vertical drum for small sites)_

The exhaust temperature decides what kind of HRSG you need. Aeroderivatives run cooler, so their HRSGs usually make steam at two pressures, without reheat, at around 62 bar.

Heavy-duty F and H class frames run much hotter, so their HRSGs use three pressure levels with reheat, up to about 185 bar and 600 °C.

On spec sheets you'll see this as codes like 2PNRH, two pressures with no reheat, or 3PRH, three pressures with reheat.

HRSGs also come in different layouts: the common horizontal drum type, once-through designs without a high-pressure drum that cope better with daily cycling, and vertical units for tight sites.

**On screen:**

| Exhaust | HRSG |
|---|---|
| aeroderivative exhaust ≈ 410–500 °C | two drums · 2PNRH · ≈ 62 bar |
| F/H frame exhaust ≈ 600–680 °C | three drums + reheat · 3PRH · 165–185 bar · 585–600 °C |

- Code: 2P = two pressures · NRH = no reheat · RH = reheat
- HRSG types: horizontal drum (most common) · horizontal once-through (no HP drum, for daily cycling) · vertical (small sites)


## The steam turbine

_Sources: G_products_supplement §4.1 (GE 200 Series non-reheat: STF-A200 140 bar, 565 °C, 50–250 MW; 600 Series reheat: STF-D600 180 bar, 600/600 °C, 150–700 MW; last-stage blades up to 48" (50 Hz) and 50" (60 Hz) delivering 10% or more of ST output; extractions for process steam, district heating or carbon capture)_

In the steam turbine, the steam expands through many rows of blades, losing pressure and temperature as it spins the rotor.

Larger machines split this into high, intermediate and low-pressure sections.

As the steam expands, it takes up more and more space, so the last blades are huge: up to about 50 inches long on GE's machines, and they alone make ten percent or more of the turbine's output.

Makers sell non-reheat models for smaller plants, like GE's STF-A200 for 50 to 250 megawatts, and reheat models for the big frames.

Steam can also be drawn off partway through, for a factory or a district heating network. That's how cogeneration plants share their steam.

**On screen:**

Steam turbine cutaway, small HP blades → long last-stage blades: HP · IP · LP
- last-stage blade: up to 48–50 in · ≥ 10% of steam turbine output
- non-reheat · e.g. GE STF-A200 · 140 bar, 565 °C · 50–250 MW
- reheat · e.g. STF-D600 · 180 bar, 600/600 °C · 150–700 MW
- extraction → process steam / district heat


## The condenser and vacuum

_Sources: A_fundamentals §2.8 (condenser pressure 0.034–0.051 bar for water cooling at ISO, UKERC p.28; 1 °C of cooling-water temperature changes condenser pressure by about 0.59 kPa, KTH p.15); G_products_supplement §4.3 (deaerating surface condensers)_

Under the turbine sits the condenser: thousands of tubes carrying cooling water, where the exhaust steam turns back into water.

Condensing the steam shrinks it enormously, which pulls a deep vacuum, about three to five hundredths of normal air pressure.

That vacuum is what lets the last blades extract so much work. Warmer cooling water means a weaker vacuum and fewer megawatts.

So a steam plant, like a gas turbine, does better on cool days, and how well it's cooled matters a lot.

**On screen:**

Condenser under the steam turbine exhaust (cooling water in tubes):
- vacuum ≈ 0.03–0.05 bar (ISO, water-cooled)
- cooling-water inlet +1 °C → vacuum ≈ +0.59 kPa; steam turbine MW dips, recovers when cooled again


## Cooling and water

_Sources: C_permits_case_studies §3.11 (Pico water balance: average supply 655 gpm, tower evaporation 364 gpm, blowdown 182 gpm; peak 1,260 gpm; most water leaves as cooling-tower evaporation; reclaimed water; Legionella and drift), §2.1 (Pico tertiary recycled water); G_products_supplement §4.3 (once-through or cooling-tower heat rejection); A3 (cooling towers or air coolers)_

The condenser's heat has to go somewhere. Most plants use a wet cooling tower, which cools the water by evaporating some of it.

Plants on a river or the coast may use once-through cooling, taking water in and returning it slightly warmer, where permits allow.

Where water is scarce, an air-cooled condenser uses big fans instead. It saves water, but generally gives up some output on hot days.

With a wet tower, evaporation is the big water user. The Pico plant takes about 655 gallons a minute on average, and more than half of it evaporates from the tower.

On peak summer days that rises to about 1,260 gallons a minute. Water supply, discharge and visible plumes can be among the hardest parts of permitting a combined-cycle plant.

**On screen:**

Cooling options: wet cooling tower (plume) · once-through (river or sea) · air-cooled condenser (fans, no plume)

Sankey, Pico water use:
- supply 655 gpm → evaporated 364 gpm · blowdown 182 gpm (to sewer) · turbines & HRSG (small)
- summer peak: 1,260 gpm


## Water chemistry

_Sources: E_om_outages §2.11 (flow-accelerated corrosion "the No. 1 problem in HRSGs"; FAC and under-deposit corrosion in economizers and evaporators; remote-field inspection showing wall loss); G_products_supplement §4.2 (once-through HRSG needs only a 3% condensate polisher vs a typical 50%); C_permits_case_studies §3.11 (demineralized water)_

Steam plants live or die by water chemistry. The water in the loop must be extremely pure, or it leaves deposits and eats the tubes.

So a combined-cycle plant needs a water-treatment system, demineralisers and chemical dosing, and it bleeds off a little water as blowdown to keep impurities down.

Even so, industry sources call flow-accelerated corrosion, the slow thinning of tube walls by fast-moving water, the number one problem in HRSGs.

Inspectors measure wall thickness from inside the tubes. For a used HRSG, those inspection and chemistry records are as important as a borescope report on a turbine.

**On screen:**

Tube cross-section:
- water treatment skid (demineraliser) feeds the loop; blowdown valve
- wall thinning at a bend (flagged): flow-accelerated corrosion · No. 1 HRSG problem
- inspection probe finds the thin spot


## The steam side adds time

_Sources: G_products_supplement §2.4 (LM6000: 5-min start; CC hot start 30 min (1x1) and 40 min (2x1)), §3.2 (2x1 halves plant minimum load, e.g. 9HA.01 33% vs 15%); A_fundamentals §2.8 (bypass stacks or flapper valves let the GT run without the steam cycle), §2.9 (average UK CC cold start about 215 min)_

The steam side is slow to warm up, because thick metal has to heat evenly. An LM6000 on its own reaches full power in about five minutes.

In a combined cycle, GE quotes about 30 minutes for a hot start in a one-by-one, and 40 for a two-by-one.

After a long shutdown it's much slower. Cold starts at UK combined-cycle plants averaged about three and a half hours.

Some plants add a bypass stack, so the gas turbine can run on its own while the steam side is down, at the cost of some leakage and maintenance.

And with two gas turbines, a plant can shut one down and run much lower. GE's 9HA two-by-one plants turn down to 15 percent, against 33 percent for a one-by-one.

**On screen:**

Timeline (minutes), start times:
- gas turbine alone: ≈ 5 min (LM6000)
- 1x1 hot start ≈ 30 min · 2x1 hot start ≈ 40 min
- cold start: UK average ≈ 215 min
- bypass damper → bypass stack: gas turbine runs alone
- 2x1 minimum load: 33% → 15% with one turbine shut down (GE 9HA)


## The extra scope

_Sources: C_permits_case_studies §2.1 (Pico: HRSGs 53 ft tall, 40 ft long; stacks 95 ft; cooling tower 62 ft tall, 126 ft long; 2×100% HRSG feedwater pumps per HRSG, 3×50% condensate and circulating water pumps; $155–165 M capital; 122 MW, 147 MW with duct firing); G_products_supplement §2.3 (TMB p.4: TM2500 about 3 months vs 18–24 months for a heavy-duty GT plant and 36–48 months for a CC plant); A_fundamentals §2.8 (phased construction: GTs first, HRSG and ST 6–12 months later)_

All of this is real, extra scope. At Pico, each HRSG stands about 53 feet tall, with a 95-foot stack.

Add a steam turbine and generator, a condenser, and a cooling tower 126 feet long.

Then water treatment, rows of pumps, with spares for the critical ones, plus piping, valves and controls.

GE's own comparison puts a combined-cycle plant at 36 to 48 months, against about three months for a mobile TM2500. Some owners build the gas turbines first, and add the steam side six to twelve months later.

Pico, a 122 megawatt two-by-one built from two LM6000s, was estimated at 155 to 165 million dollars in 2003. Treat that as a sense of scale, not a current price.

**On screen:**

Site plan around two gas turbines:
- HRSG 53 ft · stacks 95 ft
- steam turbine and generator, condenser, cooling tower: 62 ft tall · 126 ft long
- 2 × 100% feed pumps · 3 × 50% condensate pumps; water treatment, piping, controls
- Schedule: TM2500 ≈ 3 months vs combined-cycle plant ≈ 36–48 months
- Pico 2003: $155–165 M for 122 MW


## Judging steam-side equipment

_Sources: G_products_supplement §4.2 (pressure parts typical engineering life 25–30 years; cycling accelerates life consumption; an HRSG review is needed after a GT upgrade because GT exhaust temperature and flow change); E_om_outages §2.11 (GT upgrades change the HRSG; FAC; layup with heated downcomers to keep HP drum pressure); H4_diligence §5 (maintenance history, preservation and storage records)_

When you're offered steam-side equipment, new or used, a few questions sort the good from the bad.

First, does the HRSG match the gas turbine? It's designed for one exhaust temperature and flow. GE says an HRSG needs a review even after an upgrade to the same turbine.

Second, how much life is left? HRSG pressure parts typically have an engineering life of 25 to 30 years, and frequent cycling uses it up faster.

Third, ask for the tube-thickness surveys, the water-chemistry records, and the steam turbine's last inspection.

And if it has been idle, how was it laid up? Wet steel left without protection corrodes quickly.

**On screen:**

Used HRSG and steam turbine for sale:
- Fit check: GT exhaust temperature · flow vs HRSG inlet; an HRSG is designed for one exhaust
- pressure parts: typical design life 25–30 years; cycling uses it up faster
- Documents: tube thickness / FAC survey · chemistry log · steam turbine rotor & blade inspection
- layup (heater, nitrogen)?


## What it means for a deal

_Sources: synthesis of scenes 2–11_

What does this mean when a combined-cycle offer lands on your desk? First, check the steam scope line by line: HRSG, steam turbine and its generator, condenser, cooling system, water treatment, pumps, piping and controls. A combined-cycle price without them is really a gas turbine price.

Second, check the fit. The HRSG has to match the gas turbine's exhaust, and the pressure code tells you what class of plant it was designed for. A used HRSG from a different turbine model is a red flag until an engineer confirms it.

Third, check water and time. A buyer without water rights may need an air-cooled condenser, and every combined-cycle option adds months to the schedule and minutes to every start.

It's also one reason simple-cycle packages lead the priority list: data-center buyers want power fast, and some leave space to add the steam side later.

That completes Part A. Next, in Part B, we start the machine families with a map of the whole market.

**On screen:**

Deal cards:
1. Check the steam scope: HRSG, ST + generator, condenser, cooling, water treatment, pumps, piping, controls
2. Check the fit: HRSG matched to the GT exhaust; pressure codes
3. Check water and time: water rights, cooling type, start times, schedule
Next: Part B · B1 The market map


## Quick check

Quick check. Try to answer each question before the answer appears.

Name the three sections inside an HRSG, from the cold end to the hot end.

The economiser, the evaporator with its drum, and the superheater.

Why does warmer cooling water reduce a steam turbine's output?

It weakens the condenser vacuum, so the last blades can extract less work from the steam.

What does "3PRH" mean on a spec sheet?

Three pressure levels with reheat: the HRSG design used behind heavy-duty F and H class turbines.

That's the steam side. See you in Part B.
