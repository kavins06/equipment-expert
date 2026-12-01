# Group A study notes: fundamentals, cycles, fuels, hydrogen, theses

Notes for the course designer. Citations use the form (file p.N). N is the PDF page marker in the converted text ("=== [page N] ==="), which is not always the printed page number. I paraphrase throughout; numbers are copied exactly from the sources. Anything I calculated myself is marked "[derived]".

Short file keys used below:
- **HB** = netl_handbook_1-1_simple_cycle.txt
- **NGGT** = osti_nggt_study.txt
- **UKERC** = ukerc_hydrogen_gt.txt
- **H2REV** = netl_h2_ng_review.txt
- **GEV** = gev_aero_fuel_flex_whitepaper.txt
- **KTH** = diva_FULLTEXT01.txt
- **SGT** = diva_FULLTEXT01_1.txt

---

## 1. Source inventory

| Key | Real title | Author / publisher | Year | Type | Relevance | Best for |
|---|---|---|---|---|---|---|
| HB | "Gas Turbines in Simple Cycle & Combined Cycle Applications" (chapter 1.1 of the NETL/DOE Gas Turbine Handbook). It is condensed from Soares, *Gas Turbines: A Handbook of Land, Sea and Air Applications* | Claire Soares, P.E., for NETL. The material comes from Butterworth-Heinemann books (HB p.1, p.74) | c. 2006 (cites Dec 2005 press releases and "2006" gas prices, HB p.61, p.69) | Handbook chapter, 74 pp | **High** for the basics. Some figures are dated | Hardware anatomy (modules, compressor and combustor types, stall and surge), history, a spec table for many 1990s–2000s frame machines, inlet cooling and fogging, residual-oil firing, MHI steam cooling, combined-cycle configurations, repowering, IGCC |
| NGGT | "Next Generation Gas Turbine (NGGT) Systems Study – Final Report" | GE Power Systems for US DOE/NETL (contract DE-AC26-00NT40846) | 5 Dec 2001 | Government contract report, 67 pp. Many values are redacted as "C" (confidential) | **Medium-low** | Historical context (the 2000–2001 "gas turbine bubble"), LM6000 vs 6FA benchmark data, the intercooling rationale, the trade-off between aeroderivatives, heavy-duty units and a hybrid, RAM metric definitions (IEEE 762), COE methodology, the combustion-dynamics "severity" concept |
| UKERC | "A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas" | John Davison (consultant) for the Energy Technologies Institute (ETI), distributed via the UKERC/ETI archive | Sept 2016 | Technical review plus a performance database, about 64 pp | **High**, probably the single best technical source in this group | Brayton overview, efficiency trends, part load, starts, ramp rates, minimum load, ambient rules of thumb, emissions control (DLN, dilution, SCR, CO catalyst), costs, and in-depth hydrogen combustion physics with quantitative performance tables. The appendix database of real machines is useful too |
| H2REV | "A Literature Review of Hydrogen and Natural Gas Turbines: Current State of the Art with Regard to Performance and NOx Control" | US DOE / NETL, DOE/NETL-2022/3812 | 12 Aug 2022 | White paper, about 27 pp | **Medium-high** | NOx formation mechanisms (thermal/Zeldovich, prompt/Fenimore/NNH, fuel), dilution vs SCR vs SNCR, an OEM-by-OEM hydrogen capability snapshot as of 2019–2022 |
| GEV | "Gas to Power: The Art of the Possible – The Fuel Flexibility of GE Vernova's Aeroderivative Gas Turbines" (GEA34108A/B) | J. Goldmeer, A. Sanz, M. Adhikari, A. Hundal / GE Vernova | 2024 (much of the text is unchanged from about 2018) | OEM marketing white paper, 20 pp | **Medium** | Fuel taxonomy and heating values, diffusion (SAC) vs lean-premixed (DLE) combustors, LNG, lean methane, sour gas, LPG, process gases, the vanadium limit for liquids, fuel blending, simple fuel-economics examples |
| KTH | "Modification of combined cycle power plant to reduce CO2 footprint" | I Wayan Sudiasa, MSc thesis, KTH (TRITA-ITM-EX 2023:577). Examiner/supervisor J. Jayasuriya | Approved 9 Oct 2023 | Master's thesis, 49 pp | **Medium**. Good worked example, but has errors (see §4) | A fully numbered 450 MW-class combined cycle (GT, dual-pressure HRSG, ST), an ASME PTC 4.4 mass/energy-balance walk-through, a counter-intuitive intercooling result, a hydrogen-blend CO2 calculation, LCOE structure |
| SGT | "Transient Performance of Siemens SGT-750 and SGT-800 – Modeling and Simulations of Industrial Gas Turbines on Island Grids" | Alexander Raddum, MSc thesis, Umeå University (Dept. of Applied Physics and Electronics), carried out at Siemens Industrial Turbomachinery AB, Finspång. It is not a KTH thesis | Spring 2020 | Master's thesis, about 62 pp | **High** for the transients/AC-generation part of the course | Clean Brayton equations, compressor maps, the swing equation and inertia constant H, droop vs isochronous governing, min-select control architecture, single- vs twin-shaft dynamic behaviour, island-grid load-step results, effects of hydrogen fuel on the fuel system |

---

## 2. Topics

### 2.1 What a gas turbine is: anatomy and machine families

**Concepts**
- A compressor, a combustor and a turbine on one or more shafts. Together they are the **gas generator**. A starter turns the rotor until the turbine can keep the compressor running by itself (HB p.1).
- **Power generation (direct drive):** the GT shaft is coupled to the generator directly or through a gearbox. A gearbox lets one design serve both 50 and 60 Hz and costs about 2% of turbine power (HB p.4). **Mechanical drive:** a free power turbine sits downstream of the gas generator on its own shaft (HB p.4–5).
- **Heavy-duty "frame" vs aeroderivative.** Frame units are built like steam turbines, with horizontally split casings that are opened for on-site maintenance. Aeroderivatives use a jet-engine core plus a power turbine, are lightweight, and are maintained by swapping the whole engine (UKERC p.10). HB adds that aero units are modular, so one module can be exchanged, while an industrial unit with a serious problem is likely to be "down" as a whole (HB p.12). NGGT gives the hybrid idea: keep the removable aero core, which can be swapped in under a week, and pair it with a rugged heavy-duty low-pressure compressor (NGGT p.28).
- **Shafts.** The largest frame units are single shaft, synchronous at 3000 rpm (50 Hz) or 3600 rpm (60 Hz). 50 Hz models are typically about 1.4–1.5× the output of their 60 Hz scaled siblings (UKERC p.10). Twin-shaft machines let the core run at its own speed, so one core can serve both frequencies, and they give better part-load behaviour (UKERC p.10; NGGT p.26–27).
- **Compressor types.** Axial compressors give a lower pressure rise per stage than centrifugal ones but much higher overall pressure ratio and flow, so large GTs use them. Centrifugal compressors are rugged and suit small engines (HB p.16–20). Multi-spool LP/HP arrangements put concentric shafts at different speeds (HB p.18).
- **Combustor types:** annular, can (multi-can), can-annular and silo (HB p.21–25). The **primary air** that mixes with fuel is about 25% of total air. In the primary zone the ratio is about 15 parts air to 1 part fuel by weight. The other 75% blankets and dilutes the hot gas (HB p.23). Crossfire tubes carry the flame from can to can during ignition (HB p.24).
- **Turbine:** nozzle guide vanes plus rotating blades, with impulse and reaction sections (HB p.26–28).
- **Size range:** from microturbines of about 50 kW (HB p.11) to the GE 9HA.02 at 519 MW simple cycle (UKERC p.61).

**Key numbers**
- An SGT-750 (twin shaft) has a 13-stage compressor, can burners, a 2-stage compressor turbine and a 2-stage power turbine. An SGT-800 (single shaft) has a 15-stage compressor, circumferential burners and a 3-stage turbine (SGT p.10–11).
- LM6000: 6 tons for 40 MW. A Frame 9F: about 400 tons for about 200 MW (HB p.35). This is a good visual contrast in power-to-weight.

**Subtle points**
- The letters F, G, H (and later J) denote firing-temperature "classes". HB calls them temperature ceilings that imply higher power (HB p.12).
- Model names change constantly with mergers. Examples: ABB GT10 became Alstom GT10, then Siemens SGT-600 (HB p.8, p.34). Alstom's power business went to GE, and the GT26 went to Ansaldo. Rolls-Royce's aero power business went to Siemens. Pratt & Whitney's went to MHI as PW Power Systems (UKERC p.27). Tell viewers to check model lineage before comparing data.

