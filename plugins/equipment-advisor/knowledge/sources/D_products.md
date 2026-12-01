# D — Specific turbine products and fleets (aeroderivative and heavy-duty)

Study notes for the course designer. Group D covers named machines: GE LMS100, GE LM6000 (and some LM2500/TM2500 and GE heavy-duty data from the 2017 catalog), Siemens SGT-A35/RB211, SGT-800, SGT-750 and the Siemens heavy-duty SGT5/SGT6 line, plus a third-party piece comparing aeroderivative and heavy-duty machines.

Citation format: `(file p.N)` uses the `=== [page N] ===` markers in the text files. Files with no page markers are cited by section, for example `(sec_lm6000_exhibit, Att. 6)`. All numbers are copied from the sources. Where I worked something out myself (for example a heat-rate-to-efficiency conversion or a percentage drop), it is marked **[calc]**.

---

## 1. Source inventory

| File | Real title / what it is | Publisher | Date | Type | Relevance | Best for |
|---|---|---|---|---|---|---|
| gev_lms100_factsheet.txt | "LMS100 Aeroderivative Package" factsheet, LMS100 PA+ | GE Vernova | 09/2025 (GEA35742) | 1-page OEM factsheet | High | Current net plant ratings at 50 and 60 Hz: SC, 1x1 and 2x1 CC, ramp, turndown, start time, H2 capability |
| gev_lms100_page.txt | "LMS100 Aeroderivative Gas Turbine \| GE Vernova" web page, plus the site's whole product menu | GE Vernova | ©2026 | OEM web page | Medium | Headline numbers (~116 MW, ~44%, 8 min, 50 MW/min), the supercore swap, one-line facts for 9HA/7HA/9F/7F/9E/7E/6F/6B/LM6000/LM2500/TM2500 |
| scribd_lms100_tech_specs.txt | p.1–7: GE brochure "GE's New Gas Turbine System: Designed to Change the Game in Power Generation" (GEA13640, 11/03). p.8–12: 2008 Sound Technologies noise evaluation and a 2007 Moore Fans intercooler fan datasheet for an LMS100 project | GE Power Systems; Sound Technologies; Moore Fans | 2003; 2007–08 | Launch brochure plus vendor engineering sheets | High (p.1–7), Low (p.8–12) | LMS100 architecture: LPC from MS6001FA, CF6 supercore, intercooler, IPT, PT. Launch ISO table by variant. Service intervals. 20 configurations |
| repowering_lms100pa_cc.txt | p.1–2: Spanish sales sheet "Completa turbina de gas GE LMS100PA – disponibilidad inmediata" (a new, unused 2008 unit for sale). p.4: GE "LMS100 Power Plants" factsheet GEA34349 | Repowering Solutions (independent reseller); GE | p.4 is 09/2019 | Resale flyer plus OEM factsheet | Medium (p.4 High) | 2019 LMS100 net ratings including exhaust temperature and flow, reliability, availability, fleet hours, hot-section and overhaul hours, NOx/CO, noise. Scope list of a complete LMS100 package |
| scribd_lm6000_engine_session.txt | "LM6000 Engine Session", a 174-slide customer-conference deck. Page 134 is a garbled overlay of a 2005 LMS100 services-readiness and maintenance-pricing page | GE Power & Water, Aeroderivative Gas Turbines | 2010 | OEM user-conference training deck | High | Fleet experience, start curve, ORAP operating profiles, reliability and availability, depot and borescope findings, service bulletins, PG/PH development, DLE2 combustor, model cross sections |
| scribd_lm6000pc_time_limited_components.txt | GEK 105059 Vol. I, Ch. 13 "Critical Parts Life Management – LM6000 PC Engine" (Change 9), filed as a regulatory attachment ("OCC-26(b) Attachment 2") | GE Industrial AeroDerivative Gas Turbines | Change 9 (manual pages also cite 8/15/2007) | O&M manual chapter | High | Cycle-limited rotor parts, full/partial/trip cycle definitions, accumulated-cycle formula, life limits by part |
| wiki_lm6000.txt | "General Electric LM6000" | Wikipedia | Last edited 11 Feb 2026 (flagged for promotional tone) | Encyclopedia | Low–Medium | CF6-80C2 lineage, 3,600 rpm LP rotor drive, option names (SPRINT, STIG, water, DLE) |
| sec_lm6000_exhibit.txt | Exhibit 10.11 to an SEC filing: "Contract for Sale of Equipment and Services", GE Packaged Power and GE International (Peru) with Empresa Eléctrica Nueva Esperanza, for three LM6000PD-SPRINT DLE units at Caleta Cruz, Peru. Attaches GE specs MID-TD-0000-1/-3/-4/-5 | GE / SEC EDGAR | 26 Sep 2008 | Commercial contract (technical attachments used here) | High for guarantees and testing | Scope-of-supply description, stamped guarantee sheet, performance-test protocol (ASME PTC 22), degradation table, warranty terms, fuel and water specs, liquidated damages per kW and per Btu/kWh |
| siemens_sgt-a35.txt | "OGT-A35 Aeroderivative Gas Turbine" product page (says Siemens Energy and Siemens Gamesa are now "Omterra" and the product is renamed from SGT-A35 to OGT-A35) | Omterra (formerly Siemens Energy) | ©2026 | OEM web page | High | Current SGT-A35 SC/CC/mechanical-drive tables, 2-spool plus free power turbine, no hot lockout, H2 limits, package weights |
| megagrid_sgt-a35.txt | Page title only: "MegaGrid Supply \| Power Transformers, Turbines & HVDC 2026" | MegaGrid Supply | 2026 | Empty scrape | None | Nothing usable |
| simturbo_sgt800.txt | "SGT-800 Industrial Gas Turbine" blog | SimTurbo (simulation-software vendor) | 28 Aug 2026 | Third-party marketing blog | Medium | SGT-800 lineage (ABB GTX100), architecture (15-stage compressor, 30 DLE burners, 3-stage turbine), Panama and Leipzig references, H2 claims. Watch for errors |
| scribd_sgt800_poster.txt | "Industrial Gas Turbine SGT-800" poster, 47.5/50.5/53.0 MW | Siemens | Undated (pre-2015 era, siemens.com branding) | OEM poster | Medium | Older rating table |
| scribd_sgt800_poster_2023.txt | "Industrial gas turbine SGT-800" poster, 45–62 MW, 75% H2 | Siemens Energy | 2023 (per filename) | OEM poster | High | Current five-rating table (metric and imperial) |
| siemens_gt_portfolio.txt | "We power the world with innovative gas turbines – Siemens gas turbine portfolio" (4–593 MW) | Siemens Power and Gas | ©2017–2019 (PGDG-B10006-06-7600, 0219) | OEM catalog | High | Full Siemens line from heavy-duty to aero: data sheets, key-feature cutaways, reference projects, overview tables |
| scribd_gas_turbines_siemens.txt | Same catalog series, older edition (4–425 MW, PGDG-B10006-04) | Siemens Power and Gas | Undated; content suggests about 2015–16 (pre-HL, SGT5-8000H at 425 MW, "350,000 fired hours") | OEM catalog | Medium | Shows how ratings have grown over time (8000H, 5000F, SGT-800, A65, A35) |
| amasenergy_siemens_heavy_duty_60hz.txt | Same catalog, interactive edition (despite the filename it is not 60 Hz-only), hosted by AMAS Energy | Siemens | ©2017–2019 (same article no., 0219) | OEM interactive catalog | Medium | Updated SGT-800 49.9–62.5 MW and overview table |
| siemens_energy_cc_technical_data.txt | "Gas turbines at combined-cycle power plants – Configurations and technical data" | Siemens Energy | ©2025 | OEM CC datasheet | High | 1x1 and 2x1 CC ratings (gross) from SCC-600 up to SCC5-9000HL |
| secondwatt_rb211.txt | "Rolls-Royce RB211 Gas Turbine – Specs, Pricing & Inspection" dossier | SecondWatt (equipment broker / research) | As of 2026-11-03 | Broker dossier | Medium | RB211 variant history, used-unit inspection checklist, failure points, 8-hour gas-generator change, offshore fleet context |
| greengas_aero_vs_heavy.txt | "Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison" | Green Gas Turbines Team | Published 16 Dec 2025, updated 5 Aug 2026 | Third-party analysis | High (concepts) | Start-time "clocks", MW/min vs %/min, maintenance regimes, decision matrix, RFP checklist, current GE/Siemens/Mitsubishi examples |
| scribd_2017_gps_product_catalog.txt | "Powering the Future with Gas Power Systems – 2017 Offerings" (GEA32624) | GE Power | 12/2016 | OEM catalog (no page markers; text is jumbled) | High | GE plant and GT technical tables for 6B to 9HA, LM2500/TM2500/LM6000/LMS100. Turndown, ramp, start, compressor/turbine stage counts, pressure ratio, exhaust temperature, fuel-flexibility matrix |

Notes:
- `megagrid_sgt-a35.txt` contains nothing beyond a page title.
- Page 134 of the LM6000 deck and the 2017 catalog are badly jumbled by text extraction. Numbers taken from them were read from labelled table rows only.

---

## 2. Machine profiles

### 2.1 GE LMS100 (intercooled, "LMS" = LM aero core + MS heavy-duty parts)

**Architecture** (scribd_lms100_tech_specs p.2–4):
- GE describes it as the first intercooled gas turbine system developed for power generation, combining frame and aeroderivative technology (p.2).
- **Low-pressure compressor (LPC):** the first six stages of the MS6001FA heavy-duty compressor, with a volute that sends air to the intercooler (p.3).
- **Intercooler:** air-to-air (finned-tube, A-frame, API 661) or air-to-water (shell-and-tube; API 660, TEMA C). Cooling the air means the HPC does less work, and the cooler air used for turbine cooling allows a higher firing temperature (p.2–3, p.5).
- **"Supercore"** (the HPC, combustor, HPT and IPT modules) (p.3–4):
  - HPC based on the CF6-80C2 compressor, strengthened for an overall pressure ratio of 42:1.
  - Combustor: single annular (SAC) or DLE2.
  - HPT derived from the CF6-80E1. The p.4 cutaway labels it "2-Stage High Pressure Turbine".
  - 2-stage IPT that drives the LPC through a mid-shaft and flexible coupling.
- **Power turbine:** a 5-stage, aerodynamically coupled PT designed for the LMS100. It drives the generator from the hot end through an exhaust frame and aft shaft built to heavy-duty practice (p.2–3).
- **Effective layout:** three rotating systems — LPC+IPT, HPC+HPT, and the free PT. The 2017 catalog lists 20 compressor stages, 9 turbine stages and a 42.5:1 compression ratio (scribd_2017_gps_product_catalog, "Technical data aeroderivative (cont.)").
- **Frequency:** the generator is dual-rated for 50 or 60 Hz with **no gearbox** (p.5–6).
- **Off-frequency:** "very little power variation for up to 5% reduction in grid frequency" (p.6).
- **Controls:** dual-channel with a cross-channel link and fiber-optic distributed I/O. GE claims 90% fewer site interconnects (p.5).

