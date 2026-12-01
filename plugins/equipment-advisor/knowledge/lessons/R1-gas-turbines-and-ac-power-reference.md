---
id: R1
title: "Gas turbines and AC power (reference course)"
video_duration: "32:40"
type: reference-course
---

# R1: Gas Turbines and AC Power (Reference Course)

_A 32-minute engineering companion to the trader's course: thermodynamic cycles, compressors, combustion, blades, exhaust diagnostics, aero vs frame, generators, auxiliaries and reliability._

> **Provenance.** Built from an educational guide on gas turbine thermodynamic cycles and AC power generation that the course author supplied (November 2026). Unlike lessons A1–E2, its figures were not part of the course fact-check log: treat them as textbook or general-practice figures, and prefer the trader lessons, core files and research notes when they give a dated, sourced figure for the same thing.

## Course overview

_Gas Turbine Thermodynamic Cycles and AC Power Generation: a visual course, from fuel and air to grid-quality electricity_

Welcome. This course explains how a modern gas turbine power plant turns the chemical energy in fuel into grid-quality electricity. It runs in short chapters, so feel free to pause, rewind and take notes as we go.

### The route through this course

We'll start with the big picture: how the plant is organized, and the cycle at the heart of every gas turbine.

Then we'll go inside the engine: compressors, combustion, turbine blades, and how engineers read the exhaust.

Next we'll compare engine classes, from microturbines to the largest frame machines.

Finally, we'll follow the power into the generator, look at the plant's auxiliary systems, and learn the diagnostics that keep it all running.

**On screen:**
- Plant & cycle: Ch 1–3: architecture, the Brayton cycle, shaft layouts
- Inside the engine: Ch 4–8: compressors, combustion, blades, exhaust diagnostics, enhancements
- Engine classes: Ch 9: microturbines, aeroderivatives, heavy-duty frames
- Power & upkeep: Ch 10–12: generators, auxiliaries, diagnostics and reliability

## Chapter 1: Plant Architecture and Combined Cycles

_Four subsystems, and why topping and bottoming cycles work together_

Chapter one. Before looking at any single component, let's see how a whole power plant is organized.

### Four subsystems

A modern thermal power plant has one job: turn the chemical energy in fuel into electricity the grid can use. To analyze it, engineers split the plant into four subsystems.

The topping cycle is the gas turbine itself: the compressor, the combustor, the fuel skids, the inlet filters and the exhaust ducting. It runs an open Brayton cycle at high temperature, and produces the primary shaft power.

The bottoming cycle recovers heat from the gas turbine exhaust. A heat recovery steam generator, or HRSG, makes high-pressure steam that drives a steam turbine. Its condenser, cooling towers and feed pumps reject the remaining low-grade heat.

Electrical conversion turns shaft rotation into high-voltage alternating current, through the synchronous generator, excitation system, transformers, switchgear and protection relays.

And the controls tie everything together: automation platforms, protective interlocks, load tuning, real-time analytics and digital twins.

**On screen:**
- Topping cycle: gas turbine: compressor, combustor, fuel skids, inlet filters, exhaust ducting. Open Brayton cycle · primary shaft power
- Bottoming cycle: HRSG, multi-stage steam turbine, condenser, cooling towers, feed pumps. Recovers exhaust heat · rejects low-grade heat
- Electrical conversion: synchronous generator, excitation, transformers, switchgear, protection relays. Shaft rotation → high-voltage AC
- Controls: automation platform · sequencing · protective interlocks · load tuning · analytics · digital twins
- Flows: hot exhaust (topping → bottoming); shaft power from both turbines

### Why split topping and bottoming cycles?

Why split the plant this way? Because a simple-cycle gas turbine throws away very valuable heat. Its exhaust leaves the turbine at more than 500 °C, about 930 °F.

In exergy terms, that hot stream is high-grade energy. It can still do a lot of useful work. Feeding it into a multi-pressure HRSG lets the bottoming cycle extract work that would otherwise go up the stack.

The split also lets each cycle be optimized on its own: the topping cycle for the highest firing temperature, which raises its Carnot limit, and the bottoming cycle for recovering what is left at lower temperature.

This thermodynamic cascade is how a combined-cycle plant built around the GE 9HA gas turbine reached 62.22% thermal efficiency, a world record when it was set.

**On screen:**
- Temperature cascade: firing temperature → exhaust > 500 °C (930 °F) → stack and condenser
- Topping cycle: gas turbine (Brayton). Optimized for the highest firing temperature, which raises its Carnot limit.
- Bottoming cycle: HRSG and steam turbine. Recovers the exhaust's remaining exergy at lower temperature.
- Exhaust at 500 °C+ is still high-grade energy that can do useful work. A simple cycle throws it away.
- 62.22% combined-cycle efficiency, GE 9HA plant (world record when it was set)

## Chapter 2: How a Gas Turbine Works

_The open Brayton cycle, the gas generator, and why a starter is needed_

Chapter two. Now let's follow the working fluid through the gas turbine, the topping cycle.

### The open Brayton cycle

The gas turbine runs on the open Brayton cycle, a continuous four-stage process.

One: intake. Ambient air is drawn through high-efficiency filters that remove particles before the compressor inlet.

Two: compression. Rotating airfoils do work on the air, raising its pressure, density and temperature.

Three: combustion. Fuel is injected and burned continuously at nearly constant pressure, sharply raising the gas's enthalpy and volume flow.

