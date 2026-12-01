# Study Notes B: Combustion, Emissions and Emission Control

Prepared for course design (gas turbines, combined cycles, AC power generation). These notes summarize and cite five source files; they are not course script.

## Citation conventions

| Key | File | Page convention |
|---|---|---|
| **EPA** | `epa_ap42_3-1_gas_turbines.txt` | `p.N` = text page marker N = printed page 3.1-N |
| **BC** | `bc_turbine_emissions.txt` | `p.N` = text page marker N (printed page number is N-1, e.g. marker p.18 = printed page 17) |
| **PI** | `scribd_sac_and_dle.txt` | `p.N` = page marker = printed "Page N of 29" |
| **MAZ** | `scribd_dle_vs_sac_cases.txt` | `p.1`–`p.2` page markers |
| **WIKI** | `wiki_dry_low_emission.txt` | no page markers; cited by section name |

**Filename warning:** the two Scribd file names do not match their content. `scribd_sac_and_dle.txt` is the 29-page Oil & Gas UK / PI Ltd technical note on offshore DLE versus SAC, which is the substantive one. `scribd_dle_vs_sac_cases.txt` is a 2-page Q&A handout from mazecs.com.

Unit shorthand: ppmvd = parts per million by volume, dry. All concentrations quoted for turbines are normally "corrected to 15% O2, dry" unless stated otherwise.

---

## 1. Source inventory

### 1.1 EPA: AP-42 Section 3.1 "Stationary Gas Turbines"
- **Publisher / author:** US Environmental Protection Agency, *Compilation of Air Pollutant Emission Factors (AP-42)*, Fifth Edition, Chapter 3 "Stationary Internal Combustion Sources". Background work by Alpha-Gamma Technologies (EPA p.20, ref 16).
- **Date:** April 2000 (Supplement F; the footer reads "4/00"). The update history goes back to the January 1995 Fifth Edition (EPA p.8–9).
- **Type:** Regulatory and technical reference: process description, pollutant formation, control technologies, and emission factor tables (20 pages).
- **Relevance:** **High.** This is the most authoritative and systematic source in the group.
- **Best for:** the three NOx formation mechanisms (thermal, prompt, fuel); how CO, VOC and HAP formation depends on load; diffusion versus lean-premix combustion; water/steam injection, dry controls (lean/lean and rich/lean staging), SCR, CO oxidation catalysts, SCONOX and XONON; the emission factor tables in lb/MMBtu and how to use them; effects of ambient conditions. It also gives handy context on the plant cycles (simple, regenerative, cogeneration and combined) with efficiency ranges.
- **Caveats:** It is 26 years old. The factors cover high-load operation only (80% load or more). It contains a few wording errors (see Section 4).

### 1.2 BC: "Regulatory Overview of Natural Gas Fuelled Turbine Emissions – Final Report"
- **Publisher / author:** SNC-Lavalin Inc. (internal ref. 511885), prepared for the British Columbia Ministry of Environment.
- **Date:** 31 March 2013.
- **Type:** Consultant regulatory review, 71 pages. It covers the technology, a review of regulations in BC, Alberta, Ontario, Australia, US EPA, California and the EU, a scenario analysis for driving an LNG plant, a life-cycle cost/CO2 comparison, and recommended limits. Appendices hold vendor emission data tables.
- **Relevance:** **High** for regulations, limits, costs and real vendor numbers. **Medium** for combustion science, where it is less rigorous than EPA.
- **Best for:** the timeline of achievable NOx (1970s, 1980s, present); the control-technology cost table ($/ton and ¢/kWh by turbine size class); a comparison of NOx limits across jurisdictions (Table 4, Figure 2); California BACT permit examples (2–2.5 ppm with SCR); SCR temperature windows (conventional and high-temperature); SCONOx; CEMS versus PEMS monitoring; vendor tables comparing SAC and DLE, and DLE and WLE, emissions model by model (Appendix A); and the ppm to mg/m3 conversion.
- **Caveats:** It says "Selective **Control** Reduction" throughout instead of selective catalytic reduction. Some EU numbers look doubtful. It contains internal inconsistencies and is dated 2013 (see Section 4).

### 1.3 PI: "Offshore Gas Turbines and Dry Low NOx Burners – An analysis of the Performance Improvements (PI) Limited Database"
- **Publisher / author:** Performance Improvements (PI) Ltd for Oil & Gas UK (© UK Oil and Gas Industry Association, 2015). Technical Note ENV002 Rev01.
- **Date:** Rev 0 October 2014; Rev 1 February 2015.
- **Type:** Industry technical note (29 pages; the Appendix pages are figures with no extractable text). It is an advocacy document: its stated purpose is to support the position that DLE is **not** Best Available Technique for existing UK offshore turbines (PI p.4–5).
- **Relevance:** **High** for operational reality: part-load behaviour, CO blow-up at low load, fuel-gas variability, reliability, maintenance, and the "emissions window" concept. Its data are field measurements on 192 offshore turbines.
- **Best for:** the NOx/CO "window" versus flame temperature; the SoLoNOx operating range (60–100% load on gas); DLE NOx and CO versus load curves; SAC versus DLE emission profiles; why offshore N+1 operation keeps load low; DLE operational problems (rumble, flameout, fuel mapping, overhaul cost).
- **Caveats:** Its framing is biased and the sample of DLE units is small (6 units). There are internal numeric inconsistencies (Section 4). Figures 2–7 are referenced, but only their captions survive in the text.

### 1.4 WIKI: Wikipedia, "Dry low emission"
- **Publisher:** Wikipedia (CC BY-SA). The page was last edited 18 November 2026 (revision oldid 1386410775).
- **Type:** Encyclopedia article. Its older parts draw on Norwegian offshore sources (2005–2014); newer sections cite Faqih et al. 2022/2023, an ERG/EPA memo from 2022, and Vickers et al. 1998 (ASME 98-GT-310).
- **Relevance:** **Medium.** It gives a good overview and is the only source covering DLE failure modes (lean blowout, flashback, auto-ignition, thermoacoustics) and multi-annular aeroderivative designs (LM1600/LM2500/LM6000). The text quality is uneven and it has internal contradictions and errors.
- **Best for:** the comparison table (diffusion, WLE, DLE, DLE+SCR); the explanation of the DLE operability boundaries; history milestones (42 ppm, 25 ppm, 9 ppm, below 2.5 ppm); the SAC single ring versus DLE double/triple ring geometry.
- **Caveats:** It should not be cited on its own for numbers. See Section 4.

### 1.5 MAZ: "What is better for GE gas turbines? Dry Low Emission type? Or Single annular combustor type?"
- **Publisher:** www.mazecs.com (company footer). No date or author.
- **Type:** Two-page marketing/FAQ handout written in generic Q&A style. It includes a short water-injection note.
- **Relevance:** **Low.** Its claims are generic and some are questionable. The only concrete numbers are the water-injection NOx levels: 25 ppm on gas and 42 ppm on liquid fuel (MAZ p.2).
- **Best for:** a simple pros/cons framing (DLE: lower NOx but more complex; SAC: simpler, cheaper, needs other controls to meet strict limits). It also offers a "common perceptions" foil.

---

## 2. Topics

### 2.1 Gas turbine combustion context: what the combustor must do

**Concepts**
- A gas turbine has three parts: compressor, combustor and power turbine. Air is compressed up to about 30 times ambient pressure, fuel is burned, and hot gas is diluted with more compressor air before it enters the turbine at up to 2600 °F (EPA p.1). More than 50% of the shaft power goes to driving the compressor itself (EPA p.1).
- The machine runs with high **overall** excess air because dilution air is the way turbine inlet temperature is held below material limits (EPA p.3). This is the key to the emissions story. The overall mixture is very lean, but in a diffusion flame the *local* flame zone burns near stoichiometric, which makes it hot and produces NOx.
- Combustor geometries:
  - **Annular:** a single continuous "doughnut" chamber.
  - **Can-annular:** several cans arranged in a ring.
  - **Silo:** one or more large external chambers on frame machines.
  - Annular and can-annular designs derive from aircraft engines and suit smaller units; silos suit larger units (EPA p.1).
  - PI adds that annular combustors give uniform exit temperature, the lowest pressure drop, shorter and lighter construction, and simplicity. The older "cannular" type had separate combustion zones (PI p.10).
