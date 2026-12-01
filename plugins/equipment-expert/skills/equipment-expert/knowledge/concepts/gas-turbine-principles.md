---
id: concepts/gas-turbine-principles
title: Gas turbine principles - Brayton cycle, components, shafts, compressors, combustors, blades, diagnostics
type: concept
covers: [Brayton cycle, gas generator, compressor work, starter, start sequence, single shaft, two-spool, free power turbine, gearbox, cold-end drive, hot-end drive, island-grid dynamics, axial compressor, centrifugal compressor, pressure ratio, inlet guide vanes, stall, surge, surge margin, inlet filtration, fouling, erosion, water wash, combustor types, primary air, diffusion flame, lean premix, DLE staging, combustion dynamics, turbine inlet temperature, firing temperature, blade cooling, thermal barrier coating, single crystal, blade metallurgy, steam cooling, hot corrosion, vanadium, exhaust gas temperature, EGT spread, combustion swirl, vibration spectrum, aeroderivative vs heavy-duty, industrial turbines, wear map, history and lineage]
as_of: 2026-11
related: [concepts/plant-basics, concepts/cycles-and-steam-side, concepts/ratings-and-performance, concepts/emissions, concepts/fuels, concepts/maintenance-and-life, concepts/electrical-basics, concepts/frequency-conversion, concepts/technology-selection, cases/engineering-failure-cases, models/ge-lm6000, models/ge-lms100, models/siemens-industrial, data/rules-of-thumb]
---

# Gas turbine principles

## Key facts