**Variants, launch ISO data** (scribd_lms100_tech_specs p.7). Basis: generator terminals, 59 °F / 15 °C, 60% RH, zero inlet/exhaust losses, NOx 25 ppm.

| Model | 60 Hz MW | HR Btu/kWh | Eff. | 50 Hz MW | HR kJ/kWh | Eff. |
|---|---|---|---|---|---|---|
| DLE | 98.7 | 7,509 | 46% | 99 | 7,921 | 45% |
| SAC (water) | 102.6 | 7,813 | 44% | 102.5 | 8,247 | 44% |
| SAC (steam) | 102.1 | 7,167 | 48% | 102.2 | 7,603 | 47% |
| STIG | 112.2 | 6,845 | 50% | 110.8 | 7,263 | 50% |

- The 2003 brochure headline: 100 MW at 46% simple cycle, "10% higher than GE's highest simple cycle efficiency gas turbine available today". It also quotes 39% at 50% power, 50% with STIG and 54% in CC (p.2).
- Four basic configurations (SAC water, SAC steam, SAC STIG, DLE). Combined with the choice of intercooler and duty, GE counts 20 configuration choices. SAC is dual fuel; DLE runs on gas only (p.5).

**Current ratings** (net plant, ISO, natural gas, inlet/exhaust losses included):

| Source | SC net MW (50/60 Hz) | SC HR Btu/kWh (LHV) | SC eff. | 1x1 CC MW | 1x1 eff. | 2x1 CC MW | 2x1 eff. |
|---|---|---|---|---|---|---|---|
| 2017 catalog (GT gross at terminals: 115/118 MW, 43.4/44.1%) | 112 / 115 | 8,007 / 7,887 | 42.6 / 43.3% | 135 / 137 | 51.4 / 51.7% | 271 / 275 | 51.6 / 51.8% |
| 2019 factsheet (repowering_lms100pa_cc p.4) | 117 / 117 | 7,925 / 7,718 | 43.5 / 44.3% | 142 / 140 | 51.6 / 52.1% | 284 / 281 | 51.6 / 52.1% |
| 2025 factsheet PA+ (gev_lms100_factsheet p.1) | 112.9 / 115.8 | 7,935 / 7,773 | 43.0 / 43.9% | 134.6 / 137.2 | 51.4 / 52.0% | 269.9 / 274.8 | 51.6 / 52.1% |
| GE web page 2026 (gev_lms100_page) | "~116 MW"; table shows 50 Hz 112.9 | 7,935 (50 Hz) | "~44%"; 43% (50 Hz) | — | — | — | — |

- **Exhaust (2019):**
  - Temperature 824 °F / 440 °C at 50 Hz and 810 °F / 432 °C at 60 Hz.
  - Mass flow 234.5 kg/s. The sheet prints "516.9 lbs" — it is per second, but the unit is printed incorrectly (repowering p.4).
  - The 2003 brochure says the exhaust stays below 800 °F (427 °C). That allows a low-temperature SCR without tempering air, cheaper exhaust materials, a smaller steam plant, and up to 30 MW from duct firing (scribd_lms100_tech_specs p.5–6).
- **Starts and ramp:**
  - 8-minute start to full load. Ramp 50 MW/min (SC and 1x1) and 100 MW/min (2x1). 1x1 and 2x1 CC rapid-response hot start: 30 min (gev_lms100_factsheet; repowering p.4).
  - The 2003 brochure said 10 minutes to full power and "no cost penalty for starts and stops" (p.3).
  - 2017 catalog: ramp from 15 MW to full load in under 25 seconds; emissions-compliant turndown to 15%.
- **Plant turndown:** 28% minimum load in 2025 (1x1 and 2x1) (gev_lms100_factsheet). The 2017 catalog gave 13% (1x1) and 6% (2x1) — see Conflicts.
- **Synchronous condenser mode:** with a clutch, the unit can run as a synchronous condenser using no fuel and return from reactive to 100% real power in 8 minutes (gev_lms100_factsheet; 2017 catalog).
- **Other capabilities:**
  - Up to 30% H2 (gev_lms100_factsheet, 2025).
  - Zero-water option; dual fuel with fuel switching at full power.
  - Waste heat from the intercooler can drive desalination at up to 3,000+ gpm (repowering p.4).
  - CHP above 85% thermal efficiency when both exhaust heat and air-to-water intercooler heat are used (scribd_lms100_tech_specs p.6).
- **Reliability and fleet (2019):** reliability 99.6%, availability 96.7%, start reliability 99.7%. Fleet hours 742,897 (repowering p.4). The 2003 targets were 97.5% availability and 98.5% reliability (scribd_lms100_tech_specs p.4).
- **Emissions and noise:**
  - 2019: NOx 25 ppm, CO 95/250 ppm (@15% O2), package noise 85 dBA average, SAC combustion, legacy name PA+ (repowering p.4).
  - The 2003 brochure claimed a 7–18% lower mass emission rate (lb/kWh) than the LM6000 at 25 ppm. An 80 dBA option was planned (p.5).

**Maintenance.**
- **Intervals** (scribd_lms100_tech_specs p.4), in actual fired hours ("no multipliers for cycling are needed"):
  - On-site hot-section replacement at 25,000 h.
  - Depot hot-section overhaul and PT overhaul at 50,000 h.
  - Next on-site hot section at 75,000 h.
  - Depot maintenance at 100,000 h.
  - The 2019 sheet confirms hot section at 25,000 h and overhaul at 50,000 h (repowering p.4).
- **Supercore swap:**
  - 2003: a lease or spare supercore plus PT module can be installed in 24 hours (scribd_lms100_tech_specs p.4).
  - 2026 web page: the "modular supercore… can be exchanged in less than four days" (gev_lms100_page).
- **2005 GE service page, embedded garbled in the LM6000 deck (scribd_lm6000_engine_session p.134).** Use with caution.
  - Maintenance follows a 50,000-hour cycle, "about six years base load with 8,760 operating hours per year".
  - Hot section and combustor are refurbished after 25,000 h; the whole engine is overhauled after 50,000 h.
  - Lease-engine change-out takes 24–48 h; an unscheduled lease engine can be delivered within 72 h.
  - Notes: "Frequent starts and stops do not affect repair or overhaul intervals." Liquid fuel adds two extra hot sections over six years, at 12,500-hour intervals.
  - The page also compares an LM6000PC at 43 MW with an LMS100 at 102 MW.

**Applications.**
- Peaking and mid-range, CC, CHP, and STIG with variable steam split between turbine and process (scribd_lms100_tech_specs p.6).
- California: the CPV Sentinel 800 MW simple-cycle plant (8 units) (gev_lms100_page; 2017 catalog). LMS100s in California provide "2.8 GW… with more than 1,400 MW/minute of ramping capability" (2019, 2025). The 2017 catalog said 3 GW.

### 2.2 GE LM6000 family (PA, PB, PC, PD, PF, PG, PH, plus SPRINT; later "VELOX PC/PF+ Sprint")

**Architecture.**
- **Lineage:** derived from the CF6-80C2 turbofan. Additions include an expanded turbine section to turn thrust into shaft power, deck mounts and reworked controls (wiki_lm6000).
- **Twin spool:** 54,610 shp (40,720 kW) can be taken "from either end" of the LP rotor at 3,600 rpm. That drives a 60 Hz 2-pole generator directly, so no separate power turbine is needed (wiki_lm6000).
- **Contract scope description:** two-shaft, two-spool engine with a 5-stage LPC, 14-stage HPC, 2-stage HPT and 5-stage LPT. It has a stainless-steel "last chance" FOD screen. The generator is air-cooled, 2-pole, 13.8 kV, 60 Hz with brushless excitation (sec_lm6000_exhibit, Att. 1).
- **Catalog tables:** 19 compressor stages, 7 turbine stages, compression ratio 29.6–33.5:1 depending on model. Ratings are gross at the generator terminals (scribd_2017_gps_product_catalog, aero tech data).
- **PG/PH evolution** (scribd_lm6000_engine_session p.117–121):
  - Same core, with the LP spool run at 3,930 rpm for more airflow. So it no longer runs at 3,600 rpm synchronous speed, and a gearbox is needed (see next bullet).
  - Uses the CF6-80E HPT rotor for higher temperature capability, plus an LMS100-style SAC combustor and compressor rear frame.
  - More than 93% part commonality with the PC: 20,088 engine-level parts, 2,477 part numbers, 165 new part numbers (p.118).
  - HPT airfoils: N5 single crystal, TBC, and diffuser cooling holes (p.121).
- **Gearbox:** on PG/PH, "all variants require gearbox regardless of frequency" (p.148).

**Model heritage** (scribd_lm6000_engine_session p.115, a chart of output vs year from 1985 to 2010):
- PA and PB start near 40 MW; PC (SAC) and PD (DLE) near 43–45 MW.
- PC/PD SPRINT and PF SPRINT (15 ppm) reach about 50 MW.
- PG (SAC) and PH (DLE), with or without SPRINT, reach about 55–60 MW.
- PG/PH: "25% simple cycle power push to 55MW", "18% exhaust energy [increase]", "in the same gas turbine shape". GE pitched this as a chance to repower existing units (p.116).

**Combustion options.**
- SAC with water injection ("NOx water"), steam injection or STIG; DLE (premixers); and SPRINT, which is spray intercooling for power and efficiency (wiki_lm6000).
- 2010 fleet experience (p.9): DLE PD at 25 ppm NOx (gas) and PF at 15 ppm (gas). SAC with water injection at 25 ppm (gas) and 42 ppm (liquid). The extraction also shows 25 ppm with steam injection and 65 ppm on liquid; the layout is garbled.
- **DLE technology path** (p.137): diffusion designs, then DLE1 (25 ppm), DLE1.5 (15 ppm), then LMS100 DLE2 and LM6000 PH DLE2. The development theme is putting more air into the combustion zone.
- **DLE2 combustor** (p.139–141):
  - Dual-annular with 15 premixers using TAPS (twin-annular premixed swirler).
  - Co-annular pilot and main swirlers; non-premixed pilots.
  - Acoustic abatement: conical heat shields and hot- and cold-side Helmholtz resonators.
  - Staging: inner and outer pilots from ignition to idle; inner main from idle to about 20%; inner and outer mains from about 20% to 100%.

**SPRINT** (sec_lm6000_exhibit, Att. 1, Option C):
- Atomized demineralized water is sprayed at the inlet bellmouth and between the LPC and HPC, using 8th-stage bleed air for atomization.
- It boosts the LM6000PD to "up to 50.0 MW (ISO)". The customer supplies about 22 gpm of water to spec MID-TD-0000-3.
- Depot finding: SPRINT water erodes stage-0 LPC blades, seen at about 55,000 h TSN (scribd_lm6000_engine_session p.25).

**Ratings by source.**

