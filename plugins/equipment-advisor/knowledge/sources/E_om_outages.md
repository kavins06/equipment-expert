# E. Operations, maintenance, outages and steam turbine-generators: study notes

Group E covers three source files. They are working-level magazine and catalog material: case histories, user-group findings, OEM bulletins and maintenance philosophy. They are not textbooks. Use them for the "what actually goes wrong in the field and how plants deal with it" part of the course. The thermodynamics and design fundamentals should come from the other source groups.

**Citation keys used below**
- **HB** = `ccj_2018_outage_handbook.txt` (page numbers are the PDF page markers)
- **AERO** = `ccj_aero_om_focus_81.txt`
- **EPRI** = `epri_steam_turbine_generators_2017.txt`

All numbers below come from the sources. Anything marked *(vendor claim)* comes from an advertisement or a supplier's own presentation and has not been checked independently.

---

## 1. Source inventory

### HB: COMBINED CYCLE Journal, Number 53 (2Q/2017), "2018 Outage Handbook" issue
- **Publisher:** PSI Media Inc (a Pearl Street company), Las Vegas. Editor Robert G Schwieger Sr (HB p.3).
- **Year:** The cover says "2018 Outage Handbook". Every page footer says "Number 53, Second Quarter 2017" (HB p.1, p.3). Treat the content as 2017.
- **Type:** A trade quarterly with about 108 pages. Roughly 40% is advertising and a vendor buyers' guide (HB p.102–108).
- **Main technical articles:**
  - Best Practices Awards plant profiles: Effingham, Nueces Bay/Barney Davis, Athens, Green Country, Woodbridge (HB p.4–27)
  - 7F turbine-wheel crack inspection (HB p.28–30)
  - Clyde Maughan on stator-bar insulation design and O&M (HB p.32–42)
  - Reverse osmosis design and care (HB p.44–56)
  - Siemens V-frame user conference (HB p.57–61)
  - Relu Ilie on how GE's generator maintenance document GEK 103566 has evolved (HB p.62–63)
  - Startup automation (HB p.64–65)
  - Pasadena LM6000 aero combined cycle (HB p.66–67)
  - SCE battery plus LM6000 hybrid (HB p.68–71)
  - Western Turbine Users (WTUI) 2017 LM6000 and LMS100 breakouts (HB p.72–84)
  - EPRI inlet air filter selection (HB p.88–91)
  - NV Energy Silverhawk cold-reheat piping failures (HB p.92–94)
  - Frame 5 forced outage, upgrade and gas-only conversion (HB p.95–99)
  - Liquid-fuel coking and Mark V communication overload (HB p.100–101)
- **Relevance:** High for GT inspections, generator insulation, failure case studies, outage execution and plant-level O&M practice.
- **Best for:**
  - The generator stator-insulation primer, with 27 failure photos
  - The 7F wheel inspection article
  - The GEK 103566 maintenance-philosophy history
  - Three complete root-cause stories: Silverhawk piping, the Frame 5 bucket failure, and the trips on Effingham's exhaust-pressure switches
  - Filter economics
  - Condenser performance monitoring (CDVD)

### AERO: COMBINED CYCLE Journal, Number 81 (2025), aeroderivative O&M focus
- **Publisher:** PSI Media Inc. General manager Scott G Schwieger. Robert Schwieger Sr is now Editor Emeritus (AERO p.3).
- **Year:** 2025. It reports on events from 2024: WTUI 33, EHF 2024, ABHUG 2024, FT8 Users Group 2024 and the ProEnergy conference PEC2024.
- **Type:** A trade magazine with about 108 pages. It is heavy on advertising, and there is a lot of WTUI conference logistics on p.6–25, which can be skipped.
- **Main technical articles:**
  - WTUI 33 breakout findings for LM2500, LM6000 and LMS100, from GE, the authorized service providers (ASPs) and others (AERO p.26–41)
  - LM6000 Best Practices Awards (AERO p.42–56)
  - WTUI online forum Q&A: sump temperature, MetalSCAN, liquid-fuel heating, when to pull a generator rotor, the LMS100 intercooler (AERO p.58–63)
  - Allied Power on how cycling affects LM6000 and LMS100 hardware (AERO p.64–65)
  - 7HA Best Practices (AERO p.68–74)
  - ABHUG and European HRSG Forum (EHF) 2024 reports (AERO p.75–81)
  - Vogt Power on HRSG re-rate implementation (AERO p.82–83)
  - FT8 Users Group 2024 (AERO p.84–92)
  - ProEnergy PEC2024: generator inspection levels, PE6000, SCR and filtration (AERO p.96–102)
  - 7EA generator-breaker retrofill (AERO p.104–106)
- **Relevance:** High for aeroderivative maintenance, depot and ASP structure, the effects of cycling, condition monitoring, HRSG failure analysis and generator inspection intervals for aero units.
- **Best for:** Current (2024–25) aero fleet issues, the cyclic-duty wear story, forum case studies with real numbers, HRSG inspection technology, and generator rotor-out decisions.

### EPRI: "Descriptions of Past Research: EPRI Fossil and Nuclear Steam Turbines-Generators and Auxiliary Systems – 2017"
- **Publisher:** Electric Power Research Institute, Palo Alto. Product 3002011414, Catalog, June 2017. Program manager S. Hesler (EPRI p.1–5).
- **Type:** A catalog of more than 150 abstracts of EPRI Program 65 reports, organized into 20 chapters (EPRI p.7–14). Each abstract has the same headings: Abstract, Background, Objectives, Approach, Results, EPRI Perspective. The report dates run from 1997 to 2016.
- **Relevance:** Medium to high for steam turbine-generator (STG) failure mechanisms, generator testing and NDE, auxiliary systems, flexible operation and torsional interaction. There are no figures. It is an index of topics and short findings, not full explanations.
- **Best for:**
  - A map of everything that can go wrong on an STG
  - Key statistics, such as "up to 70% of planned steam plant outages involve the turbine" and inadvertent generator energization roughly every two years
  - Retaining-ring metallurgy
  - Overspeed root causes
  - Torsional vibration
  - Water induction
  - Stator cooling water
  - Combined-cycle STG cycling damage
  - Exact report numbers for further reading

---

## 2. Teachable topics

### 2.1 Maintenance philosophy: time-based, condition-based and risk-based

- **The general trend.** OEMs and owners keep lengthening intervals and doing more inspections without disassembly, such as robotic or borescope work. The main driver is budget pressure. Ilie traces this in GEK 103566 over 23 years and about a dozen revisions (HB p.62–63).
  - His warning: a defect that would be cheap to repair at five years may fail catastrophically before ten (HB p.63).
- **Generator inspection timing has moved from the calendar to the prime mover.**
  - 1994 (first issue of GEK 103566): minor outage every 30 months with end shields off; major outage every 60 months with the field removed; first major one year after commissioning (HB p.62).
  - 2002: robotic inspection allowed as an alternative to removing the field (HB p.62).
  - 2003: up to two years of flexibility on the first major, depending on hours and starts (HB p.62).
  - 2014 (Rev J): intervals tied to gas- or steam-turbine hours and starts, whichever comes first. Some plants are recognized as running 6–10 years between majors. Fretting caused by turning-gear operation is acknowledged. Flux probe named as the preferred test for field shorted turns (HB p.63).
  - 2017 (Rev L): the rotor is removed only when a repair needs access. "Minor" and "major" are replaced by "borescopic" inspection (through a manhole or cooler opening) and "robotic" inspection (HB p.63).
- **EPRI on condition-based maintenance (CBM) of steam valves.**
  - Valves are still mostly maintained on a time basis because practical condition-assessment technology is lacking (EPRI p.140).
  - An FMEA found nine degraded conditions whose risk can be lowered by offline diagnostics and online control-signal data.
  - Sudden failures of linkages, springs, bolts and spring cans give no warning, so monitoring cannot catch them (EPRI p.125).
- **End-of-life maintenance.** When a plant has a fixed retirement date, each PM task should be re-screened as "continue as is", "modify" or "omit". The cumulative risk of many small omissions must be watched (EPRI p.15–16).
- **Teaching point.** Longer intervals depend on better monitoring, and monitoring has blind spots. This tension runs through every source.

### 2.2 Gas turbine inspections: CI, HGP, major, borescope

**Gap:** These sources contain no systematic frame-engine interval table (for example, a CI/HGP/major schedule in factored hours and starts). The course designer should take baseline intervals from the OEM or fundamentals group and use the examples below as illustrations.