- Stoichiometry: the perfect-combustion equation is CxHy + (x + y/4) O2 → x CO2 + (y/2) H2O. For methane this is CH4 + 2O2 → CO2 + 2H2O (BC p.15). BC also shows a schematic "non-stoichiometric" equation with CO, NO and NO2 among the products, to illustrate incomplete combustion and NOx (BC p.16).

**Key numbers**
- Unit sizes range from 300 hp to more than 268,000 hp, averaging 40,200 hp. The main fuels are natural gas and No. 2 distillate (EPA p.1).
- Thermal efficiency: simple cycle 15–42%, regenerative about 35%, cogeneration up to 84%, combined cycle 38–60% (EPA p.2). BC gives LHV-basis figures: CT drivers 20–40%; combined cycle 40–60%; cogeneration above 90% (BC p.12–13). LHV ≈ 90% of HHV for natural gas (BC p.12).
- BC's definition of natural gas: at least 70% methane by volume, or a gross calorific value of 950–1,100 Btu/scf (35.4–41.0 MJ/m3) (BC p.15).

**Subtle points**
- EPA emission factors are on an **HHV** basis (1020 Btu/scf; EPA p.10), while turbine efficiencies are usually quoted on **LHV** (BC p.12–13). Learners mix these up.

### 2.2 The pollutants: what comes out of the stack and why

**Concepts**
- EPA names the primary pollutants as NOx, CO and, to a lesser extent, VOC. PM matters mainly for liquid fuels. HAP and SO2 appear only at trace to low levels (EPA p.2).
- Two families of pollutant (EPA p.2):
  - **NOx** comes from high temperature.
  - **CO, VOC/UHC, HAP and PM** come mainly from incomplete combustion.

  This split is the most important idea for the whole module, because the two families respond in **opposite directions** to flame temperature and load.
- **SOx/SO2** depends directly on fuel sulfur. AP-42 assumes all fuel sulfur converts to SO2 (EPA p.3, p.11). It matters significantly only with heavy oils (EPA p.2–3). BC recommends no SO2 limit for BC natural gas because sulfur content is extremely small (BC p.9, p.61).
- **PM**: "negligible" with gas and "marginally significant" with distillate (EPA p.4). It splits into **filterable** PM (caught on an EPA Method 5 filter) and **condensable** PM (gas in the stack that condenses in ambient air, measured by Method 202 in the impinger "back half", generally smaller than 1 µm) (EPA p.4–5).
  - BC: PM comes from carry-over of trace non-combustibles in the fuel. Upstream gas processing removes most of it. Poor mixing or poor maintenance can raise PM (BC p.22–23).
  - BC also says natural-gas combustion PM consists mainly of larger-molecular-weight hydrocarbons that did not fully burn (BC p.22–23).
- **Greenhouse gases**: nearly all fuel carbon becomes CO2 (the factors assume 99.5% conversion for gas and 99% for oil). CH4 in the exhaust is unburned fuel (gas) or a combustion product (oil). N2O formation is minimized at high combustion temperatures (above 1475 °F) and low excess air (EPA p.5, p.11).
- **HAP**: formaldehyde accounts for about two-thirds of HAP from gas turbines. The rest is PAH, benzene, toluene, xylenes and others. Oil firing adds metallic HAP. CO is a good indicator of HAP, and like CO, HAP rises at reduced load (EPA p.5). For this reason US rules use CO as a surrogate for HAP (BC p.35).
- **UHC** comes from local fuel-rich zones and generally follows CO trends (PI p.11).

**Key numbers: AP-42 uncontrolled natural gas factors at 80% load or higher (EPA p.10–11)**

| Pollutant | Natural gas (lb/MMBtu) | Distillate (lb/MMBtu) |
|---|---|---|
| NOx | 0.32 | 0.88 |
| CO | 0.082 | 0.0033 |
| CO2 | 110 | 157 |
| SO2 | 0.94·S (S = % sulfur) | 1.01·S |
| VOC | 0.0021 | 0.00041 |
| TOC | 0.011 | 0.004 |
| CH4 | 0.0086 | ND |
| N2O | 0.003 (rating E) | ND |
| PM total (filterable + condensable) | 0.0066 (0.0019 + 0.0047) | 0.012 (0.0043 + 0.0072) |
| Formaldehyde | 7.1E-04 | 2.8E-04 |

- BC lists PM2.5 vendor examples: GE about 1.5 kg/h for 18–33 MW simple-cycle units and about 3 kg/h near 100 MW; Hitachi H-80 (99.3 MW) 0.8 kg/h (BC p.17).

**Misconceptions / subtle points**
- "NOx" in turbine regulation means NO + NO2, reported as NO2 mass (BC p.6–7). It is **not** nitrous oxide (N2O), which is a separate greenhouse gas (EPA p.5). The Wikipedia article's own short description, "Nitrous oxide filtration technology", is wrong on both counts (WIKI, header).
- CO is not "just low efficiency". It is a toxic pollutant with permit limits, and it is the surrogate for HAP (BC p.35).

### 2.3 NOx formation mechanisms: thermal, prompt and fuel

**Concepts (EPA p.3)**
- **Thermal NOx**: N2 and O2 from the combustion air dissociate and react at high temperature. It is the dominant mechanism for gas and distillate firing. Most of it forms in near-stoichiometric hot pockets downstream of the fuel injectors. WIKI names it the **Zeldovich** mechanism, with rate rising exponentially with flame temperature (WIKI, "Operating Principles and Flame Kinetics").
- **Prompt NOx**: early reactions of N2 with hydrocarbon radicals inside the flame. It is usually negligible compared with thermal NOx.
- **Fuel NOx**: fuel-bound nitrogen is oxidized. Natural gas has negligible bound nitrogen, so essentially all NOx from gas is thermal. Distillate has a little; its fuel NOx becomes significant only when thermal NOx has been heavily suppressed. BC calls this "organic NOx" and says conversion is near 100% (BC p.16).

**Governing relationships (qualitative; no source gives a rate equation)**
- Thermal NOx rises **exponentially with temperature** and **linearly with residence time** (EPA p.6). There are therefore two control levers: lower the peak temperature, or shorten the time spent at peak temperature.
- Peak thermal NOx occurs at a **slightly fuel-lean** mixture, because extra O2 is available while the temperature is still near its maximum (EPA p.3).
- At a given stoichiometry, NOx drops rapidly as temperature falls below the adiabatic flame temperature (EPA p.3).
- PI: thermal NOx becomes significant above about **1850 K** (PI p.11).
- WIKI: diffusion-flame hot spots reach **1,871–1,927 °C (3,400–3,500 °F)**; DLE keeps peak temperatures in some systems below **1,538 °C (2,800 °F)** (WIKI, "Operating Principles"). Note that 1850 K ≈ 1577 °C, so all of these numbers tell one consistent story.

**Ambient effects (EPA p.4)**
- Humidity absorbs heat in the flame because water turns to steam, so higher humidity lowers NOx.
- For a given firing rate, lower ambient temperature lowers peak flame temperature and NOx.
- Emissions vary by **30% or more** with ambient humidity and temperature. Turbines are more sensitive to ambient conditions than external-combustion boilers because they run at high excess air and high pressure.

**Misconceptions / subtle points**
- BC writes that thermal NOx "increases exponentially with combustor inlet air temperature" (BC p.16). The other sources make *flame* temperature the governing variable. Higher inlet temperature does raise flame temperature, but script writers should present flame temperature as the driver.
- BC also states that nitrogen "does not directly take part in the reaction unless there is an excess of oxygen" (BC p.15–16). This is loose wording; EPA's mechanism-based explanation is better.
- Dilution air downstream of a diffusion flame does **not** reduce NOx, because the NOx has already formed in the hot zone (EPA p.3). This makes a strong visual: the overall mixture is lean, yet NOx is high.

### 2.4 CO, VOC/UHC: the incomplete-combustion family