| Source / model | MW | Efficiency / HR | Notes |
|---|---|---|---|
| Wikipedia — PC | >43 MW | ~42% LHV | ISO (wiki_lm6000) |
| 2017 catalog — LM6000 (52) SAC | GT 46 / 52 with SPRINT; SC net 45/50 | GT 40.3% (8,458 Btu/kWh); SC net 39.4% | Exhaust 824 °F / 440 °C, PR 29.6, NOx 25 |
| 2017 catalog — LM6000 (59) SAC | GT 56/59; SC net 55/57 | 40.0%; SC net 39.3% | Exhaust 879 °F / 470 °C, PR 33.5 |
| 2017 catalog — LM6000 DLE (50) | GT 45/50; SC net 44/49 | 42.1%; SC net 41.2% | NOx 15 ppm, PR 29.8 |
| 2017 catalog — LM6000 DLE (57) | GT 53/57; SC net 51/55 | 41.7%; SC net 40.9% | Exhaust 932 °F / 500 °C, PR 32.1, NOx 25 |
| greengas (citing GE 09/2025 factsheet) — PF+ SPRINT | 56.9 MW SC; 75.8 MW 1x1 | 41.0% SC; 54.9% 1x1 | 5-min start; 1x1 RR hot start 30 min; plant ramp 30 MW/min |
| Contract guarantee 2008 — PD-SPRINT DLE at site | 47,925 kW at gen. terminals | 8,355 Btu/kWh (8,815 kJ/kWh) LHV | 89.8 °F ambient, inlet chilled to 46 °F, 120 ft elevation, 13.8 kV / 60 Hz (sec_lm6000_exhibit, Att. 6) |

- **2017 catalog CC data:**
  - SAC 1x1: 59/66 MW at 51.9%; 2x1: 118–133 MW at 52.1%.
  - DLE 1x1: 70/74 MW at 55.9%; 2x1: 140–149 MW at 56.1%.
  - Plant ramp 50 MW/min (1x1) and 100 MW/min (2x1). RR hot start 30 min.
  - Turndown 19% (SAC 1x1) and 37% (DLE 1x1). GT turndown 25% (SAC) and 50% (DLE).
  - GT startup (hot) 5 min.
- **Starts and ramp:**
  - 2010 deck (p.7): a "10 minute fast start" curve — purge, ignition and ramp to synchronous idle, warm-up at LP rotor 3,600 rpm, ramp to full load at about 12 MW/min. The 10 minutes include synchronization and breaker closure. Starting reliability: P50 100%, P10 99% (LMS100, LM6000 and LM2500, ORAP, 12 months to Jan 2010).
  - 2017 catalog: 5-minute start; maximum power in under 10 minutes; ramps at 50 MW/min starting from as low as 25% load while meeting emissions.
  - GE web 2026: "can start up in 5 minutes".
- **Fleet and reliability:**
  - 2010: more than 900 units produced, the top-selling GT in the 35–65 MW class over 10 years. Applications by unit count: simple cycle (most), cogeneration about 20%, CC more than 15% (p.5).
  - ORAP 2010: LM6000 GT availability P50 about 98.7%. DLE vs SAC package availability about 96.1% vs 98.x% (p.15–16).
  - 2017 catalog: more than 1,200 units shipped and 33 M operating hours; reliability >99.8%, availability 98.4%.
  - 2026: "~60 million operating hours and more than 1,500 units sold" (gev_lms100_page).
- **Operating profiles** (ORAP, 12 months to Jan 2010, scribd_lm6000_engine_session p.12):
  - LM2500: 135 units, average 5,014 h and 37 starts.
  - LM6000: 257 units, average 2,945 h and 106 starts.
  - LMS100: 11 units, average 1,308 h and 175 starts.
  - The scatter plot ranges from peaking (high starts, low hours) to continuous base load.

**Maintenance and time-limited parts.**
- **Cycle definitions** (scribd_lm6000pc_time_limited_components p.1–3):
  - Critical life-limited parts are those whose sudden failure "could threaten the structural integrity of the engine or its package". Their lives are counted in **cycles**, because stress comes from speed and temperature transients during starts, accelerations and decelerations.
  - **Full cycle:** zero gas-generator speed, up to a power setting above synchronous idle with the breaker closed, then shutdown.
  - **Partial cycle:** a controlled power drop of more than X% followed by a rise of more than 10%. Kp = 0 for X up to 50%, 0.1 for X from 50 to 75%, and 0.75 for X from 75 to 100%.
  - **Trip cycle:** an uncontrolled shutdown from power (for example, the fuel metering valve slamming shut). A decel to minimum load or a step to idle does not count as a trip.
  - **Accumulated cycles** = Kf × full + Kp × partial + Kt × trip. Each part is tracked by part number and serial number, including when it moves between engines as a rotable (p.2–3).
- **Declared life limits** (p.4–5): LPC stage 0–4 disks and spool at 20,000 cycles; fan forward shaft 8,500; HPC stage-1 disk 11,200 (Kt 1.97); HPC stage-2 disk 17,200 (Kt 1.96); HPC stage 3–9 spool 11,900 (Kt 1.76); CDP seal 11,300 (Kt 3.94); HPT stage-1 disk 10,100 (Kt 1.688); HPT stage-2 disk 6,200 (Kt 2.67); LPT stage-1 disk 20,000; LPT stage-2 disk 16,400. Many newer part numbers are listed as "TBD".
  - A good teaching point: a trip costs the HPT stage-2 disk 2.67 times the life of a normal cycle.
- **Field inspection limits:** set so hardware should reach the next inspection, "4000 hours, 450 cycles or annually, whichever comes first" (scribd_lm6000_engine_session p.57).
- **Lease and rotable pools, July 2010** (p.173–174): lease engines — SAC PA 8, DLE PB 1, SAC PC 13, DLE PD 5, DLE PF 2. Also rotable combustors, HPT nozzles and HPT rotors.
- **2010 depot findings:** typical removal hours and failure modes, each a candidate short visual segment (p.24–55):
  - VIGV bushing wear (about 31,000 h).
  - #1 and #3 Teflon oil-seal delamination (5,000–15,000 h), fixed with plasma thermal-spray seals (SB 254/256).
  - SAC swirler wear, liberation and cracking (G39/G42 combustor fixes, SB 208/243).
  - HPT stage-1 nozzle trailing-edge burning (about 28,000 h) and HPT stage-2 nozzle oxidation, worse in peakers. Serviceability limits were expanded to 1.2 in² missing material per vane (p.103–106).
  - LPT stage-1 nozzle platform thermal-fatigue cracking, more common in peaking duty (p.107–108).
  - LPT stage-5 blade shank separation at about 40,000 h from tip-shroud wear and flutter (p.111).
  - 11th-stage check-valve flap flutter (p.97–98).
  - DLE high NOx/CO after overhaul: new premixers cut NOx from about 28 to about 15 ppm and CO from about 22 to under 5 ppm. Premixer shroud wear limit tightened from 0.008 in to 0.004 in (p.80–84).
- **Contract warranty and test terms** (sec_lm6000_exhibit, Art. 10–14, Att. 5, 11):
  - Warranty runs 12 months after meeting guarantees, 8,000 fired hours, or 30 months after readiness to ship, whichever comes first.
  - The test should be run before 200 fired hours, in "new and clean" condition, after an off-line water wash no more than 3 days before. ASME PTC 22-1997 applies.
  - Steady state means T2 within ±4 °F, barometer within ±0.5% and power within ±2%. One test point is six reading sets at 10-minute intervals over 50 minutes.
  - SPRINT must stay on during the test.
  - Measurement tolerance is 2σ combined by root-sum-square; instrument accuracies are listed (wattmeter ±0.5%, fuel meter ±0.8% and so on).
  - Degradation table (power / heat rate): 201–400 h −0.11% / +0.06%; 401–600 h −0.17% / +0.09%; 601–800 h −0.24% / +0.12%; 801–1000 h −0.32% / +0.15%.
  - Minimum performance guarantees: 95% of output and 105% of heat rate. Liquidated damages: $785 per kW short, and $13,550 per Btu/kWh over the guaranteed heat rate. These show what each unit of heat rate is worth.
  - Noise guarantee: 85 dBA average at 3 ft (1 m) horizontal and 5 ft above grade; 65 dBA at 400 ft far field.
- **Fuel spec** (sec_lm6000_exhibit, MID-TD-0000-1):
  - Pipeline gas: 850–1,200 Btu/scf, Wobbe 45–60.
  - DLE requires a modified Wobbe Index of 40–60 and fuel LHV of at least 18,000 Btu/lb; SAC needs at least 6,500 Btu/lb. Wobbe variation beyond ±10% may need separate fuel trains.
  - At least 50 °F (28 °C) of superheat, so the gas is free of liquids (liquids risk DLE flashback).
  - Above 5% H2 a separate start fuel may be needed; above 30% H2, Group B electrical classification applies.
  - Total Na+K from all sources (fuel, air, water, steam) is limited to 0.2 ppm fuel-equivalent.
  - Gas supply 675 ± 20 psig at the baseplate (Att. 1).

### 2.3 GE LM2500 / LM2500+ / G4 and TM2500 (brief, for portfolio context)

From scribd_2017_gps_product_catalog (aero tech data and plant pages):
- **LM2500:** GT 23.8/24.8 MW (50/60 Hz), 33.9/35.1%, PR 19:1, 16 compressor stages, 6 turbine stages. DLE version 22.4/23.2 MW, NOx 15 ppm.
- **LM2500+ G4:** 34.5/37.1 MW, 35.3/37.2%, PR about 24.6, 17 compressor stages, 6 turbine stages.
- **Common to the LM2500 family:** GT turndown 50%, ramp 30 MW/min, hot start 10 min. "More than 2,200 units sold and more than 79 million operating hours"; reliability >99%, availability >98%.
- **TM2500 (trailer-mounted):** GT 34.3/37.1 MW, SC net 33.6/35.9 MW, about 31 MW on a 30 °C hot day. "5-minute start from cold metal to full power" on the plant page, but 10 min hot start in the appendix table. Installed in under 11 days (2017), or "~14 days" per GE web 2026 (gev_lms100_page).
- **2026 web:** LM2500 about 140 M hours, ">99.8% reliability". Current models are LM2500XPRESS+ G4/G5 DLE (gev_lms100_page).

### 2.4 Siemens SGT-A35 (Industrial RB211; now "OGT-A35")

**Architecture:**
- A 2-spool aeroderivative gas generator "aerodynamically coupled" to a free power turbine. Two gas-generator variants (GT61, GT62) and two or three power-turbine variants (siemens_sgt-a35).
- **Power turbines:** a high-speed PT (about 4,800–4,850 rpm; geared drive) and a newer synchronous-speed PT at 3,600 rpm for direct drive of a 60 Hz generator. The 2019 catalog lists GT30 at 3,000/3,600 rpm (50/60 Hz) (siemens_gt_portfolio p.57, p.66).
- SecondWatt describes direct-drive 2-pole or 4-pole generators at 50/60 Hz with no gearbox (secondwatt_rb211).
- **No "hot lockout":** it can restart at any time after any shutdown, which Siemens attributes to the twin-spool design (siemens_sgt-a35).
- **Combustion:** DLE option on all variants. NOx and CO 25 vppm (DLE); NOx 15–25 ppmvd. H2 up to 100% with WLE (wet low emission) burners, but only 15% with DLE (siemens_sgt-a35).
- **Fuels:** dual fuel with automatic changeover at any load; tested on high-inert offshore gases. A methanol test has been run (siemens_sgt-a35).
- **Lineage:** RB211-22, -24A/B/C, -24G, -24GT and -GZero gas generators. Mechanical-drive packages -6556 to -6762 (26.0–33.2 MW). The 44 MW RB211-H63 (2010, with Trent components). Power turbines RT56 to RT62. The GZero retrofit re-blades the IP compressor (secondwatt_rb211). The older Siemens catalog names the family SGT-A30 RB and SGT-A35 RB (the latter being the former RB211-GT30) (scribd_gas_turbines_siemens p.50).