- **Frame 5 (MS5001PA, DLN-1, 24.5 MW, cogen).**
  - About 115,000 fired hours and 1,500 starts since 1997 (HB p.95).
  - Over that time it had 12 combustion inspections, 6 hot-gas-path (HGP) inspections and 3 majors, which "typically revealed little beyond normal wear and tear" (HB p.95).
  - CIs were done at 8,000-hour intervals. Removing the liquid-fuel parts for each CI took three shifts and reinstalling them took three more (HB p.96).
  - The plant hoped to double the CI interval with a more robust hot-section coating, but this needed the insurer's approval (HB p.96).
- **Siemens SGTx-2000E.**
  - Repairs to Si3D components can raise inspection intervals to about 41k equivalent operating hours (EOH) and 1,500 starts (HB p.61).
  - The rotor casing inspection and evaluation (RCIE) is due at 100,000 EOH. The data come from more than 100 SGTx-2000E and 48 SGTx-4000F overhauls since 2009.
  - Siemens is working toward extending the RCIE on baseload 2000E units to 200k EOH (HB p.60).
- **Peak firing costs maintenance factor.** OpFlex peak fire adds an HGP maintenance factor penalty. OpFlex AutoTune cold-day output does not (HB p.20).
- **Borescope as the routine eye on the engine.**
  - LMS100 foreign object damage (FOD) events were usually found during periodic borescope inspections (HB p.83).
  - LM6000 11th-stage check-valve problems turn up at the 4,000- and 8,000-hour borescopes (AERO p.30).
  - HPC stage 14 leading-edge distress typically appears at the first or second borescope after an overhaul (AERO p.30).
  - Bent J-clamps on the LM6000 CRF can be monitored by borescope. The real trigger for repair is oil, not the bend itself (HB p.79).
- **Aero and FT8 inspection ladders.**
  - Baseload Power offers interval-based inspections from 8,000 to 100,000 operating hours for FT8, LMS100, LM6000 and LM2500 (AERO p.90).
  - FT8 users say the fixed 25,000-hour hot-section interval is outdated for peaking and cyclic plants. They want intervals based on cycles (AERO p.86).
  - A dry-ice cleaning vendor lists LM milestones as borescope at 4k+ hours, top-case at 16k hours/starts and hot-section exchange at 25k hours *(vendor claim, ad)* (AERO p.53).

### 2.3 Case study: 7F turbine-wheel cracking (HB p.28–30)

- **Where cracks start.** Three inspection areas matter on 7F wheels: the first- and second-stage **cooling slots** at the bottom of the dovetails, the **lock-wire tabs**, and the **balance-weight groove**.
  - The lock wire is a snap-ring that holds the buckets axially.
  - The cooling slots feed cooling air to the stage 1 and 2 buckets.
- **What was found.** Advanced Turbine Support found 16 cracks, from 0.04 in. to more than 2 in. long, growing from first-stage cooling slots of the original design in 7F engines since 2013. In 2017 three units had wheels condemned (HB p.28).
- **Why it happens.**
  - The rotor discs are a high-nickel alloy that is sensitive to surface imperfections.
  - High stress and high temperature favor intergranular cracking.
  - High ambient temperature, humidity and corrosive environments raise the risk.
  - Rotors made before 1997 did not have full shot-peen coverage. After 1996 all F-class wheels shipped fully peened (HB p.30).
  - The cooling-slot profile has changed three times: original (1995), contoured (2002) and enhanced (2005). The original is the most crack-prone (HB p.28).
- **How cracks are found.**
  - Remove the buckets at the HGP or major inspection.
  - Clean the dovetails thoroughly. Steam cleaning or CO2 blasting is preferred.
  - Inspect with eddy-current array probes (HB p.28).
- **Fixes.**
  - Cooling slots: blend, polish and peen (BPP) to a better radius with compressive stress, then confirm with fluorescent penetrant (HB p.28).
  - Lock-wire tabs: a cracked tab can be blended off in place.
  - If three or more consecutive tabs on a wheel are cracked, blending is not OEM-approved. The disc needs engineering disposition and is likely to be condemned (HB p.28).
- **Lesson.** The issue has been discussed for 20 years, but staff turnover means "no plant manager can ever assume 'everyone knows this'." The reference is GE TIL 1945 (HB p.28–30).

### 2.4 Case study: Frame 5 row 2 bucket liberation and outage response (HB p.95–99)

- **Event.** On Oct 10, 2016 the unit tripped on high vibration while planning for a spring 2017 major was under way. An original Row 2 bucket had failed, causing heavy downstream damage. Two independent studies found the root cause to be **stress corrosion cracking plus fatigue** (HB p.95).
- **Response.**
  - Repairs and the third major inspection were combined into one turnkey outage.
  - Contractor staff were on site within two days and disassembly began within the week (HB p.95).
  - The unit was on ratchet Nov 27 and was synchronized and loaded on Dec 1 (HB p.97).
- **Scope.** The full scope list is on HB p.97. It is a good outage-scope visual. Items included:
  - Turbine and generator majors
  - Ninth-stage hook-fit modification
  - New second-stage buckets, nozzles and shrouds
  - Repaired first-stage parts
  - Rotor shop inspection with anti-rock coating on the stage 1 dovetails
  - Low- and high-speed balance
  - Corona repairs on the generator stator, plus a flux probe installation
  - Exciter rebuild
  - Removal of the liquid-fuel and trip-oil systems
  - Electric fuel valves
  - Exhaust refurbishment
  - Gearbox refurbishment
  - Lube tank re-epoxy
- **Upgrades and why.**
  - The plant had never burned oil successfully (it burned nozzles and liners), so it converted to gas only.
  - Removing the liquid-fuel parasitic loads added 280 kW (HB p.96).
  - Hydraulic SRV/GCV and splitter valves were replaced with electric valves (HB p.96–98).
  - An electronic overspeed trip lets operators verify trip function at 500 rpm "without stressing the unit" (HB p.96).
  - Hot-section hardware was upgraded for 32k-hour service, including oxidation-resistant coatings, hardfaced transition pieces and segmented second-stage nozzles (HB p.96).
  - Load-gear area temperature fell from 625F to about 400F after exhaust-seal repairs (HB p.96).
- **Lessons.**
  - Keep a full set of spare hot-gas-path parts ("two of everything"). A spare second stage saved this outage (HB p.96).
  - Cut an access hatch in the exhaust plenum so the rotor can be removed faster in future (HB p.96, p.99).
  - Inspect the exhaust duct and expansion joints at every CI (HB p.99).
  - Audit the control logic before converting from hydraulic to electric valves. Shielded cable is recommended (HB p.98–99).

### 2.5 Aeroderivative maintenance: depot model, engine swaps, ASPs

- **Structure.**
  - GE licenses Authorized Service Providers (ASPs), formerly called "depots". They have access to GE documents and parts, approved repair vendors, and "departure records" for minor deviations (HB p.72, p.76).
  - **Level 4** shops do full overhauls. In 2017 these were IHI (Kure and Mizuho, Japan), MTU (Germany, with a Berlin-Brandenburg test cell under real load) and TCT (Airdrie, Alberta) (HB p.72, p.76–77).
  - **Level 2** centers handle quick-response work, rotable exchanges and lease engines, for example IHI Cheyenne and MTU Dallas (HB p.72).
  - IHI has been a GE-authorized Level 4 depot for the LM6000 since 1995 (AERO p.21).
- **2024–25 change.** The three ASPs (IHI, MTU, TCT) stopped taking part in WTUI after WTUI 33. Their shop-findings presentations will no longer be readily available to users (AERO p.14, p.26).
  - LMS100 units (81 at the start of 2024) are supported only by GE, with no ASPs. GE works with the Aero Alliance JV with Baker Hughes (AERO p.26, p.34).
- **Engine swaps.**
  - Allied Power's team performed 87 "over-the-wall" LMS100 engine swaps in eight years (AERO p.64).
  - A user with MetalSCAN saw a bearing failure developing and had a replacement engine ready before the unit came out of service (AERO p.58).
  - TCT compared top-case repair with a full depot visit. Its topic list includes "top-case benefits versus a depot visit" (AERO p.28).
  - GE suggests a top-case approach to exchange distressed HPC S14 hardware (AERO p.30).
- **Fleet scale (dated numbers):**
  - LM6000: about 1,250 engines in 2017, one-third DLE (HB p.76). More than 1,300 SAC and DLE units at the end of 2023 (AERO p.30).
  - LM2500 family: more than 40 million operating hours on 1,161 machines (AERO p.26).
  - LMS100: first commercial operation at Groton, SD about 11 years before 2017. 61 units in January 2017, with more than 525,000 fleet hours and 78,500 starts by Dec 31, 2016 (HB p.80). 81 units at the 2024 meeting (AERO p.26).
  - LM5000: more than 100 engines 10 years before 2017, about three dozen in 2017 (HB p.72). 28 of 102 built still running at the end of 2022. It is no longer supported as an integral unit by the OEM or ASPs (AERO p.26).
