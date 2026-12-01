# C. Permitting and Licensing Case Studies: Study Notes

**Group:** real power-plant permitting and licensing documents (California Energy Commission, Bay Area AQMD, San Diego APCD, New Mexico Environment Dept).
**Purpose:** cited raw material for planning modules and writing scripts. These are notes, not course content.
**Citation format:** `file p.N`, where N is the `=== [page N] ===` marker in the converted text (the PDF page, which is not always the printed page number). Short file aliases:

| Alias | File |
|---|---|
| **PICO** | `cec_pico_power.txt` |
| **MEP-FDOC** | `baaqmd_mariposa_fdoc.txt` |
| **MEP-RTC** | `cec_docket_58850.txt` |
| **OGEC** | `cec_petition_amendment.txt` |
| **LALUZ** | `nmed_titlev_p263r1.txt` |

All numbers below come from the documents. Anything I calculated or inferred is labelled **[my calc]** or **[inference]**.

---

## 1. Source inventory

| File | Real title / document type | Agency | Project | Date | Relevance | Best for |
|---|---|---|---|---|---|---|
| `cec_pico_power.txt` (386 pp) | *Staff Assessment, Pico Power Project, Application for Certification (02-AFC-3), Part 1*. A CEC staff report written as CEQA-equivalent testimony (PICO p.1–3) | California Energy Commission, Siting Office | Pico Power Project (PPP), Silicon Valley Power (City of Santa Clara). 2×LM6000PC Sprint **combined cycle**, 122 MW (147 MW with duct firing) | March 2003 | **High** for combined-cycle plant anatomy, water balance, noise, plumes, efficiency and reliability. **Low** for air emissions: air quality and alternatives are not in this part (PICO p.3, p.9) | Small aeroderivative 2-on-1 combined cycle; cooling-tower water balance; steam blows; noise method; visible-plume modelling; efficiency comparison (combined vs simple cycle vs typical plant); availability benchmarks; how the CEC licensing process works |
| `baaqmd_mariposa_fdoc.txt` (146 pp) | *Final Determination of Compliance, Mariposa Energy Project, Application 20737* (MEP-FDOC p.1) | Bay Area Air Quality Management District | Mariposa Energy Project (MEP). 4×GE LM6000PC Sprint **simple-cycle peaker**, 200 MW nominal, near Byron/Livermore CA | November 2010 | **Very high**. The richest technical source in the group | What a peaker contains; turbine selection (aero vs frame; PC vs PD vs PF); NOx/CO formation and controls; a complete BACT analysis with cost-effectiveness; startup, shutdown and commissioning emissions worked out minute by minute; CEMS and permit conditions; offsets; toxics HRA; GHG; the ppm-to-lb/hr conversion |
| `cec_docket_58850.txt` (19 pp) | *Mariposa Energy LLC's Response to Public Comments Received on the MEP Preliminary Determination of Compliance*. Consultant letter to BAAQMD, docketed at the CEC under 09-AFC-3 (MEP-RTC p.1, p.18–19) | Filed by the applicant (consultant) to BAAQMD; docketed at the CEC | Mariposa (as above) | Oct 19, 2010 (docketed Oct 25, 2010) | **High**, as a companion to the FDOC | Real debate between an intervenor and the applicant: simple vs fast-start combined cycle, DLN vs water injection, SCR 2.5 vs 2.3 ppm cost, PM variability and its causes, ammonia slip and nitrogen deposition, secondary PM |
| `cec_petition_amendment.txt` (61 pp) | *Petition for Minor Amendments to CEC Decision, Orange Grove Energy Project – Compliance (08-AFC-04C), TN 239305*. Includes the revised SDAPCD Permits to Operate and the full CEC air-quality Conditions of Certification (OGEC p.1) | Filed by Orange Grove Energy, L.P. to the CEC; contains San Diego APCD permits | Orange Grove Energy Center (OGEC), Pala CA. 2×LM6000PC Sprint simple-cycle peaker, 49.8 MW each, with black start | Aug 11–13, 2021 | **High** for operations and compliance | What an *operating* peaker's permit looks like condition by condition; CEMS/RATA/DAHS details; startup and shutdown limits; black-start engine; inlet chiller cooling tower; like-for-like engine swap for off-site overhaul; post-certification amendments |
| `nmed_titlev_p263r1.txt` (~100 pp) | *NMED Air Quality Title V Renewal Application, Public Service Company of New Mexico, La Luz Energy Center* (Title V P-263, NSR 5041-M1), prepared by Trinity Consultants (LALUZ p.1–2) | New Mexico Environment Department, Air Quality Bureau (application by PNM) | La Luz Energy Center, near Belen NM. 2×LM6000PC Sprint simple cycle, 42 MW each, at 5,175 ft elevation | Feb 2022 | **High** for LM6000 performance data and a contrasting (non-California) regulatory regime | GE brochure and guarantee sheets; part-load and ambient performance decks (heat rate at 100/75/50 % load); Sprint and water-injection flows; altitude effect; emission-calculation equations; 1,000 starts/yr profile for renewables firming; Title V application structure |

**Cross-cutting observation:** four of the five documents involve the **same machine, the GE LM6000PC Sprint**, used in three ways: combined cycle (Pico), California peakers (Mariposa, Orange Grove) and a high-altitude flexible plant firming renewables (La Luz). That makes one coherent case-study thread for the course.

---

## 2. Project case-study profiles

### 2.1 Pico Power Project: LM6000 2-on-1 combined cycle (Santa Clara, CA; CEC 02-AFC-3, 2003)

- **Applicant / purpose:** City of Santa Clara Electric Utility Dept, doing business as Silicon Valley Power. Filed Oct 7, 2002. Meant to supply about 25 % of SVP's generation and replace a Western Area Power Administration contract expiring in 2005 (PICO p.4, p.13).
- **Size:** 122 MW nominal, 147 MW with duct firing ("peak firing"). Each CTG is about 50 MW at base load; the STG gives 47 MW with duct firing (PICO p.13).
- **Configuration:** two GE LM6000PC Sprint CTGs, two multi-pressure HRSGs with duct burners, one 2-pressure reheat condensing STG, a deaerating surface condenser and a 3-cell mechanical-draft plume-abated wet cooling tower, all in a 2-on-1 train (PICO p.13–14, p.341–342).
- **Emission controls:** water injection with standard combustors in the CTGs, SCR plus a CO catalyst inside the HRSGs, and inlet air chilling (PICO p.13–14). (Conflict: the efficiency section says "dry low-NOx combustors", PICO p.342. See §5.)
- **Balance of plant:** gas compressor station on a 0.26-acre parcel about 500 ft away; DCS with redundant batteries, chargers and inverters; CO₂ fire protection; aqueous ammonia storage; maintenance building (PICO p.14). Redundancy: 2×100 % HRSG feedwater pumps per HRSG, 3×50 % condensate pumps, 3×50 % circulating water pumps, 2×100 % closed-cycle cooling pumps and heat exchangers (PICO p.349–350).
- **Electrical:** each CTG feeds a three-winding step-up transformer (the STG ties into one of them, PICO p.14). The TSE section instead describes a dedicated 13.8/115 kV transformer for each generator (PICO p.355). A new three-breaker 115 kV switchyard with SF₆ breakers loops in the existing Kifer–Scott 115 kV line. The System Impact Study found no new overloads, but two 115 kV breakers at other substations would be overstressed and need replacement (PICO p.14, p.355–356).
- **Fuel:** a 12-inch line from PG&E Line 132. Length is 2.0 miles in most sections but "approximately 3 miles" in the executive summary (PICO p.4, p.14).
- **Efficiency:** fuel burn 859 MMBtu/hr LHV unfired and 1,100 MMBtu/hr with duct firing. Full-load efficiency 48.4 % LHV unfired and 45.7 % fired, against about 35 % for a "typical utility company baseload power plant" (PICO p.342). GTW rating for LM6000PC Sprint 1-on-1 combined cycle: 56 MW, 53 % LHV at ISO (PICO p.344).
- **Water:** tertiary recycled water from the San Jose/Santa Clara WPCP. Average 0.94 mgd (655 gpm) and peak 1.8 mgd (1,260 gpm), about 1,057 AF/yr. Backup is an on-site well, limited to 45 days a year (PICO p.162, p.167).
- **Structures:** HRSGs 53 ft tall and 40 ft long; stacks 95 ft; cooling tower 62 ft tall and 126 ft long; CTGs 35 ft; sound walls 8–25 ft (PICO p.231).
- **Cost / schedule / jobs:** $155–165 M capital; peak of 206 construction jobs over 18–20 months; 15 operations staff; online target Q1 2005; 30-year life; availability 94–96 % (PICO p.4, p.15).
- **Staff conclusion:** with mitigation, impacts are less than significant in all assessed areas. Notable mitigations: a 40-acre serpentine habitat preserve for nitrogen-deposition impacts, and landscaping for visual impacts (PICO p.6).

