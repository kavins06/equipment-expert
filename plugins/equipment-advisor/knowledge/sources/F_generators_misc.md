# Study notes F: AC generators, generator cooling, floating power plants, grid and miscellaneous sources

Prepared for the course designer of the video course on gas turbines, combined cycles and AC power generation.
Scope: 11 converted source files in the converted source texts (see `source-urls.md`). Every file was read in full.

**How citations work in these notes**
- `(SGen100A-2P p.3)` means the `=== [page 3] ===` marker inside the converted text file.
- For the CE Delft report, `(CED p.N)` is the **file page marker**. The page number printed in the PDF footer is one lower: file p.55 is printed page 54.
- The wymhacks web article has no pages, so it is cited by section heading, for example `(WYM "Three Phase AC Generator Concept")`.
- The EIPC file's text was stored in a shifted (corrupted) font encoding. I decoded it (see section 1). Numbers taken from it are marked **[decoded]**, and the designer should check them against the original PDF before putting them on screen.
- Statements marked **[background]** are standard engineering knowledge that none of these sources states. Use them to bridge gaps, but they need another citation before they go in a script as sourced fact.

---

## 1. Source inventory

| # | File | Real title / what it actually is | Publisher | Year | Type | Relevance | Best for |
|---|---|---|---|---|---|---|---|
| 1 | `scribd_sgen-100a-2p.txt` | "Siemens Air-Cooled Generators SGen-100A-2P Series: Efficient and reliable with ratings from 25 MVA up to 370 MVA" | Siemens (Article No. PGGT-B10013-00-7600) | Not printed. Probably about 2016–2018, inferred from its claim of "more than 150 years" of experience since 1866 (p.2) | 6-page interactive sales brochure | High | Ratings, efficiency, power factor and voltage table for two-pole air-cooled machines (p.3). Applications, including synchronous condensers (p.4). Design-life claims (p.2) |
| 2 | `scribd_sgen-100a-4p.txt` | "Siemens Air-Cooled Generators SGen-100A-4P Series with ratings from 25 MVA up to 70 MVA" | Siemens AG Energy Sector, Erlangen / Siemens Energy Inc., Orlando | © 2013 (p.4) | 4-page brochure | High | The only four-pole and salient-pole machine in the set. Labelled rotor cutaway (p.2) and generator cutaway (p.3). Brushless versus static excitation (p.2). TEWAC, CACA and OAC cooling definitions (p.3). Industrial CHP references (p.4) |
| 3 | `scribd_sgen-1000a.txt` | "Siemens Air-Cooled Generators SGen-1000A Series with ratings from 165 MVA up to 350 MVA" | Siemens AG Energy Sector | © 2012 (p.4) | 4-page brochure | High | Numbered cutaway with 9 callouts (p.2). Technical data (p.3). Combined-cycle references Jebel Ali, Simmering and Ambarli (p.4) |
| 4 | `scribd_sgen-1000a_nov14.txt` | "Siemens Air-Cooled Generators SGen-1000A Series: Efficient and Reliable, 165 MVA to 350 MVA" | Siemens AG / Siemens Power Generation Inc. | © 2008 (InDesign stamp 19.05.2008, p.1–4). **The "nov14" in the file name is misleading: this is the older edition** | 4-page brochure | Medium-high | Earlier data table (p.2), including PF 0.85, "up to 98.94%" as a world record for air-cooled machines, and IP55. Annotated cutaway (p.2–3) |
| 5 | `scribd_sgen-3000w_factsheet.txt` | "SGen-3000W water-cooled generator series for gas and steam power applications from 540–1,300 MVA" | Siemens Energy Global GmbH & Co. KG | © 2021 (p.2–4) | 4-page fact sheet | High | Newest data on the largest machines: up to 1,300 MVA, up to 99%, up to 27 kV, up to 425 t (p.3). 7-callout cutaway (p.2) |
| 6 | `scribd_siemens_hydrogen_cooled_generators.txt` | **Not a general hydrogen-cooled range brochure.** It is "Siemens Hydrogen-Cooled Generators with Water-Cooled Stator Windings: SGen-3000W Series, Over 600 MVA" | Siemens AG / Siemens Power Generation Inc. (Order No. A96001-S90-B158-V1-4A00) | © 2008 | 4-page brochure. File p.2 and p.3 are identical, and p.1 and p.4 are both back-cover text | High for cooling physics | The best cooling explanation in the set: hydrogen improves cooling "approximately 14×" over air, plus why water allows higher ratings (p.2). H₂ at 5–6 bar, the carbon seal ring, the magnetic end shield with 0.95 leading PF, and four vertical H₂ coolers (p.2) |
| 7 | `wymhacks_ac_generation.txt` | "Alternating Current (AC) Generation" by "Waleed", wymhacks blog, Physics category | wymhacks.com (personal blog) | Last updated Dec 18, 2025 | Educational web article | High for fundamentals, but it contains errors (section 5) | Faraday's law derivation, rotating-coil flux/EMF positions, why the field rotates and the armature is stationary, single-phase to three-phase, why AC (transformer and I²R), 120f/P, anatomy of a large generator using the SGen-3000W as the example |
| 8 | `cedelft_floating_powerplants.txt` | "Summary assessment of the status of floating powerplants", by Jasper Faber, Diederik Jaspers and Anne Kleijn. Publication code 22.210370.100. Client: Oceankind | CE Delft, Netherlands | July 2022 | Consultancy report, about 121 pages, of which about 60 are vessel fact sheets | Medium for the course (a niche application) | Powerships and powerbarges: definitions, history, market, fuels, regulation (MARPOL, SOLAS), emissions benchmarking, case studies, floating nuclear, plus a risk checklist and warning signs |
| 9 | `eipc_fact_sheet.txt` | **Not an EIPC grid fact sheet.** The header reads "Appendix B. GE LMS100 Turbine Brochure". It is a GE Power & Water "LMS100 Gas Turbine (60 Hz)" fact sheet (GEA18632B, 10/2013), pages B-1 to B-4 of an EIPC report appendix. The source URL is an EIPC "218-T4-Report-Final-Draft.pdf" | GE / reproduced by EIPC | © 2013 | 4-page product fact sheet. **Text encoding is corrupted:** characters are shifted by +17 code points. I decoded most of it | Low-medium. It has **no grid-planning content** | Intercooled aeroderivative GT data: 44% simple-cycle efficiency, 10-minute start, generator package (2-pole, 0.85 PF, brushless, TEWAC option, synchronous condenser option, PSS), output and heat rate versus inlet temperature charts |
| 10 | `pmc_mixed_gas_steam_aero.txt` | Empty. Contains only a "Checking your browser – reCAPTCHA" page for pmc.ncbi.nlm.nih.gov (PMC10440519) | – | – | Failed download | None | Re-download if needed |
| 11 | `megagrid_sgt-a35.txt` | Empty. Contains only the page title "MegaGrid Supply \| Power Transformers, Turbines & HVDC 2026" | – | – | Failed download (JS-rendered dealer page) | None | Nothing |

**Coverage gaps the designer should know about**
- **Grid planning:** the "EIPC" file has no Eastern Interconnection or planning content. The only grid context in this group comes from the wymhacks grid/transformer discussion and from CE Delft remarks about grid balancing and grid extension.
- **Power factor, reactive power, MVA versus MW, excitation control and synchronisation** are hardly explained anywhere. The sources give the PF values (Siemens tables, LMS100) and short mentions (AVR in wymhacks, leading-PF capability in the 2008 H₂ brochure). Explanations will have to come from another source.
- **No hydrogen-only (indirect water-free) Siemens range** such as an "SGen-2000H" is present. The "hydrogen" file is the H₂/water SGen-3000W.