### 2.2 The Brayton cycle and basic thermodynamics

**Concepts**
- In the ideal cycle, isentropic compression (1–2) is followed by constant-pressure heat addition (2–3), isentropic expansion (3–4) and constant-pressure heat rejection (UKERC p.9; SGT p.16–17). Real GTs run an **open** cycle: air in, combustion inside, exhaust out. Closed and semi-closed variants exist (UKERC p.9). Real compression and expansion raise entropy, and some compressor air bypasses the combustor to cool the turbine. Both are departures from the ideal (UKERC p.9).
- HB shows the cycle on P-V and T-s diagrams and compares it with a reciprocating engine: a GT does all four processes continuously in separate components (HB p.3–4, Figs 5–6).

**Key equations (SGT p.17–19)**
- Cycle efficiency: η = [cp(T3–T4) – cp(T2–T1)] / cp(T3–T2).
- Isentropic relation: T2/T1 = π^((γ–1)/γ) = T3/T4.
- Ideal efficiency: **η = 1 – 1/π^((γ–1)/γ)**. It depends only on pressure ratio and gas properties.
- Specific work: **w/(cp·T1) = t·(1 – 1/π^((γ–1)/γ)) – (π^((γ–1)/γ) – 1)**, with t = T3/T1. Work depends on both the temperature ratio and the pressure ratio, so for each TIT there is a pressure ratio that maximises work. This is the link to "optimum pressure ratio rises with TIT" (UKERC p.12).
- Component isentropic efficiencies and polytropic efficiency (SGT p.18–19). Compressor isentropic efficiency falls as pressure ratio rises; turbine isentropic efficiency rises.
- Turbine power Pt = ṁ·cp·T0,in·ηt·(1 – π^((1–γ)/γ)). Compressor power Pc = ṁ·cp·T0,in/ηc·(π^((γ–1)/γ) – 1) (SGT p.19).

**Compressor work fraction**
- About 50% of total turbine power drives the compressor (HB p.35). UKERC says 50–70% (UKERC p.13). In the KTH model, compressor power is 303 MW against 635.7 MW gross turbine work, about 48% [derived] (KTH p.36).

**Misconceptions / subtle points**
- SGT's text calls γ "the pressure ratio of the gas". It is the heat-capacity ratio (SGT p.17). Correct this in any script that borrows the equations.
- The ideal formula suggests efficiency always rises with pressure ratio. Real machines have an optimum because of component losses, cooling flows, and, in a combined cycle, the need for hot exhaust. This is why the optimum pressure ratio is higher for simple cycle than for combined cycle (UKERC p.10).

### 2.3 What drives efficiency and output: TIT, pressure ratio, cooling, materials

**Concepts**
- Turbine inlet temperature (TIT) is the "ruling parameter". It is limited by hot-section metallurgy, and coatings help (HB p.35). Raising TIT pays off only if the extra cooling air does not cancel the gain. Enablers are higher-temperature alloys, thermal barrier coatings (TBCs), better cooling and CMCs (UKERC p.11, Fig. 2).
- Air spent on cooling costs efficiency (HB p.28). Steam cooling (MHI) is an alternative (HB p.28, p.41–45).
- The optimum pressure ratio rises with TIT: about 13 for a typical E-class unit and about 23 for H-class (UKERC p.12). Better compressor and turbine aerodynamics, aided by CFD, also contributed (UKERC p.11).
- Specific power (MW per kg/s) rises with TIT. The 9HA.02 has 2.35× the mass flow of a 1990s 9E and 1.65× the specific power, giving almost 4× the output (UKERC p.12).

**Key numbers**
- Rule of thumb: **+55 °C (100 °F) firing temperature gives +10–13% power and +2–4% efficiency** (HB p.35).
- MHPS history: the M701D (1984, TIT 1100 °C) had combined-cycle efficiency below 50%. J-class at 1600 °C exceeds 61% CC (UKERC p.11–12, Fig. 3).
- MHI table (c. 2004): M501DA at 1250 °C gave 34.9% SC and 51.4% CC. M501F at 1350 °C gave 35.3% / 52.8%. F3 at 1400 °C gave 37.0% / 57.1%. G at 1500 °C (steam-cooled combustor) gave 38.7% / 58.0%. G1 gave 39.1% / 58.4%. H (steam-cooled turbine and combustor) gave 60.0% CC (HB p.41, Table 5).
- Record: 63.62% at Joetsu Unit 1, Japan (8 Dec 2022), 572 MW, TIT 1650 °C, reported via Guinness (KTH p.14–15).
- Simple-cycle state of the art in 2016 was up to 42% (UKERC p.6). Examples: 9HA.02 at 42.7%, LMS100PB+ at 43.9% (UKERC p.60–61).
- Aeroderivatives have higher simple-cycle efficiency mainly because of higher pressure ratio (up to 42 vs 12–24 for frames). Their exhaust is cooler (about 450 °C vs about 630 °C), so their combined-cycle efficiency is usually lower (UKERC p.10, p.30).

**Subtle points**
- In the database, larger machines look more efficient partly because they are newer designs. Higher TIT is introduced in large frames first (UKERC p.29–30).
- MHI's later 701JAC and GE's 9HA use **air** cooling instead of the steam cooling of the 701J and the first GE H at Baglan Bay (2002). The reason is operating flexibility: less coupling between the GT and the steam cycle (UKERC p.12–13). This makes a good "engineering trade-off" story.

### 2.4 Ambient and site effects; inlet cooling and power augmentation

**Concepts**
- A GT "swallows" a roughly fixed volume of air. Hot, high-altitude or humid air weighs less, so less fuel can be burned and less power comes out. Humidity has a much smaller effect than temperature or altitude (HB p.19, p.51).
- Hot ambient also raises compressor work and lowers efficiency (UKERC p.28).

**Rules of thumb (UKERC p.28, citing GTW 2016)**
- Simple cycle: +10 °C means about –7% power and about –2.5% efficiency (relative, not percentage points). +100 m elevation means about –1.1% power and no change in efficiency.
- Combined cycle: +10 °C means about –4.5% power and about –0.9% efficiency. +100 m means about –1.2% power and less than –0.1% efficiency.
- Gross vs net: about 1.8% power and 0.6% (relative) efficiency (UKERC p.28).
- Degradation: about 2–3% from the new rating, up to 5% between overhauls, recoverable to within 1–1.5% after overhaul (UKERC p.28).
- ISO reference conditions are 15 °C, 1.013 bar and 60% RH, with efficiency on an LHV basis (UKERC p.27).

**Inlet cooling and water methods**
- **Evaporative cooler:** wetted media with a 1.5–3 mbar pressure drop. It needs a longer filter house and is either on or off (HB p.49).
- **Fogging:** nozzles at about 140 bar bring air to 90–95% RH with negligible pressure drop, so it is good for retrofit (HB p.49–50).
- **High fogging / wet compression:** droplets under 50 µm evaporate inside the compressor and act as intercooling. Capacity is about 1.2% of air mass flow for the GT24/26 (HB p.50–51). It needs a corrected TIT formula, or control can raise pulsations and CO (HB p.51). UKERC: wet compression injects 3–4 or more times the water of evaporative cooling (UKERC p.14).
- **Chillers** can cool below the wet bulb and need no injection water (UKERC p.14; HB p.48–49).
- Mechanisms of the power gain: denser air, reduced compressor work, more turbine mass flow (HB p.48).
- Water injection matters most in hot, dry, air-conditioning-peaking regions. It matters little where the peak is in winter, like the UK. Inlet spray on a Trent 60 has no effect below about 7 °C (UKERC p.14–15, Fig. 5).
- **Steam injection:** most GTs accept steam equal to about 5% of compressor air, giving about +17.5% power, limited by surge margin (UKERC p.16). The Siemens 501-KH5 (STIG) reaches 41.9% vs 30.6% without steam (UKERC p.16). The MHPS Smart AHAT (H-50) goes from 57 to 70 MW and from 37.8% to 45% (UKERC p.16). LM6000 SPRINT spray intercooling adds 10–40% power (NGGT p.23).

**Misconception:** inlet cooling is not "free efficiency". It is mainly about recovering hot-day output, and the effect depends on the model.

### 2.5 Compressor behaviour: stall, surge, IGVs and maps