- **OEM correspondence grading** (useful for a "how bulletins work" segment) (AERO p.28):
  - Service Bulletins cover the engine. Product Bulletins cover the package.
  - Category: Alert, Campaign, Routine or Optional.
  - Planning: Immediate or Periodic.
  - Eight timing codes: (1) prior to startup, (2) at first opportunity, (3) prior to a time or cycle, (4) first exposure, (5) at component part exposure, (6) at component part repair or replacement, (7) when convenient, (8) at first depot visit.

### 2.6 Aero engine failure modes and case histories (LM2500, LM6000, LMS100, FT8)

**Compressor**
- **LM6000 HPC stages 3–5 dovetail events** (HB p.79; AERO p.30, p.32):
  - Causes: variable stator vanes (VSVs) running off schedule, and "edge of contact" (EOC).
  - Failure sequence: the dovetail coating wears, an indication starts at the EOC, the dovetail liberates under low-cycle and high-cycle fatigue (LCF and HCF), and a stall with secondary damage follows (HB p.79).
  - Fix: blade material changed from titanium to Inconel 718, with a more generous dovetail geometry (HB p.79; AERO p.30).
  - Blades under SB 310 carry a 1,500-start limit. The text literally says "1500-hr start limits", but the follow-on sentence makes clear it means starts: risk rises beyond 1,500 (HB p.79).
  - Coating refresh every 1,500 starts (AERO p.30).
  - Case: stage 3 blades with heavy dovetail-coating wear into the parent metal. Most stage 3–5 blades were scrapped and the 3–9 spool was declared non-repairable (HB p.79).
- **VSV bushing wear (LM6000):**
  - Wear of the S1/S2 inner-shroud bushings is found in load-following and peaking engines, earliest after 13,000 hours and 1,600 starts.
  - Field containment: remove the HPC case and exchange the shroud, then apply SB 349 (AERO p.30).
- **Fleet containment for HPC S3–5 and VSVs (LMS100 session, 2017):**
  - At first opportunity, then every 2,000 hours or 225 starts, or annually: inspect the VSV hardware, check the lever arms for off-schedule, torque the IGV lever-arm nuts (SB 184), and inspect the IGV, S1 and S2 inner shrouds and bushings (HB p.84).
- **Cycling wear on VSVs (Allied Power, AERO p.64–65):**
  - Wear on bushings, actuator guides and rub buttons.
  - Black carbon "smoking" around a lever arm signals wear: "If its smoking, its rubbing."
  - A badly secured VSV will cause a stall.
- **LMS100 booster compressor (LPC):**
  - Airfoil distress and liberation came from impact damage after the original carbon-steel vane rings corroded, which reduced damping.
  - Fix: SB 147 software plus SB 144 hardware. No liberation from impact damage has occurred since SB 144 was introduced.
  - The same phenomenon is seen on some Frame 7s (HB p.84).
- **FT8:** inlet icing, airfoil fatigue, and stage 8 and 9 blade failures. Users recommend strict policies after surge events (AERO p.86).

**Combustor and hot section**
- **LMS100 single annular combustor (SAC):** it did not meet its original 25,000-hour life goal. Outer- and inner-liner cracks start from thermal fatigue, grow by HCF, and force engine removal. Replaced by the G14 combustor (SB 133), which has thicker liners and better cooling (HB p.84).
- **LMS100 HPT:** stage 1 blades show mid-span trailing-edge erosion and cracking. Replace with SB 175 blades (better cooling); SB 174 covers the improved stage 2 nozzles (HB p.84).
- **LM2500+G4 HPT stage 1 blades:** trailing-edge oxidation, especially in wet SAC units, leading to early maintenance and higher scrap rates (AERO p.26).
- **LM2500 power-turbine blade distress:** uncompensated combustion during startup, from any big disturbance in fuel-nozzle flow, overheated the blades. Fix: software that monitors each T48 probe and the spread during sub-idle, and shuts down if limits are exceeded (PB IND-328) (AERO p.26).
- **LM6000 SAC combustor:** the splash/dome plate separated within 2,000 hours of quick-start peak-load operation after a combustor overhaul. It was found at a scheduled borescope with no abnormal readings beforehand (AERO p.32).
- **LM6000 fuel nozzles:** on a daily-start unit with more than 25k service hours, 21 of 30 T800-coated nozzles were unserviceable because of primary-swirler wear and cracking (AERO p.32).
- **LM6000 PC (SAC):** a stage 3 nozzle airfoil liberated after 106,000 hours and 1,165 starts in baseload, high-humidity service with inlet water vaporizing and water injection (AERO p.32).
- **Cycling effects in general (AERO p.64):**
  - Combustor thermal-barrier coatings (TBCs) crack and spall under rapid temperature changes.
  - HPT stage 1–2 outer shrouds crack.
  - Blade tips and trailing edges erode.
  - Variable geometry and auxiliary skids wear out sooner.
- **Peak versus baseload:** peaking operation costs more because hardware takes a bigger toll. Shop visits may come more often (HB p.79).

**Bearings, sumps and oil**
- **LM6000 No. 4B bearing:** deep flaking on the outer race at the 6 and 12 o'clock positions showed the damage happened while the engine was **not running**. Root cause: an air-ride truck was not used for road transport, so repeated vertical shocks damaged the bearing (HB p.78). This is a memorable, teachable story.
- **LM2500 nitride bearings 4B, 5R, 7B:** events caused by hard-particle contamination (SBs 304–306, 309) (AERO p.26).
- **LM2500 spline wear:** caused by inadequate oil-bath level. It is usually detected when the engine will not start after a shutdown (AERO p.26).
- **FT8 bearings and seals:** carbon oil seals and bearings wear, leak and coke, blocking oil flow. Poor lubrication during synchronous condensing (windmilling) caused rotor lock-ups and tie-rod failures. Fixes include SSS clutches, supplemental lube, and replacing seals at every hot-section inspection (AERO p.85–86).
- **LM6000 LPT mid-shaft:** at least 10 shafts had thread cracks. The probable cause is corrosion where the nickel plating was depleted. Plating removal is now mandatory during inspection, and there is no repair for cracked threads (HB p.79–80).
- **Leaks:** two plants lost 350 gal and about 1,200 gal of oil through loose connections. Rule: replace loose Swagelok-type fittings, never retighten them (HB p.83). Mixed Swagelok and Let-Lock/Hamlet fittings may also leak (AERO p.26, p.30).

### 2.7 Condition monitoring and diagnostics

- **Oil-debris monitoring (MetalSCAN) — the forum debate (AERO p.58–59):**
  - Supporters say it flags trouble "days ahead of chip detectors" and gave time to bring in a replacement engine.
  - Critics report false positives on early versions and difficulty locating the source when several components are ferrous.
  - Consensus: treat it as a canary. It "will not avoid bearing damage, but will avoid secondary damage."
  - Choose the multi-sensor version so it can tell which bearing is failing.
  - Bearing surface fatigue is a leading cause of unplanned aero engine removals (AERO p.88).
- **Temperature as a tell-tale (AERO p.58):** AGB drain temperature jumped from about 200F to 300F within minutes and then stabilized.
  - Experienced users read the stabilization as a *step change in cooling*, such as a cracked air ejector or a failed No. 3 air seal, rather than a bearing seizing.
  - Cool sumps show changes clearly. Hot aft sumps barely move.
- **Remote monitoring and diagnostics (RM&D) for peakers:**
  - At Arizona Public Service, LM6000 starts rose 40% after Q4 2016. 831 events since October 2016 caused failed starts or lost generation (AERO p.38).
  - Common-cause analysis gave the top five: the vibration monitoring system, package instrumentation, the ammonia system, the gas regulating station and power-block gas delivery (AERO p.39).
- **Fleet reliability data (ORAP, Strategic Power Systems) for 23 peaking LMS100s, Nov 2015–Oct 2016 (HB p.80–81):**
  - Availability 95.7%; forced-outage factor 1.7%; maintenance-outage factor 0.3%; planned-outage factor 2.2%; service factor 12.3%; 4.5 service hours per start.
  - Forced-outage *incidents*: balance of plant 37%, package 33%, supercore 15%, LPC 10%, generator 4%, power turbine 1%.
  - Forced-outage *hours*: package 41%, station 31%, LPC 17%, supercore 10%, generator 1%.
  - The hot SCR caused the most incidents (66), mostly at three sites that could not control emissions. The LPC caused the most hours (917 h), about half from VBV trips.
  - **Teaching point:** for peakers, most forced outages come from the package and balance of plant, not the core engine.
