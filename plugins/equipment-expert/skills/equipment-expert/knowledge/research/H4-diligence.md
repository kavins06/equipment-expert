# H4: Due diligence on used gas turbines and gensets

Research sheet for the Power Equipment Trader's Course. Compiled 2026-11-29 from public web sources. Downloads are in `video/sources/web3/` (file names given in each citation). All explanations are paraphrased. Flags: **[OLD]** = source older than 2020; **[VENDOR]** = marketing or vendor claim; **[UNCERTAIN]** = conflicting or unverified; **[SYNTHESIS]** = standard practice assembled from several sources, not a single cited figure.

This sheet fills the gap noted in `E_om_outages.md` §2.2 (no systematic frame-engine CI/HGP/major table and no factored-hours formulas). Related figures already in the notes: LM6000 borescope 4,000 h / 450 cycles / annual and HPT stage-2 disk 6,200 cycles (`D_products.md`, from a 2010 GE deck); Siemens HL 33,000 EBH / 1,250 equivalent starts (`D_products.md`); Baker Hughes LM2500-class HGP 25,000 h and major 50,000 h (`G_products_supplement.md`); SGT-800 up to 60,000 EOH between majors (`G_products_supplement.md`).

---

## Source list (short keys used below)

| Key | Publisher / title | URL | Date | File |
|---|---|---|---|---|
| GER | GE Vernova, *GER-3620P Heavy-Duty Gas Turbine Operating and Maintenance Considerations* (Beagle, Moran, McDufford, Merine) | https://www.gevernova.com/content/dam/gepower-new/global/en_US/downloads/gas-new-site/resources/reference/GER-3620-P.pdf | Rev P, released 2021-03-15 (cover says 01/21) | ge_ger3620p.pdf/.txt |
| CCJ-FH | Combined Cycle Journal, "Updating calculations of maintenance intervals, factored hours" (Legacy Turbine Doctor column, Luke Williams) | https://www.ccj-online.com/updating-calculations-of-maintenance-intervals-factored-hours/ | Undated online; data through Jan 2025, so 2025 | ccj_factored_hours.html/.txt |
| TWI | TWI Ltd, FAQ "What are the factors influencing maintenance intervals for gas turbines?" | https://www.twi-global.com/technical-knowledge/faqs/faq-what-are-the-factors-influencing-maintenance-intervals-for-gas-turbines | Undated | twi_intervals.html/.txt |
| OGT800 | Omterra (formerly Siemens Energy), OGT-800 (formerly SGT-800) product page | https://siemens-energy.com/global/en/home/products-services/product/sgt-800.html | Accessed 2026-11-29 | siemens_sgt800.html/.txt |
| GEV-AERO | GE Vernova, "Aeroderivative gas turbine repairs and maintenance" | https://gevernova.com/gas-power/services/gas-turbines/aeroderivative/repair-maintenance | Accessed 2026-11-29 | gev_aero_repair.html/.txt |
| VBR | VBR Turbine Partners, LM6000 services page | https://vbr-turbinepartners.com/lm6000/ | Accessed 2026-11-29 | vbr_lm6000.html/.txt |
| PROE | ProEnergy, "Depot Services" cut sheet | https://www.proenergyservices.com/wp-content/uploads/2026/02/Depot-Services-Cut-Sheet-1.pdf | Feb 2026 (upload path) | proenergy_depot.pdf/.txt |
| GEA-TRU | GE Aerospace, TRUEngine program page (LLP back-to-birth) | https://www.geaerospace.com/commercial/services/truengine | Accessed via search 2026-11-29 (not downloaded) | — |
| CCJ-LAY | Combined Cycle Journal, "Equipment Layup: Preservation program works for outages from one month to several years" (Araucaria, Brazil) | https://www.ccj-online.com/equipment-layup-preservation-program-works-for-outages-from-one-month-to-several-years/ | Undated online; content refers to early 2008, so about 2008–09 **[OLD]** | ccj_layup.html/.txt |
| PE-DH | Power Engineering, "Cost Effective Turbine and Generator Dehumidification Strategies" (Eric Bateman, Aggreko) | https://www.power-eng.com/gas/turbines/cost-effective-turbine-and-generator-dehumidification-strategies/ | 2018-06-01 **[OLD]** **[VENDOR]** | powereng_dehumid.html/.txt |
| PW | Pratt & Whitney (RTX) Airtime blog, "Preserving your engine during a period of inactivity" | https://www.rtx.com/prattwhitney/blogs/airtime/2020/04/02/preserving-your-engine-during-a-period-of-inactivity | 2020-04-02 | pw_preservation_2020.html/.txt |
| TWI-HRSG | TWI South-East Asia news, "Total solution services for power utility" | https://twi-global.com/locations/south-east-asia/news-and-events/news/2021/total-solution-services-for-power-utility | 2021-02-01 | twi_mothballed_hrsg.html/.txt |
| EI | Energy Institute, *Guidance on the preservation and recommissioning of existing CCGT plant* (listing only; body not read) | https://www.energyinst.org/industry/publications/sectors/power-generation-other/guidance-on-the-preservation-and-recommissioning-of-existing-combined-cycle-gas-turbine-ccgt-plant2 | 1st ed. June 2017; search listing shows 2nd ed. May 2026 | not downloaded (bot wall) |
| CCJ-DD | Combined Cycle Journal, "Practical plant economics: Is the plant worth the price? Due diligence 'gotchas'" (Jeff Schroeter, EnEx Advisors) | https://www.ccj-online.com/?p=14393 | Undated online; content suggests about 2016–2019 **[OLD?]** | ccj_duediligence.html/.txt |
| TM | Turbomachinery Magazine, "When used turbomachinery is bought" (extracts of S. T. Ganesan, 2004 Turbomachinery Symposium paper) | https://www.turbomachinerymag.com/view/when-used-turbomachinery-is-bought | 2017-05-06 (paper 2004) **[OLD]** | turbomach_used.html/.txt |
| PE-TPA | Power Engineering, "What you should know before buying a gas turbine" | https://www.power-eng.com/coal/you-should-know-before-buy-gas-turbine/ | 2013-01-01 **[OLD]** | powereng_before_buy.html/.txt |
| PE-RECIP | Power Engineering, "Design and operational changes are reducing the cost of reciprocating engine maintenance" | https://www.power-eng.com/operations-maintenance/design-and-operational-changes-are-reducing-the-cost-of-reciprocating-engine-maintenance/ | 2004-06-01 **[OLD]** | powereng_recip_maint.html/.txt |
| IC3-SBLC | FBI / IC3 PSA, "FBI warns of fraud actors scamming investors through fictitious Standby Letters of Credit" | https://www.ic3.gov/media/2019/190318.aspx | 2019-03-18 **[OLD]** | ic3_sblc_2019.html/.txt |
| IC3-VEH | FBI / IC3 PSA, "Fraudulent online vehicle sales" (cars, RVs, boats, outdoor equipment) | https://www.ic3.gov/media/2018/180117.aspx | 2018-01-17 **[OLD]** | ic3_vehicle_2018.html/.txt |
| FTC | FTC Consumer Alert, "Scammers are impersonating farm equipment businesses" (BCP staff) | https://consumer.ftc.gov/consumer-alerts/2026/09/scammers-are-impersonating-farm-equipment-businesses | 2026-09-15 | read via WebFetch (curl blocked) |

