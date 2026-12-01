---
id: C3
title: "Fuels"
video_duration: "10:15"
type: course-lesson
---

# C3: Fuels

_Pipeline gas quality, Wobbe index, fuel pressure, dual fuel and diesel backup, and how to read a "hydrogen-ready" claim_

Every offer sheet says "natural gas". The turbine's fuel specification says a great deal more, and a mismatch can cost a buyer months.
By the end of this video you'll be able to spot a fuel mismatch, ask the right questions about dual fuel, and take a hydrogen claim apart in three questions.

## The fuel page

_Sources: D_products §2.2 (sec_lm6000_exhibit MID-TD-0000-1: pipeline gas 850–1,200 Btu/scf, Wobbe 45–60; at least 50 °F superheat; Na+K ≤0.2 ppm fuel-equivalent; Att. 1: gas supply 675 ± 20 psig at the baseplate)_

Here's a real fuel specification, from a 2008 contract for an LM6000 PD. It's one of the most useful pages you'll ever ask a seller for.

It sets the gas the engine will accept: a heating value of 850 to 1,200 Btu per standard cubic foot, and a Wobbe index between 45 and 60.

It sets pressure: 675 pounds per square inch, plus or minus 20, at the engine's baseplate.

And it sets cleanliness: the gas must be well above its dew point so no liquid forms, and sodium and potassium must stay below 0.2 parts per million.

Each line is a question for the buyer's site. Let's take them one at a time.

**On screen:**

Contract page: Fuel specification, LM6000PD
- Heating value 850–1,200 Btu/scf · Wobbe 45–60
- Supply pressure 675 ± 20 psig at the baseplate
- ≥ 50 °F superheat (no liquids) · Na + K ≤ 0.2 ppm
- fit check


## What "natural gas" means

_Sources: A_fundamentals §2.11 (GEV p.6–7: US EPA natural gas ≥70% methane; LNG at –162 °C, under 1/600 of the volume, ~90% CH4); B_emissions §2.1 (BC p.12: LHV ≈ 90% of HHV; EPA factors on HHV, turbine efficiency on LHV); H5_datacenter §11 (gas quality changes can force derating)_

Natural gas is mostly methane. The US EPA's definition only requires 70 percent methane, so pipeline gas varies from place to place.

LNG is gas cooled to minus 162 °C, which shrinks it to less than a six-hundredth of its volume. Once warmed back up, it's about 90 percent methane.

Watch the heating-value basis. Turbine datasheets use the lower heating value, about 90 percent of the higher value that emission factors often use. Mixing them up skews any comparison.

And gas quality isn't fixed. It changes between pipelines, and sometimes hour to hour on the same one.

**On screen:**

- Natural gas: mostly methane, plus ethane, CO2, nitrogen · ≥ 70% methane (US EPA)
- LNG: –162 °C · <1/600 of the volume
- Same fuel energy: HHV vs LHV (about 90% of HHV); turbine datasheets use LHV, emissions permits use HHV
- quality varies by pipeline


## The Wobbe index

_Sources: A_fundamentals §2.11 (UKERC p.39; SGT p.22: Wobbe definition and meaning; UKERC Table 7: E-class >±30%, F/HA ±15%, LM6000PF ±25%; GEV Table 2: global LNGs within ±5.1% of nominal modified Wobbe); D_products §2.2 (LM6000 spec: Wobbe variation beyond ±10% may need separate fuel trains)_

The single number that matters most is the Wobbe index: heating value divided by the square root of the gas's specific gravity.

Two gases with the same Wobbe index deliver the same energy through the same fuel valve, so the engine treats them alike.

Each machine tolerates a different swing. Older E-class frames accept more than 30 percent either way, an LM6000 PF about 25, and modern F and H frames about 15.

Gas from LNG terminals around the world falls within about 5 percent of nominal, so most pipeline gas is fine.

The trouble comes with unusual gas: field gas, gas with lots of nitrogen or carbon dioxide, or a site that blends supplies. Then ask for the unit's fuel limits in writing.

**On screen:**

Wobbe index:
- Wobbe = heating value ÷ √(specific gravity)
- equal Wobbe = equal energy through the same valve
- Wobbe tolerance: E-class frames > ±30% · LM6000 PF ±25% · F/HA frames ±15%
- global LNGs within ±5.1%
- beyond ±10% may need separate fuel trains (train 1, train 2)


