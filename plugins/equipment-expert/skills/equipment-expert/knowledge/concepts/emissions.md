---
id: concepts/emissions
title: Emissions for traders - NOx, CO, combustors, catalysts and permits
type: concept
covers: [NOx, CO, VOC, PM, ammonia slip, thermal NOx, diffusion flame, lean premix, water injection, steam injection, SAC, WLE, DLE, DLN, SoLoNOx, SCR, oxidation catalyst, SCONOx, EMx, XONON, startup emissions, BACT, NSPS KKKK, PSD, Title V, synthetic minor, CEMS, AP-42, DLE turndown, DLE value, methane slip]
as_of: 2026-09
related: [data/emission-limits, concepts/fuels, concepts/data-center-power, concepts/site-fit, concepts/packages-and-scope, cases/us-peaker-and-cc-plants, cases/data-center-projects, models/ge-lm6000, models/solar-turbines, models/siemens-industrial]
---

# Emissions

## Key facts

- **The combustor sets the starting NOx; the catalyst sets the permitted NOx.** Water-injected (SAC) units start at about 25 ppm on gas and 42 ppm on liquid; DLE units at about 9–25 ppm; SCR cuts about 90% of what reaches it, reaching 2–2.5 ppm. (GE LM6000 engine session deck, 2010, p.9 [OEM-old]; Mariposa FDOC, BAAQMD, 11/2010, p.45 [permit]; La Luz Title V application, NMED, 02/2022, p.85 [permit])
- **Real permits are far below the federal floor.** NSPS KKKK allows 25 ppm NOx for 50–850 MMBtu/h units and 15 ppm above 850 MMBtu/h; California BACT is 2.5 ppm (simple cycle) and 2 ppm (combined cycle); xAI Memphis was approved at 2 ppm with SCR. (BC MoE / SNC-Lavalin report, 03/2013, p.27–28, p.56 [gov]; Greater Memphis Chamber, 2 Jul 2025 [unverified])
- **NOx and CO move in opposite directions.** NOx rises exponentially with flame temperature; CO rises as the flame cools and burns less completely. Low-emission design aims for a narrow window between them. (EPA AP-42 §3.1, 04/2000, p.2–6 [gov]; PI Ltd / Oil & Gas UK, 02/2015, p.11 [independent])
- **2 ppm means 2 molecules of NOx in every million (1,000,000) molecules of exhaust.** Limits are ppmvd corrected to 15% O₂, so dilution with extra air cannot make a turbine look cleaner. (BC MoE report, 03/2013 [gov])
- **Water injection:** water/fuel weight ratio typically <1, NOx −60% or more, power +5–6%, efficiency −2–3%, CO and VOC rise; needs demineralised water for life (La Luz guarantee: 13,398 lb/h NOx water per LM6000). (EPA AP-42, 04/2000, p.6 [gov]; La Luz application, 02/2022, p.53 [permit])
- **DLE works only inside a load window.** Solar SoLoNOx: 60–100% load on gas, 65–100% on liquid; LM6000 GT turndown 25% (SAC) vs 50% (DLE); analysts put the DLE floor at roughly half load, about 35% with turndown upgrades. Below it NOx climbs back and CO can exceed 5,000 mg/Nm³ against a 100 mg/Nm³ limit. (PI Ltd, 02/2015, p.12–14 [independent]; GE 2017 catalog, 12/2016 [OEM-old]; SemiAnalysis, 10 Sep 2026 [analyst])
- **DLE dislikes changing fuel.** Offshore methane swinging 65–85% within hours caused rumble, flameouts and OEM re-tuning; 3 of 6 UK offshore DLE units were converted back to SAC (advocacy study). (PI Ltd, 02/2015, p.5, p.14, p.19–20 [independent])
- **Simple-cycle SCR is harder.** Exhaust above 863 °F exceeds a standard catalyst's 600–700 °F best range, so plants use high-temperature catalyst or dilution air; this is why combined cycle gets ~2.0 ppm and simple cycle 2.5 ppm. (Mariposa FDOC, 11/2010, p.45–46 [permit])
- **Startups are the dirtiest half-hour.** Mariposa (LM6000PC Sprint) permits 14.2 lb NOx per 30-minute startup; startups and shutdowns add about 30% to annual NOx. (Mariposa FDOC, 11/2010, p.29–31, p.97, p.115–116 [permit])
- **Tonnage decides permit difficulty.** PTE above 250 t/yr pushes a US simple-cycle plant into PSD; 100 t/yr triggers Title V; ozone areas such as Dallas and Houston draw the line at 25 t. Synthetic-minor caps on hours or fuel avoid review but limit how hard the buyer can run the unit. (SemiAnalysis, 10 Sep 2026 [analyst])
- **DLE and catalysts carry value.** EIA's reference aero peaker assumes DLE + SCR + CO catalyst; in 2010 upgrading Mariposa to LM6000PF 15 ppm DLN would have cost +$1.5 M per turbine (about $25,000/ton vs a $17,500 threshold). (EIA / Sargent & Lundy, 01/2024 [gov]; Mariposa RTC, CEC docket 09-AFC-3, 10/2010, p.6–7 [permit])
- **SAC→DLE is not a bolt-on.** DLE is bulkier, needs new controls and fuel systems, and OEM involvement. (Wikipedia "Dry low emission", 11/2026 [unverified]; course synthesis [course-synthesis])
- **Oxidation catalyst:** about 85% CO and 50% VOC removal (La Luz); >90% CO and 85–90% formaldehyde (EPA). US HAP rules effectively require CO catalysts on new turbines. (La Luz application, 02/2022, p.85 [permit]; EPA AP-42, 04/2000, p.7 [gov]; BC MoE report, p.35 [gov])
- **Recip gas engines** are rated at a 90 ppm NOx basis (@15% O₂) and generally need SCR in the US; they also have higher methane slip than turbines. (Wärtsilä 34SG Balancer leaflet, 04/2022 [OEM]; GE Vernova, ©2026 [vendor-claim])

## How it works

### What comes out of the stack