**Current SC ratings** (2026 page; nominal **gross**, ISO, no intake/exhaust loss) (siemens_sgt-a35):

| Variant | MW(e) | Gross eff. | Heat rate kJ/kWh | Speed rpm | PR | Exhaust flow kg/s | Exhaust temp °C |
|---|---|---|---|---|---|---|---|
| GT62 DLE | 31.8 | 37.8% | 9,535 | 4,800 | 22.0 | 97.7 | 487 |
| GT62 | 32.1 | 38.0% | 9,473 | 4,800 | 22.6 | 98.6 | 483 |
| GT61 34 MW DLE | 33.7 | 39.1% | 9,199 | 4,850 | 22.4 | 97.8 | 487 |
| GT61 34 MW | 34.5 | 39.4% | 9,137 | 4,850 | 23.0 | 99.2 | 486 |
| GT61 34 MW direct drive DLE 60 Hz | 32.2 | 37.8% | 9,529 | 3,600 | 22.3 | 98.1 | 494 |
| GT61 34 MW direct drive 60 Hz | 34.5 | 38.0% | 9,476 | 3,600 | 23.6 | 101.0 | 506 |
| GT61 (column label as printed) | 38.1 | 40.5% | 8,881 | 4,850 | 24.5 | 105.4 | 484 |

- **CC, 2-pressure non-reheat (gross):** GT62 DLE 39.8 MW at 51.4% (7,005 kJ/kWh); GT61 34 MW DLE 42.6 MW at 52.8% (6,820 kJ/kWh) (siemens_sgt-a35; siemens_energy_cc_technical_data p.3).
- **Mechanical drive:** 33.1–39.5 MW, 39.4–42.0% (GT61 39 MW reaches 42.0%) (siemens_sgt-a35).
- **2019 catalog** (gross ISO): 27.2–37.4 MW(e) in power generation and 27.9–38.1 MW in mechanical drive. GT30 38 MW at 60 Hz: 37.4 MW, 39.7%, PR 25.0, 109.1 kg/s, 487 °C (siemens_gt_portfolio p.57, p.66).
- **Package (2026):** power-generation direct-drive package about 165,700 kg, 18.9 × 3.4 × 4.5 m; mechanical-drive package 72,500 kg (siemens_sgt-a35).
- **Maintenance:**
  - The gas generator "can be safely exchanged on-site within 24 hours" (siemens_sgt-a35).
  - Rolls-Royce documents cite more than 3 years of base-load running between overhauls and a gas-generator change "in as little as 8 hours". One unit passed 187,000 h by 2010. RWG has serviced 1,300+ engines, runs about 80 overhauls a year, turnarounds under 60 days (secondwatt_rb211).
- **Fleet:** more than 900 units sold and more than 50 M operating hours; more than 15 M of those hours offshore (siemens_sgt-a35).
- **Applications:** offshore platforms and FPSOs (Petrobras Lula/Guará, 32 units of GT62; P-78; Mero-3), pipeline compression (West-East pipeline in China, 30+ units), LNG and refineries (siemens_gt_portfolio p.56; siemens_sgt-a35). SecondWatt sees redeployed offshore units as 30 MW bridge power for data centers (secondwatt_rb211).
- **Used-unit inspection checklist** (secondwatt_rb211). Useful for a "life of a machine" segment:
  - Module pedigree.
  - IP compressor borescope (blade distress on high-hour -C/-G units).
  - HPT coating loss.
  - Offshore salt corrosion.
  - WLE water-train fouling.
  - Legacy control obsolescence.

### 2.5 Siemens SGT-800 (industrial, single shaft; ex-ABB GTX100)

**Lineage:** development started at ABB in 1994 and the GTX100 launched in 1997. Alstom took over the business, and Siemens bought Alstom's industrial GT line in 2003, including the Finspång factory in Sweden (simturbo_sgt800).

**Architecture** (simturbo_sgt800):
- Single shaft with **two bearings**.
- 15-stage axial compressor, pressure ratio 18.3–22:1 by rating.
- Compressor exit about 20 bar and 430 °C.
- Annular combustor with **30 third-generation DLE burners**.
- 3-stage reaction turbine.
- Turbine speed about 6,600 rpm (6,608 in older documents), so a gearbox drives the generator. Single-lift packages put the turbine, gearbox and auxiliaries on one base frame.

**Rating evolution** (ISO, natural gas, **gross**, no intake/exhaust loss):

| Source (date) | Ratings MW(e) | Efficiency | Heat rate kJ/kWh | PR | Exhaust flow kg/s | Exhaust °C |
|---|---|---|---|---|---|---|
| Old poster (scribd_sgt800_poster p.1) | 47.5 / 50.5 / 53.0 | 37.7 / 38.3 / 39.0% | 9,547 / 9,389 / 9,231 | 20.1 / 21.0 / 21.4 | 132.8 / 134.2 / 137.2 | 541 / 553 / 551 |
| ~2015 catalog (scribd_gas_turbines_siemens p.33) | 47.5 / 50.5 / 54.0 | 37.7 / 38.3 / 39.1% | 9,547 / 9,389 / 9,206 | 20.1 / 21.0 / 21.4 | 132.8 / 134.2 / 135.5 | 541 / 553 / 563 |
| 2019 catalog (siemens_gt_portfolio p.37) | 47.5 / 50.5 / 54.0 / 57.0 | 37.7 / 38.3 / 39.1 / 40.1% | … / 8,970 | … / 21.8 | … / 136.6 | … / 565 |
| 2019 interactive (amasenergy p.11, p.23) | 49.9 / 54.0 / 57.0 / 62.5 | 39.4 / 39.1 / 40.1 / 41.1% | 9,147 / 9,206 / 8,970 / 8,759 | 19.8 / 21.6 / 22.0 / 21.1 | 124.7 / 135.5 / 136.6 / 135.5 | 560 / 563 / 565 / 596 |
| 2023 poster (scribd_sgt800_poster_2023 p.1) | 45 / 50 / 56 / 57 / 62 | 38.4 / 39.4 / 39.5 / 40.1 / 41.1% | 9,381 / 9,147 / 9,123 / 8,970 / 8,759 | 18.3 / 19.8 / 22.0 / 22.0 / 21.1 | 115.1 / 124.7 / 137.7 / 136.6 / 135.5 | 547 / 560 / 564 / 565 / 596 |

- **NOx (DLE):** 15 ppmvd up to 54 MW; 15–18 ppmvd at 57 MW (siemens_gt_portfolio p.37). 15–25 ppmvd per SimTurbo.
- **Combined cycle:**
  - 2019 (net): SCC-800 1x1 66.6–80.7 MW at 53.8–58.0%; 2x1 135.4–163.1 MW at 54.7–58.6%. 2PNRH, with 3PNRH for the 57 MW rating (siemens_gt_portfolio p.37).
  - 2025 (gross, 3PNRH): 1x1 66.5–89 MW at 57.2–59.6%; 2x1 134.5–182 MW at 57.8–60.6% (siemens_energy_cc_technical_data p.6).
- **Hydrogen:**
  - The 2023 poster says "capable to burn 75% hydrogen" by volume in natural gas.
  - The 2025 CC document says "targeting 100% hydrogen capability by 2025".
  - SimTurbo separates three claims: 75% equipment capability, 30% in real projects (Leipzig Süd, 2 × 62 MW), and a path to 100%. All 30 burners were rig-tested at 30% and 50% H2.
- **Fleet:**
  - About 2015: more than 300 units and more than 4 M equivalent operating hours.
  - 2019: more than 350 units and 7 M EOH; more than 370 units (interactive edition).
  - 2026: 620 installations and more than 20 M hours, per SimTurbo citing Siemens.
- **References:** Amata B.Grimm, Thailand (18 × SGT-800 plus 9 × SST-400); Bolivia, Ende Andina (14 units, more than 1 GW added); Panama near Colón (6 units, about 440 MW CC) (siemens_gt_portfolio p.36; simturbo_sgt800).
- **Package:** classic 285,000 kg; single-lift 305,000 kg (siemens_gt_portfolio p.37).

### 2.6 Siemens SGT-750 (industrial, twin shaft with free high-speed PT)

- **2019 data** (siemens_gt_portfolio p.39):
  - Power generation: 39.8 MW(e), 40.3% gross, 8,922 kJ/kWh, 6,100 rpm, PR 24.3, 115.4 kg/s, 468 °C, NOx under 9 ppmvd (DLE).
  - Mechanical drive: 41.0 MW (41.6%) or 34.0 MW (40.4%); shaft speed range 3,050–6,100–6,405 rpm.
  - "Maintenance interval (TBO) 34 kOH / 68 kOH" and "45 kOH / 90 kOH" are printed in the power-generation and mechanical-drive areas respectively. The layout does not say which column each belongs to.
  - Running at lower load extends maintenance intervals while efficiency stays above 40% (p.38).
- **CC:** SCC-750 1x1 51.55 MW net at 53.25%; 2x1 103.74 MW at 53.58% (siemens_gt_portfolio p.39). The 2025 gross figures are 53.9 MW at 54.1% and 108.1 MW at 54.3% (siemens_energy_cc_technical_data p.5).
- **Older edition:** 39.81 MW, NOx under 15 ppmvd (scribd_gas_turbines_siemens p.35).

### 2.7 Other Siemens aero and industrial units (brief)

- **SGT-A65 (Industrial Trent 60):**
  - 2019 range: 59.6–70.8 MW(e), 41.3–43.8% gross. PR 36.6–39.9; 3,000/3,600 rpm direct; exhaust 431–447 °C. DLE or WLE; ISI = inlet spray intercooling.
  - "Cold-start to full power in less than 7 minutes". Marketed as the "Only 3 shaft integrated machine on market".
  - CC (DLE with ISI) 2x1: 166.8 MW at 54.4% net (siemens_gt_portfolio p.53).
  - About 2015 version: 53.1–66.0 MW, "under 10 minutes" (scribd_gas_turbines_siemens p.49).
- **SGT-A45 mobile:** derived from the A65 by removing the LP compressor. Three trailers, installed in under 2 weeks. 41.0 MW at 50 Hz and 44.0 MW at 60 Hz (ISO 15 °C), dropping to 39.3 and 39.6 MW at 30 °C. Water injection for NOx (siemens_gt_portfolio p.55).
- **SGT-A05 (Allison 501-K):** 4.0–5.8 MW, full power within 60 seconds, black start; 1,690 units and 127 M hours since 1963 (siemens_gt_portfolio p.59).
- **SGT-700, SGT-600, SGT-400, SGT-300, SGT-100:** industrial machines of 5–33 MW, with full tables in siemens_gt_portfolio p.41–49 and p.62–65. Twin-shaft designs serve mechanical drive.