Four: expansion. The hot, high-pressure gas expands through the turbine blading, turning thermal energy into gas horsepower that spins the shaft. Part of that shaft torque goes straight back along the shaft to drive the compressor.

**On screen:**
1. Intake: filtered ambient air
2. Compression: pressure, density, temperature ↑
3. Combustion: constant pressure, enthalpy ↑
4. Expansion: thermal energy → shaft power

Shaft torque drives the compressor.

### Gas generator and power-extraction turbine

For energy balances, the engine core is divided into two parts.

The gas generator is the compressor, the combustor and the high-pressure compressor-turbine. Its job is to burn fuel under pressure and produce high-energy gas, measured as gas horsepower, or GHP. A major portion of the shaft power it develops is consumed internally, by the compressor-turbine driving the compressor.

The power-extraction turbine, either downstream low-pressure stages or a separate free power turbine, takes the remaining gas horsepower. That is the power that drives the external load: an AC generator, or a gas pipeline compressor.

**On screen:**
- Gas generator (with compressor-turbine, HP) → makes gas horsepower (GHP); most of its shaft power drives the compressor
- Hot gas → power turbine: LP stages or free turbine → generator or pipeline compressor

### Why a starter is needed

A gas turbine cannot produce net positive torque from a standstill. With no airflow and no combustion, there is nothing to drive the turbine, while the compressor still needs power to turn.

So an external starter motor breaks the rotor's inertia and spins the shaft up to ignition speed. Once airflow and combustion become self-sustaining, the engine carries itself and the starter is no longer needed.

**On screen:**
- Shaft speed curve: starter motor drives → ignition speed → self-sustaining: starter disengages (illustrative curve, not to scale)
- At standstill: no airflow and no combustion: the compressor would absorb more power than the turbine can make.

## Chapter 3: Shaft Layouts: Cold-End vs Hot-End Drive

_Where the power leaves the engine, and what that costs_

Chapter three. A short one, about a big layout decision: which end of the engine the power comes out of.

### Two ways to take power off the shaft

Gas turbines are built with single-spool or multi-spool shafts. A key layout decision is where the net shaft power leaves the engine.

In a cold-end drive, power is taken from the front, at the compressor end. In a hot-end drive, power is taken from the rear, behind the power turbine.

**On screen:** Cold-end drive vs hot-end drive (side-by-side diagrams).

### Cold-end drive

With a cold-end drive, the generator or gearbox sits next to the cold compressor inlet, exposed only to ambient temperature. That means less thermal stress on bearings, mechanical seals and couplings, and easier maintenance access.

The catch: the drive shaft passes through the air inlet, so the inlet duct must be carefully contoured to deliver smooth, uniform airflow into the first compressor stage.

**On screen:**
- Driven equipment sits at ambient temperature by the cold inlet. Less thermal stress on bearings, seals and couplings. Easier maintenance access.
- The output shaft runs through the inlet housing, so the duct must be carefully contoured to give smooth, uniform airflow into the first compressor stage.

### Hot-end drive

A hot-end drive leaves the compressor inlet unobstructed. The straight axial inlet maximizes air induction efficiency and makes it simpler to position the inlet silencer.

But now the drive shaft runs through the high-temperature exhaust casing. The driven equipment, support bearings and flexible couplings must tolerate radiant and convective heat from the exhaust stream.

**On screen:**
- An unobstructed, straight axial inlet duct maximizes air induction efficiency and makes the inlet silencer easier to position.
- The drive shaft runs through the hot exhaust casing, so driven equipment, bearings and flexible couplings face radiant and convective heat from the exhaust.

## Chapter 4: Compressor Dynamics and Stall

_Compressor types, pressure ratios, velocity triangles and the stall limit_

Chapter four. We now go inside the engine, starting with the compressor.

### Professor's note: the real limit is aerodynamic

It is tempting to think compressor pressure ratio is limited by structural strength or metallurgy. In practice, the primary constraint is fluid dynamics: aerodynamic stall.

A compressor stage does not fail mechanically before it fails aerodynamically. As pressure ratio rises, internal volume flow falls, and the airfoils are pushed closer to their critical stall angle.

**On screen:**
- Not "limit = metal strength" but "limit = aerodynamic stall": a stage fails aerodynamically before it fails mechanically
- Pressure ratio ↑ → volume flow ↓ → closer to stall angle

### Axial and centrifugal compressors

Compressors come in two main aerodynamic types. Axial compressors use up to 19 stages, each a row of rotating blades followed by a row of stationary stator vanes. Centrifugal compressors use one or two high-speed impellers.

In axial machines, the stator vanes are either beam-supported or cantilever-supported.

Beam-supported vanes are anchored at both the inner and outer shroud, giving the rigidity needed in the high-load, high-pressure front stages. Cantilever vanes are anchored only at the outer casing. They suit the lighter-loaded downstream stages, saving weight and simplifying replacement.

**On screen:**
- Axial · up to 19 stages
- Centrifugal · 1–2 impellers
- Stator vane supports:
  - Beam-supported: inner + outer shroud · front, high-load stages
  - Cantilever: outer casing only · rear, lighter-loaded stages

### Pressure ratio through the eras

Compressor pressure ratios have climbed steadily. Early engines of the Second World War era managed about 5:1. Standard industrial frame engines run at about 12:1. Modern dual-spool aeroderivatives exceed 30:1.

Higher pressure ratio directly raises simple-cycle thermal efficiency, which is why aeroderivatives lead in simple-cycle operation.

Heavy frame engines, with their lower ratios, historically needed exhaust regenerators or steam bottoming cycles to match those efficiency levels.