---

## 2. Topics

### 2.1 AC generation fundamentals

**Faraday's law and flux.** The induced EMF in a coil of N turns equals minus N times the rate of change of the magnetic flux through it, E = −N dΦ/dt. For a flat loop of area A in a uniform field B, Φ = BA cos θ, where θ is the angle between the field and the loop's area vector (WYM "Faraday's Law and Magnetic Flux").

**Rotating coil gives a sinusoid.** If the loop turns at constant angular velocity ω = 2πf, then θ = ωt and Φ(t) = BA cos ωt. Differentiating gives V(t) = NBAω sin ωt, so the peak voltage is Vmax = NBAω. Feeding a resistive load gives a current I(t) = Imax sin ωt that is in phase with the voltage (WYM "Voltage Equation Derivation").

**Key teaching insight.** EMF is zero when flux is at its maximum and largest when flux passes through zero, because EMF follows the *slope* of the flux curve. Wymhacks walks through four positions (0°, 90°, 180°, 270°) to show this (WYM "Magnetic Flux and Voltage for a Rotating Coil…"). This works well as a split-screen animation with the coil on one side and the flux and EMF curves on the other.

**Flip the model: rotating field, stationary armature.** Power-station machines spin the magnet (the field) inside stationary coils (the armature). Wymhacks gives four reasons (WYM "Modern Power Plants: Flipping The Model"):
1. The high-voltage output (it quotes "often 11,000V to 33,000V") can be bolted straight to cables, with no high-voltage slip rings.
2. The heavy copper and steel of the armature stays still. It quotes 3,600 rpm as an example of the speed that would otherwise load it.
3. A stationary stator is easier to cool with water pipes or pressurised hydrogen.
4. Only small, low-voltage DC field power has to cross to the rotor.

**Single phase to three phase.**
- One pair of coils gives one voltage wave (WYM "Single Phase AC Generator").
- Three coil sets placed 120° apart give three waves offset by 120 electrical degrees. In a 2-pole machine, mechanical degrees equal electrical degrees (WYM "Three Phase AC Generator Concept").
- The return bundles (A2, B2, C2) sit opposite the go bundles, so both sides of each loop are driven at once (same section).
- Benefits claimed for three phase:
  - near-constant power delivery, because when one phase is at zero the other two are not;
  - less conductor material ("nearly twice the power using only one additional wire");
  - a naturally rotating field that makes motors self-starting.
- Six or twelve phases give diminishing returns and are used only in niches. Wymhacks cites HVDC as one (same section).

**Why AC: the transformer.** A transformer needs a changing flux, so it works with AC and not with steady DC. Stepping the voltage up lowers the current, and line loss goes as P = I²R. That is why AC became the grid standard. Distribution steps the voltage back down to 120/240 V (WYM "But Why AC?"). Generating stations produce "~11 kV to 25 kV" (WYM "Where are the Power Generators in the Grid?"), and generator step-up transformers raise this to "hundreds of thousands of volts" (WYM "Components…, The Switchyard").

**Synchronous speed, N = 120 f / P.** N is in rpm, f in Hz, and P is the number of poles. The 120 comes from 60 s/min × 2 poles per cycle (WYM "Synchronous Speed (N)"). Worked example from the source: the SGen-3000W is a 2-pole machine, so at 60 Hz N = 3,600 rpm, and a 4-pole machine at 60 Hz turns at 1,800 rpm (same section).
- Applying the formula to the Siemens ranges gives the following **[derived; the brochures do not print rpm]**:
  - 2-pole machines (SGen-100A-2P, -1000A, -3000W): 3,000 rpm at 50 Hz and 3,600 rpm at 60 Hz.
  - 4-pole SGen-100A-4P: 1,500 / 1,800 rpm. That is why this series is offered with an optional gearbox for industrial turbines (SGen100A-4P p.2).
- The LMS100 power turbine runs at 3,600 rpm **[decoded]** and drives a 2-pole generator (EIPC p.1, p.3).
- **Caution:** wymhacks adds that actual speed is "slightly lower under load due to slip". That is wrong for synchronous generators (section 5).

**Excitation.**
- In large machines the rotor is an electromagnet fed with a small DC current. Permanent magnets are not used because, the article says, they would be too heavy and their strength cannot be adjusted. An exciter, "essentially a smaller generator mounted on the same shaft", supplies the DC. It sits at the non-drive end (WYM "The Rotor", "The Exciter").
- An Automatic Voltage Regulator (AVR) adjusts exciter output to hold terminal voltage as demand changes (WYM "Control & Protection").
- Siemens practice:
  - **Brushless excitation** is standard on the SGen-100A-4P. The exciter is a stationary-field machine whose rotor and rotating rectifiers sit on the generator shaft, with an optional permanent-magnet generator (PMG) pilot (SGen100A-4P p.2–3).
  - **Static excitation via slip rings** is the alternative (SGen100A-4P p.2).
  - The SGen-1000A uses static excitation (with a collector housing) or brushless (SGen1000A-2012 p.2–3; 2008 p.2).
  - The SGen-3000W has a bolt-on static excitation system in 2021 (SGen3000W-2021 p.3), and "static or brushless" in 2008 (H2-2008 p.2).
  - The LMS100 package uses a "2 Pole, 3 Phase, Brushless Exciter" generator with a voltage regulator (EIPC p.3 **[decoded]**).

**Power factor, MVA and MW (thinly sourced).**
- The sources rate generators in **apparent power (MVA)** at a **design power factor**:
  - SGen-100A-2P: 0.80 at 50 Hz, 0.85 at 60 Hz (p.3).
  - SGen-100A-4P: 0.80–0.90 (p.3).
  - SGen-1000A: 0.85 in 2008 (p.2), 0.8–0.9 in 2012 (p.3).
  - SGen-3000W: 0.8 at 50 Hz and 0.85 at 60 Hz in 2021 (p.3); 0.85 in 2008 (H2-2008 p.2).
  - LMS100 generator: 0.85 PF continuous duty (EIPC p.3 **[decoded]**).
- The 2008 brochure says a magnetic end shield lets the machine run at rated MVA down to **0.95 underexcited (leading) PF** without overheating the core ends (H2-2008 p.2). That is a concrete hook for explaining reactive capability.
- **[background]** Real power is MW = MVA × PF. Example **[derived]**: 1,300 MVA at PF 0.85 gives about 1,105 MW, and at PF 0.80 about 1,040 MW. This matches wymhacks' statement that the SGen-3000W often exceeds 1,000 MW (WYM "Components…") and its mention of a 1,300 MVA output (WYM "Cooling System").
- The difference between MVA and MW is reactive power (MVAr), supplied or absorbed by changing field current. Over-excited machines export vars (lagging PF); under-excited machines absorb vars (leading PF). The designer should source this from a textbook.
- **Synchronous condensers** are listed as an application of the SGen-100A-2P, for "transmission grid stabilization with a high amount of power infeed from renewable sources" (SGen100A-2P p.4), and as an LMS100 package option (EIPC p.4). A power system stabilizer (PSS) is also an LMS100 option (EIPC p.4).

### 2.2 Generator construction