- **Generator online monitors (EPRI p.146–157):** flux probe, shaft voltage and current, rotor ground, partial discharge (PD), EMI, RF, end-winding vibration.
  - EPRI wrote logic rules that combine monitors to confirm developing faults (EPRI p.146).
  - Shaft voltage-current monitors can detect shorted stator laminations (EPRI p.147).
  - PD and EMI work best as trends against a baseline signature. Noise is the main problem; two couplers per phase with time-of-flight discrimination helps (EPRI p.157).
  - Electromagnetic signature analysis covers 30 kHz to 100 MHz (EPRI p.226).
- **Steam turbine blades:**
  - Online blade monitoring uses tip time-of-arrival sensors.
  - Change in blade *lean* is the most sensitive indicator of cracks. Tip clearance is a poor indicator.
  - Passive eddy-current (variable reluctance) sensors are the most mature option (EPRI p.63).
  - A blade vibration monitoring system was demonstrated on the last LP stage of a 425-MW unit (EPRI p.57).
- **Torsional vibration:**
  - Grid disturbances and negative-sequence currents excite shaft modes, especially near **twice grid frequency**.
  - Insurers now require torsional testing and monitoring.
  - EPRI developed a wireless strain-based torsional sensor. It ran for 10 unit-months on two units with no significant reliability problems (EPRI p.161–163).
- **Performance monitoring: condenser design vacuum deviation (CDVD) at Nueces Bay and Barney Davis (HB p.12–14):**
  - The design curves of condenser pressure against heat duty and circulating-water temperature were converted into DCS formulas based on ST MW.
  - The difference between actual and expected vacuum is trended.
  - Repairs moved vacuum from 2.77 to 1.02 in. Hg abs, CDVD from 2.03 to 0.24 in. Hg, vacuum-pump air flow from 90 to under 20 cfm, ST output from 109.4 to 118.3 MW, and CC heat rate from 8,546 to 8,200 Btu/kWh (HB p.14).
  - It also avoided chasing a vacuum problem that did not exist, and it helped decide how much load was possible with one of two 50% circulating-water pumps out of service (HB p.14).
- **Instrument drift causes real trips (Effingham, HB p.8):**
  - The exhaust-duct pressure trip uses two-out-of-three logic.
  - One trip came at 21.9 in. H2O and cost 100 MW. Another came at 23.7 in. and cost 147 MW. The trip switches had drifted down almost 2 in. from their 23.6 in. setpoint only 45 days after calibration.
  - The plant is charged $150 per lost MW.
  - Fix: isolation valves and calibration ports costing about $100 per switch, so the switches can be checked weekly while online.

### 2.8 Generators: insulation, failure modes, inspection and testing

**Stator-bar insulation evolution (Maughan, HB p.32–36)**
- Materials over time:
  - 1900–1915: natural materials (shellac, mica flake, paper), adequate only up to about 10–15 MW.
  - 1915–1950: asphalt-mica. Puffing and bleeding occurred above roughly 95C copper temperature, and "tape migration" ended its use above about 25 MW in the 1950s.
  - 1950s onward: thermosets, first polyester and then epoxy (HB p.32).
- How duty has grown:
  - Slot electromagnetic force went from 2–3 lb/in. before 1950 to about 110 lb/in. today.
  - Electrical stress went from about 45 V/mil to more than 90 V/mil.
  - Electrical duty scales roughly with the ninth power of stress, so doubling the stress means about 512× the duty (HB p.32).
- Hard thermosets bring trade-offs:
  - They need tight slot wedging; soft asphalt never had slot vibration.
  - They crack under sudden short circuits.
  - They tolerate over-temperature better (HB p.32, p.39).
- Bar construction:
  - Three cooling types: indirect, direct gas and direct water with hollow strands (HB p.32).
  - The groundwall is mica tape about 7 mils thick.
  - Resin is applied either by vacuum-pressure impregnation (VPI) or as resin-rich tape. Global VPI has been popular since the mid-1990s for machines up to about 500 MW (HB p.34).
- Voltage endurance: a good groundwall fails after hundreds of hours above about 200 V/mil in the lab. Most designs run below about 70 V/mil and "will not fail in 100 years" (HB p.36).
- Maughan's controversial opinion: the resin itself matters less than design, manufacture and installation quality (HB p.35).

**Failure mechanisms with photos (HB p.36–40, Figs 3–27)**
- Shorted strand groups leading to gross overheating and winding destruction
- Slot grounding paint destroyed by PD, worst at the hot end
- Burning at the junction of the grading and grounding paints
- PD at end-arm gaps narrower than about 0.375 in.
- Loose-wedge, end-of-slot and side vibration, with sparking
- End-winding vibration, dusting and failed connections
- Loss of clamping on connection rings
- Cracks from a sudden short circuit (mica cracks like glass)
- Rainwater ingress causing arcing
- A lost lock plate damaging phase-joint insulation

**Operation (HB p.39–41)**
- Contamination and moisture
- Stator cooling-water purity, oxygen and leaks
- Overload: forces rise with the **square of current**
- Asynchronous operation
- Out-of-phase synchronizing: an error of a few degrees is harmless; at 120 degrees maximum torque can slip couplings; at 180 degrees maximum winding forces "almost certainly" destroy the stator (HB p.41)
- Slot RTDs on indirectly cooled windings are inaccurate for loading decisions (HB p.41)

**Inspection and test (HB p.41–42)**
- A skilled visual inspection, taking a shift or more, is the best single assessment tool.
- **Hipot** is powerful but controversial, because a failed test can force a long outage.
- Power factor and tan delta tests are of limited use.
- PD and EMI need expert interpretation.
- **Megger plus polarization index** should be taken "at every convenient opportunity".
- Robotic inspection with the rotor in can do a wedge-tightness test and an EL CID core test, but it is expensive and may still lead to rotor removal.
- Rewedging is often done when it is not needed. If only the end wedges are loose, replace only the end wedges.
- Book references: Stone et al. (Wiley) and Maughan's "Maintenance of Turbine-Driven Generators" (HB p.42).

**Abnormal events (EPRI p.41, p.223, p.228)**
- The industry sees inadvertent energization from standstill about every two years, and core overfluxing needing partial lamination replacement about every three years.
- An EPRI guide covers 27 such events.
- Separate EPRI primers cover synchronizing and motoring.

**Rotor issues**
- Retaining rings are "the most highly stressed components in the entire turbine and generator-rotor system" (EPRI p.96).
  - **18Mn-5Cr** rings, used until the mid-1980s, are susceptible to SCC with moisture.
  - **18Mn-18Cr** rings: an industry survey found no time-based generic issues. About 10% of rings had some damage. Nearly half of that was **arcing** to the rotor or amortisseur, then fretting from torsional load swings. SCC was about 0.5%, and only in halogen or sulfur environments (EPRI p.96–97, p.217).
  - Arcing mechanism: make-and-break contact driven by pulsating torque from negative-sequence current (EPRI p.93).
  - A review of 172 rotors and 344 rings in Australia and New Zealand looked at a higher arc-damage rate in that region (EPRI p.94).
- Dovetail fretting-fatigue cracks at the wedge lands. These depend on rotor design, not on OEM (EPRI p.91).
- Shaft keyway cracks under shrunk-on couplings, found from high vibration on two nuclear units. They can be inspected in place with phased-array UT (EPRI p.204).
- Near-bore regions of generator rotors fail by **low-cycle fatigue from startups**, not by creep. Boresonic inspection practice ranges from never to every 10 years (EPRI p.219).
- Rotor rewinds: shorted turns after a rewind are "not unusual". High-speed-balance facilities are preferred (EPRI p.95).

**Case: Port Washington Unit 1, 1998 (EPRI p.231)**
- Cracks were found in the turbine-end 18Mn-18Cr retaining ring.
- Metallurgy showed fretting fatigue growing at 45 degrees, not the intergranular SCC typical of 18-5 rings.
- Root cause: **sub-synchronous torsional interaction** with a nearby steel mill.
- A similar ring failure occurred at Comanche Unit 2.

**Core (EPRI p.87–89)**
- The Deely #1 core in San Antonio went from more than 90% of original core tightness in 1992 to 80% of wedges loose and 45% tightness in 1998.
- After a rewedge, many lamination shorts developed and the stator was retired in 2001.
- Nearly all shorts were at tooth tips. EPRI judged the EL CID and loop-test acceptance criteria "conservative", but shorts *in the slot* are more serious.

**Stator cooling water (EPRI p.27–28, p.80–85)**
- Typical problems: H2 leaking into the water, water leaking out of the winding, plugging inside the winding, clogging outside it.
- Advice: do not switch chemistry regimes; keep H2 purity above 98% if there are gas-to-water leaks; find the root cause of flow restriction, because cleaning alone gives only temporary relief.
- Low-DO systems run below 50 ppb dissolved oxygen. High-DO systems run above 2 ppm. The intermediate range releases copper oxide that plugs strands.
- Copper electrochemical corrosion potential (ECP) can serve as a health indicator.