**Concepts**
- Each blade is an airfoil. Too high an angle of attack causes flow separation and stall. A whole row stalling leads to **rotating stall**, then **surge**, where flow reverses (HB p.20). Inlet guide vanes (IGVs) and variable IGVs keep the incidence acceptable (HB p.20).
- The **compressor map** has a surge line, and the operating point must stay to its right (SGT p.19–20, Fig. 5). Surge margin SM = π_surge/π_working – 1 (SGT p.22–23). The non-dimensional groups ṁ√(RT)/(D²p) and ND/√(RT) are from Buckingham Pi (SGT p.20).
- Velocity triangles give W = ṁ·U·Ca·(tan β1 – tan β2). Closing variable guide vanes (VGVs) unloads the affected stage (SGT p.23, Fig. 7).
- Bleed valves protect the rear stages at low speed (SGT p.31).
- Turbine "swallowing capacity": the near-choked turbine keeps ṁ·√T/P roughly constant. Extra mass flow (diluent, steam) therefore raises turbine inlet pressure and pushes the compressor toward surge (UKERC p.25, p.42).

### 2.6 Combustors and emissions

**NOx formation (H2REV p.5–9)**
- Three routes. **Thermal NOx** (Zeldovich: N2 + O → NO + N; N + O2 → NO + O; N + OH → NO + H) is dominant at high temperature, roughly above 1500 °C, and depends strongly on temperature, residence time and O2 (H2REV p.7–8). **Prompt NOx** (Fenimore for hydrocarbons, NNH for hydrogen) forms early in fuel-rich zones (H2REV p.6–7). **Fuel NOx** comes from fuel-bound nitrogen, matters above about 0.3% N, and is negligible for natural gas and H2 (H2REV p.5).
- At equilibrium a typical F-class flame would hold about 820 ppmv NO at 15% O2. Real GT NO is far below equilibrium because of short residence time. CO is *above* equilibrium (about 2 ppmv), so limiting NOx and limiting CO pull the design in opposite directions (UKERC p.21).

**Diffusion vs lean premixed (DLN/DLE)**
- A diffusion flame burns near equivalence ratio 1, like a candle. It is very stable and tolerates a wide range of heating values, but makes more than 200 ppm NOx unless water or steam is injected (GEV p.4–5, Fig. 3).
- Lean premixed combustors mix fuel and air upstream of the flame. The flame is lean and cooler, can reach single-digit NOx, and needs no water, hence "dry". It is prone to **flashback and combustion dynamics** (GEV p.5).
- A DLN combustor uses a pilot diffusion flame at start-up and low load, then stages in premix fuel (UKERC p.21). Early GE DLN put about 83% of the fuel through lean premixed injectors and about 17% through a central tube (H2REV p.10, Exhibit 3-4).
- Turndown is usually limited by **CO**, which rises steeply at low load (UKERC p.6, p.21, p.26).
- Examples: the SGT-600 DLE (EV cone burners, 18 burners) is below 25 ppmv over 50–100% load (HB p.25). GE aero DLE reaches 15 ppm dry (GEV p.6). SGT-750 and SGT-800 are below 15 ppmvd (SGT p.10–11). The 6FA DLN-2 is at or below 25 ppm NOx and at or below 15 ppm CO (NGGT p.24).

**Combustion dynamics:** pressure oscillations driven by unsteady heat release, which can grow when heat release and pressure are within 90° of phase. Mechanisms are equivalence-ratio oscillations and vortex shedding (UKERC p.42). NGGT defined a design "severity parameter" from combustor pressure and heat release, and noted that higher pressure ratio and firing temperature roughly double the severity (NGGT p.43).

**Wet methods**
- Water or steam injection lowers flame temperature. Water injection costs simple-cycle efficiency: Trent WLE vs DLE 1.0–1.8 points, LM2500/LM6000 1.4–1.9 points, LMS100 0.6 points (UKERC p.21). Overall 0.5–2 points (UKERC p.6). GEV's LM2500 example: the SAC (water-injected) version makes about 1.5 MW more, but the DLE version has about 1.5 points more efficiency (GEV p.16).
- Siemens aeroderivatives running 100% H2 with WLE need about 20 t/h of demineralised water for about 25 ppm NOx (H2REV p.17).

**After-treatment**
- **SCR:** ammonia or urea over a V2O5/TiO2 catalyst removes 80–90% of NOx and reaches 1.5–5 ppm combined with DLN. The traditional window is 200–425 °C, which is easy inside an HRSG and harder in simple cycle. "Hot" zeolite catalysts work up to about 580 °C. Ammonia slip is about 5 ppm (UKERC p.22–23) or 2–10 ppm (H2REV p.13).
- **CO oxidation catalyst:** about 90% removal (UKERC p.23).
- **SNCR** does not suit GTs: exhaust is 900–1200 °F against the 1500–1950 °F SNCR needs, and NOx is too dilute (H2REV p.13).
- **SCONOx:** under 2.5 ppm and no ammonia, but costly and complex (UKERC p.23; H2REV p.13).
- **FGR/EGR:** recycling 30–50% of flue gas dilutes the flame and raises CO2 concentration for capture (H2REV p.11).

**Emission factors:** CO2 per GJ of input is 56,100 g for natural gas vs 94,600 g for coal (HB p.37, Table 4, World Bank 1994 data). Specific CO2: gas plant about 391 g/kWh vs coal 879 g/kWh (KTH p.10).

**Misconceptions**
- HB claims low NOx also means lower CO and CO2 (HB p.26). For CO this is generally wrong at low load. UKERC explains that lowering flame temperature raises CO (UKERC p.21).
- H2REV flags the misconception that thermal NOx always dominates. It is true for gaseous fuels without fuel-bound nitrogen, but not for solid fuels (H2REV p.5).

### 2.7 Cycle modifications and advanced cycles

- **Intercooling** cuts high-pressure compressor work and compressor discharge temperature, which allows a higher pressure ratio and colder cooling air (NGGT p.25–26; UKERC p.13, p.15). The GE LMS100 (PR 42.5) is the prominent intercooled power GT (UKERC p.15).
  - Trade-off: colder air into the combustor needs more fuel (UKERC p.13). KTH's simulation shows this clearly. Intercooling with LNG cold energy lowered combustor inlet air from 475.8 to 339.1 °C and raised net output from 443.61 to 480.75 MW, but efficiency **fell** from 56.34% to 53.79% because fuel rose from 15.78 to 17.91 kg/s (KTH p.36–37).
  - The intercooler's large stored air volume affects transients and overspeed on load loss (NGGT p.43).
- **Recuperation** uses exhaust heat to preheat compressor discharge air. It helps simple cycle and hurts combined cycle (UKERC p.17). Examples: Capstone 200 kW at 33%; Solar Mercury 50 at 4.6 MW, 38.5%, PR 10, 4–7 points above its non-recuperated siblings (UKERC p.17–18). The RR WR21 (intercooled-recuperated, about 25 MW, 42%) keeps its 50%-load efficiency equal to full load, and about 80% of it at 20% load (UKERC p.18–19).
- **Reheat / sequential combustion:** the GT24/GT26 is the only commercial example. PR 35 is about twice that of comparable single-combustor units (UKERC p.13). It has the best part-load efficiency, holding 93% of full-load efficiency at 50% load, and a 10% / 15% minimum load in SC / CC (UKERC p.31–32). HB lists GT24 at 187.7 MW / 36.9% and GT26 at 281 MW / 38.3%, both at PR 32 (HB p.7).
- **Humid air turbine (HAT/AHAT):** a saturator evaporates water at its partial pressure using low-grade heat (UKERC p.19). Heat rate is flat to 60% load and rises 35% at 20% load, vs 70% for a combined cycle (UKERC p.19). The Hitachi 40 MW demo (2013) claimed hot/cold starts of 30/60 min vs 60/180 for a CC, and a ramp of 8.3–10%/min vs 5% (UKERC p.20).
- **Steam cooling (MHI G/H):** about 5 MPa, up to about 600 °C. Closed-loop interlocks watch steam temperature, the steam-to-shell pressure difference (leak detection) and liner ΔP (HB p.42–43). Ilijan (Philippines) tested at 57.8% and 1285.7 MW net (HB p.44).
- **Oxy-fuel / NET Power** semi-closed CO2 cycles are mentioned only briefly (UKERC p.20).

### 2.8 Combined cycle fundamentals