## Pressure and the gas compressor

_Sources: D_products §2.2 (LM6000 gas supply 675 ± 20 psig at the baseplate); H1_models §2.2 (SGT-600 needs low gas supply pressure, 24.5 bar(a)); C_permits_case_studies §2.1 (PICO p.14: gas compressor station on a 0.26-acre parcel about 500 ft away); H5_datacenter §6.1 (AOGR 2026: aeros need better fuel-gas conditioning)_

Aeroderivatives run at high pressure ratios, so they need fuel delivered at high pressure, 675 psi for that LM6000.

If the local pipeline delivers less, the site needs a fuel gas compressor: extra equipment, extra power and extra maintenance.

Industrial machines are often easier. Siemens quotes a low supply pressure of about 24.5 bar for its SGT-600, well below an aero's.

Real plants show this. The Pico plant in California, built around two LM6000s, needed its own gas compressor station on a separate parcel next door.

So ask early: what pressure does the buyer's gas arrive at, and is a compressor in someone's scope?

**On screen:**

Fuel pressure:
- pipeline pressure: ? vs LM6000 package 675 psig
- Fuel gas compressor fills the gap · scope + power + maintenance
- SGT-600 (industrial twin-shaft): 24.5 bar(a), lower than the aero
- Pico plant site plan: gas compressor station, 0.26 acre, ~500 ft away
- Checklist: pipeline pressure at the fence · compressor in scope?


## Wet, dirty and changing gas

_Sources: D_products §2.2 (LM6000 spec: liquids risk DLE flashback; ≥50 °F superheat; Na+K ≤0.2 ppm); B_emissions §2.7 (PI p.5, p.19–20: methane swinging 65–85% after a shutdown, chromatographs respond in several minutes; DLE intolerant of heavy ends); B §2.5 (WIKI: diffusion flame has wide fuel tolerance); A_fundamentals §2.11 (GEV p.12: two LM2500s in Argentina, >200,000 h on 48–69% CO2 fuel)_

Liquids in the gas are dangerous for DLE. A slug of liquid can let the flame race back into the premixer, which is called flashback.

That's why specs demand the gas be heated well above its dew point, at least 50 °F of superheat in that LM6000 contract.

Fast-changing gas is another problem. On one offshore platform, methane content swung between 65 and 85 percent within hours, faster than the analysers and the DLE controls could follow.

Salts are a slow killer. Sodium and potassium corrode hot blades, so the limit counts every source: fuel, air and injection water.

Conventional combustors are much more forgiving. Two water-injected LM2500s in Argentina have run more than 200,000 hours on gas that's half carbon dioxide.

**On screen:**

DLE premixer and gas quality:
- Liquid droplets in the gas → flashback
- Heated gas line: ≥ 50 °F superheat
- Fuel composition swings between methane 65% and 85% over a few hours; chromatograph lags (minutes); DLE flame unstable
- Na, K salts on turbine blades · Na + K ≤ 0.2 ppm
- Diffusion (SAC) combustor stays steady · two LM2500s: 200,000+ h on 48–69% CO2 gas


## Dual fuel and diesel backup

_Sources: D_products §2.4 (SGT-A35 dual fuel, automatic changeover at any load); H1_models §2.1–2.3 (SGT-400 true dual-fuel DLE with changeover at any load; SGT-600/700 dual-fuel DLE); G_products_supplement §2.3 (TMB p.5: diesel fuel boost and purge skids on the TM2500 DLE); H2_market_value §5.1 (CCJ 2025: LM intervals halved on diesel); H4_diligence §1.3 (GER-3620P: fuel severity factor 1.5 for distillate); B_emissions §2.8 (42 ppm on liquid with water injection)_

Many buyers want a second fuel, usually diesel, stored on site in case the gas supply fails. That's dual fuel.

The best systems switch fuels while running. Siemens says its SGT-A35 can change over at any load, and its smaller industrial machines offer dual-fuel DLE.

Look for the hardware. GE's TM2500 DLE trailer, for example, carries a diesel fuel boost skid and a purge skid.