**Aero and CT generators (AERO p.61–62, p.90, p.101–102; EPRI p.79, p.238)**
- Cycling speeds up generator aging. Two-shift peakers may need rewinds (EPRI p.79).
- BRUSH inspection ladder (AERO p.101–102):
  - Annual or 8,000-hour minor checks
  - Level 1 at 25,000 hours, partial disassembly
  - Level 2 at 50,000 hours, bearings and end windings
  - Level 3 at 100,000 hours, full rotor removal and extensive stator testing
  - Design life about 30 years
- Forum answers on a Brush BDAX at 50k hours and 12 years (AERO p.61–62):
  - The OEM specifies rotor-out at 50,000 hours. A robot crawler test might let the major slip to 100,000 hours.
  - One site pulled all 8 rotors at 12 years (12–15k hours, 5,500–6,000 starts). They only needed cleaning.
  - One site did its first rotor-out at 138k hours, after inspections at 50k and 100k with a robotic generator inspection system (RoGIS). Findings were minimal.
  - A 7EA needed a rewind at about 2,000 starts, under 15,000 hours and about 30 years. Running heaters while offline "seems to matter".
  - Turning-gear hours also count.
  - Change jacking-oil hoses every five years at minimum.
  - Lesson from one rotor-out: exciter-frame bolts snapped after over-torquing on reassembly.
- FT8 generator vendors (AERO p.87–90):
  - Leave dirt in place at the first inspection, because it is diagnostic.
  - End-winding resonance "bump" test with a calibrated hammer.
  - EL CID for lamination shorts.
  - DC leakage and polarization index.
  - SCC of rotor retaining rings made of 4340 steel on EM generators.

**Brushes and excitation**
- Brushes are among the most labor-intensive excitation components and figure in a disproportionate share of personnel-safety issues (EPRI p.110).
- Fairview 7HA: chipping brushes were cured by truing the rings and fitting a quick-change brush system with condition monitoring (AERO p.73–74).
- Excitation upgrades: EPRI collected 45 best practices and 29 lessons learned (EPRI p.108–109).
- FT8 AVR upgrade (Brush A30 to A3100) and synchronizer (SEL 700G): planned at 37 days, done in 14 (AERO p.87).

**Siemens generator update (HB p.58)**
- Emergency starts from standstill without lift oil can damage bearings. Inspect according to the number of emergency starts.
- Bonded stator-core "donuts" cut restack cycle time from more than 100 days to as few as 20.
- Compact high-frequency loop-test kit needs only 480 V at 100 A, instead of a plant-supplied 4,160 or 6,900 V at 100–700 A.
- Global VPI: more than 1,650 windings since 1988, 25.5 million hours and 322,000 start/stop cycles, with "no stator failures attributed to insulation" reported to Siemens *(OEM claim)*.

**Switchgear and bus (AERO p.104–106)**
- Original GE Magne-Blast and PACS generator breakers on 7EAs were often under-rated and had cooling problems.
- Cheap glastic stand-offs caused tracking failures in bus ducts and generator accessory compartments.
- A "retrofill" replaces the whole cell and breaker with a 5,000-A, 63-kA self-cooled breaker. It takes less than a week per position.
- Definitions: *retrofill* means cell plus breaker; *retrofit* means breaker only.

### 2.9 Steam turbines: damage mechanisms, valves, protection

**Scale of the problem**
- Up to 70% of planned outages at conventional steam plants involve turbine work (EPRI p.17, p.24).
- In 2013, coal steam plants averaged 42 years old and oil/gas steam plants 46 years (EPRI p.17).
- Blade failures are "the single greatest threat" to planned maintenance and reliable operation (EPRI p.65).

**Steam-path damage**
- EPRI's two-volume reference *Turbine Steam Path Damage: Theory and Practice* (TR-108943, 1999) covers solid-particle erosion, corrosion and liquid-droplet erosion, among other mechanisms (EPRI p.67–69).
- It is backed by a field guide and a poster of all mechanisms (EPRI p.60–61).
- EPRI's philosophy has three parts: understand the mechanism and root cause; watch for precursors so damage is caught without opening the casing; and run a company-wide prevention program (EPRI p.67).

**Corrosion fatigue in the phase transition zone (PTZ)**
- LP blades and discs pit where steam first condenses, in the PTZ and salt zone. Pits grow into fatigue cracks.
- EPRI's model links pit size, steady stress and cyclic stress to crack initiation, so a maximum allowable pit size can be set and blade replacement scheduled ahead of time (EPRI p.55–56).

**Minimum-load operation (EPRI p.45–46)**
- Lower reheat temperature can shift the **Wilson line** (where condensation starts). Erosion can then appear in areas once thought immune.
- Heat-rate loss is unavoidable.
- Chemistry is no worse than at full load.

**Stress corrosion cracking of LP disc attachments**
- An increasing number of straddle-mount disc attachments have SCC. They are repaired by the "long-shank" method.
- Phased-array UT is the only practical way to inspect them without removing blades (EPRI p.193).
- Radial-axial cracks in L-2/L-3 tangential-entry steeples start under the top hook at pitting. Standard UT aimed at circumferential cracks can miss them (EPRI p.197).

**Water induction**
- Water or cold steam enters a hot turbine through any connected pipe or drain, during startup, load changes or shutdown, or from leaking valves or level-control faults.
- Results: permanent warping, rubs and thrust-bearing failures.
- The turbine water induction protection (TWIP) system monitors, detects, isolates and drains. It needs regular testing (EPRI p.42).
- Combined-cycle STGs reported water ingress causing significantly **bowed rotors** (EPRI p.234).

**Overspeed**
- Industry experience, confirmed by insurers: the main historical cause of overspeed events is **stop valves and actuators failing to close fully** (EPRI p.128).
- Electronic redundant trip systems help, and they allow lower-speed surveillance testing.
- But "if the maintenance of the stop valves and the actuators is inadequate", better trip logic will not substantially reduce the risk (EPRI p.128).
- Mechanical trip-device testing itself can create overspeed through human error (EPRI p.128).

**Valve stem binding**
- Magnetite oxide builds up on stop/throttle valve stems in three layers. Average total thicknesses on three stems were 119, 246 and 621 µm. The oxide reduces clearance until the stem sticks.
- In-situ cleaning with 6%/3% hydroxyacetic-formic acid at 200F removes about 80% of the oxide in 5 hours (EPRI p.134).

**Casings and valve bodies**
- Cracks "sometimes well in excess of a foot" seldom propagate to failure, because a growing crack relieves the thermal stress that drives it. Crack driving force approaches zero at about 0.8 of wall thickness (EPRI p.179).
- Crack growth is slow enough to give lead time for repairs (EPRI p.208).

**Rotors**
- The 1974 Gallatin rotor failure started U.S. boresonic programs. Near-bore inclusions link by creep and grow by creep-fatigue (EPRI p.210).
- Disc rims are among the most highly stressed areas (EPRI p.212).

**Bearings and oil**
- Main turbines have coasted down with no oil to the bearings, wrecking bearings, journals and steam path, and risking hydrogen release and fire. Backup oil systems must be tested (EPRI p.43).
- Case: two combined-cycle plants using Group II base-stock oil lost demulsibility. Each bought about 14,000 gal of new oil and both failed again within six months. Adding as little as 5% Group I oil restored demulsibility in lab tests (EPRI p.114–115).
- There are more than a dozen fluid-film bearing damage categories (EPRI p.117).

**Turning gear**
- Cycling units use turning gear far more than it was designed for, so it needs more frequent inspection and rebuilds (EPRI p.37).

**Combined-cycle STGs (EPRI p.233–236)**
- Sites first reported "minimal" cycling impact. When pressed, they admitted damage to HRSGs, attemperators, generators, control valves, blade erosion and bowed rotors from water ingress.
- STGs supply more than one-third of combined-cycle generation (EPRI p.236).
- Startup warming: an ARNOLD/EPRI shell-warming system reportedly cut startup times by up to 75% in one study and startup parasitic load from 200 kW to 50 kW *(vendor presentation)* (AERO p.80).

**Torsional vulnerability (EPRI p.173)**
- Most vulnerable components: LP blades in **four-pole** machines; shaft keyways, radial holes and fillets; and generator retaining-ring shrink fits.
- Rotor replacements that create "hybrid" trains need torsional testing at startup.

### 2.10 High-energy piping case: Silverhawk cold-reheat tee (HB p.92–94)