### 2.2 Mariposa Energy Project: 4×LM6000PC Sprint simple-cycle peaker (Alameda County, CA; BAAQMD App. 20737 / CEC 09-AFC-3, 2010)

- **Owner:** Mariposa Energy LLC, owned by Diamond Generating Corp., a subsidiary of Mitsubishi Corp. (MEP-FDOC p.6, p.22).
- **Size / flexibility:** 200 MW nominal (194 MW net at 59 °F). Load-following from 25 MW to 200 MW; each turbine runs from 25 to 48.5 MW (MEP-FDOC p.6).
- **Site:** 10 acres of a 158-acre grazing parcel next to PG&E's Bethany Compressor Station and the 230 kV Kelso Substation. A 6.5 MW Byron cogen plant already sits on the parcel (MEP-FDOC p.6, p.14).
- **Linears:** 0.7-mile 230 kV line; 4-inch, 580-ft gas lateral to PG&E Line 2; service water from Byron Bethany Irrigation District through a new pump station and a 6-inch, 1.8-mile pipe (MEP-FDOC p.11).
- **Equipment (S-numbers):** S-1 to S-4 are GE LM6000PC Sprint units, 50 MW nominal and 481 MMBtu/hr HHV maximum each, with high-efficiency inlet filtration. Each is abated by its own oxidation catalyst (A-1, A-3, A-5, A-7) and SCR (A-2, A-4, A-6, A-8). S-5 is a 220 bhp Cummins diesel fire pump (MEP-FDOC p.22).
- **Operating envelope:** up to 24 h/day; up to 12 starts and shutdowns per day; up to 5,200 h/yr and 300 starts per turbine; 16,900 h/yr for all four combined. The 5,200 h cap keeps the plant below the 60 % capacity-factor "baseload" definition, which equals 5,256 h (MEP-FDOC p.19, p.82). The CEC's figure for actual peaker use is about 600 h/yr with 200 starts (MEP-FDOC p.19).
- **Performance:** gross efficiency 40 % and heat rate 8,591 Btu/kWh LHV at 59 °F (MEP-FDOC p.87). Table 1 gives 8,566 Btu/kWh at 59 °F with evaporative cooling (MEP-FDOC p.13). Exhaust temperature is above 863 °F (MEP-FDOC p.45).
- **Key permit limits (steady state, per turbine):** NOx 2.5 ppmvd @15 % O₂ (1-hr) and 4.4 lb/hr; CO 2.0 ppm (rolling 3-hr) and 2.14 lb/hr; POC 0.61 lb/hr (about 1 ppm); NH₃ slip 5 ppm (3-hr); SO₂ 1.35 lb/hr; PUC-quality gas at ≤1 grain S/100 scf (MEP-FDOC p.95–97).
- **Startup / shutdown:** startup ≤30 min (14.2 lb NOx, 14.1 lb CO, 1.1 lb POC per event); shutdown ≤15 min (3.2 / 2.7 / 0.12 lb) (MEP-FDOC p.97).
- **Facility caps:** NOx 45.6 tpy, CO 27.2, POC 5.6, PM10 18.6, SO₂ 2.9 (condition 20, MEP-FDOC p.97–98).
- **Offsets:** NOx 45.9 tpy × 1.15 = 52.8 tpy of ERCs, from Owens Corning furnace modifications in Santa Clara (MEP-FDOC p.75–76).
- **Health risk:** cancer risk 0.3 in a million (resident) and 1.3 (worker, mostly from the diesel fire pump); chronic HI 0.015; acute HI 0.026 (MEP-FDOC p.77).
- **GHG:** about 430,000 metric t CO₂e/yr potential (MEP-FDOC p.35, p.87).
- **Capital cost:** $185 M (MEP-RTC p.3).

### 2.3 Orange Grove Energy Center: operating 2×LM6000PC Sprint peaker with black start (Pala, San Diego County; CEC 08-AFC-04C; 2021 amendment)

- **Status:** operating since June 2010. Two GE LM6000PC Sprint simple-cycle units at 49.8 MW nominal each (serials 191-617 and 191-638), with water injection, SCR, oxidation catalyst, DAHS and CEMS (OGEC p.2, p.10, p.35). Equipment owner on the PTO is J-POWER USA (OGEC p.10).
- **Grid role:** reaches full power in about 10 minutes; has **black-start** capability ("can start up with no external energy source using only its on-site power generator"), useful for restarting larger plants after a blackout; operates under a CAISO must-run contract (OGEC p.2–3, p.7).
- **Ancillary equipment in conditions:** an emergency black-start engine (965 bhp Cummins GTA38-G2, natural gas, Miratech catalytic converter and air-fuel ratio controller), limited to 0.5 h/day and 52 h/yr for testing (OGEC p.52–53); a Tier 2 (2008) diesel fire pump limited to 50 h/yr for testing (OGEC p.54–56); a **chiller cooling tower** with a mist eliminator guaranteed at ≤0.001 % of recirculation, plus annual TDS testing (OGEC p.35). The chiller cooling tower implies inlet-air chilling **[inference: the document names the chiller cooling tower but does not describe the chiller]**.
- **Limits (per unit):** NOx 2.5 ppm (clock hour), CO 6.0 ppm, VOC 2.0 ppm (through a CO/VOC surrogate), NH₃ 5 ppm. In lb/hr: NOx 4.3, CO 6.1, VOC 1.3. In lb/day: 141.2 / 182.2 / 36.5. Annual tpy: 8.6 / 11.3 / 2.3. PM10 3.0 lb/hr. Both units combined ≤6,400 h/yr. Stacks ≥80 ft (OGEC p.11–13).
- **Startup / shutdown:** startup = first 30 min after fuel flow, with limits of 13.25 lb NOx, 12.05 lb CO and 1.95 lb VOC. Shutdown = 15 min before fuel cut-off, with limits of 2.68 / 4.43 / 0.73 lb (OGEC p.11–12).
- **What the petition asks:** to allow an identical temporary replacement engine for up to 120 days per repair (and 120 days per rolling 12 months) while an engine is overhauled off-site. During that time NOx, CO, VOC, SOx and PM10 are each held to ≤100 lb/day, which keeps the swap under the threshold for a new permit (APCD Rules 10/11). It also deletes obsolete conditions AQ-59 and AQ-60 from a completed SCR repair project (OGEC p.3–5, p.10–11).
- **CEC construction-era offsets:** Carl Moyer funding at $16,000/ton for NOx 6.86, PM10 3.76, SOx 0.40 and VOC 1.70 tpy (OGEC p.33–34).

### 2.4 La Luz Energy Center: LM6000PC Sprint at altitude (Belen, NM; Title V P-263 renewal, 2022)

- **Owner / operator:** Public Service Company of New Mexico (PNM). The application was prepared by Trinity Consultants (LALUZ p.1–4).
- **Permitted equipment:** two GE LM6000PC Sprint simple-cycle units at 42 MW each (84 MW facility), each with water injection, SCR, oxidation catalyst, inlet air filter and an aqueous-ammonia tank, plus pumps, water and wastewater tanks, air compressors and fin-fan coolers (LALUZ p.4, p.26). Maximum facility input 791 MMBtu/hr (LALUZ p.4).
- **Build status:** Unit 1 (S/N 191-770) was manufactured in 2013 and installed 10/8/2015, with SCR and oxidation catalyst installed Oct 2015. **Unit 2's serial, install date, SCR, CEMS and tank are all "TBD"** (LALUZ p.10–12, p.23). **[inference: only Unit 1 appears to have been built at the time of the application.]**
- **Site:** elevation 5,175 ft; 200 m to the nearest residence; 82.5 km to the Bosque del Apache Class I area (LALUZ p.5).
- **Operating profile:** permitted for 8,760 h/yr per turbine, including up to **1,000 startups and 1,000 shutdowns per year**. The stated reasons are morning and afternoon peaks, inclement weather, and "quick start capability to support variable electrical output from wind and solar" (LALUZ p.85). The calculations assume 6,760 h of steady state plus 1,000 h startup and 1,000 h shutdown (LALUZ p.36, p.41, p.43).
- **Controls and limits:** NOx 25 ppm uncontrolled to 2.5 ppm controlled; CO 40 to 6 ppm; VOC 4 to 2 ppm; NH₃ slip 10 ppm (LALUZ p.34–35). Allowables per unit: NOx 3.64 lb/hr and 12.31 tpy; CO 5.32 lb/hr and 17.98 tpy; VOC 1.01 lb/hr and 3.43 tpy; PM 4.0 lb/hr and 13.52 tpy (LALUZ p.14).
- **CEMS:** Teledyne T200M (NOx/CO/O₂) and T300M (CO), each dual range (NOx 10/150 ppm, CO 10/2,000 ppm), 1-hr averaging, plus a Yokogawa fuel flowmeter (LALUZ p.23).
- **Stack:** 45 ft tall, 10 ft diameter, 851 °F exhaust, 119.6 ft/s (LALUZ p.17, p.41).
- **Compliance tests:** initial test 11/10/2015 (Methods 7E, 10, 320); RATA 07/30/2021 (LALUZ p.95).
- **Regulatory status:** originally permitted as a PSD major source because of GHGs. It became PSD-minor after the courts vacated the GHG Tailoring Rule (LALUZ p.87). Subject to NSPS KKKK and TTTT and to Acid Rain; not subject to CAM (Part 64), MACT YYYY or 40 CFR 68 (LALUZ p.90–91, p.98).