**Concepts**
- CO forms when there is too little residence time at high temperature, or incomplete mixing, to complete the last oxidation step. CO → CO2 is **slow** compared with hydrocarbon oxidation (EPA p.4).
- Dilution air can quench CO burnout. With liquid fuels, large droplets carried over from atomizers make this worse (EPA p.4).
- VOC comprises unburned and partially burned fuel. With gas it includes unreacted trace constituents and pyrolysis products of heavier hydrocarbons (EPA p.4).
- CO depends on combustion efficiency and residence time, and is high at **low** flame temperatures (PI p.11).
- Soot and UHC are associated with too little air at the burner (BC p.16).

**The CO/NOx trade-off ("emissions window")**
- NOx rises with temperature while CO rises as temperature falls. Low-emission design therefore aims for a **narrow band** of equivalence ratio and flame temperature where both are low (PI p.11, Figure 2 "Emissions Characteristics"). This is the core concept behind DLE.

### 2.5 Diffusion versus lean-premixed combustion

**Concepts**
- **Diffusion flame**: fuel and air mix *and* burn at the same time in the primary zone. This creates near-stoichiometric regions with very high temperature and high thermal NOx (EPA p.1, p.4). Its strengths are maximum flame stability and wide fuel tolerance (WIKI table).
- **Lean premix (LPM)**: fuel and air are thoroughly mixed first, in an initial stage, and the uniform lean mixture burns in a following stage (EPA p.1). Avoiding hot spots and burning lean gives a cooler flame and less NOx (EPA p.6).
- EPA says the fuel is premixed with "more than 50 percent theoretical air" (EPA p.4). WIKI says DLE runs at an air-to-stoichiometric-air ratio of **1.4–3.0**, i.e. roughly twice the theoretical air (WIKI, "Operating Principles").
- Staging options: fuel staging, air staging, or both. They all follow the same "staged lean-premix" principle and all go by the name Dry Low NOx (EPA p.1).
- As of 2000, "the majority of gas turbines currently manufactured are lean-premix staged combustion turbines" (EPA p.1; quoted again by BC p.18).

**Subtle points**
- WIKI calls 1.4–3.0 an "equivalence ratio". Equivalence ratio is conventionally fuel/air relative to stoichiometric (below 1 for lean). The quantity WIKI describes, air relative to stoichiometric air, is the inverse (excess-air ratio). Scripts should state the convention explicitly.
- The EPA phrase "more than 50 percent theoretical air" is ambiguous; it reads most naturally as 50% *excess* air. Paraphrase carefully or use WIKI's "about twice the theoretical air".

### 2.6 Dry Low NOx / Dry Low Emissions (DLN/DLE): design and staging

**Concepts**
- DLE controls flame temperature within a narrow band to minimize **both** NOx and CO. It usually premixes lean in an initial chamber, then adds air downstream to finish combustion and cool (PI p.11).
- **Two-stage lean/lean**: fuel-staged premixed combustors with both stages lean. A small stoichiometric **pilot** flame provides ignition and stability. EPA calls the pilot's NOx "insignificant" (EPA p.6).
- **Two-stage rich/lean**: air-staged. A fuel-rich primary zone gives a lower temperature than stoichiometric and little O2 for NOx, producing CO and H2. The gas is then quenched with large amounts of air and the combustion is completed lean in the second zone (EPA p.6).
- Trade names: DLN, DLE, SoLoNOx (Solar) (EPA p.6). GE developed DLE, DLN-1, DLN-2 and DLN-2.6 (BC p.18).
- Practical DLE units have **several combustion modes** and a main combustor with sub-sections that are switched in as fuel flow rises, co-ordinated with airflow control (air bleed, guide vanes) to keep the premix lean (PI p.12).
- **Geometry**: SAC has one concentric ring of fuel nozzles; DLE has **two or three rings with premixers**, depending on the turbine (WIKI, intro). The aeroderivative LM1600/LM2500/LM6000 use double/triple annular domes with radial and circumferential fuel staging, plus features such as Enhanced Lean Blowout (ELBO) injection and Acoustics and Blowout Avoidance Logic (ABAL) (WIKI, "Aeroderivative Gas Turbines").
- BC Figure 1 compares the GE LM2500 DLE combustor (premixers, heat shields) with the SAC combustor (a single fuel nozzle passage) (BC p.18).
- DLE needs an advanced control system and many burners (WIKI, intro). It is bulkier than SAC, so swapping one for the other may require repositioning equipment (WIKI, intro).
- "Advanced DLE" introduces combustion air in sequential stages to control flame temperature better (BC p.22).
- Other designs mentioned: the EGT Typhoon uses radial inward-injection pilot burners and swirler-slot optimization to reach below 10 ppmvd. Kawasaki GPB17D/GPB50D use air-bleed systems to stay compliant at part load (single-digit and 15 ppm systems) (WIKI, "Modern Application").

**Key numbers (the achievable NOx ladder)**
- DLN, first generation: 47 mg/m3 (≈25 ppm); refined: 17–28 mg/m3 (≈9–15 ppm) (BC p.18).
- Some manufacturers reach 28.2 mg/m3 (15 ppm) at 100% MCR, and 16.9 mg/m3 (9 ppm) with advanced DLE. Going below 16.9 mg/m3 needs SCR (BC p.22).
- DLE reduces NOx "by up to 90%" (PI p.12); "up to 97%" depending on baseline (WIKI, intro).
- Getting below 9 ppm is hard with DLE alone (WIKI, "Background").
- Vendor data at full load, ISO conditions, pipeline gas (BC p.65–67):
  - GE LM6000PD DLE: 25 ppm NOx / 25 ppm CO.
  - LM6000PF DLE: 15 / 25.
  - GE 7EA, Mitsubishi M501DA, Siemens SGT6-5000F: 9 ppm NOx.

**Subtle points**
- EPA counts rich/lean staging (air-staged) under the DLN/DLE label too (EPA p.6). Most modern references, and the other sources here, describe DLE as lean premix.
- The DLE pilot is a diffusion-type flame. At low load, control logic raises the pilot fuel share for stability, and NOx goes back **up** (PI p.12). This explains the "hockey stick" in DLE NOx-versus-load curves.

### 2.7 SAC (single/standard annular combustor) versus DLE: operation and the real-world trade-off

**Concepts**
- SAC is a conventional (diffusion) annular combustor. It is simple, light, reliable, dual-fuel friendly and the most common type offshore (PI p.10, p.21). To meet modern NOx limits it needs water or steam injection or post-combustion control (MAZ p.1; BC p.17).
- Terminology: BC and WIKI expand SAC as **"Single** Annular Combustor" (BC p.7; WIKI). PI expands it as **"Standard** Annular Combustion" (PI p.3). Both mean the same thing.

**SAC versus DLE emission behaviour (PI p.15–16, Figures 6–7)**
- SAC: NOx rises roughly **linearly** with load. CO is negligible except at low load, where it typically exceeds 150 mg/Nm3.
- DLE: lower NOx across all loads and a **flatter** NOx profile. At low load, however, CO is far higher than SAC and well above limits.
- DLE test unit below 60% load: NOx above the BREF limit of 50 mg/Nm3, and CO rising "dramatically" to more than **5,000 mg/Nm3** against a BREF limit of 100 mg/Nm3 (PI p.14, p.5).

**DLE operating range**
- Solar SoLoNOx stays in low-emission mode only between **60 and 100% load on gas** and **65 and 100% on liquid** (PI p.12).
- Below that range, the guide vanes open fully. Temperature control ends, the mixture leans out, and pilot fuel is raised for stability. NOx and CO both rise (PI p.12, Figure 3 "SoLoNOx Emissions and T5 Characteristics").
- Generally, "load has to be above 60%" for effective DLE (PI p.13).
- Vendor minimum continuous loads while staying within 25 ppm NOx and 50 ppm CO (Rolls-Royce note, BC p.64):
  - RB211-G62 DLE: 12.3 MW of 27.9 MW.
  - Trent 60 DLE: 25.8 MW of 52.5 MW.
  - These are about 44–49% of rating, a useful counterpoint to PI's "60%".
  - Solar units list minimum continuous loads of about half of rating (e.g. Titan 130: 7.7 of 14.8 MW) (BC p.64).