- **Plant:** 520 MW summer peak, 2×1 501FD combined cycle.
- **Failures** at the weld where the HP bypass meets the cold-reheat tee:
  - July 2013, Unit A: 55 h lost. First blamed on a shop weld flaw. Indication 5 in. on the OD and 24 in. on the ID, plus a second crack.
  - March 2016, Unit A: 8-in. crack, 26 h lost.
  - Sept 2016, Unit A: two cracks of about 10 in., 18 h lost.
  - Jan 2017, Unit B: 18-in. crack, 20 h lost.
- **How the cause was found:**
  - Eight temporary thermocouples on the tee during a start and a 1×1 to 2×1 transition.
  - The pipe heated to about 620F, but areas fell to about 300–360F when the bypass valve closed. That showed feedwater was leaking past the attemperator block valve and spraying the pipe.
  - Infrared imaging confirmed a 350–400F cold patch over the failure areas.
  - Cracks grew from the inside out by thermal fatigue.
  - The alternative theory, condensate backing up from the flash tank, was ruled out with historian data (HB p.93).
- **Fix:** replace the block valves, and install permanent thermocouples that alarm when steam falls below saturation. Afterward the bypass ran above 600F. A similar problem was found at another NV Energy plant (HB p.94).
- **Lesson:** historian data and cheap temporary instrumentation can beat assumptions about a "bad weld".

### 2.11 HRSG reliability and inspection (AERO p.75–83; HB p.3)

- **GT upgrades change the HRSG.** Low-load turndown lowers exhaust mass flow and raises exhaust temperature. This affects attemperator capability, superheat, temperature differences between bundles, and cold-end flow (steaming economizer) (HB p.3).
  - A maintenance manager quoted Bob Seger: "I wish I didn't know now what I didn't know then" (HB p.3).
  - Flow-accelerated corrosion (FAC) is "the No. 1 problem in HRSGs" even though the solutions are well known (HB p.3).
- **Current concerns (EHF 2024):** creep and fatigue failures in superheaters and reheaters; FAC and under-deposit corrosion in economizers and evaporators; attemperators and valves (AERO p.76, p.81).
- **Failure analysis:** a root-cause analysis needs a metallurgist who understands the plant and how it was run. For example, a good analyst explains *why* fatigue started at a weld toe under the operating conditions at the time (AERO p.76).
- **Inspection technology:**
  - A remote-field electromagnetic probe goes inside tubes through the header, reached through a 203-mm hole. It found 60–65% wall loss from FAC near the upper header.
  - A crew can inspect every tube in a header in 3–4 shifts.
  - The "Claw" tool inspects tube-to-header welds (AERO p.77).
- **Duct burners:** elements and flame stabilizers deteriorate and sag. Plan annual inspections by experienced people (AERO p.78).
- **Case: Grain (UK) stack collapse.** Storm Eunice in 2022 folded the stack at the 42-m level. It damaged safety-valve nozzles, deformed the LP drum and required replacement downcomers. The unit returned to service in August 2023 after shop hydros and inspection-based hydraulic waivers (AERO p.78–79).
- **Layup:** electrically heating the downcomers keeps HP drum pressure up during long wet layup. This avoids fatigue from cold starts, air intrusion and pitting (AERO p.75, p.80).
- **Re-rate (Vogt Power, AERO p.82–83):**
  - Current ASME stress values for Grade 91 are much lower than those of 20 years ago, so reused parts may need thicker headers. Grade 92 is an alternative.
  - Use Grade 11 for replacement IP and LP evaporators to resist FAC.
  - Serpentine economizer return bends are a common failure point.
  - Use strongbacks when uprighting harps so they do not sag.
  - A shop hydro counts as a Code hydro only if the Authorized Inspector witnesses it.

### 2.12 Inlet air filtration and compressor cleanliness (HB p.88–91; AERO p.101)

- A baseload 7FA swallows 3.5 million lbm/h of air. That brings in more than 1,300 lb of particles smaller than 10 µm per year (HB p.88).
- Particles larger than 5 µm cause erosion, which only repair can recover. Particles smaller than 1 µm cause most compressor fouling, which washing can partly reverse (online) or largely reverse (offline). Coastal salt is below 5 µm (HB p.88).
- Each extra inch of H2O of inlet pressure drop cuts output by about 0.3% and raises heat rate by about 0.1%. Use the average of the initial and final filter pressure drop for estimates (HB p.89).
- **EPRI 4-year study, 15 7FAs:** there is a sharp performance gain from F8 to E10 final filters and a smaller gain from E10 to E12 (HB p.89–90).
- **10-year lifecycle model (Southeast US, 90% service factor):** switching from F8 to E10 removes online washing, halves offline washing and saves about $2 million. E12 units ran more than 12 months without washing (HB p.90–91).
- **Lesson:** filtration is proactive and washing is reactive. Re-check wash schedules after any change in filter efficiency (HB p.90–91).

### 2.13 Fuel systems and controls

- **Liquid-fuel reliability on dual-fuel units.** The main cause of failures is check valves that stick after long runs on gas (AERO p.94).
  - At a refinery with two Frame 6s, only 2 of 50 fuel transfers succeeded in six years with standard check valves. With water-cooled valves the rate was 100% over two years *(vendor-linked account)* (AERO p.94).
  - A 7F site skipped monthly verification oil firings, which cost about $60,000 per month for two units, and saved more than $750,000 (HB p.100).
- **Mark V communication overload.** Heavy command traffic above the recommended 10 commands per second from all sources shut down lube-oil pumps on an F-class unit. GE issued PSIB 20170519A (HB p.101).
- **Fuel-gas quality.** Two gases with the same LHV can have different Wobbe indexes. A low Wobbe index gives combustion instability. A high one gives instability and higher NOx. More hydrocarbons can cause coking, and H2S causes clogging and corrosion (HB p.58).
- **Case: REO Cogen fuel-gas oil contamination.** Oil carried over from the gas compressors fouled the pipeline, leading to accelerated nozzle replacement and frequent remapping. Hydrolazing and chemical cleaning took CO from 24.8 ppm to 5.8–9 ppm (AERO p.48).
- **DLE basics (AERO p.36–37).**
  - The example combustor has 75 premix cups in 30 removable modules, arranged in three rings, with 20 "elk-horn" acoustic baffles.
  - Rule: "do not map until the problem at hand is understood." A monkey wrench is not a DLE troubleshooting tool.
- **Startup automation (HB p.64–65).**
  - Fuel use fell 54% over 55 starts and 290 load transitions, saving more than $1 million a year. Another site cut fuel 26% over 50 starts, saving $250,000 a year.
  - Model-based control can cut steam-temperature variation and spray-valve movement by up to 50%.
- **Siemens hot starts** (restart within 12 hours): more than 40% less CO and about 35% shorter startup (HB p.58).

### 2.14 Outage planning, execution and workforce

- **Contractor management (HB p.82–83):**
  - Lock key field-service people into the contract.
  - Assign a plant "checker" to work beside the contractor.
  - Use hold points.
  - Case: during one LMS100 outage, a variable-geometry blade was installed turned 180 degrees. It came loose and "trashed the engine." A different team did the next outage well.
  - Case: the OEM-affiliated provider was strong on the supercore but weak on the frame-derived LPC, and lacked LPC tooling.
- **CSA/LTSA experiences (HB p.83):** one site found a CSA fee reasonable but expectations unmet. Another struggled with no CSA and found GE had "skin in the game" once a CSA was signed.
- **Scale:** a major outage can have more than 150 contractor staff on site. Woodbridge gives every contractor a site safety trifold costing under $350 (HB p.27).
- **Arc-flash labeling (Woodbridge, HB p.24–27):**
  - The incident-energy cap is 25 cal/cm².
  - PPE kits by band: green label below 1.2 cal/cm², blue "Kit A" for 1.2–12, yellow "Kit B" for 12–40, red "No Energized Work" above 40.
  - Evaluation time went from hours to minutes.
- **Knowledge loss:**
  - 80–90% of experienced GE installation and commissioning field staff from the early-2000s boom have left (AERO p.64).
  - Knowledge silos between maintenance, engineering and operations undermine outage planning (AERO p.64).
  - Towantic set up a two-year rolling operator requalification program using 22 written system exams (AERO p.68).
- **Commissioning ownership (Woodbridge):** a heat-trace system of 612 circuits was poorly installed and documented. The original designer audited it and the plant wrote a plain-language guide, cutting troubleshooting from about 60 to 10 man-hours per week (HB p.22–24).
- **Market drivers (AERO p.96–100):**
  - Annual operating hours per plant have risen 20–50%, increasing forced outages.
  - New GT lead times are 12–18 months, and GT orders rose 25% in 2024.
  - Insurers are becoming more active partners in O&M.

### 2.15 Plant integration case studies (shorter segments)