**On screen:**

| Engine | Pressure ratio |
|---|---|
| WWII-era engines | 5 : 1 |
| Industrial frame | 12 : 1 |
| Modern aeroderivative | > 30 : 1 |

- Higher ratio → higher efficiency: pressure ratio directly raises simple-cycle thermal efficiency, so aeroderivatives lead in simple cycle.
- Frame engines compensated: lower-ratio heavy frames historically added exhaust regenerators or steam bottoming cycles to match.

### The velocity triangle

To see why stall happens, look at the air from the moving blade's point of view.

The air arrives with an axial velocity, Va, set by the volume flow rate through the compressor. The blade moves with a tangential velocity, U, set by rotor speed.

Adding the two vectors gives the relative velocity the blade actually sees. Its angle to the blade is the angle of attack, alpha.

**On screen:**
- Va: axial velocity, set by volume flow rate
- U: blade speed, set by rpm
- V rel: what the blade sees (on a moving compressor blade)

### How stall develops

Now hold rotor speed constant and reduce the airflow. The axial velocity vector shrinks, the relative velocity swings around, and the angle of attack increases.

At first, a higher angle of attack means more lift and more static pressure rise. But past the critical limit, the boundary layer separates from the blade. That is compressor stall.

Stall can develop into surge: violent flow reversal through the compressor, with vibration that can cause thermal and structural damage.

**On screen:**
- Design flow vs reduced flow, same rpm: Va shrinks → angle of attack α increases → more lift, more pressure rise → boundary layer separates: STALL
- Surge: violent flow reversal through the compressor, with damaging vibration and thermal-structural loads.

## Chapter 5: Combustion, Emissions and Fuel Chemistry

_Combustor types, thermal NOx, SAC vs DLE, and treating ash-bearing fuels_

Chapter five. The combustor is where the fuel's chemical energy is released, and where most emissions are born.

### Three combustor geometries

Gas turbine combustors come in three main geometries. An annular combustor is one continuous ring around the engine axis.

A can-annular combustor is a ring of discrete combustor cans inside a common pressure casing. And some engines use a single, stand-alone combustor.

**On screen:**
- Annular: one continuous ring
- Can-annular: discrete cans in a common casing
- Single: one stand-alone combustor

### Where thermal NOx comes from

Environmental standards drove the move from traditional single annular combustors to dry low emissions, or DLE, systems. The main target is thermal NOx, formed in the hottest zones of the flame.

Its formation follows the extended Zeldovich mechanism, which begins with nitrogen reacting with atomic oxygen to form nitric oxide. Because the rate rises exponentially with local flame temperature, the key to low NOx is keeping peak flame temperature down.

**On screen:**
- Single annular → Dry Low Emissions (DLE)
- N₂ + O ⇌ NO + N (extended Zeldovich mechanism, thermal NOx)
- Thermal NOx rises exponentially with local flame temperature; formed in the hottest zones
- Keep peak flame temperature down and thermal NOx falls sharply.

### Four ways to suppress NOx

Engines use four main suppression techniques. DLE lean premixing mixes the fuel with excess air before it burns, lowering the flame temperature.

Water injection puts a thermal sink directly into the primary combustion zone. Steam injection does the same, and also adds mass flow, which boosts power.

And selective catalytic reduction, SCR, removes NOx from the exhaust after combustion.

**On screen:**
- DLE lean premixing: fuel premixed with excess air → cooler flame
- Water injection: thermal sink in the primary combustion zone
- Steam injection: thermal sink + extra mass flow (more power)
- Exhaust SCR: selective catalytic reduction after combustion

### Single annular vs dry low emissions

Here is how single annular combustors compare with DLE.

Mechanically, SAC is simple, with single-fuel nozzles and robust diffusion combustion. DLE is complex, with multi-zone fuel staging and premixing hardware.

To suppress NOx, SAC needs a continuous supply of demineralized water or steam. DLE uses no water, and reaches 25 ppmvd NOx or less, dry, on gas fuel.

SAC controls flame temperature with diluent injection. DLE lowers peak flame temperature through lean premixed combustion.

But SAC wins on flexibility. It burns heavy distillates, crude and ash-bearing fuels, and stays stable across wide load swings. DLE needs clean gas with a stable heating value, and has a narrower stability window.

**On screen:**

| | Single Annular (SAC) | Dry Low Emissions (DLE) |
|---|---|---|
| Complexity | Low: single-fuel nozzles, robust diffusion flame | High: multi-zone fuel staging, premixing hardware |
| Water use | High: continuous demineralized water or steam | Zero: ≤ 25 ppmvd NOx dry on gas fuel |
| NOx control | Diluent injection controls flame temperature | Lean premix keeps peak flame temperature low |
| Fuel flexibility | High: distillates, crude, ash-bearing fuels; wide turndown | Restricted: clean gas, stable heating value; narrower window |

### Ash-bearing fuels and hot corrosion

Burning heavy distillates, crude, heavy fuel oil or residual oil brings a new problem: trace vanadium, sodium and potassium.

Vanadium oxidizes during combustion into low-melting salts such as vanadium pentoxide, which melts near 675 °C, or 1247 °F.

These salts stick to hot gas path components, dissolve their protective oxide scales, and cause severe liquid-phase hot corrosion.

**On screen:**
- Trace contaminants: vanadium (V), sodium (Na), potassium (K)
- V₂O₅ melts near 675 °C (1247 °F)
- Hot gas path runs hotter → salt is liquid → molten salt deposits on the turbine blade (hot gas path) → dissolves protective oxide scale → liquid-phase hot corrosion