**Stator core.** Thin, stacked silicon-steel laminations limit eddy-current and hysteresis loss (WYM "The Stator (Armature)").
- Siemens supports the core on spring assemblies inside the outer casing. This stops vibration at **twice rotational frequency** from reaching the casing and the foundation tabletop (SGen1000A-2012 p.2 item 7; 2008 p.3; H2-2008 p.2).
- On the SGen-100A-2P, welded-on spring elements carry short-circuit forces from the core to the base frame (SGen100A-2P p.3).
- The aluminium "high-efficiency endplate" works as both core pressure plate and magnetic shield, and reduces eddy-current loss (SGen1000A-2012 p.2 item 5).

**Stator winding and insulation.**
- The conductors are rigid **bars, not loose coils**. Each bar is made of transposed copper strands, some of them hollow for water cooling, wrapped in mica insulation and vacuum-impregnated with resin. The bar ends form the end-winding "basket" (WYM "The Windings are actually Bars not Coils").
- The stator is wye (star) connected (WYM "Stator Windings").
- Siemens uses **Global Vacuum Pressure Impregnation (GVPI)** of the whole core-and-winding assembly with **MICALASTIC®** epoxy-mica insulation (SGen100A-2P p.3; SGen100A-4P p.3 item 2; SGen1000A-2012 p.2 item 1).
- The 2008 SGen-3000W used VPI for the ground-wall insulation (H2-2008 p.2).
- Thermal class:
  - Class F on SGen-1000A (2012 p.3; 2008 p.2) and SGen-3000W (2021 p.3; 2008 p.2).
  - The LMS100 generator has NEMA Class F insulation with Class B temperature rise (EIPC p.3 **[decoded]**).
- End-winding bracing is the **RIGI-FLEX®** system, in service since the 1980s. It is rigid against fault forces and flexible for thermal cycling during starts and load changes (SGen1000A-2012 p.2 item 6; H2-2008 p.2).

**Rotor: 2-pole round rotor versus 4-pole salient pole.**
- Two-pole turbogenerators (SGen-100A-2P, -1000A, -3000W) serve steam and gas turbines at 3,000/3,600 rpm **[derived]**.
- The SGen-100A-4P uses a **solid salient-pole rotor** with solid pole shoes. Its rotor windings are **indirectly air-cooled** (SGen100A-4P p.2–3).
- The 4P rotor cutaway labels (p.2): blower, exciter current conductor, journal area, rotor shaft, coupling, pole winding support, rotor coils, pole shoe, pole shoe screws.
- Siemens builds the range from a **modular building-block system**: different rotor diameters combined with different active lengths (SGen100A-4P p.2; SGen1000A-2012 p.3; H2-2008 p.2).
- The air-cooled and hydrogen-cooled lines share the same active components (SGen1000A-2012 p.3).
- The large rotor has a **drive end (DE)**, coupled to the turbine, and a **non-drive end (NDE)**, which carries the collector rings or brushless exciter. The NDE bearing allows axial thermal growth (WYM "The Rotor").
- Power leaves via main terminals and isolated phase bus ducts (IPB) to the step-up transformer (same section).

**Mechanical and installation features.**
- SGen-100A-2P (p.2–3):
  - self-supporting base frame with integrated cover and auxiliaries;
  - corrosion protection C3, upgradeable to C5-M;
  - ambient range −20 °C to +50 °C;
  - designed for up to **10,000 start/stop cycles**.
- SGen-1000A: rail-transportable in most countries, base frame, outdoor enclosure (2012 p.3). The 2008 edition lists IP55 and acoustic weatherproof enclosures (p.2).
- SGen-3000W 2021 (p.2–3):
  - ships with rotor and coolers installed;
  - 10,000 start/stops without removing the rotor;
  - about 15% lower foundation loads;
  - low-maintenance gland shaft seals;
  - "ISO class zone-A" vibration claim;
  - up to 425 t (50 Hz) and 390 t (60 Hz).
- Wymhacks gives approximate SGen-3000W package dimensions of 4.2–4.5 m wide or tall and 10–12 m long (WYM "It's Big!"). Siemens does not publish these, so treat them as unverified.

### 2.3 Cooling methods and rating ranges

**Why cooling sets the rating.** Losses appear as heat in the copper and iron. The better the coolant, the more MVA a frame of a given size can carry. The Siemens ladder runs air, then hydrogen, then water-cooled stator (H2-2008 p.2).

**Air cooling (SGen-100A and SGen-1000A).**
- Three enclosure and cooler arrangements (SGen100A-4P p.3; SGen1000A-2012 p.3):
  - **TEWAC**, Totally Enclosed Water-to-Air Cooling: internal air recirculates through an air-to-water cooler.
  - **CACA**, Closed Air-to-Air Cooling.
  - **OAC**, Open Air-Cooling.
- SGen-1000A air path:
  - radially direct-cooled stator core;
  - radial-path rotor cooling, which also lowers the field current needed;
  - **two low-pressure blowers** in a symmetrical ventilation system;
  - **multiple cooling zones**, giving a more uniform temperature profile;
  - symmetrical cooler arrangement in TEWAC (SGen1000A-2012 p.2 items 2–4, 8; 2008 p.3).
- Siemens positions air cooling up to 370 MVA as "a cost-effective alternative to hydrogen- or water-cooled generators" (SGen100A-2P p.2).

**Hydrogen cooling (rotor and core).**
- Using H₂ instead of air for the rotor winding and stator core improves cooling performance by **about 14 times** and lowers frictional (windage) loss, which raises efficiency (H2-2008 p.2).
- Wymhacks gives the physical reasons: H₂ is much less dense than air, which reduces windage, and it conducts heat much better (WYM "Cooling System").
- SGen-3000W 2008 details (H2-2008 p.2):
  - H₂ at **5–6 bar**;
  - the stator core is cooled by H₂ flowing through axial ventilation paths;
  - the rotor winding is **axially, directly cooled** by H₂ flowing through each turn;
  - a single multi-stage blower at the turbine end circulates the gas;
  - **four vertical, independent heat exchangers** at the turbine end cool the H₂;
  - a carbon-ring shaft seal ("Performance Plus™") needs much less seal oil, reduces oil contamination of the H₂ and improves emergency seal operation.
- The 2021 fact sheet instead describes a **one-stage axisymmetric blower** with radially cooled rotor and stator, axial coolers integral to the frame, and gland seals (SGen3000W-2021 p.2). This differs from 2008; see section 5.

**Water-cooled stator winding.**
- Water's higher thermal conductivity and specific heat raise the output per unit volume of stator-winding material. This is what allows ratings beyond what air or hydrogen can reach in the stator winding (H2-2008 p.2).
- The 2021 design uses hollow **stainless-steel** conductors in the stator bars. It is a closed water loop that is "less sensitive to water chemistry (no contact to copper)" (SGen3000W-2021 p.2–3).
- Wymhacks describes demineralised water in hollow **copper** conductors (WYM "Cooling System"), which conflicts with the 2021 Siemens wording; see section 5.

**Ratings by cooling method (Siemens SGen range as documented).** See the tables in section 3.

| Cooling | Model | Apparent-power range | Source |
|---|---|---|---|
| Air (TEWAC/CACA/OAC), 4-pole | SGen-100A-4P | 25–70 MVA (50 Hz), 25–65 MVA (60 Hz) | SGen100A-4P p.3 |
| Air, 2-pole | SGen-100A-2P | 25–370 MVA | SGen100A-2P p.1, p.3 |
| Air (air/OAC/TEWAC), 2-pole | SGen-1000A | 165–350 MVA (50 Hz), 165–310 MVA (60 Hz) | SGen1000A-2012 p.3; 2008 p.2 |
| H₂ (rotor and core) plus water (stator) | SGen-3000W | 2008: 675–940 MVA (50 Hz), 600–1,270 MVA (60 Hz). 2021: 540–1,300 MVA (cover), "up to 1,300 MVA" for both frequencies (table) | H2-2008 p.2; SGen3000W-2021 p.1, p.3 |

