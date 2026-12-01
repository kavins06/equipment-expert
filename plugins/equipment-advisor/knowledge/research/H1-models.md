# H1: Models missing from our sources (Solar, Siemens/Omterra industrial, GE LM2500 family, Mitsubishi aero and H-25, large gas engines)

Research sheet for the course designer. Compiled 2026-11-29 from public web sources. Downloaded copies are in `video/sources/web3/` (file names given in square brackets). Where a page could not be downloaded, the figure comes from the publisher's page as shown in a web-search index. Those are marked **(index only)** and should be checked against the live datasheet before going on screen.

**How to read the numbers**
- All gas turbine ratings are ISO conditions: 15 °C, sea level, 60% relative humidity, no inlet or exhaust losses, natural gas. Real sites lose output in heat and at altitude (covered in other videos).
- "Efficiency" for turbines is LHV. Where an OEM gives only a heat rate, I converted it with efficiency = 3,600 / heat rate (kJ/kWh). These conversions are marked "(calc.)".
- Siemens/Omterra figures are labelled **gross** on the 2026 web pages. GE aero package figures in our existing notes are mostly **net**. Engine (recip) figures are at generator terminals with a 5% tolerance. Don't compare across these bases without saying so.
- "MW" with no qualifier means electrical output at the generator terminals.