**Why offshore turbines run at low load (PI p.5, p.8–9)**
- N+1 or load-share operation is standard safety practice. A trip in single-unit operation forces emergency diesel start-up, load shedding and a production stop (PI p.8). 187 of 192 units ran in load share.
- Of 91 units with load data, 66 ran below 70% load and 45 below 60%. The average load was 53% (PI p.8–9).
- The 6 DLE units averaged 71% load; one ran at 44% (PI p.8–9). As fields mature, loads fall further, pushing DLE out of its window (PI p.8).

**DLE operational issues reported offshore (PI p.13–14, p.20)**
- Narrow air/fuel tolerance makes DLE intolerant of rapid changes in fuel-gas composition. The results are flameouts, trips and increased flaring.
- Intolerant of heavy ends (C10+) in fuel gas.
- **Combustion "rumble"**, i.e. acoustic resonance, caused early component failures. Fuel control is now tuned engine by engine to avoid "noise islands" that match component natural frequencies.
- High CO/UHC when internal leakage paths between burner rings go undetected.
- Extra air bleed raises CO2 by about 2–3%.
- Frequent "fuel mapping" re-tuning needs OEM specialists ("black box").
- Overhaul cost is up to **£300,000 more** per major overhaul, roughly every 24,000 fired hours.
- Field record: of the 6 UKCS DLE units, 3 were converted back to SAC because of rumble; 2 had burner cracking from diesel nozzle "caking"; 1 dual-fuel unit could not run on diesel for long (PI p.14). Only single-fuel mechanical-drive DLE units ran with reasonable success.
- Fuel-gas variability: on one platform CH4 swung between **65 and 85%** and the heating value moved between roughly 1000 and 1350 BTU in the hours after a shutdown (PI p.5, p.19, Figures 9–10). Online chromatographs respond in several minutes, too slowly for DLE controls (PI p.20).
- Gas/diesel changeover trips were common even on SAC dual-fuel units (PI p.20).

**WIKI's DLE operability failure modes (WIKI, "Operational Challenges")**
- **Lean blowout (LBO):** the mixture becomes too lean and the flame goes out, tripping the unit. This is a significant cause of unscheduled DLE trips.
- **Flashback:** turbulent flame speed exceeds the flow velocity in the premix duct, so the flame travels upstream.
- **Auto-ignition:** residence time in the premixer exceeds the fuel's auto-ignition delay time.
- **Combustion dynamics (thermoacoustics):** heat-release oscillations couple with acoustic waves, causing fatigue and damage. This is the same phenomenon PI calls "rumble".
- Predictive diagnostics: a 2023 machine-learning study (XGBoost + K-Means) found an "optimal" temperature band of 744.68–829.64 °C. Below the band LBO risk rose; above it NOx rose (WIKI, "Predictive Diagnostics"). The article does not say which temperature was measured; at that level it is almost certainly an exhaust or turbine temperature, not flame temperature.

**MAZ framing (generic, low weight)**
- DLE: lower NOx, but more complex and costly to design, build and maintain, and it needs careful control. SAC: compact, simpler and cheaper, but may need additional controls (MAZ p.1).

**Misconceptions / subtle points**
- "DLE always emits less" holds for **NOx**. For **CO at part load**, DLE can be far worse than SAC (PI p.16).
- MAZ claims DLE gives "better combustion efficiency ... improved fuel efficiency" (MAZ p.1). No other source supports a general fuel-efficiency gain from DLE itself. The supported claim is narrower: DLE avoids the heat-rate penalty of water injection (WIKI intro; EPA p.6). PI even reports a small CO2 increase from air bleed (PI p.13). Treat the MAZ claim as unsupported.
- The PI note is an advocacy piece on **existing offshore** plant. Onshore, baseload power plants run at high load on stable pipeline gas, and there DLE is described as "well developed ... extensive operating experience ... widely used" (BC p.22). Present both contexts.

### 2.8 Wet controls: water and steam injection (WLE)

**Concepts**
- Water or steam is injected into the combustion zone, through the fuel nozzles or the combustor cover area, to act as a heat sink. It increases thermal mass by dilution and lowers peak flame temperature. Water has the extra benefit of absorbing latent heat of vaporization (EPA p.4, p.6; BC p.17; MAZ p.2).
- The water must be demineralized (MAZ p.2; WIKI table).
- The system comprises a water pump, filter, flow meters, and stop and control valves under the turbine control system (BC p.17).
- Steam injection reduces NOx in a similar way. BC argues it avoids losing the latent heat, so it carries no significant overall efficiency loss, but it requires steam-raising equipment (BC p.17).

**Key numbers**
- Water-to-fuel weight ratio is typically below 1. NOx reduction is 60% or more. There is an efficiency penalty of typically 2–3% and a power **increase** of typically 5–6%, because the extra mass flow passes through the turbine at the same inlet temperature (EPA p.6).
- Achievable NOx:
  - 79 mg/m3 (≈42 ppm) in the 1980s–90s, improving to 47 mg/m3 (≈25 ppm) (BC p.17, p.19, p.22).
  - 25 ppm on gas and 42 ppm on liquid fuel (MAZ p.2).
  - WLE 25–42 ppm (WIKI table and "Background").
- AP-42 water-steam injection factors (natural gas): NOx 0.13 lb/MMBtu, CO 0.030 lb/MMBtu (EPA p.10).
- Efficiency loss about 2–3% (BC p.22).

**Downsides**
- CO and VOC rise with water injection, in proportion to the amount of water (EPA p.6). BC says CO rises further at part load because water hinders CO → CO2 oxidation (BC p.22).
- Early systems caused premature combustor repair (BC p.17). WIKI lists "dynamic pressure wear".
- Water treatment volume, weight and space are hard to accommodate offshore (WIKI intro). High water use and variable cost (WIKI table).
- Current use (2013, North America): water injection is still used on aeroderivatives for hot-day power augmentation but not widely on large frames. Steam injection is "no longer widely used" (BC p.17). "SPRINT" denotes atomized water spray into the compressor for power, a different purpose (BC p.67, note b).
- EPA NSPS requires monitoring the water/steam-to-fuel ratio when wet injection is used for compliance (BC p.41).

### 2.9 Post-combustion controls: SCR, CO oxidation catalysts, SCONOx and XONON

**SCR (selective catalytic reduction)**
- Ammonia is injected upstream of a catalyst. NOx, NH3 and O2 react on the catalyst to form N2 and H2O. The exhaust needs a minimum O2 content and a temperature within the catalyst's window (EPA p.7).
- Reagents: anhydrous or aqueous ammonia (EPA p.7); ammonia or urea (BC p.19).
- Catalysts: vanadium/titanium base-metal oxides, zeolites, or precious metals (EPA p.7; BC p.19).
- Catalysts are large honeycomb (parallel-plate) structures because the exhaust flow is high and the reaction needs residence time (EPA p.7).
- **Temperature window:**
  - EPA: typically 450–850 °F. Above 850 °F, NOx and NH3 pass through unreacted (EPA p.7).
  - BC: conventional SCR 315–400 °C for combined-cycle and cogeneration plants, where the catalyst sits within the HRSG temperature profile; high-temperature SCR 400–600 °C for simple cycle (BC p.19).
- **Removal efficiency:** 65–90% (EPA p.7); above 90% (BC p.19); 90–95% (BC p.58).
- **Ammonia slip:** unreacted NH3 in the exhaust (EPA p.7). Typically "well below 7 mg/m3" (BC p.19). BC proposes a 3.5 mg/m3 limit (BC p.9, p.61).
- SCR is normally combined with water/steam injection or DLE. Together they reach the lowest levels: below 10 ppm with SCR + wet injection (EPA p.7); below 2.5 ppm with DLE + SCR (WIKI). California BACT is 2 ppm combined cycle and 2.5 ppm simple cycle (BC p.56).
- Landfill and digester gas need heavy pre-treatment to avoid catalyst poisoning, so SCR may be inappropriate for them (EPA p.7).
- Downsides: higher capital cost, catalyst degradation, ammonia slip and exposure, a minor backpressure penalty (WIKI table).