### Treating the fuel in three steps

So these fuels go through a multi-stage treatment.

First, water washing. Water is mixed into the oil and separated in centrifuges, washing the water-soluble sodium and potassium salts down to sub-ppm levels.

Second, blending with light distillate fuel, to lower viscosity and density before atomization.

Third, magnesium inhibition. Magnesium additives react preferentially with vanadium during combustion to form magnesium vanadate, 3MgO·V₂O₅. Magnesium vanadate melts at about 1190 °C, far higher than vanadium pentoxide. It stays a solid, non-corrosive ash and passes harmlessly through the turbine.

**On screen:**
1. Water washing: centrifuges remove water-soluble Na and K salts to sub-ppm
2. Blending: mix with light distillate: lower viscosity and density
3. Magnesium inhibition:
   - V₂O₅ (vanadium pentoxide): 675 °C · liquid, corrosive
   - 3MgO·V₂O₅ (magnesium vanadate): 1190 °C · solid ash

## Chapter 6: Turbine Blades: Metallurgy and the Curtis Stage

_How better alloys allowed hotter turbines, and how an impulse stage extracts work_

Chapter six. The turbine blades sit in the hottest, most highly stressed place in the engine.

### Seventy years of blade metallurgy

Raising turbine firing temperature improves thermal efficiency, and that has depended on blade metallurgy and internal cooling.

In the 1950s, blades were forged from wrought nickel-base superalloys. Their limited creep resistance under high centrifugal load capped the firing temperature.

In the 1960s, investment casting produced equiaxed grains, with no preferred direction, raising alloy capability by about 85 °F, or 30 °C.

In the 1970s, directionally solidified castings aligned the grain boundaries along the blade span, parallel to the main stress. Removing transverse boundaries improved creep resistance and thermal fatigue life, adding another 85 °F.

From the 1980s, single-crystal casting eliminated grain boundaries entirely, maximizing creep strength, oxidation resistance and thermal fatigue resistance, for a further 85 °F.

Then, removing grain-boundary strengtheners like carbon and boron, and micro-alloying with refractory elements such as rhenium and ruthenium, raised the incipient melting point of single-crystal alloys by about 120 °F, or 50 °C.

**On screen:**

| Era | Blade technology | Gain |
|---|---|---|
| ~1950s | Wrought | baseline: limited creep resistance |
| ~1960s | Equiaxed cast | +85 °F (30 °C) |
| ~1970s | Directionally solidified | +85 °F: no transverse boundaries |
| ~1980s → | Single crystal | +85 °F: no grain boundaries |

- Removing grain-boundary strengtheners (carbon, boron) and adding refractory elements (rhenium, ruthenium) raised the incipient melting point by about 120 °F (50 °C).

### The Curtis velocity-compounded stage

To extract a lot of work from a high-velocity gas stream in a short axial length, some designs use a Curtis-type, velocity-compounded stage.

In the stationary nozzle ring, static and total pressure drop, and the gas accelerates to its peak velocity for the stage.

The first moving row is a pure impulse row. The gas does work on the blades, so its absolute velocity falls, but static pressure stays constant.

Next, a row of fixed turning blades simply redirects the flow toward the second moving row. Pressure and velocity stay constant across it.

The second moving row extracts the remaining kinetic energy. Velocity falls again and total pressure drops, while static pressure stays unchanged.

**On screen:** Stage diagram (stationary nozzle, fixed turning blades) with traces of total pressure Po, static pressure Ps and absolute velocity V (qualitative trends).

## Chapter 7: Exhaust Temperature Diagnostics

_Corrected EGT, combustion swirl, and an 800-hour failure_

Chapter seven. The exhaust gas tells you a lot about what is happening inside the engine, if you know how to read it.

### Reading the exhaust temperature pattern

Exhaust gas temperature, or EGT, measured by a ring of thermocouples at the turbine exit plane, T7, is a vital diagnostic.

To compare readings taken under different ambient conditions, EGT is normalized by theta, the ambient temperature ratio. Corrected EGT equals T7 divided by theta.

One subtlety: hot gas follows a helical path through the stationary turbine nozzles. This combustion swirl rotates any uneven temperature profile leaving a combustor can around the circumference before it reaches the thermocouples.

**On screen:**
- Corrected EGT = T7 / Θ, where Θ = ambient temperature ratio
- Exhaust thermocouple ring (T7 plane)
- Combustion swirl: hot gas follows a helical path through the turbine nozzles, so a hot or cold streak from one combustor can arrives at the thermocouples rotated around the circumference.

### Case study: a failure at 800 hours

Here is why that matters. An industrial gas turbine with only 800 service hours suffered a catastrophic failure that began in a combustor liner.

First, the liner burned through. A fragment broke off and lodged against one quadrant of the first-stage turbine nozzle ring. The debris restricted flow through that quadrant, creating severe circumferential temperature distortion in the gas path.

As the wheel turned, every fourth-stage turbine blade passed through the distorted zone once per revolution. That rapid, repeated thermal and structural shock caused cyclic thermal fatigue at the fourth-stage blade roots.

Finally, a blade root severed. The rotor went into severe unbalance, the bearings collapsed, the casing was destroyed and fire broke out.