---

## 3. Teachable topics

### 3.1 What a simple-cycle peaker contains, and why it is a peaker

- **Components named in permits:** gas turbine generator; water-injection skid; Sprint skid; inlet air filter house; SCR with ammonia injection grid; oxidation catalyst; stack with test ports and platforms; aqueous ammonia tank and truck unloading pad; CEMS shelter with DAHS; fuel flowmeter; fin-fan lube coolers; air compressors; water and wastewater tanks; SF₆ breakers; diesel fire pump; and sometimes a black-start engine and an inlet chiller with its own cooling tower (LALUZ p.26, p.53–55; OGEC p.35, p.52–56; MEP-FDOC p.22).
- **Why simple cycle for peaking:** it starts fast because there is no HRSG or steam turbine to warm up, and peakers run few hours, so the efficiency penalty matters less (MEP-FDOC p.10). Peaks come in summer late afternoons; peakers also help integrate renewables (MEP-FDOC p.10–11). La Luz explicitly plans 1,000 starts/yr to back up wind and solar (LALUZ p.85).
- **Aero vs frame:** frame units (GE Frame 7, Siemens SGT6-5000) are 80–190 MW and "not capable of operating at less than 60% capacity". Aeroderivatives are 14.3–50 MW and run efficiently from 25 MW up. Mariposa needed a 25 MW minimum (MEP-FDOC p.11).
- **Regulatory definition:** under CA Title 20 §2900, "baseload" means at least a 60 % annual capacity factor, i.e. 5,256 h. Mariposa's 5,200 h/turbine cap keeps it out of that category (MEP-FDOC p.19, p.82).
- **Real-world duty:** the CEC analysis cites about 600 h/yr and 200 starts for peakers (MEP-FDOC p.19). Permits allow far more: 5,200 h at Mariposa, 6,400 h combined at Orange Grove, 8,760 h with 1,000 starts at La Luz.

### 3.2 The GE LM6000PC Sprint: performance, Sprint and water injection

- **Brochure data (ISO):** 43,850 kW; heat rate 8,468 kJ/kWh; pressure ratio 28.5:1; 275 lb/s mass flow; 3,600 rpm output; exhaust 851 °F; "up to 42% thermal efficiency in simple cycle (over 52% in combined cycle)"; more than 1,000 units and 21 million operating hours (LALUZ p.50).
- **Sprint (SPRay INTercooling):** atomized water is sprayed between the LP and HP compressors. This cools the air, cuts HP-compressor work, and raises output and efficiency, with a 4 % gain in output and efficiency above 90 °F (PICO p.344). GE literature gives about +15 % output for water-injected models and +11 % for DLE models at ISO (MEP-FDOC p.11–12). La Luz explains that the LM6000 is controlled mainly on compressor discharge temperature, so lowering CDT lets the throttle advance. Water is fed through manifolds supplied by 8th-stage HP-compressor bleed air at both the LPC and HPC inlets (LALUZ p.85).
- **Part-load and ambient data (La Luz performance decks at 5,100 ft):**
  - 59 °F with evaporative cooling: 42,286 kW and 8,488 Btu/kWh LHV at 100 %; 31,721 kW and 8,964 at 75 %; 21,156 kW and 10,094 at 50 %. Exhaust 838 / 769 / 735 °F. Water injection 15,608 lb/hr at full load. Sprint 6,932 lb/hr at full load and **off at 50 %**. Uncontrolled CO 13 / 14 / 19 ppm (LALUZ p.60).
  - 38 °F, no inlet conditioning: 42,378 kW and 8,482 at 100 %; 10,119 at 50 %; CO 27–34 ppm (LALUZ p.63).
  - 90 °F with evaporative cooling: 40,219 kW and 8,538 at 100 %; 9,075 at 75 %; 10,289 at 50 %; CO 7–11 ppm (LALUZ p.66).
  - **Teaching use:** heat rate rises sharply at part load (about 19 % worse at 50 % load), which is why Pico notes that one fully loaded CT beats two at 50 % (PICO p.343).
- **Guarantee sheet (90 °F, 18 % RH, evaporative cooling to 64.5 °F, 5,100 ft):** 39,191 kW; 8,775 Btu/kWh LHV; uncontrolled NOx 25 ppm, CO 110 ppm, VOC 6.3 ppm; PM10 4 lb/hr; **10-minute start to base load**; NOx water 13,398 lb/hr; Sprint water ≤10,505 lb/hr; near-field noise 85 dBA at 3 ft from the package (LALUZ p.53–54). The 10-minute-start conditions add SCR/HRSG purge requirements (LALUZ p.58).
- **PC vs PD vs PF (vendor data in Mariposa Table 1):** at 59 °F the water-injected PC makes 49.7 MW at 8,566 Btu/kWh. The DLE PD and PF make about 46.9 and 46.8 MW at about 8,276–8,283. Uncontrolled NOx is 25 ppm for PC and PD and 15 ppm for PF. CO is 15 ppm for PC against 25 for PD/PF, and HC 2.1 against 15 ppm (MEP-FDOC p.13). So the trade-off is that the PC gives more MW and less CO/HC, while the DLE units give a better heat rate (and lower NOx for the PF).
- **Altitude effect:** La Luz's heat input of 395.5 MMBtu/hr HHV and rating of about 42 MW, at 12.18 psia ambient (LALUZ p.41, p.60), compare with Mariposa's 481 MMBtu/hr HHV and about 50 MW near sea level (MEP-FDOC p.22). **[inference: a good visual of density derate; the documents give the numbers but do not explain the difference.]**

### 3.3 Combined cycle in miniature (Pico)

- **The concept in the source's words:** the CTG converts fuel to shaft power; hot exhaust goes to the HRSG to make steam for the STG (PICO p.13).
- **Numbers to animate:** 2×~50 MW CTG plus 47 MW STG gives 122 MW unfired and 147 MW with duct firing (PICO p.13). Efficiency is 48.4 % LHV unfired and 45.7 % fired (PICO p.342). **Duct firing raises output but lowers efficiency.** Duct burners replace heat lost on hot days and support load following (PICO p.343–344).
- **Inlet cooling comparison:** a mechanical chiller gives more output on hot, humid days but uses parasitic power; an absorption chiller needs a large ammonia inventory; an evaporative cooler or fogger works best on dry days. Efficiency differences are "relatively insignificant" (PICO p.345).
- **Combined vs simple cycle for flexible duty (MEP-RTC p.2–3):** a Siemens FP10 fast-start combined cycle (259 MW) at about 75 % load would run at about 8,000 Btu/kWh, versus 8,566 for Mariposa (about 6 % better). But the incremental capital is about $234 M against $185 M for Mariposa (+$49 M). Fast-start combined-cycle startup limits ranged from 30 min (Blythe II, with an auxiliary boiler) to 60 min or even 3 hours for cold starts (El Segundo, Lodi, Carlsbad) (MEP-RTC p.2–3).
- **Startup physics:** combined-cycle units start more slowly because the HRSG and STG must warm up (MEP-FDOC p.10, p.65).

### 3.4 NOx and CO formation, and combustion controls

- **Thermal NOx** rises exponentially with flame temperature. It forms mostly as NO (95–98 %), which later oxidizes to NO₂. Natural gas has negligible fuel-bound nitrogen. The three strategies are to lower peak temperature, shorten residence time, and lower O₂ in the primary zone (MEP-FDOC p.38).
- **The NOx/CO trade-off:** cooler flames mean more CO and unburned hydrocarbons. BAAQMD ranks NOx first because the Bay Area is in ozone nonattainment but attains CO standards (MEP-FDOC p.38–39, p.47).
- **Options compared (MEP-FDOC p.39):**
  - Water or steam injection acts as a heat sink, reaching about 25 ppm, but can increase CO/POC and destabilize the flame.
  - DLN/DLE uses lean premix or staged combustion and can reach about 9 ppm.
  - Catalytic combustion (XONON) had been demonstrated only up to 10 MW.
- **CO** comes from incomplete combustion (poor mixing or too little air). "Good combustion practice" plus an oxidation catalyst is the BACT (MEP-FDOC p.47–48).

### 3.5 SCR, oxidation catalyst, EMx and ammonia