**Important naming change, 2026.** Siemens Energy is rebranding as **Omterra**. The industrial turbine product pages now say "Siemens Energy and Siemens Gamesa are now Omterra. The formerly licensed 'SGT' product portfolio is now offered under its new name, 'OGT'." So the SGT-400, SGT-600 and SGT-700 are now sold as the **OGT-400, OGT-600 and OGT-700**. The reason given is that the time-limited licence to use the Siemens name is expiring. Buyers, brokers and used-equipment listings will use both names for years. (Omterra product pages, ©2026 [se_sgt400.txt, se_sgt600.txt, se_sgt700.txt]; Siemens Energy press release "Omterra brand announcement", https://www.siemens-energy.com/global/en/home/press-releases/omterra-brand-announcement.html, July 2026; POWER magazine, "Siemens Energy will shed the Siemens name, rebrand as Omterra", https://www.powermag.com/siemens-energy-will-shed-the-siemens-name-rebrand-as-omterra/, July 2026 (index only).)

---

## 1. Solar Turbines (Caterpillar): Taurus, Mars and Titan generator sets

### 1.1 Source situation (read first)
Solar's website (solarturbines.com) returned "Access Denied" to every direct download attempt in this session, and DirectIndustry and Energy-XPRT mirrors were behind bot checks. So most Solar figures below come from Solar's own product pages **as shown in the search index (index only)**, cross-checked against two downloadable Solar documents: a Titan 250 Turbomachinery Package Specification marked "2008 Preliminary" [t250_spec.txt], and a Titan 130 oil-and-gas generator-set sheet redistributed by Global Power Supply [gps_titan130.txt, undated, probably pre-2015]. Both are **older than 2020**. Treat every Solar number here as "check the current data sheet before quoting".

### 1.2 The family in one picture
Solar is the leading supplier of small industrial gas turbines (roughly 5–40 MW). Its gensets are sold mainly to oil and gas, industry and, more recently, data centers. Per Solar's ratings table, the **Mars, Titan 250 and Titan 350 are offered only as two-shaft engines**. The smaller Taurus models and the Titan 130 are offered as single-shaft engines for power generation. (Solar Turbines, "Gas Turbine Ratings", https://www.solarturbines.com/en_US/products/turbine-ratings.html, undated web page (index only).)

- **Single-shaft:** the compressor, turbine and generator drive share one shaft. This suits constant-speed generator duty.
- **Two-shaft:** a free power turbine drives the load and can run at a different speed from the gas generator. This suits compressor drive. Solar uses the same engine for both markets.

All Solar gensets drive the generator through a gearbox: 1,500 rpm for 50 Hz, 1,800 rpm for 60 Hz. So each model is offered for **both 50 and 60 Hz** (Titan 130 sheet: "Epicyclic type, 1500 rpm (50 Hz) or 1800 rpm (60 Hz)", "Frequency: 50 or 60 Hz" [gps_titan130.txt]).

### 1.3 Ratings table (ISO, generator set, natural gas)

| Model | Output (kWe) | Heat rate (kJ/kWe-hr) | Efficiency | Pressure ratio | Shafts (genset) | Source |
|---|---|---|---|---|---|---|
| Taurus 60 | 5,670 | 11,430 (10,830 Btu) | 31.5% (calc.) | not found | single | Solar PG page (index only) |
| Taurus 65 | 6,500 | 10,945 (10,375 Btu) | 32.9% (calc.) | not found | single | Solar PG page (index only) |
| Taurus 70 | 8,180 (PG page) / 7,965 (oil and gas page) | 10,505 (9,955 Btu) | 34.3% (calc.) | 16.5:1 (14-stage compressor, 2009 mech-drive spec) | single | Solar PG pages (index only); Taurus 70 TPS via manualsonline (index only) |
| Mars 100 | 11,350 | 10,935 (10,365 Btu) | 32.9% (calc.) | not found | two-shaft only | Solar PG page (index only) |
| Titan 130 | 16,530 | 10,160 (9,630 Btu) | 35.4% (calc.) | 17.1:1, 14-stage | single | Solar PG page (index only); [gps_titan130.txt] for PR |
| Titan 250 | 23,100 | 9,260 (label unclear, see below) | ~38.9% (calc.); Solar says "40% shaft efficiency" | 24:1, 16-stage | two-shaft only | Solar PG page (index only); [t250_spec.txt]; [tmag_titan250.txt] |
| Titan 350 (34 MW rating) | 34,000 | 9,130 (8,655 Btu) | 39.4% (calc.); listed 39.3% | not found | two-shaft only | Solar PG page (index only) |
| Titan 350 (38 MW rating) | 38,000 | 8,965 (8,495 Btu) | 40.2% (calc. and DirectIndustry listing) | not found | two-shaft only | Solar PG page (index only); DirectIndustry listing (index only) |

Sources for the table: Solar Turbines product pages, solarturbines.com/en_US/products/power-generation-packages/[taurus-60, taurus-65, taurus-70, mars-100, titan-130, titan-250, titan-350-34mw, titan-350-38mw].html, undated, viewed via search index November 2026.

**Flags on the table**
- **Taurus 70 output conflict.** Solar's power-generation page lists 8,180 kWe and its oil-and-gas page lists 7,965 kWe at the same heat rate. This is probably a different package or generator, but it is unconfirmed.
- **Titan 250 heat-rate units are muddled.** Third-party listings print "8,775 Btu/hp-hr" next to 9,260 kJ/kW-hr. 9,260 kJ/kWh is about 8,777 Btu/kWh, so the "hp-hr" label is almost certainly a typo. The 2008 preliminary spec lists "9000 kJ/kW-hr (6360 Btu/kW-hr)". 6,360 Btu is per *hp*-hr (a shaft figure, about 9,000 kJ/kWh), so that document mislabels it too. Use 23.1 MW and about 39% for the genset, and flag it as "check data sheet".
- **Titan 130 older rating.** An older Solar oil-and-gas genset sheet rates the Titan 130 at 15,000 kWe and 10,230 kJ/kWe-hr [gps_titan130.txt]. The current rating is 16,530 kWe, so expect to see both in used-equipment listings. Ask which build and rating the unit has.
- **Titan 350 ratings.** The power-generation pages show 34 MW and 38 MW ratings. The ratings table and mechanical-drive pages show 35 MW and 39 MW (shaft power). These are different measurements, not different machines: shaft MW is higher than generator-terminal MWe.
- **Mars 100 pressure ratio** and **Titan 350 pressure ratio and stage count:** not found in any accessible source. Gap.

### 1.4 Titan 250 architecture (best-documented Solar model)
- Two-shaft engine: a 16-stage axial compressor (24:1 pressure ratio), a lean-premix dry low emissions combustor or a conventional one, a 2-stage gas-producer turbine at a firing temperature of 1,204 °C, and a 3-stage power turbine with all-shrouded blades. (Turbomachinery Magazine, "Titan 250", https://www.turbomachinerymag.com/view/titan-250, 1 July 2014 [tmag_titan250.txt]. **Pre-2020.**)
- The launch unit started in 2009, driving a compressor at a gas transmission site in Tennessee. The article quotes "30,000 horsepower (22.3 MW) of shaft output at 40% efficiency". The cycle and mechanical design are "similar to that of the 15 MW Titan 130". (Same source.)
- The 2008 spec sheet confirms 16 compressor stages, a 24:1 compression ratio, a 2-stage gas producer and a 3-stage power turbine. (Solar Turbines, Titan 250 Turbomachinery Package Specification, TPS250GS/908 Preliminary, ©2008 [t250_spec.txt]. **Pre-2020, preliminary.**)
- Solar's page claims the Titan 250 gives "50 percent more power in the same footprint as the Titan 130". (Solar Titan 250 page, index only. **Marketing claim.**)

### 1.5 Titan 130 architecture
- Single-shaft industrial engine (genset version) with a 14-stage axial compressor (17.1:1, 49.8 kg/s inlet air) and a single annular combustor. The conventional combustor has 21 fuel injectors; the SoLoNOx lean-premixed dry low emissions combustor has 14. The power turbine is a 3-stage axial unit (max 11,220 rpm). The generator is driven through an epicyclic gearbox. Fuels: natural gas or dual fuel (gas and distillate). (Global Power Supply / Solar Turbines, "Titan 130 Gas Turbine Generator Set, Oil & Gas Applications", undated [gps_titan130.txt]. **Probably pre-2020.**)

### 1.6 SoLoNOx (Solar's DLE)
- SoLoNOx is Solar's name for dry, lean-premixed low-emissions combustion: what other OEMs call DLE or DLN. Solar's pages list SoLoNOx options at **9, 15 and 25 ppm NOx on natural gas** for the Titan 250 and Titan 350 (Solar product pages, index only). Which ppm level a unit was built for matters for permits (see emissions video B-series).
- Our existing note B_emissions.md already records that Solar gensets have minimum continuous loads of about half of rating for emissions compliance (e.g. Titan 130: 7.7 of 14.8 MW).

### 1.7 Applications and data-center relevance
- The Titan 350 was **introduced in 2022** (Solar mechanical-drive page, index only). It is the newest and largest Solar engine and appears on the priority list.
- **Data-center orders (dated, trade press):**
  - Stella Power Company (an IPP backed by Arroyo Investors) ordered a "large quantity" of PGM130 packages (Titan 130 based). Each is quoted at "over 16 megawatts" ISO, reaching full load in "approximately 90 seconds", for onsite power at data centers. (Business Wire, "Stella Power Company Secures Major Turbine Order from Caterpillar's Solar Turbines…", https://www.businesswire.com/news/home/20260804219412/en/, 4 August 2026, index only; the 90 s claim is a **marketing claim**.)
  - A behind-the-meter tracker lists Titan 350s at 38 MW each, 48 units across 4 plants, and the Titan 250 at Williams' Project Aquila for Meta's Utah campus, expected online 2027. (Cleanview, "Behind the meter tracker", https://cleanview.co/products/behind-the-meter-tracker, undated, index only. **Third-party tracker; unverified.**)
- Typical uses: oil and gas field power, offshore platforms and FPSOs, industrial CHP, and now multi-unit data-center plants. Solar markets a "Data Center Power" line (Solar site, index only).

---

## 2. Siemens / Omterra industrial turbines: SGT-400, SGT-600, SGT-700 (now OGT-400/600/700)

All three are **twin-shaft** engines. A gas generator (compressor plus compressor turbine) feeds a separate free power turbine. Siemens uses the same core for generator and mechanical-drive service. All three are offered for **50/60 Hz** through a gearbox, because the power turbine runs far faster than generator speed. All three are made in Europe (SGT-600 and SGT-700 trace back to the ABB GT10 lineage in Finspång, Sweden; see A_fundamentals.md, where the GT10 → SGT-600 naming history is noted).

Primary source for this section: Omterra product pages for the OGT-400, OGT-600 and OGT-700, ©2026, downloaded November 2026 (https://www.siemens-energy.com/global/en/home/products-services/product/sgt-400.html, …/sgt-600.html, …/sgt-700.html) [se_sgt400.txt, se_sgt600.txt, se_sgt700.txt; tables in se_sgt*_tables.txt]. **All figures are labelled gross.**

### 2.1 SGT-400 (OGT-400): 13–15 MW
- **Ratings (power generation, gross, ISO):**
  - 13 MW version: 12.9 MW, 35.0%, heat rate 10,294 kJ/kWh, pressure ratio 17.1:1, exhaust 40.0 kg/s at 555 °C.
  - 15 MW version: 14.3 MW, 35.6%, 10,103 kJ/kWh, pressure ratio 19.5:1, exhaust 44.5 kg/s at 529 °C.
  - NOx below 10 ppmvd on both.
- **Architecture:** a two-bearing gas generator rotor with an 11-stage transonic axial compressor and a 2-stage overhung compressor turbine, plus a 2-stage overhung free power turbine. Output speed is up to 10,000 rpm (12,075 rpm for an 11 MW configuration). The combustor is can-annular: six reverse-flow tubular chambers, each with its own igniter.
- **DLE:** a single-stage lean-premix DLE combustor. NOx is 15 ppmvd or lower (at 15% O2) down to 30% load in the DLE description, and below 10 ppmvd in the rating table. It is true dual-fuel DLE with automatic changeover at any load.
- **H2:** up to 30 vol% with DLE burners, or 65% with diffusion burners (unabated NOx).
- **Package (power generation):** 14.0 × 3.1 × 4.3 m, about 84 t.
- **Fleet:** "Units sold 507" and "more than 500 units … over 12.7 million hours". The same page also shows "Total operating hours > 165K" and "Total starts > 118K" in a key-facts box. These conflict. The 165K is probably the fleet leader's hours, mislabelled. **Flag: inconsistent page.** The FAQ on the same page calls it a "10–15 MW" engine.
- Mechanical-drive rating is 13.4 / 14.9 MW at 36.4% / 37.0%. Shaft figures are higher than electrical; don't mix the two.

### 2.2 SGT-600 (OGT-600): 25 MW class
- **Rating (power generation, gross, ISO):** 24.5 MW, 33.6%, 10,720 kJ/kWh, pressure ratio 14.0:1, power turbine speed 7,700 rpm, exhaust 81.3 kg/s at 543 °C, NOx 9 ppmvd or lower. Fuel: natural gas or dual fuel.
- **Architecture:** a 10-stage transonic compressor with variable guide vanes and a 2-stage uncooled free power turbine. The power turbine can run at 50–105% speed (a mechanical-drive feature).
- **DLE:** "third-generation" dual-fuel DLE. NOx and CO below 9 vppm, turndown to 50% load, the same DLE system for gas and liquid. **Conflict with older source:** our note A_fundamentals.md cites the SGT-600 DLE (EV cone burners, 18 burners) as below 25 ppmv over 50–100% load, from an older handbook. The difference is a generation change (older units vs current third-gen DLE). **For a used SGT-600, ask which DLE generation is fitted.**
- **Fuel flexibility:** H2 up to 75% in one place on the page and up to 60% in another. **Flag: inconsistent.** It handles up to 40% nitrogen and needs a low gas supply pressure of 24.5 bar(a).
- **Combined cycle:** 1x1 36.5 MW at 50.7%; 2x1 74.2 MW at 51.6%. The table says *gross*; the body text calls the 51.6% "net". **Flag.**
- **Maintenance claim:** "only 14 scheduled maintenance days over a 17-year service cycle". **Marketing claim.**
- **Package (power generation):** 18.8 × 4.6 × 4.0 m, about 152 t.
- **Fleet:** 363 units sold, more than 14 million operating hours, 96.2% average availability, 99.8% reliability.

### 2.3 SGT-700 (OGT-700): 33–35 MW
- **Derived from the SGT-600**, with higher output and efficiency.
- **Ratings (power generation, gross, ISO):**
  - 35 MW rating: 35.2 MW, 38.0%, 9,466 kJ/kWh, pressure ratio 20.4:1, exhaust 98.7 kg/s at 531 °C.
  - 33 MW rating: 32.6 MW, 36.8%, 9,778 kJ/kWh, pressure ratio 19.7:1.
  - Power turbine 6,500 rpm. NOx 15 ppmvd or lower.
- **Architecture:** an 11-stage transonic axial compressor with variable guide vanes and a 2-stage uncooled free power turbine at 50–105% speed.
- **DLE:** third-generation dual-fuel DLE. NOx below 15 vppm, CO below 20 vppm, 50% turndown. H2 up to 55%.
- **Combined cycle (gross):** 1x1 49.8 MW at 54.5% (35 MW rating) or 46.8 MW at 53.6%; 2x1 100 MW at 54.7% or 92.6 MW at 53.7%. The body text says "2x1 … 91.6 MW at a net plant efficiency of 53.1%". That is a third, net, figure. **Flag: three different CC figures on one page.**
- **Package (power generation):** 18.8 × 4.6 × 4.0 m (same footprint as the SGT-600), about 170 t.
- **Fleet:** 165 units sold, more than 6.2 million equivalent operating hours, fleet leader above 162,000 h; 98.3% average availability, 99.8% reliability.
- Mechanical-drive rating is 36.2 / 33.5 MW (shaft) at 39.0% / 37.8%.

**What the three share (useful for a video):** twin-shaft, can-annular (SGT-400) or annular (600/700) DLE, high exhaust temperature (529–555 °C) that suits CHP and combined cycle, and modular packages that allow on-site or off-site maintenance. The SGT-700 and SGT-600 share the same package length, which helps when comparing offers.

---

## 3. GE LM2500 family: LM2500, LM2500+, LM2500+G4, LM2500XPRESS, TM2500

Our notes D_products.md §2.3 and G_products_supplement.md §2.3 already hold the current GE package ratings (LM2500 GT 23.8/24.8 MW at 50/60 Hz; LM2500+G4 34.5/37.1 MW; TM2500 SAC and DLE tables; LM2500XPRESS+G5 DLE 36.3/36.8 MW at 39.0/39.5% net). This section adds **history, layout and generation differences**.

### 3.1 Spool layout
- The LM2500 is a marine and industrial derivative of the GE **CF6** aircraft engine. It has a **single-spool gas generator** (one compressor driven by one high-pressure turbine) plus a **separate free power turbine**. In practice that is a "two-shaft" engine, like the Siemens twin-shafts above. (Wikipedia, "General Electric LM2500", https://en.wikipedia.org/wiki/General_Electric_LM2500, accessed November 2026 [wiki_lm2500.txt]. **Secondary source**, consistent with GE.)
- Base LM2500 details, from GE's own 2006 backgrounder:
  - Compressor: 16 stages, with variable inlet guide vanes and variable stators on the first six stages.
  - Combustor: fully annular, straight-through flow, 30 fuel nozzles.
  - High-pressure turbine: 2 stages.
  - Power turbine: 6 stages, "low speed, low stress", "aerodynamically coupled to the gas generator" (no mechanical link, just gas flow).

  (GE Aerospace press release, "The Technological Evolution of a Popular Aeroderivative Gas Turbine", https://www.geaerospace.com/news/press-releases/marine-industrial-engines/technological-evolution-popular-aeroderivative-gas-turbine, 11 May 2006 [gea_lm2500_evolution.txt]. **Pre-2020.**)
- Power turbine speed is 3,600 rpm on the marine data sheets (Wikipedia spec table, citing GE marine data sheets). That allows a direct drive to a 2-pole 60 Hz generator without a gearbox. *Standard industry practice, not confirmed in a downloaded GE document:* 50 Hz LM2500 gensets use a 3,000 rpm power turbine configuration. GE's 2017 catalog lists separate 50 and 60 Hz ratings (D_products.md).

### 3.2 Generations and what changed

| Generation | Year | What changed | Shaft output (marine/mech, ISO) | Source |
|---|---|---|---|---|
| LM2500 (base) | First marine use 1969 | CF6-derived, 16-stage compressor | 27,500 shp at the start | GE 2006 [gea_lm2500_evolution.txt] |
| LM2500 uprate | 1983 | +3% power, better heat rate, hotter exhaust | 29,500 shp | GE 2006 |
| LM2500 uprate | Early 1990s | ~+3% from exhaust diffuser/collector aero | — | GE 2006 |
| Current base LM2500 | — | — | 33,600 shp (25.1 MW), 37% | Wikipedia (GE data sheets) |
| LM2500+ | Development from 1995; first unit 1998 (Dordrecht cogeneration plant, Netherlands) | Adds a "zero stage" (wide-chord blisk) at the front, so 17 stages: more airflow and pressure ratio. "25% to 30% more power", SC efficiency "in excess of 39%" | 40,500 shp (30.2 MW), 39% | GE 2006; Wikipedia |
| LM2500+G4 | Introduced November 2005 (Wikipedia) | +6% airflow over the LM2500+, redesigned inlet guide vanes, re-staggered stage-0 blisk, longer-life compressor, redesigned stage-2 HPT rotor | 47,370 shp (35.3 MW), 39.3% | GE 2006; Wikipedia |
| LM2500XPRESS | Launched about 2019–2020; first order RWE Biblis, December 2020 | Not a new engine: a modular *package* around the LM2500+G4 (now G4/G5 DLE). 95% factory assembled in 10 modules | ~34–37 MW, ~39–40% | GE press release 2020; GE Vernova web page 2026 |

- Generator-set (electrical) equivalents, per Wikipedia: base LM2500 about 24 MW at 36%; LM2500+ about 29 MW at 38% (60 Hz). Our 2017-catalog figures in D_products.md (LM2500 23.8/24.8 MW at 33.9/35.1%; G4 34.5/37.1 MW at 35.3/37.2%) are GE gross gas-turbine figures. **Don't mix the shp figures (shaft power) with the MW figures (electrical output).**
- **Pressure ratio:** D_products.md gives 19:1 for the LM2500 and about 24.6 for the LM2500+G4 (2017 GE catalog).
- **Fleet claims:** GE Vernova's 2026 page says "~140 million operating hours" for the LM2500 family. The LM2500+ had 200 units operating by 2006 (170 industrial, 30 marine) (GE 2006). **Marketing context:** GE claims "several times the operating experience of its competitors combined".

### 3.3 LM2500XPRESS (modular package)
- GE Vernova's product page headline: "~37 MW SC output, ~40% SC efficiency, 5 min. start time, <30 days installation, up to 75% H2 capability". (GE Vernova, "LM2500 & LM2500XPRESS Gas Turbines", https://www.gevernova.com/gas-power/products/gas-turbines/lm2500, ©2026 [gev_lm2500.txt].)
- Package: 10 "simplified modules", 95% factory assembly, **27 electrical interconnects vs 130+ for a traditional plant** (about 80% fewer). Systems are flushed at the factory. (Same page.)
- **Installation time conflicts, all from GE:**
  - "<30 days" and "as few as 30 days" on the product page.
  - "producing power in as little as two weeks" on the same page.
  - "as few as 13 days" (ge.com page, index only).
  - Taiwan Power's 180 MW XPRESS plant took about 10 months as a full project (index only).

  **All are marketing claims under ideal conditions.** For a deal, talk about project schedules, not these numbers.
- **H2 conflict:** "up to 75% H2" on the product page vs 35% for the DLE package in the fact sheets recorded in G_products_supplement.md. 75% applies to SAC combustors with package changes. **Flag.**
- **DLE claim:** GE says it is "the only provider of aeroderivative gas turbine technology with a dual fuel dry low emissions capability, which meets 15ppm NOx when operating on gas fuel" (GE Vernova page). **Marketing claim.** Siemens' SGT-A35 and Mitsubishi's FT8/FT4000 use water injection, but check before repeating "only".
- **First plant:** RWE ordered 11 LM2500XPRESS units, about 300 MW of grid reserve, at Biblis, Germany. GE called it the "world's first LM2500XPRESS". It is offered for 50 and 60 Hz, simple and combined cycle. (GE press release, "GE Debuts World's First LM2500XPRESS Power Plant for RWE's Grid Stability Power Plant in Biblis, Germany", https://www.ge.com/news/press-releases/ge-debuts-worlds-first-lm2500xpress-power-plant-for-rwes-grid-stability-power-plant, 3 December 2020 [ge_rwe_xpress.txt].)
- A 2022 GE release quoted up to 39.5% simple-cycle and 54.4% combined-cycle efficiency (index only).

### 3.4 TM2500 generations
- **TM2500 → TM2500+ (2008):** GE announced the TM2500+ at POWER-GEN 2008:
  - "30 percent increase in power from a footprint 75 percent smaller than its predecessor".
  - LM2500-family engine with a Brush 170ER generator, "up to 34 megawatts".
  - Full power in under 10 minutes, 50 or 60 Hz, natural gas or distillate.
  - Water injection to 25 ppm NOx, 88 dBA average noise.
  - **Packaged on a two-trailer system** (the earlier TM2500 used more trailers), about 150 m² (1,600 ft²).

  (GE Energy press release, "GE Energy Launches New Upgrade to Its Mobile Power Unit", https://www.ge.com/news/press-releases/ge-energy-launches-new-upgrade-its-mobile-power-unit, 2 December 2008 [ge_tm2500_upgrade.txt]. **Pre-2020.**)
  - **Flag:** the same release claims "41.1 percent efficiency". That is inconsistent with every other TM2500 figure (35–37% SAC; about 39–40% for the 2025 DLE). Treat it as an error or a non-ISO basis. **Don't use it.**
- **"Gen 8" naming:** the only source using "TM2500 GEN8" is rental-fleet operator **APR Energy**. Its brochure calls the GEN8 "the latest generation of the TM2500 line", "up to 35 MW", natural gas, LPG and diesel, dual frequency (50/60 Hz), and full capacity in under 10 minutes (French version). (APR Energy, "TM2500 GEN8 Mobile Gas Turbine" brochure, https://www.aprenergy.com/wp-content/uploads/2025/09/TM2500TM-GEN8-Mobile-Gas-Turbine-1.pdf, upload path dated 2025-09 (index only; download failed); French version uploaded 2018-11.)
- **No GE document found that defines "Gen 4", "Gen 6" or "Gen 8".** These appear to be fleet or market shorthand, not official GE model names. **Gap:** a seller saying "Gen 8" should be asked for the engine model (LM2500 base, LM2500+ or LM2500+G4), the generator model, the combustor (SAC or DLE), the trailer count and the build year.
- Today GE sells the TM2500 in SAC and DLE (LM2500+G4) versions on two trailers; full ratings are in G_products_supplement.md §2.3. Wikipedia's figure of "installed and commissioned in 11 days" is unsourced to a current GE document.

---

## 4. Mitsubishi: FT8, FT4000 (aeroderivative) and H-25 (industrial heavy-duty)

### 4.1 Corporate background
- The FT8 was developed in the 1980s by Pratt & Whitney as a derivative of the **JT8D** airliner engine, launched in 1991. The FT4000 uses a gas generator derived from the **PW4000** (stated as more than 90% common). MHI bought Pratt & Whitney Power Systems in May 2013 and renamed it PW Power Systems. It became **Mitsubishi Power Aero LLC** in April 2021. (Mitsubishi Power Aero, company history, https://power.mhi.com/group/aero/company/history, undated, index only.)

### 4.2 FT8 MOBILEPAC (trailer-mounted, about 30 MW)
- **Rating (ISO base):** 60 Hz 30,941 kW at 36.7% (9,825 kJ/kWh); 50 Hz 28,528 kW at 34.7% (10,376 kJ/kWh). It is **dual frequency**: one unit can run at 50 or 60 Hz. Exhaust flow 92 kg/s.
- **Layout:** cannular combustor and a free power turbine running at generator speed (3,000/3,600 rpm), so **no reduction gear**. Hydraulic start, no turning gear needed.
- **NOx control: water injection** (not DLE).
- **Start:** 10 minutes, cold start to full power.
- **Package:** two trailers (power and control), in-line or parallel; footprint 80 × 54 ft in parallel. Air-transportable.
- **History:** launched 2004, over 150 units delivered (Algeria 54 units 2013–2015; Mexico 10 units 2022–2024).

(Mitsubishi Power Aero, "FT8 MOBILEPAC Gas Turbine Package", https://power.mhi.com/regions/amer/products/aero-derivative-gas-turbine/ft8-mobilepac, undated web page, downloaded November 2026 [mhi_ft8mp.txt].)
- The FT8 SWIFTPAC is the fixed (non-trailer) FT8 package, in single or twin-engine form. Its spec table did not extract from the downloaded page. **Gap.**
- O&M note from our E_om_outages.md: FT8 users say the fixed 25,000-hour hot-section interval is outdated for cyclic plants.

### 4.3 FT4000 SWIFTPAC (70 / 140 MW)
- **SWIFTPAC 70 (one engine):** 60 Hz 71,928 kW at 41.5% (8,686 kJ/kWh); 50 Hz 70,154 kW at 40.4%.
- **SWIFTPAC 140 (two engines, one generator):** 60 Hz 144,243 kW at 41.6%; 50 Hz 140,500 kW at 40.5%. Mitsubishi calls it the "most powerful aero-derivative package available in its class".
- **Basis flag:** the 140 MW arrangement is stated "with water injection, inlet air cooling". NOx control is water injection. Annular combustor, free power turbine at 3,000/3,600 rpm, no reduction gear.
- **Start:** 10 minutes, cold to full power.
- **Twin layout:** two gas generators drive one double-ended generator. Mitsubishi says this lowers cost and area per MW, and recommends a separate HRSG and SCR for each engine.

(Mitsubishi Power, "FT4000 SWIFTPAC", https://power.mhi.com/products/aerogasturbines/lineup/ft4000sp, undated, downloaded November 2026 [mhi_ft4000sp.txt].)
- First US contract: a 120 MW simple-cycle FT4000 unit in August 2013 (MHI history page, index only).

### 4.4 H-25 (industrial heavy-duty, about 41 MW)
- **Rating (ISO base, simple cycle):** 41.0 MW, 36.2% LHV, 9,949 kJ/kWh. Exhaust 114 kg/s at 569 °C (hot exhaust suits CHP and CC).
- **Emissions:** NOx 15 ppm, CO 9 ppm (at 15% O2).
- **Flexibility:** turndown 50%, ramp 3.4 MW/min, start 22 minutes (simple cycle). Much slower than an aero: the 22-minute start compares with 10 minutes for the FT8/FT4000 and 5 minutes for the LM2500XPRESS.
- **Architecture:** a **single rotor** (single-shaft), 17-stage compressor, 10 combustion cans, 3 turbine stages, cold-end drive, rated speed **7,280 rpm**. So it drives the generator through a gearbox, which is how it serves both 50 and 60 Hz.
- **Combined cycle:** 1-on-1 60.1 MW at 54.0%; 2-on-1 121.4 MW at 54.5%; CC start 55 minutes.
- **Fleet:** over 12.5 million commercial operating hours (as of January 2025).
- **Fuels:** natural gas, off-gas, light oil, kerosene, bio-ethanol.

(Mitsubishi Power, "H-25 Series", https://power.mhi.com/products/gasturbines/lineup/h25, undated, downloaded November 2026 [mhi_h25.txt].)
- The H-25 comes from the Hitachi line (MHI and Hitachi merged their thermal businesses in 2014). Mitsubishi's Americas page rounds it to "40 MW class". An older Hitachi brochure shows an earlier H-25 at about 29.9 MW, and a Turbomachinery article mentions an uprate to 42 MW (both index only). **Older listings may be a much smaller H-25 build: check the rating plate.**
- Note: MHI is a Japanese OEM, so it fits your "no Chinese-made equipment" rule. Confirm the packaging location on any specific unit.

---

## 5. Large gas engines (reciprocating): Wärtsilä 34SG and 50SG, Bergen B36:45, INNIO Jenbacher J620 and J920

Gas engines are the main alternative to small turbines for 5–20 MW blocks. Their selling points are higher simple-cycle efficiency (about 45–50% vs 33–40% for small turbines), no output loss in heat up to a point, very fast starts, and no penalty for starting often. Plants are built from many identical units.

### 5.1 Wärtsilä 34SG (Finland)
- **Type:** four-stroke, spark-ignited, lean-burn gas engine; 340 mm bore, 400 mm stroke. Speed 750 rpm (50 Hz) or 720 rpm (60 Hz): the generator is direct-coupled at engine speed. It is based on the Wärtsilä 32 engine, "with a track record from the mid-1990s". More than 1,000 generating sets delivered.
- **Ratings (generator terminals, 25 °C air, 5% tolerance):**

| Version | 50 Hz | 60 Hz | Heat rate (kJ/kWh) |
|---|---|---|---|
| 20V34SG | 9,795 kW at 48.9% | 9,388 kW at 48.8% | 7,363 / 7,374 |
| 16V34SG | 7,830 kW at 48.9% | 7,491 kW at 48.7% | 7,367 / 7,396 |
| 12V34SG | 5,840 kW at 48.0% | 5,580 kW at 47.8% | 7,501 / 7,538 |

- **Start and flexibility:**
  - Connected to the grid in 30 seconds.
  - Full load in under 5 minutes (regular start) or under 2 minutes (fast start).
  - Stop in 1 minute; hot ramp rate above 100% load per minute.
  - Minimum load 10% per unit and 1% per plant, because units can be switched off one by one.
  - "No start cost, limitations nor degradation in number of starts" (**OEM claim**).

  (Wärtsilä, "Wärtsilä 34SG gas engine", https://www.wartsila.com/energy/solutions/engine-power-plants/wartsila-34sg-gas-engine, undated, downloaded November 2026 [w34sg.txt].)
- **34SG Balancer (power-optimised version):**
  - 20V only: 10,777 kW (50 Hz) or 10,368 kW (60 Hz) at 47.6/47.5%; heat rate 7,560 kJ/kWh.
  - Same start figures.
  - Transport size of the 20V genset: 13.1 × 3.35 × 4.6 m, 136 t dry.
  - The Balancer trades about 1.3 points of efficiency for about 10% more output.
  - NOx basis 90 ppm at 15% O2. In the US this generally means an SCR is needed (see B-series videos).

  (Wärtsilä, "Wärtsilä 34SG Balancer" product leaflet, https://www.wartsila.com/docs/default-source/power-plants-documents/downloads/product-leaflets/w34sg-balancer-leaflet.pdf, 04/2022 [w34sg_bal_leaflet.txt].)
- **Typical plants (dated reference list, 2001–2015 deliveries):**
  - STEC Pearsall, Texas: 24 × 20V34SG, 203 MW, 2009, peaking and grid stability.
  - Plains End I & II, Colorado: 20 × 18V34SG + 14 × 20V34SG, 231 MW, 2001 and 2006.
  - Barrick Goldstrike, Nevada: 14 × 20V34SG, 116 MW, 2005.
  - Arun, Indonesia: 19 × 20V34SG, 184 MW.

  (Wärtsilä gas power plant brochure, hosted in an EPA Region 6 permit record, https://archive.epa.gov/region6/6pd/air/pd-r/ghg/web/pdf/stec-redgate-wartsila-power-plant.pdf, undated, about 2015 [epa_redgate_wartsila.txt]. **Pre-2020.**)
  - McArthur River Mine, Australia: 6 × 20V34SG, 53 MW (Wärtsilä 34SG page, 2026).
- **Upgrade note:** Wärtsilä sells a 34SG performance upgrade, "up to 20%" output within alternator limits and up to 1% efficiency (2016 leaflet, index only). Older 34SGs may therefore be rated differently from the table.

### 5.2 Wärtsilä 50SG
- **Type:** four-stroke spark-ignited gas engine, 18V only; 500 mm bore, 580 mm stroke; 500 rpm (50 Hz) or 514 rpm (60 Hz).
- **Rating:** 18,434 kW (50 Hz) at 50.2%, or 18,875 kW (60 Hz) at 50.0%; heat rate 7,165 / 7,207 kJ/kWh.
- **Start:** same as the 34SG (grid in 30 s; full load under 5 min regular, under 2 min fast; ramp above 100%/min; minimum load 10% per unit, 1% per plant).
- **Transport size:** 18.7 × 5.5 × 6.3 m, 377 t dry: almost three times the weight of a 20V34SG for about twice the output. Heavy-haul logistics matter.
- **Installed base:** "more than 4,000 MW installed" (05/2022). NOx basis 90 ppm.

(Wärtsilä, "Wärtsilä 50SG" leaflet, https://wartsila.com/docs/default-source/power-plants-documents/downloads/product-leaflets/w50sg_leaflet.pdf, 05/2022 [w50sg_leaflet.txt]; same figures on the 2026 product page [w50sg.txt].)
- **Older figures:** a POWER magazine article on the 50SG launch cited 18.8 MW (50 Hz) and 19.2 MW (60 Hz) at "better than 48%" (index only, **pre-2020**). These differ from current data, so use the 2022 leaflet.

### 5.3 Bergen B36:45 (Norway)
- **Ownership:** Bergen Engines was sold by Rolls-Royce to **Langley Holdings** (UK). The deal completed on 31 December 2021 (reported 4 January 2022); Rolls-Royce gave an enterprise value of €63 million. An earlier sale to a Russian buyer was blocked by Norway. (Rolls-Royce press release, "Rolls-Royce completes sale of Bergen Engines", https://www.rolls-royce.com/media/press-releases/2022/04-01-2022-rr-completes-sale-of-bergen-engines.aspx, 4 January 2022, index only.) Langley also owns Piller (UPS) and Marelli Motori (alternators), which is why Bergen data-center offers bundle all three.
- **Launch:** Rolls-Royce introduced the B36:45 gas series for power generation to the US at POWER-GEN in November 2018, with a range of 3.5–12 MW, "up to 50 per cent efficiency", and "total efficiency … over 95%" in CHP. It replaced the B35:40 (3.9–9.6 MW) with about 20% more output. (Rolls-Royce press release, "Rolls-Royce to showcase new B36:45 Gas Engine Series for Power Generation at PowerGen International", https://www.rolls-royce.com/media/press-releases/2018/29-11-2018-rr-to-showcase-new-b36-45-gas-engine-series-for-power-generation.aspx, 29 November 2018 [rr_b3645_2018.txt]. **Pre-2020; "up to 50%" is a family-level maximum, i.e. a marketing claim.**)
- **Per-unit size:** about 600 kW per cylinder; the 12-cylinder vee is about 7,200 kW (Rolls-Royce archived genset page, index only). A Bergen 2022 booklet lists the 20-cylinder gas genset at 11,340 kWe (720 rpm, 60 Hz) and 11,830 kWe (750 rpm, 50 Hz) (index only; the download failed).
- **Data-center orders (2026, dated trade press):**
  - Liberty Energy: 45 × B36:45V20 AG1 gensets, each 11.2 MWe, over 500 MW total, island-mode capable, integrated with Piller's SHIELD system. (Powertrain International, "Bergen and Liberty Energy to Support Large-Scale Data Center", https://www.powertraininternationalweb.com/powergen/bergen-liberty-energy-data-centers-us/, 14 May 2026 [pti_bergen_liberty.txt].)
  - Crusoe: an "approximately 750 MW" US agreement that specifies B36:45V20AG2 gensets at 12.5 MWe (Piller news page, index only). **Flag:** one snippet mentions 27 units, which would be only about 340 MW, so the unit count or scope is unclear.
  - A 400 MW East Coast AI data-center plant using 36 × 11.2 MW Bergen engines (Piller news page, index only).
- **Gaps:** I found no current Bergen datasheet giving the B36:45 heat rate, start time or footprint. Ask the seller for the datasheet. Two V20 ratings exist (AG1 at 11.2 MWe, AG2 at 12.5 MWe), so the variant matters.

### 5.4 INNIO Jenbacher J620 (Type 6, about 3.3–3.5 MW, Austria)
- **Type:** V20, 1,500 rpm. At 50 Hz the generator is direct-coupled; at 60 Hz the engine runs at 1,500 rpm with a gearbox (Type 6 sheet). Pre-combustion chamber ignition. Up to 60,000 operating hours before the first major overhaul.
- **Ratings (natural gas, generator terminals, +5% tolerance):**
  - 50 Hz: up to 3,509 kW at 45.8% (best version); standard 3,349 kW at 44.8% (heat rate 8,036 kJ/kWh; thermal 3,396 kW; total 90.3% in CHP).
  - 60 Hz: up to 3,485 kW at 45.5%.
  - "J620 Fast Start": 3,114 kW on the overview line but 3,043 kW in the table, at 43.3%. **Flag: inconsistent on the same page.**
- **Size and weight:** genset 9.5 × 2.2 × 3.0 m, about 37 t (50 Hz). A plant of 20 MW needs about six J620s vs two J920s or one Titan 250.

(Jenbacher, "J620", https://jenbacher.com/en/gas-engines/type-6/j620, ©2026, downloaded [jen_j620.txt]; INNIO Jenbacher Type 6 sheet hosted by SEDA Malaysia, https://www.seda.gov.my/wp-content/uploads/2026/04/Type-6-J612-J616-620-624.pdf, uploaded April 2026 [jen_type6_seda.txt].)
- Typical plant: Mamuda Foods, Nigeria, 3 × J612 + 7 × J620 = 29.5 MW, on trucked LNG, commissioned 2020–2023 (Type 6 sheet).

### 5.5 INNIO Jenbacher J920 FleXtra (Type 9, about 10 MW)
- **Type:** 20-cylinder, 1,000 rpm (50 Hz), 2-stage turbocharging. Built as three modules: engine, generator and turbocharger.
- **Ratings:**
  - 50 Hz: 10,606 kW, electrical efficiency up to 48.7%.
  - 60 Hz: 9,542 kW.
  - Thermal output 10,300 kW; total efficiency about 94% in the CHP+ version.

  (Jenbacher, "Jenbacher Type 9: J920 FleXtra", https://www.jenbacher.com/en/gas-engines/type-9, ©2026 [jen_type9.txt].)
- **2020 brochure figures (CHP+ version, 50 Hz):** 10,400 kW at 48.7% (7,393 kJ/kWh); module sizes engine 8.4 × 3.0 × 3.5 m / 91 t, generator 4.0 × 3.0 × 3.2 m / 45 t, turbocharger module 3.2 × 3.8 × 5.8 m / 30 t. (INNIO, "J920 FleXtra" brochure, https://innio.com/images/medias/files/170/innio_j920_flextra_broschuere_update_2020_en_screen_ijb-120012-en.pdf, 2020 [jen_j920.txt].)
- **Start time conflict:** the 2020 brochure says a "5-minute engine start-up time"; the 2026 web page says "10.6 MW … from the start in 2 minutes, depending on site conditions". This is probably a later fast-start improvement. **Use "2–5 minutes, depending on version"** and flag it.
- A separate INNIO PowerPack brochure gives 10,380 kWel at 49.1% (50 Hz) and 9,340 kWel at 49.9% (60 Hz) (index only; different rating basis). **Flag: 48.7% is the headline; higher numbers exist on other bases.**
- **60 Hz penalty:** the J920 loses about 10% output at 60 Hz (9.5 vs 10.6 MW). By contrast, the Wärtsilä 50SG *gains* slightly at 60 Hz. Worth one line in a video.

### 5.6 Gas engines vs small turbines: summary figures

| Unit | MW per unit (60 Hz) | Efficiency | Start to full load | Ship weight (main genset) |
|---|---|---|---|---|
| Jenbacher J620 | ~3.3–3.5 | 44.8–45.8% (50 Hz) | not stated (Fast Start version exists) | ~37 t |
| Wärtsilä 20V34SG | 9.4 | 48.8% | <2 min fast / <5 min regular | ~136 t (Balancer 20V) |
| Jenbacher J920 | 9.5 | up to 48.7% | 2–5 min (conflict) | 91 t engine + 45 t generator + 30 t turbocharger |
| Bergen B36:45V20 | 11.2–12.5 | "up to 50%" (family claim) | not found | not found |
| Wärtsilä 18V50SG | 18.9 | 50.0% | <2 min fast / <5 min regular | ~377 t |
| *For comparison:* Solar Titan 130 | 16.5 | ~35% (calc.) | "~90 s" claim (Stella release) | — |
| *For comparison:* Siemens SGT-700 | 32.6–35.2 (gross) | 36.8–38.0% | — | ~170 t package |

---

## 6. Conflicts, uncertainty and old sources (consolidated)
1. **Solar figures are index-only.** solarturbines.com blocked downloads. All Solar ratings need checking against current data sheets before going on screen. Solar's two downloadable documents are from 2008 and about 2010–2015.
2. **Titan 250 heat-rate unit labels** are wrong in several places (hp-hr vs kW-hr). Use 23.1 MW and about 39%.
3. **Taurus 70:** 8,180 vs 7,965 kWe on two Solar pages.
4. **Titan 130:** the older 15,000 kWe rating vs the current 16,530 kWe.
5. **Titan 350:** 34/38 MW (genset, MWe) vs 35/39 MW (shaft). Not two different machines.
6. **Omterra pages contain internal inconsistencies:**
   - SGT-400 fleet hours (165K vs 12.7 million).
   - SGT-600 H2 (75% vs 60%) and gross vs net CC efficiency.
   - SGT-700 CC (100 MW at 54.7% gross vs 91.6 MW at 53.1% net).
7. **SGT-600 DLE NOx:** below 25 ppmv (older handbook in A_fundamentals) vs 9 ppm or lower (2026, third-generation DLE). The difference is a generation change.
8. **LM2500XPRESS install time:** 13 days, two weeks or under 30 days; full projects take months. **H2:** 75% (web) vs 35% (DLE fact sheet).
9. **TM2500+ "41.1%"** (2008 release) is inconsistent with all other data.
10. **"TM2500 Gen 4/6/8"** is used only by APR Energy, not GE. No official definition found.
11. **J920 start:** 5 min (2020) vs 2 min (2026). **J620 Fast Start:** 3,114 vs 3,043 kW.
12. **Bergen:** efficiency "up to 50%" is a 2018 family-level marketing claim. The Crusoe deal's MW and unit count don't reconcile.
13. **Sources older than 2020 used:** GE LM2500 backgrounder (2006), GE TM2500+ release (2008), Solar Titan 250 spec (2008), Turbomachinery Titan 250 article (2014), Rolls-Royce B36:45 launch (2018), Wärtsilä reference brochure (about 2015), Titan 130 sheet (undated, probably pre-2015).
14. **Gross vs net:** Omterra figures are gross; Wärtsilä and Jenbacher are at generator terminals without engine-driven pumps; GE package figures in our notes are mostly net. Don't rank units across these bases without a caveat.

## 7. Gaps I could not fill
- Pressure ratios for the Mars 100, Titan 350, Taurus 60 and Taurus 65; a Titan 350 stage count; current Solar start times (other than the Stella "~90 s" claim for the PGM130).
- Any official GE definition of TM2500 "Gen 4 / Gen 6 / Gen 8".
- FT8 SWIFTPAC (fixed) ratings table.
- Bergen B36:45 heat rate, start time, footprint and weight from a current datasheet.
- J620 start time.
- Prices for any of these models (not in scope here; see the market-price research sheets).

## 8. Key takeaways for a trader
- **Know the rebrand.** SGT-400/600/700 are now OGT-400/600/700 (Omterra, 2026). It's the same machine, and listings will use both names. Expect Omterra to rename the SGT-800 the same way.
- **Shaft MW is not generator MW.** Solar's Titan 350 is "39 MW" as a compressor drive but 38 MWe as a genset. The LM2500+G4 is "47,370 shp" (35 MW of shaft power) but about 34–37 MW electrical, depending on package and basis. Always ask "MWe at the terminals, ISO, gross or net?"
- **Single-shaft vs two-shaft tells you the history.** Two-shaft machines (Mars, Titan 250/350, SGT-400/600/700, LM2500) are often ex-pipeline or ex-offshore. Check which application a used unit came from, and whether it is a genset build or a converted mechanical-drive build.
- **"Generation" talk needs pinning down.** A "Gen 8 TM2500" is a rental-industry label. Ask for the engine model (LM2500, LM2500+ or +G4), SAC or DLE, generator model, trailer count and build year. For SGT-600s, ask which DLE generation is fitted (older under 25 ppm vs current 9 ppm or lower).
- **Frequency.** Gear-driven units (Solar, Siemens/Omterra industrial, H-25) can be built for 50 or 60 Hz, but the gearbox and generator are frequency-specific. FT8 MOBILEPAC and APR's TM2500 GEN8 are marketed as dual-frequency. Engines run at different speeds per frequency (J920: 10.6 MW at 50 Hz but 9.5 MW at 60 Hz). For your 60 Hz-preferring list, always quote the 60 Hz figure.
- **Emissions hardware differs by OEM.** Solar SoLoNOx comes in 9/15/25 ppm builds. Siemens/Omterra DLE is 9–15 ppm. GE offers DLE on the LM2500/TM2500. Mitsubishi FT8 and FT4000 use water injection (needs demineralised water). Gas engines are rated at 90 ppm NOx and usually need SCR in the US. Match the hardware to the buyer's permit.
- **Engines vs turbines for data centers.** Engines give about 48–50% efficiency, 2–5 minute starts and fine-grained blocks (3.5–19 MW). Turbines give more MW per unit and lighter weight per MW (the SGT-700 package is about 170 t for 35 MW; the 50SG is 377 t for 19 MW). Bergen (about 500–750 MW deals) and Solar (Titan 130 fleets) both landed large 2026 data-center orders.
- **Discount marketing numbers.** "Install in 13 days", "full load in 90 s", "up to 50%", "only aero with dual-fuel DLE" and "14 maintenance days in 17 years" are OEM claims under ideal conditions. They are not contract guarantees.
- **None of the models in this sheet is Chinese-made.** OEMs are US (Solar, GE), Sweden/Germany (Omterra), Japan/US (Mitsubishi), Finland (Wärtsilä), Norway/UK (Bergen) and Austria (Jenbacher). Still confirm the packager and component origin for each unit.