**On screen:** 800 h service hours.
1. Liner burn-through: fragment lodges in a quadrant of the stage-1 nozzle ring
2. Flow blocked: severe circumferential temperature distortion
3. Once per revolution: every stage-4 blade passes the distorted zone
4. Thermal fatigue: cyclic cracking at the stage-4 blade roots
5. Blade root severs: rotor unbalance → bearing collapse, casing destroyed, fire

### The lesson: watch the pattern

In a healthy engine, the corrected exhaust temperatures around the ring are even. Because of swirl, an internal combustor problem shows up as a distinct, rotated signature in the exhaust profile.

Continuous pattern-distortion monitoring can detect a nozzle blockage or liner burn-through early, and trip the unit automatically, before cyclic fatigue breaks a blade.

**On screen:**
- Normal: even pattern
- Anomaly: rotated hot/cold distortion → AUTO TRIP before fatigue breaks a blade
- (illustrative patterns)

## Chapter 8: Advanced Thermodynamic Enhancements

_Intercooling, steam cooling, regeneration and inlet air cooling_

Chapter eight. Engineers have several ways to push power and efficiency beyond the basic Brayton cycle.

### Intercooling

The first is intercooling, used on the GE LMS100. A heat exchanger sits between the low-pressure and high-pressure compressors.

It lowers the temperature of the air entering the HP compressor, which reduces the work needed to compress it. That allows overall pressure ratios above 40:1, lower compressor discharge temperatures, and higher turbine firing temperatures.

For water-scarce regions, the LMS100 uses an A-frame, tube-and-fin, air-to-air heat exchanger.

**On screen:**
- LP compressor → heat exchanger → HP compressor
- GE LMS100: cooler air into the HP compressor needs less compression work. Overall pressure ratio above 40:1, lower compressor discharge temperature, higher firing temperature.
- Water-scarce sites: an A-frame, tube-and-fin, air-to-air heat exchanger does the intercooling without cooling water.

### Steam cooling

Mitsubishi Heavy Industries G and H class turbines use steam cooling instead of open air-film cooling.

Steam from the bottoming cycle circulates through the combustor liners, and in the H class also through the first and second stage blades, vanes and blade rings.

Because no cooling air is injected into the main flow, it avoids the aerodynamic mixing losses of air-film cooling. It also reduces thermal fatigue penalties during cyclic part-load operation.

**On screen:**
- Open air-film cooling: cooling air mixes into the gas path → losses
- Closed-loop steam cooling (MHI), steam in / steam out: no air injected → no mixing losses
- G and H class: combustor liners. H class also: stage-1 and stage-2 blades, vanes and blade rings. Also reduces thermal fatigue in cyclic part-load operation.

### Regeneration and water injection

A regenerator transfers waste heat from the hot turbine exhaust to the compressor discharge air. The air reaches the combustor preheated, so less fuel is needed to reach firing temperature.

Combined with water injection, which increases mass flow through the power turbine, it also boosts net shaft output.

**On screen:**
- Turbine exhaust → heat transfer → preheats the compressor discharge air (hot air: less fuel); exhaust then goes to HRSG / stack
- Plus water injection: more mass flow through the power turbine → more net shaft output.

### Inlet air cooling

Finally, inlet air cooling. Hot ambient air is less dense, so the compressor draws less mass flow and generator output falls.

Evaporative cooling media, high-pressure fogging nozzles, or mechanical chillers in the filter house cool the incoming air toward its wet-bulb temperature.

Denser air means more mass flow, restoring rated power in high ambient conditions.

**On screen:**
- Hot day problem: hot air is less dense: less mass flow into the compressor, lower generator output.
- Evaporative media or high-pressure fogging cool the intake air toward its wet-bulb temperature.
- Denser air, more mass flow: rated power restored in high ambient conditions.

## Chapter 9: Aeroderivative vs Heavy-Duty Frame Engines

_Two families of gas turbine, and examples from 250 kW to over 500 MW_

Chapter nine. Choosing a gas turbine means balancing flexibility, efficiency, capital cost and maintenance.

### Two families

There are two main families: aeroderivatives and heavy-duty frame engines.

Aeroderivatives are derived from flight engines, such as the CF6-80C2, LM6000 and RB211 cores. They run on anti-friction rolling-element bearings.

Heavy-duty frame engines are purpose-built, heavy stationary machines, running on hydrodynamic fluid-film journal and thrust bearings.

**On screen:**
- Aeroderivative: derived from flight engines (CF6-80C2, LM6000, RB211 cores). Anti-friction rolling-element bearings.
- Heavy-duty frame: purpose-built, heavy stationary industrial machinery. Hydrodynamic fluid-film journal and thrust bearings.

### Performance compared

In simple cycle, aeroderivatives are more efficient: 34–42%, against 30–38% for frame engines.

In combined cycle the order reverses: about 50–53% for aeroderivatives, and 55–58% for frame units.

Aeroderivatives range from 20 to 130 MW per unit. Frame engines range from 40 MW to more than 500 MW.

Aeroderivatives can reach full power in under 10 minutes and ramp at up to 30 MW per minute. Frame engines take from 30 minutes to over an hour, and are optimized for steady baseload operation.

**On screen:**

| | Aeroderivative | Heavy-duty frame |
|---|---|---|
| Simple-cycle efficiency | 34–42% | 30–38% |
| Combined-cycle efficiency | 50–53% | 55–58% |
| Unit output | 20–130 MW | 40 to over 500 MW |
| Start to full load | under 10 minutes | 30 minutes to over 1 hour |
| Ramp rate | up to 30 MW per minute | slower: optimized for baseload |

### Fuel, maintenance and lead time