Sources found in search but **not** read in full because they blocked downloads (Cloudflare): USP&E articles "How to buy a used gas turbine" and "Power equipment fraud" (uspeglobal.com), FBI 2020 PPE advance-fee PSA, Equipment World state scam warnings. Where search snippets from these are used, they are marked **[SNIPPET]**. Treat them as lower confidence.

---

## 1. Heavy-duty frame inspections: CI, HGP, major

### 1.1 The three disassembly inspections

- GE groups maintenance into **standby** inspections (unit idle: batteries, filters, oil and water levels, relays, calibrations, plus a periodic test start), **running** inspections (watching key parameters while on line) and **disassembly** inspections. Disassembly work steps up from the **combustion inspection (CI)** to the **hot gas path inspection (HGP)** to the **major inspection**. (GER p.29 of doc / "Maintenance Inspections")
- **Combustion inspection:** opens the combustion system only. Parts looked at: combustion liners, end covers, fuel nozzles, end caps, transition pieces, crossfire tubes, flow sleeves, purge and check valves, spark plugs, flame detectors, flex hoses, IGV/VSV bushings, plus a borescope of compressor and turbine. Typical findings: foreign object damage, cracking, plugged liner cooling holes, thermal barrier coating (TBC) condition, oxidation/corrosion/erosion, hot spots, missing hardware. Typical actions: strip and recoat, weld repair, flow and leak test nozzles, replace hula seals. (GER, "Combustion Inspection" table)
- **Hot gas path inspection:** the CI scope **plus** the turbine nozzles (stationary vanes), buckets (rotating blades) and stator shrouds of every turbine stage, with a compressor borescope. It looks for remaining coating life, cooling-hole plugging, nozzle deflection or distortion, oxidation and cracking. (GER, "Hot Gas Path Inspection" table)
- **Major inspection:** the HGP scope plus the whole flange-to-flange machine: compressor, bearings, seals, casings, rotor. GE says the condition of the **compressor and bearing assemblies** is the key driver in planning a major. (GER p.28)
- GE also runs an **A/B/C** scheme for its ex-Alstom annular/silo fleet (GT13, GT24, GT26): Type A = borescope and visual without opening; Type B = A plus functional checks; Type C = opening and major inspection. (GER p.28) Useful when a seller lists "C-inspection done" on a GT24/GT26.

### 1.2 Baseline interval table (GE, Figure 36)

GE gives these intervals for current-production hardware running on **natural gas, at base load, with no water or steam injection**. They are "factored" hours and starts: whichever limit is reached first triggers the inspection. Older hardware may have shorter intervals; upgrades (Extendor, PIP, DLN 2.6+, AGP) may have longer ones. (GER Figure 36, p.29)