- Burning natural gas makes mostly CO₂ and water. Permit pollutants come in much smaller amounts: NOx, CO and, to a lesser extent, VOC. PM matters mainly with liquid fuel. HAP and SO₂ are trace to low. (EPA AP-42, 04/2000, p.2 [gov])
- Two families (EPA p.2): **NOx** comes from high temperature; **CO, VOC/UHC, HAP and PM** come mainly from incomplete combustion. They respond in opposite directions to flame temperature and load.
- **NOx = NO + NO₂**, reported as NO₂ mass. It is not nitrous oxide (N₂O), a separate greenhouse gas. Thermal NOx forms mostly as NO (95–98%), which later oxidises to NO₂. (BC MoE report, 03/2013, p.6–7 [gov]; Mariposa FDOC, p.38 [permit])
- **SO₂** follows fuel sulfur; AP-42 assumes all fuel sulfur becomes SO₂. It matters only with heavy oils; BC recommends no SO₂ limit for natural gas. (EPA p.3, p.11; BC p.9, p.61 [gov])
- **PM** is "negligible" on gas and "marginally significant" on distillate. Filterable PM (Method 5 filter) and condensable PM (Method 202 impinger "back half", generally <1 µm). (EPA p.4–5 [gov]) Turbine PM is almost all <1 µm, so it counts as both PM10 and PM2.5. (Mariposa FDOC p.24 [permit])
- **GHG:** nearly all fuel carbon becomes CO₂ (factors assume 99.5% conversion for gas, 99% for oil). Exhaust CH₄ is unburned fuel. N₂O is minimised above 1475 °F. (EPA p.5, p.11 [gov])
- **HAP:** formaldehyde is about two-thirds of gas-turbine HAP; the rest is PAH, benzene, toluene, xylenes. HAP rises at reduced load like CO, so US rules use CO as the HAP surrogate. (EPA p.5; BC p.35 [gov])
- **UHC** comes from local fuel-rich zones and follows CO. (PI Ltd, 02/2015, p.11 [independent])

### Why a hot flame makes NOx

- Turbine sizes in AP-42 range from 300 hp to more than 268,000 hp, averaging 40,200 hp; main fuels natural gas and No. 2 distillate. (EPA AP-42, p.1 [gov])
- A gas turbine compresses air up to about 30 times ambient pressure, burns fuel, then dilutes the hot gas with more compressor air so turbine inlet temperature stays below material limits (up to 2600 °F). More than 50% of shaft power drives the compressor. (EPA AP-42, p.1–3 [gov])
- The **overall** mixture is very lean, but a **diffusion flame** mixes and burns fuel and air at the same time, so local zones burn near stoichiometric. Hot spots reach about 1,871–1,927 °C (3,400–3,500 °F), i.e. about 1,900 °C. (EPA p.1, p.4 [gov]; Wikipedia, 11/2026 [unverified])
- **Thermal NOx** (Zeldovich mechanism): N₂ and O₂ from the air react at high temperature. Rate rises exponentially with temperature and linearly with residence time. Significant above about 1850 K (≈1577 °C). Peak thermal NOx occurs slightly fuel-lean. Dominant for gas and distillate. (EPA p.3, p.6 [gov]; PI p.11 [independent]; NETL H2 review, 08/2022, p.7–8 [gov]: "roughly above 1500 °C")
- **Prompt NOx** (early flame reactions with hydrocarbon radicals): usually negligible. **Fuel NOx** (fuel-bound nitrogen): natural gas has essentially none, so nearly all gas NOx comes from the air; matters above about 0.3% fuel N. (EPA p.3 [gov]; NETL H2 review p.5 [gov])
- Dilution air added after the hot zone **does not remove NOx** already formed. "Overall lean" does not mean "low NOx". (EPA p.3 [gov])
- At equilibrium a typical F-class flame would hold about 820 ppmv NO; real NO is far below because residence time is short. CO sits above equilibrium (about 2 ppmv). (UKERC/ETI review, 09/2016, p.21 [independent])
- Every control either keeps the flame cooler (water, steam, lean premix) or cleans the exhaust (SCR). Three NOx levers in permits: lower peak temperature, shorten residence time, lower O₂ in the primary zone. (Mariposa FDOC p.38 [permit])

### CO and the emissions window

- CO forms when residence time at high temperature or mixing is insufficient to finish oxidation; CO→CO₂ is slow. Dilution air can quench burnout; large liquid droplets make it worse. (EPA p.4 [gov])
- Plot NOx and CO against flame temperature: NOx rises on the hot side, CO/UHC on the cold side. DLE aims for the narrow band between. (PI p.11, "Emissions Characteristics" [independent])
- Turndown on lean-premix units is usually limited by **CO**, which rises steeply at low load. (UKERC, 09/2016, p.6, p.21, p.26 [independent])

### Tool 1: water or steam injection (SAC / WLE)