Diesel costs engine life. For GE's LM engines, maintenance intervals are halved on diesel, and GE counts each hour on distillate as one and a half hours on its frames.

Diesel also emits more NOx, about 42 parts per million with water injection against 25 on gas. So check that the buyer's permit even allows diesel firing, and for how many hours.

**On screen:**

Dual fuel, gas + diesel:
- Gas supply lost → diesel as backup fuel
- online changeover · SGT-A35: any load · SGT-400/600/700: dual-fuel DLE
- TM2500 DLE: diesel fuel boost skid, diesel purge skid
- Hot section / overhaul intervals on diesel half those on gas · LM engines: intervals halved · GE frames: distillate × 1.5
- NOx: liquid fuel 42 ppm with water injection vs gas 25 ppm


## What to ask about past fuel

_Sources: H2_market_value §5.10 (liquid-fuel running should lower used value; diesel halves LM intervals); A_fundamentals §2.11 (GEV p.10: aeros cannot use vanadium-bearing fuel, V and alkali <0.2 ppm; HB p.64: ash deposits can derate up to 15%); B_emissions §2.7 (PI p.14: burner cracking from diesel nozzle caking on dual-fuel DLE units)_

On a used unit, ask for hours by fuel type. A unit that ran mostly on liquid fuel has used up more of its life than its hour meter suggests.

Aeroderivatives are strict about liquid fuel. They can't take any fuel containing vanadium, and alkali metals must also stay below 0.2 parts per million.

Poor fuel leaves deposits on the blades, and ash deposits alone can cut output by up to 15 percent.

Dual-fuel DLE units have their own history to check. Offshore operators reported burner cracking from diesel nozzle caking.

So ask for fuel analyses, hours by fuel, and the last combustor inspection. D3 shows how to read those inspection records.

**On screen:**

Used engine logbook:
- Pie chart: gas hours vs liquid hours
- vanadium, alkali: < 0.2 ppm each for aeros; crude oil flagged
- ash deposits: up to −15% output
- nozzle caking (offshore dual-fuel DLE)
- Checklist: fuel hours by type · fuel analyses · nozzle and combustor inspections


## Why hydrogen is different

_Sources: A_fundamentals §2.12 (UKERC Table 6: max laminar flame speed 54 vs 770 cm/s; LHV 35.91 vs 10.78 MJ/Nm³; flashback; [derived] 5 vol% H2 ≈ 1.6% of fuel energy; H2REV p.9, p.22: uncontrolled H2 flames >8× NOx; UKERC p.41: little NOx change up to ~35% H2 in lean premix); D_products §2.2 (LM6000 spec: >5% H2 separate start fuel; >30% H2 Group B electrical classification)_

Hydrogen is a very different fuel. Its flame travels roughly ten times faster than a methane flame.

In a premixing combustor, that fast flame can run back into the premixer. So DLE systems are the hardest to adapt to hydrogen.

Hydrogen is also light. A cubic metre carries less than a third of the energy of methane, so 5 percent hydrogen by volume is only about 1.6 percent of the fuel's energy.

Burned in an uncontrolled flame, hydrogen can make more than eight times the NOx of natural gas, though well-designed lean premix changes little up to about a third hydrogen.

It changes the whole package, not just the burner. Even that LM6000 spec says a separate start fuel may be needed above 5 percent hydrogen, and stricter electrical safety ratings above 30.

**On screen:**

Methane vs hydrogen:
- Flame speed: methane 54 cm/s · hydrogen 770 cm/s
- Hydrogen flashback up the premixer (warning)
- Energy per volume: methane 35.9 MJ/m³ · hydrogen 10.8 MJ/m³ → 5% hydrogen by volume ≈1.6% of fuel energy
- NOx: uncontrolled hydrogen flame > 8× natural gas; lean premix: little change up to ~35% H2
- LM6000 spec: > 5% H2 separate start fuel · > 30% H2 Group B electrical classification


## Reading a "hydrogen-ready" claim

_Sources: H1_models §3.3 (GE Vernova LM2500XPRESS page "up to 75% H2" vs 35% for the DLE package; 75% applies to SAC with package changes); A_fundamentals §2.12 (GEV 2024: GE aero DLE still 5%, SAC 35–85%; ETN tiers via KTH p.18–19; KTH p.40, p.48: 5 vol% H2 cuts CO2 about 1%); D_products §2.5 (SimTurbo: SGT-800 75% equipment capability, 30% in real projects at Leipzig Süd)_