**CO oxidation catalyst ("CatOx")**
- Precious-metal catalyst (Pt, Pd, Rh) that oxidizes CO and hydrocarbons to CO2 and H2O with no added reagent. Control is above 90% for CO and about 85–90% for formaldehyde, with similar results for other HAP. It is especially relevant on steam-injected units (EPA p.7).
- Can be combined in one housing with SCR (EPA p.7). US HAP rules effectively require CO oxidation catalysts on new turbines (BC p.35).

**SCONOx (Goal Line, later EmeraChem)**
- No ammonia. It catalytically oxidizes CO → CO2 and NO → NO2, absorbs the NO2 onto the catalyst surface, then regenerates (EPA p.7; BC p.19).
- Manufacturer guarantee: CO 1 ppm and NOx 2 ppm. Data were insufficient to verify this as of 2000 (EPA p.7).
- BC: demonstrated below 1.9 mg/m3 NOx and nearly 100% CO removal. EPA Region 9 identified it as LAER in 1998 (BC p.19). BC adds an extra 30% fine PM reduction but a significant cost penalty (BC p.56).
- AP-42 factors with SCONOx: benzene 9.1E-07, formaldehyde 2.0E-05 lb/MMBtu, versus 1.2E-05 and 7.1E-04 uncontrolled (EPA p.13).

**XONON (Catalytica)**
- Flameless catalytic combustion *inside* the combustor. Partial combustion on the catalyst produces no NOx, and burnout downstream is flameless. The claim was NOx below 3 ppm and CO/UHC below 10 ppm, but it had not been fully demonstrated as of 2000 (EPA p.8).
- XONON is a combustor technology, not an exhaust clean-up. Scripts should not group it with SCR.

**Cost-effectiveness: BC Table 1 (1999 DOE data; BC p.20)**

| Technology | NOx (mg/m3 at 15% O2) | 5 MW $/ton | 25 MW $/ton | 150 MW $/ton | 150 MW ¢/kWh |
|---|---|---|---|---|---|
| DLN/DLE | 47 | 260 | 210 | 122 | 0.054 |
| Water/steam injection | 79 | 1,652 | 692 | 371 | 0.146 |
| Conventional SCR | 16.9 | 9,274 | 3,541 | 1,938 | 0.117 |
| High-temperature SCR | 16.9 | 7,148 | 3,841 | 2,359 | 0.134 |
| SCONOx | 3.8 | 16,327 | 11,554 | 6,938 | 0.289 |

- Conclusions: DLN is the cheapest per ton of NOx removed. Every option gets cheaper per ton as the machine gets bigger. Deeper reductions cost steeply more (BC p.19–20).
- US permit examples, 1999–2003 (BC p.21): evaluated costs of extra controls ranged from about $13,866 to $50,602 per ton NOx for SCR, $18,403 to $48,663 per ton for SCONOx, and $2,634 to $15,000 per ton CO for CatOx.

### 2.10 Effect of load and transients on emissions

**Concepts**
- Turbines are typically run at 80% load or higher for best efficiency and peak flame temperature. At lower loads, or during frequent load changes, flame temperatures fall, efficiency drops and combustion is less complete (EPA p.3).
- With falling load, NOx generally falls (lower temperature) while CO, VOC and HAP rise (EPA p.4–5; BC p.22). Emission guarantees are usually given at 100% MCR. Vendor guarantees do not apply at minimum continuous load (GE note, BC p.67).
- **Exception for DLE**: below the premix window, pilot enrichment pushes NOx back **up** while CO soars (PI p.12, p.14–15).
- AP-42 factors apply **only at high load (80% or more)** (EPA p.3, p.10 footnote a). Using them for part-load or cycling plant underestimates CO/VOC.
- Starts: Ontario's 24-hour CO averaging was drafted for compressor stations. For power plants that start several times a day it causes "many spikes in CO" (BC p.34). This shows how averaging time interacts with operating pattern.
- US NSPS gives a much looser limit (150 ppm) for turbines operating below 75% of peak load, north of the Arctic Circle, below 0 °F, or offshore modified/reconstructed (BC p.28). This is a regulatory acknowledgement of the part-load and climate problem.

### 2.11 Emission factors: how emissions are estimated (AP-42)

**Concepts**
- An emission factor is a mass of pollutant per unit of fuel heat input (lb/MMBtu, HHV). Multiplying by heat input gives mass emissions. Each factor carries a quality rating from A (best) to E (EPA p.10–17).
- Converting to a fuel-volume basis: natural gas × 1020 (Btu/scf, giving lb/10^6 scf); distillate × 139 (MMBtu/10^3 gal); landfill gas × 400; digester gas × 600 (EPA p.10).
- To adjust for a different gas heating value, scale by the ratio of heating values (EPA p.10, footnote b).
- If the HRSG is not supplementary-fired, the simple-cycle lb/MMBtu factors also apply to combined-cycle and cogeneration plant. If it has duct firing, the duct burner emissions must be added (EPA p.3).
- **CO2 equation** (EPA p.11, footnote f):
  - Natural gas: CO2 [lb/MMBtu] = 0.0036 scf/Btu × %CON × C × D, with C = 75% carbon by weight and D = 4.1E+04 lb/10^6 scf.
  - Distillate: CO2 = 26.4 gal/MMBtu × %CON × C × D, with C = 87% and D = 6.9 lb/gal.
  - These give the tabulated 110 and 157 lb/MMBtu.
- **SO2**: 0.94·S (gas) or 1.01·S (oil), where S = weight percent sulfur. Defaults if S is unknown: 3.4E-03 (gas) and 3.3E-02 (oil) lb/MMBtu (EPA p.11). An earlier supplement allowed 0.0006 lb/MMBtu for gas (EPA p.8).
- Non-detect HAP factors are reported at half the detection limit, marked "<" (EPA p.13–17).

**Key comparison (natural gas NOx, EPA p.10)**
- Uncontrolled 0.32, water-steam 0.13, lean-premix 0.099 lb/MMBtu. These imply roughly 59% and 69% reduction respectively (arithmetic from the table, not stated by EPA).
- The lean-premix factor carries a **D** rating, against **A** for the others.
- Worked-example idea (arithmetic only): a turbine burning 100 MMBtu/h of gas emits about 32 lb/h NOx uncontrolled, 13 lb/h with water injection and about 10 lb/h with lean premix.

**Subtle point**
- The CO anomaly: AP-42's uncontrolled CO factor (0.082) is *higher* than the water-injection (0.030) and lean-premix (0.015) factors. Physics would predict the opposite for water injection. EPA itself says it could not explain this, except that different data sets were used (EPA p.10, footnote d). This is a good teaching moment on data quality.

### 2.12 Units and reference conditions

**Concepts**
- Limits appear as ppmvd at 15% O2, as mg/m3 at 15% O2, as output-based rates (kg/MWh, lb/MWh, kg/GJ output), or as input-based rates (lb/MMBtu).
- BC conversion: mg/m3 = ppm × 0.0409 × MW. So 1 ppm NOx (as NO2, MW 46) ≈ 1.9 mg/m3, 1 ppm CO (MW 28) ≈ 1.1 mg/m3, and 1 ppm UHC ≈ 0.7–2.4 mg/m3 depending on methane or butane basis (BC p.7).
- Handy equivalences: 9 ppm ≈ 17 mg/m3; 15 ppm ≈ 28.2; 25 ppm ≈ 47; 42 ppm ≈ 79; 2 ppm ≈ 3.8; 2.5 ppm ≈ 4.7; 50 ppm CO ≈ 57 mg/m3 (BC p.26–27, p.56–58).
- Output-based limits reward efficiency. CARB/SCAQMD scale the ppm limit by EFF/25%, so more efficient units get proportionally higher ppm allowances (BC p.26–28, footnotes d and f). BC recommends dropping this efficiency scaling as "complex and likely unnecessary" for modern turbines (BC p.56–57).

**Gaps**
- None of the sources gives the formula for correcting a measured concentration to 15% O2. The course designer will need another reference if the course explains it.
- BC states reference conditions of 20 °C and 101.325 kPa (BC p.25), but its 0.0409 factor corresponds to a molar volume of about 24.45 L (25 °C). The difference is about 2% and immaterial for teaching, but worth knowing if numbers are reproduced exactly.

### 2.13 Regulations and limits (as of 2013–2015 in these sources)