**Concepts**
- A GT (Brayton topping cycle) feeds a heat recovery steam generator (HRSG), which drives a steam turbine (Rankine bottoming cycle) (HB p.56; KTH p.14).
- HRSGs use 2 or 3 pressure levels. Large modern units use 3 pressures with reheat (UKERC p.9). Duct firing adds flexibility but lowers power-only efficiency (UKERC p.9–10).
- Configurations: single-shaft (GT + ST + one generator) vs multi-shaft. Commonly 2 GTs per ST, sometimes up to 4 (HB p.56, p.60, Fig. 68). A 2+1 is slightly more efficient than a 1+1 because of the larger ST, and it can run at lower minimum load by shutting one GT (UKERC p.28).
- Bypass stacks or flapper valves let the GT run without the steam cycle, at the cost of leakage and maintenance (HB p.60; UKERC p.25).
- Phased construction: GTs first (1–2 years), HRSG and ST 6–12 months later (HB p.60). A CC takes 2–3 years vs 4–5 for a steam plant (HB p.61).
- Rough capacity split: in a CC about 2/3 of capacity is GT and 1/3 ST (NGGT p.14). KTH says the GT converts about 40% of the energy and the HRSG captures 60% (KTH p.14). That is an energy-flow simplification, not a power split.

**Key numbers**
- Efficiency trend: 58–60% "now typical" (HB p.60, c. 2006); 62% (UKERC p.6, 2016); 63.62% record (KTH p.15, 2022).
- Condenser pressure 0.034–0.051 bar for water cooling at ISO (UKERC p.28). 1 °C of cooling-water temperature changes condenser pressure by about 0.59 kPa (KTH p.15).
- Costs: per-kW costs level off above about 400 MW for CC (UKERC p.6). An F-class 2+1 (2011 basis) costs $685/kW total plant, of which the GT is $214/kW (UKERC p.36, Table 2). Fixed plus variable O&M is about $37–38 per kW per year (UKERC p.36).

**Worked example (KTH p.24, p.36):** a single GT plus dual-pressure HRSG.
- Inputs: air 634.5 kg/s at 25 °C; pressure ratio 22; TIT 1412 °C; fuel 15.78 kg/s (98% CH4, 2% C2H6) at LHV 49.9 MJ/kg, giving 787.42 MW heat input.
- Gas path: exhaust 642.8 °C into the HRSG, stack 106 °C.
- Steam side: HP steam 615 °C / 86 bar / 93 kg/s; LP 283 °C / 7 bar / 30 kg/s; ST output 61.3 (LP) + 63.33 (HP) MW.
- Result: net 443.61 MW at 56.34%, heat rate 6390 MJ/MWh.
- The PTC 4.4 balance gives stoichiometric air 274 kg/s and "balance" (excess) air 352 kg/s, out of 642.95 kg/s total (KTH p.33).
- This is a ready-made script example for showing that most GT air is not needed for combustion and serves as dilution and cooling.

**Repowering:** Peterhead went from 38% to 50–55% with NOx down 85% (HB p.36). Parallel repowering costs $300–500/kW with 1.5–2 months of downtime (HB p.67). Helsingborg's SGT-800 raised Västhamn from 64 to 126 MWe (HB p.56).

### 2.9 Part load, start-up, ramping, minimum load and cycling cost

**Part load mechanics (UKERC p.25)**
- First close the IGVs, and on some units the variable stators, to cut mass flow. Because ṁ√T/P is roughly constant, turbine inlet pressure and pressure ratio fall with the flow. At constant TIT the exhaust temperature rises. This is efficient-ish and helps the HRSG.
- When IGVs reach their limit, TIT must drop. That costs more efficiency, and in a CC the superheat can no longer be held.
- Twin-shaft or free-power-turbine machines can let the gas-generator speed fall at low load, which holds efficiency better (NGGT p.27, p.30; UKERC p.10).

**Part-load numbers**
- At 50% load: simple cycle keeps about 80% of full-load efficiency; combined cycle keeps about 90% (UKERC p.6, p.31).
- Examples from Table 1 (UKERC p.31): Solar Mars 100 keeps 67%; LMS100 keeps 84%; SGT-800 CC drops from 55.6% to 48.3% (87%); 9F CC keeps 89%; GT26 CC keeps 93%.

**Starts**
- Definitions: hot start after 8 h or less down; warm 8–48 h; cold more than about 48–120 h (UKERC p.29).
- Simple-cycle hot starts: 12–30 min for frames, 5–10 min for aeroderivatives (UKERC p.32). CC hot starts are now 30–70 min, roughly halved from early plants (UKERC p.6, p.32). Average UK CC cold start is about 215 min, 3.5× the hot start (UKERC p.32).
- Start-up techniques: hold points (low power, high CO), Benson once-through HRSGs, thinner drums, stack dampers, auxiliary steam (UKERC p.24, Fig. 11).
- Duty change: 1990s CC plants saw about 5 hot / 4 warm / 3 cold starts and 2 trips per year. Modern two-shift plants run about 4000 h/yr with about 200 hot and 50 cold starts (UKERC p.24).
- In 2001 the benchmark was LM6000 "fast start" (yes) vs 6FA (no). Targets were under 10 min for the aero and hybrid concepts and 30 min for heavy duty (NGGT p.24, p.32, p.35).

**Ramp rates (UKERC p.32)**
- Simple-cycle frames: 5–33%/min, mostly 7–15%/min. Combined cycles: 7–45%/min, typically about 10%/min. Aeroderivatives: 87–120%/min simple cycle, 62–88%/min combined cycle. LMS100: 44–46%/min.
- SGT quotes a generic 20%/min for GTs vs about 6%/min for steam plant (SGT p.8).

**Minimum load:** 30–50% for simple-cycle frames (some as high as 85%); 38–60% for frame-based CC; 19–42% for aero-based CC; GT26 at 10% / 15% (UKERC p.32).

**Cycling cost (UKERC p.37, Table 4):** a cold start costs about 1.5–3× a hot start. For capital-and-maintenance cost per MW of capacity, a hot start is $19 (aero), $32 (large frame SC) and $35 (CC); a cold start is $32, $103 and $79.

**HB maintenance factors**
- Residual or crude fuel ×3 and distillate ×1.5 relative to gas.
- Starting every fired hour instead of every 1000 hours ×3.
- Peaking at 110% rating ×3 (HB p.66).

### 2.10 Transients, frequency control and island grids (AC generation link)

**Synchronous machine basics (SGT p.23–25)**
- Electrical frequency f = p·n/120.
- Swing equation: J·dω/dt = τm – τe.
- Inertia constant H = J·ω0²/(2·VA0). It is the stored kinetic energy normalised to rating.
- Per-unit form: 2H·dω̃/dt = τ̃m – τ̃e. For small deviations: dΔω/dt = (ΔPm – ΔPe)/(2H).
- Inverter-connected renewables (PV, wind behind converters) add little or no inertia, which makes grids, and especially island grids, more sensitive (SGT p.11–12).

**Governing (SGT p.27–29)**
- **Isochronous** control holds frequency but only one unit per island can do it. **Droop** (δ = Δf/ΔP) shares load; with equal droop, bigger machines take more. Speed-changer settings shift the droop line to restore nominal frequency (Figs 11–12).
- All limiting controllers feed a **minimum-value selector** (Fig. 10). On the SGT-750 these are frequency/load, start, gas-generator speed, temperature, pressure ratio, load-loss detection and flame sustain. On the SGT-800 they include T52 (TIT), the temperature controller with VGVs, bleed and maximum load (SGT p.29–31).
- Literature: in fast load changes the temperature controller can override the speed governor. IGV actuator speed can limit response, and steam injection can help (SGT p.13).
- Meegahapola's case: a 400 MW CCGT (H = 8 s) vs 2×200 MW OCGTs (H = 4 s) take a +200 MW step. Frequency dips to 49.18 vs 49.22 Hz. The CCGT's exhaust-temperature controller then cut its output below the OCGTs' after 6.8 s (SGT p.13–14).

**Single vs twin shaft dynamics**
- A single shaft has more inertia, but when frequency drops its compressor slows, airflow falls, TOT rises and surge margin closes.
- A twin shaft can "rush" (overspeed) on load loss but keeps its gas generator at its design point (SGT p.13, p.16).

