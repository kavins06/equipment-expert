---
id: concepts/electrical-basics
title: Electrical basics for generation equipment
type: concept
covers: [AC power, three-phase, frequency, 50 Hz, 60 Hz, poles and rpm, synchronous speed, voltage classes, MW vs MVA, MVAr, power factor, reactive power, capability curve, grid power-factor rules, excitation, AVR, synchronous generator, synchronizing, out-of-phase synchronization, inertia, droop, island operation, fault current, synchronous condenser]
as_of: 2026-11
related: [concepts/generators-switchgear-gsu, concepts/frequency-conversion, data/electrical-equipment, concepts/data-center-power, concepts/site-fit, concepts/packages-and-scope, concepts/ratings-and-performance, models/reciprocating-engines, models/ge-lms100, glossary]
---

# Electrical basics for generation equipment

The turbine or engine makes shaft power. The generator turns it into three-phase alternating current at a fixed frequency and voltage. Every number on a generator nameplate (Hz, rpm, kV, MVA, MW, power factor) has to match the buyer's grid, switchgear and transformer. Frequency is a gate: get it wrong and the deal is usually dead. Voltage and reactive capability are matching items: get them wrong and the buyer pays for new switchgear, a different transformer or lost megawatts.

## Key facts

- **Speed and frequency are locked:** rpm = 120 × f ÷ poles. A 2-pole generator turns at exactly 3,000 rpm for 50 Hz or 3,600 rpm for 60 Hz; a 4-pole at 1,500 or 1,800 rpm. There is no slip in a synchronous machine. — SEL/M. J. Thompson, IEEE CPRE 2012 [independent]; course research note H3 §1.1 [general-practice]
- **Grid frequency:** North America runs at 60 Hz; Europe and much of the world at 50 Hz. US, Canadian and Mexican buyers need 60 Hz. — [general-practice]; course research note H2 §5 [course-synthesis]
- **Slow engines use many poles:** Wärtsilä 34SG turns 750 rpm (50 Hz) or 720 rpm (60 Hz), generator direct-coupled. — Wärtsilä 34SG page, downloaded 11/2026 [OEM]
- **Generator voltage:** package generators of 10–60 MW usually make 11–13.8 kV; 13.8 kV is common at 60 Hz and 11 kV class at 50 Hz; small sets 480 V; large frames up to about 21–26 kV. — GE Vernova catalog GEA35421, 10/2025, p.78 [OEM]; course research note H3 §3.1–3.2 [course-synthesis]
- **MW = MVA × power factor.** Brush BDAX 72-290ER: 82.974 MVA × 0.850 PF = 70.528 MW, carrying about 43.7 MVAr at full rating (derived). — Brush electrical data sheet, 21 Jun 2011 [OEM-old]
- **Typical rated PF:** 0.85 at 60 Hz and 0.80 at 50 Hz (GE generator range); Siemens SGen ranges show the same split on several models. — GE Vernova catalog, 10/2025, p.78 [OEM]; Siemens SGen-100A-2P brochure, c. 2016–18, p.3 [OEM-old]
- **Grid reactive rules (US):** FERC default 0.95 leading to 0.95 lagging at the point of interconnection; CAISO 0.95 leading to 0.90 lagging at the generator terminals. Say "typically around 0.95 leading to 0.90–0.95 lagging, set by the grid operator". — FERC Order 827, 16 Jun 2016 [gov]; CAISO white paper, 4 Oct 2019 [gov]
- **A 0.90 or 0.95 PF generator has less reactive range than a 0.85 machine** of the same MW and may fail a 0.90-lagging requirement at full output. — course research note H3 §7.4 [course-synthesis]
- **Capability curve (D-curve):** stator current caps MVA (outer arc); field heating caps vars exported (top); stator end-core heating caps vars absorbed (bottom); the turbine caps MW, and that line moves left on hot days. — Wikipedia "Capability curve", accessed 11/2026 [independent]; [general-practice]
- **Excitation:** package generators are usually brushless, often with a permanent-magnet generator (PMG) pilot; large frames often use static excitation through slip rings. — Solar Titan 130 data sheet, ©2009 [OEM-old]; Siemens SGen-100A-4P brochure, 2013, p.2–3 [OEM-old]
- **Synchronizing limits (IEEE C50.12/C50.13):** breaker closing angle ±10°, generator voltage 0 to +5% of system, slip ±0.067 Hz. — IEEE PSRC WG J20, Apr 2024 [independent]
- **Out-of-phase closing at 180°** puts 2 per unit voltage across the breaker; IEEE's worked example gives 6 pu current, above the 5 pu terminal-fault bracing. — IEEE PSRC WG J20, Apr 2024 [independent]
- **Island duty:** with no grid, the site's units set frequency and must supply all reactive power and fault current. Engines and turbines deliver 5–10× rated current into a fault; inverter sources about 1.2–2×. — SemiAnalysis, 10 Sep 2026 [analyst]
- **Inertia constant** on a real 70 MW-class generator: H = 0.83 kW·s/kVA. — Brush data sheet, 21 Jun 2011 [OEM-old]
- **Why AC and step-up:** transformers need AC; stepping voltage up cuts current, and line loss goes as I²R. — wymhacks.com, Dec 2025 [unverified, textbook physics: general-practice]