**BC (1992 criteria in force at time of writing; BC p.25)**
- NOx: >3–25 MW plant 80 mg/m3; >25 MW plant 17 mg/m3; >25 MW where SCR is inappropriate 48 mg/m3.
- CO: 80 mg/m3 and 58 mg/m3 respectively.
- CEMS for O2, NOx, CO and NH3 above 25 MW (BC p.40).

**BC proposed (BC p.9, p.57–61)**
- Size classes per turbine: 1 to <4 MW, 4 to <50 MW, ≥50 MW.
- NOx with SCR/SCONOx: 5 mg/m3 (high stringency) or 10 mg/m3 (lesser).
- NOx without post-combustion control: 30 or 50 mg/m3.
- CO 57 mg/m3; NH3 slip 3.5 mg/m3; no SO2 limit.
- Post-combustion control is required case by case: is the site in a compromised airshed, and does it affect nearby populations (judged by dispersion modelling)? (BC p.57–58)
- Existing turbines: a retrofit review every 5 years, or when a major change occurs (BC p.60).
- Monitoring: CEMS for ≥50 MW and for 25–50 MW; PEMS for <25 MW in compromised airsheds; none for 1–4 MW (BC p.61).

**Alberta (2006)**
- Output-based limits: 0.6, 0.4 and 0.3 kg NOx/MWh for 0–20, 20–60 and >60 MW, equivalent to about 55, 42 and 35 mg/m3. Peaking units have an annual mass cap (BC p.25–26).
- NOx emissions trading (Reg. 33/2006). BATEA sets a standard, not a technology (BC p.31–32).

**Ontario (CCME 1992 guidelines)**
- 0.50, 0.24 and 0.14 kg NOx/GJ output for 0–3, 3–20 and >20 MW non-peaking (≈137, 73 and 49 mg/m3).
- Peaking >3 MW: 0.28 kg/GJ (≈83).
- CO 50 ppm (57 mg/m3) (BC p.26, p.34).

**US EPA NSPS, 40 CFR 60 Subpart KKKK (new natural-gas turbines)**
- Limits by heat input at peak load:
  - Below 50 MMBtu/h: 42 ppm (electric) or 100 ppm (mechanical drive).
  - 50–850 MMBtu/h: 25 ppm.
  - Above 850 MMBtu/h: 15 ppm.
- 150 ppm for part-load, arctic and cold conditions (BC p.27–28).
- SO2 0.90 lb/MWh, or a fuel-sulfur option of 0.060 lb SO2/MMBtu (BC p.28).
- A 2003 HAP rule for new turbines is expressed through CO and CO catalysts (BC p.35).

**California**
- BACT for new plants: 2 ppm (combined cycle) and 2.5 ppm (simple cycle) (BC p.56).
- Permitted examples: 1.5–2.5 ppm NOx and 2–6 ppm CO with SCR plus oxidation catalyst on GE 7FA, LM6000 and Westinghouse 501F plants (BC p.37–39).
- District rules: SCAQMD Rule 1134 (9 ppm × EFF/25%), San Diego Rule 69.3 (42 ppm), Kern Rule 425 (BC p.26–27).

**NSW Australia:** 70 mg/m3 outside Sydney/Illawarra; "NOx-neutral or BAT" inside (BC p.27, p.33).

**EU Directive 2001/80/EC (as reported by BC):** 300 mg/m3 (50–500 MW) and 200 mg/m3 (>500 MW), among others (BC p.28–29). These numbers are questionable; see Section 4.

**EU IED/LCP BREF (as reported by PI, 2015):** NOx 50 mg/Nm3; CO 100 mg/Nm3 (PI p.5, p.14), or CO 40 mg/Nm3 elsewhere in the same document (PI p.16).

**Historical guarantees for natural gas CTs (BC p.16)**
- 1970s: 141 mg/m3 (≈75 ppm).
- 1980s: 79 mg/m3 (≈42 ppm).
- 2013: 17–47 mg/m3 NOx and 10–30 mg/m3 CO.

**Subtle points**
- The type of limit (concentration, output-based or mass cap), the averaging time, and whether it applies per turbine or per facility differ widely between jurisdictions. Comparing headline numbers is misleading without these.
- "BACT", "BAT", "BATEA", "RACT", "BARCT", "LAER" and "MACT" are different legal tests (BC p.5–7, p.35–36, p.59). A glossary card in the course would help.

### 2.14 Emissions monitoring: CEMS versus PEMS and source testing

**Concepts**
- **CEMS** (continuous emission monitoring system) measures NOx plus a diluent (O2 or CO2), and possibly CO and NH3, at the stack (BC p.40–43).
- **PEMS** (predictive emission monitoring system) models emissions from process parameters. It is cheaper but "perceived as less sensitive to reporting some emission upsets" (BC p.61).
- Typical thresholds: CEMS above 25 MW in BC, Alberta and Ontario; 1–2 manual stack surveys per year below 25 MW in Alberta (BC p.32, p.40–41).
- CARB requires CEMS on cogeneration and combined-cycle units of 2.9 MW and above. Source tests are annual if NOx exceeds 25 tons/yr; otherwise every 8,400 operating hours (BC p.42–43).
- EU: continuous SO2, NOx and dust monitoring at 100 MW thermal input and above. Compliance is defined as no validated daily average above the limit, and 95% of hourly averages at or below 200% of the limit (BC p.43–44).
- Test methods named by Mitsubishi: EPA Methods 20 (NOx), 10 (CO), 25 (UHC), 201/201A and 202 (PM10) (BC p.68–69). AP-42 TOC is based on Method 25A (EPA p.11).

### 2.15 System-level comparison: mechanical drive versus electric drive (LNG case study)

**Concepts**
- For a 20 mtpa LNG plant, BC compares turbine-driven compressors with electric motors fed by a dedicated 2×GE 7FA combined-cycle plant (58.5% efficiency, 647.8 MW) (BC p.46–48).
  - Specific NOx: CCGT with no SCR 0.167 g/kWh; CCGT with SCR 0.028; GE 7EA driver 0.281; LM6000PF/PD 0.225 (BC p.48).
  - NOx totals: CCGT 904 t/y (no SCR), 151 t/y (SCR); 7EA 1,519 t/y; LM6000 1,216 t/y (BC p.48).
  - CO2: 367 g/kWh (electric via CCGT) against 480 (LM6000PF) and 597 (7EA), ratios 1.0 : 1.3 : 1.6 (BC p.53–55).
  - Life-cycle cost: electric $0.042/kWh, LM6000PF $0.048, 7EA $0.054. Fuel makes up 73–92% of total cost (BC p.53).
- Lesson: efficiency is an emissions-control technology. Heat recovery on mechanical drivers would close much of the gap (BC p.48–49, p.53).
- This ties into the course's combined-cycle module.

---

## 3. Visuals worth recreating

1. **NOx/CO "emissions window" versus flame temperature or equivalence ratio** (PI p.11, Figure 2 "Emissions Characteristics"; supported by EPA p.3–4).
   - Show NOx rising exponentially on the hot side and CO/UHC rising on the cold side, with the narrow DLE window between them. Mark about 1850 K for thermal NOx onset (PI p.11) and 1538 °C for the DLE peak (WIKI).
   - Why: the single most important concept. It animates well with a sliding temperature marker.

2. **Diffusion flame versus lean-premixed flame, side by side** (EPA p.1, p.3–4; WIKI "Operating Principles").
   - Show a temperature colour-map: near-stoichiometric hot spots at 1,871–1,927 °C in the diffusion flame against a uniform lean premix below 1,538 °C. Animate dilution air entering *after* the hot zone in the diffusion case.
   - Why: makes it obvious why overall lean does not mean low NOx.

3. **Three NOx mechanisms as a pie or flow diagram** (EPA p.3; BC p.16).
   - Thermal (dominant, Zeldovich), prompt (negligible), fuel (only for N-bearing liquids). Toggle between natural gas and distillate.

4. **GE LM2500 SAC versus DLE combustor cross-sections** (BC p.18, Figure 1; WIKI intro on one ring versus two or three rings).
   - Single fuel nozzle passage versus premixers and heat shields with multiple rings. Animate fuel staging, with rings lighting up progressively as load rises (PI p.12; WIKI aeroderivative section).