Other packages:
- The LMS100 package generator is air-cooled as standard, with TEWAC as an option (EIPC p.4 **[decoded]**).
- In CE Delft, the "cooling water" discussion concerns cooling the **engines** on floating plants (seawater once-through versus closed freshwater/central cooling), not generator cooling (CED p.7–8, p.29).

### 2.4 Efficiency

| Machine | Efficiency claim | Source |
|---|---|---|
| SGen-100A-4P | up to 98.5% | p.3 |
| SGen-100A-2P | up to 98.9% ("world class") | p.2–3 |
| SGen-1000A (2008) | up to 98.94% at rated load, "a new record among air-cooled generators worldwide" | 2008 p.2 |
| SGen-1000A (2012) | >98.8% | 2012 p.3 |
| SGen-3000W (2008 and 2021) | up to 99% | H2-2008 p.2; 2021 p.3 |

**Teaching point [derived].** Even at 98.9%, the losses are about 1.1% of output. On a 370 MVA machine at 0.8 PF (296 MW), that is roughly 3 MW of heat the cooling system must remove. That explains why cooling dominates generator design. Present the arithmetic as illustrative, not sourced.

**Heat rate to efficiency [derived].** LMS100 SAC heat rate 7,877 Btu/kWh LHV **[decoded]** gives 3,412 ÷ 7,877 ≈ 43.3%, consistent with the "up to 44%" simple-cycle claim (EIPC p.1).

### 2.5 Applications and references

**SGen-100A-2P (p.4)**
- Gas and steam plants, matching "most steam and gas turbines on the market".
- Oil and gas, with explosion protection.
- "Footprint™" replacement of older generators from other OEMs.
- Synchronous condensers.
- Renewables (biomass, solar thermal, geothermal).
- More than 1,900 references; built in Erfurt, Germany (p.2, p.5).

**SGen-100A-4P (p.2, p.4)**
- Industrial cogeneration with steam and gas turbines.
- References: Wesel waste incineration, 27.7 MVA; BEC Cuijk wood-fired CHP, 38.1 MVA; Stora Enso Eilenburg paper mill, 42.2 MVA. All are SGen5-100A-4P at 10.5 kV.

**SGen-1000A (2012 p.4).** Combined-cycle references:

| Plant | Net plant output | Generator rating |
|---|---|---|
| Jebel Ali L2, UAE | 410 MW | 256 MVA |
| Simmering 1, Austria | 894 MW | 315 MVA |
| Ambarli, Turkey | 560 MW | 350 MVA |

The brochure claims more than 9,000 generators built and more than 700 GW installed over 100 years (2012 p.1; 2008 p.2). It also notes that Westinghouse Power Generation patents were acquired (2012 p.3).

**SGen-3000W (2021 p.3).**
- Steam plants and steam "tailing" applications.
- Large simple- or combined-cycle plants for peak, intermediate or base load, and cogeneration.
- Can be coupled to other OEMs' turbines.
- 2008: "steam turbine and single-shaft steam and gas turbine applications", over 600 MVA (H2-2008 p.2).

**LMS100 (EIPC p.1, p.4) [decoded]**
- Peaking, mid-range and base load.
- Unrestricted daily starts and stops; 10-minute start; cycling.
- Users: utilities, municipalities and IPPs.
- Configurations: simple cycle, cogeneration and combined cycle.
- Black-start diesel package option.

### 2.6 Floating power plants (CE Delft 2022)

**Definitions and types.** A floating power plant (FPP) is a special-purpose ship carrying a power plant whose electricity is sent ashore (CED p.16–17). There are two types:
- **Powerships:** self-propelled, almost always converted from existing ships, mostly bulk carriers. They carry IMO numbers (CED p.17).
- **Powerbarges:** non-propelled and usually purpose-built. They have no IMO number, which makes them harder to track (CED p.17).

Both types have shallow draft and can moor near coasts, in ports, in cities and on rivers (CED p.26).

**Scale (CED p.5, p.21–24)**
- Fleet identified: **24 powerships, 69 powerbarges and 2 nuclear FPPs**.
- Typical size: about 30 to 500 MWe. Median 125 MWe for powerships and 70 MWe for powerbarges.
- Total fossil FPP capacity is just under **10 GW, about 0.1% of global capacity**.
- **Karpowership** (Karadeniz group, Turkey): 24 units, more than **4,100 MW**, with 25 more under construction or in the pipeline totalling **4,400 MW** (CED p.21, p.24).
- **Power Barge Corporation** (Houston, founded 2000): 58 owned barges, more than **4,400 MW** (CED p.21). Table 3 counts 68 (58 owned, 4 for sale, 6 recently sold) (CED p.23).
- For scale, the report notes that Cuba's whole installed capacity in 2020 was 6,661 MW (CED p.21).

**History (CED p.19)**
- SS *Jacona*, 1931: converted cargo ship with steam boilers driving two 10 MW generators. It restored New England power after storms and covered summer peaks.
- USS *Saranac*: a 1942 fleet oiler converted after WWII.
- *Sturgis*: a Liberty ship converted in the 1960s into the first floating nuclear plant (MH-1A). It ran in the Panama Canal Zone from 1968 to 1976 and was scrapped between 2015 and 2019.
- Karpowership began building its fleet in 2007.

**Deployment purposes (CED p.19–20)**
1. A permanent station in developing countries. Reasons: not enough land capacity, difficult islands or remote sites, a cheaper or cleaner fuel, or leasing that avoids capital cost.
2. A medium-term bridge while land plant or infrastructure is built.
3. Emergency use after disasters. Some barges also carry desalination units.
4. Support for renewable integration and balancing. Biofuels are possible, but all existing units are fossil.
5. Shore power for cruise ships. Example: an LNG barge in Hamburg.

**Technology (CED p.26–28, Table 7)**
- Prime movers:
  - reciprocating ICEs (spark- or compression-ignited) burning fuel oil, diesel, gas oil or biofuel;
  - dual-fuel engines, which run on gas with a pilot-fuel ignition flame;
  - gas-only engines;
  - gas turbines.
- Each engine drives its own generator, forming a **genset** (CED p.27). The large Karpowership ships carry up to **21 gensets** (CED p.27).
- ABB is named as a regular generator supplier, and GE supplies transformers (CED p.22).
- Auxiliaries: mooring, fuel storage and bunkering, cooling water (seawater once-through or closed freshwater/central), firefighting, and transformers plus cable to shore (CED p.27–28).

**Example vessels (fact sheets)**
- *Osman Khan*:
  - 24 × 18.32 MW Wärtsilä engines plus 30 MW of steam turbines, 470 MW in all;
  - dual-fuel HFO/NG; about 8 weeks of on-board fuel; substation 100–420 kV (CED p.81);
  - supplied 450 MW, about 26% of Ghana's generation, at Tema from 2017 to 2019 under a 10-year 450 MW PPA, then moved to Sekondi to burn domestic gas (CED p.81–82).
- Shark class: 6 to 19 gensets, 115–216 MW, about 2 weeks of fuel, 70–170 kV, "50/60 Hz" (CED p.86–99).
- Seal class: 2 gensets, 35–40 MW, 36–170 kV (CED p.108–119).
- Some converted supply ships list shaft generators at 440 V / 60 Hz or 400 V / 50 Hz (CED p.94, p.111).