### 2.8 Siemens heavy-duty (SGT5 = 50 Hz, 3,000 rpm; SGT6 = 60 Hz, 3,600 rpm)

**2019 catalog, simple cycle gross ISO** (siemens_gt_portfolio p.11–31, p.64):

| Model | MW | Gross eff. | HR kJ/kWh | PR | Exhaust kg/s | Exhaust °C | Key features |
|---|---|---|---|---|---|---|---|
| SGT5-9000HL | 593 | 42.8% | 8,411 | 24.0 | 1,050 | 670 | 85 MW/min ramp, GT turndown to 30%, 33,000 EBH / 1,250 ES service interval |
| SGT5-8000HL | 481 | 42.6% | 8,447 | 24.0 | 850 | 680 | as above |
| SGT6-9000HL | 405 | 42.6% | 8,451 | 24.0 | 725 | 670 | as above; 305 t |
| SGT5-8000H | 450 | >41% | <8,780 | 21.0 | 935 | 630 | >1 M fired hours (series); 445 t |
| SGT6-8000H | 310 | >40% | <9,000 | 21.0 | 650 | 645 | 289 t |
| SGT5-4000F | 329 | 41.0% | 8,780 | 20.1 | 724 | 599 | Annular walk-in combustor, 350+ sold, 17 M EOH |
| SGT6-5000F | 215 / 260 | 39.5 / 40.0% | 9,114 / 9,000 | 17.0 / 19.5 | 478 / 586 | 612 / 592 | NOx ≤9 ppm; 200 MW in 10 min from turning gear; 40 MW/min |
| SGT5-2000E | 187 | 36.5% | 9,863 | 12.8 | 558 | 536 | Two silo combustors; burns HFO/crude; ~300 sold + 270 licensed |
| SGT6-2000E | 117 | 35.4% | 10,169 | 12.0 | 368 | 532 | Up to 27 MW/min |

**Architecture highlights** (key-feature cutaways):
- **HL class** (p.12):
  - 12-stage compressor with VIGV plus 2 fast-acting VGV stages.
  - Can-annular combustion, 12 or 16 cans, dual fuel.
  - 4-stage fully air-cooled turbine.
  - Single tie-bolt rotor with Hirth serrations, which allows on-site de-stacking.
  - Hydraulic Clearance Optimization (HCO).
  - Vane 1 and blades 1 and 4 can be replaced without lifting the cover.
- **8000H** (p.18): VIGV plus 3 VGV stages; 4-stage turbine.
- **4000F** (p.22): 15-stage compressor, annular combustor with replaceable heat shields, hybrid burners, 4-stage turbine.
- **5000F** (p.26): 4-stage turbine; ULN combustor giving single-digit NOx down to 30% load; external rotor air cooler.
- **2000E** (p.32): two silo combustors lined with ceramic tiles; cold-end generator drive; emissions-compliant to 45% load.

**Combined cycle:**
- 2019, net (siemens_gt_portfolio p.11–31):
  - HL 1x1: SCC5-8000HL 708 MW, SCC5-9000HL 870 MW, SCC6-9000HL 595 MW, all >63%, plant turndown 40%.
  - SCC5-8000H 665 MW at 61%; SCC6-8000H 460 MW at 61%.
  - SCC5-4000F 1S 475 MW at 59.7%.
  - SCC6-5000F 1x1 325/387 MW at 59.5/59.6%.
  - SCC5-2000E 275 MW at 53.3%; SCC6-2000E 174 MW at 52.2%.
- 2025, gross (siemens_energy_cc_technical_data p.7–14):
  - SCC5-9000HL 880 MW 1x1 / 1,760 MW 2x1 at >64%.
  - SCC6-9000HL 655 / 1,310 MW at >64%, turndown <40%.
  - SCC5-8000H 675 MW at 62.4%; SCC6-8000H 472 MW at 61.9%.
  - SCC5-4000F 570 MW at 62.0% (385 MW version).
  - SCC6-5000F 391 MW at 60.5% (1 GT).
  - SCC5-2000E 290 MW at 55.6%; SCC6-2000E 174 MW at 52.2%.
  - Steam above 600 °C, triple pressure with reheat for the F/H/HL plants.
- **Greengas 2026, citing Siemens:** SGT6-9000HL at 440 MW in simple cycle and 655 MW CC at more than 64%, 85 MW/min. Selected for the 420 MW Bristow peaking plant in Oklahoma (announced June 2026, COD 2029) (greengas_aero_vs_heavy).

**References** (siemens_gt_portfolio p.10–30):
- Lausward Fortuna, Düsseldorf: SCC5-8000H 1S, 603.8 MW(e) plus up to 300 MW(th).
- Beni Suef / New Capital / Burullus, Egypt: 3 × 4.8 GW, 24 × SGT5-8000H.
- Keadby II, UK: 840 MW 1x1, SGT5-9000HL.
- Lincoln County, NC (Duke): HL validation.
- Marsh Landing (NRG): 4 × SGT6-5000F in open cycle, 720 MW.
- Shoaiba, Saudi Arabia: crude-oil CC, 10 × SGT6-2000E.

### 2.9 GE heavy-duty (2017 catalog, net plant, ISO) — for comparison only

From scribd_2017_gps_product_catalog (heavy-duty tech data and plant pages):

| Model | Hz | SC net MW | SC eff. | PR | Exhaust °C | GT ramp MW/min | 1x1 CC MW / eff. | RR hot start (CC) |
|---|---|---|---|---|---|---|---|---|
| 9HA.02 | 50 | 544 | 43.9% | 23.8 | 636 | 88 | 804 / 63.5% | <30 min |
| 9HA.01 | 50 | 446 | 43.1% | 23.5 | 629 | 65 | 659 / 63.4% | <30 min |
| 7HA.02 | 60 | 372 | 42.5% | 23.1 | 638 | 50 | 560 / 63.1% | <30 min |
| 7HA.01 | 60 | 289 | 41.9% | 21.6 | 627 | 55 | 436 / 62.1% | <30 min |
| 9F.06 | 50 | 359 | 41.9% | 19.5 | 611 | 65 | 532 / 62.2% | <30 min |
| 7F.05 | 60 | 241 | 39.8% | 18.6 | 643 | 40 | 376 / 60.3% | 25 min |
| 9E.03 | 50 | 132 | 34.6% | 13.1 | 544 | 50 | 204 / 53.3% | 38 min |
| 6F.03 | 50/60 geared | 82 | 36.2% | 16.4 | 606 | 7 | 125 / 56.0% | 45 min |
| 6B.03 | 50/60 geared | 44 | 33.5% | 12.7 | 551 | 20 | 68 / 51.5% | 30 min |
| 7E.03 | 60 | 91 | 33.9% | 13.0 | 552 | 40 | 142 / 52.5% | 35 min |

- **Other catalog facts:**
  - Bouchain (EDF, 9HA.01): 62.22% CC efficiency, more than 605 MW, full power in under 30 minutes.
  - 7HA 2x1 can turn down to about 18% of base load while staying emissions-compliant.
  - Heavy-duty "startup time, conventional/peaking" is listed per model, for example 9HA "23/–" min and 7F.05 21/11 min.
- **2026 GE web:** 7HA.02 is 384 MW and 7HA.03 is 430 MW. The 7F load-follows at 40 MW/min; the 7E reaches 100% load in 10 minutes; the 6F.03 has 32,000-hour combustion and hot gas path intervals; the 9E runs on 52 fuel types (gev_lms100_page).
- **Greengas, citing GE 2025:** 7HA.03 SC 430 MW at 43.3%, 10 minutes to full GT load, 75 MW/min. 1x1 640 MW at 63.9% with a rapid-response hot start under 30 min. Minimum load 26% (1x1) and 15% (2x1).

---

## 3. Topics (concepts, explained with cited numbers)

### 3.1 Aeroderivative vs heavy-duty: the business case
- **Definitions** (greengas_aero_vs_heavy; siemens_gt_portfolio p.51):
  - Aeroderivatives adapt jet-engine cores: high power density, multiple spools, low thermal mass, modular cores that are swapped rather than repaired in place.
  - Frame (heavy-duty) machines are built for stationary duty: large single blocks, the best CC efficiency, more work done in place.
  - A middle group of "industrial" turbines (SGT-800, SGT-750, 6B/6F) has features of both.
- **Where aeros win:**
  - Small modular blocks with N+1 redundancy and very fast starts from offline (SGT-A05 60 s; LM6000 5 min; LMS100 8 min).
  - Frequent cycling. GE says its aeros can do "short 15-minute cycles several times per day without affecting maintenance intervals"; the LMS100 counts actual fired hours "no multipliers for cycling".
  - Offshore and weight-limited sites (SGT-A35 package about 166 t including the generator).
  - Mobile power (TM2500, SGT-A45).
  - Engine exchange maintenance: LMS100 supercore in 24 h (2003) or under 4 days (2026); SGT-A35 gas generator within 24 h (greengas; scribd_lms100_tech_specs p.4; siemens_sgt-a35).
- **Where frames win:** CC efficiency at scale (above 63–64% for H/HL), hundreds of MW per unit, large steam hosts, fewer auxiliaries per GW (greengas; siemens_energy_cc_technical_data p.13–14).
- **Myth-busting point for the course:** "aero for peaking, frame for baseload" is now only a starting hypothesis. A 7HA.03 reaches full GT load in 10 minutes. HL ramps at 85 MW/min. A 420 MW SGT6-9000HL is being built as a peaker (greengas).
- **Maintenance philosophy:**
  - Aero life is tracked by hours plus cycles on critical rotating parts (LM6000 GEK 105059 cycle accounting), and the engine or module is swapped.
  - Heavy-duty life uses factored hours and starts or equivalent base hours. Siemens HL: 33,000 EBH / 1,250 equivalent starts (siemens_gt_portfolio p.11). Greengas warns that factors vary by frame and LTSA.

### 3.2 Start time and ramp rate — define the "finish line"
- **Four clocks** (greengas): command to breaker closure; to emissions-compliant minimum load; to full GT load; to full CC plant load. The thermal state also matters (hot, warm, cold).
- **Example of an anatomy-of-a-start animation:** the LM6000 10-minute curve (2010) runs purge, ignition, synchronous idle, warm-up at LP 3,600 rpm, then a ramp of about 12 MW/min to full load, including sync and breaker closure (scribd_lm6000_engine_session p.7).
- **Aero vs CC start:** a 5-minute SC start becomes a 30-minute rapid-response hot start once an HRSG and steam turbine are added. GE lists 30 min for LMS100 1x1 and 2x1 CC (gev_lms100_factsheet) and for LM6000 CC (2017 catalog; greengas). A 7HA.03 CC is under 30 min.
- **MW/min vs %/min:** a 57 MW LM6000 at about 50 MW/min covers most of its rating per minute; a 430 MW 7HA.03 at 75 MW/min adds more MW in absolute terms (greengas). Plant ramps double with 2x1 (LMS100 50 → 100 MW/min).
- **Grid-support extras:**
  - LMS100 synchronous condenser mode with an 8-minute return to real power (gev_lms100_factsheet).
  - LM6000 Hybrid EGT: a 10 MW battery covers the response until the turbine is online (SCE, 2017) (greengas).
  - An offline turbine provides no inertia until synchronized (greengas).