**Results (SGT p.43–47)**
- From 10 MW initial load the SGT-800 accepted 40 MW steps (more than 0.7 Prated) at all ambient temperatures, with frequency dipping to about 0.95 f0. At –30 °C it took 50 MW with a 0.96 f0 dip.
- The SGT-750 accepted 20 MW (more than 0.5 Prated) at all temperatures, with a 0.91 f0 dip at 30 °C, and 30 MW at –30 °C with a 0.87 f0 dip.
- Island trip of one of two units at 50% load: SGT-750 minimum 0.919 f0 at ISO, 0.85 f0 at 30 °C with about 20 s recovery. SGT-800 about 0.975 f0. In the 3-unit case: about 0.97 f0 (750) and 0.992 f0 (800) (SGT p.45).
- Empirical sensitivity κ = Δn/ΔP(pu) is 0.19 for the SGT-750 and 0.052 for the SGT-800 (SGT p.44). The author argues κ is proportional to H (SGT p.53).
- Limits: the SGT-750 hits its gas-generator speed limit plus TIT. The SGT-800 hits TIT and TOT. Brief over-temperature (under 10 s) is tolerated (SGT p.47–49, p.56).
- Swing-equation toy model (G(s) = 1/(1+Tt·s), H from 1 to 10, Tt from 1 to 5): more inertia reduces the dip with diminishing returns; the turbine time constant sets recovery time and oscillation (SGT p.50–51, Fig. 34).

**Machine data (SGT p.10–11)**
- SGT-750: 39.8 MWe, 40.3%, 6100 rpm, PR 24.3, 115.4 kg/s, 468 °C exhaust.
- SGT-800 (B5): 57 MWe, 40.1%, 6600 rpm, PR 21.6, 136.6 kg/s, 565 °C. It was originally the GTX100 at 45 MW, and later versions reach up to 62 MW.

**Fuel-valve stepper story (HB p.45–47).** Fast fuel valves (under 60 ms) prevent overspeed in block off-load events on aeroderivatives. This is a nice hardware complement to the control theory.

### 2.11 Fuels and fuel flexibility

**Gas fuel definitions**
- US EPA: natural gas has at least 70% methane. EU: no more than 20% inerts (GEV p.6).
- LNG is liquefied at –162 °C, takes under 1/600 of the gas volume, and is about 90% CH4. Global LNGs fall within ±5.1% of nominal modified Wobbe index (GEV p.6–7, Table 2).
- **Wobbe index** = heating value / √(specific gravity). Fuels with equal Wobbe give the same fuel-system pressure drop for the same energy (UKERC p.39; SGT p.22). The **modified Wobbe index** also divides by √(absolute fuel temperature) (GEV p.6).
- Wobbe tolerance varies by machine: E-class (6B.03, 9E) more than ±30%; F/HA ±15%; LM6000PF ±25% (UKERC p.39, Table 7).
- **Lean methane:** up to 60% CO2/N2, heating value 360–640 BTU/scf vs 911 for CH4 (GEV p.7). Two LM2500s in Argentina have run more than 200,000 h on 48–69% CO2 fuel (GEV p.12).
- **Sour gas:** more than 314 ppmv sulfur or 4 ppmv H2S. H2S above 100 ppm can kill within minutes, and exhaust must stay above the acid dew point (GEV p.7).
- **NGL, ethane, propane, LPG:** storable as liquids, but a vaporizer load is needed. Aeros run on anything from 100% propane to 100% butane (GEV p.7–8, p.11).
- **Process / low-BTU gases:** steel-mill gas is 100–190 BTU/scf, 80–90% below natural gas. It needs fuel compression to 12–30 bar, large passages and diffusion combustors (GEV p.8). Typical compositions of coke-oven gas, refinery off-gas, syngas and blast-furnace gas are in UKERC Table 5 (UKERC p.38).

**Liquid fuels**
- Distillate is the usual backup.
- Residual and crude oil need Na/K removal by water washing plus a Mg additive for vanadium. TIT is held below 900 °C (HB p.35), and blades are washed every 100–120 h (HB p.35, p.64).
- Shunde (China) case: TIT held at 990 °C because the Mg additive limit is 1105 °C. MgO hardens and V2O5 corrodes at 1120 °C. Water injection at 1.3× fuel flow adds 9–10 MW (HB p.40).
- Aeroderivatives cannot use any vanadium-bearing fuel: the spec limit is under 0.2 ppm V, and alkali is also under 0.2 ppm (GEV p.10).
- Biodiesel and ethanol work. Ethanol at Brazil 2010 matched natural-gas performance (GEV p.13–14). Alcohols cannot be water-washed (GEV p.13).
- Ash deposits can derate a unit by up to 15% (HB p.64).

**Blending / bi-fuel:** used for supply shortfalls, to bring an off-spec fuel into spec, or for cost (GEV p.14–15, Fig. 15).

**Economics**
- Fuel is 50–80% of the operating budget (GEV p.16). A $1/MMBtu saving on an LM2500 running 8000 h is about $2.1M per year (GEV p.16).
- Residual-oil savings at Shunde-type plants: $22M per year at 0.5 capacity factor (1995 dollars) (HB p.40–41).
- In the KTH LCOE, fuel is 76% (KTH p.39).

**Subtle point:** the Wobbe index ignores flame speed and chemistry. Reactive species such as H2 can need hardware changes even when Wobbe matches (UKERC p.39).

### 2.12 Hydrogen in gas turbines

**Properties (UKERC p.39, Table 6, at 18 bar, 420 °C air, 200 °C fuel)**

| Property | CH4 | H2 | CO |
|---|---|---|---|
| LHV, MJ/Nm³ | 35.91 | 10.78 | 12.63 |
| LHV, MJ/kg | 50.06 | 119.97 | 10.10 |
| Stoichiometric temperature, K | 2206 | 2376 | 2370 |
| Maximum laminar flame speed, cm/s | 54 | 770 | 2.7 |
| Autoignition delay at 1000 °C, s | 1×10⁻³ | 2×10⁻⁵ | 4×10⁻² |
| Flammability, vol% | 5–15 | 4–75 | 12.5–74 |
| Wobbe, MJ/m³ | 48.21 | 40.9 | 12.85 |

- H2REV gives HHV-type figures without labelling them: 141.86 vs 55.53 MJ/kg, and 10,050 vs 32,560 kJ/m³. It calls the idea that H2 is "superior" because of its high MJ/kg a misconception, since combustors are volume-limited (H2REV p.3).
- KTH: CH4 50 MJ/kg vs H2 119.78 MJ/kg; 32.44 vs 9.72 MJ/m³; maximum flame velocity 0.45 vs 2.82 m/s (KTH p.18).

**Key phenomena**
- **Flashback** happens when the turbulent flame speed exceeds the flow velocity, often in the boundary layer. It can also come from vortex breakdown in swirl flows even when flame speed is below flow speed. H2 makes flashback worse and blowout less likely (UKERC p.40; H2REV p.4–5). Laminar flame speed rises non-linearly with H2 fraction: there is little change until H2 dominates (UKERC p.40, Fig. 19). Flame speed roughly triples at a 70% blend (H2REV p.4). Raising velocity hurts pressure drop and stability on natural gas, which is the core conflict in designing a fuel-flexible burner (UKERC p.40–41; H2REV p.5).
- **Autoignition:** H2 has a much shorter delay. A well-designed premixer at typical inlet temperatures should still avoid it (UKERC p.41). Reheat (SEV) combustors in the GT26 are especially sensitive. Options are derating, dilution or new hardware. The GT26 accepts about 10% H2 on existing hardware (UKERC p.51).
- **Flame temperature and NOx:** H2's stoichiometric flame temperature is "about 150 K higher" (UKERC p.7). H2REV gives adiabatic 2254 °C vs 1963 °C (H2REV p.4). Uncontrolled H2 flames can make more than 8× the NOx of natural gas (H2REV p.9, p.22). In lean premix, NOx is not expected to change much up to about 35% H2 by volume (UKERC p.41). A 10% blend raises NOx about 4% (KTH p.18). The leaner blow-out limit with H2 could allow leaner, cooler operation (UKERC p.7, p.41).
- **Flammability:** the wide limits mean less flameout risk (UKERC p.41–42).
- **Instabilities:** H2 can help or hurt depending on geometry (UKERC p.42).