**Fuels (CED p.29–31)**
- Conventional fuels are HFO, MDO and MGO, but LNG's share is rising quickly.
- LNG is supplied via an **FSRU**. A plant paired with storage is called a "power island" (Fig. 4).
- Karpowership's first LNG-to-power project was in Indonesia in 2020. Its goal is to raise the gas/LNG share of its capacity from 50% to 80% by 2025 (CED p.30).
- Siemens Energy's LNG barge *Estrella del Mar III* reached Santo Domingo in April 2021 (CED p.30).
- Future fuels mentioned: hydrogen, e-ammonia (UMAS expects first commercial use around 2030 and that it will be the most abundant marine fuel around 2040), and bio- or e-methanol (CED p.31).

**Efficiency and CO₂ (CED p.54–55, Tables 11–14)**

Supplier efficiency claims:

| Supplier | Claimed efficiency |
|---|---|
| Wärtsilä 4-stroke (estimate) | about 50% |
| E-cap | 45% |
| MAN (4-stroke engines plus steam turbine) | about 60% |
| Siemens SeaFloat, SGT-800 combined cycle, 150–300 MW | 54.18% |
| Siemens SeaFloat, 600 MW | 61% |

Siemens describes its SeaFloat barge for 150 to more than 650 MW, with NOx below 25 ppm (CED p.54–55).

Resulting floating CO₂ estimates, g/kWh:

| Supplier | CO₂ |
|---|---|
| Wärtsilä | 578–695 |
| E-cap | 601–642 |
| MAN | 482–579 |
| Siemens | 482–641 |

Land benchmarks, g/kWh:

| Benchmark | CO₂ | Source |
|---|---|---|
| Coal | 947–965 | Fig. 12, CED p.47 |
| Best natural-gas combined cycle | about 400 | CED p.50 |
| New diesel gensets on islands | 533 (at 49% efficiency) | CED p.52 |
| Grid average 2018: China, India and SE Asia | about 600 | CED p.53 |
| Grid average 2018: US | 400 | CED p.53 |
| Grid average 2018: Europe | 250 | CED p.53 |

The report's conclusion: per kWh, FPPs are roughly equal to land-based fossil plants. They are better than coal and diesel gensets but worse than NGCC, and LNG is better than HFO/MGO (CED p.54–56).

**Local emissions (CED p.55–56)**
- Wärtsilä follows MARPOL Annex VI as its guideline:
  - SOx: 0.5% fuel sulphur, or 0.1% in ECAs;
  - NOx: 7.7–14.4 g/kWh, or 2–3.4 g/kWh in ECAs.
- SCR or DeNOx is added where local land rules require it.

**Regulation (CED p.32–37)**
- There is no global FPP-specific environmental rule.
- Without local rules, the **World Bank ESS #3** and the WBG **EHS Guidelines** are used as the minimum.
- Powerships with IMO numbers (often above 400 GT) fall under **MARPOL** (Annex I oil, including the 15 ppm OWS limit; Annex VI air) and **SOLAS** (stated as above 300 GT), plus the Code on Noise Levels and the Maritime Labour Convention.
- Barges usually escape ship rules. CE Delft recommends applying MARPOL to all FPPs.
- MARPOL tables reproduced in the report:
  - ECAs: Baltic, North Sea, North America and US Caribbean.
  - Sulphur caps: 4.50% before 2012, 3.50% from 2012, 0.50% from 2020; inside ECAs 0.10% from 2015.
  - NOx Tier I/II/III limits: for engines of 2,000 rpm and above, 9.8 / 7.7 / 1.96 g/kWh (CED p.35).
- Classification societies (BV, ABS) have power-service vessel guides that are still evolving. Power-generation equipment lies outside mandatory class scope unless the owner asks for it (CED p.36–37).
- Underwater noise: 120–170 dB can disturb animal behaviour, and above 170 dB can injure. A cargo ship is about 192 dB. The IMO guidelines on this are voluntary (CED p.37).

**Case studies (CED p.37–40)**
- **Dominican Republic:** barges on the Ozama river in Santo Domingo since 1989, with complaints about air, noise, vibration and river heating. A further ~280 MW barge sits at Boca Chica.
- **South Africa:** three Karpowership gas projects under RMIPPP (Richards Bay, Ngqura, Saldanha). The DFFE refused environmental authorisation, citing EIA flaws and the lack of an underwater-noise study.
- **Pakistan:** *Kaya Bey* and *Alican Bey* went to Karachi in 2010–11 on a five-year term. Rental-power contracts were annulled. The ships were detained, the 2017 ICSID award went in Karpowership's favour, and the case settled in 2019.

**Accidents (CED p.59)**
- Iloilo, Philippines, July 2020: a barge explosion spilled about 12,000 gallons of bunker fuel.
- Typhoon Haiyan, 2013: a 32 MW NAPOCOR barge carrying 1,400 m³ of HFO broke loose, grounded and spilled oil at Estancia.

**Floating nuclear (CED p.39–44)**
- SMRs are 10–300 MWe and refuel every 2 to 10 years.
- Russia's *Akademik Lomonosov* entered commercial operation in May 2020 with two KLT-40S units on a 21,500 t barge.
- Table 9 lists 14 concepts, including RITM-200M, NuScale, BANDI-60S, ACP100S, ACPR50S and Seaborg CMSR.

**Market outlook (CED p.44–45, p.62–63)**
- The market will keep growing, but it stays a niche, dominated by the developing world. Floating nuclear is "a niche within the niche".
- Karpowership's orderbook would raise global FPP capacity by about 50% (CED p.5).
- Risks the report highlights: fossil lock-in through long contracts, and crowding out of renewables. It prefers short contracts (CED p.57–58).

**Assessment tools (CED p.6–10, repeated p.64–68)**
- A 12-item criteria checklist covering World Bank standards, MARPOL, local law, comparison with the onshore alternative, oily water, cooling water, noise, underwater noise, bunkering, classification, bad weather (HAZOP) and EIA.
- A list of 19 warning signs, for example: older than 20 years, HFO without exhaust treatment, no OWS, visible black/grey/yellow smoke, dead fish, long lock-in contracts.

**Course relevance.** Use this as a short "applications of gas turbines and gensets" case study. Good angles: one ship carrying 21–24 gensets; Siemens SGT-800 combined cycle on a barge; LNG plus FSRU "power island"; why frequency and voltage matching matter at the shore connection.

### 2.7 Grid planning context

- **What exists in this group:**
  - wymhacks' generation-to-distribution grid picture: generating station at 11–25 kV, step-up for transmission, step-down to 120/240 V (WYM "Where are the Power Generators…", "But Why AC?");
  - the SGen-100A-2P framing of synchronous condensers for grid stabilisation with high renewable infeed (p.4);
  - the LMS100 grid-support options: PSS, synchronous condenser, high-inertia generator, black start (EIPC p.4 **[decoded]**);
  - CE Delft's points that FPPs can fill gaps where grid extensions are late and can balance variable renewables (CED p.20, p.58), and that the absence of a grid can make grid-extension capital cost decisive (CED p.57).
- **What is missing:** the EIPC file contains no Eastern Interconnection planning content, scenarios or transmission data. The source URL suggests a report "218-T4-Report-Final-Draft", but only its Appendix B (GE LMS100 brochure) was captured. **Recommendation:** re-acquire the actual EIPC report body if a grid-planning module is wanted.

---

## 3. Comparison tables: Siemens SGen range

### 3.1 Master table (latest edition of each document)