- **Turndown matters for load-following:** LMS100 GT turndown 15% vs LM6000 DLE 50% vs SAC 25% (2017 catalog). Heavy-duty CC 1x1 typically 26–49% (catalog; greengas).

### 3.3 50 Hz vs 60 Hz — how each design reaches synchronous speed
- Generator synchronous speed is 3,000 rpm (50 Hz) or 3,600 rpm (60 Hz) for 2-pole machines.
- **Heavy-duty frames** are built as separate 50 Hz and 60 Hz models. The 60 Hz version is roughly a scaled-down version of the 50 Hz one: SGT5-8000H 450 MW at 3,000 rpm vs SGT6-8000H 310 MW at 3,600 rpm; 9HA.01 446 MW vs 7HA.01 289 MW (siemens_gt_portfolio p.64; 2017 catalog).
- **Small frames** (6B.03, 6F) are "geared" and serve both frequencies (2017 catalog).
- **Aeroderivatives** handle frequency through their spool and power-turbine design:
  - LM6000 PC-era: the LP rotor runs at 3,600 rpm, giving direct 60 Hz drive (wiki_lm6000).
  - LM6000 PG/PH: LP at 3,930 rpm, so a gearbox is required regardless of frequency (scribd_lm6000_engine_session p.117, p.148).
  - LMS100: free PT, dual-rated 50/60 Hz without a gearbox (scribd_lms100_tech_specs p.5–6).
  - SGT-A35: high-speed PT at 4,800–4,850 rpm (geared), or the synchronous PT at 3,000/3,600 rpm (direct) (siemens_sgt-a35; siemens_gt_portfolio p.66).
  - SGT-A65: 3,000/3,600 rpm direct.
  - SGT-800 (6,600 rpm) and SGT-750 (6,100 rpm) use gearboxes (siemens_gt_portfolio p.64).
- **Output differs slightly by frequency** even on dual-rated units. LMS100 2025: 112.9 MW at 50 Hz vs 115.8 MW at 60 Hz (gev_lms100_factsheet). SGT-A45: 41 vs 44 MW.

### 3.4 ISO rating conditions and the "basis" problem
- **ISO conditions:**
  - 15 °C (59 °F), 60% RH, sea level. GE GT ratings in the catalog are at the generator terminals with inlet and exhaust losses excluded and unity power factor. GE plant ratings are net, with inlet/exhaust losses included and 0.8 PF (2017 catalog appendix note).
  - The LMS100 2003 table: 59 °F, 60% RH, 0/0 losses, spec gas LHV 19,000 Btu/lb (scribd_lms100_tech_specs p.7).
- **Four bases to watch** (greengas): net vs gross; LHV vs HHV; with or without inlet/exhaust losses; SC vs CC.
- **Siemens practice:**
  - SC and mechanical-drive data are **gross** with no intake/exhaust loss.
  - CC data in the 2019 catalog are **net** (siemens_gt_portfolio p.5). The 2015 edition adds a 50 mbar condenser assumption (scribd_gas_turbines_siemens p.5).
  - The 2025 CC sheet is **gross** (siemens_energy_cc_technical_data). The same plant therefore shows a different number in each document.
- **GE 2025 LMS100 sheet:** net plant with inlet/exhaust losses but no balance of plant (gev_lms100_factsheet).
- **Site vs ISO, a real case:** the LM6000PD-SPRINT guarantee in Peru was 47,925 kW and 8,355 Btu/kWh. Conditions: 89.8 °F ambient, inlet chilled to 46 °F, inlet loss below 5 inH2O, exhaust loss below 6 inH2O, new and clean (under 200 h). The ISO SPRINT rating was "up to 50.0 MW" (sec_lm6000_exhibit, Att. 1 and Att. 6).
- **Acceptance testing** corrects raw test data to guarantee conditions with site curves and allows for measurement uncertainty (2σ, RSS) (sec_lm6000_exhibit, Att. 5).

### 3.5 Heat rate ↔ efficiency conversion
- Efficiency (LHV) = 3,412.14 / HR (Btu/kWh) = 3,600 / HR (kJ/kWh). **[calc] checks:**
  - LMS100 50 Hz: 7,935 Btu/kWh gives 43.0%, as printed (gev_lms100_factsheet).
  - SGT-800 62 MW: 8,759 kJ/kWh gives 41.1%, as printed (scribd_sgt800_poster_2023).
  - Siemens HL CC: below 5,625 kJ/kWh means above 64.0%, as printed (siemens_energy_cc_technical_data p.13).
- 1 Btu/kWh = 1.055 kJ/kWh. For example, 7,935 Btu/kWh = 8,372 kJ/kWh (gev_lms100_factsheet).
- Mechanical-drive heat rates are also quoted in Btu/hp·h, for example SGT-750 41 MW at 6,121 Btu/hph = 8,209 Btu/kWh (siemens_gt_portfolio p.63).
- **Why it matters in money:** the 2008 LM6000 contract set liquidated damages at $13,550 for each Btu/kWh above the guaranteed heat rate and $785 for each kW short (sec_lm6000_exhibit, Art. 10). A small heat-rate slip has a clear price.
- **Degradation:** the contract's table shows heat rate rising 0.15% and power falling 0.32% by 1,000 h (sec_lm6000_exhibit, Att. 11). Water-washing restores compressor performance (soak wash, MID-TD-0000-5).

### 3.6 Derating with ambient temperature and site (and how designs fight it)
- **Hot-day loss with published numbers:** SGT-A45 at 15 °C vs 30 °C — 41.0 to 39.3 MW at 50 Hz (−4% **[calc]**) and 44.0 to 39.6 MW at 60 Hz (−10% **[calc]**). Exhaust temperature rises from 477 to 501 °C and from 483 to 498 °C (siemens_gt_portfolio p.55).
- **TM2500:** ISO 33.6/35.9 MW net vs "31 MW hot day performance at 30 °C" (2017 catalog).
- **Design responses:**
  - LMS100: "low hot-day lapse rate", "sustained hot-day power"; the intercooler lets it sustain output (scribd_lms100_tech_specs p.3, p.6). An evaporative cooling option adds power in hot climates (p.5).
  - SPRINT spray intercooling (LM6000) and ISI inlet spray (SGT-A65) recover mass flow (sec_lm6000_exhibit Option C; siemens_gt_portfolio p.53).
  - Inlet chilling coils: the Peru LM6000s chilled 89.8 °F air to 46 °F (sec_lm6000_exhibit, Option D, Att. 6).
  - The SGT-A35 is "optimized for hot climates, delivering significantly more power at 30 °C than its predecessors" (siemens_sgt-a35).
- **Off-frequency:** the LMS100 holds power for up to a 5% frequency drop (scribd_lms100_tech_specs p.6). Fast-acting IGVs on the SGT-2000E help stabilize grid frequency (siemens_gt_portfolio p.32).

### 3.7 Combined-cycle building blocks
- **Exhaust temperature sets the HRSG design.** Aeros run 414–500 °C (LMS100 422/414 °C GT; LM6000 440–500 °C); frames run 599–680 °C. So aeros pair with 2-pressure non-reheat bottoming cycles at about 900 psia / 62 bar, while F/H frames use 3-pressure reheat at about 2,400–2,685 psia (165–185 bar) and 585–600 °C (2017 catalog appendix; siemens_energy_cc_technical_data).
- **CC efficiency ladder** **[assembled from sources]:**
  - SGT-600 CC about 50–51%; LMS100 CC about 51–52%; SGT-A35 CC 51–53%; LM6000 DLE CC about 56%.
  - SGT-800 CC 57–61%; F class about 60–62%; H/HL 62–64%+.
  - The LMS100's high SC efficiency gives a *smaller* gain from CC because its exhaust is cooler. Teach this as a trade-off. GE's 2003 brochure presents the low exhaust temperature as cheaper steam-plant hardware (scribd_lms100_tech_specs p.6).
- **Naming:** 1x1 means 1 GT + 1 HRSG + 1 ST; 2x1 means 2 GT + 2 HRSG + 1 ST; "1S" means single-shaft (GT and ST on one generator) (siemens_gt_portfolio p.21, p.25).

### 3.8 Emissions control options (product view)
- **Wet (diluent) systems:** water or steam injection (LM6000 SAC, LMS100 SAC, SGT-A35 WLE, SGT-A65 WLE). Typically 25 ppm on gas and 42 ppm on liquid (scribd_lm6000_engine_session p.9; siemens_gt_portfolio p.55).
- **Dry low emissions (DLE/DLN):** LM6000 DLE 15–25 ppm; LMS100 DLE2 25 ppm; SGT-800 15 ppm; SGT-750 under 9 ppm; SGT6-5000F 9 ppm; HL down to 2 ppm with SCR (various).
- **Hydrogen trade-off:** wet systems tolerate more H2. SGT-A35 reaches 100% H2 with WLE but only 15% with DLE (siemens_sgt-a35).
- **DLE sensitivities:** fuel Wobbe Index (40–60 for LM6000 DLE), liquids and heavy hydrocarbons (DLE gas-manifold braze failures traced to deposits), and premixer wear after overhaul (sec_lm6000_exhibit MID-TD-0000-1; scribd_lm6000_engine_session p.80–86).

### 3.9 Product catalogs: how to read them
- Each OEM catalog mixes **gross GT-only** and **net plant** tables. Read the footnote first (2017 catalog appendix note; siemens_gt_portfolio p.5).
- Ratings rise between editions for the same name (SGT-800, SGT5-8000H, LMS100). Always quote the edition year.
- GE plant pages list start time ("RR Hot", purge credit recognized) and "Fast Ramp via AGC" ramp rates (2017 catalog footnotes). These are best-case plant values, not GT-only values.

---

## 4. Comparison tables (ready for slides)

### 4.1 Aeroderivative / industrial units, simple cycle, ISO