- Demineralised water or steam is sprayed into the combustion zone through the fuel nozzles or combustor cover. It acts as a heat sink and absorbs latent heat, lowering peak flame temperature. Hardware: water pump, filter, flow meters, stop and control valves under the turbine control system. (EPA p.4, p.6; BC p.17 [gov])
- Engines built this way use a standard (single) annular combustor, **SAC**: one ring of fuel nozzles; simple, light, reliable, dual-fuel friendly. "Single Annular Combustor" (BC, WIKI) and "Standard Annular Combustion" (PI) are the same thing. (BC p.7 [gov]; PI p.3, p.10 [independent])
- Effects (EPA p.6 [gov]): water/fuel weight ratio typically <1; NOx −60% or more; efficiency −2–3%; power +5–6% (extra mass through the turbine at the same inlet temperature); CO and VOC rise in proportion to water. BC: CO rises further at part load. (BC p.22 [gov])
- Efficiency penalty by model: Trent WLE vs DLE 1.0–1.8 points; LM2500/LM6000 1.4–1.9 points; LMS100 0.6 points; overall 0.5–2 points. GE's LM2500 example: SAC makes about 1.5 MW more, DLE about 1.5 points more efficient. (UKERC, 09/2016, p.6, p.21 [independent]; GE Vernova whitepaper GEA34108, 2024, p.16 [OEM])
- Steam injection: EPA says it carries the same 2–3% penalty; BC says "no significant reduction" in overall plant efficiency because no latent heat is lost, but it needs steam-raising equipment; "no longer widely used" (2013). Water injection is still used on aeroderivatives (also for hot-day power), not widely on large frames. (EPA p.6; BC p.17 [gov])
- Downsides: early systems caused premature combustor repair; "dynamic pressure wear"; water-treatment volume and space; high variable cost. EPA NSPS requires monitoring the water-to-fuel ratio when wet injection is used for compliance. (BC p.17, p.41 [gov]; Wikipedia [unverified])
- **SPRINT** (spray into the compressor) is for power, not NOx: a different purpose. (BC p.67 note b [gov])
- Water demand per LM6000PC Sprint (La Luz guarantee, 90 °F, 5,100 ft): NOx water 13,398 lb/h, Sprint water ≤10,505 lb/h, together ≈24,000 lb/h, all lost up the stack. Pico (2 × LM6000PC Sprint CC): 110 gpm demineralised water to the CTGs (93 gpm NOx water + 17 gpm Sprint). (La Luz application, 02/2022, p.53 [permit]; Pico Staff Assessment, CEC, 03/2003, p.162 [permit]) See [concepts/site-fit](site-fit.md#water).

### Tool 2: dry low emissions (DLE / DLN / SoLoNOx)

- Fuel and air are mixed thoroughly **before** burning (lean premix), so the flame burns lean and even, with no hot spots. Peak temperature in some systems stays below about 1,538 °C (2,800 °F). Air-to-stoichiometric-air ratio about 1.4–3.0 (roughly twice the theoretical air). (EPA p.1, p.6 [gov]; Wikipedia [unverified])
- As of 2000, "the majority of gas turbines currently manufactured are lean-premix staged combustion turbines". (EPA p.1 [gov])
- **Staging:** practical DLE has several combustion modes; burner rings or sub-sections switch in as fuel flow rises, coordinated with air bleed and guide vanes to keep the premix lean. A small diffusion **pilot** gives ignition and stability. Two-stage lean/lean (fuel-staged) or rich/lean (air-staged; EPA counts both as DLN). (EPA p.6 [gov]; PI p.12 [independent])
- **Geometry:** SAC has one ring of fuel nozzles; DLE has two or three rings with premixers. LM1600/LM2500/LM6000 use double/triple annular domes with radial and circumferential staging, plus Enhanced Lean Blowout (ELBO) injection and Acoustics and Blowout Avoidance Logic (ABAL). (Wikipedia [unverified]) GE LM6000 DLE2: dual-annular, 15 TAPS premixers; inner/outer pilots from ignition to idle, inner main idle to about 20%, both mains about 20–100%. GE DLE path: diffusion → DLE1 (25 ppm) → DLE1.5 (15 ppm) → DLE2. (GE LM6000 engine session deck, 2010, p.137–141 [OEM-old])
- Early GE DLN put about 83% of fuel through lean premixed injectors and about 17% through a central tube. (NETL H2 review, 08/2022, p.10 [gov])
- **Names:** DLN, DLE (GE: DLE, DLN-1, DLN-2, DLN-2.6), SoLoNOx (Solar). (EPA p.6; BC p.18 [gov])
- **Achievable:** first-generation DLN 47 mg/m³ (≈25 ppm); refined 17–28 mg/m³ (≈9–15 ppm); some reach 15 ppm (28.2 mg/m³) at 100% MCR and 9 ppm (16.9 mg/m³) with advanced DLE; below 16.9 mg/m³ needs SCR. DLE cuts NOx "by up to 90%" (PI) or "up to 97%" (WIKI) vs uncontrolled diffusion, depending on baseline. (BC p.18, p.22 [gov]; PI p.12 [independent])
- **Model ratings:** LM6000 PD 25 ppm, PF 15 ppm; SGT-800 15 ppm; Titan 250/350 SoLoNOx options 9, 15 or 25 ppm. Full table: [data/emission-limits §D2](../data/emission-limits.md#d2-model-ratings-before-after-treatment).
- **Efficiency:** DLE avoids the water-injection heat-rate penalty. A general "DLE is more fuel-efficient" claim (mazecs.com handout, undated [vendor-claim]) is unsupported; PI reports DLE air bleed raising CO₂ by about 2–3%. (EPA p.6 [gov]; PI p.13 [independent])
- No injection water needed: matters on desert data-center sites. (Course synthesis [course-synthesis])
- **Older handbook example:** Siemens SGT-600 DLE (EV cone burners, 18 burners) below 25 ppmv over 50–100% load (NETL/DOE Gas Turbine Handbook ch. 1.1, Soares, c.2006, p.25 [gov]); a newer source gives NOx and CO below 9 vppm and turndown to 50% for the current SGT-600 DLE — see [models/siemens-industrial](../models/siemens-industrial.md).
- **What a DLE combustor looks like:** one aero DLE example has 75 premix cups in 30 removable modules, arranged in three rings, with 20 acoustic ("elk-horn") baffles; users' rule: "do not map until the problem at hand is understood" (Combined Cycle Journal No. 81, 2025, p.36–37 [trade-press]).
- **Combustor life at a NOx level:** GE RQM combustor rated for 32,500 h combustor life at 25 ppm NOx (GE Vernova Gas Power catalog, 10/2025, p.44 [OEM]).

### DLE's load window and fuel sensitivity

- **Load window.** SoLoNOx stays in low-emission mode only between 60% and 100% load on gas and 65–100% on liquid. Below it the guide vanes open fully, temperature control ends, the mixture leans out and pilot fuel rises for stability: NOx and CO both rise ("hockey stick"). PI: "load has to be above 60%" generally. (PI p.12–13 [independent])
- A DLE test unit below 60% load: NOx above the BREF limit of 50 mg/Nm³, CO "dramatically" above 5,000 mg/Nm³ vs a 100 mg/Nm³ limit. SAC CO is negligible except at low load, where it typically exceeds 150 mg/Nm³; SAC NOx rises roughly linearly with load; DLE NOx is lower and flatter. (PI p.14–16 [independent])
- Vendor minimum continuous loads within 25 ppm NOx and 50 ppm CO: RB211-G62 DLE 12.3 of 27.9 MW; Trent 60 DLE 25.8 of 52.5 MW (about 44–49% of rating); Solar Titan 130 7.7 of 14.8 MW (older rating). The figure is model-specific. (Rolls-Royce note in BC MoE report, p.64 [OEM-old])
- Vendor guarantees are usually given at 100% MCR and do not apply at minimum continuous load. (GE note, BC p.67 [gov])
- **Why offshore DLE ran badly (context for island data-center plants):** N+1 or load-share is standard offshore practice (187 of 192 units ran in load share). Of 91 units with load data, 66 ran below 70% load and 45 below 60%; average 53%. The 6 DLE units averaged 71%; one ran at 44%. (PI p.8–9 [independent]) Island data-center plants with N+1 spares face the same arithmetic. (Course synthesis [course-synthesis])
- **Fuel sensitivity:** narrow air/fuel tolerance makes DLE intolerant of rapid gas-composition changes (flameouts, trips, more flaring) and of heavy ends (C10+). On one platform CH₄ swung 65–85% and heating value roughly 1000–1350 BTU over about 22 hours after a shutdown; online chromatographs respond in several minutes, too slow. (PI p.5, p.13–14, p.19–20 [independent]) See [concepts/fuels](fuels.md).
- **Rumble** (combustion dynamics / thermoacoustics): heat-release oscillations couple with acoustics and cause early component failures; fuel control is tuned engine by engine to avoid "noise islands". Frequent "fuel mapping" re-tuning needs OEM specialists. Internal leakage between burner rings gives high CO/UHC. (PI p.13–14, p.20 [independent])
- **Other failure modes:** lean blowout (flame goes out; a significant cause of unscheduled DLE trips), flashback (flame runs upstream into the premixer), auto-ignition in the premixer. (Wikipedia, "Dry low emission", rev. 18 Nov 2026 [unverified])
- **Predictive diagnostics study:** a 2023 machine-learning study (XGBoost + K-Means) found an "optimal" temperature band of 744.68–829.64 °C: below it lean-blowout risk rose, above it NOx rose (2023 study as reported by Wikipedia, "Dry low emission", "Predictive Diagnostics" section, rev. 18 Nov 2026 [independent]). Caveat: the study itself was not seen, and the article does not say which temperature was measured; at that level it is almost certainly an exhaust or turbine temperature, not flame temperature. Do not use the band as a setpoint.
- **Cost:** offshore DLE overhaul up to £300,000 more per major overhaul, roughly every 24,000 fired hours. (PI p.13–14 [independent])
- **Field record (UK continental shelf, 6 DLE units):** 3 converted back to SAC because of rumble; 2 had burner cracking from diesel nozzle "caking"; 1 dual-fuel unit could not run long on diesel. Only single-fuel mechanical-drive DLE ran reasonably. Gas/diesel changeover trips were common even on SAC dual-fuel units. (PI p.14, p.20 [independent])
- **Context:** PI is an advocacy note arguing DLE is not Best Available Technique for existing UK offshore turbines. Onshore, on stable pipeline gas at high load, DLE is "well developed ... extensive operating experience ... widely used". (PI p.4–5 [independent]; BC p.22 [gov])
- GE LM6000 fleet (ORAP 2010): DLE package availability about 96.1% vs SAC 98.x%. (GE LM6000 engine session deck, 2010, p.15–16 [OEM-old])

### Tool 3: clean the exhaust (SCR and oxidation catalyst)

- **SCR (selective catalytic reduction):** ammonia (anhydrous, aqueous, or urea) is injected through an ammonia injection grid ahead of a honeycomb catalyst; NOx + NH₃ + O₂ → N₂ + H₂O. Needs minimum O₂ and the right temperature. Catalysts: vanadium/titanium base-metal oxides, zeolites or precious metals. Sensitive to temperature and poisoning; needs periodic replacement. (EPA p.7 [gov]; BC p.19 [gov]; Mariposa FDOC p.19, p.39–40 [permit])
- **Removal:** 65–90% (EPA 2000); >90% and 90–95% (BC 2013); 80–90% (UKERC 2016); about 90% (La Luz 2022). (EPA p.7; BC p.19, p.58 [gov]; UKERC p.22–23 [independent]; La Luz p.85 [permit])
- **Temperature window:** EPA: typically 450–850 °F; above 850 °F (≈454 °C) NOx and NH₃ pass through unreacted (conventional catalysts). BC: conventional 315–400 °C inside an HRSG; high-temperature SCR 400–600 °C for simple cycle. UKERC: traditional 200–425 °C; "hot" zeolite to about 580 °C. Mariposa: standard catalyst >90% at 600–700 °F; high-temperature catalyst <90% above 800 °F; simple-cycle exhaust >863 °F ("hotter than 860 °F"), so high-temperature catalyst or dilution air (which can cause hot spots and non-uniform flow). La Luz: typical 800–1,000 °F (minimum avoids ammonium salts, maximum avoids sintering). Ammonia injection starts only when the catalyst reaches 600 °F. (EPA p.7; BC p.19 [gov]; UKERC p.22–23 [independent]; Mariposa FDOC p.45–46, p.66; La Luz p.85 [permit])
- **Why combined cycle gets a lower limit:** the HRSG cools the exhaust into the ideal window: about 2.0 ppm CC vs 2.5 ppm simple cycle. (Mariposa FDOC p.45 [permit])
- **Ammonia slip:** unreacted NH₃. Typically "well below 7 mg/m³" (BC); about 5 ppm (UKERC) or 2–10 ppm (NETL). Limits: 5 ppm in California, 10 ppm at La Luz; BC proposes 3.5 mg/m³. Slip is computed from injection rate and NOx removed. (BC p.9, p.19, p.61 [gov]; UKERC p.22–23 [independent]; NETL H2 review p.13 [gov]; Mariposa FDOC p.96, p.100; Orange Grove PTO p.16; La Luz p.35 [permit])
- **Ammonia logistics:** 19% aqueous ammonia (19.5% at La Luz) delivered by tanker; under 20% avoids the anhydrous hazard and can be exempt from RMP/CalARP. Pico: 10,000 gal storage; a spill of only 8 gal could exceed 75 ppm at the fenceline, so secondary containment under the unloading pad. La Luz: 6,000-gal tanks (TK-1 listed at 4,962 gal), weekly deliveries. (Pico SA, 03/2003, p.66–67; Mariposa FDOC p.41; La Luz p.11, p.34, p.85; Orange Grove PTO p.14 [permit])
- **Side effects:** secondary PM (ammonium nitrate, a winter phenomenon), nitrogen deposition on habitat (Pico mitigated with a 40-acre serpentine preserve), and toxics: ammonia is the largest toxic air contaminant by mass at Mariposa (about 56,000 lb/yr for four turbines at 5 ppm slip), then formaldehyde (about 3,725 lb/yr). Catalysts can **increase** PM by converting SO₂ to SO₃ (sulfuric acid, ammonium sulfate), one reason simple-cycle PM exceeds combined-cycle PM. (Mariposa FDOC p.32, p.41–43, p.62–63; Mariposa RTC p.8–9; Pico SA p.6 [permit])
- **Other downsides:** higher capital cost, catalyst degradation, ammonia exposure, minor back-pressure. Landfill and digester gas poison catalysts. (Wikipedia [unverified]; EPA p.7 [gov])
- **Oxidation catalyst (CatOx):** platinum, palladium or rhodium; no reagent. CO >90% and formaldehyde 85–90% (EPA); CO ~85%, VOC 50% (La Luz); ~90% (UKERC). Can share a housing with SCR. Most US peakers now carry both. "Good combustion practice" plus oxidation catalyst is CO BACT. (EPA p.7 [gov]; La Luz p.85 [permit]; UKERC p.23 [independent]; Mariposa FDOC p.47–48 [permit])
- **SCONOx / EMx:** no ammonia; oxidises CO→CO₂ and NO→NO₂, absorbs NO₂, then regenerates. Guarantee 1 ppm CO and 2 ppm NOx (unverified as of 2000); BC: <1.9 mg/m³ NOx, nearly 100% CO removal, EPA Region 9 LAER in 1998, extra 30% fine-PM cut, significant cost. At Redding Unit 5 (45 MW CC) it "is not able to reliably and continuously operate" at 2.0 ppm; needs steam for regeneration (simple cycle lacks it); dampers unproven under peaker cycling. (EPA p.7; BC p.19, p.56 [gov]; Mariposa FDOC p.40–44 [permit])
- **XONON:** flameless catalytic combustion inside the combustor (not exhaust clean-up); claim <3 ppm NOx and <10 ppm CO/UHC; not fully demonstrated as of 2000; only to 10 MW by 2010. Historical. (EPA p.8 [gov]; Mariposa FDOC p.39 [permit])
- **SNCR** needs 1,400–2,100 °F (NETL: 1500–1950 °F vs 900–1200 °F turbine exhaust), so it does not suit turbines. (Mariposa FDOC p.40 [permit]; NETL H2 review p.13 [gov])
- **FGR/EGR:** recycling 30–50% of flue gas dilutes the flame and raises CO₂ concentration for capture. (NETL H2 review p.11 [gov])
- **Catalyst life and formaldehyde (O&M experience):** SCR catalyst life ranges from 1,000 to 40,000 hours depending on operation (a "depends on duty" range, not a design number); fouling, sodium and sulfur poisoning and sintering degrade it; over-injecting ammonia only adds slip (Combined Cycle Journal No. 81, 2025, p.101 [trade-press]). A CO catalyst captures 60–80% of formaldehyde, and low-load formaldehyde can be very high (same, p.39). A vendor CFD redesign of an ammonia injection grid claims 15–25% ammonia savings (same, p.20 [vendor-claim]).
- **Hydrogen and water use:** Siemens aeroderivatives burning 100% H₂ with water injection (WLE) need about 20 t/h of demineralised water to hold about 25 ppm NOx (NETL, "A Literature Review of Hydrogen and Natural Gas Turbines", DOE/NETL-2022/3812, 08/2022, p.17 [gov]).

### Load, ambient and transients

- Turbines normally run at 80% load or more. At lower load or during frequent load changes, flame temperature falls, efficiency drops and combustion is less complete: NOx generally falls, CO/VOC/HAP rise. DLE is the exception below its window. (EPA p.3–5 [gov]; PI p.12, p.14–15 [independent])
- AP-42 factors apply only at ≥80% load; using them for cycling plant underestimates CO and VOC. (EPA p.3, p.10 [gov])
- Higher humidity and lower ambient temperature lower NOx; emissions vary by 30% or more with ambient humidity and temperature. (EPA p.4 [gov])
- Averaging time interacts with duty: Ontario's 24-hour CO averaging (drafted for compressor stations) causes "many spikes in CO" for plants starting several times a day. (BC p.34 [gov])
- Fast AI-load swings can push turbines below the DLE floor, where NOx, CO and unburned hydrocarbons jump. (SemiAnalysis, 10 Sep 2026 [analyst]) See [concepts/data-center-power](data-center-power.md).

### Startup, shutdown and commissioning

- Emissions spike at start because load and efficiency are low and catalysts are cold; CEMS lag, ammonia-flow stabilisation and dilution-air tuning lengthen the event. (Mariposa FDOC p.64–66 [permit])
- Mariposa model, LM6000PC Sprint: minutes 0–10 manufacturer start 3.5 lb NOx; minutes 10–24 essentially uncontrolled at 0.733 lb/min; at minute 24 the catalyst passes 600 °F and ammonia goes in; minutes 24–30 controlled at 0.073 lb/min. Total 14.2 lb NOx per startup. Startups and shutdowns add about 30% to annual NOx. Full table and other plants: [data/emission-limits §C](../data/emission-limits.md#c-startup-shutdown-and-commissioning-limits).
- Ramp rates in the same file: more than 12 MW/min (Mariposa) and "as high as 25 MW per minute" for simple-cycle turbines generally. (Mariposa FDOC p.65–66 [permit])
- La Luz's guarantee lists a 10-minute start to base load; the 10-minute conditions add SCR/HRSG purge requirements. (La Luz p.53–54, p.58 [permit])
- Commissioning runs unabated for up to 200 h per turbine at Mariposa (51 lb/hr NOx cap); the catalyst goes in after impurities and lubricants burn off. (Mariposa FDOC p.25–27 [permit])

### How limits are written and converted

- Forms: ppmvd at 15% O₂; mg/m³ at 15% O₂; output-based (kg/MWh, lb/MWh, kg/GJ output); input-based (lb/MMBtu). (BC p.7 [gov])
- Output-based limits reward efficiency: CARB/SCAQMD scale ppm by EFF/25%. BC recommends dropping that scaling. (BC p.26–28, p.56–57 [gov])
- Concentration → mass: Mariposa converts 2.5 ppm @15% O₂ → 8.80 ppm @0% O₂ → 0.00915 lb/MMBtu (F-factor 8,710 dscf/MMBtu) → × 481 MMBtu/hr = 4.40 lb/hr. Conversions table: [data/emission-limits §E2](../data/emission-limits.md#e2-unit-conversions).
- Heating-value basis: AP-42 factors are on HHV (1020 Btu/scf); turbine efficiencies on LHV; LHV ≈ 90% of HHV for gas. (EPA p.10; BC p.12 [gov])

### Emission factors (AP-42)

- Factor (lb/MMBtu, HHV) × heat input = mass emissions. Ratings A (best) to E. Uncontrolled gas NOx 0.32, water-steam 0.13, lean premix 0.099 lb/MMBtu, implying roughly 59% and 69% reduction (arithmetic, not stated by EPA). Worked example: 100 MMBtu/h of gas emits about 32 lb/h NOx uncontrolled, 13 lb/h with water injection, about 10 lb/h with lean premix. (EPA p.10 [gov])
- **CO anomaly:** uncontrolled CO factor 0.082 is higher than water-injection 0.030 and lean-premix 0.015, opposite to physics; EPA could not explain it beyond different data sets. A data-quality lesson. (EPA p.10 [gov])
- If an HRSG is not duct-fired, simple-cycle factors also apply to CC; duct burners add their own emissions. (EPA p.3 [gov])
- CO₂ factors 110 (gas) and 157 (distillate) lb/MMBtu come from EPA's equation: gas CO₂ = 0.0036 scf/Btu × %CON × C × D (C = 75% carbon, D = 4.1E+04 lb/10⁶ scf); distillate 26.4 gal/MMBtu × %CON × C × D (C = 87%, D = 6.9 lb/gal). (EPA p.11 [gov]) Full table: [data/emission-limits §E1](../data/emission-limits.md#e1-epa-ap-42-uncontrolled-factors-80-load-lbmmbtu-hhv).
- Vendor PM2.5 examples: GE about 1.5 kg/h for 18–33 MW simple-cycle units and about 3 kg/h near 100 MW; Hitachi H-80 (99.3 MW) 0.8 kg/h. (BC p.17 [gov])
- LM6000 PM: 41 source tests average 0.0026 lb/MMBtu (max 0.0047), about 0.67–2.44 lb/hr; the same unit can differ by a factor of 3 between years. GE's standard PM guarantee for LM6000PC Sprint is 3.0 lb/hr; La Luz's 4 lb/hr. GE's four PM sources: fuel sulfur to sulfates/ammonium salts (about half the sulfur); ambient particles through inlet, tempering and dilution air; dissolved solids in injection and Sprint water; Method 202 artifacts. No add-on PM control is feasible: a baghouse outlet is typically 0.0013–0.01 gr/scf while turbine exhaust is already 0.00118 gr/dscf. (Mariposa FDOC p.57–63; Mariposa RTC p.4–5; La Luz p.53 [permit])

### Permits: what decides them

- **NSPS KKKK** is the federal floor for new US turbines: 42 ppm (<50 MMBtu/h), 25 ppm (50–850), 15 ppm (>850); 150 ppm part-load/arctic/cold. About 10× looser than BACT. (BC p.27–28 [gov]; Mariposa FDOC p.81, p.83 [permit])
- **BACT** (best available control technology) is set case by case: list options, screen feasibility, rank, survey limits at comparable plants, set the limit. Mariposa: survey of peer LM6000/LMS100 plants → 2.5 ppm NOx (1-hr) by CEMS; CO went below achieved-in-practice to 2.0 ppm (3-hr) because high simple-cycle exhaust temperature does not hurt oxidation catalysts; POC 1 ppm; PM via PUC gas, inlet filtration and good combustion; SO₂ via fuel sulfur ≤1 grain/100 scf (scrubbers infeasible below about 1 ppm SOx). (Mariposa FDOC p.37–64 [permit])
- BACT, BAT, BATEA, RACT, BARCT, LAER and MACT are different legal tests. (BC p.5–7, p.35–36, p.59 [gov])
- **Tonnage:** PTE >250 t/yr → PSD for simple cycle (100 t/yr for combined cycle as "steam electric"); >100 t/yr → Title V (5-year term); non-attainment lines 100/50/25/10 t/yr with offsets 1.1–1.5:1. **Synthetic minor:** enforceable hour or fuel caps keep PTE under the line; changing the cap later triggers full review "as if the plant were new". (SemiAnalysis, 10 Sep 2026 [analyst]) New Mexico ruled Oracle Jupiter's caps (1.1 t below 250 t) not "practically enforceable". (same [analyst])
- **Offsets:** BAAQMD requires NOx/POC offsets above 10 tpy (1.15:1 above 35 tpy). Mariposa bought 45.9 tpy × 1.15 = 52.8 tpy of ERCs from Owens Corning furnace modifications in Santa Clara. Orange Grove used Carl Moyer mobile-source funding at $16,000/ton for NOx 6.86, PM10 3.76, SOx 0.40 and VOC 1.70 tpy. (Mariposa FDOC p.30–31, p.75–76; Orange Grove petition p.33–34 [permit])
- **Operating caps travel with the permit:** Mariposa 5,200 h/yr and 300 starts per turbine (16,900 h all four); Orange Grove 6,400 h combined; La Luz 8,760 h with 1,000 starts. CEC cites actual peaker use of about 600 h/yr and 200 starts. (Mariposa FDOC p.19; Orange Grove PTO p.11; La Luz p.85 [permit])
- **Exemptions used by speed-driven data-center projects:** "temporary" use under 365 days (xAI Memphis consultant argument); Mississippi "temporary-mobile" for trailer-mounted turbines up to 12 months with no air permit (challenged in federal court); EPA Acid Rain guidance for islanded plants; recip non-emergency use within a 100-hour limit. (The Register, 8 May 2025 [trade-press]; SemiAnalysis, 10 Sep 2026 [analyst]; US EPA, 27 Jul 2026 [gov]; Columbia Sabin summary [unverified])
- **Speed:** an air permit "can take a year or more even in the fastest states". "Permitted" does not prove tenant, finance, equipment or gas. (SemiAnalysis, 10 Sep 2026 [analyst])
- **California process:** CEC licenses thermal plants ≥50 MW (AFC; 6- or 12-month track; Staff Assessment; hearings; PMPD with ≥15-day comment; decision; 30-day reconsideration window). The air district issues a PDOC then FDOC; Authority to Construct only after the CEC licence; Title V application within 12 months of first fire; Acid Rain applications 24 months before first fire. Mariposa PDOC 18 Aug 2010, comments to 27 Sep 2010, FDOC Nov 2010. Post-certification changes need a petition to amend (Orange Grove 2021). New Mexico has no CEC-type agency: NSR permit plus Title V renewal. (Pico SA p.3–12; Mariposa FDOC p.7–8, p.78–80; Orange Grove petition p.2–5; La Luz p.3, p.9 [permit])
- **Monitoring regime:** La Luz is subject to NSPS KKKK and TTTT and Acid Rain, not CAM, MACT YYYY or 40 CFR 68; it was a PSD major source for GHGs until the Tailoring Rule was vacated. Mariposa escapes CAM because uncontrolled CO is about 70 tpy (<100). (La Luz p.87, p.90–91; Mariposa FDOC p.84–85 [permit])

### Monitoring: CEMS, PEMS and source tests

- **CEMS** measures NOx plus a diluent (O₂ or CO₂), often CO and NH₃, recorded at least every 15 min and rolled into clock-hour, 3-hr, daily and 12-month values. **PEMS** predicts from process data: cheaper but "perceived as less sensitive" to upsets. (BC p.40–43, p.61 [gov]; Mariposa FDOC p.98–99 [permit])
- Thresholds: CEMS above 25 MW in BC, Alberta, Ontario; 1–2 manual stack surveys per year below 25 MW in Alberta; CARB requires CEMS on cogeneration and CC units ≥2.9 MW, source tests annual if NOx >25 tons/yr, otherwise every 8,400 operating hours. (BC p.32, p.40–43 [gov])
- Dual-range analysers catch startup spikes and low steady values: La Luz Teledyne T200M/T300M, NOx 10/150 ppm, CO 10/2,000 ppm, 1-hr averaging, Yokogawa fuel flowmeter. (La Luz p.23 [permit])
- Orange Grove also monitors exhaust temperature, gross MW, water-injection rate, SCR inlet temperature and ammonia rate; violations reported within 96 hours; records kept 5 years; CEMS software changes need 2 weeks' notice. (Orange Grove PTO p.14–18 [permit])
- Federal framework: Part 75 Acid Rain CEMS (NOx, SO₂, CO₂, RATA, DAHS); Part 60 Appendices B and F for CO CEMS; Part 73 SO₂ allowances; KKKK excess-emission reports every 6 months. Test methods: EPA 7E (NOx), 10 (CO), 3A (O₂), 25A/18 (VOC), 5 + 201A/202 (PM), 320 or BAAQMD ST-1B (NH₃), 9 (opacity); also 20 (NOx), 25 (UHC); tests at ≥80% of rated load. La Luz initial test 11/10/2015 (Methods 7E, 10, 320); RATA 07/30/2021. (Orange Grove PTO p.12–17; La Luz p.95; Mariposa FDOC p.85–86 [permit]; BC p.68–69 [gov])

### Toxics, GHG and plant-level emissions

- Mariposa HAPs total 4.27 tpy, under major-source thresholds of 10 and 25 tpy. Cancer risk 0.3 in a million (resident), 1.3 (worker, mostly the diesel fire pump); chronic HI 0.015; acute HI 0.026. HRA assumes residents exposed 24 h/day, 350 days/yr for 70 years; workers 8 h/day, 245 days/yr for 40 years. Pico: cancer risk 0.133 in a million, chronic HI 0.014, acute HI 0.205. (Mariposa FDOC p.34, p.77, p.128; Pico SA p.132 [permit])
- GHG: Mariposa about 430,000 metric t CO₂e/yr potential for 8.13 million MMBtu; La Luz about 156,500 short tons CO₂e per turbine; SF₆ breaker leakage counted (150 lb at 0.1% leak at Mariposa; 85 lb at 1% at La Luz). GWPs differ by vintage: CH₄ 21 / N₂O 310 (Mariposa) vs 25 / 298 (La Luz). La Luz CO₂ factor 53.02 kg/MMBtu (text) vs 53.06 (table). (Mariposa FDOC p.35, p.87; La Luz p.35–36, p.42 [permit])
- CO₂ per GJ of input: natural gas 56,100 g vs coal 94,600 g (World Bank 1994 data). Specific CO₂: gas plant about 391 g/kWh vs coal 879 g/kWh. (NETL Gas Turbine Handbook, c.2006, p.37 [gov]; KTH thesis, 2023, p.10 [independent])
- **Efficiency is an emission control.** BC's 20 mtpa LNG case: electric drive from 2 × GE 7FA CC (58.5%, 647.8 MW) vs turbine drivers. Specific NOx: CCGT no SCR 0.167 g/kWh, with SCR 0.028, 7EA 0.281, LM6000PF/PD 0.225. NOx totals: 904 t/y (CCGT no SCR), 151 t/y (SCR), 1,519 (7EA), 1,216 (LM6000). CO₂ 367 / 480 / 597 g/kWh (ratios 1.0 : 1.3 : 1.6). Life-cycle cost $0.042 / $0.048 / $0.054 per kWh; fuel 73–92% of cost. (BC p.46–55 [gov])
- **Methane slip:** spark-ignited recips slip more unburned methane than turbines. GE claims about 42% lower GHG (GWP20) for aeros vs high-speed engines at a 500 MW, 90% capacity-factor site (figure seen only in search summaries); GE's TM2500 page claims recip slip "almost 150 times that of a gas turbine". GWP20 magnifies methane. Wärtsilä reports carbon usage effectiveness of 0.42–0.67 kg CO₂/kWh across all technologies, lowest for medium-speed engines and CCGT. (GE Vernova, ©2026 [vendor-claim]; Wärtsilä study, 2026 [vendor-claim])
- Fuel cells (Bloom SOFC) are chosen mainly to ease air permitting; Oracle Jupiter's redesign was ~37 t/yr NOx (~92% lower). (SemiAnalysis, 10 Sep 2026 [analyst])

## Figures

### Technology summary

| Control | NOx result | Other effects | Date | Source | Label |
|---|---|---|---|---|---|
| None (diffusion) | >70 ppm; >200 ppm without water/steam | — | 2024–2026 | GE whitepaper GEA34108 p.4–5; Wikipedia | [OEM] / [unverified] |
| Water injection, gas | 25 ppm (−60% or more) | +5–6% power; −2–3% efficiency; CO/VOC up | 2000 / 2010 | EPA AP-42 p.6; GE LM6000 session p.9 | [gov] / [OEM-old] |
| Water injection, liquid | 42 ppm | — | 2010 | GE LM6000 session p.9 | [OEM-old] |
| DLE | 9–25 ppm; below 9 hard without SCR | no water; load window ~50–60%+ | 2013–2026 | BC MoE p.18–22; Wikipedia; PI p.12 | [gov] |
| SCR | ~90% cut; to 2–2.5 ppm (CA BACT); <2.5 ppm with DLE | ammonia storage, slip 5–10 ppm, high-temp catalyst on simple cycle | 2010–2022 | Mariposa FDOC p.45; La Luz p.85 | [permit] |
| Oxidation catalyst | — | CO ~85% (La Luz) to >90% (EPA); VOC 50%; formaldehyde 85–90% | 2000 / 2022 | EPA p.7; La Luz p.85 | [gov] / [permit] |

### DLE vs SAC trade-off on one model (LM6000 at 59 °F, Mariposa vendor table)

| Variant | Combustor | MW | Heat rate Btu/kWh | NOx ppm | CO ppm | HC ppm |
|---|---|---|---|---|---|---|
| LM6000PC | water-injected SAC | 49.7 | 8,566 | 25 | 15 | 2.1 |
| LM6000PD | DLE | ~46.9 | ~8,276–8,283 | 25 | 25 | 15 |
| LM6000PF | DLE | ~46.8 | ~8,276–8,283 | 15 | 25 | 15 |

Source: Mariposa FDOC, BAAQMD, 11/2010, p.13 (vendor data) [permit]. Reading: the PC gives more MW and less CO/HC; DLE gives better heat rate (and lower NOx for the PF).

Further tables (all limits, model ratings, AP-42, cost-effectiveness, conversions): [data/emission-limits](../data/emission-limits.md).

## What it means for a deal

1. **Find the combustor first.** SAC + water or DLE, and which DLE generation (LM6000 DLE1 25 ppm vs DLE1.5 15 ppm; SGT-600 older <25 ppm vs current ≤9 ppm). Older and newer DLE on the same model differ a lot. (GE LM6000 session p.137 [OEM-old]; Omterra OGT-600 page, 2026 [OEM])
2. **Check the emissions kit:** SCR and oxidation catalyst present, condition, catalyst age, ammonia system, CEMS, and whether they travel with the unit. The kit is often sold separately. (Course synthesis [course-synthesis])
3. **Ask what the buyer's permit assumes:** ppm NOx and CO, averaging time, starts per day, annual tons, minimum load, liquid-fuel hours, startup lb limits. A buyer planning many starts a day must fit them inside the permit. (H5 §9 teaching point [course-synthesis])
4. **Deal killer:** a water-injected unit with no catalyst offered to a buyer with a 2 ppm permit and no water supply. Know it in five minutes, not five weeks. (Course synthesis [course-synthesis])
5. **Value:** where permits demand low NOx, DLE or a unit with SCR + CO catalyst is worth more; EIA's reference aero plant assumes DLE + SCR + CO catalyst (4 × 54 MW, 211 MW net). A water-injected unit is cheaper to buy but needs demineralised water for life, which counts against it on dry sites. (EIA / Sargent & Lundy, 01/2024 [gov]; course research note H2 §5.4 [course-synthesis])
6. **Low-load duty penalises DLE.** A site that runs mostly at 40% load (island N+1, AI swings) can fall out of the DLE window; SAC + SCR + CatOx may fit better, or batteries keep turbines loaded. (Course synthesis [course-synthesis])
7. **Size the plant to the tonnage line.** Under a synthetic-minor permit, the unit's hours are capped; buyers value units that keep tons low per MWh (low ppm, fast clean starts). (SemiAnalysis, 10 Sep 2026 [analyst])
8. **Data-center permits have demanded SCR and DLE** (2 ppm at Memphis; SCR at Stargate). A unit without SCR/DLE has a smaller market for long-term data-center use. (course research note H5 §13 [course-synthesis])

## Traps and red flags

- "NOx 25 ppm" on a sheet without the basis: uncontrolled or after SCR? gas or liquid? which load? Vendor guarantees apply at 100% MCR only.
- "DLE" without the generation or ppm rating; a DLE unit retuned or with worn premixers can run ~28 ppm NOx and ~22 ppm CO until new premixers are fitted. (GE LM6000 session p.80–84 [OEM-old])
- "SAC can be converted to DLE": not a bolt-on; bulkier combustor, new controls and fuel system, OEM involvement.
- "Emissions kit included" with no catalyst age, no ammonia system, or a CO catalyst only.
- Confusing NOx with N₂O, or assuming "low NOx means low CO".
- Using AP-42 factors (≥80% load) to estimate a cycling plant's annual tons.
- Assuming "permitted" means buildable; Jupiter and Southaven show permits and exemptions get challenged.
- Brochure efficiency claims "because of DLE" (unsupported).
- Treating 5 ppm as a NOx limit: in California 5 ppm is the ammonia-slip limit.

## Questions to ask

1. Combustor type (SAC/water, steam, DLE/DLN/SoLoNOx) and generation? Rated NOx and CO (ppmvd @15% O₂) on gas and on liquid, at which load?
2. Minimum load at which the unit stays in low-emission mode? Any turndown upgrade?
3. SCR and oxidation catalyst included? Catalyst type (standard or high-temperature), install date, last test, remaining life? Ammonia system and tank? CEMS and DAHS included?
4. Current or last permit: NOx, CO, VOC, NH₃ limits, averaging times, startup/shutdown lb limits, hours and starts caps, annual tons? Copy of the last source test and RATA?
5. Water-injection and SPRINT water rates (lb/h) and water quality spec? Demineraliser included?
6. Any DLE operability history: rumble, flameouts, trips, re-tuning, burner cracking, premixer replacement?
7. Buyer: permit ppm, start profile, annual hours, minimum load, liquid-fuel hours allowed, attainment status of the county?

## Conflicts and gaps

- **SCR removal:** 65–90% (EPA, 2000) vs >90% / 90–95% (BC, 2013) vs 80–90% (UKERC, 2016) vs ~90% (La Luz, 2022). Improvement over time plus different baselines; use "about 90%".
- **SCR temperature:** EPA's 850 °F ceiling reflects conventional catalysts; BC's 400–600 °C and La Luz's 800–1,000 °F are high-temperature formulations.
- **Steam injection efficiency:** EPA 2–3% penalty vs BC "no significant reduction". System vs turbine accounting; sources disagree.
- **NOx vs load:** EPA/BC say NOx falls at lower load; PI shows DLE NOx rising below ~60% (pilot enrichment). Both correct for different hardware.
- **DLE minimum load:** PI ~60% (gas) / 65% (liquid) vs vendor 44–49% (RB211/Trent) vs ~50% (Solar) vs ~35% with upgrades (SemiAnalysis). Model-specific; ask for the unit's figure.
- **DLE maturity:** PI (2015, offshore, advocacy) "not yet fully mature" vs BC (2013) "well developed" vs EPA (2000) majority of new turbines are lean premix. Context differs.
- **DLE NOx cut:** "up to 90%" (PI) vs "up to 97%" (WIKI).
- **Water-injection NOx:** 42 ppm (1980s–90s) → 25 ppm present (BC); 25 gas / 42 liquid (GE, MAZ); consistent once fuel and era are noted.
- **NOx mechanisms:** EPA gives three (thermal, prompt, fuel); BC gives two. Use EPA. BC's "inlet air temperature" driver: present flame temperature as the driver.
- **Mariposa footnote** claims DLN; the plant uses water injection. **Pico** text says both "standard combustors" with water injection and "dry low-NOx"; water balance shows NOx water, so water injection.
- **Wikipedia errors:** calls DLE "nitrous oxide filtration technology"; table header "15% NOx" means 15% O₂; "equivalence ratio 1.4–3.0" is the inverse convention; diffusion "15–25 ppm" garbled.
- **EPA 2026 turbine rule:** interpretations conflict; text not read.
- **Gaps:** no formula for 15% O₂ correction beyond the worked example; no quantitative flame-temperature vs NOx curves; post-2015 regulations and H/J-class DLE performance not covered; no data on DLE behaviour under AI-type fast load swings beyond analyst statements; Southaven and Stargate permit limits not found.
- **Formaldehyde threshold, ppm vs ppbv:** one aero O&M report prints a "91-ppm threshold" (p.35) and a "91-ppbv limit" (p.39); ppbv fits the context (tests that cannot resolve "several hundred ppb"), so "ppm" is probably a typo — Combined Cycle Journal No. 81, 2025 [trade-press]. Verify before quoting.

## Sources

- US EPA, AP-42 §3.1 "Stationary Gas Turbines", 04/2000.
- SNC-Lavalin for BC Ministry of Environment, "Regulatory Overview of Natural Gas Fuelled Turbine Emissions", 03/2013 (with vendor tables, Appendix A).
- PI Ltd for Oil & Gas UK, Technical Note ENV002 Rev01, "Offshore Gas Turbines and Dry Low NOx Burners", 02/2015 (advocacy).
- Wikipedia, "Dry low emission", rev. 18 Nov 2026; mazecs.com DLE vs SAC handout, undated.
- UKERC/ETI (J. Davison), "A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas", 09/2016.
- US DOE/NETL, "A Literature Review of Hydrogen and Natural Gas Turbines", DOE/NETL-2022/3812, 12 Aug 2022.
- NETL Gas Turbine Handbook ch.1.1 (Soares), c.2006; KTH MSc thesis (Sudiasa), 10/2023.
- GE Vernova, "Gas to Power" aero fuel-flexibility whitepaper GEA34108, 2024; GE LM6000 Engine Session deck, 2010; GE 2017 Gas Power Systems catalog, 12/2016; GE Vernova Gas Power catalog, 10/2025; GE Vernova "Scaling power for AI", ©2026.
- BAAQMD, Mariposa Energy Project FDOC, 11/2010; Mariposa Energy LLC Response to Comments, CEC 09-AFC-3, 10/2010; CEC Pico Power Project Staff Assessment, 03/2003; Orange Grove Energy petition with SDAPCD PTO, CEC 08-AFC-04C, 08/2021; PNM La Luz Title V renewal application, NMED P-263, 02/2022.
- Omterra OGT-600 page, 2026; Wärtsilä 34SG Balancer leaflet, 04/2022; Wärtsilä "Power solutions for AI" study, 2026.
- US EIA / Sargent & Lundy, Capital Cost and Performance Characteristics (AEO2025), 01/2024.
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026; The Register, 8 May 2025; Greater Memphis Chamber press release, 2 Jul 2025; US EPA press release, 27 Jul 2026.