| Parameter | SGen-100A-4P | SGen-100A-2P | SGen-1000A | SGen-3000W |
|---|---|---|---|---|
| Poles / rotor | 4-pole, solid salient-pole (p.2) | 2-pole (p.2) | 2-pole (2012 p.1) | 2-pole (2008 p.2) |
| Speed, 50/60 Hz **[derived]** | 1,500 / 1,800 rpm | 3,000 / 3,600 rpm | 3,000 / 3,600 rpm | 3,000 / 3,600 rpm |
| Apparent power, 50 Hz | 25–70 MVA | 25–370 MVA | 165–350 MVA | up to 1,300 MVA (2021); cover says 540–1,300 MVA |
| Apparent power, 60 Hz | 25–65 MVA | 25–370 MVA | 165–310 MVA | up to 1,300 MVA (2021) |
| Design PF | 0.80–0.90 | 0.80 (50 Hz) / 0.85 (60 Hz) | 0.8–0.9 (2012) | 0.8 (50 Hz) / 0.85 (60 Hz) (2021) |
| Efficiency | up to 98.5% | up to 98.9% | >98.8% (2012); up to 98.94% (2008) | up to 99% |
| Terminal voltage, 50 Hz | 6.3–15.0 kV | 6.3–20 kV | 10.5–20 kV | up to 27 kV (2021) |
| Terminal voltage, 60 Hz | 6.3–13.8 kV | 6.3–20 kV | 13.8–18 kV | up to 26 kV (2021) |
| Cooling | Air: TEWAC, CACA or OAC. Rotor indirectly air-cooled | Air | Air, OAC or TEWAC | H₂ rotor and core, plus water-cooled stator bars |
| Insulation | MICALASTIC®, GVPI | GVPI | Class F, MICALASTIC® GVPI | Class F (VPI ground wall in 2008) |
| Excitation | Brushless standard (optional PMG); static via slip rings optional | not stated | Static or brushless | Bolt-on static (2021); static or brushless (2008) |
| Enclosure / environment | Welded casing, enclosure | −20 to +50 °C; C3 coating, C5-M optional | Indoor and outdoor; IP55 (2008) | IP64 (2008); outdoor capable |
| Weight | – | – | – | up to 425 t (50 Hz) / 390 t (60 Hz) |
| Cycling / life | "long service life" | up to 10,000 start/stop cycles | – | 10,000 start/stops without rotor removal |
| Typical use | Industrial CHP, waste-to-energy, biomass, paper mills; optional gearbox | GT/ST plants, oil and gas, retrofits, synchronous condensers, renewables | Combined-cycle plants with 256–350 MVA units | Large steam plants, single-shaft CCGT, peak to base load |
| Source pages | p.2–4 | p.2–4 | 2012 p.2–4; 2008 p.2–3 | 2021 p.2–3; H2-2008 p.2 |

### 3.2 Edition-to-edition changes (useful for "data drift" warnings)

| Item | Older edition | Newer edition |
|---|---|---|
| SGen-1000A PF | 0.85 (2008 p.2) | 0.8–0.9 (2012 p.3) |
| SGen-1000A efficiency | up to 98.94%, "record" (2008 p.2) | >98.8% (2012 p.3) |
| SGen-1000A enclosure | IP55 (IEC34-5), outdoor (2008 p.2) | "outdoor and indoor" (2012 p.3) |
| SGen-3000W range | 675–940 MVA (50 Hz), 600–1,270 MVA (60 Hz) (2008 p.2) | 540–1,300 MVA (cover); up to 1,300 MVA both frequencies (2021 p.1, p.3) |
| SGen-3000W voltage | 15–21 kV (50 Hz), 16–27 kV (60 Hz) | up to 27 kV (50 Hz), up to 26 kV (60 Hz) |
| SGen-3000W PF | 0.85 both | 0.8 (50 Hz) / 0.85 (60 Hz) |
| SGen-3000W blower | single **multi-stage** blower at turbine end | **1-stage** axisymmetric blower |
| SGen-3000W coolers | four vertical heat exchangers at turbine drive end | axial coolers integral to frame |
| SGen-3000W shaft seal | carbon-ring "Performance Plus™" seal | "low maintenance gland seals" |
| SGen-3000W excitation | static or brushless | bolt-on static |
| Brand / publisher | Siemens AG / Siemens Power Generation | Siemens Energy (spun off; "Siemens Energy is a trademark licensed by Siemens AG", 2021 p.4) |

### 3.3 Cooling-method ladder (for an animated "rating staircase" graphic)

| Step | Coolant in rotor and core | Coolant in stator winding | Siemens range in these files | Rating span |
|---|---|---|---|---|
| 1 | Air (indirect), salient pole | Air | SGen-100A-4P | 25–70 MVA |
| 2 | Air (direct/radial) | Air | SGen-100A-2P / SGen-1000A | 25–370 MVA |
| 3 | Hydrogen, 5–6 bar (about 14× air cooling performance) | Water (hollow conductors) | SGen-3000W | about 540/600–1,300 MVA |

(There is no Siemens hydrogen-only, indirectly cooled stator range in this source group.)

---

## 4. Visuals worth recreating

| Source and page | What it shows | Suggested treatment |
|---|---|---|
| WYM "Faraday's Law and Magnetic Flux" | B field through a loop; flux as B·A·cos θ | Animated loop tilting in a field, with a flux meter |
| WYM "Rotating Coil in a Fixed Magnetic Field" (based on Khan Academy / Mahesh Shenoy) | Coil at 4 positions with flux and EMF curves against time | Core animation: rotating coil linked to two traces, emphasising slope |
| WYM "Modern Power Plants: Flipping the Model" | Fixed coil with a field rotating A to B to C to D | Morph from rotating coil to rotating magnet |
| WYM "Single Phase AC Generator" | Bar magnet between two fixed coils, positions 1–4, current direction A/B | Simple 2D schematic with a bulb load |
| WYM "Three Phase AC Generator Concept" | 6-bundle stator (A1/A2, B1/B2, C1/C2) 120° apart, with three offset sine waves | Rotating N/S pole sweeping bundles, three waves drawn live, and a sum showing constant power |
| WYM "But Why AC?" | Three-phase step-up transformer, pole-mounted single-phase "can" transformer, grid with step up/down | Grid flythrough: 11–25 kV, step-up, transmission, step-down to 120/240 V |
| WYM "Components…" | Simplified turbine–shaft–magnet–stator schematic; photo of a Siemens SGen-3000W | Exploded 3D generator: DE/NDE, exciter, terminals, IPB, GSU |
| SGen100A-4P p.2 | Labelled salient-pole rotor: blower, exciter conductor, journal, shaft, coupling, pole winding support, coils, pole shoe, screws | Recreate as a labelled 3D rotor; contrast with a round rotor |
| SGen100A-4P p.3 | Generator cutaway: welded casing, MICALASTIC stator winding, salient-pole rotor, core, TEWAC/CACA/OAC coolers, brushless exciter with PMG, enclosure, terminal box | Labelled cutaway; animate the cooling air loop |
| SGen1000A-2012 p.2 / 2008 p.2–3 | 9-callout cutaway: GVPI winding, radial core cooling, radial rotor cooling, two blowers, aluminium endplate, RIGI-FLEX, spring core support, multi-zone cooling, collector housing | Airflow animation through the multi-zone path; spring mounts isolating twice-frequency vibration |
| SGen3000W-2021 p.2 | 7 callouts: water-cooled stator bars (hollow stainless steel), rotor rated for 10,000 starts, frame with integral coolers, gland seals, 1-stage blower, smaller footprint, common core | Dual-loop animation: H₂ gas loop and demineralised water loop |
| H2-2008 p.2 | Callouts: H₂ axial core ducts, rotor turns directly H₂-cooled, carbon seal ring, magnetic end shield (0.95 leading PF), four vertical H₂ coolers, multi-stage blower | Use for "why hydrogen" (14×) and the seal-oil system concept |
| SGen100A-2P p.3 | Data table for 50/60 Hz variants | Animated spec card; reuse for a 50 Hz vs 60 Hz comparison |
| EIPC p.2 (charts) | LMS100 SAC and DLE: output (MW) and heat rate (Btu/kWh and kJ/kWh) against inlet temperature, 0–120 °F | Recreate after verifying the original PDF; illustrates hot-day derate. Axis values are only partly recoverable |
| EIPC p.3 | Package layout, 73 ft (22.2 m) × 113 ft (34.4 m) **[decoded]**, with component list | Plan-view graphic of a GT-generator package |
| CED p.18, Fig. 1–2 | Self-propelled powership; unmotorised powerbarge | Side-by-side comparison card |
| CED p.29, Fig. 3 | Floating plant fuelled from shore storage (MAN) | Simple schematic |
| CED p.30, Fig. 4 | "Power island": powership plus FSRU (MOL) | Animated LNG to FSRU regas to engines to transformer to grid |
| CED p.31, Fig. 5 | UMAS projected marine fuel mix | Optional stacked area chart |
| CED p.40, Fig. 9 / p.41, Fig. 10 / p.44, Fig. 11 | Floating SMR units (RITM-200M OFPU, IAEA concept, CGN) | Brief montage only |
| CED p.49, Fig. 15 | Flue-gas train: DeNOx, then ESP, then FGD | Generic emissions-control sequence animation |
| CED p.50, Fig. 16 | CO₂ per kWh against efficiency for gas and other fuels | Recreate as a line chart; link efficiency to emissions |
| CED p.55, Table 13 / p.55, Table 14 | CO₂ g/kWh by supplier and fuel; land vs floating comparison | Bar chart against land benchmarks (coal 947–965, NGCC ~400, diesel 533) |
| CED p.57, Table 15 | ++/−− matrix of floating vs land plant (remote vs populated) | Simple heat-map graphic |