**System-level impacts**
- Diluents (N2, steam) raise turbine flow and pressure, which threatens surge margin. Fixes are closing IGVs (which loses turndown), adding compressor stages (the V94.2K), re-engineering the turbine nozzle area, or air extraction to an ASU (UKERC p.42–43).
- Steam dilution raises blade heat flux and needs a lower TIT. More H2O in the gas speeds TBC oxidation (UKERC p.43–44).
- Hazards: leaked H2 rises and collects in high spots; the flame is non-luminous; minimum ignition energy is very low (UKERC p.44).
- The flue gas has a higher water dew point, so condensation risk at the HRSG cold end rises (KTH p.18).

**Performance numbers**
- Grazzani (F-class designed for H2, combined cycle): premix with no diluent gives 58.47%. Diffusion with N2 to 2200 K gives 56.49% (–1.98 points). Diffusion with steam to 2200 K gives 55.76% (–2.71). Reaching under 20 ppm NOx needs N2:H2 of about 16:1 or steam:H2 of about 7.5:1 (UKERC p.45–46, Table 8).
- Chiesa (V94.3A): H2 with no diluent gives +0.75 points CC and +1.36 points SC vs natural gas. Steam dilution gives about –1 to –1.3 points; N2 gives 0 to –0.4 points. With constant airflow, pressure ratio rises from 17 to 18.5 (steam) or 19.7 (N2), and GT output rises by up to a third (UKERC p.47–48, Table 9).
- Simple cycle with steam to 2200 K gives about 42.5% vs 38.3% with N2, but the HRSG needed to make the steam slows starting (UKERC p.46).

**Capability snapshots (by date)**
- **2016:** diffusion combustors have run up to 95% H2. The GE 6B.03 takes up to 95% (DLN up to 30%), and Daesan (Korea) has run 85–97% since 1997. GE aero DLE is limited to 5%; SAC handles 35–85%. Siemens SGT-600/700/800 DLE ran stably at 30–40%, with 15% vol "accepted", and 100% H2 was shown at 10 MW load with NOx 60% higher. Solar Titan 130 DLN handles 65% H2 coke-oven gas in rig tests (UKERC p.49–52).
- **2019–2022:** MHI diffusion up to 100%, DLN about 30%, multi-cluster 100% (target 2024). GE DLN 2.6e on the 9HA up to 50%, DLN 2.6+ about 15%. Siemens DLE E/F/H up to 30%, aero WLE 15–100%, H2DeCarb 50–60%. Ansaldo FlameSheet retrofit up to 40%. Solar SoLoNOx 20%. MAN DLE 20%, diffusion 60%. Kawasaki micro-mix 100% (2020 demo) (H2REV p.14–21).
- **2023:** GE retrofit up to 35% for 6B/7E/9E; Ansaldo GT36 0–50% (KTH p.18).
- **2024:** GE aero DLE still 5%, SAC 35–85%. An LM5000 in Germany ran up to 50% H2 from 1986 (GEV p.11).
- Blend tiers (ETN): 0–10% needs no modification; 10–30% no substantial changes; up to 100% needs a broader refit (KTH p.18–19).

**Blending and CO2**
- In the KTH model, 5 vol% H2 changes CO2 from 43.70 to 43.28 kg/s and specific emissions from 354.64 to 351.23 g/kWh (KTH p.40, p.48). That is about a 1% cut.
- [derived] With UKERC's volumetric LHVs, 5 vol% H2 is only about 1.6% of fuel energy (0.05×10.78 / (0.05×10.78 + 0.95×35.91)). This is a key teaching point: **percent by volume is not percent of energy**.
- SGT showed that H2/NG mixes with Wobbe close to natural gas (25, 50 and 100% cases, Wobbe 51.2, 47.7 and 48.3 vs NG 53) behave like natural gas in load steps. The "75%" case, which was 82 wt% N2 with Wobbe 17.6, could not take large steps because of fuel-system and valve capacity. Raising fuel pressure 15% helped (SGT p.49–50, p.62).

### 2.13 Reliability, economics and market context (briefer)

**RAM definitions (IEEE 762, NGGT p.37–38)**
- Availability = available hours / period hours.
- Reliability = 1 – forced outage hours / period hours.
- FR/MFH = trips per million fired hours; MTBF = fired hours / trips.
- Starting reliability = successful starts / attempts.

**LCOE**
- KTH: LCOE = (CAPEX·FCF + FOM)/(MW·CF·8760) + VOM + HR·FC (+ CO2 transport/storage), with FCF = r(1+r)^T/((1+r)^T – 1) (KTH p.34–35).
- NGGT used a 20-year term, $4/MMBtu HHV and a 16% fixed charge rate (NGGT p.41).

**Capex**
- Simple-cycle FOB equipment ×2 gives the power island; ×1.1 more gives EPC (UKERC p.33). The scale exponent is about 0.75 (UKERC p.34).
- In New York studies, aeroderivative peaker plants cost about 50% more than frame plants (UKERC p.34).

**History.** NGGT records the 2001 "bubble": 490 GW announced and about 150 GW built or under construction (NGGT p.45). Customer CTQs ranked capital cost and fuel efficiency first, with RAM treated as an "entitlement" (NGGT p.22). Gas below about $4.50/MMBtu made coal unattractive (NGGT p.45). This works as a short historical aside, not core content.

### 2.14 History (optional opener)

- Holzwarth built units from 1908 to 1933. The first industrial GT ran in 1933 at Hamborn steelworks (HB p.13).
- BBC's Neuchâtel unit (1939, 4 MW) was the first utility GT, with a 23-stage axial compressor, a single can and a 7-stage turbine (HB p.15).
- Von Ohain's He 178 flew on 27 Aug 1939. Whittle patented in 1930, ran his engine in 1937 and flew in 1941 (HB p.14–15).
- Hastelloy (1929) allowed uncooled blades above 1800 °F (HB p.14).

---

## 3. Visuals worth recreating