- **Green Country (3 × 1×1 F-class):**
  - It had lost about 20 MW of its 795-MW contract capacity to degradation.
  - It added OpFlex controls (peak fire and AutoTune) plus more duct firing. The duct-burner additions were projected at up to 3 MW per unit.
  - The team checked HRSG metal limits, pressure drop, attemperator capacity and relief-valve capacity.
  - The capacity test measured 801 MW (HB p.20–21).
- **Athens (1×1 G-class):** drum-level legs were 100 ft long. Uneven heat tracing caused a 7.2-in. channel deviation at 30F, leading to forced outages. One DCS-controlled contactor for all tracing brought the deviation within ±1 in. (HB p.16–19).
- **Pasadena GT-5 (LM6000PG SPRINT plus OTSG, 71 MW):**
  - 53 MW in 10 minutes; full combined-cycle output within 2 hours.
  - Range 18–53 MW in simple cycle and 19–71 MW in combined cycle.
  - The OTSG can run dry, and an OTSG trip does not take down the GT.
  - Challenges: dissolved O2 at startup and a 2-ppm NOx limit (HB p.66–67).
- **SCE Center hybrid EGT (10 MW / 4.3 MWh Li-ion plus LM6000):**
  - The battery answers instantly. The GT starts once the battery reaches 250 kW, synchronizes in about 2 minutes and reaches 49 MW about 3 minutes later.
  - Spinning-reserve prices are 50–70 times non-spin prices. The site is allowed only 356 starts a year.
  - Over-sensitive frequency response by the battery counted as unit "starts".
  - Expected to cut LM6000 starts by 50% and run time by 60%, extending overhaul intervals (HB p.68–71).
- **Mariposa (4 × LM6000PC):**
  - Ammonia injection needs the AIG at 540F and the ammonia at 350F. Preheating cut warm-up from 15 to 5 minutes.
  - Heating the band heater to 800F with no flow had warped the piping.
  - Ammonia cutoff was moved from breaker-open to fuel-valve closure (AERO p.56).
- **Towantic 7HA.01:**
  - Inlet bleed heat flex hoses failed (TIL-2299).
  - The resulting 15-ft exclusion zone around enclosure doors blocked oil firing.
  - Explosion-proof cameras, four per GT compartment, restored dual-fuel capability (AERO p.68–70).

### 2.16 Emissions-system maintenance (supporting content)

- SCR catalyst life ranges from 1,000 to 40,000 hours depending on operation. Fouling, poisoning by sodium and sulfur, and sintering degrade it. Over-injecting ammonia does not help and causes slip (AERO p.101).
- CO catalyst captures 60–80% of formaldehyde. Low-load formaldehyde can be very high (AERO p.39).
- A CFD-redesigned ammonia injection grid cut ammonia use by 15–25% *(vendor presentation)* (AERO p.20).
- Hydrogen blending raises NOx and therefore the SCR conversion duty (AERO p.39, p.79).

### 2.17 Water treatment (optional side topic, HB p.44–56)

- Adding RO in front of ion exchange can cut regeneration chemical use 20-fold or more (HB p.44).
- Polyamide membranes have little tolerance for free chlorine. Remove it with sodium bisulfite or activated carbon.
- Keep residual sulfite above zero and below 2 mg/L (HB p.47–48).
- Track normalized flow, pressure drop and salt rejection. Clean at low pressure with high flow, up to about 60 psi and below 105F. Use acid for scale and metals, alkaline cleaners for organics and biofilm (HB p.56).

---

## 3. Visuals worth recreating

| # | Source | What it shows | Animation idea |
|---|---|---|---|
| 1 | HB p.28–30 (Figs 1–7, from GE TIL 1945) | 7F three-stage rotor; wheel section A-A with cooling slot, lock-wire tab and balance-weight groove; three slot profiles (1995/2002/2005); penetrant-lit crack; blend-off sketch | Zoom from rotor to dovetail, highlight the three crack sites, morph between slot profiles, animate blend/polish/peen |
| 2 | HB p.32, p.34 (Figs 1–2) | Three stator-bar types (indirect, direct gas, direct water); slot assembly with wedge, ripple spring, filler | Cross-section build-up layer by layer; show slot force rising from 2–3 to 110 lb/in. |
| 3 | HB p.36–40 (Figs 3–27) | Photo gallery of stator failure modes | Fault map on a 3D stator (slot, end-arm, connection ring), each linked to a photo |
| 4 | HB p.41 (text) | Out-of-phase synchronizing at a few degrees, 120 degrees and 180 degrees | Phasor animation with torque and winding-force meters |
| 5 | HB p.62–63 | Evolution of GEK 103566 from 1994 to 2017 | Timeline: calendar intervals giving way to prime-mover-synced, then borescopic/robotic |
| 6 | HB p.12, p.14 (Figs 1–4 and table) | Condenser design curves; quarterly CDVD drift; before/after outage plot; repair table | Live "expected vs actual vacuum" gauge; deviation trend |
| 7 | HB p.8 (Fig 5, text) | Two-out-of-three exhaust-pressure trip with drifting switches | Logic diagram with setpoints sliding down until a trip |
| 8 | HB p.92–94 (Figs 1–9) | HP bypass / attemperator / CRH tee layout; crack photos; TC placement; 4-hour temperature trace; IR image | Flow animation of a leaking attemperator spraying the pipe; thermal-stress overlay |
| 9 | HB p.95–99 (Figs 1–12, Sidebar 1) | Row 2 bucket failure damage; atomizing-air compressor removal; fuel valves; end cover before and after; exhaust frame damage; outage activity list | "Anatomy of a forced outage" Gantt from Oct 10 to Dec 1; before/after end cover |
| 10 | HB p.89–90 (Tables 2–5, bar chart) | ASHRAE MERV / EN filter classes; wash strategy; F8/E10/E12 performance loss and NPV | Particle-size vs filter-class chart; slider for pressure drop vs MW lost |
| 11 | HB p.65 (table), p.64 (load profile) | Combined-cycle optimization apps; one year of dispatch for a 2×1 | Load-profile replay showing cycling |
| 12 | HB p.68–69 (Figs 1–2) | Hybrid EGT layout (battery, inverters, switchgear, GT) | Timeline of battery power and GT ramp after a dispatch signal |
| 13 | HB p.74 / AERO p.24 | Acronym sidebar (HPCR, VBV, CRF, TRF…) | On-screen glossary cards |
| 14 | HB p.26–27 (Figs 2–5) | Color-coded arc-flash kits and labels | Simple label-band graphic |
| 15 | HB p.16–19 (Figs 1–4) | Drum-level heat-trace layout; level deviation before and after | Two density columns (reference vs variable leg) |
| 16 | AERO p.65 (A–C) | VSV lever arm "smoking"; mis-secured VSV; water intrusion | Annotated photo sequence: "if it's smoking, it's rubbing" |
| 17 | AERO p.37 (24STP-3) | DLE combustor: 75 premix cups, 30 modules, 3 rings, 20 acoustic baffles | Exploded 3D DLE animation with staging rings lighting up |
| 18 | AERO p.38 (24STP-4) | How RM&D turns data into insight | Flow diagram |
| 19 | AERO p.68 (Fig 1), p.70 (Fig 2) | 7HA inlet-bleed-heat flex hose failure location; combustor camera view | Cutaway locating the hose |
| 20 | AERO p.76–77 (Figs 1–3) | HRSG internal access tool; remote-field waveform with 60–65% wall loss | Probe travelling inside a tube; waveform dip at the thinned spot |
| 21 | AERO p.78–79 (Figs 4–6) | Duct-burner element deterioration and sagging; next-generation design | Before/after |
| 22 | AERO p.80–81 (Figs 7–8) | Startup time with and without ST warming; heating-wire placement | Bar comparison |
| 23 | AERO p.82–83 (Figs 1–3, table) | Serpentine economizer return bends; side vs top access; harp sag without strongback; minimum drain-pot table | Crane-lift animation showing sag |
| 24 | AERO p.85 (Fig 2), p.88 (Figs 3–4), p.89–90 (Figs 5–8) | FT8 carbon-seal wear; end-winding bump test; bearing surface fatigue; plugged SCR catalyst; retaining ring; fuel nozzle flow test | Short photo inserts |
| 25 | AERO p.104–106 (Figs 1–13) | Generator breaker retrofill step by step (gut cell, new copper, stand-offs, lift in cell, test) | Step-by-step assembly animation |
| 26 | AERO p.56 (photo) | Ammonia piping warped by an 800F band heater with no flow | Cause-and-effect panel |
| 27 | HB p.80–81 (text data) | LMS100 forced-outage incidents and hours by subsystem | Pie or bar charts: "the core engine is rarely the culprit" |
| 28 | EPRI p.173, p.161–163 (text) | Torsional modes near twice grid frequency; vulnerable components | Multi-mass shaft model twisting; resonance band at 120/100 Hz |
| 29 | EPRI p.96 / p.217 (text) | 18-5 vs 18-18 retaining-ring damage statistics | Simple bar: arcing about 5% of rings (nearly half of the 10% with damage), SCC about 0.5% |
| 30 | EPRI p.179 (text) | Crack driving force rising and then falling as a casing crack deepens | K vs crack depth curve, reaching zero at 0.8 of wall |

