# Research sheet H3: The electrical side of generation packages

Scope: 50 vs 60 Hz and conversion options; generator nameplate items; MV switchgear, generator circuit breakers and step-up transformers (GSU); what a package's electrical scope usually includes; synchronizing; reactive power and capability curves. Depth: what a trader needs to screen an offer and talk with a buyer's electrical engineer.

Compiled 2026-11-29. Downloads are in `video/sources/web3/` (file names given in brackets). Existing notes already cover some of this ground. This sheet cross-references them instead of repeating them:
- `notes/F_generators_misc.md` §2.1–2.4: synchronous speed (N = 120f/P), excitation, MVA/MW/PF, cooling ladder, insulation class (Siemens SGen data).
- `notes/D_products.md` §3.3: how each turbine model reaches 3,000 or 3,600 rpm (LM6000 PC vs PG/PH, LMS100, SGT-A35, SGT-800, heavy-duty frames).
- `notes/A_fundamentals.md`: a gearbox lets one design serve both 50 and 60 Hz and costs about 2% of turbine power (HB p.4).

Reliability flags used below:
- **[OEM]** manufacturer document or page (technical facts reliable; benefit claims are marketing).
- **[standard/agency]** IEEE, NERC, FERC, ISO.
- **[trade press]** dated article.
- **[forum]** engineer forum post. Use only as colour, never as a sourced number.
- **[pre-2020]** older than 2020: physics is unchanged, but check that product facts are still current.
- **[derived]** my arithmetic from sourced numbers.

---

## 1. Why turbines and generators are frequency-specific