---

## 5. Conflicts, dated or questionable claims

### 5.1 Technical errors in the wymhacks article (use with care)

1. **"Actual speed slightly lower under load due to slip"** (WYM "Synchronous Speed"). Wrong for synchronous generators, which run exactly at 120f/P when locked to the grid. Slip belongs to induction machines. Do not reproduce.
2. **Units of B given as N/C, and flux as (N/C)·m²** (WYM "Faraday's Law"). N/C is the unit of electric field. Magnetic field is in tesla, and flux in webers.
3. **Inconsistent generator voltage:** "~11 kV to 25 kV" ("Where are the Power Generators") against "often 11,000V to 33,000V" ("Flipping the Model"). Siemens tables show 6.3–27 kV across the range (section 3).
4. **Flux equation written as Φ = NBA cos θ** ("Magnetic Flux and Voltage…") is inconsistent with its own eq. (2), Φ = BA cos θ. N belongs in the EMF (flux linkage), not the flux.
5. **"Coil starts with its area parallel to the field" at θ = 0** ("Voltage Equation Derivation"). With θ defined as the angle between the area vector and B, θ = 0 means the coil *plane* is perpendicular to B. The wording is confusing.
6. The single-phase section says the output "displays as a sinusoidal graph of **velocity** over time". This is a typo for voltage.
7. **"Nearly twice the power using only one additional wire"** for three phase versus single phase is a loose popular claim. The real conductor saving depends on the comparison basis. Present it qualitatively.
8. **"Large generators cannot use permanent magnets because they are too heavy"** is oversimplified. The more decisive reason given, adjustable field strength for voltage and var control, is the right one to stress.
9. **"Generating stations… create high-voltage AC"** and the pairing of solar farms with rotating generators: solar PV does not use rotating generators. This is a minor framing issue.
10. The **stator cooling conductor material** (hollow copper with demineralised water) conflicts with the Siemens 2021 fact sheet (hollow **stainless steel**, "no contact to copper"). Both designs exist in industry **[background]**, but for the SGen-3000W follow Siemens 2021.
11. Unsourced **SGen-3000W dimensions** (4.2–4.5 m by 10–12 m). Siemens does not publish them in these files.

### 5.2 Siemens document conflicts and dating

- **File-name traps:**
  - `scribd_sgen-1000a_nov14.txt` is the **2008** edition, not 2014.
  - `scribd_siemens_hydrogen_cooled_generators.txt` is the **2008 SGen-3000W** (H₂ plus water) brochure, not a hydrogen-only range. Its p.2 and p.3 are duplicates.
- **SGen-3000W 2008 vs 2021:**
  - ratings: 600–1,270 MVA vs up to 1,300 MVA, with a 540 MVA lower bound on the 2021 cover;
  - voltages: 60 Hz up to 27 kV in 2008 vs up to 26 kV in 2021; 50 Hz 21 kV vs 27 kV;
  - PF, blower stages, cooler layout, seals and excitation options also differ (section 3.2).
  - Always cite the 2021 fact sheet as current.
- **SGen-1000A 2008 vs 2012:** PF 0.85 vs 0.8–0.9, and efficiency "up to 98.94%" vs ">98.8%". The 2008 "world record" claim is a dated marketing statement.
- **Portfolio overlap:** the SGen-100A-2P (25–370 MVA, undated but newer) fully covers the SGen-1000A band (165–350 MVA). This suggests the 1000A branding was superseded. That is my inference; no file says so.
- **SGen-3000W cover range** of 540–1,300 MVA against its own table "up to 1,300 MVA" with no lower bound stated (2021 p.1 vs p.3). This is a minor inconsistency.
- **Rail-transport and "world class" claims** are marketing statements, not specifications.

### 5.3 EIPC file

- Mislabelled: it is a **GE LMS100 brochure** (2013), not an EIPC fact sheet. It has no grid-planning content.
- The font encoding is corrupted. Decoded values worth verifying before use:
  - output 105.8 MW (SAC) and 101.2 MW (DLE);
  - heat rate 7,877 / 7,816 Btu/kWh;
  - exhaust flow 497 / 488 lb/s;
  - NOx 25 ppm (15% O₂);
  - 3,600 rpm power turbine;
  - 20-stage compressor (6 LP plus 14 HP), 42:1 pressure ratio, 460 lb/s (209 kg/s);
  - 2-stage HPT, 2-stage IPT, 5-stage PT.
- The generator voltage is not recoverable. The fact sheet does list a 15 kV-rated generator breaker option.
- The fact sheet lists DLE output below SAC output, which is plausible, but verify it.
- "CF6-80 engines more than 100 million hours" and "F-technology units more than eight million hours" are 2013 vendor figures and are dated.

### 5.4 CE Delft internal inconsistencies and questionable statements

1. **Fleet counts:**
   - The summary says 24 powerships, 69 powerbarges and 2 nuclear, total 95 (p.5). Table 3 totals 94 (p.23).
   - Karpowership has "24" (p.21, p.23) but "owns and operates 25" (p.61).
   - Of Karpowership's 24 units, 7 are non-propelled (Fatmagul Sultan, AliCan Bey, Orhan Bey, Aysegul Sultan, Esra Sultan, Ela Sultan, Filiz Sultan; p.23–24). So calling all 24 "powerships" conflicts with the report's own definition.