- **SCR chemistry:** ammonia plus NOx plus O₂ over a catalyst gives N₂ and H₂O. Unreacted ammonia leaves as "ammonia slip". The catalyst is sensitive to temperature and poisoning and needs periodic replacement (MEP-FDOC p.19, p.39–40).
- **Temperature window, a key simple-cycle issue:** standard catalysts give more than 90 % NOx conversion at 600–700 °F. High-temperature catalysts give less than 90 % above 800 °F. Simple-cycle exhaust is above 863 °F, so plants use either high-temperature catalyst or dilution air, which can cause hot spots and non-uniform flow (MEP-FDOC p.45–46). Ammonia injection starts only when the catalyst reaches 600 °F (MEP-FDOC p.66). La Luz describes typical SCR temperatures as 800–1,000 °F: the minimum avoids depositing ammonium salts and the maximum avoids sintering (LALUZ p.85).
- **Why combined cycle gets lower limits:** about 2.0 ppm for combined cycle against 2.5 ppm for simple cycle, because the HRSG cools the exhaust into the ideal window (MEP-FDOC p.45).
- **Control efficiencies:** SCR about 90 % for NOx; oxidation catalyst about 85 % for CO and 50 % for VOC. Oxidation catalysts use platinum, palladium or rhodium and need no reagent (LALUZ p.85).
- **SNCR** needs 1,400–2,100 °F, too hot for turbine exhaust (MEP-FDOC p.40).
- **EMx (formerly SCONOx):** a two-stage oxidize-and-absorb catalyst with no ammonia. At Redding Unit 5 (45 MW combined cycle) it "is not able to reliably and continuously operate" at 2.0 ppm. It needs steam for regeneration, which simple-cycle plants lack, and its dampers are unproven under peaker cycling (MEP-FDOC p.40–41, p.43–44).
- **Ammonia handling:**
  - Plants use 19 % aqueous ammonia (19.5 % at La Luz). Solutions under 20 % avoid the anhydrous hazard and can be exempt from RMP/CalARP (PICO p.67; MEP-FDOC p.41; LALUZ p.85; OGEC p.14 requires less than 20 %).
  - Pico: 10,000 gal storage; modelling showed a spill of only 8 gal could exceed 75 ppm at the fenceline, so staff required secondary containment under the truck unloading pad (PICO p.66–67).
  - La Luz: 6,000-gal tanks with weekly truck deliveries (LALUZ p.85).
  - Slip limits are 5 ppm in California (MEP-FDOC p.96; OGEC p.16) against 10 ppm at La Luz (LALUZ p.35).
  - Slip is computed from the injection rate and the NOx removed, using a correction ratio from source tests (equation in OGEC p.16; MEP-FDOC p.100).
- **Side effects:** secondary PM (ammonium nitrate, a winter phenomenon; the Bay Area is "nitric-acid limited"), nitrogen deposition on habitat, and toxics. The intervenor challenged all three and the applicant responded (MEP-FDOC p.41–43; MEP-RTC p.8–9). Pico's serpentine-preserve mitigation for nitrogen deposition is a concrete outcome (PICO p.6).

### 3.6 BACT: how a limit is chosen (Mariposa as a worked example)

- **Definitions:** "BACT 2" means achieved in practice; "BACT 1" means technologically feasible and cost-effective. BACT is triggered for each source and pollutant emitting 10 lb or more on the highest day (MEP-FDOC p.29, p.37).
- **Procedure to show on screen (NOx):** list combustion and post-combustion options, screen them for feasibility, rank them, survey limits at comparable plants, then set the limit.
  - Survey (Table 19): Los Esteros 5.0 ppm (3-hr); Panoche, Walnut Creek, Sun Valley, CPV Sentinel, Lambie, Riverview, Wolfskill and Goosehaven 2.5 ppm (1-hr) (MEP-FDOC p.45).
  - Result: 2.5 ppm (1-hr), demonstrated by CEMS (MEP-FDOC p.46).
- **CO:** the survey gives 4–6 ppm (Table 20, MEP-FDOC p.49). The District went *below* what had been achieved in practice, to 2.0 ppm (3-hr), on the reasoning that water-injected simple-cycle CO should match combined cycle because high exhaust temperature does not hurt oxidation catalysts (MEP-FDOC p.49). A 1-hr 2.0 ppm limit was rejected at $42,500 per ton of CO, and back-pressure was also a concern (MEP-FDOC p.50–53).
- **POC:** the survey gives 2 ppm (Table 23). A larger catalyst to reach 1 ppm was judged cost-effective (below the $17,500/ton guideline), so the limit is 0.616 lb/hr, equal to 1 ppm (MEP-FDOC p.54–56).
- **PM:** no add-on control is feasible. A baghouse's *outlet* is typically 0.0013–0.01 gr/scf, while the turbine exhaust is already 0.00118 gr/dscf (MEP-FDOC p.58). BACT is therefore PUC gas, inlet filtration and good combustion practice, with no numeric hourly limit in the FDOC (MEP-FDOC p.57–63).
- **SO₂:** fuel sulfur of 1 grain/100 scf maximum (PG&E Rule 21). Annual calculations use 0.25 grain average. Scrubbers are infeasible below about 1 ppm SOx (MEP-FDOC p.59, p.63–64).
- **Cost-effectiveness from the docket:**
  - Switching to the LM6000PF with 15 ppm DLN would cost $1.5 M more per turbine, about $25,000/ton of NOx against the $17,500 threshold. The PF also had little operating history (31 sold by March 2010) and fell short of the 184 MW July output requirement (4×46.8 MW gross minus 6 MW parasitic = 181.2 MW) (MEP-RTC p.6–7, p.12, p.14).
  - Tightening SCR from 2.5 to 2.3 ppm would cost $500k for 12–15 % more catalyst volume and add 1 inch w.c. back-pressure: about $151,000/ton (MEP-RTC p.8, p.16).
- **Contrast with older practice:** NSPS KKKK alone allows 25 ppm (or 1.2 lb/MWh) and BAAQMD Reg 9-9 allows 9 ppm. Both are about 10× looser than BACT (MEP-FDOC p.81, p.83; OGEC p.12).

### 3.7 Startup, shutdown and commissioning emissions (high visual value)

- **Why emissions spike:** low load means low efficiency, and the catalysts are below operating temperature. CEMS lag, ammonia-flow stabilization and dilution-air tuning all lengthen the event (MEP-FDOC p.64–66).
- **Mariposa minute-by-minute startup model (Appendix A, MEP-FDOC p.115–116):**
  - minutes 0–10: manufacturer's typical start emissions of 3.5 lb NOx, 3.0 lb CO and 0.058 lb POC;
  - minutes 10–24: uncontrolled at 0.733 lb/min NOx (43.95 lb/hr uncontrolled) and 1.113 lb/min CO (66.8 lb/hr);
  - minutes 24–30: controlled at 0.073 lb/min NOx (4.395 lb/hr).
  - Result: 3.5 + 14×0.733 + 6×0.073 = **14.2 lb NOx per 30-min startup**. For CO the arithmetic gives 18.79 lb but the proposed limit is 14.1 lb; for POC it gives 1.60 lb against a limit of 1.1 lb (MEP-FDOC p.116).
  - This makes an excellent animated stacked-area chart.
- **Shutdown:** ≤15 min. Mariposa's limits are 3.2 lb NOx, 2.7 lb CO and 0.12 lb POC (MEP-FDOC p.69, p.97). Orange Grove's are 2.68 / 4.43 / 0.73 lb (OGEC p.12).
- **Ramp rates:** more than 12 MW/min (MEP-FDOC p.65); "as high as 25 MW per minute" for simple-cycle turbines (MEP-FDOC p.66).
- **Legal definition of startup (Mariposa):** the lesser of the first 30 minutes of fuel flow, or the time until two consecutive CEMS data points comply with the limits (MEP-FDOC p.91). Orange Grove: up to 30 consecutive minutes from fuel flow (OGEC p.11). La Luz: from first fire to more than 50 % load with controls fully working, typically 10–20 min but up to 30 (LALUZ p.36).
- **Hour containing a startup:** 18.5 lb NOx, 17.3 lb CO, 1.4 lb POC (MEP-FDOC p.68, p.97).
- **Comparing startup limits across plants (per event, NOx/CO/VOC-POC):** Mariposa 14.2 / 14.1 / 1.1 lb (MEP-FDOC p.97); Orange Grove 13.25 / 12.05 / 1.95 lb (OGEC p.12). La Luz instead uses hourly SSM rates of 20.03 lb/hr NOx and 20.39 lb/hr CO, computed as half uncontrolled plus half controlled (LALUZ p.15, p.36).
- **Commissioning:**
  - Three phases: initial load testing and engine checkout (10 % load, 4 h/day for 2 days); pre-catalyst tuning (50–100 % load, 8 h/day for 9 days); post-catalyst tuning (8 h/day for 15 days).
  - Catalysts go in after impurities and lubricants have burned off.
  - Limits: 51 lb/hr NOx and 45 lb/hr CO; no more than 200 h unabated per turbine; one turbine commissioned at a time; commissioning emissions count toward annual caps; CEMS must be installed before first fire; a commissioning plan is due 4 weeks before first fire (MEP-FDOC p.25–27, p.70–73, p.93–95).
  - Four-turbine commissioning total: 16.3 t NOx and 8.7 t CO over 800 hours (MEP-FDOC p.27).