| Machine | Type / spools | MW | Eff. | Basis | PR | Exhaust °C | Exhaust kg/s | Shaft rpm (output) | Fastest start | Source |
|---|---|---|---|---|---|---|---|---|---|---|
| GE LMS100 PA+ | Intercooled, 3 shafts (LP spool, HP spool, free PT) | 112.9 / 115.8 (50/60 Hz) | 43.0 / 43.9% | Net plant | 42.5 | 440 / 432 (2019) | 234.5 | 3,000/3,600 direct | 8 min | gev_lms100_factsheet; repowering p.4; 2017 catalog |
| GE LM6000 PF+ SPRINT | 2 spools, LP drives load | 56.9 | 41.0% | Net (per greengas) | ~29.6–33.5 (catalog range) | 440–500 (catalog range) | — | 3,600 (PC-era); geared (PG/PH) | 5 min | greengas; 2017 catalog; wiki |
| GE LM2500+ G4 | 2-shaft with PT | 34.5 / 37.1 | 35.3 / 37.2% | Gross GT | 24.6 / 24.7 | — | — | — | 10 min hot | 2017 catalog |
| GE TM2500 | Trailer LM2500-based | 34.3 / 37.1 | 35.3 / 37.2% | Gross GT | 24.5 / 24.7 | 517 / 510 | — | — | 5–10 min | 2017 catalog |
| Siemens SGT-A65 | 3 shafts, Trent 60 | 59.6–70.8 | 41.3–43.8% | Gross | 36.6–39.9 | 431–447 | 165–178 | 3,000/3,600 direct | <7 min | siemens_gt_portfolio p.53 |
| Siemens SGT-A35 GT61 | 2-spool GG + free PT | 33.7–34.5 | 39.1–39.4% | Gross | 22.4–23.0 | 486–487 | ~98–99 | 4,850 (geared) or 3,600 direct | No hot lockout (time not stated) | siemens_sgt-a35 |
| Siemens SGT-A45 mobile | A65 core without LPC | 41.0 / 44.0 | 38.9 / 40.4% | Gross | 27.7 / 27.9 | 477 / 483 | 127 / 126 | 3,000/3,600 | — | siemens_gt_portfolio p.55 |
| Siemens SGT-800 (62 MW) | Single shaft, 2 bearings | 62 | 41.1% | Gross | 21.1 | 596 | 135.5 | 6,600 (geared) | — | scribd_sgt800_poster_2023 |
| Siemens SGT-750 | Twin shaft, free high-speed PT | 39.8 | 40.3% | Gross | 24.3 | 468 | 115.4 | 6,100 (geared) | — | siemens_gt_portfolio p.39 |
| Siemens SGT-A05 | 501-K | 4.0–5.8 | 29.7–33.2% | Gross | 10.3–14.1 | 494–560 | 15.4–21.4 | 14,200–14,600 | 60 s | siemens_gt_portfolio p.59 |

### 4.2 Heavy-duty, simple cycle (latest data in group)

| Machine | Hz / rpm | MW | Eff. | PR | Exhaust °C | GT ramp MW/min | Source |
|---|---|---|---|---|---|---|---|
| Siemens SGT5-9000HL | 50 / 3,000 | 593 | 42.8% gross | 24.0 | 670 | 85 | siemens_gt_portfolio p.11 |
| Siemens SGT6-9000HL | 60 / 3,600 | 405 (2019); 440 (2026 per greengas) | 42.6% | 24.0 | 670 | 85 | siemens_gt_portfolio p.11; greengas |
| GE 9HA.02 | 50 | 544 | 43.9% net | 23.8 | 636 | 88 | 2017 catalog |
| GE 7HA.03 | 60 | 430 | 43.3% | — | — | 75 | greengas; gev_lms100_page |
| Siemens SGT5-8000H | 50 | 450 | >41% | 21.0 | 630 | — | siemens_gt_portfolio p.15 |
| Siemens SGT5-4000F | 50 | 329 | 41.0% | 20.1 | 599 | — | siemens_gt_portfolio p.21 |
| Siemens SGT6-5000F | 60 | 215 / 260 | 39.5 / 40.0% | 17.0 / 19.5 | 612 / 592 | up to 40 | siemens_gt_portfolio p.25 |
| GE 7F.05 | 60 | 241 | 39.8% | 18.6 | 643 | 40 | 2017 catalog |
| Siemens SGT5-2000E | 50 | 187 | 36.5% | 12.8 | 536 | — | siemens_gt_portfolio p.29 |
| GE 9E.03 | 50 | 132 | 34.6% | 13.1 | 544 | 50 | 2017 catalog |
| Siemens SGT6-2000E | 60 | 117 | 35.4% | 12.0 | 532 | up to 27 | siemens_gt_portfolio p.31 |

### 4.3 Combined-cycle 1x1 / 2x1 snapshot

| Plant | 1x1 MW / eff. | 2x1 MW / eff. | Basis | Bottoming | Source |
|---|---|---|---|---|---|
| LMS100 PA+ | 134.6 / 51.4% (50 Hz); 137.2 / 52.0% (60 Hz) | 269.9 / 51.6%; 274.8 / 52.1% | Net | 2PNRH | gev_lms100_factsheet |
| LM6000 DLE (57) | 70/74 / 55.9% | 140–149 / 56.1% | Net | 2PNRH | 2017 catalog |
| LM6000 PF+ SPRINT | 75.8 / 54.9% | — | Net | — | greengas |
| SGT-A35 GT61 DLE | 42.6 / 52.8% | — | Gross | 2PNRH | siemens_sgt-a35 |
| SGT-800 62 MW | 89 / 59.6% | 182 / 60.6% | Gross | 3PNRH | siemens_energy_cc_technical_data p.6 |
| SGT-750 | 53.9 / 54.1% | 108.1 / 54.3% | Gross | 2PNRH | siemens_energy_cc_technical_data p.5 |
| SCC6-5000F (260 MW) | 391 / 60.5% | 790 / 60.7% | Gross | 3PRH | siemens_energy_cc_technical_data p.9 |
| SCC5-8000H | 675 / 62.4% | 1,350 / 62.4% | Gross | 3PRH | siemens_energy_cc_technical_data p.12 |
| SCC5-9000HL | 880 / >64% | 1,760 / >64% | Gross | 3PRH | siemens_energy_cc_technical_data p.14 |
| GE 9HA.02 | 804 / 63.5% | 1,613 / 63.7% | Net | 3PRH | 2017 catalog |
| GE 7HA.03 | 640 / 63.9% | >64% (2x1) | Net | — | greengas |

### 4.4 Flexibility and maintenance snapshot

| Machine | SC start | CC hot start | Ramp (SC / 2x1) | GT or plant turndown | Major interval | Swap concept | Source |
|---|---|---|---|---|---|---|---|
| LMS100 | 8 min | 30 min | 50 / 100 MW/min | GT 15%; plant 28% (2025) | HS 25 kh, overhaul 50 kh (fired hours, no cycle multipliers) | Supercore 24 h (2003) / <4 days (2026) | gev_lms100_factsheet; scribd_lms100_tech_specs p.4; 2017 catalog |
| LM6000 | 5 min (2017+); 10 min (2010) | 30 min | 50 / 100 MW/min | SAC 25%, DLE 50% (GT) | Borescope 4,000 h / 450 cycles / annual; rotor parts cycle-limited (e.g. HPT S2 disk 6,200 cycles) | Lease engine | scribd_lm6000_engine_session p.7, p.57; time-limited p.4 |
| SGT-A35 | — (no hot lockout) | — | — | — | >3 years base load between overhauls (RR, via SecondWatt) | Gas generator ≤24 h (Siemens) / 8 h (RR) | siemens_sgt-a35; secondwatt_rb211 |
| SGT-750 | — | — | — | — | TBO 34/68 kOH; 45/90 kOH | — | siemens_gt_portfolio p.39 |
| Siemens HL | Fast cold start, hot restart | — | 85 MW/min | GT 30%; CC 40% | 33,000 EBH / 1,250 ES | In place (blades replaceable without rotor lift) | siemens_gt_portfolio p.11–12 |
| SGT6-5000F | 200 MW in 10 min from turning gear | — | 40 MW/min | GT 30%; CC 20% | — | — | siemens_gt_portfolio p.25 |
| GE 7HA.03 | 10 min to full GT load | <30 min | 75 MW/min | 1x1 26%; 2x1 15% | Factored hours/starts (GER-3620P) | In place | greengas |

---

## 5. Visuals worth recreating

| # | Source | What it shows | Suggested animation |
|---|---|---|---|
| V1 | scribd_lms100_tech_specs p.2 | LMS100 schematic: LPC, intercooler loop, HPC, combustor, HPT, IPT, PT, output shaft, labelled by parentage (LM aero / MS frame) | Colour-code parts by origin (frame vs aero). Animate airflow out to the intercooler and back |
| V2 | scribd_lms100_tech_specs p.4 | Cross-section: radial inlet, LPC, duct to intercooler, supercore, 2-stage IPT, 5-stage PT, hot-end drive shaft coupling | Supercore "lift-out and swap" sequence (24 h vs months of in-place repair) |
| V3 | scribd_lms100_tech_specs p.5 | Plant layout with air-to-air vs air-to-water intercooler, VBV stack, aux skid, generator; configuration table (SAC water / steam / STIG / DLE) | Toggle between intercooler types; configuration picker |
| V4 | scribd_lms100_tech_specs p.7 | ISO performance by variant, 50/60 Hz | Bar chart: power vs efficiency for DLE/SAC/STIG |
| V5 | scribd_lm6000_engine_session p.7 | 10-minute start curve: HPC rpm vs time with purge, ignition, sync idle, warm-up, ramp at ~12 MW/min | Animated start timeline; contrast with greengas's four clocks |
| V6 | scribd_lm6000_engine_session p.12 | ORAP scatter: starts vs hours per year (peaking → base load) for LM2500/LM6000/LMS100 | Duty-cycle map that later explains maintenance factors |
| V7 | scribd_lm6000_engine_session p.115 | LM6000 output growth 1985–2010 by model (PA → PH, SPRINT) | Timeline "family tree" |
| V8 | scribd_lm6000_engine_session p.117–121 | PG vs PC changes: LP shaft 3,930 rpm, CF6-80E HPT rotor, N5/TBC airfoils | Exploded view of the HPT airfoil cooling features |
| V9 | scribd_lm6000_engine_session p.137–141 | DLE technology path (diffusion → DLE1 → DLE1.5 → DLE2); DLE2 dual-annular TAPS combustor; three staging modes | Combustor cutaway with fuel staging lighting up by load band |
| V10 | scribd_lm6000_engine_session p.163 | Cross sections of LM6000 PA, PB, PC, PD | Side-by-side comparison of SAC vs DLE combustor envelopes |
| V11 | scribd_lm6000_engine_session p.14–16 | ORAP reliability and availability P25/P50/P75, DLE vs SAC | Simple KPI chart |
| V12 | scribd_lm6000pc_time_limited_components p.3–5 | Cycle formula plus life-limit table | "Life bank" animation: each start, trip and partial cycle withdraws from the disk's cycle account (trip costs 2.67× on the HPT S2 disk) |
| V13 | scribd_lm6000_engine_session p.24–55, 58–68 | Depot and borescope findings (oxidation, TBC spalling, swirler cracking) with serviceability tables | Borescope "inspection walk-through" segment |
| V14 | siemens_gt_portfolio p.3 / amasenergy p.3 | Portfolio range chart, 4–593 MW, split by heavy-duty/industrial/aero and 50/60 Hz | Opening map of the market |
| V15 | siemens_gt_portfolio p.12, 18, 22, 26, 32 | Key-feature cutaways: HL, 8000H, 4000F, 5000F, 2000E (compressor VGVs, combustor type, 4-stage turbine, HCO, Hirth rotor) | "Compare three combustor types": silo (2000E) vs annular (4000F) vs can-annular (H/HL) |
| V16 | siemens_sgt-a35 (Core engine section); siemens_gt_portfolio p.57 | 2-spool gas generator + free PT; GG and PT variants | Modular "mix and match" GG + PT animation; direct vs geared drive |
| V17 | scribd_sgt800_poster_2023 p.1–2 | Five-rating table (45–62 MW) | Animated rating "ladder" vs year of upgrade |
| V18 | siemens_energy_cc_technical_data p.1 | 1x1 and 2x1 configuration icons with MW for every Siemens CC plant | Configuration builder: add GT/HRSG/ST blocks |
| V19 | 2017 catalog "50 Hz / 60 Hz portfolio by rating" | Bar chart from TM2500 (34 MW) to 9HA.02 (544 MW) | Show both OEM portfolios on one axis |
| V20 | 2017 catalog fuels matrix | Fuel capability by model (LM/TM2500 … 9HA) | Heat-map of fuel flexibility |
| V21 | sec_lm6000_exhibit Att. 11 | Degradation table, 0–1,000 h | Line chart of power/HR drift, then a water-wash "reset" |
| V22 | greengas (text) | Four start clocks; MW/min vs %/min; decision matrix | Explainer graphics (no original figure) |