Aeroderivatives need clean gas fuel and tight fuel pressure control. Frame engines tolerate a much broader range, including high-hydrogen gas, crude and residual oils.

Aeroderivative maintenance is a modular core swap: the core is exchanged in the field and overhauled off-site. Frame engines are inspected and overhauled on site, with longer outage windows.

Lead times differ too. The guide's 2026 projection is 12 to 24 months for aeroderivatives, against 4 to 6 years for frame engines at major OEMs.

So aeroderivatives fit peaking, grid balancing, offshore platforms, data centers and mobile emergency power, while frame engines fit utility baseload, industrial combined heat and power, and large combined-cycle blocks.

**On screen:**

| | Aeroderivative | Heavy-duty frame |
|---|---|---|
| Fuel | clean gas, tight fuel pressure control | broad: high-hydrogen gas, crude, residual oils |
| Maintenance | modular core swap; overhaul in the shop | on-site inspection and overhaul |
| Lead time (2026 projection) | 12–24 months | 4–6 years at major OEMs |
| Best fit | peaking, grid balancing, offshore, data centers, mobile emergency power | utility baseload, industrial CHP, large combined-cycle blocks |

### Fleet examples: GE aeroderivatives

Some examples. The GE LMS100 is an intercooled aeroderivative that combines CF6-80E1 flight engine architecture with heavy frame components.

It reaches full power in 10 minutes, carries no maintenance cost penalty for frequent starts and stops, follows load quickly, and can operate as a synchronous condenser.

The GE TM2500 is a trailer-mounted aeroderivative generator for rapid deployment. It goes from cold start to full output in under 10 minutes, for emergency response and grid backup.

**On screen:**
- GE LMS100: intercooled aeroderivative: CF6-80E1 flight-engine architecture plus heavy frame components. Full power in 10 minutes. No maintenance cost penalty for frequent starts and stops. Fast load-following. Can run as a synchronous condenser.
- GE TM2500: trailer-mounted aeroderivative generator for rapid deployment. Cold start to full output in under 10 minutes. Emergency response and grid backup power.

### Fleet examples: Siemens industrial RB211

Siemens builds industrial versions of the RB211: the SGT-A35 and SGT-A30 series.

The SGT-A35 RB delivers 33.1 MW at 38.9% efficiency in its DLE version, and 33.7 MW at 39.1% without DLE, running at 3,429 rpm.

The SGT-A30 RB comes in 27, 30 and 32 MW classes, running at 4,800 to 4,850 rpm.

Notice the pattern: in every class, the non-DLE version delivers slightly more output and efficiency, at a slightly higher pressure ratio.

**On screen:**

| Model | Output (DLE / non-DLE) | Efficiency (DLE / non-DLE) | Pressure ratio | Speed |
|---|---|---|---|---|
| SGT-A35 RB | 33.1 / 33.7 MW | 38.9 / 39.1% | 22.3 / 22.8 : 1 | 3,429 rpm |
| SGT-A30 RB 27 MW | 27.9 / 29.1 MW | 37.3 / 37.7% | 20.6 / 21.3 : 1 | 4,800 rpm |
| SGT-A30 RB 30 MW | 30.6 / 30.9 MW | 38.5 / 38.6% | 21.7 / 22.0 : 1 | (not shown) |
| SGT-A30 RB 32 MW | 33.0 / 33.8 MW | 40.3 / 40.4% | 21.6 / 22.1 : 1 | 4,850 rpm |

In every class the non-DLE version has slightly more output and efficiency.

### From 250 kW to over 500 MW

At the large end, the GE 9HA heavy-duty frame is the machine behind the 62.22% combined-cycle record quoted in this guide.

It offers high unit capacity, with ramp rates above 100 MW per minute, so large combined-cycle blocks can follow demand quickly while limiting emissions.

At the smallest scale are microturbines like the PowerWorks 250: a single-shaft, 250 kW machine running at 45,000 rpm, with a 4:1 pressure ratio.

It is derived from the Ingersoll-Rand KG-2 industrial gas turbine, uses a single-stage radial inflow turbine wheel, and suits distributed generation, such as turning landfill gas into power and heat.

**On screen:**
- Microturbine, PowerWorks 250: derived from Ingersoll-Rand KG-2 · 250 kW · 45,000 rpm · 4:1 pressure ratio · single-stage radial inflow turbine · e.g. landfill gas to power and heat
- Aeroderivative, GE LMS100 / TM2500: 20–130 MW output · under 10 min to full power · A-frame air intercooler (LMS100)
- Heavy-duty frame, GE 9HA: over 500 MW output · 62.22% combined-cycle efficiency · ramps above 100 MW per minute · utility baseload power

## Chapter 10: The AC Generator and Its Cooling

_Turning shaft power into grid electricity, and keeping the generator cool_

Chapter ten. The shaft power now has to become electricity the grid can accept.

### The synchronous generator

A synchronous AC generator converts the turbine's shaft torque into three-phase electrical power by electromagnetic induction.

Its high-voltage stator bars face continuous electrical, thermal and mechanical stress, so insulation is critical. Systems like Micapal III stator bar insulation offer high dielectric strength, high thermal conductivity and high voltage stress capability, allowing greater power density.

On-line partial discharge monitoring tracks insulation breakdown over time, so maintenance can happen before an electrical failure. Collector brush monitoring watches for arcing and flashovers.