### 3.8 CEMS, monitoring and compliance demonstration

- **What gets measured continuously:** NOx, CO and O₂ concentrations; fuel flow; firing hours; ammonia injection rate. Values are recorded at least every 15 min and rolled up into clock-hour, daily, 3-hr rolling and 12-month totals (MEP-FDOC p.98–99; OGEC p.12, p.17).
- **Orange Grove also monitors:** exhaust temperature, gross MW, water-injection rate, SCR inlet temperature and ammonia injection rate (OGEC p.15).
- **Dual-range analyzers** capture both startup spikes and low steady values: for example NOx 10/150 ppm and CO 10/2,000 ppm at La Luz (LALUZ p.23). Mariposa requires dual-span monitors if needed (MEP-FDOC p.94).
- **Pollutants not on CEMS** (POC, PM10, SO₂) are covered by source tests plus emission factors times fuel use. VOC can be tracked through a CO/VOC surrogate relationship (MEP-FDOC p.90, p.99; OGEC p.12).
- **Federal framework:** Part 75 (Acid Rain CEMS for NOx, SO₂ and CO₂, plus RATA, monitoring plan and DAHS); Part 60 Appendices B and F for the CO CEMS; Part 73 SO₂ allowances; KKKK excess-emission reports every 6 months (OGEC p.12, p.16–17; MEP-FDOC p.85–86). Mariposa's turbines escape CAM because uncontrolled CO is about 70 tpy, under 100 tpy (MEP-FDOC p.84–85).
- **Test methods:** EPA 7E (NOx), 10 (CO), 3A (O₂), 25A/18 (VOC), 5 plus 201A/202 (PM), BAAQMD ST-1B or EPA 320 (NH₃), 9 (opacity). Source tests are run at 80 % or more of rated load (OGEC p.15; LALUZ p.95).
- **Reporting discipline:** a CEMS-indicated violation must be reported within 96 hours (OGEC p.17); records are kept 5 years (MEP-FDOC p.94; OGEC p.14); CEMS software changes need 2 weeks' notice (OGEC p.18).
- **Converting ppm to lb/hr (a core skill, MEP-FDOC p.110):** 2.5 ppm @15 % O₂ × (20.95/(20.95−15)) = 8.80 ppm @0 % O₂. Then × (46 lb/lbmol ÷ 385.54 dscf/lbmol) × 8,710 dscf/MMBtu (EPA F-factor) gives 0.00915 lb/MMBtu, and × 481 MMBtu/hr gives **4.40 lb/hr**. The same method yields CO 2.14 lb/hr and POC 0.612 lb/hr. La Luz uses an equivalent method with an F-factor of 8,578 dscf/MMBtu at 60 °F and 379.5 scf/lbmol (LALUZ p.34).

### 3.9 PM from gas turbines: a counter-intuitive topic

- PM from gas turbines is almost all smaller than 1 µm, so it counts as both PM10 and PM2.5 (MEP-FDOC p.24).
- **GE's four PM sources (MEP-RTC p.4):**
  1. fuel sulfur converted to sulfates and ammonium salts (about half the fuel sulfur, across the turbine, oxidation catalyst and SCR);
  2. ambient particles drawn through the inlet, SCR tempering air and ammonia dilution air;
  3. dissolved solids in the injection and Sprint water;
  4. measurement artifacts in Method 202.
- **Catalysts can *increase* PM** by converting SO₂ to SO₃, which forms H₂SO₄ and ammonium sulfate. This is one reason simple-cycle PM exceeds combined-cycle PM (MEP-FDOC p.62–63). Mariposa caps sulfuric acid mist at 7 tpy and tests SO₂, SO₃ and H₂SO₄ (MEP-FDOC p.101).
- **Variability:** 41 LM6000 source tests average 0.0026 lb/MMBtu, with a maximum of 0.0047, and range from about 0.67 to 2.44 lb/hr (Table 26, MEP-FDOC p.61). Results for the same unit can differ by a factor of 3 between years (MEP-RTC p.5). GE's standard PM guarantee for the LM6000PC Sprint is 3.0 lb/hr (MEP-RTC p.5); La Luz's guarantee is 4 lb/hr (LALUZ p.53).

### 3.10 Offsets, toxics and GHG

- **Offset thresholds (BAAQMD):** NOx and POC offsets are required above 10 tpy, at a 1.15:1 ratio above 35 tpy. PM10 and SO₂ offsets are required above 100 tpy (MEP-FDOC p.30–31, p.75). ERCs are banked reductions from shut-down or over-controlled sources (MEP-FDOC p.75).
- **Alternative used at Orange Grove:** CEC-required Carl Moyer mobile-source funding at $16,000/ton (OGEC p.33–34).
- **Toxics:** ammonia is the largest TAC by mass (about 56,000 lb/yr for four turbines at 5 ppm slip), followed by formaldehyde (about 3,725 lb/yr) (MEP-FDOC p.32). HAPs total 4.27 tpy, under the major-source thresholds of 10 and 25 tpy (MEP-FDOC p.34).
- **HRA method:** residents are assumed exposed 24 h/day, 350 days/yr for 70 years; workers 8 h/day, 245 days/yr for 40 years (MEP-FDOC p.128). Pico: cancer risk 0.133 in a million, chronic HI 0.014, acute HI 0.205 (PICO p.132).
- **GHG:** Mariposa about 430,000 t CO₂e/yr for 8.13 million MMBtu (MEP-FDOC p.35). La Luz about 156,500 short tons CO₂e per turbine (LALUZ p.42). NSPS TTTT requires less than 160 lb CO₂/MMBtu fuel for La Luz (LALUZ p.91). SF₆ breaker leakage is included: 150 lb at 0.1 % leak at Mariposa; 85 lb at 1 % at La Luz (MEP-FDOC p.35; LALUZ p.36).

### 3.11 Water use and cooling (Pico; plus chillers and Sprint)

- **Pico water balance at 3 cycles of concentration** (Soil & Water Table 2, PICO p.162):
  - Annual-average flows: total reclaimed supply 655 gpm, of which 465 gpm goes to the cooling tower. The tower evaporates 364 gpm and blows down 182 gpm to the sewer.
  - Peak (summer, fully fired): supply 1,260 gpm; tower evaporation 770 gpm; blowdown 385 gpm.
  - Demineralized water to the CTGs is 110 gpm (93 gpm NOx water plus 17 gpm Sprint), all lost up the stack. HRSG makeup is 11–17 gpm.
- **Teaching point:** most water leaves as cooling-tower evaporation; for a steam-cycle plant, cooling dominates water use.
- **Water policy:** California Water Code §13550 requires reclaimed water where available. The backup well is limited to 45 days/yr (PICO p.157, p.167).
- **Legionella:** cooling-tower drift can spread Legionella. Controls are drift eliminators and a biocide program (PICO p.129, p.132–134). Orange Grove's chiller tower needs a mist eliminator guaranteed at ≤0.001 % (OGEC p.35).
- **Simple-cycle water use** is mostly NOx-injection plus Sprint water. La Luz's guarantee case is about 13,400 lb/hr of NOx water and up to 10,505 lb/hr of Sprint water (LALUZ p.53). Mariposa takes service water from an irrigation district (MEP-FDOC p.11). The docket intervenor argued that water-injection water use should count against the PC compared with DLE (MEP-RTC p.7).

### 3.12 Noise (Pico)

- **Method:** power-plant noise is steady and becomes part of the background, so staff compare it with the ambient L90, averaging the four quietest night hours (PICO p.108–110). An increase of ≤5 dBA is insignificant, more than 10 dBA is clearly significant, and 5–10 dBA is "adverse" (PICO p.99).
- **Main sources:** CTGs, STG, air inlets, HRSG stacks, gas compressors, transformers and pumps (PICO p.109).
- **Results:** plant noise at nearby receptors is 41–45 dBA, giving a +2 dBA increase at the residences (Table 9, PICO p.110). Unmitigated boundary noise is 78 dBA, mitigated to 60 dBA (PICO p.109).
- **Limits:** City ordinance 55 dBA day and 50 dBA night at residences (PICO p.101). NOISE-6: 45 dBA Leq at the nearest apartments and 63.3 dBA Leq at the boundary (PICO p.115).
- **Steam blows** clean debris from steam piping before the turbine is connected:
  - Traditional high-pressure blows are as loud as 110 dBA at 100 ft; a silencer brings them down 20–30 dBA (PICO p.106). NOISE-4 requires ≤80 dBA at 100 ft, daytime only (PICO p.114).
  - Low-pressure continuous "QuietBlow/Silentsteam" runs about 36 h at about 80 dBA at 100 ft. Compressed-air blows are an alternative (PICO p.106).
  - Predicted at receptors: 71–75 dBA high-pressure against 45–49 dBA low-pressure (PICO p.107).