| # | Source | What it shows | Why useful for animation |
|---|---|---|---|
| 1 | UKERC p.9 Fig. 1; SGT p.17 Fig. 4; HB p.3 Fig. 5 | Ideal Brayton T-s (and P-V) diagram | The core diagram of the course. Animate states 1→2→3→4, then "tilt" the lines to show real losses (SGT p.16) |
| 2 | HB p.4 Fig. 6 | GT vs reciprocating engine cycle comparison | Intuitive bridge for viewers who know car engines: continuous flow vs intermittent strokes |
| 3 | HB p.2 Fig. 2; p.16 Fig. 20 | Module schematic (fan, LPC, HPC, combustor, turbine, shafts) | Exploded-view animation of a gas generator; concentric spools |
| 4 | SGT p.16 Fig. 3 | Single-shaft vs twin-shaft schematics | Shows why twin shafts allow variable gas-generator speed and why single shafts slow with grid frequency |
| 5 | HB p.17 Fig. 21; p.20 text | Centrifugal compressor flow/pressure/velocity; airfoil stall to rotating stall to surge | Animate angle of attack and separation, then a surge flow reversal |
| 6 | SGT p.20 Fig. 5; p.21 Fig. 6 | Compressor map with surge line; turbine map | Show the operating point moving with load, IGV closure and diluent injection (link UKERC p.42) |
| 7 | SGT p.23 Fig. 7 | Velocity triangles | Explains what VGVs physically do to stage loading |
| 8 | HB p.21–23 Figs 25–29 | Combustor types, flame stabilisation and airflow pattern, liner cooling | Animated primary/secondary/dilution air paths (25%/75% split, HB p.23) |
| 9 | GEV p.5 Fig. 3 | Flame temperature vs equivalence ratio for diffusion vs premixed | The central NOx diagram: slide along the equivalence ratio and watch NOx and stability trade off |
| 10 | H2REV p.9 Exhibit 3-3; p.6 Exhibit 3-1 | NOx vs equivalence ratio (premix vs diffusion); NOx type vs temperature | Pair with #9 to teach thermal NOx |
| 11 | H2REV p.10 Exhibit 3-4 | Early GE DLN chamber (83%/17% fuel split, dilution zone) | Simple cutaway to animate staging |
| 12 | UKERC p.11 Fig. 2; p.12 Fig. 3 | TIT vs materials/coatings/cooling over time; MHPS TIT and CC efficiency vs year | Timeline animation of "hotter means more efficient" |
| 13 | HB p.41 Table 5 | MHI D→F→G→H: TIT, cooling type, SC/CC efficiency | Bar-race animation connecting TIT to efficiency |
| 14 | UKERC p.14 Fig. 4; HB p.19 Fig. 24; HB p.52 Fig. 62 | Output/heat rate/exhaust flow vs inlet temperature | Shows the hot-day derate; follow with inlet cooling |
| 15 | HB p.48–50 Figs 55–60 | Evaporative cooler, fogging and high-fogging arrangements | Duct cutaway with droplets evaporating before vs inside the compressor |
| 16 | UKERC p.15 Fig. 5 | Trent 60 inlet spray effect vs ambient (none below about 7 °C) | Counter-intuitive: cooling only helps when it's warm and dry |
| 17 | KTH p.16 Fig. 4 | Intercooling p-v and T-s diagrams with work-saving area | Animate the shaded area; then pair with KTH p.36 Table 21 to show the efficiency drop in a CC |
| 18 | UKERC p.17 Fig. 7; p.18 Figs 8–9; p.19 Fig. 10 | Recuperated GT, microturbine with recuperator, Mercury 50 layout, HAT cycle | Variant-cycle gallery |
| 19 | HB p.56–58 Figs 68–70; p.54 Figs 64–65; KTH p.14 Fig. 2; KTH p.23 Fig. 9 | Single- vs multi-shaft CC; single-shaft CC schematic; dual-pressure CC; energy flow; Aspen dual-pressure HRSG layout | Build the CC step by step: GT, then HRSG sections (economiser, evaporator, superheater), then ST and condenser. KTH Table 5 supplies real numbers to label the arrows |
| 20 | KTH p.37 Fig. 16 | T-s diagram for water showing the effect of condenser pressure | Explains why colder cooling water gives more LP turbine work |
| 21 | UKERC p.24 Fig. 11 | Conventional vs modern CC hot-start schedule | Timeline animation of hold points vs fast start |
| 22 | UKERC p.31 Fig. 14 and Table 1; UKERC p.29–30 Figs 12–13 | CC efficiency vs load; efficiency vs size scatter (frame/aero/steam-injected/recuperated) | Part-load curve animation; size-efficiency scatter |
| 23 | SGT p.25–26 Figs 8–9; p.51 Fig. 34 | Rotor angle and synchronous frame; frequency response vs inertia; swing-equation simulation varying H and Tt | Core AC-generation visual. Animate a frequency dip deepening as H falls |
| 24 | SGT p.27–29 Figs 10–12 | Min-select controller block diagram; isochronous vs droop; speed-changer shift | Control-room explainer; two machines sharing load on droop lines |
| 25 | SGT p.44 Figs 24–25; p.45 Fig. 26 | Max load steps vs ambient; frequency dip vs load-step fraction; trip-case frequency traces | Real data to show island-grid resilience |
| 26 | UKERC p.40 Fig. 19 | Laminar flame speed vs H2/CH4/CO composition (non-linear) | Key hydrogen visual: "the first 30% barely matters, the last 30% changes everything" |
| 27 | H2REV p.4 Exhibit 2-1 | Chemiluminescence of a natural gas flame vs an 80% H2 flame | Real images showing the less luminous H2 flame (a safety point) |
| 28 | UKERC p.39 Table 6 | H2 vs CH4 vs CO properties | Side-by-side animated property cards |
| 29 | UKERC p.45 Table 8 / p.47 Table 9 | Efficiency and NOx vs combustor/diluent strategy | Waterfall chart of efficiency penalties |
| 30 | H2REV p.14 Exhibit 4-1 | OEM H2 capability by combustor type | Capability matrix (date-stamp it as 2019) |
| 31 | GEV p.4 Fig. 1; p.3 Table 1 | Fuel map (H2 mass fraction vs specific energy); fuel heating-value classes | Fuel "universe" map for the fuels module |
| 32 | GEV p.8 Fig. 6; p.10 Fig. 8 | Gas processing and fractionation; crude distillation cuts | Where GT fuels come from |
| 33 | GEV p.15 Fig. 15 | Bi-fuel blending as natural-gas supply varies | Animated stacked-area fuel blend |
| 34 | HB p.42–43 Figs 50–52 | Steam-cooled blade-ring active clearance control; steam-cooling interlocks; F vs G combustor | Advanced cooling explainer |
| 35 | HB p.72 Fig. 84; p.71 Fig. 83 | IGCC integration options | Optional IGCC segment |

---

## 4. Conflicts, outdated or questionable claims

**Efficiency levels change with date: always date-stamp them**
- HB (c. 2006) says over 40% simple cycle and over 60% combined cycle are "now common values for most new gas turbine systems" (HB p.35). The same chapter says combined-cycle efficiency is "typically up to between 58% and 60%" (HB p.60). These are internally inconsistent, and the 60%+ claim was optimistic for 2006.
- Later sources: 62% CC in 2016 (UKERC p.6); 63.62% record in 2022 (KTH p.15). The forecast of "toward 65% by early 2020s" (UKERC p.6, p.12) was a 2016 vendor projection; treat it as such.

**Pressure ratios by class**
- HB says industrial GTs run about 16:1 and aeroderivatives about 30:1 (HB p.35). Yet HB's own table gives the GT24/GT26 32:1 (HB p.7).
- UKERC gives frames 12–24 (E about 13, H about 23) and the GT26 35 (UKERC p.10, p.12–13).
- Use UKERC's ranges, and present reheat machines as the exception.

**Outdated machine figures**
- HB says the Frame 9F is "only about 34 percent efficient" (HB p.35). The UKERC 2016 database lists the 9F.03–9F.06 at 37.8–41.1% (UKERC p.61). HB's figure reflects an early-1990s 9F, or is simply low.
- The LM6000 is quoted at 40% (HB p.35), 41.2% (NGGT p.24, 2001) and 40.1–42% depending on variant (UKERC p.60). Explain that variants differ (PC/PG/PF, water injection vs DLE).
- SGT-750 / SGT-800 ratings: 38.15 MW / 40.2% and 53 MW / 39% (UKERC p.62, 2016) vs 39.8 MW / 40.3% and 57 MW / 40.1% (SGT p.10–11, 2020). These are product uprates (SGT-800 versions reach up to 62 MW), not errors.

**Compressor work share:** "about 50%" (HB p.35) vs "50–70%" (UKERC p.13). They are compatible but should be quoted together. KTH's model gives about 48% [derived] (KTH p.36).

**Plain errors in sources (do not reuse)**
- HB says "Flame temperatures in excess of 3600° F (roughly 200 degrees C)" (HB p.23). 3600 °F is about 1980 °C.
- HB says low NOx implies lower CO (HB p.26). This contradicts the NOx–CO trade-off and the CO-limited turndown described in UKERC (UKERC p.21, p.26).
- UKERC says "the Wobbe index of H2 is 18% higher than that of CH4" (UKERC p.39), but its own table shows H2 at 40.9 vs CH4 at 48.21. CH4 is about 18% higher. The sentence is reversed.
- KTH says hydrogen needs "more than 2.4 times hydrogen mass flow" for the same energy as methane (KTH p.18). This is reversed: H2 has about 2.4× the energy per kg, so it needs about 0.42× the mass.
- KTH's abstract says hydrogen blending gives the lowest LCOE (KTH p.2), but its results and conclusion show the baseline is lowest (46.35 vs 46.97 USD/MWh) (KTH p.41, p.49).
- KTH's generator efficiency is 90% in the text (KTH p.34) vs 0.97 in the appendix (KTH p.48). Operating hours are 95% / 8332 h (KTH p.35) vs 90% / 8322 h (KTH p.48). Condenser pressure is quoted as 0.278 bar in the text vs 0.287 bar in the table (KTH p.36). The thesis also says "total compressor power reduces to 369.5 MW" when 369.5 MW is net GT work and compressor power is 270.8 MW (KTH p.36–37).
- KTH's baseline condenser pressure of 0.3 bar (KTH p.24) is far above the typical 0.034–0.051 bar (UKERC p.28). The steam-cycle numbers are therefore not representative of real plants.
- KTH's carbon-capture scenario cuts specific CO2 only about 1% (354.64 to 351.32 g/kWh) with no efficiency penalty (KTH p.40, p.48). That is implausible for amine capture, which normally captures most of the CO2 and needs substantial reboiler steam. Do not cite it as representative of CCS.
- GEV gives the chemical formulas of ethane, propane and butane as C2H8, C3H10 and C4H12 (GEV p.13). The correct formulas are C2H6, C3H8 and C4H10. GEV also labels NOx as "Nitrous oxide" (GEV p.14).
- SGT calls γ the "pressure ratio of the gas" (SGT p.17). It reports a "–15 °C" case although the cases are –30, 15 and 30 °C (SGT p.43). Its "75% H2" fuel is mostly N2 by weight (SGT p.62), so the "H2 performance" conclusion for that case is really about a low-Wobbe inert-laden fuel.
- H2REV says Kawasaki was the first to verify 100% H2 with DLN combustion, then says the same test used water injection to reach about 50 ppm NOx (H2REV p.21). These are contradictory and probably conflate two demonstrations. Verify before scripting.