2. **"Frequency 42 Hz"** for the Khan-class ships *Osman Khan*, *Onur Sultan*, *Orka Sultan* and *Orhan Ali Khan* (p.81, p.83, p.84, p.86) is almost certainly a data error. Grids run at 50 or 60 Hz, and the other classes list "50/60". **Do not reuse.** It could serve as a "spot the error" example in the frequency module.
3. **Diesel genset CO₂ given as "0.710~0.932 gCO₂/kWh"** (p.51). The unit is wrong; it should be kg/kWh, which is 710–932 g/kWh, consistent with Table 14's 533–930.
4. **Table 11 CO₂ factors** "3,762 / 3,436 / 3,651 kgCO₂/kg fuel" for HFO, MGO and LNG (p.53). These are implausible: the decimal comma is misused, and the values do not match typical factors **[background: about 3.1–3.2 for oil fuels, about 2.75 for LNG]**. Treat the derived Table 13 values with caution.
5. **Siemens efficiency** for the 600 MW SeaFloat is 61% in the text and Table 14 (p.54–55) but 60% in Table 12 (p.55). The label "54.18" (150–300 MW) shows false precision.
6. **Coal CO₂ range** is quoted three ways: 947–965 (p.47), 500–965 (Table 14, p.55) and 500–964 (p.54). The **grid-average benchmark** is labelled both "existing powerplants in 2018" (p.53) and "Asia (2030)" (p.54).
7. **Table 7** describes reciprocating ICEs as spark-ignited "from a plug" while listing diesel and fuel oil (compression-ignition) fuels (p.27). Gas turbines are also called "ICEs" (p.27).
8. **Flue-gas DeNOx** is described as "ammonia reacting with nitrogen gas" (p.49). It should be ammonia reducing NOx.
9. **"Green hydrogen… produced by hydrolysis of water"** (p.31) should be electrolysis. The abbreviations list gives "LFO = Low Fuel Oil" (p.11), which should be light fuel oil.
10. **IMO thresholds** are given as "often 400 GT" for the conventions (p.7, p.34) and "above 300 GT" for SOLAS (p.36). Both may be right for different instruments, but the report does not explain this.
11. **Sturgis** service is given as 1968–1976 in the text (p.19) and 1968–77 in Table 9 (p.43). *Akademik Lomonosov* is "two 35 MW(e)" in the text (p.40) and "38.5 MWe" in the table (p.43).
12. **Aysegul Sultan's ex-name is "Esra Sultan"** (p.107), yet Esra Sultan is listed separately as "laid up since 2016" while "since 2019 supplying Cuba" (p.115). This is contradictory.
13. Fact sheets count generators by **exhaust stacks visible in photos** (footnotes on p.83 and elsewhere), so generator counts are estimates.
14. **Kaya Bey** fact sheet: "It is therefore 100% clear and certain what exactly happened" (p.88) probably means the opposite (an editing error). "$229" for a fine is flagged by the authors themselves as likely wrong (p.88).
15. **Dated:** the market data is as of 2021–22. Statuses (South Africa appeal, Lebanon cut-off October 2021, laid-up ships), the Karpowership pipeline and the floating-nuclear "planned 2025" items will have moved on by 2026.
16. **Perspective:** the client is Oceankind, an ocean philanthropy, and the report is written to guide NGOs on whether to campaign. Its framing is environmental-risk oriented.

---

## 6. Suggested learning sequence and estimated depth

Assumes this group feeds an "AC generator" module plus a short applications segment. Times are minutes of finished narrated video.

| # | Segment | Core content | Main sources | Est. min |
|---|---|---|---|---|
| 1 | Where the generator sits in the grid | Generation, step-up, transmission, step-down; why AC (transformer, I²R) | WYM "Power Generation in the Grid", "But Why AC?" | 4–5 |
| 2 | Faraday's law and the rotating coil | Flux, EMF = −N dΦ/dt; 4-position animation; V = NBAω sin ωt | WYM sections 3–5 | 6–8 |
| 3 | Flip the model | Rotating field, stationary armature; four engineering reasons | WYM "Flipping the Model" | 3–4 |
| 4 | Single phase to three phase | 120° offsets, wave overlay, constant power, why not 6 phases | WYM single/three phase sections | 5–6 |
| 5 | Poles, speed and frequency | N = 120f/P; 2-pole 3,000/3,600 rpm vs 4-pole 1,500/1,800 rpm; gearbox for industrial units; correct the "slip" myth | WYM "Synchronous Speed"; SGen100A-4P p.2 | 4–5 |
| 6 | Excitation and voltage control | DC field, brushless (rotating rectifier, PMG) vs static (slip rings); AVR | WYM "Exciter", "Control"; SGen100A-4P p.2–3; SGen1000A p.2 | 4–5 |
| 7 | MVA, MW and power factor (needs external source) | Rated MVA at design PF (0.8/0.85); MW = MVA × PF; leading vs lagging; 0.95 leading capability; synchronous condensers, PSS | Siemens tables; H2-2008 p.2; SGen100A-2P p.4; EIPC p.4 + textbook | 6–8 |
| 8 | Inside a turbogenerator | Laminated core, spring mounting (twice-frequency vibration), bars and transposition, GVPI/MICALASTIC, Class F, RIGI-FLEX, DE/NDE, terminals and IPB | WYM "Components"; SGen1000A p.2; SGen3000W-2021 p.2 | 7–9 |
| 9 | Cooling: air, hydrogen, water | Losses to heat (about 1% of output); TEWAC/CACA/OAC; H₂ about 14× and lower windage, 5–6 bar, seals; water-cooled stator bars; rating staircase | SGen100A-4P p.3; SGen1000A p.2–3; H2-2008 p.2; SGen3000W-2021 p.2–3 | 7–9 |
| 10 | The Siemens SGen range as a case study | Comparison table, efficiency 98.5–99%, voltages 6.3–27 kV, references (Simmering, Jebel Ali, Ambarli, CHP plants), cycling (10,000 starts) | Section 3 tables | 5–6 |
| 11 | Generator inside a GT package (optional) | LMS100 package: 2-pole, 0.85 PF, brushless, TEWAC option, 10-minute start, hot-day derate curve | EIPC p.1–4 (verify decoded values) | 3–4 |
| 12 | Application spotlight: floating power plants | Powerships vs barges, gensets (up to 21–24 per ship), LNG/FSRU power islands, SeaFloat SGT-800 CC, efficiency/CO₂ vs land benchmarks, MARPOL/World Bank, case studies, risks; nuclear as a niche | CED p.5–10, 16–31, 46–59 | 8–12 |
| 13 | Recap and quiz | Include a "spot the error" item (42 Hz, slip) | – | 2–3 |

**Total: about 64–84 minutes.** Suggested split:
- Core AC generator module (segments 1–10): about 50–65 minutes.
- Optional add-ons (11–12): about 11–16 minutes.

**Prerequisites and dependencies**
- Segments 2–5 come before any generator construction content.
- Segment 7 should follow 6, because excitation is what controls reactive power.
- Segment 9 should follow 8.
- Segment 12 works best after the course's gas-turbine and combined-cycle modules, since it reuses those concepts (SGT-800 combined cycle, dual-fuel engines, efficiency to CO₂).

**Content to acquire before scripting:** an authoritative source on power factor and reactive capability curves, synchronisation (frequency, voltage, phase matching), and generator protection; the real EIPC planning report if a grid-planning segment is wanted; the original LMS100 PDF to confirm decoded numbers.