## How it works

### Alternating current and three phases

- A power-station generator spins a magnet (the rotor, or field) inside fixed copper coils (the stator, or armature). As the field sweeps past, coil voltage rises, falls and reverses: alternating current. — wymhacks.com, "Alternating Current (AC) Generation", 12/2025 [unverified]; standard theory [general-practice]
- Induced EMF E = −N dΦ/dt (Faraday). A coil of N turns, area A, field B, turning at ω = 2πf gives V(t) = NBAω sin ωt, peak Vmax = NBAω. EMF is zero when flux is at maximum and largest when flux passes through zero, because EMF follows the slope of the flux curve (shown at coil positions 0°, 90°, 180° and 270°). — wymhacks.com, Dec 2025 [unverified; standard physics, general-practice]
- Three coil sets 120° apart give three waves offset 120 electrical degrees. In a 2-pole machine mechanical degrees equal electrical degrees. Benefits: near-constant power delivery, less conductor material, a rotating field that makes motors self-starting. Six or twelve phases give diminishing returns (HVDC is a niche use). — wymhacks.com, Dec 2025 [unverified]
- **Why large machines spin the field, not the armature** (four reasons): the high-voltage output bolts straight to cables with no high-voltage slip rings; the heavy armature copper and steel stays still (3,600 rpm would otherwise load it); a stationary stator is easier to cool with water pipes or hydrogen; only small low-voltage DC field power crosses to the rotor. — wymhacks.com, Dec 2025 [unverified]
- **Why AC won:** a transformer needs changing flux. Raising voltage lowers current for the same power, and line loss is I²R. Generating stations produce roughly 11–25 kV; GSUs raise it to transmission voltage ("hundreds of thousands of volts"); distribution steps down to 120/240 V. — wymhacks.com, Dec 2025 [unverified]

### Poles set the speed

- N (rpm) = 120 × f ÷ P. The 120 is 60 s/min × 2 poles per cycle. — wymhacks.com, Dec 2025 [unverified]; physics [general-practice]
- Before the breaker closes, rotor speed sets the generator's frequency. After it closes, grid frequency sets rotor speed: "the angular velocity of the rotating magnetic field is governed by the power system frequency". — SEL/Thompson, IEEE CPRE 2012 [independent]
- **"Slip" is a myth for synchronous generators.** wymhacks says actual speed is "slightly lower under load due to slip"; that is wrong. Slip belongs to induction machines. — course review of wymhacks.com, "Alternating Current (AC) Generation", 12/2025 [course-synthesis]
- The turbine is speed-specific too: blading gives rated torque at one speed, so a turbine cannot simply run 20% faster. Example: a GE Frame 6B turns about 5,100 rpm, so a reduction gearbox sits between turbine and generator. — control.com forum, undated [unverified]. Full conversion logic in [concepts/frequency-conversion](frequency-conversion.md).

| Poles | 50 Hz | 60 Hz | Where used | Source | Label |
|---|---|---|---|---|---|
| 2 | 3,000 rpm | 3,600 rpm | aeroderivatives, heavy-duty frames, round-rotor turbogenerators | SEL/Thompson 2012; GE catalog 10/2025 p.78 | [independent] / [OEM] |
| 4 | 1,500 rpm | 1,800 rpm | geared industrial gensets (Solar Titan, Siemens SGen-100A-4P salient pole, S&S GTS-3200 Kato/Leroy-Somer alternator at 1,800 rpm) | Solar Titan 130 sheet ©2009; S&S GTS-3200 sheet ©2023 | [OEM-old] / [OEM] |
| 8 (derived) | 750 rpm | — | Wärtsilä 34SG at 50 Hz | Wärtsilä 34SG page, 11/2026 | [OEM] |
| 10 (derived) | — | 720 rpm | Wärtsilä 34SG at 60 Hz; Bergen 20-cyl gas genset 720 rpm (60 Hz) / 750 rpm (50 Hz) | Wärtsilä 34SG page 11/2026; Bergen 2022 booklet (index only) | [OEM] / [unverified] |