Brochures now promise hydrogen. Treat each claim as a headline that needs its footnotes.

The same product can carry very different numbers. GE's LM2500XPRESS page says up to 75 percent hydrogen, but its DLE fact sheet says 35, and GE's aero DLE combustors were still at 5 percent in 2024.

Industry groups sort blends into tiers: up to 10 percent needs no changes, up to 30 needs no major ones, and anything higher means a broader refit.

The big numbers usually apply to conventional combustors with water injection, after package changes. Siemens' SGT-800 claims 75 percent capability, but its real project runs at 30.

And small blends do little for carbon. Five percent hydrogen by volume cuts carbon dioxide by only about one percent.

**On screen:**

Brochure headline: up to 75% H2!
- LM2500XPRESS: 75% (web) vs 35% (DLE fact sheet)
- GE aero DLE: 5% (2024)
- SGT-800: 75% capability vs 30% in a real project (Leipzig Süd)
- Tiers: 0–10%: no modification · 10–30%: no substantial changes · up to 100%: broader refit
- Footnote: SAC combustor, package changes required
- CO2 cut at 5% H2 by volume ≈ 1%


## Three questions for any hydrogen claim

_Sources: synthesis of scenes 8–9 (A_fundamentals §2.12; H1_models §3.3; D_products §2.5)_

So when a buyer asks whether a unit is hydrogen-ready, run three questions. First, which combustor does the claim apply to: DLE, or a conventional one with water injection?

Second, is the percentage by volume or by energy? Brochures almost always quote volume, which sounds bigger.

Third, has it been demonstrated, or is it a capability that needs new hardware, controls and safety upgrades?

And remember that claims describe the newest build. A used unit's real hydrogen limit depends on the combustor and fuel system it actually has.

**On screen:**

Three questions for a hydrogen claim:
1. Which combustor? DLE or SAC/diffusion
2. By volume or by energy?
3. Demonstrated, or 'capability' after package changes?
- Stamp on used engine: the unit you're offered, not the newest model


## What it means for a deal

_Sources: synthesis of scenes 1–10 (D_products §2.2; A_fundamentals §2.11–2.12; H2_market_value §5.10)_

So what does this mean when you're screening an offer?

First, put the unit's fuel specification next to the buyer's gas analysis. Compare the Wobbe index, heating value and contaminants before anything else.

Second, check pressure. If the site gas arrives below the engine's requirement, someone must supply and pay for a compressor.

Third, if the buyer wants dual fuel, confirm the hardware is fitted, the permit allows liquid firing, and the unit's liquid-fuel hours are known.

Fourth, treat hydrogen claims as marketing until you have the combustor type, the volume or energy basis, and a demonstration.

Next, the other big mismatch: 50 versus 60 hertz, and whether a 50 hertz unit is really an option.

**On screen:**

Offer sheet: Fuel: natural gas · Buyer site: Fuel at site: ___
- Get the fuel spec and the site gas analysis
- Pressure: compressor in scope?
- Dual fuel: hardware, permit hours, liquid-fuel history
- Hydrogen: combustor · volume vs energy · demonstrated?
- Next: C4: 50 vs 60 Hz


## Quick check

_Sources: scenes 3, 6, 8 (Q3 answer: [derived] 20 vol% H2 ≈ 7% of fuel energy from UKERC Table 6 LHVs 10.78 and 35.91 MJ/Nm³, A_fundamentals §2.12)_

Quick check. Try to answer each question before the answer appears.

Q: What does it mean when two gases have the same Wobbe index?

A: They deliver the same energy through the same fuel valve, so the turbine treats them alike.

Q: A used LM6000 ran half its life on diesel. Why should that lower its value?

A: Diesel halves maintenance intervals on LM engines, so the unit has used more life than its hour meter shows.

Q: A brochure says "20 percent hydrogen". About how much of the fuel's energy is that?

A: Only about 7 percent, because hydrogen carries less than a third of methane's energy per cubic metre. Always ask whether a figure is by volume or energy.

That's fuels. See you in the next video.