### 1.1 The basic lock between speed and frequency
- A synchronous generator's output frequency is fixed by its shaft speed and pole count: N (rpm) = 120 × f / P. A 2-pole machine must turn at exactly 3,000 rpm for 50 Hz or 3,600 rpm for 60 Hz; a 4-pole machine at 1,500 or 1,800 rpm. There is no slip in a synchronous machine. (Already in `notes/F_generators_misc.md` §2.1, which also flags the wymhacks "slip" error.)
- Once the breaker closes, the grid holds the rotor at synchronous speed. Before closing, rotor speed sets the frequency; after closing, grid frequency sets the rotor speed. SEL puts it this way: once the generator breaker is closed, "the angular velocity of the rotating magnetic field is governed by the power system frequency". (SEL / M. J. Thompson, "Fundamentals and Advancements in Generator Synchronizing Systems", IEEE CPRE 2012, reprinted in an SEL collection 2019, https://selinc.com/api/download/9145 [sel_sync_9145.pdf] **[pre-2020; physics unchanged]**)
- The turbine side is also speed-specific. Compressor and turbine blading are designed to give rated torque at one speed. A control.com contributor writes that a GE Frame 6B must turn at about 5,100 rpm "because the axial compressor and turbine are designed to produce rated power output (torque) at that speed", which is why a reduction gearbox sits between turbine and generator. (control.com forum, "How does Gas Turbine Generator Output Change when GT Frequency Changes", https://control.com/forums/threads/how-does-gas-turbine-generator-output-change-when-gt-frequency-changes.41757/ **[forum; undated; page blocked when downloaded, so quoted from the search excerpt]**)

### 1.2 Three ways a turbine reaches generator speed (what to look for on an offer)
1. **Direct-drive heavy-duty frames.** The whole turbine turns at generator speed. These frames are built as separate 50 Hz and 60 Hz models (for example 9HA vs 7HA, SGT5 vs SGT6), and the 60 Hz model is roughly a scaled-down 50 Hz model. A 60 Hz frame cannot simply be "converted" to 50 Hz. (`notes/D_products.md` §3.3; `notes/A_fundamentals.md`: 50 Hz models are about 1.4–1.5× the output of their 60 Hz scaled siblings.)
2. **Geared units.** The turbine runs fast and a gearbox brings the speed down. Examples:
   - Solar Titan 130: power turbine max speed 11,220 rpm; epicyclic reduction drive to 1,500 rpm (50 Hz) or 1,800 rpm (60 Hz), driving a 4-pole salient-pole generator. (Solar Turbines, "Titan 130 Gas Turbine Generator Set, Oil & Gas Applications" data sheet, ©2009, hosted by a reseller [gps_titan130.pdf] **[OEM; pre-2020]**)
   - Kawasaki M1T-21 in the Stewart & Stevenson GTS-3200 set: turbine 22,000 rpm, output 1,800 rpm at 60 Hz. (Stewart & Stevenson, "GTS-3200 Gas Turbine Generator Set" spec sheet, ©2023, https://www.stewartandstevenson.com/wp-content/uploads/2024/06/38779-kc-3200-gts-spec-sheet-final-8.10.23.pdf [ss_kc3200_gts.pdf] **[OEM packager]**)
   - SGT-800 (6,600 rpm) and SGT-750 (6,100 rpm) use gearboxes; LM6000 PG/PH runs its LP spool at 3,930 rpm, so it needs a gearbox at either frequency. (`notes/D_products.md` §3.3)
   - TVA's new LM6000 units connect the gas turbine to the generator "through a speed reducing gearbox", with a clutch built into the gearbox (see §6.5). (SSS Clutch, "Case Studies: Tennessee Valley", case year 2022, https://sssclutch.com/en/case-studies/tennessee-valley [sss_tva.html] **[vendor]**)
3. **Aeroderivatives with a free power turbine at generator speed.** The gas generator spins at its own speed and a separate power turbine turns at 3,000 or 3,600 rpm to drive a 2-pole generator directly.
   - Baker Hughes offers the LM2500+ with "two options: low-speed power turbine (LM2500+) or high-speed power turbine (PGT25+)". Its 2025 datasheet lists the power-generation (low-speed PT) version for 50 Hz with a speed range of 1,500–3,150 rpm, and the high-speed mechanical-drive PT at 3,050–6,405 rpm. The LM2500 "Lean offshore" power package uses a "2-pole direct drive generator", "available for 50 and 60 Hz". (Baker Hughes, "PGT25 / LM2500" brochure, ©2025, https://dam.bakerhughes.com/m/3a189c2b916a5e01/original/PGT25-LM2500.pdf [bh_pgt25_lm2500.pdf] **[OEM]**)
   - **Uncertainty:** the 1,500–3,150 rpm figure is an operating-speed range from a datasheet table, not a single synchronous speed. Wikipedia and Baker Hughes product pages give 3,600 rpm for 60 Hz LM2500 power generation. Do not put "1,500 rpm" on screen for an LM2500 generator drive.
   - GE's TM2500 (LM2500-based trailer unit) "can be applied in either 60 or 50 Hz applications" (GE press release, "TM2500+", 2 Dec 2008 [ge_tm2500_upgrade.txt] **[OEM; pre-2020]**). GE Vernova's current TM2500 page publishes separate 50 Hz and 60 Hz ratings (for example TM2500 DLE 34.5 MW net at 50 Hz on the 50 Hz tab) (GE Vernova, "TM2500 aeroderivative gas turbine", accessed 2026-11-29, https://www.gevernova.com/gas-power/products/gas-turbines/tm2500 [gev_tm2500.html] **[OEM]**).
   - **Not verified:** a reseller listing (energy-xprt) reportedly says a TM2500+ "can be converted between 50 Hz and 60 Hz with no reduction gear". The page blocked download, so treat this as unconfirmed. If it is used at all, say "some sellers describe dual-frequency TM2500s; confirm with GE what the change involves".

### 1.3 Output changes with frequency even on dual-rated units
- Dual-rated units still have different ratings at 50 and 60 Hz, because the power turbine runs at a different speed. Examples already in notes: LMS100 112.9 MW (50 Hz) vs 115.8 MW (60 Hz); SGT-A45 41 vs 44 MW. (`notes/D_products.md` §3.3)
- In a listing for a dual-frequency TM2500 pair seen in search results, the figures were about 22 MW at 60 Hz and 19 MW at 50 Hz (ISO). These are a reseller's numbers and do not match GE's own current ratings. **[unverified dealer listing; do not use on screen]**

---

## 2. Converting between 50 and 60 Hz: options, time, cost, risk

No public source gives a reliable cost or schedule for a frequency conversion on a specific turbine model. The material below is the best public evidence, ranked by reliability. **Gap:** cost and duration figures need OEM or packager quotes.

### 2.1 Option A: change the gearbox (geared units only)
- **What it is:** keep the turbine at its design speed and fit a gearbox with a new ratio, so the output shaft turns at the new generator speed (for example 1,500 → 1,800 rpm for a 4-pole machine, or 3,000 → 3,600 rpm for a 2-pole machine).
- **Evidence:**
  - Solar's Titan 130 sheet lists the same epicyclic reduction drive family at "1500 rpm (50 Hz) or 1800 rpm (60 Hz)", which shows the frequency is set at the gearbox. (Solar Titan 130 sheet, ©2009 [gps_titan130.pdf] **[OEM; pre-2020]**)
  - GE 2017 catalog lists 6B.03 and 6F.03 as "50/60 geared". (`notes/D_products.md` §2.9 table and §3.3)
  - Caterpillar promotes gearbox gensets as a way to use one platform across 50 and 60 Hz regions (Cat white paper "The gearbox advantage in 50 Hz generator applications"; page blocked download, title only). **[OEM; not read in full]**
- **What else usually changes (standard practice):**
  - The generator: a 4-pole 60 Hz generator turned at 1,500 rpm produces 50 Hz but at about 5/6 of its voltage (see 2.3). Often the generator is swapped or re-rated.
  - Auxiliaries: AC motors (lube oil pumps, fans, starters), control power transformers, CTs and VTs, protection settings, AVR settings and the governor speed reference were all set up for the old frequency. A control.com contributor warns of "a rather long list of original 60 Hz equipment that may not like 50 Hz", including CTs, PTs and motors. **[forum; colour only]**
  - Paperwork: OEM approval, new performance guarantees, and a check that the new gear ratio and torque fall within the turbine and coupling limits.
- **Power cost of a gearbox:** about 2% of turbine power. (`notes/A_fundamentals.md`, HB p.4)
- **Size limit:** a GE patent states that with gas turbines above about 60 MW, step-down gearboxes "become very bulky and their cost is prohibitive". That explains why large units are direct-drive and frequency-specific. (US Patent 5,694,026, "Turbine generator set without a step-down gear box", USPTO, https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5694026 **[patent; pre-2020; found via search excerpt, not downloaded]**)
- **Risk:** medium. It is a well-understood mechanical change, but it touches the drive train, so it needs alignment, vibration checks, and a test run. Expect it to reset some warranty terms.

### 2.2 Option B: swap the generator
- **What it is:** where the turbine already produces the right shaft speed (for example a free power turbine that can run at 3,000 or 3,600 rpm), fit a generator built for the target frequency and voltage.
- **Why it can be needed even on "dual-frequency" turbines:** a generator is designed for one frequency and voltage. A 60 Hz 13.8 kV machine at 50 Hz will only make about 11.5 kV at the same flux (see 2.3). Grid codes and local switchgear in 50 Hz countries usually expect 11 kV class. GE's containerised TM2500 substation spec shows exactly this pairing: GSU secondary 13.8 kV at 60 Hz vs 11.5 kV at 50 Hz, with 42 MVA vs 35 MVA per TM2500. (GE Digital Energy, "Packaged Substations for TM-2500 Application" brochure GEA12798A, ©2014, https://www.gevernova.com/grid-solutions/products/brochures/eBOP-GEA12798A.pdf [gev_ebop.pdf] **[OEM; pre-2020]**)
- **Note the 42 vs 35 MVA [derived]:** 35/42 = 0.83, close to 5/6. That matches the rule that a machine run at 5/6 frequency at 5/6 voltage carries the same current and so about 5/6 of the MVA. It is a consistency check, not a GE statement.
- **Lead time and cost:** no public figure for a 30–60 MVA turbine generator found. Large generators are in the same stressed supply chain as transformers. PROENERGY, for example, says it keeps a "continual 2 GW slot reservation for generators, generator step-up transformers, and switchgear". (PROENERGY, "Turnkey Projects" brochure, Jan 2026, https://www.proenergyservices.com/wp-content/uploads/2026/01/PROENERGY-Turnkey-Projects-Brochure.pdf [proenergy_turnkey.pdf] **[vendor marketing]**)
- **Risk:** medium-high on schedule (generator availability), low-medium technically.

### 2.3 Option C: run the existing generator off-frequency at reduced voltage (re-rating)
- **Principle:** flux in the iron is set by volts per hertz. Run a 60 Hz machine at 50 Hz and voltage must drop by the same ratio (5/6) to keep the flux in limits. Same current at 5/6 voltage gives about 5/6 of the kVA.
- **Evidence:**
  - For motors, Nidec (US Motors) says 60 Hz motors can run on 50 Hz "if their voltage and horsepower ratings are appropriately reduced", with 50 Hz voltage at 5/6 of the 60 Hz rating and speed at 5/6. (Nidec Motor Corp., "50 Hz Operation of 60 Hz Motors", ProFacts, https://acim.nidec.com/motors/usmotors/TechDocs/ProFacts/50Hz-Operation-60Hz **[OEM; motor document used as an analogy; undated; found via search, not downloaded]**)
  - An Eng-Tips engineer gives the generator version: a 60 Hz 13.8 kV unit gives the same output at 50 Hz and 11.5 kV. Another forum poster says capacity falls to 5/6. **These conflict.** The truth depends on whether the turbine's shaft power or the generator's current is the binding limit, and on cooling (a self-ventilated generator turning 5/6 as fast also moves less cooling air). **[forum; conflicting]**
- **Trader takeaway:** "dual-frequency" on a generator nameplate or listing should be read as "has two ratings", never "same MVA at both". Ask for the 50 Hz and 60 Hz rating sheets.

### 2.4 Option D: static frequency converter (SFC)
- **What it is:** power electronics that rectify the generator's output to DC and invert it to the other frequency. The generator and turbine stay as they are.
- **Evidence of real projects:**
  - Hitachi Energy delivered four 20 MW PCS6000 SFCs that convert the output of Yamama Cement's existing 60 Hz generators to 50 Hz for a new production line. (Hitachi Energy, "Grid intertie solutions with static frequency converters", accessed 2026-11-29, https://www.hitachienergy.com/products-and-solutions/static-frequency-converters-sfc/grid-intertie-solutions-with-static-frequency-converters [hitachi_sfc_intertie.html] **[OEM; no date or cost given]**)
  - ABB's PCS100 SFC links 60 Hz and 50 Hz systems on the N'Kossa II offshore LPG vessel in Congo (two PCS100 units; search excerpt gives 1,650 kVA each). (ABB, "The right frequency: shifting power to and from 60 Hz to 50 Hz", undated article, https://library.e.abb.com/public/d740877ae3df4a73a9219f74305e49ac/2UCD401246-P_b%20PCS100%20SFC%20-%20Nkossa%20Project%20.pdf [abb_pcs100_sfc_nkossa.pdf] **[OEM]**)
  - ABB's SureWave brochure claims about 96% full-load efficiency for 250 kVA–10 MVA units. **[OEM marketing; small units]**
  - A 2003 ASME paper on converting a GE 7FA (175 MW ISO at 60 Hz) to 50 Hz lists the options: run the generator at 3,000 rpm; run at 3,600 rpm and add an external inverter; or run the turbine at 3,600 rpm with a gearbox to a 3,000 rpm generator. Only the abstract was found; its conclusions on cost are not available. (Sutherland, Barnes, McCourtie, "Conversion of a GE 7FA From 60 Cycle to 50 Cycle Generation", ASME IJPGC 2003, abstract via https://katalog.lib.cas.cz/KNAV/EdsRecord/edsair,edsair.doi...........0eab09a011d9158c7824ba65956b36df **[pre-2020; abstract only]**)
- **Trade-offs (standard engineering, no sourced numbers):** a few percent losses on every MWh, extra footprint and cooling, a large capital cost per MW, and harmonics to manage. It suits industrial islands and offshore. It is rarely economic for a grid-export power plant. The 96% figure suggests losses of about 4% at full load for small units **[derived from a marketing number]**.

### 2.5 Option E: aeroderivative power-turbine speed change
- For aeros with a synchronous-speed free power turbine (LM2500/TM2500, LMS100, SGT-A35 synchronous PT, SGT-A65), the power turbine is designed to run at either 3,000 or 3,600 rpm, so the frequency choice moves to the generator and controls. (`notes/D_products.md` §3.3; Baker Hughes 2025 brochure above)
- **What it involves:** governor/speed reference and control software, generator suited to the frequency and voltage (often a different generator, see 2.2), auxiliary motors, protection and metering settings, and OEM re-rating of output. The OEM documents found do not describe the work content, time or cost. **Gap.**
- **Caution:** this does not apply to an LM6000 PC/PD direct-drive unit, whose LP spool is the generator drive and runs at 3,600 rpm. A 50 Hz LM6000 uses a gearbox (and PG/PH need one at either frequency). (`notes/D_products.md` §2.2, §3.3)

### 2.6 Summary table for the video (qualitative; no sourced costs)

| Option | Applies to | Main work | Relative cost/time | Main risk |
|---|---|---|---|---|
| Gearbox change | Geared units (Titan, SGT-800, 6B/6F, small sets) | New gearbox, often generator, auxiliaries, controls | Medium | Drive-train fit, OEM sign-off |
| Generator swap | Units whose turbine can deliver the new speed | New generator + switchgear/GSU voltage changes | Medium-high (generator lead time) | Schedule |
| Re-rate at reduced voltage | Any synchronous generator | Settings, auxiliaries; accept about 5/6 voltage and MVA | Low | Lost output; non-standard voltage |
| Static frequency converter | Islands, offshore, industrial | Add converter between generator and load | High per MW plus ongoing losses | Losses, harmonics, footprint |
| Aero PT speed change | LM2500/TM2500, LMS100, SGT-A35/A65 | Controls, generator, auxiliaries, re-rating | Medium | OEM involvement |
| Direct-drive heavy-duty frame | 7HA/9HA, SGT5/SGT6, etc. | Not practical; buy the right frequency | — | — |

The "relative" column is engineering judgment, not sourced; on screen say "varies by unit and contract".

---

## 3. Generator nameplate and data sheet: what each item means

### 3.1 A real example: Brush BDAX 72-290ER (60 Hz turbine generator)
This electrical data sheet was filed with CAISO as part of a Pratt & Whitney Power Systems comment on reactive power. It is a good template for an on-screen "nameplate". (Brush Electrical Machines, "Electrical Data Sheet", dated 21 Jun 2011, within PWPS supplemental comments to CAISO, https://www.caiso.com/documents/pwpssupplementalcomments_reactivepowerrequirements_financialcompensation-issuepaper.pdf [caiso_pwps_reactive.pdf] **[OEM data; pre-2020; physics and format unchanged]**)

| Item | Value | What it tells a trader |
|---|---|---|
| Frame size | BDAX 72-290ER | Manufacturer's frame; lets an engineer find drawings and spares |
| Terminal voltage | 13.80 kV | Sets switchgear and GSU low-voltage side. 13.8 kV is a common 60 Hz value; 11 kV is common at 50 Hz |
| Frequency | 60 Hz | Must match the grid (see §2) |
| Speed | 3,600 rev/min | 2-pole at 60 Hz |
| Power factor | 0.850 | Rated PF; MW = MVA × PF |
| Standard | IEEE C50.13 | The design and test standard (IEC 60034-3 is the IEC counterpart) |
| Rated air inlet temperature | 15.0 °C | Rating basis; output changes with cooling-air temperature |
| Rated output | 70.528 MW, 82.974 MVA | 82.974 × 0.85 = 70.53 MW [derived check] |
| Reactances (Xd 240%, X'd 24.6%, X''d 17.6%) | — | Used by the buyer's engineer for fault and stability studies; X''d sets fault current and breaker duty |
| Short circuit ratio | 0.45 | Relates to stability margin |
| Inertia H | 0.83 kW·s/kVA | Inertia constant used in grid studies |
| Excitation current at rated load | 1,040 A at 213 V | Exciter/AVR sizing |
| Supporting curves listed | Output vs air inlet temperature; capability diagram; efficiency; open and short circuit curves; V-curves; negative sequence | These documents should come with any used generator |

### 3.2 Other nameplate items and typical values
- **MVA vs MW vs PF.** The generator's current (heat in the stator copper) and the exciter limit the MVA; the turbine limits the MW. Wikipedia's capability-curve article notes that in practice the prime mover is designed for less real power than the generator can carry, because the generator always has to deliver some reactive power. (Wikipedia, "Capability curve", accessed 2026-11-29, https://en.wikipedia.org/wiki/Capability_curve [wiki_capability_curve.html] **[encyclopedia]**). More detail in `notes/F_generators_misc.md` §2.1.
- **Typical rated PF values in sources:**
  - Brush BDAX above: 0.85 (60 Hz).
  - Siemens SGen ranges: 0.80 at 50 Hz and 0.85 at 60 Hz on several models (`notes/F_generators_misc.md` §2.1).
  - LMS100 generator: 0.85 (`notes/F_generators_misc.md`).
  - Stewart & Stevenson GTS-3200: "load application capacity 0.8 PF", 3,200 kW from a 4,000 kVA alternator (3,200/4,000 = 0.8 [derived]) (S&S 2023 sheet).
- **Voltage.**
  - Package generators in the 10–60 MW class are usually medium voltage: Titan 130 "6,600 to 13,800 VAC" (Solar 2009); LM6000 generator 13.8 kV at 60 Hz (`notes/D_products.md` §2.2); TM2500 13.8 kV (60 Hz) / 11.5 kV (50 Hz) (GE 2014 eBOP brochure).
  - Small sets may be 480 V or 13.8 kV (S&S GTS-3200).
- **Speed and poles.** 2-pole (3,000/3,600 rpm) for most aeros and heavy-duty units; 4-pole (1,500/1,800 rpm) for many industrial geared sets. Titan 130 uses a "salient pole, 3 phase, 6 wire, wye connected, synchronous" generator (Solar 2009). S&S GTS-3200 uses a 4-pole Kato or Leroy-Somer alternator at 1,800 rpm (S&S 2023).
- **Cooling.** The enclosure code tells you how the machine is cooled and how sensitive it is to site conditions:
  - Open drip-proof (ODP) or open-ventilated: cheapest, takes in site air.
  - TEAAC/CACA: closed air circuit, air-to-air cooler.
  - TEWAC: closed air circuit, air-to-water cooler (needs cooling water).
  - Hydrogen and water cooling for large frames.
  Solar offers ODP, TEAAC and TEWAC on the Titan 130 (Solar 2009). Air-cooled ratings reach about 370 MVA on Siemens SGen-100A-2P (`notes/F_generators_misc.md` §2.3).
- **Insulation class and temperature rise.** "Class F insulation, Class B rise" is the common combination: the insulation is rated for a higher temperature (F, 155 °C) than the machine runs at (B rise). That margin is a life and overload reserve. Examples: Titan 130 "NEMA Class F insulation, Class B temperature rise" (Solar 2009); LMS100 generator NEMA Class F with Class B rise (`notes/F_generators_misc.md` §2.2). Kato's brochure (blocked download, search excerpt only) describes Class H insulation run at Class B rise. **[the 155 °C class temperature is standard engineering, not from a downloaded source]**
- **Excitation type.**
  - Brushless: an exciter and rotating rectifier on the shaft, often with a permanent-magnet generator (PMG) pilot. Typical on package units: Titan 130 "permanent magnet generator exciter"; S&S GTS-3200 "brushless ... PMG"; LM6000 and LMS100 brushless (`notes/D_products.md`, `notes/F_generators_misc.md`).
  - Static: DC fed through slip rings from a thyristor rectifier. More common on large frames (`notes/F_generators_misc.md` §2.1).
  - Why a trader cares: brushless means no brushes to maintain. Static means faster response but slip-ring maintenance. The AVR model and its settings matter for grid-code compliance (see §6).
- **Rating basis temperature.** The Brush sheet rates at 15 °C inlet air and supplies an "output vs air inlet temperature" curve. IEC 60034-3 has a section for generators for combustion gas turbines with "base capability" and "peak capability" ratings tied to coolant temperature (IEC 60034-3 contents, via search). **Gap:** the actual C50.13 base/peak definitions were not accessible (the standard is paywalled).

### 3.3 What to ask for with a used generator (standard practice)
Nameplate photo; electrical data sheet; capability curve; open-circuit and short-circuit test curves; last insulation resistance and polarization index (PI) readings; partial-discharge or hipot results if available; rewind history; exciter and AVR model; bearing inspection records. The Brush sheet's list of curves (§3.1) is a good checklist. The test names are standard practice; no source gives acceptance values here.

---

## 4. Medium-voltage switchgear, generator circuit breakers and GSUs

### 4.1 The electrical chain from generator to grid (single-line in words)
Generator terminals → (bus duct; isolated-phase bus on large units) → generator circuit breaker (GCB) or MV switchgear breaker → generator step-up transformer (GSU) LV winding → GSU HV winding → HV breaker/disconnects in the substation → point of interconnection. A unit auxiliary transformer usually taps off between generator and GSU to feed the plant's own motors. GE's description of a "conventional" substation for a TM2500 lists: PCR control building, collector bus, MV auxiliary transformer, GSU with monitoring, and an HV substation with circuit breaker, disconnect switch and PTs, and surge arrester. (GE 2014 eBOP brochure [gev_ebop.pdf] **[OEM; pre-2020]**)

### 4.2 Generator circuit breakers (GCBs)
- **What makes a GCB special:** it sits between generator and GSU, where fault currents are very high and have a large DC component, because generator reactance is mostly inductive (high X/R ratio). Generator breakers are tested to a dedicated standard: IEEE C37.013, now the dual-logo IEC/IEEE 62271-37-013:2021, covering generator breakers from 1 kV to 38 kV. (IEC webstore, "IEC/IEEE 62271-37-013:2021", https://webstore.iec.ch/publication/63042 **[standard listing, via search]**)
- **Why a plant uses one (vendor-stated benefits, treat as marketing):**
  - GE Vernova: GCBs give "increased availability, enhanced protection and simplified operations", for plants "from 50 MW to 1,500 MW", with ratings to 30,000 A naturally cooled and 40,000 A with enhanced cooling, and "3,000+ GCB installations". (GE Vernova Grid Solutions, "Generator Circuit Breakers", accessed 2026-11-29, https://gevernova.com/grid-solutions/HVMV_Equipment/catalog/Generator_CircuitBreakers.htm [gev_gcb.html] **[OEM marketing]**)
  - The practical reason, as standard practice: with a GCB, the generator can be synchronized and tripped on the MV side while the GSU stays energized and keeps feeding plant auxiliaries from the grid through the unit auxiliary transformer. It also clears generator-fed faults faster, which protects the GSU.
- **Sizes relevant to the learner's range:**
  - Siemens GMSG-GCB: draw-out vacuum generator breakers in standard metal-clad switchgear, rated 15 kV, for "10 MW to 80 MW machines", short-time withstand up to 63 kA, continuous current up to 4,000 A fan-cooled, meeting IEEE C37.013. (Siemens, "GMSG-GCB circuit breakers", accessed 2026-11-29, https://www.siemens.com/en-us/products/medium-voltage-power-distribution/gmsg-gcb-circuit-breakers/ [siemens_gcb.html] **[OEM]**)
  - Siemens 3AH36/37/38: IEC/IEEE-tested generator breakers up to 500 MVA and 110 kA (same page). **[OEM]**
  - This means a 10–80 MW aero or industrial unit can use a generator breaker in a normal-looking 15 kV switchgear lineup. Large frames need dedicated high-current GCBs.

### 4.3 Medium-voltage switchgear
- **What it is:** metal-clad cabinets holding breakers, protection relays, CTs/VTs and metering, usually 5–38 kV class. On a package it carries the generator breaker, the auxiliary feeders and the protection relays.
- **On mobile units:** the TM2500 trailer layout includes switchgear and a control house (`notes/G_products_supplement.md`, TMB p.5).
- **Supply chain:** Wood Mackenzie data (via POWER) put switchgear lead times at an average of 44 weeks in Q2 2025. Circuit-breaker prices were up 47% since 2021 and MV switchgear up 50%. HV switchgear and MV breakers "are running short, too". (POWER magazine, Sonal C. Patel, "Transformers in 2026: Shortage, Scramble, or Self-Inflicted Crisis?", 2 Jan 2026, https://powermag.com/transformers-in-2026-shortage-scramble-or-self-inflicted-crisis/ [powermag_transformers2026.html] **[trade press citing WoodMac / ACP Sept 2025 report]**)

### 4.4 Generator step-up transformers (GSUs)
- **What it does:** steps the generator voltage (11–13.8 kV for package units) up to transmission voltage (for example 115–138 kV, or up to 500 kV). One GSU per unit, or one per pair of units.
- **Example size:** GE's packaged TM2500 substation uses 2 × 42 MVA GSU containers at 60 Hz (13.8 kV secondary) feeding a 145 kV-class GIS (138/115 kV at 60 Hz; 132/110 kV at 50 Hz), 40 kA short-circuit rating, 650 kV BIL. GE claims site installation and commissioning fall "from 3-4 months to 3-4 weeks" and site installation cost by "up to 50%". (GE 2014 eBOP brochure **[OEM; pre-2020; the time and cost claims are marketing]**)
- **Lead times and prices: the biggest electrical schedule risk.**
  - Wood Mackenzie Q2 2025: GSUs about 144 weeks (about 2.8 years) and power transformers 128 weeks (about 2.5 years). Lead times for both have "consistently exceeded 100 weeks ... since 2023". (EEPower, "Transformer supply chain woes persist as energy demand grows", 27 Aug 2025, https://eepower.com/market-insights/transformer-supply-chain-woes-persist-as-energy-demand-grows/ [eepower_transformer.html] **[trade press citing WoodMac]**)
  - Demand for GSUs rose 274% from 2019 to 2025; power transformers 116%. WoodMac projects a 30% supply deficit for power transformers in 2025. (EEPower 2025; POWER 2026)
  - Prices since 2019: GSUs +45%, power transformers +77%. (POWER, 2 Jan 2026)
  - **Conflicting figures:** one search summary quoted 143 weeks for GSUs in Q2 2025 (a slight quarter-on-quarter fall), and one article claimed GSU lead times "surpassed 160 weeks by Q1 2026". The 160-week figure is uncorroborated. Use "about 2.5–3 years (WoodMac, Q2 2025)".
  - **Counter-view:** POWER notes "some brokers suggest there is no real shortage and that, if there is a crisis, it stems from procurement blinders", meaning remanufactured and stock units exist for buyers willing to adapt specifications. (POWER, 2 Jan 2026) This is directly relevant to a trader: used and refurbished GSUs are a tradeable item.
  - Tariffs: POWER reports tariffs of up to 50% on some transformer imports and expanded Section 232 steel and aluminium duties, raising costs for imported units and for domestic makers using imported electrical steel, cores and copper. (POWER, 2 Jan 2026)
- **Trader takeaway:** a turbine package that comes with its own GSU and switchgear (new or documented used) can be worth far more than the turbine alone, because the GSU can take longer to get than the turbine.

---

## 5. What a package's electrical scope usually includes

No standard industry scope matrix exists. Scope varies by vendor and contract, so always read the scope and exclusions lists. The pattern from sources:

### 5.1 Usually inside the "package"
- Generator with exciter/AVR, on its own skid or a common base. Titan 130 package examples include: generator; solid-state voltage regulation; generator control with automatic synchronization (manual synchronization optional); kW control option; generator bearing and winding temperature monitoring; 120 VDC battery and charger; direct-drive AC start system. (Solar Titan 130 sheet ©2009 **[OEM; pre-2020]**)
- Unit control system and generator protection relays. GE's LM6000 ratings exclude balance of plant ("balance of plant equipment excluded"), which shows how narrow the core package is. (GE LM6000 product information via search excerpt, https://www.gevernova.com/gas-power/products/gas-turbines/lm6000 **[OEM]**)
- On mobile units (TM2500): switchgear and control house travel on the trailers (`notes/G_products_supplement.md`).

### 5.2 Often optional, or in "electrical balance of plant" (eBOP)
- Generator breaker / MV switchgear lineup (sometimes in the package, sometimes eBOP).
- GSU transformer; HV breaker, disconnects, surge arresters; auxiliary transformer; MCC and LV switchgear; DC system for the whole plant; grounding; cable; plant protection and control building.
- GE sells these as a separate "packaged substation" (GSU, GIS, CTs/VTs, disconnects, protection and control, HMI) (GE 2014 eBOP brochure).
- In utility EPC tenders the GSU often has its own owner specification: for example Entergy's CCGT RFP scope book carries "Attachment A-21 – GSU Transformer Specification". (Entergy, "Appendix B-5 – BOT Scope Book", 2020 RFP, https://rfp.entergy.com/ENTRFP/SEND/2020ETICCGTRFP/Documents/04282020/Appendix%20B-5%20-%20BOT%20Scope%20Book.pdf [entergy_bot_scope.pdf] **[utility RFP]**)

### 5.3 Turnkey offers bundle it all
- PROENERGY's turnkey brochure bundles the aero engine, generator package, GSUs, switchgear and BOP. Its PE6000 rating is quoted as net output of 48,972 kW per unit, with "auxiliary loads ... and generator step-up transformer (GSU) losses measured at the high-voltage bushings", and delivery voltage up to 500 kV. (PROENERGY Jan 2026 brochure **[vendor marketing]**)

### 5.4 The measurement-point trap (trader-critical)
The same unit can be quoted at three different "outputs":
1. **gross at generator terminals:** Solar quotes Titan 130 efficiency "measured at generator terminals" (Solar 2009); GE catalog aero ratings are gross at terminals (`notes/D_products.md`);
2. **net of auxiliaries** (GE LMS100 factsheet net plant);
3. **net at the GSU high side**, after transformer losses (PROENERGY above).
Always ask "MW measured where, at what ambient, at what PF?" before comparing offers.

---

## 6. Synchronizing to the grid

### 6.1 What synchronizing means
Before the breaker closes, the generator's voltage must match the grid's in **magnitude, frequency and phase angle** (phase rotation is checked once at commissioning). Operators use a synchroscope; modern plants use an automatic synchronizer with a sync-check relay (device 25) as a second, independent check.
- A synchroscope pointer at 12 o'clock means in phase. Clockwise rotation means the generator is fast. A synchroscope turning at 4 rpm equals 0.067 Hz slip. (SEL/Thompson 2012 **[pre-2020]**)
- Automatic synchronizers pulse raise/lower signals to the governor and exciter until the generator is inside the acceptance window, then issue a close command timed for the breaker's closing time. (SEL/Thompson 2012)

### 6.2 The limits (IEEE C50.12 / C50.13)
The generator standards say machines "shall be designed to be fit for service without inspection or repair after synchronizing that is within the limits":
- breaker closing angle **±10°**;
- generator voltage **0 to +5%** relative to the system (generator equal or slightly higher, never lower);
- frequency difference (slip) **±0.067 Hz**.
(IEEE PSRC Working Group J20, "Practices for Generator Synchronizing Systems", April 2024, https://pes-psrc.org/kb/report/119.pdf [psrc_j20_sync.pdf] **[standard body report]**; same limits in SEL/Thompson 2012)
- In practice wider slip limits are often used, because prime-mover control is "not fine enough to reliably achieve a 0.067 Hz slip". Mechanically, a small positive slip (generator slightly fast) is preferred, so the drive-train lash stays taken up in the forward direction and the unit does not trip on reverse power right after closing. (SEL/Thompson 2012)

### 6.3 What goes wrong with a bad synchronization
- The rotor is snapped into step with the grid, creating transient torque on shafts, couplings and gearboxes, with "instantaneous and/or cumulative fatigue damage". (SEL/Thompson 2012)
- Current: at 180° out of phase the voltage across the breaker is 2 per unit. J20's worked example (Xd'' 0.20 pu, GSU 0.10 pu, system 0.033 pu) gives 6 pu current, more than the 5 pu of a three-phase fault at the generator terminals, which is the design bracing limit. (IEEE PSRC J20, 2024)
- J20 reports "an increasing number of reported out-of-phase synchronizing events that have damaged generators and generator step-up transformers". One GSU had a phase-to-ground fault after a 180° event and was destroyed by a second one. Breakers can also fail to interrupt, because the DC offset delays current zeros. (IEEE PSRC J20, 2024)
- **Trader relevance:** an out-of-phase sync event in a used unit's history is a red flag for generator, coupling, gearbox and GSU condition. Ask for event logs and post-event inspection reports.

### 6.4 Island mode (brief)
Islanded data-center plants have no grid to synchronize to; the units set frequency themselves. Example spec: S&S GTS-3200 holds frequency within ±4.5% transient for a 100% block load and ±0.3% steady state (ISO 8528-5). (S&S 2023 **[OEM packager]**)

### 6.5 Synchronous condenser mode (an extra revenue/value angle)
- With a clutch between turbine and generator, the generator can stay synchronized with the turbine stopped, supplying or absorbing reactive power only.
- TVA put 10 LM6000 units in service with SSS 240T clutches integrated into the gearbox. TVA expects 2–4 units to run continuously as synchronous condensers when not generating, and 16 more units at Kingston (up to 850 MW). (SSS Clutch case study, 2022 **[vendor]**)
- The first LM6000 used as a synchronous condenser was at ATCO Power's Poplar Hill, Alberta; GE retrofitted the clutch module on site over about 30 days (GE press release 2003, reported by Power Engineering; page blocked download, search excerpt only). **[pre-2020; vendor]**

---

## 7. Reactive power and capability curves (trader depth)

### 7.1 Plain-language model
- **Real power (MW)** does the work; the turbine supplies it.
- **Reactive power (MVAr)** keeps voltage up in the grid; the generator's field (excitation) supplies or absorbs it. Raising field current makes the machine **over-excited** (exports vars, lagging PF). Lowering it makes the machine **under-excited** (absorbs vars, leading PF). (`notes/F_generators_misc.md` §2.1)
- **MVA** is the vector combination: MVA² = MW² + MVAr² [standard relation]. At 0.85 PF a unit making 70.5 MW also makes about 43.7 MVAr at full rating (82.974 MVA) [derived from the Brush sheet].

### 7.2 Reading a capability curve (the "D-curve")
The curve is drawn on MW (horizontal or vertical) vs MVAr axes. It has three boundaries:
1. **Field heating limit** (top, over-excited): rotor winding current caps how many vars can be exported.
2. **Armature heating limit** (outer arc): stator current caps MVA. It is a circle centred on the origin.
3. **Under-excited limit** (bottom, absorbing vars): with low field current, leakage flux heats the stator core ends. On cylindrical-rotor machines this end-core heating, not stator current, sets the boundary.
The field and armature limits meet at the rated MVA and rated PF point. (Wikipedia "Capability curve", accessed 2026-11-29; SEL and patent material via search **[encyclopedia; standard engineering]**)
- Plus a **turbine limit**: a vertical line at the prime mover's maximum MW, which moves with ambient temperature. Wikipedia's illustration places the PF ticks at 0.85 lagging and 0.95 leading. (Wikipedia, accessed 2026-11-29)
- A Siemens 2008 brochure says a magnetic end shield lets one model run at rated MVA down to 0.95 under-excited PF (`notes/F_generators_misc.md` §2.1 **[pre-2020]**).

### 7.3 What grid rules require (US)
- **FERC pro forma LGIA (Order 2003):** large generators must be designed to "maintain a composite power delivery at continuous rated power output at the Point of Interconnection at a power factor within the range of 0.95 leading to 0.95 lagging", unless the transmission provider sets something else. Synchronous generators meet it with their inherent dynamic reactive capability. (FERC Order No. 827, 155 FERC ¶ 61,277, issued 16 June 2016, citing Order 2003, https://www.ferc.gov/sites/default/files/2020-04/E-1_0.pdf [ferc_order827.pdf] **[agency; pre-2020; the search did not confirm later amendments]**)
- Order 827 extended a 0.95/0.95 dynamic requirement to new non-synchronous (wind, solar) generators, measured at the high side of the generator substation, effective 21 Sept 2016. (FERC Order 827; CAISO white paper)
- **Regional variation:** CAISO states synchronous generators must deliver rated output "at the terminals of the Electric Generating Unit at a power factor within the range of 0.95 leading to 0.90 lagging", verifiable from the capability curve. CAISO asks for capability curves at stated temperatures (its example: curves at 25 °C and 50 °C, with 40 °C as the operating temperature) and uses the most conservative one if there is no agreement. (CAISO, "Evaluation of Generator Reactive Capability" white paper, 4 Oct 2019, https://www.caiso.com/Documents/EvaluateGeneratorReactiveCapability-WhitePaper.pdf [caiso_reactive_wp.pdf] **[ISO; pre-2020]**)
- **Conflict to flag:** FERC's default is 0.95/0.95 at the point of interconnection; CAISO's is 0.95 leading / 0.90 lagging at the generator terminals. Both are "correct" in their context, so on screen say "typically around 0.95 leading to 0.90–0.95 lagging, set by the grid operator".
- **Verification:** NERC MOD-025-2 requires owners to verify and report generator gross and net real and reactive capability (and synchronous condenser capability) for planning models. A NERC task force white paper (2019) warns that staged tests can "severely" underestimate reactive capability if the unit never reaches its limits. (NERC, MOD-025-2, https://www.nerc.com/pa/Stand/Reliability%20Standards/MOD-025-2.pdf; PPMVTF white paper, via search **[standard/agency; MOD-025-3 adopted by the NERC Board Aug 2023 per search; current regulatory status not confirmed]**)

### 7.4 Why this matters in a trade
- A generator whose rated PF is 0.90 or 0.95 has less var range than a 0.85 machine of the same MW. It may not meet a utility's 0.90-lagging requirement at full MW without derating MW or adding capacitor banks or a STATCOM. Before quoting a buyer, check the generator PF against the interconnection requirement.
- The GSU absorbs vars too, so the PF at the generator terminals must be wider than the PF required at the high side. CAISO notes the generator PF is "typically ... less than or equal to 0.95 in order to meet the power factor requirement at the high side of the step-up transformer". (CAISO 2019)
- Data-center islanded systems have no utility PF rule, but the generators must still supply all the site's reactive load (transformers, motors, UPS front ends). An under-sized MVA rating limits the real MW the site can draw. **[standard engineering]**

---

## 8. Key takeaways for a trader

1. **Frequency is a gating item, not a detail.** Check 50/60 Hz first. Large direct-drive frames (7HA/9HA, SGT5/SGT6) are effectively not convertible. The priority list prefers 60 Hz for a reason. (§1.2)
2. **"Dual-frequency" means two ratings, not one.** Output and generator MVA are lower at 50 Hz on most dual-rated units (LMS100 112.9 vs 115.8 MW; TM2500 GSU 35 vs 42 MVA). (§1.3, §2.2)
3. **Conversion paths exist for geared units and synchronous-PT aeros**: gearbox change, generator swap, re-rate at about 5/6 voltage, or a static frequency converter. All need OEM involvement. No public source gives reliable cost or time, so treat any seller's conversion promise as a claim to verify. (§2)
4. **Read the nameplate like a spec sheet:** MVA, MW, PF, kV, Hz, rpm/poles, cooling (ODP/TEAAC/TEWAC), insulation class/rise (F/B is typical), excitation (brushless/PMG vs static), rating temperature, standard (IEEE C50.13 / IEC 60034-3). MW = MVA × PF. (§3)
5. **Ask where MW is measured:** gross at terminals, net of auxiliaries, or net at the GSU high side. The differences are several percent. (§5.4)
6. **The GSU can be the long pole.** GSU lead times were about 144 weeks (WoodMac Q2 2025) and prices about 45% above 2019. Switchgear was about 44 weeks. A package with its GSU and switchgear has real extra value. (§4.4, §4.3)
7. **Scope varies.** The generator and its controls are nearly always in the package. The GCB/MV switchgear, GSU and substation are often optional or eBOP. Compare offers line by line against the exclusions list. (§5)
8. **Sync history is a condition signal.** IEEE limits are ±10°, 0 to +5% voltage, ±0.067 Hz. An out-of-phase event can damage generator, gearbox and GSU. Ask for event logs. (§6)
9. **Reactive capability can make or break an interconnection.** Check the generator PF and capability curve against the grid operator's requirement (FERC default 0.95/0.95 at POI; CAISO 0.95 leading / 0.90 lagging at terminals). (§7)
10. **Clutch-equipped units can earn as synchronous condensers** (TVA LM6000 example), which adds value to some packages. (§6.5)

---

## 9. Gaps and uncertainties

- **No public cost or duration data for 50↔60 Hz conversions** of named models (LM6000, LM2500/TM2500, Titan, SGT-800). The USP&E "conversion guide" page was blocked (Cloudflare) and is a consultant's marketing piece in any case. Needs OEM or packager quotes.
- **TM2500 conversion without a gearbox:** asserted by a reseller listing, not verified from a GE document.
- **IEEE C50.13 base/peak rating definitions and rating-temperature basis:** standard paywalled. Only the IEC 60034-3 table of contents was seen.
- **Generator lead times and prices** (as opposed to GSUs): no dated public figure found.
- **Generator-at-50 Hz derating:** forum sources conflict (same output vs 5/6). Use the volts-per-hertz principle qualitatively and say "OEM re-rating required".
- **Dated sources:** Brush data sheet (2011), Solar Titan 130 sheet (2009), GE eBOP brochure (2014), GE TM2500+ release (2008), SEL synchronizing paper (2012), CAISO white paper (2019), FERC Order 827 (2016). The physics and regulatory principles hold. Product-specific numbers should be checked against current OEM sheets before going on screen.
- **Isolated-phase bus, auxiliary transformer sizing, protection relay functions:** described as standard practice only; no specific numbers sourced.