- **Equipment-level noise:** 85 dBA near-field guarantee for the LM6000 package (LALUZ p.54).

### 3.13 Visible plumes and visual impact (Pico)

- The cooling tower is plume-abated to a design point of 35 °F and 85 % RH; the HRSG stacks are unabated (PICO p.249, p.272).
- Predicted cooling-tower plumes: 18.5 % of all hours with duct firing, 5.5 % without. In seasonal daylight hours (Nov–Apr): 14.4 % and 4.5 %. The CEC trigger is 10 % of seasonal daylight clear hours (PICO p.249).
- **Teaching point:** duct firing increases heat rejection and therefore plumes (**[inference from the numbers]**).

### 3.14 Reliability and availability

- Availability counts both planned and forced outages; reliability means being available when called (PICO p.348).
- NERC GADS 1996–2000 availability for combined-cycle units was 90.96 %; Pico projected 94–96 % (PICO p.351).
- The two-train design gives inherent redundancy: a failure in one train leaves the other running (PICO p.349).
- Orange Grove's petition shows the operational reality: engines are periodically shipped off-site for overhaul, and a like-kind loaner engine keeps capacity available (OGEC p.3–4, p.7).

### 3.15 The permitting process (who does what)

- **California (Pico, Mariposa, Orange Grove):**
  1. The CEC has exclusive licensing authority for thermal plants of 50 MW or more, in place of local permits. Its process is CEQA-equivalent, with no separate EIR (PICO p.3, p.10–11; MEP-FDOC p.7).
  2. The applicant files an **AFC** (Application for Certification).
  3. CEC staff analyze 19 technical areas (efficiency, reliability, noise, water, transmission, visual and others), each with LORS, setting, impacts, mitigation and **Conditions of Certification** paired with a "Verification" (PICO p.8–10).
  4. Under the 6-month expedited track, staff issue one **Staff Assessment** plus an addendum. The 12-month track has a Preliminary and a Final Staff Assessment (PICO p.10).
  5. The steps then run: workshops, evidentiary hearings before a two-Commissioner Committee, the **PMPD** (Presiding Member's Proposed Decision, with at least a 15-day comment period on the 6-month track), the Commission decision (taken under advisement for at least 30 days), and a 30-day window for reconsideration or court challenge (PICO p.11–12).
  6. In parallel, the **air district** issues a PDOC for public comment, then an FDOC, which feeds the CEC. The Authority to Construct is issued only after the CEC license; a Title V application is due within 12 months of first fire; Acid Rain applications are due 24 months before first fire (MEP-FDOC p.7–8, p.78–80). The Mariposa PDOC came out Aug 18, 2010, its comment period ran to Sept 27, and the FDOC followed in Nov 2010 with changes made in response to comments (MEP-FDOC p.8).
  7. **Post-certification:** a Compliance Project Manager tracks conditions through quarterly reports (OGEC AQ-SC11, p.35). Changes need a petition to amend (OGEC p.2–5). Interconnection rules require notice to the CAISO a week and a day before first synchronization (PICO p.359).
- **New Mexico (La Luz):** there is no CEC-type siting agency. The plant holds an NSR construction permit (5041-M1) plus a Title V operating permit, which it renews with a structured "Universal Application" covering forms, emission tables, flow diagram, plot plan, calculations, regulatory applicability, SSM plan, modelling and compliance history (LALUZ p.3, p.9).
- **Public participation:** PDOC notices in newspapers; intervenors such as the Mariposa commenter; parcels within 1,000 ft listed for amendments (MEP-FDOC p.8; MEP-RTC p.1; OGEC p.4).

---

## 4. Visuals worth recreating

| # | Source (file p.N) | What it shows | How to recreate / use |
|---|---|---|---|
| 1 | MEP-FDOC p.20 (Fig. 2), p.21 (Fig. 3) | Simple-cycle turbine flow diagram and 3D diagram (images not in the text extraction) | Redraw: inlet filter, compressor, combustor, turbine, generator, then SCR (with ammonia grid) and oxidation catalyst, then stack. Animate gas flow and temperature drop |
| 2 | LALUZ p.28 | Process flow diagram: ambient air, inlet filter, LM6000 Sprint, SCR plus oxidation catalyst, controlled emissions; ammonia trucks and tanks TK-1/TK-2 | A clean schematic of a two-unit peaker; good opener for Module "Anatomy of a peaker" |
| 3 | PICO p.13–14, p.341–342 | Text description of the 2-on-1 combined cycle (figures not extracted; site plan referenced at p.17) | Build a combined-cycle diagram: two CTGs and HRSGs with duct burners, SCR and CO catalyst in the HRSG, one STG, condenser, cooling tower. Annotate MW split (2×50 + 47) and efficiency (48.4 % vs 45.7 %) |
| 4 | MEP-FDOC p.13 (Table 1) | LM6000 PC/PD/PF: MW, heat rate, NOx/CO/HC at 17/46/59/93 °F with heat/evaporative inlet conditioning | Small-multiples bar chart: output vs ambient temperature; NOx-CO trade-off by combustor type |
| 5 | LALUZ p.60, p.63, p.66 | GE performance decks: kW, heat rate, exhaust temperature, water/Sprint flow, CO at 100/75/50 % load and 38/59/90 °F | Line chart of heat rate vs load (8,488 to 10,094 Btu/kWh); Sprint "off at 50 %" callout |
| 6 | LALUZ p.53–54 | GE guarantee sheet (site-specific: altitude, ambient, evaporative cooling, water rates, 10-min start) | Show as an "anatomy of a vendor guarantee" annotated document |
| 7 | MEP-FDOC p.115–116 (+ Tables 26–28, p.66–68) | Minute-by-minute startup emissions build-up (10 min typical + 14 min uncontrolled + 6 min controlled) | Animated stacked area / cumulative-pounds curve reaching 14.2 lb NOx; overlay a catalyst-temperature ramp reaching 600 °F (ammonia on) |
| 8 | MEP-FDOC p.26–27, p.72–73 (Tables 6–7, 32–33) | Commissioning schedule: phases, days, load, lb/hr | Gantt-style timeline: engine checkout, pre-catalyst tuning, catalyst install, post-catalyst tuning, performance test |
| 9 | MEP-FDOC p.45, p.49, p.54, p.59–60 (Tables 19, 20, 23, 25) | BACT comparison tables: NOx, CO, POC and PM limits at peer LM6000/LMS100 plants | "BACT ladder" graphic showing how the limit was selected |
| 10 | MEP-FDOC p.61–62 (Table 26 + chart) | 41 LM6000 PM source tests, with large scatter | Scatter plot of PM lb/hr by plant and year; average and max lines; explain the variability causes (MEP-RTC p.4) |
| 11 | MEP-FDOC p.51–52, p.55–56 (Tables 21–22, 24) | Cost-effectiveness worksheets (capital, O&M, capital recovery at 7 %/15 yr, $/ton) | Simplified waterfall: capital, annualized cost, tons removed, $/ton against threshold |
| 12 | MEP-FDOC p.110 | ppm → lb/MMBtu → lb/hr calculation | Step-by-step equation animation (O₂ correction, F-factor, molecular weight) |
| 13 | MEP-FDOC p.29–31 (Tables 11–14) | Daily/annual emissions with and without startups; startups add about 30 % of annual NOx | Before/after bar chart: steady state vs including startups and shutdowns |
| 14 | PICO p.162 (Soil & Water Table 2) | Combined-cycle water balance in gpm | Sankey diagram: reclaimed supply to demin/RO, CTG injection (to stack), HRSG, cooling tower (evaporation vs blowdown) |
| 15 | PICO p.109–110 (Noise Tables 8–9), p.107 (Table 6) | Receptor noise levels; steam-blow noise | Map-style rings with dBA at receptors; compare high- vs low-pressure steam blow |
| 16 | PICO p.249 (Visual Resources Table 1) | Plume hours with and without duct firing | Simple bar chart; tie to cooling-tower design point |
| 17 | PICO p.99 (Noise Table 1) | Land-use compatibility for community noise | Reference graphic (optional) |
| 18 | OGEC p.10–18 | A complete operating Permit to Operate (65 conditions) | Highlight reel of condition *types*: fuel, hours, startup definition, ppm limits, lb limits, CEMS, RATA, ammonia, recordkeeping |
| 19 | OGEC p.16 | Ammonia-slip calculation equation from injection rate and ΔNOx | Equation animation linking SCR chemistry to the compliance number |
| 20 | LALUZ p.23 (Table 2-N) | CEMS analyzer list with dual ranges | Infographic: "what is in the CEMS shelter" |
| 21 | LALUZ p.50 | LM6000 brochure spec block | Spec card for the machine |
| 22 | MEP-FDOC p.83 (Table 37) | NSPS KKKK limits vs permit limits | Two-bar comparison: federal floor (25 ppm) vs BACT (2.5 ppm) |
| 23 | PICO p.10–12; MEP-FDOC p.7–9 | Licensing process narrative | Flowchart: AFC, data adequacy, SA, workshops, hearings, PMPD, decision; parallel PDOC to FDOC; then ATC/PTO, Title V, compliance, amendments |

Note: actual figures (maps, photos, site plans) are mostly not in the text extraction ("INSERT PROJECT DESCRIPTION FIGURE…", PICO p.16–18; blank figure pages MEP-FDOC p.15–18, p.20–21; LALUZ p.29–33 plot plan). The designer would need the original PDFs for these.

---

## 5. Conflicts, dated or questionable claims

### Internal inconsistencies

1. **Pico gas pipeline length:** "approximately 3 miles" (PICO p.4) against 2.0 miles everywhere else (PICO p.14, p.342, p.350).
2. **Pico NOx combustor type:** water injection with "standard combustors" (PICO p.13, p.249, p.272) against "dry low-NOx combustors" in the efficiency section (PICO p.342). The water balance shows NOx water (PICO p.162), so water injection is more credible.
3. **Pico AFC date:** the reference list says "submitted October 2001" (PICO p.15) but the filing date is Oct 7, 2002 (PICO p.4, p.346).
4. **Pico backup-well arithmetic:** 57 million gallons/yr is called "equivalent to 140 acre feet per year" (PICO p.167). **[my calc]** At about 325,851 gal/AF, 57 MG is about 175 AF. Treat 140 AF as questionable.
5. **Pico STG enclosure height:** 57 ft in the AFC table against staff's estimate of about 25 ft (PICO p.231).
6. **Pico transformer arrangement:** two three-winding step-up transformers with the STG sharing one (PICO p.14) against "each generator has a dedicated 13.8 kV to 115 kV step-up transformer" (PICO p.355).
7. **Mariposa startup limits in text vs tables:** the text says the BACT startup limits are 14.2 lb NOx, 17.3 lb CO and 1.4 lb POC (MEP-FDOC p.67). The tables and permit give 14.1 lb CO and 1.1 lb POC *per event*; 17.3 and 1.4 are the *hourly* limits (MEP-FDOC p.24, p.68, p.97). The Appendix arithmetic gives 18.79 lb CO and 1.60 lb POC, with "proposed" values of 14.1 and 1.1 (MEP-FDOC p.116).
8. **Mariposa shutdown values:** Table 29 labels 3.2 / 2.7 / 0.12 lb as the manufacturer's "final 8 minutes" (MEP-FDOC p.69), but the Appendix gives the 8-minute manufacturer values as 2.7 lb NOx, 2.4 lb CO and 0.047 lb POC (MEP-FDOC p.115–116). 3.2 / 2.7 / 0.12 are the 15-minute limits.
9. **Mariposa combustion technology:** an Appendix A footnote says 2.5 ppm "reflects the use of dry low-NOx combustors" (MEP-FDOC p.109), contradicting the chosen water-injected PC (MEP-FDOC p.12, p.40).
10. **Mariposa POC cost-effectiveness:** $8,822/ton in the text (MEP-FDOC p.54) against $13,339/ton in the worksheet (MEP-FDOC p.56). The worksheet's controlled case says "1.0 ppm (3 hour)" while the limit is 1 ppm 1-hr.
11. **Mariposa CO cost sentence:** the $42,500/ton is described as "above what it would cost to achieve a 2.0 ppm 1-hour limit"; logically it should read 3-hour (MEP-FDOC p.52). The "$400 per ton" CO benchmark (MEP-FDOC p.53) is stated without a source.
12. **Mariposa annual and daily totals vs permit:** NOx is 45.9 tpy in Table 14 and the offset basis (MEP-FDOC p.31, p.75–76) but 45.6 tpy in condition 20(a) (MEP-FDOC p.97). CO is 27.3 vs 27.2. Daily totals in Table 12 are 1,130 / 949 / 97 lb, while condition 19 says 1,100 / 934 / 95 lb (MEP-FDOC p.30 vs p.97). The FDOC says it lowered some limits after comments (MEP-FDOC p.8), so the conditions are the authoritative values.
13. **Mariposa commissioning PM10 and SOx:** 17.6 lb/day in Tables 5 and 31 against 20 lb/day in condition 9a (MEP-FDOC p.25, p.71, p.95). A Table 32 footnote cites steady-state SOx/PM of 0.91 and 2.5 lb/hr against 1.35 and 2.2 elsewhere (MEP-FDOC p.72).
14. **Mariposa hours:** 4 × 5,200 = 20,800 h is more than the 16,900 h combined cap (MEP-FDOC p.19, p.96). This is intentional flexibility, not an error, but worth explaining. 16,900 / 4 = 4,225 h = 4,000 steady + 150 startup + 75 shutdown (MEP-FDOC p.35, p.111).
15. **Mariposa heat rate:** 8,591 Btu/kWh LHV (MEP-FDOC p.87) against 8,566 (MEP-FDOC p.13; MEP-RTC p.3).
16. **Mariposa PM limit evolution:** the PDOC proposed a 2.5 lb/hr hourly PM10 limit (MEP-RTC p.3, p.6). The FDOC replaced it with an annual facility limit 2.53 tpy lower (MEP-FDOC p.8). Table 2b's 2.2 lb/hr is an average (MEP-FDOC p.24). Use the FDOC.
17. **Mariposa minor errors:**
    - HRA memo dated Aug 11, 2009 (MEP-FDOC p.127) but cited as Aug 11, 2010 (MEP-FDOC p.77).
    - Hazard indices written "0.015 in a million" (MEP-FDOC p.79).
    - SO₂ footnote typo of 0.034 for 0.34 (MEP-FDOC p.31).
    - "TBACT … 0.15 gr/bhp" should read g/bhp-hr (MEP-FDOC p.77).
    - Fire-pump CO standard cited as "40 CFR 98" (MEP-FDOC p.73).
18. **Orange Grove regulatory citation:** the petition cites "California Code of Regulations Title 22 (22 CCR) Section 1769" (OGEC p.3). CEC siting regulations are in **Title 20** (PICO p.9 cites Title 20 §1701 et seq.). Likely an error.
19. **Orange Grove PTO cross-reference and duplicates:** condition 56(o) says ammonia slip is calculated "in accordance with Condition 24", but the ammonia equation is condition 54 (OGEC p.16–17). Conditions 6/12 and 9/17 duplicate each other (OGEC p.11).
20. **La Luz uncontrolled CO:** the calculations use 40 ppm (described as a 34 ppm maximum plus a 17.65 % safety factor) (LALUZ p.42). The GE guarantee sheet says 110 ppm CO and 6.3 ppm VOC (LALUZ p.53), while the performance decks show 7–34 ppm (LALUZ p.60–66). Uncontrolled CO depends strongly on conditions, so the course should not quote a single "typical" value without context.
21. **La Luz ammonia tank size:** 6,000 gal (LALUZ p.34, p.85) against TK-1 at 4,962 gal (LALUZ p.11).
22. **La Luz CO₂ emission factor:** 53.02 kg/MMBtu in the text (LALUZ p.35) against 53.06 in the table (LALUZ p.42).
23. **LM6000 rating differs by source and condition:** 43,850 kW (ISO brochure, LALUZ p.50); 42 MW permitted (LALUZ p.10); 39,191 kW guaranteed at 90 °F and 5,100 ft (LALUZ p.53); 48.5–50 MW in California (MEP-FDOC p.6, p.22; OGEC p.2). Explain ISO vs site rating rather than treating these as conflicts.
24. **SCR temperature framing:** La Luz says typical SCR runs at 800–1,000 °F (LALUZ p.85). Mariposa says standard catalysts work best at 600–700 °F and high-temperature catalysts above 800 °F are less efficient (MEP-FDOC p.45–46). Both can be true (simple-cycle plants use high-temperature formulations), but scripts should be precise.
25. **Ramp rate:** more than 12 MW/min (MEP-FDOC p.65) vs up to 25 MW/min (MEP-FDOC p.66 footnote, a general statement about simple-cycle turbines).
26. **GWP values differ by vintage:** CH₄ 21 and N₂O 310 (Mariposa, MEP-FDOC p.35) against 25 and 298 (La Luz, LALUZ p.36). Good teaching point: emission inventories depend on which IPCC table a rule adopts.

### Dated content (flag before using as present-day fact)

- **Pico (2003):** Cal-ISO reliability protocols described as "still being determined" (PICO p.348); NERC 1996–2000 availability data (PICO p.351); Gas Turbine World 2000–2002 ratings (PICO p.344–345); the claim that the LM6000 Sprint is "one of the most modern" machines (PICO p.344); the "typical utility baseload plant at ~35 % LHV" comparison (PICO p.342).
- **Mariposa (2010):** EMx and XONON status (MEP-FDOC p.39–40); the draft BAAQMD PM2.5 modelling report (MEP-FDOC p.42–43); GHG Tailoring Rule timing (MEP-FDOC p.82), later vacated (LALUZ p.87); LM6000PF 15 ppm DLN "commercially available April 2010" with few units (MEP-RTC p.7); EPA Method 202 revision proposal (MEP-RTC p.4–5); costs in 2003/2009 dollars (MEP-FDOC p.51–52); CEC "600 h/yr, 200 starts" peaker statistic from the Pastoria case (MEP-FDOC p.19).
- **Orange Grove (2021):** the PTO printed with an expiry of Oct 31, 2021 (OGEC p.10). It is a snapshot.
- **La Luz (2022):** Unit 2 shown as TBD. Present-day build status is unknown from these documents.

### Claims made by interested parties (attribute them; don't present as neutral fact)

- Applicant claims in MEP-RTC (cost of the combined-cycle alternative, PF unsuitability, nitrogen deposition "not expected to adversely impact") are the applicant's positions (MEP-RTC p.3, p.6–8).
- The intervenor's claims (DLN is BACT; ammonia slip drives secondary PM; impacts fall in the San Joaquin Valley) are excerpted in MEP-RTC p.1–9.
- Orange Grove's "no new or increased impact" (OGEC p.4–5) is the petitioner's characterization.

---

## 6. Suggested learning sequence and estimated depth

The documents work best as a **running case-study thread**: one machine (the LM6000PC Sprint) in three plant types, followed through design, permitting and operation. Suggested placement: after the course covers gas-turbine fundamentals and combined-cycle thermodynamics, and before or alongside modules on emissions and AC generation and grid integration.

| Seq | Module / segment | Main sources | Key content | Est. video |
|---|---|---|---|---|
| 1 | **Meet the LM6000: one engine, three plants** | LALUZ p.50, p.53, p.60–66; MEP-FDOC p.11–13; PICO p.344 | Aeroderivative vs frame; spec card; Sprint and water injection; ISO vs site ratings; altitude and ambient effects; part-load heat rate | 10–12 min |
| 2 | **Anatomy of a simple-cycle peaker** | MEP-FDOC p.10–22; LALUZ p.26–28, p.85; OGEC p.2–3, p.35, p.52–56 | Equipment walk-through (filter, GT, SCR, oxidation catalyst, ammonia, stack, CEMS, fire pump, black start, chiller); why peakers; operating envelopes (600 h actual vs 5,200 / 6,400 / 8,760 permitted; 1,000 starts at La Luz) | 10–12 min |
| 3 | **Same engine, combined cycle: the Pico plant** | PICO p.13–15, p.341–351 | 2-on-1 layout; duct firing trade-off; efficiency (48.4 vs 45.7 vs ~40 % simple cycle vs 35 % "typical"); redundancy and availability; inlet chilling options; simple vs fast-start combined cycle economics (MEP-RTC p.2–3) | 10–12 min |
| 4 | **Where NOx and CO come from, and how they're controlled** | MEP-FDOC p.38–48; LALUZ p.85; MEP-RTC p.6–8 | Thermal NOx; NOx–CO trade-off; water injection vs DLN vs catalytic; SCR chemistry and temperature window; oxidation catalyst; EMx; ammonia slip; why simple cycle can't reach 2.0 ppm | 12–15 min |
| 5 | **Startup, shutdown and commissioning** | MEP-FDOC p.24–27, p.64–73, p.115–116; OGEC p.11–12; LALUZ p.36, p.58 | Minute-by-minute startup animation; definitions of startup; commissioning phases and the 200-hour cap; real limits compared across plants | 8–10 min |
| 6 | **BACT: how a permit limit is chosen** | MEP-FDOC p.37–64; MEP-RTC p.3–8 | Achieved-in-practice vs feasible/cost-effective; peer-plant survey tables; $/ton logic; PM and SO₂ (fuel sulfur, why no baghouse); public comment debate | 10–12 min |
| 7 | **Proving compliance: CEMS, testing and the permit as an operating manual** | OGEC p.10–18; MEP-FDOC p.90–102, p.110; LALUZ p.23, p.95 | ppm to lb/hr conversion; 15-min data and averaging periods; dual-range analyzers; RATA; ammonia-slip calculation; Part 75; reporting; condition types | 8–10 min |
| 8 | **Beyond the stack: water, noise, plumes, ammonia safety, health risk** | PICO p.66–67, p.97–115, p.124–134, p.156–167, p.231, p.249 | Water balance Sankey; cooling-tower evaporation and blowdown; Legionella; noise criteria and steam blows; plume modelling; ammonia spill containment; HRA metrics | 10–12 min |
| 9 | **How a power plant gets licensed (and amended)** | PICO p.3–12, p.353–360; MEP-FDOC p.7–9, p.75–86; OGEC p.2–5; LALUZ p.3–9, p.87 | CEC AFC process; air district PDOC/FDOC; offsets and ERCs; interconnection studies (power flow, N-1, short circuit); Title V and Acid Rain; post-certification petitions; New Mexico contrast | 8–10 min |
| 10 | *(optional)* **Case-study recap / quiz** | All | Compare the four plants side by side (MW, configuration, hours, limits, startup limits, stack height, ammonia slip) | 4–5 min |

**Total: about 90–110 minutes** of video drawing mainly on this group, plus the optional recap.

**Depth guidance:**
- **Deep (worked numbers on screen):** startup emissions math, the ppm-to-lb/hr conversion, BACT tables, the Pico water balance, LM6000 part-load heat rate.
- **Medium:** SCR temperature window, PM sources and variability, noise method, permitting flow.
- **Light (mention or callout only):** toxics lists, GHG accounting details, legal citations, public-comment procedure, Title V form mechanics.
- **Avoid presenting as universal:** specific ppm or lb limits (they are site- and era-specific); uncontrolled CO values (they vary widely, see §5 item 20); 2010-era technology-status claims.

**Suggested comparison table for an on-screen recap** (all values from the sources above):

| | Pico | Mariposa | Orange Grove | La Luz |
|---|---|---|---|---|
| Config | 2×LM6000PC Sprint + STG, combined cycle | 4×LM6000PC Sprint, simple cycle | 2×LM6000PC Sprint, simple cycle + black start | 2×LM6000PC Sprint, simple cycle (Unit 2 TBD) |
| Size | 122 / 147 MW (PICO p.13) | 200 MW nominal (MEP-FDOC p.6) | 2×49.8 MW (OGEC p.2) | 2×42 MW (LALUZ p.10) |
| NOx limit | (air section not in Part 1) | 2.5 ppm 1-hr (MEP-FDOC p.96) | 2.5 ppm clock-hr (OGEC p.12) | 2.5 ppm basis (LALUZ p.34) |
| CO limit | n/a | 2.0 ppm 3-hr (MEP-FDOC p.96) | 6.0 ppm (OGEC p.12) | 6 ppm basis (LALUZ p.34) |
| NH₃ slip | n/a | 5 ppm (MEP-FDOC p.96) | 5 ppm (OGEC p.16) | 10 ppm (LALUZ p.35) |
| Hours | baseload/load-following, 30–100 % CF (PICO p.348) | 5,200/turbine, 16,900 total (MEP-FDOC p.96) | 6,400 combined (OGEC p.11) | 8,760, 1,000 starts (LALUZ p.85) |
| Startup limit | n/a | ≤30 min, 14.2 lb NOx (MEP-FDOC p.97) | ≤30 min, 13.25 lb NOx (OGEC p.12) | 10–20 min typical, 30 max (LALUZ p.36) |
| Stack | 95 ft (PICO p.231) | ≥79.5 ft (MEP-FDOC p.102) | ≥80 ft (OGEC p.11) | 45 ft (LALUZ p.17) |
| Inlet conditioning | chilling (PICO p.13) | high-efficiency filtration; vendor data uses evaporative/heat (MEP-FDOC p.13, p.22) | chiller cooling tower (OGEC p.35) | evaporative per GE data (LALUZ p.53, p.60) |

**Bonus cross-link for narration:** Mariposa's NOx offsets came from Owens Corning furnace modifications in Santa Clara (MEP-FDOC p.76). The Pico noise survey names an Owens Corning insulation plant next to the Pico site in Santa Clara (PICO p.102, p.104). **[inference: probably the same facility; the documents do not state this explicitly.]**