5. **Two-stage lean/lean and rich/lean staging schematics** (EPA p.6).
   - Pilot plus lean main stages. Separately, a rich primary zone, quench, then lean burnout.

6. **SoLoNOx emissions and T5 versus load** (PI p.12, Figure 3) and **DLE NOx and CO versus load** (PI p.15, Figures 4–5).
   - Animate the load slider dropping below 60%: guide vanes open fully, pilot fuel rises, NOx steps up and CO shoots past 5,000 mg/Nm3, crossing the BREF line.
   - Note: only captions survive in the text. The curve shapes must be recreated from the described behaviour, or the original PDF figures obtained.

7. **SAC versus DLE NOx and CO across load, overlaid** (PI p.16, Figures 6–7).
   - SAC NOx linear and rising; DLE NOx lower and flat; DLE CO exploding at low load.
   - Why: shows the trade-off honestly.

8. **Offshore load histogram / N+1 explanation** (PI p.8–9, Table 3 and Appendix A).
   - Two generators each at about 50%, showing why spare capacity forces part load. Bars: 66 of 91 units below 70%, 45 below 60%, average 53%.

9. **Fuel-gas methane and LHV swing after a shutdown** (PI p.19, Figures 9–10; data axes visible in the text).
   - CH4 between 65 and 85% and BTU between about 1000 and 1350 over about 22 hours. Pair this with a chromatograph lag icon (PI p.20).

10. **Water/steam injection heat-sink animation** (EPA p.6; BC p.17).
    - Droplets absorbing latent heat, the flame temperature falling, NOx falling by 60% or more. Show the trade-offs: power +5–6%, efficiency −2–3%, CO up.

11. **SCR system flow diagram** (EPA p.7; BC p.19).
    - Ammonia injection grid, honeycomb catalyst, and the reaction NOx + NH3 + O2 → N2 + H2O. Add a temperature-window bar (EPA 450–850 °F; BC conventional 315–400 °C inside the HRSG, high-temperature 400–600 °C for simple cycle) and the ammonia-slip arrow. Optionally include the CO catalyst module (CO, HC → CO2, H2O).

12. **NOx "staircase" across technology and time** (BC p.16–19, p.22, p.56; WIKI table and Background; EPA p.7).
    - Diffusion >70 ppm → 1970s 141 mg/m3 (≈75 ppm) → water injection 79 mg/m3 (42 ppm) → 47 mg/m3 (25 ppm) → DLE 28 mg/m3 (15 ppm) → advanced DLE 17 mg/m3 (9 ppm) → DLE+SCR 2–2.5 ppm → SCONOx about 1–2 ppm.
    - Why: a satisfying recap visual. It also teaches the ppm to mg/m3 equivalences.

13. **Cost-effectiveness bar chart** (BC p.20, Table 1).
    - $/ton NOx by technology for 5, 25 and 150 MW classes, on a log scale. Shows economies of scale and the steep cost of the last few ppm.

14. **Jurisdiction comparison chart** (BC p.30, Figure 2; Table 4 p.25–29).
    - NOx limit against MW rating for BC, CARB, Alberta, Ontario, NSW and EU. Better to rebuild cleanly, with ppm and mg/m3 dual axes.

15. **Combustion chemistry card** (BC p.15–16).
    - CH4 + 2O2 → CO2 + 2H2O, then add N2 and incompleteness to show where CO, NO and NO2 come from.

16. **Emission factor calculator** (EPA p.10–11).
    - Heat input × factor = lb/h, with toggles for uncontrolled, water-steam and lean-premix, and for gas or oil. Include the CO-anomaly footnote callout.

17. **DLE failure-mode diagram** (WIKI "Operational Challenges"; PI p.13).
    - A premix duct showing flashback (flame moving upstream), auto-ignition (residence time longer than ignition delay), lean blowout (flame detaching), and acoustic pressure waves coupling with heat release ("rumble").

18. **LNG drive comparison** (BC p.48, p.53–55).
    - Three columns: electric via CCGT, LM6000PF, 7EA. CO2 g/kWh of 367/480/597 and NOx t/y.

---

## 4. Conflicts, outdated or questionable claims

### 4.1 Between sources
1. **Number of NOx mechanisms.** EPA (2000) gives three: thermal, prompt and fuel (EPA p.3). BC (2013) gives two, "thermal and organic", omitting prompt (BC p.16). Use EPA. Prompt NOx is negligible but real.
2. **What thermal NOx depends on.** EPA: flame temperature (exponential) and residence time (linear) (EPA p.3, p.6). BC: "fuel to air ratio or firing temperature", and "exponentially with combustor inlet air temperature" (BC p.16). Present flame temperature as the driver; inlet temperature acts through it.
3. **Steam injection efficiency.** EPA: water **or steam** injection usually carries a 2–3% efficiency penalty (EPA p.6). BC: steam injection has "no significant reduction" in overall plant efficiency because no latent heat is lost (BC p.17). This is a plausible nuance (system-level versus turbine-level accounting), but the sources disagree.
4. **SCR removal efficiency.** EPA: 65–90% (2000; EPA p.7). BC: above 90%, and 90–95% (2013; BC p.19, p.58). This is probably real technology progress plus different baselines. Present it as a range that has improved over time.
5. **SCR upper temperature limit.** EPA says above 850 °F (≈454 °C) NOx and NH3 pass through unreacted (EPA p.7). BC describes high-temperature SCR running at 400–600 °C for simple cycle (BC p.19). These are different catalyst formulations (EPA itself mentions zeolites); EPA's 850 °F reflects conventional catalysts.
6. **DLE NOx reduction magnitude.** "Up to 90%" (PI p.12, 2015) against "up to 97%" (WIKI, 2026, which notes this depends on the baseline). Use "roughly 90% or more versus uncontrolled diffusion, depending on baseline".
7. **NOx versus load.** EPA and BC say NOx falls at lower load (EPA p.4; BC p.22). PI shows **DLE NOx rising** below about 60% load as the pilot is enriched (PI p.12, p.14). Both are correct for different hardware. Explain both.
8. **Minimum DLE load.** PI: about 60% (gas) and 65% (liquid) for SoLoNOx, and "generally above 60%" (PI p.12–13). Vendor tables give minimum compliant continuous loads of about 44–55% for RB211/Trent DLE and Solar units (BC p.63–64, Rolls-Royce note). The figure is model-specific.
9. **Status of DLE maturity.** PI (2015, offshore): DLE "not yet fully mature compared to SAC, leading to reduced reliability" (PI p.13). BC (2013): DLE is "a well developed technology with extensive operating experience worldwide" (BC p.22). EPA (2000): most new turbines are lean-premix (EPA p.1). The context differs (offshore, variable fuel, dual-fuel, low load versus onshore pipeline-gas baseload), and PI has a declared advocacy purpose (PI p.4–5).
10. **DLE and efficiency.** MAZ (undated) claims DLE gives better combustion and fuel efficiency (MAZ p.1). PI reports DLE air bleed **raising** CO2 by 2–3% (PI p.13). WIKI and EPA support only the narrower claim that DLE avoids the water-injection heat-rate penalty. Treat the MAZ claim as unsupported.
11. **Water-injection achievable NOx.** BC: 79 mg/m3 (42 ppm) in the 1980s–90s, "presently" 47 mg/m3 (25 ppm), and "can only achieve 47.0" (BC p.17, p.19, p.22). MAZ: 25 ppm gas and 42 ppm liquid (MAZ p.2). WIKI: 25–42 ppm (WIKI). These are consistent once the fuel and era are noted. A good reconciliation point.
12. **EU limits.** BC reports Directive 2001/80/EC NOx limits for gas turbines of 300 and 200 mg/m3 at 15% O2, labelled "50–500 MWh" and ">500 MWh" (BC p.28), and "301 mg/m3" in its text (BC p.56). PI (2015) cites the IED/LCP BREF NOx limit as 50 mg/Nm3 (PI p.5, p.14). The BC figures look like they may come from a different plant category, and "MWh" should presumably read MW thermal input. In any case, 2001/80/EC was superseded by the Industrial Emissions Directive 2010/75/EU, which PI cites (PI p.22, ref 2). **Do not use BC's EU numbers without checking the primary text.**
13. **SAC expansion.** "Single Annular Combustor" (BC p.7; WIKI) against "Standard Annular Combustion" (PI p.3). These are naming variants, not a technical conflict.