Pole counts for engines are derived from rpm with the formula, not printed by the OEM [general-practice].

### Voltage classes

- **Low voltage:** small sets 480 V (S&S GTS-3200 offers 480 V or 13.8 kV). — S&S GTS-3200 spec sheet, ©2023 [OEM]
- **Medium-voltage generation:** Titan 130 6,600–13,800 VAC (6.6–13.8 kV); LM6000 13.8 kV, 60 Hz; TM2500 13.8 kV (60 Hz) / 11.5 kV (50 Hz). — Solar Titan 130 sheet ©2009 [OEM-old]; LM6000PD contract (SEC Exhibit 10.11), 26 Sep 2008 [OEM-old]; GE TM2500 DLE brochure GEA31885B, 03/2025, p.5 [OEM]
- **Large generators:** GE air-cooled up to 21/18 kV (50/60 Hz), hydrogen-cooled up to 23/26 kV, water-cooled up to 24/25 kV; Siemens SGen range 6.3–27 kV. — GE catalog 10/2025 p.78 [OEM]; Siemens SGen-3000W fact sheet 2021 p.3 [OEM]
- **Transmission:** GSUs raise 11–13.8 kV to 115–138 kV, or up to 500 kV. Mariposa (4×LM6000PC) exports 13.8 kV → 230 kV over a 0.7-mile line to PG&E's Kelso substation. — course research note H3 §4.4 [course-synthesis]; Mariposa FDOC, BAAQMD, Nov 2010, p.11 [permit]
- **Medium-voltage switchgear class:** usually 5–38 kV. — course research note H3 §4.3 [general-practice]
- Full per-unit list: [data/electrical-equipment](../data/electrical-equipment.md#generator-voltage-and-speed-by-unit).

### Real power, reactive power and MVA

- **Real power (MW)** does the work; the turbine supplies it.
- **Reactive power (MVAr)** does no work but holds voltage up across the network; motors and transformers need it. The generator's field supplies or absorbs it.
- Raising field current makes the machine **over-excited**: it exports vars, lagging PF. Lowering it makes it **under-excited**: it absorbs vars, leading PF. — standard theory; no input source explains it beyond naming it [general-practice]
- **Apparent power (MVA)** is the vector sum: MVA² = MW² + MVAr² [general-practice]. The generator's stator current, and the heat it makes, limits MVA; the turbine limits MW.
- In practice the prime mover is designed for less real power than the generator can carry, because the generator always has to deliver some reactive power. — Wikipedia "Capability curve", accessed 11/2026 [independent]
- Brush nameplate check: 82.974 MVA × 0.85 ≈ 70.5 MW, with about 44 MVAr (43.7, derived) of reactive power on top. — Brush data sheet, 21 Jun 2011 [OEM-old]
- Worked example: 50 MVA at 0.85 PF delivers about 42.5 MW [illustrative]. 1,300 MVA at 0.85 is about 1,105 MW; at 0.80 about 1,040 MW (derived from Siemens SGen-3000W, 2021) [illustrative].
- **Islanded sites** have no grid to lean on: generators must supply all site reactive load (transformers, motors, UPS front ends). An under-sized MVA rating limits the real MW the site can draw. — course research note H3 §7.4 [general-practice]

### The capability curve (D-curve)

Drawn on MW vs MVAr axes (positive MVAr = exporting vars). Boundaries:

1. **Armature (stator) heating limit:** outer arc, a circle centred on the origin; stator current caps MVA. This equals rated MVA.
2. **Field heating limit** (top, over-excited): rotor winding current caps vars exported.
3. **Under-excited limit** (bottom, absorbing vars): with low field current, leakage flux heats the stator core ends. On cylindrical-rotor machines this end-core heating, not stator current, sets the boundary.
4. **Turbine limit:** a vertical line at the prime mover's maximum MW. It moves left on hot days as the turbine loses power.

Field and armature limits meet at the rated MVA and rated PF point. Wikipedia's illustration places PF ticks at 0.85 lagging and 0.95 leading. — Wikipedia "Capability curve", accessed 11/2026 [independent]; [general-practice]

- Design can widen the under-excited side: a Siemens magnetic end shield lets the SGen-3000W run at rated MVA down to 0.95 under-excited (leading) PF without overheating core ends. — Siemens SGen-3000W brochure, 2008, p.2 [OEM-old]

### Grid rules on reactive power

| Rule | Range | Where measured | Date | Source | Label |
|---|---|---|---|---|---|
| FERC pro forma LGIA (Order 2003) | 0.95 leading to 0.95 lagging at continuous rated output | Point of interconnection | Order 827 issued 16 Jun 2016 (later amendments not confirmed) | FERC Order No. 827, 155 FERC ¶ 61,277 | [gov] |
| FERC Order 827 extension to non-synchronous (wind, solar) | 0.95/0.95 dynamic | High side of generator substation | effective 21 Sep 2016 | FERC Order 827 | [gov] |
| CAISO, synchronous generators | 0.95 leading to 0.90 lagging at rated output | Generator terminals | 4 Oct 2019 | CAISO "Evaluation of Generator Reactive Capability" white paper | [gov] |
| CAISO capability-curve basis | curves at stated temperatures (example 25 °C and 50 °C, with 40 °C operating); most conservative curve used if no agreement | — | 4 Oct 2019 | CAISO white paper | [gov] |
| NERC MOD-025-2 | owners verify and report gross and net real and reactive capability (and synchronous condenser capability) | — | MOD-025-3 adopted Aug 2023 per search; status not confirmed | NERC standard | [gov] |

- The GSU absorbs vars, so PF at the generator terminals must be wider than the PF required at the high side. CAISO: generator PF is "typically ... less than or equal to 0.95 in order to meet the power factor requirement at the high side of the step-up transformer". — CAISO white paper, 4 Oct 2019 [gov]
- A NERC task force (2019) warns that staged tests can "severely" underestimate reactive capability if the unit never reaches its limits. — NERC PPMVTF white paper, 2019 (via search) [gov]
- Shortfalls are fixed by derating MW or adding capacitor banks or a STATCOM. — course research note H3 §7.4 [general-practice]

### Excitation and voltage control

- In large machines the rotor is an electromagnet fed with a small DC current. Permanent magnets are not used for the main field mainly because their strength cannot be adjusted (needed for voltage and var control). — wymhacks.com, Dec 2025 [unverified]; course review of that article [course-synthesis]
- **Brushless:** an exciter (a small generator on the same shaft, at the non-drive end) with rotating rectifiers, often with a PMG pilot. No brushes to maintain. Standard on package units: Titan 130 ("permanent magnet generator exciter"), S&S GTS-3200 ("brushless ... PMG"), LM6000 (brushless, per 2008 contract), LMS100 ("2 Pole, 3 Phase, Brushless Exciter"), SGen-100A-4P (brushless standard, optional PMG). — Solar ©2009 [OEM-old]; S&S ©2023 [OEM]; LM6000PD contract 2008 [OEM-old]; GE LMS100 fact sheet 10/2013 (decoded) [unverified]; Siemens SGen-100A-4P 2013 [OEM-old]
- **Static:** DC from a thyristor rectifier fed through slip rings and brushes. Faster response, but slip-ring and brush maintenance. More common on large frames: SGen-3000W has bolt-on static excitation (2021); SGen-1000A static or brushless (2012). — Siemens SGen-3000W 2021 p.3 [OEM]; SGen-1000A 2012 p.2–3 [OEM-old]
- **AVR** (automatic voltage regulator) adjusts exciter output to hold terminal voltage. The AVR model and settings matter for grid-code compliance. A **power system stabilizer (PSS)** is an LMS100 package option. — wymhacks.com Dec 2025 [unverified]; GE LMS100 fact sheet 10/2013 (decoded) [unverified]
- Brushes are among the most labour-intensive excitation parts and figure in a disproportionate share of personnel-safety issues. — EPRI steam turbine-generator research catalog, June 2017, p.110 [independent]
- Fairview 7HA: chipping brushes were cured by truing the collector rings and fitting a quick-change brush system with condition monitoring. — CCJ No. 81 (2025), p.73–74 [trade-press]. EPRI collected 45 best practices and 29 lessons learned on excitation upgrades. — EPRI catalog, June 2017, p.108–109 [independent]
- Brush data point: Brush BDAX excitation current at rated load 1,040 A at 213 V (sizes exciter and AVR). — Brush data sheet, 21 Jun 2011 [OEM-old]

### Synchronizing to the grid

- Before the breaker closes, generator voltage must match the grid in **magnitude, frequency and phase angle**. Phase rotation is checked once at commissioning. Operators use a synchroscope; modern plants use an automatic synchronizer plus a sync-check relay (device 25) as an independent second check. — SEL/Thompson, IEEE CPRE 2012 [independent]
- Synchroscope: pointer at 12 o'clock = in phase; clockwise rotation = generator fast; a synchroscope turning at 4 rpm = 0.067 Hz slip. — SEL/Thompson 2012 [independent]
- Automatic synchronizers pulse raise/lower signals to governor and exciter until inside the window, then issue a close command timed for the breaker's closing time. — SEL/Thompson 2012 [independent]
- **Limits:** generators "shall be designed to be fit for service without inspection or repair after synchronizing that is within the limits": ±10° closing angle; voltage 0 to +5% (generator equal or slightly higher, never lower); slip ±0.067 Hz. — IEEE PSRC WG J20, Apr 2024, citing IEEE C50.12/C50.13 [independent]; same limits in SEL/Thompson 2012
- In practice wider slip limits are used because prime-mover control is "not fine enough to reliably achieve a 0.067 Hz slip". A small positive slip (generator slightly fast) is preferred, so drive-train lash stays taken up forward and the unit does not trip on reverse power after closing. — SEL/Thompson 2012 [independent]
- **Bad synchronization:** the rotor is snapped into step with the grid, putting transient torque on shafts, couplings and gearboxes, with "instantaneous and/or cumulative fatigue damage". — SEL/Thompson 2012 [independent]
- At 180° out of phase the breaker sees 2 pu voltage. J20 worked example (X''d 0.20 pu, GSU 0.10 pu, system 0.033 pu) gives 6 pu current, more than the 5 pu of a three-phase terminal fault, which is the design bracing limit. Breakers may also fail to interrupt because the DC offset delays current zeros. — IEEE PSRC WG J20, Apr 2024 [independent]
- J20 reports "an increasing number of reported out-of-phase synchronizing events that have damaged generators and generator step-up transformers". One GSU had a phase-to-ground fault after a 180° event and was destroyed by a second. — IEEE PSRC WG J20, Apr 2024 [independent]
- Stator-winding view: a few degrees of error is harmless; at 120° maximum torque can slip couplings; at 180° maximum winding forces "almost certainly" destroy the stator. — C. Maughan in CCJ No. 53 (2Q 2017), p.41 [trade-press]
- Industry-wide abnormal events: inadvertent energization from standstill about every two years; core overfluxing needing partial lamination replacement about every three years; EPRI's guide covers 27 such events. — EPRI catalog, June 2017, p.41, p.223, p.228 [independent]
- Interconnection procedure example: CAISO notice a week and a day before first synchronization. — Pico CEC Staff Assessment, Mar 2003, p.359 [permit]

### Frequency control, inertia and island grids

- Swing equation: J·dω/dt = τm − τe. Inertia constant H = J·ω0²/(2·VA0), stored kinetic energy normalised to rating. Small-signal: dΔω/dt = (ΔPm − ΔPe)/(2H). — Raddum, MSc thesis (Umeå Univ., at Siemens Finspång), spring 2020, p.23–25 [independent]
- Inverter-connected renewables add little or no inertia, which makes grids, and island grids most of all, more sensitive. — Raddum 2020, p.11–12 [independent]
- **Isochronous** control holds frequency, but only one unit per island can do it. **Droop** (δ = Δf/ΔP) shares load; with equal droop, bigger machines take more. Speed-changer settings shift the droop line to restore nominal frequency. — Raddum 2020, p.27–29 [independent]
- All limiting controllers feed a minimum-value selector; in fast load changes the temperature controller can override the speed governor. — Raddum 2020, p.13, p.29–31 [independent]
- Case: a 400 MW CCGT (H = 8 s) vs 2×200 MW OCGTs (H = 4 s) take a +200 MW step; frequency dips to 49.18 vs 49.22 Hz, and the CCGT's exhaust-temperature controller cuts its output below the OCGTs' after 6.8 s. — Meegahapola case cited in Raddum 2020, p.13–14 [independent]
- Single shaft: more inertia, but when frequency drops its compressor slows, airflow falls, turbine outlet temperature rises and surge margin closes. Twin shaft: can "rush" (overspeed) on load loss but keeps its gas generator at its design point. — Raddum 2020, p.13, p.16 [independent]
- Simulated island load steps (Raddum 2020, p.43–47) [independent]:

| Case | SGT-800 (single shaft, 57 MWe, 6600 rpm) | SGT-750 (twin shaft, 39.8 MWe, 6100 rpm) |
|---|---|---|
| Load step accepted from 10 MW, all ambients | 40 MW (more than 0.7 Prated), dip to about 0.95 f0 | 20 MW (more than 0.5 Prated), dip 0.91 f0 at 30 °C |
| Cold day (−30 °C) | 50 MW, dip 0.96 f0 | 30 MW, dip 0.87 f0 |
| Trip of one of two units at 50% load | about 0.975 f0 | 0.919 f0 at ISO; 0.85 f0 at 30 °C, about 20 s recovery |
| Same, 3-unit case | about 0.992 f0 | about 0.97 f0 |
| Sensitivity κ = Δn/ΔP(pu) | 0.052 | 0.19 |
| Limits reached | TIT and TOT | gas-generator speed limit plus TIT |

  Brief over-temperature (under 10 s) is tolerated. A swing-equation toy model (H from 1 to 10, Tt from 1 to 5) shows more inertia reduces the dip with diminishing returns; the turbine time constant sets recovery time. — Raddum 2020, p.47–51, p.56 [independent]
- Fast fuel valves (under 60 ms) prevent overspeed in block off-load events on aeroderivatives. — NETL Gas Turbine Handbook ch. 1.1 (Soares), c. 2006, p.45–47 [gov]
- **Package island spec example:** S&S GTS-3200 holds frequency within ±4.5% transient for a 100% block load and ±0.3% steady state (ISO 8528-5). — S&S GTS-3200 spec sheet, ©2023 [OEM]
- **ISO 8528-5 class G3** (most industrial gensets): transient frequency −15%/+10% for gas engines (±7%/+10% diesel); voltage −15%/+20%; recovery ≤3 s frequency, ≤4 s voltage; load rejection tested as 100% in one step; higher-BMEP engines take smaller acceptance steps. — Kohler PST 143, undated, citing ISO 8528-5:2022 [OEM]. Data-center island duty in [concepts/data-center-power](data-center-power.md).

### Synchronous condenser mode

- A synchronous generator spinning with no prime-mover power can supply or absorb reactive power only: a synchronous condenser. With a clutch between turbine and generator, the generator stays synchronized with the turbine stopped. — course research note H3 §6.5 [general-practice]
- Siemens lists synchronous condensers as an SGen-100A-2P application for "transmission grid stabilization with a high amount of power infeed from renewable sources". — Siemens SGen-100A-2P brochure, c. 2016–18, p.4 [OEM-old]
- LMS100: synchronous condenser option (clutch), zero fuel, 8-min return to full real power. — GE Vernova catalog, 10/2025, p.56 [OEM]
- Real fleets (TVA LM6000s, Poplar Hill) are in [concepts/generators-switchgear-gsu](generators-switchgear-gsu.md#synchronous-condenser-duty).

## Figures

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Synchronous speed formula | N = 120 f / P | physics | 2012 | SEL/Thompson, IEEE CPRE | [independent] |
| 2-pole speed | 3,000 / 3,600 rpm | 50 / 60 Hz | 2012 | SEL/Thompson | [independent] |
| 4-pole speed | 1,500 / 1,800 rpm | 50 / 60 Hz | 2009 | Solar Titan 130 sheet | [OEM-old] |
| Wärtsilä 34SG speed | 750 / 720 rpm | 50 / 60 Hz, direct-coupled | 11/2026 | Wärtsilä 34SG page | [OEM] |
| Brush BDAX 72-290ER rating | 82.974 MVA, 70.528 MW, 0.850 PF, 13.80 kV, 60 Hz, 3,600 rev/min | 15.0 °C air inlet, IEEE C50.13 | 21 Jun 2011 | Brush data sheet (CAISO filing) | [OEM-old] |
| Brush reactive power at rating | ≈ 43.7 MVAr | derived: √(82.974² − 70.528²) | — | derived from Brush sheet | [illustrative] |
| GE generator rated PF | 0.8 (50 Hz) / 0.85 (60 Hz) | generator family rating | 10/2025 | GE Vernova catalog p.78 | [OEM] |
| FERC reactive range | 0.95 leading – 0.95 lagging | at POI | 2016 | FERC Order 827 | [gov] |
| CAISO reactive range | 0.95 leading – 0.90 lagging | at generator terminals | 2019 | CAISO white paper | [gov] |
| Sync closing angle | ±10° | IEEE C50.12/C50.13 | 04/2024 | IEEE PSRC WG J20 | [independent] |
| Sync voltage | 0 to +5% | relative to system | 04/2024 | IEEE PSRC WG J20 | [independent] |
| Sync slip | ±0.067 Hz (synchroscope at 4 rpm) | — | 04/2024; 2012 | IEEE PSRC J20; SEL/Thompson | [independent] |
| 180° out-of-phase current | 6 pu vs 5 pu bracing | J20 worked example: X''d 0.20, GSU 0.10, system 0.033 pu | 04/2024 | IEEE PSRC WG J20 | [independent] |
| Fault current | 5–10× rated (engines, turbines) vs ≈1.2–2× (inverters) | — | 10 Sep 2026 | SemiAnalysis | [analyst] |
| Island frequency hold | ±4.5% transient (100% block), ±0.3% steady | ISO 8528-5 | ©2023 | S&S GTS-3200 sheet | [OEM] |
| Inertia constant | H = 0.83 kW·s/kVA | Brush BDAX | 21 Jun 2011 | Brush data sheet | [OEM-old] |
| Generating-station voltage | ~11–25 kV (also "often 11,000V to 33,000V", inconsistent) | — | 12/2025 | wymhacks.com | [unverified] |

More per-unit figures: [data/electrical-equipment](../data/electrical-equipment.md).

## What it means for a deal

1. **Frequency first.** Read the generator's Hz and rpm and how the turbine reaches that speed (direct, geared, free power turbine). A 50 Hz direct-drive frame offered to a 60 Hz buyer is usually a dead end. See [concepts/frequency-conversion](frequency-conversion.md). — [course-synthesis]
2. **Match kV to the buyer's switchgear and GSU.** A 13.8 kV, 60 Hz machine fits US practice; an 11 or 11.5 kV unit needs a different GSU low-voltage winding or new switchgear. — [course-synthesis]
3. **Match MVA and PF to the grid rule or the island load.** A 0.95 PF generator or an undersized MVA can force a MW derate, capacitor banks or a STATCOM, or fail an interconnection. — course research note H3 §7.4 [course-synthesis]
4. **Dual-rated means two ratings.** Ask for both rating sheets (see frequency-conversion). — [course-synthesis]
5. **Electrical shocks damage mechanical parts.** Out-of-phase closings stress shafts, couplings, gearboxes, generators and GSUs. Ask for sync and trip history. — IEEE PSRC J20, 2024 [independent]
6. **Island buyers judge differently:** block-load response, frequency hold, fault current, reactive capacity, black start. Expect a battery, flywheel or synchronous condenser alongside. — course research note H5 §3–4 [course-synthesis]
7. **Measurement point:** ask "MW measured where (terminals, net of auxiliaries, GSU high side), at what ambient, at what PF?" See [concepts/generators-switchgear-gsu](generators-switchgear-gsu.md#where-the-megawatts-are-measured).

## Traps and red flags

- **MVA quoted as MW.** A "83 MVA" generator is a ~70 MW machine at 0.85 PF, not 83 MW. — [course-synthesis]
- **"Dual frequency" read as "same output at both".** Never true; output and MVA differ (LMS100 112.9 MW at 50 Hz vs 115.8 MW at 60 Hz). — GE Vernova LMS100 factsheet GEA35742, 09/2025 [OEM]
- **Slip claims.** Any statement that a synchronous generator runs "slightly below synchronous speed under load" signals a weak source. — course review of wymhacks.com, 12/2025 [course-synthesis]
- **Impossible frequencies.** CE Delft fact sheets list "Frequency 42 Hz" for Khan-class powerships: a data error (grids run at 50 or 60 Hz). Use as a spot-the-error check on any data sheet. — CE Delft floating powerplants report, July 2022, p.81–86 [independent; the value is an error]
- **PF printed at unity.** GE catalog gas-turbine ratings are at generator terminals at unity PF; plant ratings at 0.8 PF. A unity-PF MW figure overstates what the unit can deliver while meeting a grid var requirement. — GE 2017 Gas Power Systems catalog appendix note [OEM-old]
- **Out-of-phase event in the logs.** Red flag for generator, coupling, gearbox and GSU condition; needs the post-event inspection report. — IEEE PSRC J20, 2024 [independent]
- **Island seller citing grid-connected performance.** A unit that runs well on a stiff grid may not hold frequency on block loads in island mode. — Raddum 2020 [independent]; [course-synthesis]

## Questions to ask

1. Generator nameplate photo: MVA, MW, PF, kV, Hz, rpm, cooling, insulation class/rise, excitation type, rating temperature, standard (IEEE C50.13 or IEC 60034-3)?
2. How does the turbine reach generator speed (direct, gearbox ratio, free power turbine speed)?
3. Capability curve at the buyer's design ambient; does it meet 0.95 leading / 0.90 lagging (or the local rule) at full MW?
4. Exciter and AVR make and model; is a PSS fitted or available?
5. Synchronizer and sync-check relay make; any out-of-phase or failed-synchronization events, with dates and inspection reports?
6. For island duty: block-load test results, frequency and voltage recovery (ISO 8528-5 class), droop/isochronous settings, black-start capability?
7. Reactances (X''d), short-circuit ratio and inertia H, for the buyer's fault and stability studies?

## Conflicts and gaps

- **FERC vs CAISO PF rule:** 0.95/0.95 at POI (FERC, 2016) vs 0.95 leading / 0.90 lagging at terminals (CAISO, 2019). Both correct in context; the grid operator's rule governs. Later FERC amendments were not confirmed.
- **Generator voltage range in wymhacks:** "~11 kV to 25 kV" vs "often 11,000V to 33,000V" in the same article; Siemens tables show 6.3–27 kV. Trust Siemens.
- **"Large generators cannot use permanent magnets because they are too heavy" (wymhacks)** is oversimplified; adjustable field strength is the decisive reason.
- **IEEE C50.13 base/peak rating definitions** and rating-temperature basis: standard is paywalled; only IEC 60034-3 contents (base and peak capability tied to coolant temperature) were seen.
- **ISO 8528-5 G3 limits** come from a vendor (Kohler) summary, undated.
- No public source gives acceptance values for synchronizing equipment beyond the IEEE limits above.

## Sources

- Brush Electrical Machines, BDAX 72-290ER electrical data sheet, 21 Jun 2011, in PWPS supplemental comments to CAISO (reactive power) [OEM-old]
- SEL / M. J. Thompson, "Fundamentals and Advancements in Generator Synchronizing Systems", IEEE CPRE 2012 (SEL reprint 2019) [independent]
- IEEE PES PSRC Working Group J20, "Practices for Generator Synchronizing Systems", Apr 2024 [independent]
- FERC Order No. 827, 155 FERC ¶ 61,277, 16 Jun 2016 [gov]
- CAISO, "Evaluation of Generator Reactive Capability" white paper, 4 Oct 2019 [gov]
- NERC MOD-025-2; NERC PPMVTF white paper, 2019 [gov]
- Wikipedia, "Capability curve", accessed 11/2026 [independent]
- GE Vernova, "Gas Power Products and Services" catalog GEA35421, 10/2025 [OEM]
- GE Vernova, LMS100 Aeroderivative Package factsheet GEA35742, 09/2025 [OEM]; GE LMS100 (60 Hz) fact sheet GEA18632B, 10/2013, decoded [unverified]
- GE Vernova, TM2500 DLE brochure GEA31885B, 03/2025 [OEM]
- GE 2017 "Gas Power Systems" catalog GEA32624, 12/2016 [OEM-old]
- GE / Empresa Eléctrica Nueva Esperanza, LM6000PD-SPRINT DLE contract, SEC Exhibit 10.11, 26 Sep 2008 [OEM-old]
- Siemens SGen-100A-2P brochure (c. 2016–18), SGen-100A-4P (2013), SGen-1000A (2012, 2008), SGen-3000W (2008) [OEM-old]; Siemens Energy SGen-3000W fact sheet, 2021 [OEM]
- Solar Turbines, Titan 130 generator set data sheet, ©2009 [OEM-old]
- Stewart & Stevenson, GTS-3200 spec sheet, ©2023 [OEM]
- Wärtsilä 34SG gas engine page, downloaded 11/2026 [OEM]; Bergen 2022 booklet (index only) [unverified]
- Kohler PST 143 (ISO 8528-5:2022), undated [OEM]
- A. Raddum, "Transient Performance of Siemens SGT-750 and SGT-800", MSc thesis, Umeå University, spring 2020 [independent]
- NETL Gas Turbine Handbook ch. 1.1 (C. Soares), c. 2006 [gov]
- EPRI, "Descriptions of Past Research: Steam Turbines-Generators and Auxiliary Systems – 2017", June 2017 [independent]
- C. Maughan, stator-bar insulation article, COMBINED CYCLE Journal No. 53 (2Q 2017) [trade-press]
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026 [analyst]
- CE Delft, "Summary assessment of the status of floating powerplants", July 2022 [independent]
- Mariposa Energy Project FDOC, BAAQMD, Nov 2010 [permit]; Pico Power Project CEC Staff Assessment, Mar 2003 [permit]
- wymhacks.com, "Alternating Current (AC) Generation", updated 18 Dec 2025 [unverified]
- control.com forum thread on GT frequency change, undated [unverified]