| Model | Combustion (DLN) | Hot gas path | Major |
|---|---|---|---|
| 6B.03 | 12,000 h / 450 starts (non-DLN 12,000/600) | 32,000 / 1,200 (PIP hardware) | 64,000 / 2,400 |
| 7E.03 | 12,000 / 450 (non-DLN 8,000/900) | 32,000 / 1,200 (PIP) | 64,000 / 2,400 |
| 9E.03 | 12,000 / 450 (non-DLN 8,000/900) | 32,000 / 900 (AGP) | 64,000 / 2,400 |
| 9E.04 | 32,000 / 900 | 32,000 / 900 | 64,000 / 1,800 |
| 6F.03 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 7F.03 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 7F.04 / 7FB.04 | 32,000 / 950 | 32,000 / 1,250 | 64,000 / 2,500 |
| 7F.05 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 9F.03 | 24,000 / 900 | 24,000 / 900 | 48,000 / 2,400 |
| 9F.04 | 32,000 / 1,200 | 32,000 / 1,200 | 64,000 / 2,400 |
| 9F.05 | 12,000 / 450 | 24,000 / 900 | 48,000 / 2,400 |
| 7HA.01 / 9HA.01 | 25,000 / 900 | 25,000 / 900 | 50,000 / 1,800 |
| 7HA.02 / 9HA.02 | 25,000 / 720 | 25,000 / 720 | 50,000 / 1,440 |

- **Conflicting figures [UNCERTAIN]:** on an earlier page (Figure 7) the same GER-3620P shows a "typical" 6B.03/7E.03 example of **HGP 24,000 h or 1,200 starts** and **major 48,000 h or 2,400 starts**. Figure 36 gives 32,000/64,000 hours for the same frames, but only with PIP hardware; footnote 13 says older models may have shorter intervals. For a used 6B or 7E, assume the shorter figures unless the seller proves the upgrade. (GER p.6 and p.29)
- **Cross-check:** TWI gives a generic industry baseline of combustor inspection at **8,000 EOH**, HGP at **24,000 EOH** and major at about **48,000–50,000 EOH**. It notes that each OEM counts equivalent hours differently. (TWI) The existing course note `E_om_outages.md` quotes Siemens HL at 33,000 EBH / 1,250 equivalent starts.
- **Older baselines [OLD]:** CCJ quotes the original 1989 GER-3620 as an example of much shorter intervals: CI at 8,000 h, HGP at 24,000 h. The CCJ text garbles the labels ("major inspections at 8000 hr, major overhauls at 24k hr, and combustion inspections at 12k hr"), so don't quote it as written. It shows that 1980s–90s frames ran on far shorter intervals than today's hardware. (CCJ-FH)
- **Rotor life is counted separately.** GE's baseline rotor inspection interval for B, E and F class rotors is **5,000 fired starts**. The hours-based rotor table lists **144,000** and **200,000** factored hours for F-class and B/E-class. The text extraction is garbled, so check which figure belongs to which class before quoting. For HA and FA.05, see the unit-specific documents. Ex-Alstom GT13 E1/E2 rotors are rated 144,000 OH minimum and GT24/GT26 rotors 150,000 OH. GE asks owners to contact it 1–2 years before a rotor reaches end of life. (GER Figures 44–46, p.35–36) CCJ uses 200,000 h as the B/E rotor life in its example. (CCJ-FH)

### 1.3 Factored hours and factored starts