### 4.2 Internal inconsistencies and errors within sources
- **PI**:
  - The BREF CO limit is given as 100 mg/Nm3 (p.5, p.14) and as 40 mg/Nm3 (p.16).
  - Average offshore GT load is 53% (p.5, p.8) and "average GT loading (being 60%)" (p.17).
  - The executive summary says "5 are loading <70%" of the DLE units (p.5), but Table 3 shows five at 70% or higher and one at 44% (p.9). It evidently means ">70%".
  - Text refers to the fuel-gas schematic as "Figure 6" when it is Figure 8 (p.18).
  - "Explosive action" describes combustion loosely (p.10).
- **EPA**:
  - Calls NH3 "ammonium" (p.7).
  - Says SCR catalysts are "typically made from noble metals, including base metal oxides such as vanadium and titanium", which is contradictory, since base-metal oxides are not noble metals (p.7).
  - N2O is said to be minimized when "excess air is kept to a minimum (less than 1 percent)" (p.5). This is odd for turbines, which by design run at very high excess air; present it with care.
  - The lean-premix factor has a low (D) rating, and the CO anomaly is admitted (p.10, footnote d).
- **BC**:
  - Uses "Selective Control Reduction" throughout (p.7, p.19).
  - The cover page carries a leftover header, "Regulatory Overview of Hazardous Waste Treatment Facility Emissions" (p.1).
  - Table 7 item 8 attributes 151 t/y with SCR to "47.0 mg/m3" where 4.7 mg/m3 is meant, as item 5 shows (p.48).
  - "GE LM100PA" should be LMS100PA (p.17).
  - "Alstrom" should be Alstom (p.12).
  - Reference conditions are stated as 20 °C while the conversion factor implies 25 °C (p.7, p.25).
  - EU "MWh" units (p.28).
- **WIKI**:
  - The short description "Nitrous oxide filtration technology" is wrong: DLE concerns NOx, not N2O, and it is combustion design, not filtration.
  - Table header "ppmvd @15% NOx" should read 15% O2.
  - The lead says diffusion systems produce "approximately 15–25 ppm", while its own table says ">70 ppm" for conventional diffusion. The 15–25 ppm figure looks like a garble, perhaps of controlled or DLE values.
  - "Equivalence ratio 1.4–3.0" uses the inverse of the usual definition.
  - "To achieve a reduction from 25 ppm to 9 ppm more than 6 percent air must pass through the premixer" is unclear and probably garbled from the Norwegian source.
  - "DLE results in lower NOx ... because the process is run with less fuel and air" is garbled.
  - The XGBoost "optimal temperature" of 744–830 °C is not identified as exhaust temperature.
  - Several references are dead links. The statement that DLE was introduced offshore in Norway in 1998 sits awkwardly beside the Malampaya RB211 claim of the world's first offshore DLE (2001). Not necessarily a contradiction (planning versus installation dates), but worth caution.
- **MAZ**: undated, unattributed marketing. Generic claims with no data.

### 4.3 Outdated items
- AP-42 (2000): emission factors, the description of SCONOx and XONON as "being demonstrated", and "majority currently manufactured" all reflect 2000. AP-42 notes XONON data were "not available as of drafting" (EPA p.8). Present these as historical; the course should not imply current commercial status from these sources.
- BC (2013): the regulatory snapshot predates later changes. BC's limits were proposals; the sources do not say whether they were adopted. Its EU references are to the superseded Directive 2001/80/EC. Its NSPS citation is the 2006 KKKK rule as revised in 2012. The vendor model list (LM6000PF, SGT6-8000H, M501J) is 2012–2013 vintage.
- PI (2015): UK offshore situation and BREF proposals under discussion at the time. The final BREF values are not stated.
- WIKI (edited 2026): the newest material, but its numbers rest on mixed-quality secondary citations.

---

## 5. Suggested learning sequence and estimated depth

The material supports roughly **95–125 minutes** of strong video, best split into about 10 episodes of 8–14 minutes. Times assume animated explainer pacing.

| # | Episode | Core content (sources) | Est. minutes |
|---|---|---|---|
| 1 | **What comes out of a gas turbine stack, and why it matters** | Pollutant list; the two families (temperature-driven NOx versus incomplete-combustion CO/VOC/HAP/PM); SOx tied to fuel sulfur; NOx is not N2O; GHGs (EPA p.2–5; BC p.15–16) | 8–10 |
| 2 | **How NOx forms** | Thermal (Zeldovich), prompt, fuel; exponential temperature dependence and linear time dependence; slightly-lean peak; ambient humidity and temperature effects (EPA p.3–4, p.6; PI p.11; WIKI) | 10–12 |
| 3 | **Diffusion flames versus lean premix** | Hot spots versus uniform lean; why dilution air downstream doesn't help; the NOx/CO window (EPA p.1, p.3–4; PI p.11; WIKI) | 10–12 |
| 4 | **Wet controls: water and steam injection** | Heat-sink mechanism, NOx down 60% or more, power +5–6%, efficiency −2–3%, CO penalty, demineralized water logistics, today's niche (EPA p.6; BC p.17, p.22; MAZ p.2; WIKI) | 8–10 |
| 5 | **Inside a DLE/DLN combustor** | Premixers, rings/domes, pilot, staging modes, lean/lean versus rich/lean, GE/Solar/RR naming; the NOx staircase to 9 ppm (EPA p.6; BC p.18, p.22; PI p.11–12; WIKI) | 12–14 |
| 6 | **Living with DLE: operability and part load** | 60% load window, SoLoNOx behaviour, CO blow-up, LBO, flashback, auto-ignition, rumble/thermoacoustics, fuel-gas variability, fuel mapping (PI p.8–20; WIKI ops; BC p.64) | 12–14 |
| 7 | **SAC versus DLE: choosing a combustor** | Field data from 192 offshore units, N+1 loading, dual-fuel, maintenance cost; onshore versus offshore context; balanced verdict (PI throughout; MAZ; BC p.22; BC vendor tables p.63–67) | 8–10 |
| 8 | **Exhaust after-treatment: SCR, CO catalysts and beyond** | SCR chemistry and temperature window, placement within HRSG versus hot SCR for simple cycle, ammonia slip, CatOx, SCONOx, XONON (historical); cost-effectiveness (EPA p.7–8; BC p.19–21, p.56) | 12–14 |
| 9 | **Measuring and estimating emissions** | ppm versus mg/m3, the 15% O2 basis, output-based limits; AP-42 factors and worked example; CEMS versus PEMS; data-quality lessons such as the CO anomaly (EPA p.10–13; BC p.7, p.40–44, p.61) | 8–10 |
| 10 | **The regulatory landscape** | NSPS KKKK tiers, CARB BACT at 2 ppm, Canada (BC/AB/ON), EU, Australia; BACT/BAT/RACT/LAER vocabulary; BC's proposed framework (BC p.24–44, p.56–62; PI p.5, p.14) | 10–12 |
| Opt. | **Systems view: efficiency as emission control** | LNG electric versus mechanical drive, CO2 g/kWh, combined-cycle link (BC p.45–55; EPA p.1–3) | 5–7 |

**Depth notes**
- **Deepest, best-sourced material:** NOx mechanisms, wet versus dry versus post-combustion controls, and SAC versus DLE operation. These can carry substantial animated sequences.
- **Thinner material, where a supplementary source would help:**
  - Quantitative flame-temperature and NOx curves (only described, never plotted with data).
  - The 15% O2 correction formula.
  - SCR chemistry stoichiometry (only qualitative here).
  - Current (post-2015) regulations and modern DLE performance, e.g. the newest H/J-class machines and hydrogen blending, which none of these sources cover.
  - The missing EPA *Alternative Control Techniques* document would have strengthened episodes 4–5 and 8.
- **Suggested placement in the wider course:** after the gas-turbine thermodynamics and combustor hardware modules, and before or alongside the HRSG/combined-cycle modules, since SCR placement and duct firing depend on HRSG temperature profiles (BC p.19; EPA p.3).