---

## 6. Conflicts between sources (with dates) and marketing flags

1. **LMS100 output and efficiency have shifted over time.**
   - 2003: about 100 MW at 46% (DLE 98.7 MW at 46%, gross, zero losses) (scribd_lms100_tech_specs p.2, p.7).
   - 2017: GT 115/118 MW at 43.4/44.1% gross; SC net 112/115 MW at 42.6/43.3% (catalog).
   - 2019: 117/117 MW at 43.5/44.3% net (repowering p.4).
   - 2025: 112.9/115.8 MW at 43.0/43.9% net (gev_lms100_factsheet).
   - Differences come from the basis (gross vs net, losses) and product updates (PA → PA+). The 2003 46% DLE figure was never repeated in later sheets.
2. **LMS100 1x1 CC 50 Hz vs 60 Hz.** 2019 gives 142 MW (50 Hz) vs 140 MW (60 Hz), but 2017 and 2025 show 60 Hz higher (135/137; 134.6/137.2). Likely a 2019 sheet quirk.
3. **LMS100 "emergency ramp" of 500 MW/min vs 50 MW/min.**
   - "Up to 500 MW/minute": 2017 catalog, 2019 factsheet, 2026 web page.
   - "Up to 50 MW/minute": 2025 factsheet.
   - Every rating table lists 50 MW/min (SC). The 500 figure is almost certainly a long-running typo. **Do not use 500.**
4. **LMS100 start time and turndown.**
   - Start: 10 min to full power (2003) vs 8 min (2017 onward).
   - Plant minimum load: 13% (1x1) and 6% (2x1) in 2017 vs 28% in 2025. Possibly a change in definition (emissions-compliant or not) — flag it.
   - California fleet: 3 GW (2017) vs 2.8 GW (2019, 2025).
5. **LMS100 module swap:** 24 h (2003 supercore + PT) vs "less than four days" (2026 web).
6. **LM6000 start time:** 10 min (2010 deck p.7) vs 5 min (2017 catalog, 2026 web, 2025 factsheet per greengas). Different models and eras; the 5-min figure is hot start to full power.
7. **LM6000 fleet counts:**
   - 2010: more than 800 installed and about 18 M h (deck p.116), but "more than 900 units produced" elsewhere in the same deck (p.5).
   - 2017: more than 1,200 units and 33 M h.
   - 2026: more than 1,500 units and about 60 M h.
   - These are consistent growth, but the two 2010 numbers differ within one deck.
8. **LM6000 output:** Wikipedia ">43 MW, ~42%" (PC); 50.0 MW ISO with SPRINT (2008 PD contract); 55 MW PG (2010); 56.9 MW PF+ SPRINT (2025). Always name the variant.
9. **SGT-800 ratings and details by edition:**
   - Range: 47.5–53 → 47.5–54 → 47.5–57 → 49.9–62.5 → 45–62 MW.
   - Speed 6,608 vs 6,600 rpm.
   - The "54 MW" PR is 21.4 (2019 catalog) vs 21.6 (2019 interactive).
   - SimTurbo (2026) gives 574 °C exhaust for the 45 MW class; the 2023 OEM poster says 547 °C (likely transposed digits). SimTurbo also writes 55.6 MW for the "56 MW" rating.
   - Fleet: 300 → 350 → 370 → 620 units.
   - Hydrogen: 75% capability (2023), "targeting 100% by 2025" (2025 doc), 30% in operating projects (SimTurbo).
10. **SGT-A35 data:**
    - The 2026 Omterra page's headline says "37.4 MW(e)" simple cycle, but its table shows 38.1 MW(e) labelled "GT61 34 MW" at 4,850 rpm. In the 2019 catalog the 38 MW unit is the GT30 at 37.4 MW (60 Hz) or 36.6 MW (50 Hz). The 2026 column label looks wrong.
    - Units 750 (~2015) → 800 (2019) → 900+ (2026); hours 36 M → 38 M → 50 M.
    - Gas-generator change: within 24 h (Siemens) vs as little as 8 h (RR docs via SecondWatt).
    - Naming keeps changing: SGT-A30 RB, SGT-A35 RB, GT30, GT61, GT62, G62, and now OGT-A35.
11. **Siemens CC basis:** 2019 catalog CC = net; 2025 CC sheet = gross. Examples:
    - SCC-800 2x1 at the 57 MW rating: 163.1 MW net at 58.6% vs 164.8 MW gross at 59.1%.
    - SCC5-9000HL 1x1: 870 MW net >63% vs 880 MW gross >64%.
    - SCC6-9000HL 1x1: 595 MW net vs 655 MW gross. This is also a rating change — SC 405 MW in 2019 vs 440 MW cited for 2026 (greengas).
12. **Errors inside the 2025 Siemens CC sheet** (siemens_energy_cc_technical_data):
    - The SCC6-5000F single-GT block (391 MW) is headed "2 × 1".
    - The SGT-800 1x1 table columns are headed "35 MW / 33 MW rating" (copied from the SGT-700 page). The values match the 62/57/56/50/45 MW ratings.
    - The overview page lists SCC5-4000F 1x1 at 570 MW, which is the 385 MW-version figure; the 329 MW version is 485 MW.
13. **Siemens heavy-duty ratings grew between editions:** SGT5-8000H 425 MW (~2015) vs 450 MW (2019); SGT6-5000F 250 MW vs 215/260 MW; SGT5-4000F efficiency 40.7% vs 41.0%; SGT-A65 53.1–66.0 vs 59.6–70.8 MW; SGT-750 NOx <15 vs <9 ppm.
14. **Marketing claims to handle carefully:**
    - "LMS100 … the highest simple cycle efficiency gas turbine in the world" (2019, 2025 factsheets). The 2026 web page softens this to "one of the highest". The SGT-A65 (43.8% gross, 2019) and the 9HA.02 (43.9% net, 2017) are in the same range. Present the claim as GE's.
    - "Only 3 shaft integrated machine on market" (SGT-A65, Siemens 2019). The LMS100 also has three rotating systems (LP spool, HP spool, free PT). Flag it as a vendor claim.
    - "Record-holder… exceeding 64%" (Siemens HL, 2025) vs GE's Bouchain 62.22% "world record" (2016 catalog). Both are time-stamped OEM claims.
    - Reliability and availability percentages (99.6%, 99.8% and so on) are OEM-reported, often from ORAP subsets.
    - SecondWatt price bands are explicitly "low confidence" planning estimates. They are not used here.
    - The Repowering Solutions flyer (resale) repeats GE launch claims ("first gas turbine developed especially for power generation", "100 MW", "full power in 10 minutes") without new data.
    - Wikipedia's LM6000 article is tagged for promotional tone (Jan 2026).
15. **SGT-750 maintenance interval** is printed as "34 kOH / 68 kOH" and "45 kOH / 90 kOH" without clear column labels (siemens_gt_portfolio p.39). Present it as "34–45 kOH (first figure) and 68–90 kOH (second figure), depending on application", or check another source.

---

## 7. Suggested learning sequence and estimated depth

Assumes this group feeds a "Machines in the real world" block that comes after the thermodynamics, components and combined-cycle fundamentals modules.

| # | Module / video | Content (from this group) | Key visuals | Est. minutes |
|---|---|---|---|---|
| 1 | Reading a gas turbine datasheet | ISO conditions; gross vs net; LHV; inlet/exhaust losses; heat rate ↔ efficiency; SC vs CC; why catalog editions disagree | V14, V19, worked conversions (§3.4–3.5) | 10–12 |
| 2 | The product landscape | Heavy-duty vs industrial vs aero; 50 vs 60 Hz families (SGT5/SGT6, 9HA/7HA); range 4–593 MW | V14, V19, table 4.2 | 8–10 |
| 3 | Aeroderivative vs heavy-duty: the real trade-off | Business case, myth-busting, decision matrix, RFP checklist | V22, tables 4.1–4.4 | 12–15 |
| 4 | Starts, ramps and grid flexibility | Four start clocks; LM6000 start anatomy; MW/min vs %/min; turndown; synchronous condenser mode; battery hybrid | V5, V22 | 10–12 |
| 5 | Case study: GE LMS100 | Frame + aero hybrid; intercooling; supercore; 50/60 Hz without gearbox; ratings history; CC trade-off of a cool exhaust | V1–V4 | 12–15 |
| 6 | Case study: GE LM6000 | CF6 lineage; twin spool driving the load; PA → PH evolution; SPRINT; DLE path and DLE2 TAPS combustor | V7–V10 | 15–18 |
| 7 | Living with an aero engine: maintenance and life | Cycle-limited parts and the cycle formula; borescope limits; depot findings; lease/rotable pools; service bulletins | V12, V13, V6, V11 | 15–20 |
| 8 | Buying and proving performance | Guarantees, site vs ISO, ASME PTC 22 test, uncertainty, degradation, LDs per kW and per Btu/kWh, warranty | V21, the Peru guarantee sheet as a worked example | 10–12 |
| 9 | Case study: Siemens SGT-A35/RB211 | 2-spool GG + free PT; offshore/FPSO; direct vs geared drive; no hot lockout; WLE vs DLE and hydrogen; used-unit inspection | V16 | 10–12 |
| 10 | Case study: Siemens SGT-800 and SGT-750 | Single-shaft industrial; rating ladder; DLE burners; CC 2x1 near 60%; hydrogen capability vs operating practice | V17, V18 | 10–12 |
| 11 | Heavy-duty frames: E → F → H → HL | Siemens 2000E/4000F/5000F/8000H/HL and GE 9E/7F/9F/7HA/9HA; combustor types; VGVs; HCO; EBH/ES service model; CC above 64% | V15, V18, table 4.3 | 15–18 |
| 12 | Derating, augmentation and site effects | Hot-day loss (SGT-A45, TM2500); inlet chilling, evaporative cooling, SPRINT, ISI; off-frequency behaviour | §3.6 numbers | 8–10 |

**Total: about 135–165 minutes of video from this group.**
- A shorter path for a time-limited course: modules 1, 3, 4, 5, 6 and 11, about 75–90 minutes.
- Modules 7 and 8 are where the primary documents in this group add the most and are hardest to find elsewhere: the GEK cycle-life chapter, the 2010 depot findings and the 2008 contract test protocol. Prioritize them for an engineering audience.