**On screen:**
- Rotor field inside the stator windings → three-phase AC
- Stator insulation: Micapal III: high dielectric strength, high thermal conductivity, high voltage stress → higher power density.
- On-line monitoring: partial discharge tracks insulation breakdown. Collector brush monitoring catches arcing and flashovers.

### Layout choices that save money

Generator layout matters too. The terminal leads can exit upward or downward.

Matching the lead direction to an axial or side-exhaust steam turbine lowers the foundation centerline height.

A lower centerline shrinks the turbine building and the crane hook clearance, capturing up to $12 million in civil construction savings.

**On screen:**
- Leads up or down: higher centerline vs lower centerline (leads matched to the steam turbine)
- Up to $12M civil savings

### Cooling, chosen by MVA rating

Resistive and core losses turn into heat in the stator conductors and the rotor field, and the cooling system is chosen by the generator's apparent power rating, in MVA.

Smaller units use air: open ventilation, or a totally enclosed water-to-air cooled loop, TEWAC. An example is the GE 7A6 generator on the MS6001FA, rated 82 MVA at 0.85 power factor.

Medium-to-large utility generators use pressurized hydrogen. Its high specific heat and low density carry heat well and greatly reduce windage losses.

The largest units, from 600 to 2,235 MVA, use a hybrid: ultra-pure demineralized water flows through hollow stator conductors, while pressurized hydrogen cools the rotor. Examples are the Siemens SGen-3000W and the GE GEN-W series.

**On screen:**

| Cooling | Rating band | Notes |
|---|---|---|
| Air / TEWAC | low-to-mid MVA | Open-ventilated, or totally enclosed water-to-air cooled. Example: GE 7A6 on the MS6001FA, 82 MVA at 0.85 power factor. Simple maintenance. |
| Pressurized hydrogen | medium-to-large utility | High specific heat and low density: excellent heat transfer and much lower windage losses. |
| Hybrid water / hydrogen | 600–2,235 MVA | Ultra-pure demineralized water through hollow stator conductors; hydrogen-cooled rotor. Siemens SGen-3000W, GE GEN-W. |

## Chapter 11: Plant Auxiliary Systems

_Air filtration, silencers, condensers and floating power plants_

Chapter eleven. Around the main machines sit auxiliary systems that protect them and the people nearby.

### Inlet filtration and particle size

Inlet filters protect the compressor blade profiles from airborne particles, and particle size decides what kind of damage they do.

Fine particles, below 5 µm, such as fine dust, sea salt and microscopic ash, form sticky deposits on the airfoils. This fouling reduces flow capacity and efficiency.

Coarse particles, above 10 µm, such as sand, silica and grit, cause erosion: physical wear that permanently degrades blade aerodynamics.

**On screen:** particle size (µm, not to scale)
- Fouling (fine dust, sea salt, ash): sticky deposits on airfoils reduce flow capacity and efficiency.
- EROSION > 10 µm (coarse sand, silica, grit): physical blade wear and abrasion permanently degrade the aerodynamics.

### Choosing filter media

Filter media are chosen to suit local conditions. Roll-O-Matic is a continuously moving media curtain for heavy airborne dust loads.

Amer-Kleen and Duravec are high-efficiency barrier pads for fine particles. Pulstar is an array of reverse-pulse, self-cleaning cartridges for arid, high-dust environments.

**On screen:**
- Roll-O-Matic: continuous moving media curtain for heavy dust loads
- Amer-Kleen & Duravec: high-efficiency barrier pads for fine particles
- Pulstar: reverse-pulse self-cleaning cartridges for arid, high-dust sites

### Silencers and dynamic insertion loss

Silencer baffles in the inlet and exhaust ducts reduce far-field noise.

Air velocity through inlet silencers is limited to 30 m/s, about 100 fps, to keep compressor pressure drop low. Exhaust velocity is capped at 60 m/s, about 200 fps, to limit self-noise, turbulence and erosion of the acoustic fill.

Performance is defined by dynamic insertion loss: the difference in sound power level, in decibels, at a given location before and after the silencer is inserted. Dynamic means flow velocity and flow-generated noise are included.

True DIL can't be verified on site without removing and reinstalling the panels in an operating duct, so field checks compare relative sound pressure levels along the duct instead.

**On screen:**
- Silencer baffles: inlet ≤ 30 m/s (100 fps) limits pressure drop; exhaust ≤ 60 m/s (200 fps) limits self-noise and fill erosion
- DIL = Lw (before) − Lw (after): sound power level, dB, at one location · 'dynamic' includes flow and self-noise
- In the field: true DIL needs the panels removed and reinstalled, so sites compare relative sound pressure levels (Lp) along the duct.

### Surface condensers

In the bottoming cycle, steam turbine exhaust heat is rejected in a surface condenser, built with a cylindrical or rectangular shell.

A good condenser achieves a high overall heat transfer coefficient, avoids subcooling the condensate, keeps dissolved oxygen low, and withstands tube vibration and steam impingement erosion.

**On screen:**
- Exhaust steam in; cooling water in, out (warmer)
- Design goals: high overall heat transfer coefficient. No condensate subcooling. Low dissolved oxygen. Resistance to tube vibration and steam impingement erosion.

### Floating power plants

Some gas turbine plants float.

Powerships are self-propelled and carry International Maritime Organization vessel numbers, so they must meet maritime ship standards as well as land-based power station rules.

Powerbarges have no propulsion, and generally follow local land-based site permits rather than maritime ship rules.

Inside designated Emission Control Areas, floating plants must meet MARPOL Annex VI limits on sulfur oxides, nitrogen oxides and particulate matter.