**Hydrogen properties differ by basis and source**
- Heating value: H2REV quotes 141.86 vs 55.53 MJ/kg (HHV, not labelled) (H2REV p.3). UKERC uses LHV 119.97 vs 50.06 (UKERC p.39) and KTH 119.78 vs 50 (KTH p.18). The course should state LHV, the GT convention (UKERC p.27).
- Flame temperature gap: about 150 K in the summary but 170 K in the table (2376 vs 2206 K stoichiometric at 420 °C air) (UKERC p.7, p.39). H2REV gives adiabatic 2254 vs 1963 °C, about 290 K (H2REV p.4). The difference depends on conditions and definitions. Use one consistent source and state the conditions.
- Flame speed: 770 vs 54 cm/s maximum laminar (UKERC p.39); "~3 m/s vs ~0.3 m/s" (H2REV p.4); 2.82 vs 0.45 m/s (KTH p.18). All agree on roughly an order of magnitude, but the numbers differ.
- Autoignition: KTH gives autoignition *temperature* (CH4 539 °C, H2 585 °C, KTH p.18), while UKERC gives the much shorter H2 autoignition *delay time* (UKERC p.39). These are different properties; a script could misleadingly imply H2 is "harder to autoignite".

**NOx impact of H2 depends on context**
- Up to 8× more NOx for uncontrolled flames (H2REV p.9, p.22).
- Little change up to about 35% H2 in lean premix (UKERC p.41).
- +4% NOx at a 10% blend (KTH p.18).
- These are not contradictions but must be framed by combustor type.

**H2 capability is a moving target**
- GE aeroderivative DLE is stuck at 5% across UKERC 2016 (p.50), H2REV 2022 (p.14) and GEV 2024 (p.11). Either it is genuinely unchanged or the 2024 paper reuses old text. GEV still has 2018-dated statements like "commercial operation expected later in 2018" and "as of November 2018" (GEV p.11, p.16).
- H2REV's conclusion that aeroderivatives are "leading the pack" with 100% H2 (H2REV p.22) relies on diffusion/WLE combustors with heavy water use (about 20 t/h, H2REV p.17), not dry low-NOx.
- Forward-looking dates need checking against 2026 reality before scripting: MHI 100% by 2025 and multi-cluster by 2024; Siemens first 100% DLE by 2023; majority of OEMs at 100% by about 2030; EUTurbines fleet by 2030 (H2REV p.17–19, p.22; KTH p.18).
- H2REV's statement that "DLN 2.6e has operated for more than 70 million hours" (H2REV p.15) looks like a fleet figure for the broader DLN 2.6 family, not the 2.6e alone. Treat it as questionable.

**OEM landscape**
- HB uses Alstom, Siemens Westinghouse and ABB names (c. 2006).
- UKERC (2016) records GE acquiring Alstom, the GT26 going to Ansaldo, and Siemens acquiring RR aero and Dresser-Rand (UKERC p.27).
- H2REV (2022) notes the Baker Hughes spin-off and MHI/MHPS (H2REV p.18, p.21).
- GE's gas business is now "GE Vernova" (GEV 2024), and Siemens' is Siemens Energy (H2REV p.16).
- The course should use current names and mention lineage.

**Dated market analysis.** NGGT's 2001 forecasts include a 2008–2009 demand restart, 14 GW/yr of load growth and an NGGT product around 2010. The study also concluded that a mid-size advanced GT would not find a displacement market (NGGT p.12–13, p.45). Use these only as history.

**Start/ramp numbers are definition-sensitive.** Quoted start times may be "conventional" or "fast/peaking" (UKERC p.29). Generic GT ramp rates (20%/min, SGT p.8) differ from UKERC's range (frame 7–15%/min typical, aero up to 120%/min, UKERC p.32). Always say which machine class is meant.

**HB emission-factor table** is 1994 World Bank data (HB p.37). It is fine for relative comparison, not for current values.

---

## 5. Suggested learning sequence and depth

The order is fundamentals first, then the machine, then cycles, then operation, then fuels and hydrogen. Minutes are what the material in this group can support well with animated visuals. Other groups' sources may add depth (for example generators and HRSG detail).

| # | Module / episode | Main sources | Est. minutes |
|---|---|---|---|
| 1 | Why gas turbines: history in 3 minutes, power-to-weight, frame vs aero, where they are used | HB p.1–15; UKERC p.10 | 10–12 |
| 2 | Anatomy: inlet, compressor (axial/centrifugal, spools), combustor types, turbine, exhaust, bearings, cooling | HB p.16–30; SGT p.10–11 | 15–20 |
| 3 | Brayton cycle: ideal T-s, efficiency and specific-work equations, real losses, compressor work share | UKERC p.9; SGT p.16–19; KTH p.36 | 15–18 |
| 4 | What sets efficiency and output: TIT, pressure ratio optimum, cooling, materials, class letters, rule of thumb | HB p.35, p.41; UKERC p.11–13 | 12–15 |
| 5 | Compressor behaviour: stall, surge, maps, IGVs/VGVs, swallowing capacity | HB p.20; SGT p.19–23; UKERC p.25, p.42 | 10–12 |
| 6 | Ambient effects and power augmentation: derates, evaporative/fog/wet compression, chillers, steam/water injection, STIG | HB p.47–53; UKERC p.13–16, p.27–28 | 12–15 |
| 7 | Combustion and emissions: NOx chemistry, diffusion vs DLN, staging and pilots, dynamics, CO and turndown, wet injection, SCR/CO catalysts | H2REV p.5–13; UKERC p.20–23; GEV p.4–6; HB p.25–26 | 18–22 |
| 8 | Advanced cycles: intercooling (with KTH counter-example), recuperation, reheat GT24/26, HAT, steam cooling | NGGT p.25–29; UKERC p.13–20; HB p.41–45; KTH p.36 | 12–15 |
| 9 | Combined cycle: HRSG pressure levels, configurations, worked 450 MW example, condenser effects, bypass, repowering, costs | HB p.56–68; UKERC p.9–10, p.28, p.35–36; KTH p.14–40 | 20–25 |
| 10 | Flexible operation: part-load mechanics, start types and schedules, ramp rates, minimum load, cycling costs | UKERC p.24–26, p.29–37; HB p.66 | 15–18 |
| 11 | Grid dynamics and control: swing equation, inertia, droop/isochronous, min-select governors, single- vs twin-shaft response, island-grid case study | SGT p.11–14, p.23–51 | 20–25 |
| 12 | Fuels and fuel flexibility: Wobbe/MWI, LNG, lean/sour gas, NGL/LPG, low-BTU gases, liquids and vanadium, residual-oil case, blending, economics | GEV p.3–17; HB p.35–41, p.64–66; UKERC p.37–39 | 15–20 |
| 13 | Hydrogen I, physics: properties, flame speed and flashback, autoignition, flame temperature and NOx, flammability, dynamics, hazards | UKERC p.38–44; H2REV p.3–9; KTH p.18 | 15–18 |
| 14 | Hydrogen II, engineering and status: diluents and matching, heat transfer and materials, performance penalties, OEM capability timeline, blending tiers, vol% vs energy%, H2 in transients | UKERC p.42–52; H2REV p.14–22; GEV p.11–12; KTH p.37–40; SGT p.49–50 | 15–20 |
| 15 | (Optional) Economics and RAM: LCOE structure, capex scaling, RAM definitions, historical market cycles | NGGT p.37–45; UKERC p.32–37; KTH p.19–21, p.34 | 8–10 |

**Total:** about 230–285 minutes, roughly 4 to 4.75 hours, of well-supported video from this group alone.

Module 3 → 4 → 9 is the essential spine. Modules 11 and 13–14 are where this group's sources are distinctive: transients plus island grids, and quantitative hydrogen data.

**Production notes**
- Date-stamp every efficiency figure and every hydrogen-capability figure on screen.
- Use LHV and ISO conditions consistently and say so on screen.
- Do not reuse KTH's CCS result or steam-cycle pressures as "typical". Use KTH mainly for its GT-side mass/energy balance and the intercooling paradox.