EPRI also lists two posters that would make good references for animation: "Reference Poster: Turbine Bearing Damage Mechanisms" (1026557, EPRI p.119) and "Locations and Mechanisms of Turbine Steam Path Damage" (1024749, EPRI p.60). The posters are not in the text file.

---

## 4. Conflicts, dated or questionable claims

1. **Edition dating.** HB is billed as the "2018 Outage Handbook" but is Number 53, 2Q/2017. Fleet counts, bulletin numbers and organizations are 2017 vintage (HB p.1). AERO is 2025 but reports 2024 events.
2. **Robotic or limited-access inspection vs rotor-out.**
   - EPRI (2000) concluded limited-access inspections are "comparable and very often superior" to rotor-out inspections (EPRI p.221).
   - Ilie (2017) says a robot is "unlikely to meet the quality level of a direct visual inspection by a qualified individual" (HB p.63). Maughan calls robotic inspection expensive and says it may lead to rotor removal anyway (HB p.42).
   - Forum users call RoGIS potentially "unreliable", while another site ran to 138k hours on RoGIS plus inspections (AERO p.62).
   - Present both sides.
3. **Generator rotor-out intervals vary widely.** GEK 103566 has gone from 60 months (1994) to repair-driven only (2017) (HB p.62–63). BRUSH Level 3 is at 100,000 hours (AERO p.102). A Brush OEM recommendation of 50,000 hours is quoted on the forum (AERO p.61). This is a philosophy and model difference, not an error, but do not quote a single "correct" interval.
4. **Global VPI reliability.** Siemens reports no insulation-caused stator failures in more than 1,650 global-VPI windings (HB p.58, OEM claim). An AGTServices advertisement says "Numerous VPI stator failures since 2017!!!" (AERO p.31, vendor ad). Both are interested parties.
5. **Hipot.** Maughan calls it "powerful but controversial" (HB p.42). EPRI notes questions remain after about 100 years of use and studies VLF equivalence (EPRI p.145, p.151). Present it as a judgment call.
6. **Resin choice.** Maughan states, and labels as "controversial", that resin type matters little to winding performance (HB p.35). Present it as opinion.
7. **18Mn-18Cr ring inspection.** Some OEMs recommend time-based inspection of all 18-18 rings. EPRI found no time-based generic issues; damage was event-driven (EPRI p.96, p.217). GEK 103566J asks for replacement or more frequent inspection of 18Mn-5Cr rings (HB p.63), which is consistent with EPRI.
8. **Retaining-ring material confusion.** The NEC FT8 slide cites SCC of "4340 steel" magnetic retaining rings on EM generators (AERO p.90). These are not the 18-5 or 18-18 non-magnetic rings that EPRI discusses. Do not merge the two.
9. **"1500-hr start limits"** for SB 310 blades (HB p.79) is ambiguous wording. The context and AERO p.30 ("every 1500 starts") indicate starts.
10. **Formaldehyde threshold.** The text says "91-ppm threshold" in one place (AERO p.35) and "91-ppbv limit" in another (AERO p.39). The ppbv figure fits the context of tests that cannot resolve "several hundred ppb", so "ppm" is probably a typo. Verify before using.
11. **FT8 hot-section interval.** Users call the fixed 25,000-hour interval outdated for cyclic plants (AERO p.86). A vendor ad still uses 25k-hour hot-section exchanges for LM engines (AERO p.53). Use this as a teaching point on hours vs cycles.
12. **Vendor and advertising claims to label clearly** if used:
    - Dry-ice blasting gains of 3–4 MW (AERO p.53)
    - Fogging adding 20% or more and wet compression another 10–15% (AERO p.59, ad)
    - ST warming cutting startup up to 75% (AERO p.80)
    - AutoTune DLE payback in two years (AERO p.30)
    - Electric actuators maintenance-free for up to 96,000 h (HB p.31, ad)
    - Screw compressor 6 years between overhauls (HB p.43, ad)
    - AIG redesign 15–25% ammonia savings (AERO p.20)
    - Liburdi repairs at 25–30% of replacement cost (AERO p.90)
13. **SCR catalyst life of "1,000 to 40,000 hours"** (AERO p.101) is very wide. It is fine as "depends on duty" but not as a design number.
14. **The EPRI catalog is old in places.** Abstracts date from 1997 to 2016, and some software requirements (Windows XP, Flash) are obsolete. Statistics such as plant ages (2013), "average U.S. utility steam turbine is 40 years old" (2008, EPRI p.208) and "coal plants passed 35 years" (2012, EPRI p.201) are dated and differ because they come from different years.
15. **Fleet size numbers change over time.** LM6000: about 1,250 (2017) vs more than 1,300 (end 2023). LMS100: 61 (2017) vs 81 (2024). LM5000: about three dozen (2017) vs 28 (end 2022) (HB p.72, p.76, p.80; AERO p.26, p.30). Always quote with a date.
16. **Market and policy commentary** in PEC2024 (AERO p.96–100) is opinion and partly political: data-center demand, Chevron deference, U.S. policy. Avoid it in an engineering course, or date-stamp it.
17. **ASP participation.** The 2017 coverage (HB p.72–84) relies on ASP shop findings. As of 2025 the ASPs no longer present at WTUI (AERO p.14, p.26). That source of information is now harder to get.
18. **The CSA "value" anecdotes** (HB p.83) are single-user opinions, not data.

---

## 5. Suggested learning sequence and depth

The suggested length for Group E is about **3.5–4 hours** of finished video, in seven modules. Each assumes the learner has already covered GT, HRSG, ST and generator fundamentals from other groups.

| Module | Content (sections above) | Key case studies | Est. minutes |
|---|---|---|---|
| E1. Why maintenance strategy matters | 2.1, 2.14 (workforce), 2.7 (ORAP data intro) | GEK 103566 timeline; EPRI 70% statistic; LMS100 forced-outage breakdown | 20 |
| E2. Gas turbine inspections and hot-section life | 2.2, 2.3, 2.4, 2.12 | 7F wheel cracks; Frame 5 Row 2 bucket outage; filter economics | 40 |
| E3. Aeroderivative O&M: depots, swaps and fleet issues | 2.5, 2.6, 2.13 (DLE, fuel) | LM6000 HPC S3–5 EOC; No. 4B bearing truck damage; LMS100 VG blade installed 180 degrees; SAC liner life; FT8 synchronous-condensing failures | 45 |
| E4. Condition monitoring and diagnostics | 2.7 | MetalSCAN debate; AGB temperature puzzle; CDVD condenser; Effingham drifting switches; RM&D top five | 30 |
| E5. Generators: insulation, failures and testing | 2.8 | Maughan failure gallery; out-of-phase sync; Port Washington ring; Deely core; rotor-out decisions; breaker retrofill | 45 |
| E6. Steam turbine damage and protection | 2.9, 2.10 | Water induction and bowed rotors; overspeed via stop valves; PTZ corrosion fatigue; Silverhawk CRH quench cracking | 35 |
| E7. HRSG and plant-integration reliability | 2.11, 2.15, 2.16 (2.17 optional) | GT-upgrade impacts; FAC wall-loss finding; Grain stack collapse; Green Country; Mariposa ammonia; Towantic cameras | 25–30 |

**Sequencing notes**
- Put E4 (monitoring) after the equipment modules if learners need to know the hardware first. It can also be split, with each monitoring method taught inside its equipment module.
- Strong "cold open" hooks:
  - The No. 4B bearing damaged in a truck (HB p.78)
  - The blade installed backwards (HB p.82)
  - Silverhawk's four failures in "the same weld" (HB p.92–93)
  - The Frame 5 trip "just as the day shift was arriving" (HB p.95)
- A recurring theme for the course: **cycling changes everything.** It runs through AERO p.64 (aero hardware), EPRI p.53, p.79 and p.233–234 (STG and generators), EPRI p.37 (turning gear), AERO p.86 (FT8 intervals) and HB p.3 (HRSG).
- **Gaps to fill from other groups:**
  - Baseline frame-GT CI/HGP/major interval tables and the factored-hours/starts formulas
  - Hot-section coating and material fundamentals
  - Generator design basics (cooling, excitation)
  - HRSG cycle chemistry fundamentals beyond FAC mentions