- **Three parts, one flow.** Compressor + combustor + turbine on one or more shafts form the **gas generator**. A starter turns the rotor until the turbine can drive the compressor by itself (NETL Gas Turbine Handbook ch.1.1, Soares, c.2006, p.1) [gov].
- **The compressor eats half or more of the turbine's work.** About 50% of total turbine power drives the compressor (NETL Handbook, c.2006, p.35) [gov]; 50-70% (UKERC/ETI GT review, Davison, 09/2016, p.13) [independent]; 303 MW of 635.7 MW gross turbine work, about 48%, in one modelled 450 MW-class plant (Sudiasa, MSc thesis, KTH, 10/2023, p.36) [independent]. Only the remainder reaches the generator.
- **Turbine inlet temperature (TIT) is the ruling parameter.** +55 °C (100 °F) firing temperature gives about +10-13% power and +2-4% efficiency (NETL Handbook, c.2006, p.35) [gov].
- **Pressure ratio separates the families.** Frames 12-24 (E-class about 13, H-class about 23); aeroderivatives up to 42 (UKERC, 09/2016, p.10, p.12) [independent]. LM6000 31.4 (PC SAC) to 35.4 (PF+ DLE Sprint); LMS100 44.6 (GE Vernova catalog GEA35421, 10/2025, p.76-77) [OEM]. Higher pressure ratio is why aeros lead in simple-cycle efficiency.
- **Exhaust temperature is the mirror image.** Aeros about 450 °C vs frames about 630 °C (UKERC, 09/2016, p.10, p.30) [independent]; aeros 414-500 °C, frames 599-680 °C (GE 2017 catalog, 12/2016) [OEM-old]. Hot exhaust feeds better combined cycles; see [cycles-and-steam-side](cycles-and-steam-side.md).
- **Most air does not burn.** About 25% of total air is primary air mixing with fuel, at about 15 parts air to 1 part fuel by weight in the primary zone; the other 75% cools the liner and dilutes the hot gas (NETL Handbook, c.2006, p.23) [gov]. One modelled large plant needs 274 kg/s of stoichiometric air out of 642.95 kg/s (≈643 kg/s) total (KTH thesis, 10/2023, p.33) [independent].
- **Compressor pressure ratio is limited by aerodynamics (stall), not metal strength.** A stage fails aerodynamically before it fails mechanically (engineering reference guide, supplied 11/2026) [general-practice]. Stall can grow into surge: violent flow reversal. Surge events in a unit's history are a red flag.
- **Shaft layout decides frequency and behaviour.** Large frames are single shaft at 3,000 rpm (50 Hz) or 3,600 rpm (60 Hz); 50 Hz models are about 1.4-1.5x the output of their 60 Hz siblings (UKERC, 09/2016, p.10) [independent]. Classic LM6000: LP rotor at 3,600 rpm drives a 60 Hz generator directly. LM6000 PG/PH: LP at 3,930 rpm, gearbox required at either frequency (GE LM6000 Engine Session deck, 2010, p.117, p.148) [OEM-old]. A gearbox costs about 2% of turbine power (NETL Handbook, c.2006, p.4) [gov].
- **Free power turbines** (LM2500, SGT-750, Solar Titan 250) let the gas generator run at its own speed: one core can serve both frequencies, part load is better, but the unit can overspeed ("rush") on load loss (UKERC, 09/2016, p.10; Raddum, MSc thesis, Umeå/Siemens, 2020, p.13, p.16) [independent].
- **Blades survive gas hotter than their metal** through single-crystal alloys, thermal barrier coatings and internal cooling air from the compressor. Each metallurgy step (equiaxed cast, directionally solidified, single crystal) added about 85 °F (30 °C) of capability (engineering reference guide, supplied 11/2026) [general-practice]. Cooling air costs efficiency (NETL Handbook, c.2006, p.28) [gov].
- **Hot section wears fastest.** LM6000 depot data: HPT stage-1 nozzle trailing-edge burning at about 28,000 h; SPRINT water erodes stage-0 LPC blades at about 55,000 h TSN (GE LM6000 Engine Session deck, 2010, p.24-55) [OEM-old].
- **Rotor disks are counted in cycles, and trips count extra.** LM6000 PC HPT stage-2 disk: life 6,200 cycles, trip factor Kt 2.67 (GE GEK 105059 Ch.13, LM6000 PC critical parts life, c.2007, p.4-5) [OEM-old]. Canonical: [models/ge-lm6000](../models/ge-lm6000.md#maintenance-and-life).
- **Exhaust temperature spread is the window into the hot section.** Corrected EGT = T7 / θ (θ = ambient temperature ratio). Combustion swirl rotates a hot or cold streak from one combustor can around the circumference before it reaches the thermocouples (engineering reference guide, supplied 11/2026) [general-practice]. A liner burn-through not caught by spread monitoring destroyed a turbine at 800 h; see [cases/engineering-failure-cases](../cases/engineering-failure-cases.md).
- **Aeros swap engines; frames are opened in place.** Frames have horizontally split casings opened on site; aeros swap the whole engine (UKERC, 09/2016, p.10) [independent]. Siemens says an SGT-A35 gas generator can be exchanged on site within 24 h (Omterra/Siemens Energy SGT-A35 page, ©2026) [OEM].
- **Power-to-weight:** LM6000 about 6 tons for 40 MW vs Frame 9F about 400 tons for about 200 MW (NETL Handbook, c.2006, p.35) [gov]. LM6000 bare marine engine 7,411 kg (16,340 lb), 4.9 m long (GE Aerospace LM6000 marine datasheet, ©2025, p.1) [OEM].
- **Inlet air quality matters.** Each extra inch H2O of inlet pressure drop costs about 0.3% output and adds about 0.1% heat rate (EPRI filter study in COMBINED CYCLE Journal No. 53, 2Q/2017, p.89) [trade-press]. Erosion is permanent; fouling is partly washable.

## How it works

### The open Brayton cycle

Four continuous steps (engineering reference guide, supplied 11/2026; UKERC, 09/2016, p.9) [general-practice]:

1. **Intake.** Ambient air drawn through filters.
2. **Compression.** Rotating airfoils raise pressure, density and temperature (ideally isentropic, states 1-2).
3. **Combustion.** Fuel burns continuously at nearly constant pressure (2-3), raising enthalpy and volume flow.
4. **Expansion.** Hot gas expands through the turbine (3-4), turning heat into shaft power. Heat rejection happens outside the machine in the open atmosphere.

Real machines run an **open** cycle (air in, exhaust out). Closed and semi-closed variants exist. Real compression and expansion raise entropy, and some compressor air bypasses the combustor to cool the turbine: both depart from the ideal (UKERC, 09/2016, p.9) [independent]. A recip engine does the same four processes intermittently in one cylinder (NETL Handbook, c.2006, p.3-4) [gov].

Key equations (Raddum thesis, Umeå/Siemens, 2020, p.17-19) [independent]; γ is the heat-capacity ratio (the thesis wrongly calls it "the pressure ratio of the gas"):

| Quantity | Expression | Meaning |
|---|---|---|
| Ideal efficiency | η = 1 - 1/π^((γ-1)/γ) | depends only on pressure ratio π and gas properties |
| Isentropic relation | T2/T1 = π^((γ-1)/γ) = T3/T4 | |
| Specific work | w/(cp·T1) = t·(1 - 1/π^((γ-1)/γ)) - (π^((γ-1)/γ) - 1), t = T3/T1 | work depends on both temperature ratio and pressure ratio, so each TIT has a work-maximising pressure ratio |
| Turbine power | Pt = ṁ·cp·T0,in·ηt·(1 - π^((1-γ)/γ)) | |
| Compressor power | Pc = ṁ·cp·T0,in/ηc·(π^((γ-1)/γ) - 1) | |
| Cycle efficiency | η = [cp(T3-T4) - cp(T2-T1)] / cp(T3-T2) | |

- Compressor isentropic efficiency falls as pressure ratio rises; turbine isentropic efficiency rises (Raddum, 2020, p.18-19) [independent].
- The ideal formula suggests efficiency always rises with pressure ratio. Real machines have an optimum because of component losses, cooling flows and, in combined cycle, the need for hot exhaust. So the optimum pressure ratio is higher for simple cycle than for combined cycle (UKERC, 09/2016, p.10) [independent].
- The optimum pressure ratio rises with TIT: about 13 for a typical E-class, about 23 for H-class (UKERC, 09/2016, p.12) [independent].
- Specific power (MW per kg/s of air) rises with TIT. The 9HA.02 has 2.35x the mass flow of a 1990s 9E and 1.65x the specific power, giving almost 4x the output (UKERC, 09/2016, p.12) [independent].

### Gas generator, power extraction and why it spins itself

- **Gas generator** = compressor + combustor + HP compressor-turbine. It makes high-energy gas ("gas horsepower", GHP); most of its shaft power drives the compressor (engineering reference guide, supplied 11/2026) [general-practice].
- **Power-extraction turbine** = downstream LP stages on the same spool, or a separate free power turbine. It drives the external load: a generator or a pipeline compressor.
- **Why a starter.** At standstill there is no airflow and no combustion, so the turbine makes no torque while the compressor still needs power. A starter motor spins the shaft to ignition speed; once airflow and combustion are self-sustaining, the starter disengages (engineering reference guide, supplied 11/2026) [general-practice].
- **Power-generation (direct) drive:** GT shaft coupled to the generator directly or through a gearbox. **Mechanical drive:** a free power turbine on its own shaft drives a compressor or pump (NETL Handbook, c.2006, p.4-5) [gov].

### Start sequence

- LM6000 "10 minute fast start" curve (2010): purge -> ignition and ramp to synchronous idle -> warm-up at LP rotor 3,600 rpm -> ramp to full load at about 12 MW/min; the 10 minutes include synchronization and breaker closure (GE LM6000 Engine Session deck, 2010, p.7) [OEM-old].
- Later GE figures: 5-minute start, maximum power in under 10 minutes, ramp 50 MW/min from as low as 25% load while meeting emissions (GE 2017 catalog, 12/2016) [OEM-old]; "can start up in 5 minutes" (GE web, 2026) [OEM]. The 5-minute figure is a hot start to full power.
- **Battery hybrid start (SCE Center, LM6000 + 10 MW / 4.3 MWh Li-ion):** the battery answers instantly; the GT starts once the battery reaches 250 kW, synchronises in about 2 minutes and reaches 49 MW about 3 minutes later; spinning-reserve prices are 50-70 times non-spin prices; the site is allowed only 356 starts a year; over-sensitive battery frequency response counted as unit "starts"; expected to cut LM6000 starts by 50% and run time by 60% (CCJ No. 53, 2Q/2017, p.68-71) [trade-press].
- Generic classes: simple-cycle hot starts 12-30 min for frames, 5-10 min for aeros (UKERC, 09/2016, p.32) [independent]. Start and ramp figures depend on definition (conventional vs fast/peaking; to sync, to minimum emissions-compliant load, or to full load). Detail: [ratings-and-performance](ratings-and-performance.md#starts-ramps-and-minimum-load).

### Shaft layouts

| Layout | How it works | Examples | Frequency consequence |
|---|---|---|---|
| Single shaft, direct | Compressor, turbine and generator on one shaft at synchronous speed | Large frames (3,000 or 3,600 rpm) | Separate 50 Hz and 60 Hz models |
| Single shaft, geared | Turbine runs at its own speed, gearbox to generator | SGT-800 at about 6,600 rpm; small frames 6B.03, 6F.03 | One design serves both frequencies via gearbox |
| Two spools, LP drives load | Concentric LP and HP shafts at different speeds; LP spool drives generator | LM6000 PC/PD: LP at 3,600 rpm direct 60 Hz | Native 60 Hz; 50 Hz needs gearbox |
| Two spools, geared | As above but LP runs off-synchronous | LM6000 PG/PH: LP 3,930 rpm, gearbox at both frequencies | Either frequency via gearbox |
| Free power turbine | Gas generator plus separate power turbine linked only by gas flow | LM2500, SGT-750 (6,100 rpm PT, geared), Solar Titan 250, LMS100 (free PT, dual-rated 50/60 Hz without gearbox) | One core serves both frequencies |

Sources: NETL Handbook c.2006 p.18; UKERC 09/2016 p.10; GE LM6000 Engine Session deck 2010 p.117, p.148; GE LMS100 launch brochure GEA13640 11/2003 p.5-6 [OEM-old]; Siemens GT portfolio catalog 2019 p.64 [OEM-old]; course research note H1 §1.4, §3.1.

- **Cold-end drive** (power taken at the compressor end): driven equipment sits at ambient temperature, so less thermal stress on bearings, seals and couplings and easier access; but the output shaft passes through the inlet, so the inlet duct must be carefully contoured (engineering reference guide, supplied 11/2026) [general-practice].
- **Hot-end drive** (power taken behind the power turbine): clean straight axial inlet and easier silencer placement; but the shaft runs through the hot exhaust casing, so bearings and couplings face radiant and convective heat [general-practice].
- **Dynamic behaviour on an island grid** (Raddum thesis, Umeå/Siemens, 2020) [independent]:
  - A single shaft has more inertia, but when frequency drops its compressor slows, airflow falls, turbine outlet temperature rises and surge margin closes.
  - A twin shaft keeps its gas generator at its design point but can "rush" (overspeed) on load loss.
  - From 10 MW load, the SGT-800 accepted 40 MW steps (more than 0.7 of rated power) at all ambient temperatures with frequency dipping to about 0.95 f0; at -30 °C it took 50 MW with a 0.96 f0 dip. The SGT-750 accepted 20 MW (more than 0.5 of rated) with a 0.91 f0 dip at 30 °C, and 30 MW at -30 °C with a 0.87 f0 dip (p.43-47).
  - Trip of one of two units at 50% load: SGT-750 minimum 0.919 f0 at ISO and 0.85 f0 at 30 °C with about 20 s recovery; SGT-800 about 0.975 f0. With three units: about 0.97 f0 (750) and 0.992 f0 (800) (p.45).
  - Machine data used in the thesis: SGT-750 39.8 MWe, 40.3%, 6,100 rpm, PR 24.3, 115.4 kg/s, 468 °C exhaust; SGT-800 (B5) 57 MWe, 40.1%, 6,600 rpm, PR 21.6, 136.6 kg/s, 565 °C, originally the GTX100 at 45 MW, later versions up to 62 MW (p.10-11). Canonical ratings: [models/siemens-industrial](../models/siemens-industrial.md).
  - Sensitivity κ = Δn/ΔP(pu): 0.19 for SGT-750, 0.052 for SGT-800; the author argues κ is proportional to inertia H (p.44, p.53).
  - Limits reached: SGT-750 hits gas-generator speed limit plus TIT; SGT-800 hits TIT and turbine outlet temperature. Brief over-temperature under 10 s is tolerated (p.47-49, p.56).
  - All limiting controllers feed a minimum-value selector (SGT-750: frequency/load, start, gas-generator speed, temperature, pressure ratio, load-loss detection, flame sustain; SGT-800: T52 (TIT), temperature controller with VGVs, bleed, maximum load) (p.29-31).
- In a literature case, a 400 MW CCGT (H = 8 s) and 2 x 200 MW OCGTs (H = 4 s) took a +200 MW step: frequency dipped to 49.18 vs 49.22 Hz; the CCGT's exhaust-temperature controller then cut its output below the OCGTs' after 6.8 s (Meegahapola case, cited in Raddum, 2020, p.13-14) [independent].
- Fast fuel valves (under 60 ms) prevent overspeed in block off-load events on aeroderivatives (NETL Handbook, c.2006, p.45-47) [gov]. The LMS100 holds power for up to a 5% frequency drop (GE LMS100 launch brochure, 11/2003, p.6) [OEM-old].
- Electrical side (swing equation, droop, isochronous): [electrical-basics](electrical-basics.md); data-center island duty: [data-center-power](data-center-power.md).

### Compressor

- **Axial vs centrifugal.** Axial compressors give less pressure rise per stage but much higher overall pressure ratio and flow, so large GTs use them; centrifugal compressors are rugged and suit small engines (NETL Handbook, c.2006, p.16-20) [gov]. Axial machines use up to 19 stages; centrifugal ones one or two high-speed impellers (engineering reference guide, supplied 11/2026) [general-practice].
- **Stage counts.** LM6000: 5 LP + 14 HP stages (Baker Hughes LM6000PF overview, 2021, p.3) [OEM]. SGT-800: 15 stages. SGT-750: 13 stages (Raddum thesis, 2020, p.10-11) [independent].
- **Stator vane supports.** Beam-supported vanes (inner and outer shroud) for the high-load front stages; cantilever vanes (outer casing only) for lighter rear stages [general-practice].
- **Pressure ratio through the eras:** WWII-era engines about 5:1; standard industrial frames about 12:1; modern dual-spool aeros over 30:1 (engineering reference guide, supplied 11/2026) [general-practice]. Heavy frames historically used regenerators or steam bottoming cycles to match aero simple-cycle efficiency.
- **Airflow control.** Inlet guide vanes (IGVs) and variable stator vanes (VSVs/VGVs) set incidence and airflow. Closing VGVs unloads the affected stage. Bleed valves protect rear stages at low speed (NETL Handbook, c.2006, p.20; Raddum, 2020, p.23, p.31) [gov/independent].
- **Stall physics (velocity triangle).** The air arrives with axial velocity Va (set by volume flow); the blade moves at tangential speed U (set by rpm). Their vector sum is the relative velocity the blade sees; its angle is the angle of attack. At constant rpm, less airflow shrinks Va and raises the angle of attack: first more lift and pressure rise, then boundary-layer separation, which is **stall** (engineering reference guide, supplied 11/2026) [general-practice]. A whole row stalling gives **rotating stall**, then **surge**, where flow reverses (NETL Handbook, c.2006, p.20) [gov].
- **Compressor map.** The operating point must stay right of the surge line. Surge margin SM = π_surge / π_working - 1 (Raddum, 2020, p.19-23) [independent].
- **Turbine swallowing capacity.** A near-choked turbine keeps ṁ·√T/P roughly constant. Extra mass flow (water, steam, diluent) raises turbine inlet pressure and pushes the compressor toward surge (UKERC, 09/2016, p.25, p.42) [independent]. This limits steam injection and hydrogen diluents.
- **Stage work** W = ṁ·U·Ca·(tan β1 - tan β2) (Raddum, 2020, p.23) [independent].

### Inlet filtration, fouling, erosion and washing

| Particle size | Damage | Recovery | Source | Label |
|---|---|---|---|---|
| Below 1 µm | Most compressor fouling | Washing partly (online) or largely (offline) reverses it | CCJ No. 53, 2Q/2017, p.88 | [trade-press] |
| Below 5 µm (fine dust, sea salt, ash) | Sticky deposits; fouling reduces flow capacity and efficiency | Washable | engineering reference guide, 11/2026 | [general-practice] |
| Coastal salt | below 5 µm | | CCJ No. 53, 2Q/2017, p.88 | [trade-press] |
| Above 5 µm | Erosion | Only repair recovers it | CCJ No. 53, 2Q/2017, p.88 | [trade-press] |
| Above 10 µm (sand, silica, grit) | Erosion permanently degrades aerodynamics | Repair | engineering reference guide, 11/2026 | [general-practice] |

- A baseload 7FA swallows 3.5 million lbm/h of air, bringing in more than 1,300 lb/yr of particles under 10 µm (CCJ No. 53, 2Q/2017, p.88) [trade-press].
- EPRI 4-year study of 15 7FAs: a sharp performance gain from F8 to E10 final filters, smaller from E10 to E12. A 10-year lifecycle model (Southeast US, 90% service factor): switching F8 -> E10 removes online washing, halves offline washing and saves about $2 million; E12 units ran more than 12 months without washing (CCJ No. 53, 2Q/2017, p.89-91) [trade-press].
- Filtration is proactive; washing is reactive. Re-check wash schedules after any change in filter efficiency (CCJ No. 53, 2Q/2017, p.90-91) [trade-press].
- Filter media types: moving-curtain media for heavy dust; high-efficiency barrier pads for fine particles; reverse-pulse self-cleaning cartridges for arid, high-dust sites (engineering reference guide names Roll-O-Matic, Amer-Kleen, Duravec, Pulstar) [general-practice].
- Silencers: inlet air velocity limited to about 30 m/s (100 fps) to keep pressure drop low; exhaust velocity capped at about 60 m/s (200 fps) to limit self-noise and fill erosion. Silencer performance is "dynamic insertion loss" (sound power level before minus after, with flow); true DIL cannot be verified in the field without removing panels, so sites compare relative sound pressure levels along the duct (engineering reference guide, 11/2026) [general-practice].
- Water washing restores compressor performance (GE–ENE Peru contract spec MID-TD-0000-5, SEC Exhibit 10.11, 09/2008) [OEM-old].

### Combustor

- **Geometries:** annular (one continuous ring), can (multi-can), can-annular (ring of cans in a common casing), silo (one or two large side-mounted chambers) (NETL Handbook, c.2006, p.21-25) [gov]. Crossfire tubes carry flame can-to-can during ignition (p.24).
- **Air split:** about 25% primary air, about 15:1 air-to-fuel by weight in the primary zone, 75% for cooling and dilution (NETL Handbook, c.2006, p.23) [gov].
- **Diffusion flame (SAC, "single annular combustor").** Burns near equivalence ratio 1, like a candle. Very stable, tolerates a wide heating-value range, but makes more than 200 ppm NOx unless water or steam is injected (GE Vernova aero fuel-flexibility white paper GEA34108, 2024, p.4-5) [OEM].
- **Lean premixed (DLE/DLN).** Fuel and air mix before the flame; the flame is lean and cooler, can reach single-digit NOx with no water, but is prone to flashback and combustion dynamics (GEA34108, 2024, p.5) [OEM]. A DLN combustor uses a pilot diffusion flame at start and low load, then stages in premix fuel (UKERC, 09/2016, p.21) [independent]. Early GE DLN put about 83% of fuel through premix injectors and 17% through a central tube (DOE/NETL H2-NG turbine literature review, 08/2022, p.10) [gov].
- **Example DLE hardware:** LM6000 DLE2: dual-annular, 15 premixers (TAPS), staged inner/outer pilots from ignition to idle, inner main from idle to about 20%, inner and outer mains from about 20% to 100% (GE LM6000 Engine Session deck, 2010, p.139-141) [OEM-old]. Another aero DLE combustor: 75 premix cups in 30 removable modules in three rings, with 20 acoustic baffles (CCJ No. 81, 2025, p.36-37) [trade-press].
- **Combustion dynamics:** pressure oscillations driven by unsteady heat release, growing when heat release and pressure are within 90° of phase (UKERC, 09/2016, p.42) [independent]. Higher pressure ratio and firing temperature roughly double a design "severity" parameter (NGGT Systems Study, GE for DOE/NETL, 12/2001, p.43) [gov]. Rule from operators: "do not map until the problem at hand is understood" (CCJ No. 81, 2025, p.36-37) [trade-press].
- **NOx vs CO trade-off.** At equilibrium a typical F-class flame would hold about 820 ppmv NO at 15% O2; real GT NO is far below equilibrium because residence time is short, while CO sits above equilibrium (about 2 ppmv), so limiting NOx and limiting CO pull the design in opposite directions (UKERC, 09/2016, p.21) [independent]. Thermal NOx rises exponentially with flame temperature (extended Zeldovich mechanism); CO rises as the flame gets cooler and at low load, so DLE turndown is usually CO-limited (UKERC, 09/2016, p.21, p.26) [independent]. Full treatment: [emissions](emissions.md).
- **Water/steam injection costs efficiency:** 0.5-2 points overall; Trent WLE vs DLE 1.0-1.8 points; LM2500/LM6000 1.4-1.9 points; LMS100 0.6 points (UKERC, 09/2016, p.6, p.21) [independent]. GE's LM2500 example: SAC makes about 1.5 MW more, DLE about 1.5 points more efficient (GEA34108, 2024, p.16) [OEM].
- **Dry vs wet output pattern:** in Siemens' industrial RB211 line the non-DLE version gives slightly more output and efficiency at a slightly higher pressure ratio, e.g. SGT-A35 RB 33.1 MW / 38.9% / PR 22.3 (DLE) vs 33.7 MW / 39.1% / PR 22.8 (non-DLE) at 3,429 rpm (engineering reference guide, supplied 11/2026) [unverified]. Full table: [models/siemens-aero](../models/siemens-aero.md).
- **Fuel quality sensitivity:** two gases with the same LHV can have different Wobbe indexes; low Wobbe gives instability, high Wobbe instability and higher NOx; heavier hydrocarbons cause coking; H2S causes clogging and corrosion (CCJ No. 53, 2Q/2017, p.58) [trade-press]. Full treatment: [fuels](fuels.md).
- Comparison table (engineering reference guide, supplied 11/2026) [general-practice]:

| | SAC (diffusion + diluent) | DLE (lean premix) |
|---|---|---|
| Complexity | Low: single-fuel nozzles | High: multi-zone staging, premixers |
| Water | Continuous demineralised water or steam | None; ≤25 ppmvd NOx dry on gas |
| NOx control | Diluent lowers flame temperature | Lean premix lowers peak flame temperature |
| Fuel flexibility | High: distillates, crude, ash-bearing fuels; wide turndown | Clean gas with stable heating value; narrower window |

### Turbine, cooling and blade metallurgy

- **Stages:** nozzle guide vanes (stationary) accelerate the gas; rotating blades extract work. Designs mix impulse and reaction sections (NETL Handbook, c.2006, p.26-28) [gov].
- **Curtis (velocity-compounded) stage:** nozzle drops pressure and accelerates gas to peak velocity; first moving row is pure impulse (velocity falls, static pressure constant); fixed turning blades redirect flow; second moving row extracts remaining kinetic energy. Used to extract much work in a short axial length (engineering reference guide, supplied 11/2026) [general-practice].
- **Why hotter is better:** firing temperature raises the topping cycle's Carnot limit; TIT is limited by hot-section metallurgy (NETL Handbook, c.2006, p.35) [gov]. Raising TIT pays only if the extra cooling air does not cancel the gain. Enablers: higher-temperature alloys, thermal barrier coatings (TBCs), better cooling, ceramic matrix composites (UKERC, 09/2016, p.11) [independent].
- **Class letters** F, G, H (later J) denote firing-temperature classes (NETL Handbook, c.2006, p.12) [gov].
- **MHI TIT and efficiency history** (NETL Handbook table, c.2004 data, p.41) [gov]: M501DA 1,250 °C 34.9% SC / 51.4% CC; M501F 1,350 °C 35.3% / 52.8%; F3 1,400 °C 37.0% / 57.1%; G 1,500 °C (steam-cooled combustor) 38.7% / 58.0%; G1 39.1% / 58.4%; H (steam-cooled turbine and combustor) 60.0% CC. M701D (1984, TIT 1,100 °C) had CC efficiency below 50%; J-class at 1,600 °C exceeds 61% CC (UKERC, 09/2016, p.11-12) [independent].
- **Blade metallurgy eras** (engineering reference guide, supplied 11/2026) [general-practice]:

| Era | Technology | Gain |
|---|---|---|
| ~1950s | Wrought nickel superalloy | baseline: limited creep resistance |
| ~1960s | Investment-cast equiaxed grains | +85 °F (30 °C) |
| ~1970s | Directionally solidified (grain boundaries along span) | +85 °F |
| ~1980s on | Single crystal (no grain boundaries) | +85 °F |
| Later | Removing C and B, adding Re and Ru | incipient melting point +120 °F (50 °C) |

- Real example: LM6000 PG/PH HPT airfoils are N5 single crystal with TBC and diffuser cooling holes (GE LM6000 Engine Session deck, 2010, p.121) [OEM-old].
- History anchor: Hastelloy (1929) allowed uncooled blades above 1,800 °F (NETL Handbook, c.2006, p.14) [gov].
- **Steam cooling (MHI G and H class):** steam from the bottoming cycle circulates through combustor liners (G and H) and, in H class, stage-1 and stage-2 blades, vanes and blade rings; no cooling air enters the gas path, so no mixing losses, and less thermal fatigue in cyclic part-load operation (engineering reference guide, supplied 11/2026) [general-practice]. About 5 MPa, up to about 600 °C; interlocks watch steam temperature, steam-to-shell pressure difference (leak detection) and liner ΔP; Ilijan (Philippines) tested at 57.8% and 1,285.7 MW net (NETL Handbook, c.2006, p.42-44) [gov]. MHI's later 701JAC and GE's 9HA went back to air cooling for operating flexibility (less GT-steam coupling); the first GE H at Baglan Bay (2002) was steam-cooled (UKERC, 09/2016, p.12-13) [independent].
- **Hot corrosion from ash-bearing fuels.** Vanadium, sodium and potassium in heavy distillate, crude or residual oil form low-melting salts. V2O5 melts near 675 °C (1,247 °F), sticks to hot-gas-path parts, dissolves protective oxide scale and causes liquid-phase hot corrosion. Treatment: (1) water washing in centrifuges removes water-soluble Na and K to sub-ppm; (2) blending with light distillate lowers viscosity; (3) magnesium additives form magnesium vanadate 3MgO·V2O5, melting about 1,190 °C, which passes as solid ash (engineering reference guide, supplied 11/2026) [general-practice].
- Residual/crude firing in practice: TIT held below 900 °C and blades washed every 100-120 h (NETL Handbook, c.2006, p.35, p.64) [gov]. Shunde (China) held TIT at 990 °C because the Mg additive limit is 1,105 °C; MgO hardens and V2O5 corrodes at 1,120 °C; water injection at 1.3x fuel flow added 9-10 MW (NETL Handbook, p.40) [gov]. Ash deposits can derate a unit by up to 15% (p.64). Aeroderivatives cannot take vanadium-bearing fuel: spec limit under 0.2 ppm V and under 0.2 ppm alkali (GEA34108, 2024, p.10) [OEM]. LM6000 fuel spec limits total Na+K from all sources to 0.2 ppm fuel-equivalent (GE–ENE Peru contract MID-TD-0000-1, 09/2008) [OEM-old].

### Exhaust and diagnostics

- **EGT measurement:** a ring of thermocouples at the turbine exit plane (T7). Normalise by ambient: corrected EGT = T7 / θ (engineering reference guide, supplied 11/2026) [general-practice].
- **Combustion swirl:** gas follows a helical path through the nozzles, so a hot or cold streak from one can arrives rotated around the circumference. A combustor problem shows as a rotated signature; continuous pattern-distortion monitoring can detect a nozzle blockage or liner burn-through early and trip the unit before cyclic fatigue breaks a blade [general-practice].
- **Spread monitoring in practice:** after LM2500 power-turbine blade distress from uncompensated combustion at startup, GE added software that monitors each T48 probe and the spread during sub-idle and shuts down if limits are exceeded (Product Bulletin IND-328; CCJ No. 81, 2025, p.26) [trade-press].
- **Vibration spectrum** (accelerometers on bearing housings; peaks as multiples of running speed X) (engineering reference guide, supplied 11/2026) [general-practice]:

| Peak | Likely cause |
|---|---|
| ~0.42X | Oil whirl (instability in fluid-film bearings) |
| ~0.5X | Baseplate weakness or structural resonance (vertical plane) |
| 1X | Rotor imbalance |
| 2X | Misalignment (mainly axial) or looseness (mainly radial) |
| rpm x number of gear teeth | Gear mesh: tooth wear, misalignment, pitch errors |

- Severity: velocity (in/s) = mils x π x rpm / 60,000. Example: 0.5 mil at 1,800 rpm gives about 0.047 in/s. The guide's example scale calls below 0.02 in/s smooth and above 0.11 in/s rough/alarm; always use the OEM's and standard's limits [general-practice].
- **Oil and temperature tell-tales:** oil-debris monitoring (MetalSCAN) "will not avoid bearing damage, but will avoid secondary damage"; an AGB drain temperature jump from about 200 °F to 300 °F that then stabilised was read as a step change in cooling (cracked air ejector or failed No. 3 air seal), not a seizing bearing (CCJ No. 81, 2025, p.58-59) [trade-press]. Canonical for condition monitoring: [condition-and-storage](condition-and-storage.md).

### Aeroderivative, industrial and heavy-duty

- **Aeroderivative:** jet-engine core (CF6-80C2 -> LM6000; RB211 -> SGT-A35) plus power extraction; light, modular, multiple spools, low thermal mass; anti-friction rolling-element bearings; maintained by swapping the engine or a module (UKERC, 09/2016, p.10; NETL Handbook, c.2006, p.12; engineering reference guide, 11/2026) [independent/gov/general-practice].
- **Heavy-duty frame:** purpose-built stationary machine; horizontally split casings; hydrodynamic fluid-film journal and thrust bearings; inspected and overhauled in place.
- **Industrial (middle group):** SGT-800, SGT-750, Solar Titans, 6B/6F: features of both (Siemens GT portfolio, 2019, p.51; Green Gas Turbines, 12/2025) [OEM-old/trade-press].
- **Hybrid idea (2001):** keep the removable aero core, swappable in under a week, with a rugged heavy-duty LP compressor (NGGT Systems Study, 12/2001, p.28) [gov]. The LMS100 is this concept: LPC from the MS6001FA, CF6 supercore (GE LMS100 launch brochure, 11/2003) [OEM-old].
- Performance comparison (engineering reference guide, supplied 11/2026) [general-practice; compare dated figures in [technology-selection](technology-selection.md)]:

| | Aeroderivative | Heavy-duty frame |
|---|---|---|
| Simple-cycle efficiency | 34-42% | 30-38% |
| Combined-cycle efficiency | 50-53% | 55-58% |
| Unit output | 20-130 MW | 40 to over 500 MW |
| Start to full load | under 10 min | 30 min to over 1 h |
| Ramp | up to 30 MW/min | slower, optimised for baseload |
| Fuel | clean gas, tight fuel-pressure control | broad: high-H2 gas, crude, residual oil |
| Maintenance | modular core swap; shop overhaul | on-site inspection and overhaul |
| Lead time (guide's 2026 projection) | 12-24 months | 4-6 years at major OEMs |
| Best fit | peaking, grid balancing, offshore, data centers, mobile emergency | utility baseload, industrial CHP, large CC blocks |

- **Outage durations** (engineering reference guide, supplied 11/2026) [general-practice]: aero combustor and nozzle inspection about 4.5 h (9 man-h); modular combustor swap 4-30 h (8-75 man-h); complete core exchange 18-30 h (up to 75 man-h); frame hot-gas-path inspection about 80 h (480 man-h). New frame blading often needs on-site rotor balancing; if field balancing fails, the rotor goes to a shop. Canonical: [maintenance-and-life](maintenance-and-life.md).

### What wears out, and why it drives value

| Part | Mechanism | Example figure | Source | Label |
|---|---|---|---|---|
| Combustor liners, first turbine nozzles and blades | Oxidation, coating loss, cracking (hottest gas) | LM6000 HPT S1 nozzle trailing-edge burning about 28,000 h; serviceability limit expanded to 1.2 in² missing material per vane | GE LM6000 Engine Session deck, 2010, p.24-55, p.103-106 | [OEM-old] |
| Front compressor blades | Erosion and fouling from intake air and water | SPRINT erodes stage-0 LPC blades about 55,000 h TSN | same, p.25 | [OEM-old] |
| VIGV bushings | Wear | about 31,000 h | same | [OEM-old] |
| Oil seals (#1, #3 Teflon) | Delamination | 5,000-15,000 h | same | [OEM-old] |
| LPT stage-5 blades | Shank separation from tip-shroud wear and flutter | about 40,000 h | same, p.111 | [OEM-old] |
| DLE premixers | Wear raising NOx/CO after overhaul | new premixers: NOx about 28 -> 15 ppm, CO about 22 -> under 5 ppm; wear limit tightened 0.008 -> 0.004 in | same, p.80-84 | [OEM-old] |
| Rotor disks and shafts | Low-cycle fatigue per start; trips cost more | HPT S2 disk 6,200 cycles, Kt 2.67 | GE GEK 105059, c.2007, p.4-5 | [OEM-old] |
| Bearings, seals | Wear, contamination, transport shock | LM6000 No. 4B bearing damaged in road transport without air-ride | CCJ No. 53, 2Q/2017, p.78 | [trade-press] |

- Cycling in general cracks and spalls combustor TBCs, cracks HPT stage 1-2 shrouds, erodes blade tips and trailing edges, and wears variable geometry and auxiliary skids sooner (Allied Power, CCJ No. 81, 2025, p.64) [trade-press]. "If it's smoking, it's rubbing": black carbon around a VSV lever arm signals wear; a badly secured VSV causes a stall (same, p.64-65).
- Inspection is scheduled around this wear. Heavy-duty life is counted in factored hours and starts or equivalent base hours, e.g. Siemens HL 33,000 EBH / 1,250 equivalent starts (Siemens GT portfolio, 2019, p.11) [OEM-old]. LM6000 borescope every 4,000 h, 450 cycles or annually (GE LM6000 Engine Session deck, 2010, p.57) [OEM-old]; hot gas path 25,000 h, major 50,000 h (Baker Hughes LM6000PF overview, 2021) [OEM]. Frames use combustion, hot-gas-path and major inspections in factored hours and starts. Canonical: [maintenance-and-life](maintenance-and-life.md), [data/maintenance-intervals](../data/maintenance-intervals.md).

### History and lineage

- Holzwarth built units 1908-1933; first industrial GT ran in 1933 at Hamborn steelworks; BBC's Neuchâtel unit (1939, 4 MW) was the first utility GT, with a 23-stage axial compressor, a single can and a 7-stage turbine (NETL Handbook, c.2006, p.13-15) [gov]. Von Ohain's He 178 flew 27 Aug 1939; Whittle patented in 1930, ran his engine in 1937 and flew in 1941 (p.14-15).
- GE milestones: 1949 first GE GT, a 3.5 MW Frame 3 at 17%; 1970 MS7000 Frame 7 at 47.2 MW; 1990 first F-class 147 MW 7F; 2003 first H-class 50 Hz 480 MW 9H at Baglan Bay; 2014 air-cooled 9HA and 7HA launched; 2016 62.22% record; 2023 HA fleet 2M hours (GE Vernova catalog, 10/2025, p.12; year pairing reconstructed from layout, probable) [OEM].
- **Names change with mergers:** ABB GT10 -> Alstom GT10 -> Siemens SGT-600 (NETL Handbook, c.2006, p.8, p.34) [gov]; Alstom power went to GE and the GT26 to Ansaldo; Rolls-Royce aero power went to Siemens; Pratt & Whitney's to MHI as PW Power Systems (UKERC, 09/2016, p.27) [independent]; GE's gas business is now GE Vernova; Siemens Energy's SGT-A35 is now Omterra OGT-A35 (Omterra page, ©2026) [OEM]. Check lineage before comparing data.
- Simple-cycle state of the art in 2016 was up to 42%, e.g. 9HA.02 42.7% and LMS100PB+ 43.9% (UKERC, 09/2016, p.6, p.60-61) [independent]; by 10/2025 GE listed the 9HA.02 at 44.0% net (GE Vernova catalog, p.75) [OEM].
- Market history: the 2001 "gas turbine bubble" saw 490 GW announced and about 150 GW built or under construction; gas below about $4.50/MMBtu made coal unattractive; customers ranked capital cost and fuel efficiency first and treated RAM as an "entitlement" (NGGT Systems Study, 12/2001, p.22, p.45) [gov]. Current market: [market-2024-2026](market-2024-2026.md).
- Size range: microturbines from about 50 kW (NETL Handbook, c.2006, p.11) to the GE 9HA.02 at 519 MW simple cycle in 2016 (UKERC, 09/2016, p.61) and 571 MW in 2025 (GE Vernova catalog, 10/2025) [OEM]. Microturbine example: PowerWorks 250, single-shaft 250 kW at 45,000 rpm, 4:1 pressure ratio, single-stage radial inflow turbine, derived from Ingersoll-Rand KG-2, used for landfill gas to power and heat (engineering reference guide, 11/2026) [unverified].

## Figures

### Core thermodynamic and design figures

| Quantity | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Compressor share of turbine work | ~50% | generic | c.2006 | NETL Handbook ch.1.1, p.35 | [gov] |
| Compressor share of turbine work | 50-70% | generic | 09/2016 | UKERC/ETI GT review, p.13 | [independent] |
| Compressor share, modelled plant | 303 / 635.7 MW ≈ 48% | 450 MW-class CC model | 10/2023 | KTH thesis (Sudiasa), p.36 | [independent] |
| Firing temperature effect | +55 °C (100 °F) -> +10-13% power, +2-4% efficiency | rule of thumb | c.2006 | NETL Handbook, p.35 | [gov] |
| Optimum pressure ratio | E-class ~13; H-class ~23 | generic | 09/2016 | UKERC, p.12 | [independent] |
| Pressure ratio by family | frames 12-24; aeros up to 42 | generic | 09/2016 | UKERC, p.10 | [independent] |
| Pressure ratio by family (alt.) | industrial ~16:1; aeros ~30:1 | generic | c.2006 | NETL Handbook, p.35 | [gov] |
| Pressure ratio eras | WWII ~5:1; industrial frame ~12:1; modern aero >30:1 | generic | 11/2026 | engineering reference guide | [general-practice] |
| GE catalog PR (examples) | 9HA.02 23.8; 7HA.03 23.7; 7F.05 18.8; 9E.03 13.1; 6B.03 12.8 | ISO | 10/2025 | GE Vernova catalog, p.75 | [OEM] |
| Aero PR (examples) | LM6000 PC SAC 31.4; PF+ DLE Sprint 35.4; TM2500 SAC 26.4/26.5; LMS100 PA+ 44.6 | ISO | 10/2025 | GE Vernova catalog, p.76-77 | [OEM] |
| Aero vs frame exhaust | ~450 °C vs ~630 °C | generic | 09/2016 | UKERC, p.10, p.30 | [independent] |
| Aero vs frame exhaust | aeros 414-500 °C (LMS100 422/414; LM6000 440-500); frames 599-680 °C | catalog | 12/2016 | GE 2017 catalog appendix | [OEM-old] |
| Exhaust by class | H 626-658 °C at PR ~22-24; E/B 547-588 °C at PR ~13; aeros 414-552 °C at PR 25-45 | ISO | 10/2025 | GE Vernova catalog tables (course synthesis) | [OEM] |
| Primary air | ~25% of total; ~15:1 air/fuel by weight in primary zone | generic | c.2006 | NETL Handbook, p.23 | [gov] |
| Stoichiometric vs total air | 274 / 642.95 kg/s; balance air 352 kg/s | modelled plant | 10/2023 | KTH thesis, p.33 | [independent] |
| Gearbox loss | ~2% of turbine power | generic | c.2006 | NETL Handbook, p.4 | [gov] |
| 50 Hz vs 60 Hz frame size | 50 Hz ~1.4-1.5x the 60 Hz sibling | generic | 09/2016 | UKERC, p.10 | [independent] |
| Specific power growth | 9HA.02 vs 1990s 9E: 2.35x flow, 1.65x specific power, ~4x output | | 09/2016 | UKERC, p.12 | [independent] |
| Size range | ~50 kW microturbine to 9HA.02 519 MW SC | | c.2006 / 09/2016 | NETL Handbook p.11; UKERC p.61 | [gov]/[independent] |

### Shaft speeds (examples)

| Machine | Speed | Drive | Date | Source | Label |
|---|---|---|---|---|---|
| Large frames | 3,000 rpm (50 Hz) / 3,600 rpm (60 Hz) | direct, single shaft | 09/2016 | UKERC, p.10 | [independent] |
| LM6000 PC/PD | LP 3,600 rpm | direct 60 Hz | ©2025 | GE Aerospace LM6000 datasheet, p.1 | [OEM] |
| LM6000 PG/PH (and PF+ per Baker Hughes) | LP 3,930 rpm | gearbox at both Hz | 2010; 2025 | GE LM6000 Engine Session deck p.117, p.148; Baker Hughes LM6000PF+ overview p.5 | [OEM-old]/[OEM] |
| LM6000 PG marine | 3,850 rpm | mechanical drive | ©2025 | GE Aerospace LM6000 datasheet | [OEM] |
| SGT-800 | ~6,600 rpm (6,608 in brochure) | gearbox | 2017; 2020 | Siemens SGT-800 brochure 2017; Raddum thesis p.10 | [OEM-old]/[independent] |
| SGT-750 | 6,100 rpm power turbine | gearbox | 2020 | Raddum thesis, p.10-11 | [independent] |
| Solar gensets | 1,500 rpm (50 Hz) / 1,800 rpm (60 Hz) generator via epicyclic gearbox | geared | pre-2015 | Solar Titan 130 sheet via course research note H1 §1 | [OEM-old] |
| PowerWorks 250 microturbine | 45,000 rpm | single shaft | 11/2026 | engineering reference guide | [unverified] |

### Hot corrosion and fuel-treatment temperatures

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| V2O5 melting | ~675 °C (1,247 °F) | 11/2026 | engineering reference guide | [general-practice] |
| 3MgO·V2O5 melting | ~1,190 °C | 11/2026 | engineering reference guide | [general-practice] |
| TIT limit on residual/crude | below 900 °C; blade wash every 100-120 h | c.2006 | NETL Handbook, p.35, p.64 | [gov] |
| Shunde case | TIT 990 °C; Mg additive limit 1,105 °C; MgO hardens and V2O5 corrodes at 1,120 °C; water injection 1.3x fuel flow adds 9-10 MW | c.2006 | NETL Handbook, p.40 | [gov] |
| Ash deposit derate | up to 15% | c.2006 | NETL Handbook, p.64 | [gov] |
| Aero liquid-fuel limits | V < 0.2 ppm; alkali < 0.2 ppm | 2024 | GE Vernova GEA34108, p.10 | [OEM] |
| Residual-oil savings (history) | $22M/yr at 0.5 capacity factor (1995 dollars), Shunde-type plants | c.2006 | NETL Handbook, p.40-41 | [gov] |

### Inlet and silencer figures

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| Inlet pressure drop penalty | ~0.3% output and ~0.1% heat rate per extra inch H2O (use average of initial and final filter ΔP) | 2Q/2017 | CCJ No. 53, p.89 | [trade-press] |
| 7FA air intake | 3.5 million lbm/h; >1,300 lb/yr particles <10 µm | 2Q/2017 | CCJ No. 53, p.88 | [trade-press] |
| Filter upgrade value | F8 -> E10 saves ~$2 million over 10 years (90% service factor, SE US) | 2Q/2017 | CCJ No. 53, p.90-91 | [trade-press] |
| Silencer velocities | inlet ≤30 m/s (100 fps); exhaust ≤60 m/s (200 fps) | 11/2026 | engineering reference guide | [general-practice] |
| Peru LM6000 contract losses | inlet loss < 5 inH2O; exhaust loss < 6 inH2O | 09/2008 | GE–ENE Peru contract, SEC Exhibit 10.11, Att. 6 | [OEM-old] |

## What it means for a deal

- **Know the layout before quoting a buyer.** Single shaft, two spools or free power turbine, and whether there is a gearbox, decide which frequency a unit serves and whether a 50/60 Hz change is a gearbox job or impossible. A 60 Hz LM6000 PC with its 3,600 rpm direct drive is a different conversation from a geared PG. See [frequency-conversion](frequency-conversion.md).
- **Find the hot section.** Ask for hours and cycles since the last hot-section inspection and every trip. That is where wear and cost concentrate.
- **Aeros are maintained by swapping engines.** A missing, leased-out or partial-life engine changes the deal completely. Engine and package carry separate serial numbers.
- **Frames are repaired in place.** Value depends on factored hours and starts to the next combustion, hot-gas-path or major inspection.
- **Combustor type sets permits, water needs and fuel tolerance.** SAC needs demineralised water and gives more MW; DLE needs clean, stable gas and gives better heat rate and lower NOx without water. See [emissions](emissions.md), [fuels](fuels.md).
- **Island duty favours certain layouts.** Large single-shaft units carry more inertia but can hit temperature limits on frequency dips; twin-shaft units hold their gas generator steady but risk overspeed on load rejection. Ask for load-step test data for data-center island duty.
- **Inlet filtration and wash history are cheap evidence** of how the compressor was treated. A dirty or eroded compressor costs output permanently.

## Traps and red flags

- "LM6000" without the variant letter: PC, PD, PF, PF+, PG and PH differ in shaft speed, gearbox, combustor and output.
- Surge or stall events, VSV/IGV problems, or compressor blade damage in the history (see [cases/engineering-failure-cases](../cases/engineering-failure-cases.md)).
- No exhaust-temperature spread data, or spread alarms disabled.
- Residual or crude oil firing history on a frame without fuel-treatment records (hot corrosion).
- Seller quotes aero "lead time 12-24 months" from generic material; current market lead times are canonical in [data/lead-times](../data/lead-times.md).
- Engine shipped without air-ride transport or without transport/storage records (bearing damage while not running).
- Mixed-vintage hardware on a disk or blade row with unknown cycle counts.

## Questions to ask

1. What is the exact model and variant, shaft layout, output shaft speed, and is there a gearbox?
2. Hours and cycles (starts) since new and since the last hot-section inspection; number of trips from load.
3. Life-limited parts list with part and serial numbers and accumulated cycles.
4. Combustor type (SAC with water/steam, DLE) and current NOx/CO performance; date of last premixer or fuel-nozzle replacement.
5. Any stall, surge, overspeed or over-temperature events? Exhaust-temperature spread trends?
6. Inlet filter class, filter change and compressor wash records.
7. Vibration trend data with spectra; any oil-debris alarms?
8. Fuel burned over life (gas, distillate, residual/crude) and fuel-treatment records.
9. Transport and storage history of the engine (air-ride trailer, preservation).

## Conflicts and gaps

- **Compressor work share:** "about 50%" (NETL Handbook, c.2006) vs "50-70%" (UKERC, 2016) vs ~48% modelled (KTH, 2023). Compatible; quote as "half or more".
- **Pressure ratio by class:** NETL Handbook says industrial GTs ~16:1 and aeros ~30:1 but lists GT24/GT26 at 32:1; UKERC gives frames 12-24 and GT26 at 35. Use UKERC's ranges and treat reheat machines as the exception.
- **Particle sizes:** CCJ (2017, EPRI study) says particles above 5 µm erode and below 1 µm cause most fouling; the reference guide says below 5 µm fouls and above 10 µm erodes. Overlapping bands; both say fine particles foul (washable) and coarse particles erode (permanent). Prefer the dated EPRI/CCJ figures.
- **Frame 9F efficiency:** the NETL Handbook calls the Frame 9F "only about 34 percent efficient" (c.2006, p.35); UKERC lists 9F.03-9F.06 at 37.8-41.1% (2016, p.61). The handbook figure reflects an early-1990s 9F or is low. The 9F "400 tons for 200 MW" figure is also from that older handbook.
- **NETL Handbook errors:** "Flame temperatures in excess of 3600 °F (roughly 200 degrees C)" is wrong (3,600 °F is about 1,980 °C). Its claim that low NOx means lower CO is wrong at low load (UKERC p.21).
- **Aero vs frame lead times:** the reference guide's "2026 projection" (aero 12-24 months, frames 4-6 years) is a generic textbook figure; market data live in [data/lead-times](../data/lead-times.md) and take precedence.
- **Aero vs frame performance table** (reference guide) is undated textbook material and not fact-checked; current OEM figures (e.g., LMS100 43.9%, 9HA.02 44.0% SC net, 10/2025) exceed its 42%/38% ceilings.
- **Variant ratings drift across sources:** LM6000 efficiency 40% (NETL Handbook, c.2006), 41.2% (NGGT, 2001), 40.1-42% by variant (UKERC, 2016); SGT-750/SGT-800 38.15 MW/40.2% and 53 MW/39% (UKERC, 2016) vs 39.8 MW/40.3% and 57 MW/40.1% (Raddum, 2020). These are variant differences and product uprates, not errors; always name variant and date. Canonical: model files.
- **Start time definitions** differ (LM6000 10 min in 2010 vs 5 min from 2017); see [ratings-and-performance](ratings-and-performance.md).
- **Gap:** no input gives a numerical compressor surge-margin value for a named machine, or OEM EGT spread alarm limits.

## Sources

- NETL/DOE Gas Turbine Handbook ch.1.1 (C. Soares), c.2006.
- GE Power Systems for DOE/NETL, Next Generation Gas Turbine (NGGT) Systems Study, 12/2001.
- UKERC/ETI, J. Davison, A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas, 09/2016.
- DOE/NETL, A Literature Review of Hydrogen and Natural Gas Turbines, DOE/NETL-2022/3812, 08/2022.
- GE Vernova, Gas to Power: Fuel Flexibility of Aeroderivative Gas Turbines, GEA34108, 2024.
- I. W. Sudiasa, MSc thesis, KTH, TRITA-ITM-EX 2023:577, 10/2023.
- A. Raddum, MSc thesis, Umeå University / Siemens Industrial Turbomachinery, 2020.
- GE, LM6000 Engine Session customer deck, 2010; GE GEK 105059 Ch.13 LM6000 PC critical parts life, c.2007.
- GE, LMS100 launch brochure GEA13640, 11/2003.
- GE Power, 2017 Offerings catalog GEA32624, 12/2016; GE Vernova Gas Power catalog GEA35421, 10/2025.
- GE Aerospace, LM6000 marine gas turbine datasheet, ©2025.
- Baker Hughes, LM6000PF overview, 2021; LM6000PF+ overview, 2025.
- Siemens, Gas turbine portfolio catalog, 2019; Siemens SGT-800 brochure, 2017; Omterra (Siemens Energy) OGT-A35 page, ©2026.
- GE–Empresa Eléctrica Nueva Esperanza contract, SEC Exhibit 10.11, 09/2008.
- COMBINED CYCLE Journal No. 53 (2Q/2017) and No. 81 (2025).
- Green Gas Turbines, Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison, 12/2025 (updated 08/2026).
- Engineering reference guide on GT thermodynamic cycles and AC power generation (educational, supplied 11/2026; not fact-checked).