**On screen:**
- Powership: self-propelled · IMO number · ship rules + power plant rules
- Powerbarge: no propulsion · local land-based site permits
- MARPOL Annex VI (inside Emission Control Areas): limits on SOx, NOx and particulate matter

## Chapter 12: Diagnostics, Maintenance and Reliability

_Vibration spectra, severity, outage times and reliability metrics_

Chapter twelve. Finally, how do we keep all this machinery healthy and available?

### Reading a vibration spectrum

Vibration monitoring uses piezoelectric accelerometers mounted on the bearing housings. The frequency of each peak, as a multiple of running speed, points to a cause.

A peak at one times running speed means rotor imbalance: uneven mass around the rotor centerline.

At two times running speed: misalignment if the vibration is mainly axial, mechanical looseness if it is mainly radial.

A sub-synchronous peak near 0.42 times running speed is oil whirl, a violent instability in hydrodynamic fluid-film bearings.

Near half running speed, suspect baseplate weakness or structural resonance, especially in the vertical plane.

And far up the spectrum, at running speed times the number of gear teeth, is gear mesh: a sign of tooth wear, misalignment or pitch errors.

**On screen:** illustrative spectrum, frequency (× running speed)
- 0.42X oil whirl
- 0.5X baseplate
- 1X imbalance
- 2X misalignment / looseness
- Gear mesh: rpm × teeth

### Vibration severity

To rate severity on one scale across different speeds, convert displacement to velocity. Velocity in inches per second equals amplitude in mils, times pi, times rpm, divided by 60,000.

For example, half a mil at 1,800 rpm gives about 0.047 inches per second.

In this guide's example scale, below 0.02 inches per second is smooth, and above 0.11 is rough and should raise an alarm. In practice, always use the limits set by the machine's manufacturer and the applicable standards.

**On screen:**
- Velocity (in/s) = mils × π × rpm ÷ 60,000
- Worked example: 0.5 mil at 1,800 rpm → 0.5 × 3.1416 × 1,800 ÷ 60,000 ≈ 0.047 in/s
- Rough / alarm > 0.11 (the guide's example scale, in/s · always use the OEM's and the standard's limits)
- Why velocity? It gives one severity scale that works across different running speeds.

### Maintenance outages

Maintenance downtime differs greatly between engine classes.

On an aeroderivative, a combustor and nozzle inspection takes about 4.5 hours, or 9 man-hours. A modular combustor swap takes 4 to 30 hours, and a complete core exchange 18 to 30 hours, up to 75 man-hours.

On a heavy-duty frame, a standard hot-gas-path inspection takes about 80 hours, or 480 man-hours.

Replacing blades adds more time. New blading often needs on-site rotor balancing, and if field balancing can't reach acceptable vibration, the rotor must go to an overhaul facility.

**On screen:**

| Task | Outage |
|---|---|
| Aero: inspection | 4.5 h (9 man-h) |
| Aero: combustor swap | 4–30 h (8–75 man-h) |
| Aero: core exchange | 18–30 h (up to 75 man-h) |
| Frame: hot-gas-path | 80 h (480 man-h) |

- Frame blading replacement: adds outage time. New blades often need on-site rotor balancing; if field balancing can't meet vibration limits, the rotor goes to an overhaul facility.

### Reliability metrics

Finally, three standard reliability measures.

Forced outage rate per million fired hours: the number of forced outage trips, divided by unit service fired hours, times one million.

Mean time between failures: fired hours divided by trips from an operating state.

Starting reliability: successful synchronized starts divided by total start attempts, times 100 percent.

Tracked over time, these numbers show whether a unit or a fleet is becoming more, or less, dependable.

**On screen:**
- Forced outage rate per million fired hours (FR/MFH) = (forced outage trips ÷ unit service fired hours) × 1,000,000
- Mean time between failures (MTBF) = fired hours ÷ trips from an operating state
- Starting reliability (%) = (successful synchronized starts ÷ start attempts) × 100
- Track them over time: is the fleet getting more, or less, dependable?

## Chapter 13: Putting It All Together

_One connected system, from fuel and air to the grid_

Let's finish by connecting everything we've covered.

### The whole plant in one picture

Here is the whole chain.

Air is filtered, compressed, and burned at constant pressure, and the hot gas expands through the turbine. That is the Brayton topping cycle.

Compressor design is limited by aerodynamic stall, combustion design by NOx and fuel chemistry, and turbine design by blade metallurgy and cooling.

The hot exhaust feeds an HRSG and steam turbine, the bottoming cycle. That cascade is how combined-cycle plants pass 60 percent efficiency.

The generator converts shaft power into AC electricity, cooled by air, hydrogen or water as ratings grow.

Aeroderivatives bring fast starts and high simple-cycle efficiency. Frame engines bring scale and the highest combined-cycle efficiency.

And exhaust temperature patterns, vibration analysis and reliability metrics keep the whole system safe and available.

Master these connected principles, and you can understand, and help improve, almost any modern gas turbine power plant. Thanks for watching.

**On screen:**
- Design limits: Compressor: aerodynamic stall. Combustor: NOx and fuel chemistry. Turbine: blade metallurgy and cooling.
- Engine classes: Aeroderivatives: fast starts, simple-cycle efficiency. Frames: scale, combined-cycle efficiency.
- Keeping it healthy: Exhaust temperature patterns, vibration spectra, and reliability metrics keep the whole system safe and available.
- Bottoming cycle block: HRSG + steam turbine