- **Why two counters:** steady base-load running wears hot parts by **creep, oxidation and corrosion**. Frequent starting and stopping wears them by **thermal-mechanical fatigue**. GE therefore counts hours and starts separately, and whichever limit is reached first sets the interval. (GER p.5) An alternative used by other OEMs, and by the ex-Alstom fleet, converts every start into an equivalent number of hours: **equivalent operating hours (EOH)**, counted linearly or elliptically. (GER p.5)
- **Maintenance factor (MF):** MF = factored ÷ actual. An MF of 2 halves the interval. The baseline (MF = 1) is natural gas, base load, no water or steam injection. (GER p.5)
- **Hours-side factors:** fuel, peak firing and water/steam injection. The fuel severity factor is **1.0 for natural gas, 1.5 for distillate, 2–3 for crude and 3–4 for residual oil**. The peak-load factor grows exponentially: for B/E class Ap = e^(0.018 × ΔTfire °F), so **100 °F of overfiring = a factor of about 6** (GE's own worked example). Water or steam injection adds a further factor that depends on nozzle material. (GER Figures 10, 41 and the worked example)
- **Starts-side factors:** start type (conventional or peaking-fast), start load and shutdown type. For the HGP the starts formula is: Factored starts = 0.5 × part-load starts + base-load starts + 1.3 × peak-load starts + fast-start factor × fast starts + Σ(trip factor − 1) × trips (+ a term for load steps of 20% or more). (GER Figure 42)
- **Trips are expensive.** A trip from 80–100% load has a **trip severity factor of 8:1**, a trip from peak load **10:1**, and a trip from full-speed-no-load **2:1**. In other words, one full-load trip uses up about eight starts of hot-section life. (GER Figure 19, p.14)
- **GE's worked example:** a unit with 145 normal start-stops a year, 5 peaking-fast starts and **20 base-load trips** a year ends up with a starts-based MF of **1.8**. Its hot-section interval is nearly halved, mostly because of the trips. (GER worked example)
- **Starts-based CI factors:** As = 4.0 for B/E class and 2.0 for F class, applied to certain start types. (GER Figure 40 area) DLN-1 "extended lean-lean" operation carries a combustion maintenance factor of **10**. (GER p.18)
- **Owners argue the other way too:** a 2025 CCJ column reports that a 6B DLN-1 running below its exhaust-temperature control curve saw a calculated interval gain of about **9%** (19 months of data). The author argues part load should *lengthen* intervals. GE's position is that the part-load benefit is "not applicable". This is an owner/consultant view, not OEM policy. **[UNCERTAIN]** (CCJ-FH)

**What this means for a trader:** "18,000 hours" on an offer sheet says little. Ask for **fired hours, fired starts, trips by load band, fuel mix, peak-fire hours and water injection hours** since the last CI, HGP and major. Then apply the OEM factors. A peaker with many trips can be "older" than its hours suggest.

---

## 2. Aeroderivative maintenance

### 2.1 Hot section, depot overhaul, intervals

- Aeroderivatives such as the LM2500, LM6000 and LMS100 are maintained by **swapping modules or whole engines** instead of opening them in place for weeks. Most heavy work happens at a **depot** (an OEM or independent shop). (GEV-AERO; PROE)
- **LM6000 intervals (secondhand) [VENDOR]:** an independent LM6000 service firm says the OEM recommends a **hot section exchange every 25,000–30,000 operating hours** and a **major overhaul every 50,000–60,000 hours**. It recommends a **borescope every 4,000–8,000 hours** and combustor liner replacement every 50,000–60,000 h. (VBR) These match the course's existing Baker Hughes LM2500-class figures (HGP 25,000 h, major 50,000 h; `G_products_supplement.md`) and the 2010 GE deck's 4,000 h / 450-cycle borescope interval (`D_products.md`). No current GE-published LM6000 schedule was found. Treat as typical, not guaranteed.
- **GE life-extension claim [VENDOR]:** GE markets "Xtend" programs said to extend asset life "up to 50,000 hours" (search snippet, GE aero page). Search material links the Xtend hot-section product to the LM2500/TM2500, not the LM6000. **[UNCERTAIN] [SNIPPET]**
- **Turnaround times by repair route (GE Vernova):** ([VENDOR], but useful as an outline of the options)
  - **Engine exchange:** swap for a new, refurbished or **partial-life** engine on site in a **2–3 day outage**. GE takes the parts-fallout risk.
  - **On-site module exchange:** you keep your engine serial number, which may matter for permits. Outage of up to **5 days**.
  - **Service-centre module exchange:** outage under 6 days with a lease engine; lease for **up to 60 days** depending on parts and shop slots.
  - **Firm fixed-price repair:** lease engine under 90 days; GE takes the large-parts risk. GE notes that an engine has **over 3,000 airfoils** and that airfoil prices total "multi-million U.S. dollars".
  - **Time-and-materials repair:** lease 90+ days; the customer bears scrap and service-bulletin compliance at T&M rates. (GEV-AERO)
- **Independent depot [VENDOR]:** ProEnergy guarantees a **120-day** major overhaul turnaround after induction. It runs PC/PD/PF lease engines, claims 150+ overhauls and hot sections, and string-tests overhauled LM6000 PC/PD engines on a load bank. Its 5-stage gate process runs induction/disassembly, cleaning plus fluorescent penetrant and dimensional inspection, component repair/recoat, then assembly and balancing. (PROE)
- **Conflicting turnaround claims [UNCERTAIN]:** GE's "<50 days major overhaul via engine exchange" (search snippet) and ProEnergy's 120 days measure different things. An exchange swaps your engine for one from a pool, while a 120-day overhaul returns your own engine. Don't compare them directly.
- **Heavy-duty aero-style packages:** the OGT-800 (formerly SGT-800) page claims **up to 60,000 EOH between major overhauls**, maintenance based on time or cycles, and a **48-hour core engine exchange** for single-lift packages. (OGT800, [VENDOR]) Note: the page now says "Siemens Energy and Siemens Gamesa are now Omterra" and the SGT range has been renamed **OGT**. The course should check this rebrand before using "SGT" in titles. **[UNCERTAIN: confirm with other sources]**
- GE Vernova's cross-fleet service claims it can extend SGT-800 intervals by up to 40,000 hours / 900 starts. (search snippet, GE Vernova SGT-800 cross-fleet page) **[VENDOR] [SNIPPET]**

### 2.2 Engine exchange, lease engines and "partial-life" engines

- Leasing covers the time your engine is at a depot or cannot be repaired on site. (GEV-AERO) For a trader this means an offered "engine" may be a pool asset, a leased engine or a **partial-life** engine. Partial-life engines are a recognised GE product category. Always ask which engine **serial number** is in the package and whether it matches the permit and the package documents. GE itself notes that some owners need the same serial number back for permitting. (GEV-AERO)

### 2.3 Life-limited parts (LLPs) and cycles

- Aero engine rotating parts (disks, shafts, some seals) have hard **cycle limits**. Once a part reaches its limit it must be scrapped, whatever it looks like. The course already has an example: LM6000 HPT stage-2 disk at 6,200 cycles (`D_products.md`, 2010 GE deck **[OLD]**).
- In aviation, LLP value depends on a **back-to-birth (BtB)** record trail. GE Aerospace's TRUEngine label marks an LLP whose records GE has verified as maintained to OEM manuals since birth. Qualification rests on the owner's declaration plus GE's review of the maintenance records, and is tracked by **time since new (TSN)** and **cycles since new (CSN)**. (GEA-TRU; IATA LLP traceability guidance, June 2020, via search)
- **Gap [UNCERTAIN]:** no public source found on how industrial LM-series owners apply BtB traceability in practice. The aviation practice is a sensible model for a trader to demand: an LLP sheet listing part number, serial number, CSN, cycle limit and remaining cycles for each disk and shaft. Don't claim it is an industrial standard.

---

## 3. Borescope inspection basics

- **What it is:** an optical probe, rigid or flexible, inserted through **radial access ports** in the compressor casing, turbine shell and shrouds. It lets an inspector see the intermediate compressor stages, the first three turbine bucket stages and the nozzle partitions **without removing the casings**. GE heavy-duty units have these ports built in; GER Appendix E maps them by frame. (GER p.4)
- **What it looks for:** gas path fouling; erosion, corrosion or coating spalling; displaced parts; deformation or object damage; material loss; nicks, dents and cracks; signs of rubbing. It also checks everything upstream, from the filter house to the compressor inlet. (GER p.4)
- **How often (GE heavy-duty):** at each combustion inspection or **annually** on gas and distillate, whichever comes first. For heavy fuel oil, at each CI or **semi-annually**. GE also recommends a borescope after any severe trip, high vibration, high exhaust-temperature spread or compressor surge, whenever damage is suspected. (GER Figure 3; "Standby Inspections" p.29)
- **Major-inspection scope:** GE says as much of the major workscope as possible should be done by borescope without disassembly. (GER p.28)
- **Aeroderivatives:** an independent firm calls the borescope "the only way" to examine an LM6000's health, recommending one every 4,000–8,000 h. (VBR, [VENDOR]) Earlier course notes record LM6000 problems first found at scheduled borescopes. (`E_om_outages.md` §2.2)
- **Limits of the method [SYNTHESIS]:** a borescope sees only surfaces it can reach. Sub-surface cracks need fluorescent penetrant or other NDT on removed parts, as in ProEnergy's depot gate 2. (PROE) Pass/fail limits are the OEM's. Third-party threshold numbers seen online (for example "liner bulging > 1.5 mm") come from vendor blogs and should not be used in the course.
- **For a trader:** a recent borescope **video plus written report**, made by a named independent or OEM inspector and tied to the engine serial number, is the single most useful condition document on a used unit. A USP&E guide calls the borescope the most important technical verification step. **[SNIPPET] [VENDOR]**

---

## 4. Preservation and long-term storage

### 4.1 Why it matters

- Idle machines corrode. Industry practice is to keep relative humidity (RH) **at or below 40%**. Above about 40%, pollutants such as SO2 speed up corrosion, and corrosion products form at an **exponential rate above about 60% RH**. (PE-DH **[OLD] [VENDOR]**; CCJ-LAY cites an Alstom chart showing the same 60% knee **[OLD]**)
- Moisture also gets into lube oil, which is slightly hygroscopic, turning it acidic so it attacks casings. Fuel-system contaminants settle out and corrode parts during storage. (PW 2020, aero engines)

### 4.2 Methods

- **Seal and dehumidify:** close the inlet (plastic curtain), close the stack (duct balloon), and seal compressor bleed valves, manholes and inspection doors. Then circulate dry air with desiccant dehumidifiers. These can pull RH down to as low as 1%, though target levels follow the OEM and owner policy. (PE-DH; CCJ-LAY)
- **Nitrogen** blanketing is excellent protection but expensive and an asphyxiation hazard for large volumes. Grease or inhibitor coatings are described as less effective and slow to clean off. (PE-DH, [VENDOR]: the author's firm rents dehumidifiers)
- **Water/steam side:** drain, back-fill with nitrogen at about **7 psig**, and check oxygen quarterly. (CCJ-LAY)
- **Electrics:** keep motor and generator space heaters on automatic and check them quarterly. (CCJ-LAY)
- **Exercise equipment:** in the Araucaria program, equipment was tested or run on weekly-to-quarterly schedules; pump shafts were turned by hand quarterly per the pump OEM. (CCJ-LAY)
- **Rotor turning [UNCERTAIN]:** practice varies. A forum post claims GE does not recommend long-term low-speed barring because blade roots rattle and wear; a utility manual found in search calls for turning the rotor 180° every six months. Both are low-grade sources. Follow the OEM manual. GER-3620P does cover turning-gear time as a rotor-life factor for B/E-class units. (GER Figure 44 notes)
- **Aero engines and small units:** drain fuel and replace it with preservation fluid, drain oil per the manual, put desiccant bags inside and seal all openings (or vacuum-bag the engine with desiccant), watch a colour-change humidity indicator, and do a desalination wash first if near the sea. (PW 2020) A US Navy maintenance note found in search (FY24) triggers formal LM2500 layup for inactive periods over **90 days** in industrial environments, with a water wash and stack covers. **[SNIPPET]**

### 4.3 Evidence that it works, and what goes wrong

- **Success case [OLD]:** Araucaria (Brazil), a 484 MW 2×1 501FD2 plant, sat in layup for **four years** after its 2002 acceptance tests. It recommissioned in **seven weeks** and then ran above **98% availability**. Its program later became cheap enough to use for outages of about a month: two people deploy the stack balloon in about an hour, against 4 people × 16 h for the old curtain. (CCJ-LAY; repeated in PE-DH)
- **Failure case:** a ~287 MW CCGT whose HRSGs were **mothballed for 10 years** showed cracks in headers and tubes at pre-start inspection, diagnosed as stress corrosion cracking. Fitness-for-service analysis found them acceptable, but only after a full engineering campaign. (TWI-HRSG, 2021)
- Shipping packaging: a vendor blog (unverified) says standard OEM shipping packaging is typically good for only **6–12 months** of safe storage, and longer storage needs an enhanced package (nitrogen, heaters, inhibitors). **[UNCERTAIN] [VENDOR] [SNIPPET]**
- Recommissioning guidance: the Energy Institute publishes a CCGT preservation and recommissioning guide (1st ed. 2017, 2nd ed. listed May 2026). It covers systematic proof-testing of protection systems on restart. Only its listing was seen. (EI)

**What this means for a trader:** a "new, never-run" or "zero-hour" unit that has sat for years is **not** automatically as good as new. Ask for the **preservation log**: storage location (indoor or outdoor), the method, humidity records, desiccant/nitrogen checks, heater checks, rotor-turning records and whether the OEM storage procedure was followed. Without that record, budget for opening inspections, borescope and possibly OEM re-certification before warranty or LTSA cover. Anecdotal forum reports describe OEMs requiring borescope and opening inspections before commissioning long-stored Frame 9 units. **[UNCERTAIN] [SNIPPET]**

---

## 5. Documents to request

GER-3620P, CCJ-DD, TM and the aviation LLP practice together give the following list. Each line notes its basis; items marked [SYNTHESIS] are standard trading practice, not a single source.

**Identity and ownership**
- Nameplate photos and serial numbers of the gas turbine, generator, gearbox (if any) and package, matched to the documents. The FBI's vehicle-fraud advice to ask for the VIN and registered owner is the direct analogue. (IC3-VEH) [SYNTHESIS]
- Proof of title and chain of ownership. Heavy equipment usually has **no title certificate**, so the paper trail (original OEM sale contract or invoice, then each bill of sale) matters more. (Industry lien guides, search) [SNIPPET]
- **UCC lien search** (US) in the seller's state of incorporation, plus a written lien-free warranty. Watch for blanket liens over all company assets. A UCC search finds most liens but cannot guarantee a clean title. (Equipment World / ForConstructionPros, search) [SNIPPET]
- Export and import paperwork as relevant: certificate of origin (needed for some buyers' no-Chinese-equipment rules), customs history, and any export-control or sanctions screening of the parties. **Gap:** export-control classification for turbines was not researched here. [SYNTHESIS]

**Maintenance and condition**
- Full **maintenance history**: every CI, HGP and major, with dates, counter readings, workscope, parts replaced, repair vendor and whether OEM or non-OEM parts and repairs were used. GE warns that non-approved parts and repairs "may represent a significant risk" and that warranties depend on approved practices. (GER p.4)
- **Counters** since new and since each inspection: fired hours, fired starts, trips by load band, fast starts, peak-fire hours, fuel type hours, water/steam injection hours. These feed the factored-hours calculation. (GER Figures 41–42)
- **OEM bulletin compliance list:** GE Technical Information Letters (TILs), service bulletins for aeroderivatives, Siemens/Omterra and Solar equivalents. List each one, its status, and the date it was done. GE says borescope planning should draw on the O&M manual and TILs, and that safety TILs should be followed. (GER p.4, p.36) A 2013 Power Engineering article notes that technical bulletins are "a standard part of the gas turbine industry" and often require corrective action. On new purchases, buyers should make post-signing bulletin work an OEM obligation at no extra cost. (PE-TPA **[OLD]**)
- **Borescope reports and videos**, latest and historical, with inspector name. (GER p.4; VBR)
- **For aeroderivatives:** engine and module serial numbers, LLP sheet (CSN, limit, remaining cycles), last depot shop visit report, and whether the engine is original, exchanged or partial-life. (GEV-AERO; GEA-TRU) [SYNTHESIS for LLP sheet]
- **Operating logs and trends:** GE's minimum running-inspection list is load vs exhaust temperature, vibration, fuel flow and pressure, bearing metal temperature, lube oil pressure, exhaust temperatures and **exhaust temperature spread**, start time and coast-down time. Deviations point to damage or calibration drift. (GER p.29)
- **Trip and event history:** high vibration, high spreads, surge and other severe events should each have a follow-up borescope. (GER p.29) TM recommends compiling major events, modifications, failures and repairs over the machine's life. (TM **[OLD]**)
- **Performance tests:** the original factory or commissioning test against the current performance trend. (TM) The 2025 CCJ column notes that GE Schenectady units had to test within one sigma of historical data before shipment. A copy of that factory test is valuable on a "new" unit. (CCJ-FH)
- **Preservation and storage records** for idle or new units (see §4).
- **Spares list** to transfer, agreed in the contract. TM warns that neither the OEM's list nor either party's list is automatically right. (TM)
- **Contracts that travel with the asset:** LTSA/CSA terms, starts allowances and overage charges. CCJ-DD notes that CSAs are often simply assumed by a new owner and can be costly if written for an old duty cycle. (CCJ-DD)
- **Interviews:** CCJ-DD advises finding and interviewing the outside experts the owner relied on, since the records alone may not tell the story. (CCJ-DD)

---

## 6. Site inspection checklist [SYNTHESIS]

Built from GER-3620P standby/running inspection content, TM's testing framework and the fraud sources. It is a starting list, not an OEM procedure.

1. **Confirm it exists and who controls it.** Visit with the owner's site staff, not only the broker. Photograph the nameplates and match them to the documents. (IC3-VEH and FTC advice to verify actual possession; FBI advice to avoid sellers who refuse inspection)
2. **Package and enclosure:** corrosion, water ingress, missing parts or cannibalisation, inlet filter house condition, open or unsealed ports (§4). [SYNTHESIS]
3. **Preservation evidence:** dehumidifiers running, humidity indicators, heater status, nitrogen pressure gauges, logs on site. (CCJ-LAY; PW)
4. **Borescope** by an independent or OEM inspector, compressor and hot section, with video. (GER p.4)
5. **Control system:** pull alarm and trip logs and counters from the control system (for example a GE Mark V/VI) to cross-check the seller's hours, starts and trips. GER and CCJ show these counters live in the control system. (CCJ-FH: the Mark V recorded hours by exhaust-temperature band) [SYNTHESIS]
6. **Run test where possible:** record GER's running parameters (exhaust temperature vs load, spreads, vibration, bearing temperatures, oil pressure, start and coast-down times) and compare them with history. Agree the test method and acceptance tolerances in the contract **before** the test, and have the buyer witness it. (GER p.29; TM)
7. **Generator, switchgear, transformer:** insulation tests and records. [SYNTHESIS: see course F-notes]
8. **Lube oil sample** for analysis (water, acid, metals). PW notes that oil absorbs water in storage. [SYNTHESIS]
9. **Logistics reality:** confirm rigging access, weights and the export route. (`G_products_supplement.md` has package weights)

---

## 7. Gensets (reciprocating engines): maintenance basics

- Recip maintenance is mostly scheduled by **operating hours**. Wear also depends on starts, loading, fuel type and oil and water quality. Peaking and standby units cost more per running hour to maintain, because of frequent starts and fast loading, but less per year. (PE-RECIP **[OLD], 2004**)
- Examples: Wärtsilä spark plugs on the redesigned 20V34SG, minimum 2,000 h with potential 4,000 h. Pre-chamber check valves once needed cleaning every 1,000 h; the redesign targets 4,000 h+. MAN overhauled standby units about every 5 years and base-load units about every 3 years. (PE-RECIP **[OLD]**, 2004: the figures may be out of date)
- Caterpillar figures (search snippets, not downloaded): G3520H **major overhaul 80,000 h**, in-frame at **40,000 h** (trade press citing Cat). Cat says gas consumed (cubic metres or feet) is the best trigger for top-end and overhaul timing, and landfill or digester gas shortens intervals. **[SNIPPET] [UNCERTAIN]**
- **Gap:** no current public Wärtsilä 34SG or Bergen overhaul schedule was found. The 34SG schedule exists in Wärtsilä instruction manuals, which are not public. Say "varies by engine and service agreement" in scripts.
- Records to request for gensets mirror §5: running hours, starts, oil analysis history, top-end and overhaul records, and the fuel gas type (pipeline vs landfill/biogas). [SYNTHESIS]

---

## 8. Scams and red flags in equipment brokerage

### 8.1 Patterns documented by authorities

- **Non-existent inventory:** criminals advertise items "not, nor have ever been, within their possession". They use real photos and a plausible story for a low price and urgency. From May 2014 to December 2017 the IC3 logged about **26,967 complaints** with adjusted losses of **$54.0 million** for fake vehicle and outdoor-equipment sales. (IC3-VEH **[OLD]**)
- **Impersonating real dealers:** scammers pose as genuine equipment businesses through paid search ads, fake websites and listings. They send a purchase agreement and invoice, ask for a wire deposit or full payment, set a delivery date, then make excuses (such as a truck problem) and vanish. Warning signs: a price too good to be true; changed contact details or website; demands for wire, gift card, crypto or payment-app payment; delays after payment. (FTC, 15 Sep 2026) This targets farm equipment, but the playbook transfers directly to gensets and turbines.
- **Fake bank instruments and "proof of funds":** fraudsters sell fictitious **standby letters of credit (SBLCs)** and fake SWIFT **MT 799 / MT 760** messages to look legitimate. Red flags: returns out of proportion to risk; "blocking of funds" or "proof of funds" requests; **advance fees before funding**; improper use of real banks' names; elaborate excuses when nothing arrives. The FBI says SBLCs "are not traded or bought and sold" and an SBLC "investment" does not exist. (IC3-SBLC **[OLD]** but still relevant) Power-equipment broker chains often demand POF/MT760 before "releasing" inventory details, so this pattern matters. [SYNTHESIS on the link]
- **Advance-fee procurement fraud:** the FBI's 2020 PPE alert describes buyers prepaying a supposed seller or broker and getting little or nothing. Warning signs: a broker making first contact through hard-to-verify channels, inability to explain where the goods came from or why they are available in a shortage, and sudden urgency or **last-minute changes to wiring instructions** (business email compromise). (FBI 2020 PSA, **[SNIPPET]**; page blocked)

### 8.2 Patterns specific to power equipment (lower-confidence sources)

- **Broker chains (daisy chains):** a broker quotes you with no direct relationship to the actual owner. Each layer adds margin and dilutes accountability, and often nobody in the chain can actually deliver. Refusal to disclose the project location, end user or application is also a fraud and sanctions warning sign. (USP&E "Power equipment fraud", **[SNIPPET] [VENDOR]**: a dealer with commercial interest)
- There are no mandatory disclosure standards or governing body for used-turbine sellers, so diligence falls on the buyer. (USP&E guide, **[SNIPPET] [VENDOR]**) CCJ-DD says the same in general terms: diligence is "buyer beware". (CCJ-DD)

### 8.3 Fake documents [SYNTHESIS]

- Documents worth verifying with the issuer, not with the seller: OEM inspection reports and service letters (call the OEM service office using a number you found yourself), bank letters and SWIFT messages (verify bank-to-bank, per IC3-SBLC), test certificates, certificates of origin and bills of lading.
- Warning signs: serial numbers that don't match nameplates; photos reused from OEM brochures or other listings; plate tampering (lien guides list "signs of serial or VIN plate tampering"); hours that don't reconcile with control-system logs; reports with no named inspector. [SYNTHESIS / SNIPPET]

### 8.4 Verification habits that defeat most scams

- Find the seller's or OEM's phone number independently and call to confirm the equipment is in its inventory. (FTC; FTC farm-equipment guidance via search)
- Inspect in person or send an independent inspector before any deposit. (IC3-VEH; FTC)
- Never pay by a method the seller insists is the only option; use escrow or a bank-verified letter of credit; confirm wiring instructions by phone with a known contact. (FTC; FBI 2020 [SNIPPET])
- Insist on a direct line to the asset owner, or a signed mandate showing the chain, before releasing your client's proof of funds. (USP&E [SNIPPET]) [SYNTHESIS]
- Report fraud: ReportFraud.ftc.gov; ic3.gov. (FTC; IC3)

---

## 9. Key takeaways for a trader

1. **Hours alone mean little.** Ask for fired hours, fired starts and trips by load band since each inspection, then apply OEM factors. A full-load trip costs about 8 starts of hot-section life on GE frames, a peak-load trip 10. (GER)
2. **Know where the unit sits in its cycle.** On a 7F.03 the CI, HGP and major fall at 24,000 / 24,000 / 48,000 factored hours (900 / 900 / 2,400 starts); on HA units at 25,000 / 25,000 / 50,000 hours. Price the remaining interval: a unit just past its HGP is worth more than one due tomorrow. (GER)
3. **Aeroderivatives are module businesses.** For an LM6000, hot section at about 25,000–30,000 h and overhaul at about 50,000–60,000 h are typical secondhand figures. Engine identity, LLP cycles remaining and depot reports matter more than the package. Engine exchange can be 2–3 days; a depot overhaul can run to 120 days. (VBR; GEV-AERO; PROE)
4. **Get a fresh, independent borescope**, with video, tied to the serial number. GE recommends one at least annually and after any severe event. (GER)
5. **"New" or "zero-hour" is not automatically good.** Ask for preservation logs (RH under 40%, method, checks). Without them, budget for inspection and OEM re-certification. (PE-DH; CCJ-LAY; TWI-HRSG)
6. **Bulletin compliance is a value item.** Open TILs and service bulletins are deferred cost, and non-OEM parts or repairs can affect warranty and LTSA eligibility. (GER; PE-TPA)
7. **Verify existence and title before money moves:** an independent call to the owner or OEM, an in-person inspection, a UCC lien search, and nameplate photos matched to documents. (FTC; IC3-VEH; lien guides)
8. **Treat broker chains, POF/MT760 demands, advance fees and wire-only payment as red flags.** SBLCs are not bought and sold. (IC3-SBLC; FTC)
9. **Contracts carry over.** An inherited LTSA/CSA with a low starts allowance can turn a cheap unit expensive for a data-center or peaking duty cycle. (CCJ-DD)

---

## 10. Gaps and cautions for scriptwriters

- **No current OEM-published LM6000, LM2500, TM2500 or Solar Titan interval schedule** was found. Aero intervals here come from an independent service firm and from older notes. Say "typically, about".
- **Siemens/Omterra:** the only SGT-800/OGT-800 figure is the OEM marketing claim of up to 60,000 EOH. No SGT-600/700 figures were collected. The **Omterra/OGT rebrand** seen on the OEM page should be confirmed before scripting.
- **No 34SG or Bergen overhaul intervals.** The Cat G3520H 80,000 h figure is secondhand.
- **Preservation numbers** (40% / 60% RH) come from a 2018 vendor-authored article and a ~2008 CCJ case. They are consistent, but old. The EI 2026 guide could not be read.
- **Export control and sanctions document requirements** were not researched.
- **USP&E broker-fraud material** could not be downloaded; it is used only via search snippets, and USP&E is a dealer with a commercial interest.
- **Rotor-life table:** the 144,000 / 200,000 hour F vs B/E assignment is garbled in extraction. Verify against GER-3620P Figure 44 visually before quoting.
- **GER-3620P internal inconsistency:** 6B.03/7E.03 HGP is 24,000 h (Figure 7 example) vs 32,000 h (Figure 36, PIP hardware). Use the hardware-qualified figure, or the shorter one for unknown hardware.
