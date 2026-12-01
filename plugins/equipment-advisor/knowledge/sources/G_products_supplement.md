# Study notes G: Product documents supplement (GE Vernova heavy-duty and aero lineup, TM2500, LM6000, Siemens SGT-800)

Prepared for the course designer of the video course on gas turbines, combined cycles and AC power generation.
Scope: 9 converted source files in the converted source texts (see `source-urls.md`). Every file was read in full. All are vendor marketing or product literature, so treat every number as a nominal rating stated by the vendor (see section 6).

**How citations work in these notes**
- `(CAT p.47)` means the `=== [page 47] ===` marker inside the converted text file. In the GE Vernova catalog each file page is a two-page printed spread. The printed page numbers are 2N-2 and 2N-1, so file p.47 is printed pp. 92-93. Use the file page to find text in the .txt, and the printed number to find it in the PDF.
- Abbreviations used for files:
  - **CAT** = `gev_gas_power_catalog.txt`
  - **TMF** = `gev_tm2500_factsheet.txt`
  - **TMB** = `gev_tm2500_dle_brochure.txt`
  - **TMW** = `gev_tm2500_page.txt` (web page with no page markers. Cited as TMW plus the section name)
  - **LMA** = `ge_aero_lm6000_datasheet.txt`
  - **BH21** = `bakerhughes_lm6000pf_overview.txt`
  - **BH25** = `bakerhughes_lm6000pf_overview_dam.txt`
  - **SGT** = `siemens_gas_turbine_sgt-800.txt`
  - **SGP** = `siemens_sgt-800_feature_poster.txt`
- Abbreviations in the data: SC = simple cycle; CC = combined cycle; 1x1 / 2x1 = one or two gas turbines feeding one steam turbine; RR Hot = "Rapid Response / Hot Start"; 2PNRH = two-pressure non-reheat; 3PRH = three-pressure reheat; SAC = single annular combustor; DLE/DLN = dry low emissions / dry low NOx; MWI = modified Wobbe index; FFH/FFS = factored fired hours/starts; EOH = equivalent operating hours.

---

## 1. Source inventory

| File | Real title | Publisher | Code / date shown | Type | Relevance | Best for |
|---|---|---|---|---|---|---|
| CAT (79 file pp., about 155 printed pp.) | "Gas Power Products and Services" catalog | GE Vernova (Gas Power) | GEA35421 (10/2025), © 2025 (CAT p.79) | Full product-and-services catalog | **Very high.** This is the only document with one consistent set of ISO ratings for the whole heavy-duty and aeroderivative lineup, plus pressure ratio, exhaust temperature and flow, turndown, ramp and start data (CAT p.75-77) | Lineup tables. SC vs CC comparisons. Steam turbine, HRSG, condenser and generator families. Upgrade concepts (AGP, DLN, AFS). H2 and CCS plant impacts. Milestones timeline |
| TMF | "TM2500 Aeroderivative Package" factsheet | GE Vernova | GEA35745 (09/2025) | 1-page factsheet | High | TM2500 SAC vs DLE ratings in SC, 1x1 CC and 2x1 CC |
| TMB | "GE Vernova's TM2500 DLE Solution for Fast, Mobile, and Flexible Power" | GE Vernova | GEA31885B (03/2025) | 8-page brochure plus case study | High | Annotated TM2500 DLE trailer layout. Deployment timeline vs heavy-duty GT and CC. Use-case table. Separate DLE rating table |
| TMW | "TM2500 Aeroderivative Gas Turbine \| GE Vernova" product web page | GE Vernova | No date. Web scrape including site navigation and a cross-product selector whose numbers did not render | Web page | Medium | Headline claims (install time, unit count). Package dimensions. Customer case snippets (Switzerland, California, Bahamas, Algeria, Yemen) |
| LMA | "LM6000 Marine Gas Turbine" | GE Aerospace (marine) | © 2025 GE Aerospace | 2-page datasheet | Medium-high | LM6000 PC/PG architecture (two-shaft, CF6-80C2 derived, 3600 rpm direct drive). Bare engine weight and size. Exhaust flow and temperature |
| BH21 | "LM6000PF aeroderivative gas turbine. 30-year heritage of proven performance" | Baker Hughes | © 2021. Marked "company confidential" boilerplate | 6-slide overview | Medium | LM6000PF stage counts (5 LP + 14 HP compressor stages, 2 HPT + 5 LPT stages), DLE 1.5, mechanical-drive vs power-generation ratings, package sizes, inspection intervals |
| BH25 | "LM6000PF+ aeroderivative gas turbine. 30-year heritage of success" | Baker Hughes | © 2025. Same boilerplate. "Photo courtesy of GE" | 6-slide overview (later edition of BH21) | Medium | LM6000PF+ ratings. Edition comparison with BH21 |
| SGT | "Gas turbine SGT-800. For power generation applications" | Siemens AG, Power and Gas Division | Article No. PGDG-T10040-00-7600, "Published by Siemens AG 2017" | 2-page brochure | High (non-GE comparison) | SGT-800 four ratings (47.5-57 MW), pressure ratio, exhaust data, 15-stage compressor and 3-stage turbine, CC SCC-800 data, performance-vs-ambient charts, Siemens 4-564 MW portfolio ladder |
| SGP | "Industrial gas turbine SGT-800" feature poster | Siemens Energy | No date (later than SGT: branded Siemens Energy, mentions a 2025 target) | 1-page poster | Low-medium | H2 claims (75% vol. now, 100% targeted "latest by 2025"). Market-share and reliability claims |

---

## 2. Machine profiles (cited specs)

### 2.1 General notes on the GE Vernova catalog data
- **Basis.** Heavy-duty ratings are net plant ratings at ISO conditions on natural gas. CC figures assume a once-through condenser at 1.2 inHg (CAT p.75). Aeroderivative ratings include inlet and exhaust losses and exclude balance-of-plant equipment (CAT p.56-59, p.76).
- **Footnotes on page p.75.** Ramp rates are "Fast Ramp via AGC". Conventional/peaking start times count from turning gear to full speed, full load and synchronized, and assume purge credit. RR Hot CC start times assume rapid-response technologies, a hot start and purge credit (CAT p.75).
- **Layout of each product page.** Each product page (CAT p.47-59) has a headline (SC MW, CC efficiency), a three-block table (SC plant / 1x1 CC / 2x1 CC) and an H2 capability banner. The appendix (CAT p.75-77) repeats the same numbers and adds GT parameters.

### 2.2 Heavy-duty frames (GE Vernova)

**9HA (50 Hz) - 9HA.01 / 9HA.02** (CAT p.47, p.75)
- SC: 448 / 571 MW. Efficiency 42.9% / 44.0%. Heat rate 7,960 / 7,740 Btu/kWh (8,398 / 8,166 kJ/kWh).
- 1x1 CC: 680 / 838 MW at 63.7% / 64.1%. 2x1 CC: 1,363 / 1,680 MW at 63.8% / 64.3%.
- Pressure ratio 22.8 / 23.8. Exhaust 648 / 640 °C. Exhaust flow 847.8 / 1,039.9 kg/s.
- Ramp: GT 65 / 88 MW/min. 2x1 plant 130 / 176 MW/min.
- Turndown: GT 25%. 1x1 plant 33%. 2x1 plant 15%.
- CC hot start under 30 min. GT conventional start 23 min (the peaking figure is blank in the table).
- NOx 25 ppm at baseload.
- H2: "50% Hydrogen capable with a technology pathway enabling a future 100%."
- Bottoming cycle: 3PRH with an STF-D650 steam turbine.
- The web page (TMW selector) repeats the 50% H2 claim.
- Use in course: the reference machine for 64%-class CC efficiency.

**7HA (60 Hz) - 7HA.01 / .02 / .03** (CAT p.48, p.75)
- SC: 290 / 384 / 430 MW. Efficiency 42.0 / 42.6 / 43.3%. Heat rate 8,120 / 8,009 / 7,884 Btu/kWh.
- 1x1 CC: 438 / 573 / 640 MW at 62.3 / 63.4 / 63.9%. 2x1 CC: 880 / 1,148 / 1,282 MW at 62.6 / 63.6 / >64.0%.
- Pressure ratio 21.6 / 23.1 / 23.7. Exhaust 626 / 650 / 658 °C. Exhaust flow 586.8 / 730.0 / 779.3 kg/s.
- Ramp: GT 55 / 60 / 75 MW/min. 2x1 plant 110 / 120 / 150 MW/min.
- Turndown: GT 25 / 30 / 20%. 1x1 plant 33 / 37 / 26%. 2x1 plant 15 / 18 / 15%.
- GT start (conventional/peaking): 21/10 min for .01 and .02, 21 min for .03. CC hot start under 30 min.
- 2x1 steam turbine is STF-D600 for .01 and .02, STF-D650 for .03.
- Claims: "more than 70 7HA gas turbines installed". Up to 60% CO2 reduction vs a similar-size coal asset. 50% H2 capable (CAT p.48). The web page says the 7HA has more than 2M operating hours (TMW selector).

**9F.04 (50 Hz)** (CAT p.49, p.75)
- SC 294 MW. Efficiency 38.7%. Heat rate 8,811 Btu/kWh. Pressure ratio 17.4. Exhaust 623 °C, 678.8 kg/s.
- 1x1 CC 452 MW at 60.1%. 2x1 CC 908 MW at 60.3%.
- Turndown: GT 35%. 1x1 plant 48%. 2x1 plant 22%.
- Ramp: GT 23 MW/min. 1x1 plant 22, 2x1 plant 44 MW/min.
- GT start 23/20 min. CC hot start 30 min (1x1) and 39 min (2x1).
- NOx 15 ppm. H2 "Up to 10%+".
- Fleet: ">450 units deployed to more than 40 countries" (CAT p.49).

**7F.04 / 7F.05 (60 Hz)** (CAT p.50, p.75)
- SC 201 / 239 MW. Efficiency 38.5% for both. Pressure ratio 17.0 / 18.8. Exhaust 626 / 652 °C.
- 1x1 CC 309 / 379 MW at 59.7 / 60.2%. 2x1 CC 622 / 762 MW at 60.1 / 60.5%.
- Turndown: GT 49 / 43%. 1x1 plant 58 / 46%. 2x1 plant 27 / 22%.
- Ramp: GT 30 / 40 MW/min.
- GT start 21/11 min. CC hot start 28 / 25 min.
- NOx 9 / 12 ppm. H2 "Up to 30%+".
- History: the first 7F entered commercial operation in 1990 and still runs. ">950 installed units producing ~175 GW of power in 11 countries", called "the workhorse of the F-Class fleet" (CAT p.50).

**GT13E2-210 (50 Hz, ex-Alstom frame)** (CAT p.51, p.75)
- SC 210 MW. Efficiency 38.0%. Pressure ratio 18.2. Exhaust 515 °C (the lowest in the lineup).
- 1x1 CC 305 MW at 55.1%. 2x1 CC 613 MW at 55.5%.
- GT ramp listed as "14/36" MW/min. Turndown 30% (GT).
- Two operating modes (output or availability). Can operate from -50 °C to +55 °C. Over 190 units and more than 14M operating hours. Up to 30% H2.

**9E.03 / 9E.04 (50 Hz)** (CAT p.52, p.75)
- SC 132 / 147 MW. Efficiency 34.3 / 36.9%. Pressure ratio 13.1 / 13.2. Exhaust 550 / 547 °C, about 420 kg/s.
- 1x1 CC 205 / 218 MW at 53.1 / 55.0%. 2x1 CC 412 / 439 MW.
- Ramp: GT 50 / 29 MW/min. GT start 30/10 min. CC hot start 38 min.
- Fuels: "more than 52 types of fuel" and can switch fuels under full load.
- The 9E.04 adds a 4-stage turbine module that fits the existing 9E footprint. H2 "Up to 100%+".

**7E.03 (60 Hz)** (CAT p.53, p.75)
- SC 90 MW. Efficiency 33.8%. Pressure ratio 12.7. Exhaust 588 °C, 292.1 kg/s.
- 1x1 CC 140 MW at 52.4%. 2x1 CC 283 MW.
- NOx 4 ppm.
- GT start 23/10 min. The web page says "100% load in 10 minutes" (TMW selector).
- Tri-fuel capability. H2 "Up to 100%+".

**6F.03 (50/60 Hz, geared)** (CAT p.54, p.75)
- SC 88 MW. Efficiency 36.8%. Pressure ratio 16.4. Exhaust 622 °C, 218.8 kg/s.
- 1x1 CC 135 MW at 56.9%. 2x1 CC 272 MW at 57.4%.
- Ramp: GT 22 MW/min, but CC plant only 7 MW/min (1x1) and 13 MW/min (2x1).
- CC hot start 45 min (1x1) and 35 min (2x1). This is the only frame where the 2x1 start is faster than the 1x1. Reproduce as printed.
- Over 240 units sold and 11M hours. "Segment-leading 32k maintenance intervals." Suits floating and island installations. H2 "Up to 100%+".

**6B.03 (50/60 Hz, geared)** (CAT p.55, p.75)
- SC 45 MW. Efficiency 33.4%. Pressure ratio 12.8. Exhaust 561 °C, 145.1 kg/s.
- 1x1 CC 70 MW at 51.9%. 2x1 CC 141 MW at 52.4%.
- GT start 12/10 min. NOx 4 ppm.
- Ramps to 20 MW in under 5 minutes. Black-start capable. As fast as six months from order to operation. More than 1,100 units built and over 90M running hours. Up to 100% H2.
- The 1x1 steam turbine is listed as "STF-A100", a model that does not appear in the steam turbine section.

**Lineup statements elsewhere in the catalog**
- The portfolio runs "from a 24 MW LM2500 to a 1600+ MW 2x1 9HA.02" (CAT p.16).
- Milestones (CAT p.12, reconstructed from a column layout. Treat the exact year-to-event pairing as probable):
  - 1949: first GE gas turbine, a 3.5 MW Frame 3 at 17% efficiency.
  - 1970: MS7000 Frame 7 at 47.2 MW.
  - 1990: first F-class, a 147 MW 7F.
  - 2003: first H-class, a 50 Hz 480 MW 9H at Baglan Bay.
  - 2014: launch of the air-cooled 9HA and 7HA.
  - 2016: world-record efficiency of 62.22%.
  - 2023: HA fleet reaches 2M hours.
  - Aero milestones: LM1500 at 13.3 MW, derived from the J79. LM6000 launch, derived from the CF6-80C2 (placed in the 1988 column). TM2500 unveiled (1996 column).

### 2.3 TM2500 (GE Vernova mobile aeroderivative, LM2500-based)

**Ratings (ISO, net, 50 Hz / 60 Hz)** (TMF p.1. Same numbers in CAT p.59 and p.76)

| | TM2500 SAC | TM2500 DLE |
|---|---|---|
| SC net output | 34.6 / 36.9 MW | 34.5 / 34.4 MW |
| SC heat rate | 9,814 / 9,377 Btu/kWh (10,354 / 9,893 kJ/kWh) | 8,648 / 8,557 Btu/kWh (9,124 / 9,028 kJ/kWh) |
| SC efficiency (LHV) | 34.8% / 36.4% | 39.5% / 39.9% |
| Fast start | 5 min | 5 min |
| 1x1 CC | 49.5 / 51.5 MW at 49.9 / 50.9% | 47.9 / 47.5 MW at 55.0 / 55.3% |
| 2x1 CC | 99.9 / 103.9 MW at 50.4 / 51.4% | 96.5 / 95.8 MW at 55.4 / 55.7% |
| CC ramp | 30 MW/min (1x1), 60 MW/min (2x1) | same |
| Pressure ratio (CAT p.76) | 26.4 / 26.5 | 25.2 / 24.7 |
| Exhaust (CAT p.76) | 530 / 526 °C. 96.9 / 96.5 kg/s | 525 °C. 92.5 / 90.4 kg/s |
| NOx / CO at baseload (CAT p.76) | 25 ppm / 57 ppm | 25 ppm / 25 ppm |

- **DLE separate table** (TMB p.5): 50 Hz gives 34.2 MW, 8,707 Btu/kWh, 39%. 60 Hz gives 34.3 MW, 8,584 Btu/kWh, 39.6%. Ramp 20 MW/min. Cold start 5 min. Reliability 99.9% and availability 99.8%. The assumptions are an air-cooled generator with brushless excitation at 0.90 PF (13.8 kV at 60 Hz, 11.5 kV at 50 Hz) and 100% CH4 fuel at 80 °F (TMB p.5).
- **Engine and layout** (TMB p.5 callouts): the DLE package uses the LM2500+G4 engine. Callouts include the air filter, auxiliary skid / turbine control panel, turbine ventilation fan, exhaust silencer, generator inlet/outlet, switchgear, control house, steerable axles, diesel fuel boost skid and diesel fuel purge skid.
- **Mobility and footprint**:
  - Two-trailer assembly, transportable by land, sea and air (TMB p.3).
  - Package dimensions 27.9 x 3.04 m, height 8.2 m, for both SAC and DLE (TMW spec selector).
  - "Greatest power density among gas turbine trailer-mounted offerings" (TMF, CAT p.59).
- **Install and deployment claims**:
  - About 14 days install time (TMW).
  - Power on the grid "within as little as 30 days of the contract signature" (TMF. CAT p.59).
  - Under 30 days from parking the trailer to commissioning. Under 3 months from notice to proceed to commissioning (TMB p.2).
  - Power "in less than 3 weeks" once on the ground (TMB p.3).
  - About 3 months vs 18-24 months for a heavy-duty GT plant and 36-48 months for a CC plant (TMB p.4).
  - Case: Bahamas install took 42 days (TMW case).
- **Fuels and H2**: gas, LPG and/or distillate (TMW). Dual fuel, with the DLE needing no water injection (TMB p.3). H2 is up to 35% (TMF), 75% for the TM2500 +G4 SAC with "package changes required" (CAT p.59), and 75% (TMW California case).
- **Fleet**: more than 350 units installed and over 8M operating hours (TMW). "Over 6 million hours" (CAT p.16). The LM2500 parent has more than 2,600 units and 140M+ hours, with reliability above 99.9% and availability above 99.8% (TMB p.2-3).
- **Turndown**: minimum load 35% for both 1x1 and 2x1 plants (TMF), but 50% (1x1) and 25% (2x1) in CAT p.59 and p.76 (see section 6).
- **Applications** (TMB p.4 table): no or weak grid, rapid demand growth, bridging a long generation buildout, peak shaving, disasters and emergencies, and monetizing flare gas.
- **Cases** (TMW): Switzerland 250 MW reserve plant at Birr built in 26 weeks. California DWR four 30 MW units with SCR, quoted at 2.5 ppm NOx. Algeria 38 units with summer peaks of 113 °F. Yemen flare-gas-to-power with 50% lower flared methane. Ghana Bridge has five TM2500s (CAT p.13).
- **Development case**: the DLE was built in Veresegyház, Hungary in late 2023. It had 100+ hours of validation testing, demonstrated the 5-min start, and was rebuilt to first-fire readiness in under 3 weeks (TMB p.6-7).

### 2.4 LM6000 family (GE, two-spool aeroderivative from the CF6-80C2)

**Architecture (common facts)**
- Simple-cycle, two-shaft machine derived from the CF6-80C2 high-bypass turbofan (LMA p.1).
- The load couples directly to the low-pressure turbine shaft at 3,600 rpm, with **no free power turbine** (LMA p.1).
- The LP compressor has independently controlled variable inlet guide vanes and variable stator vanes. The HP compressor feeds an annular combustor (LMA p.1).
- Stage counts: 5 LP + 14 HP compressor stages, 2-stage HPT and 5-stage LPT (BH21 p.3, BH25 p.3).
- "Double co-axial shafts for loaded startup capability" (BH21 p.3). GE calls it "a simple two-spool configuration" (CAT p.57).
- Combustors: SAC (water/steam-injected single annular) or DLE. Baker Hughes names "DLE 1.5" (BH21 p.3).
- Bare engine (marine, LMA p.1): 16,340 lb (7,411 kg). 4.9 m long, 2.16 m wide, 2.05 m high.
- Marine genset (LMA p.2): baseplate 16.51 x 4.307 m, enclosure height 4.909 m, weight 302,000 lb (136,985 kg). Inlet duct 8.36 m², exhaust duct 5.29 m².

**Variants**

| Variant | Output | Efficiency / heat rate | Exhaust | Speed | Combustor / NOx | Source |
|---|---|---|---|---|---|---|
| LM6000 PC (marine) | 46,123 kW (61,851 shp) | 8,224 Btu/kWh. "42%" thermal efficiency (headline) | 130 kg/s, 456 °C | 3,600 rpm | annular | LMA p.1 (60 Hz, 59 °F, sea level, no losses) |
| LM6000 PG (marine) | 52,689 kW (70,656 shp) | 8,279 Btu/kWh | 139 kg/s, 494 °C | 3,850 rpm ("mechanical drive") | annular | LMA p.1 |
| LM6000 PC SAC (GE Vernova) | 46.5 / 46.8 MW net | 39.5 / 39.8%. PR 31.4 | 444-447 °C, ~132 kg/s | - | SAC, 25 ppm NOx, CO 89 ppm | CAT p.76 |
| LM6000 PC SAC Sprint | 50.7 / 51.1 MW | 39.6 / 39.7%. PR 32.8 | 449-454 °C | - | SAC, 25 ppm | CAT p.76. p.57 shows 51.1 MW |
| LM6000 PF DLE | 45.4 / 45.3 MW | 43.1 / 43.5%. PR 31.7 | 459-461 °C | - | DLE, 15 ppm | CAT p.76 |
| LM6000 PF DLE Sprint | 49.0 / 49.2 MW | 41.2 / 41.4%. PR 33.0 | 453-456 °C | - | DLE, 15 ppm | CAT p.77 |
| LM6000 PF+ Sprint (25 ppm) | 54.0 / 53.8 MW | 41.4 / 41.3%. PR 34.3 | 496 °C | - | 25 ppm | CAT p.77 |
| LM6000 PF+ DLE Sprint (25 ppm) | 57.0 / 56.9 MW | 41.0%. PR 35.4 | 488 °C, ~142-146 kg/s | - | DLE, 25 ppm | CAT p.77. p.57 calls the 56.9 MW machine "PF+ Sprint" |
| LM6000PF (Baker Hughes) | Mechanical drive 44.1 MW (text says "44.5 MW shaft power"). Power generation 43.3 MWe | 41.4% (MD) / 41.2% (PG) | 463 / 457 °C | 3,600 rpm | DLE 1.5, 15 ppm | BH21 p.3, p.5 |
| LM6000PF+ (Baker Hughes) | Mechanical drive 53.8 MW. Power generation 52.5 MWe | 42% (MD) / 41% (PG) | 498 / 496 °C | 3,930 rpm | DLE 1.5, 25 ppm | BH25 p.3, p.5 |

- **GE Vernova CC and plant data** (CAT p.57, p.76-77):
  - All LM6000 variants: 5-min start, 50% GT turndown, CC ramp 50 MW/min (1x1) and 100 MW/min (2x1), CC hot start 30 min (1x1) and 40 min (2x1).
  - Best 2x1 CC: PF+ Sprint at 145.6 / 144.9 MW and 56.0 / 55.8%.
  - Headline: "~57 MW", "41% SC efficiency", ">99% start and operational reliability", ">98% availability" (CAT p.57).
  - H2: up to 35% (DLE) and 100% (SAC) (CAT p.57).
  - First GE gas turbine paired with a battery energy storage system (the "hybrid" EGT). CAT p.44 adds that with EGT the start is "0 minutes" (CAT p.57).
- **Applications**:
  - Utility and industrial power and mechanical drive. More than 1,200 shipped. 15 units at sea (offshore platforms, FPSOs, power barges). Certified to Lloyd's NVR and RINA for naval propulsion, with a marine module built to US Navy shock requirements (2015) (LMA p.1-2).
  - LNG mechanical drive: can start with a pressurized LNG compressor without a helper motor (BH21 p.3, p.5).
  - Offshore single-lift power generation (BH21 p.4).
  - LM6000VELOX packages: 16 units at Kingston, TVA, and a 100% hydrogen plant at Whyalla, South Australia: 200 MW from four turbines (CAT p.11, p.13).
- **Packages and maintenance** (Baker Hughes):
  - Single-lift power-generation package 20 x 5 m, 280 t. Gas turbine package 12 x 4.8 m, 160 t.
  - Hot gas path inspection at 25,000 h. Major inspection at 50,000 h.
  - Fuel flexibility of 40-60 MWI, with more than 10%/min rate of change. "Experienced burning 9% vol H2" (BH21 p.5, BH25 p.5).
- **Upgrades**:
  - LM6000 PA/PB/PD flange-to-flange: 40-60 MW at 42%, start under 5 min, CC 140 MW at +55%, SAC to DLE conversion.
  - RQM combustor: 32,500 h combustor life at 25 ppm NOx (CAT p.44).

### 2.5 Other GE aeroderivatives in the catalog (for the aero table)
- **LMS100 PA+** (CAT p.56, p.77):
  - Intercooled machine. SC 112.9 / 115.8 MW at 43.0 / 43.9%, "highest simple cycle efficiency gas turbine in the world". PR 44.6. Exhaust only 419/414 °C.
  - 8-min start. Up to 50 MW/min emergency ramp. 1x1 CC 134.6 / 137.2 MW at 51.4 / 52.0%.
  - Clutch allows synchronous-condenser operation with zero fuel and an 8-min return to full real power.
  - California fleet: 2.8 GW with more than 1,400 MW/min ramping. H2 30%+.
- **LM2500XPRESS (G4 / G5 DLE UPT)** (CAT p.58, p.76):
  - SC 33.9-36.8 MW at 38.9-39.8%. 5-min start. 2x1 CC up to 104.3 MW at 56.2%.
  - 95% factory assembly in 10 modules. 27 electrical interconnects vs 130+ for a traditional plant. Installed in about 14 days by 20 people. H2 35%.
  - Brigalow peaking plant: 12 units, about 400 MW, 35% H2 initially (CAT p.11, p.13).

### 2.6 Siemens SGT-800 (industrial gas turbine)

| Rating | 47.5 MW | 50.5 MW | 54.0 MW | 57.0 MW |
|---|---|---|---|---|
| Gross SC efficiency | 37.7% | 38.3% | 39.1% | 40.1% |
| Heat rate | 9,547 kJ/kWh | 9,389 | 9,206 | 8,970 |
| Pressure ratio | 20.1:1 | 21.0:1 | 21.4:1 | 21.8:1 |
| Exhaust flow | 132.8 kg/s | 134.2 | 135.5 | 136.6 |
| Exhaust temperature | 541 °C | 553 °C | 563 °C | 565 °C |
| NOx (15% O2, DLE gas) | ≤15 ppmvd | ≤15 | ≤15-17 | ≤20 |

(SGT p.2. ISO, natural gas)

- **Common data** (SGT p.1-2):
  - Turbine speed 6,608 rpm. 50/60 Hz (geared: both packages include a gearbox).
  - Fuels: natural gas, other gases within specification, diesel No. 2, dual fuel.
- **Architecture** (SGT p.1):
  - 15-stage compressor with variable guide vanes on the first 3 stages.
  - Robust dual-fuel DLE combustion system with on-load fuel changeover. Tolerates fuels high in inerts, hydrogen and heavy hydrocarbons. "Capable of single-digit NOx and CO".
  - 3-stage turbine with high exhaust energy for CHP and CC.
  - Hot- and cold-climate options. The hot-climate option gives more power and efficiency.
- **Operations** (SGT p.1):
  - "10-minute start capability" and fast load-following for grid support or island mode.
  - Up to 60,000 EOH between major overhauls.
  - Optional 48-hour core engine exchange.
  - More than 325 units sold. More than 5M fleet hours.
- **Combined cycle** (SGT p.2):
  - SCC-800 1x1: 66.6-80.7 MW net at 53.8-58.0%, heat rate 6,693-6,207 kJ/kWh.
  - SCC-800 2x1: 135.4-163.1 MW at 54.7-58.6%.
  - Bottoming cycle is 2-pressure or 3-pressure non-reheat. The poster says up to 6x1 configurations (SGP).
- **Packages** (SGT p.2):
  - Classic: 285 t, 20.8 x 7.3 x 6.6 m. Auxiliaries sit on a separate skid inside the enclosure.
  - Single Lift: 305 t, 22.0 x 4.7 x 5.3 m. 3-point mount, for example on power barges.
  - Dimensions exclude the inlet filter house and stack, and include the AC generator.
- **H2 and claims** (SGP):
  - Burns 75% H2 by volume. "Targeting 100% hydrogen capability latest by 2025".
  - More than 60% market share in the 42-75 MW range over the last 5 years. Fleet reliability above 99.4%.
- **Performance charts** (SGT p.2): power and heat rate vs compressor intake temperature from -40 °C to +50 °C, for all four ratings plus the hot-climate option.

---

## 3. Comparison tables for the course designer

### 3.1 Heavy-duty lineup: simple cycle and GT parameters (GE Vernova, ISO, natural gas, net) (CAT p.47-55, p.75)

| Model | Hz | SC MW | SC eff. (LHV) | SC HR (Btu/kWh) | Pressure ratio | Exhaust °C | Exhaust kg/s | GT turndown | GT ramp MW/min | GT start conv./peak (min) | NOx ppm | H2 (vendor) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9HA.02 | 50 | 571 | 44.0% | 7,740 | 23.8 | 640 | 1,039.9 | 25% | 88 | 23 / - | 25 | 50% (path to 100%) |
| 9HA.01 | 50 | 448 | 42.9% | 7,960 | 22.8 | 648 | 847.8 | 25% | 65 | 23 / - | 25 | 50% |
| 7HA.03 | 60 | 430 | 43.3% | 7,884 | 23.7 | 658 | 779.3 | 20% | 75 | 21 / - | 25 | 50% |
| 7HA.02 | 60 | 384 | 42.6% | 8,009 | 23.1 | 650 | 730.0 | 30% | 60 | 21 / 10 | 25 | 50% |
| 7HA.01 | 60 | 290 | 42.0% | 8,120 | 21.6 | 626 | 586.8 | 25% | 55 | 21 / 10 | 25 | 50% |
| 9F.04 | 50 | 294 | 38.7% | 8,811 | 17.4 | 623 | 678.8 | 35% | 23 | 23 / 20 | 15 | 10%+ |
| 7F.05 | 60 | 239 | 38.5% | 8,871 | 18.8 | 652 | 527.9 | 43% | 40 | 21 / 11 | 12 | 30%+ |
| 7F.04 | 60 | 201 | 38.5% | 8,873 | 17.0 | 626 | 466.6 | 49% | 30 | 21 / 11 | 9 | 30%+ |
| GT13E2-210 | 50 | 210 | 38.0% | 8,980 | 18.2 | 515 | 621.6 | 30% | 14/36 | 25 / 15 | 15 | 30%+ |
| 9E.04 | 50 | 147 | 36.9% | 9,238 | 13.2 | 547 | 419.6 | 35% | 29 | 30 / 10 | 15 | 100%+ |
| 9E.03 | 50 | 132 | 34.3% | 9,960 | 13.1 | 550 | 421.5 | 35% | 50 | 30 / 10 | 25 | 100%+ |
| 7E.03 | 60 | 90 | 33.8% | 10,107 | 12.7 | 588 | 292.1 | 35% | 40 | 23 / 10 | 4 | 100%+ |
| 6F.03 | 50/60 | 88 | 36.8% | 9,277 | 16.4 | 622 | 218.8 | 35% | 22 | 13 / 10 | 15 | 100%+ |
| 6B.03 | 50/60 | 45 | 33.4% | 10,216 | 12.8 | 561 | 145.1 | 30% | 20 | 12 / 10 | 4 | 100%+ |

### 3.2 Heavy-duty lineup: combined cycle plant (CAT p.47-55, p.75)

| Model | 1x1 MW | 1x1 eff. | 1x1 min load | 1x1 ramp | 1x1 hot start | 2x1 MW | 2x1 eff. | 2x1 min load | 2x1 ramp | 2x1 hot start | Bottoming / ST (1x1 ; 2x1) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 9HA.02 | 838 | 64.1% | 33% | 88 | <30 | 1,680 | 64.3% | 15% | 176 | <30 | 3PRH, D650 ; D650 |
| 9HA.01 | 680 | 63.7% | 33% | 65 | <30 | 1,363 | 63.8% | 15% | 130 | <30 | 3PRH, D650 ; D650 |
| 7HA.03 | 640 | 63.9% | 26% | 75 | <30 | 1,282 | >64.0% | 15% | 150 | <30 | 3PRH, D650 ; D650 |
| 7HA.02 | 573 | 63.4% | 37% | 60 | <30 | 1,148 | 63.6% | 18% | 120 | <30 | 3PRH, D650 ; D600 |
| 7HA.01 | 438 | 62.3% | 33% | 55 | <30 | 880 | 62.6% | 15% | 110 | <30 | 3PRH, D650 ; D600 |
| 9F.04 | 452 | 60.1% | 48% | 22 | 30 | 908 | 60.3% | 22% | 44 | 39 | 3PRH, D650 ; D650 |
| 7F.05 | 379 | 60.2% | 46% | 40 | 25 | 762 | 60.5% | 22% | 80 | 25 | 3PRH, D650 ; D650 |
| 7F.04 | 309 | 59.7% | 58% | 30 | 28 | 622 | 60.1% | 27% | 60 | 28 | 3PRH, D650 ; D650 |
| GT13E2 | 305 | 55.1% | 40% | 14 | 30 | 613 | 55.5% | 19% | 36 (p.75) / 28 (p.51) | 30 | 2PNRH, A200 ; D200 |
| 9E.04 | 218 | 55.0% | 46% | 29 | 38 | 439 | 55.3% | 22% | 58 | 38 | 2PNRH, A200 ; D200 |
| 9E.03 | 205 | 53.1% | 45% | 50 | 38 | 412 | 53.5% | 22% | 100 | 38 | 2PNRH, A200 ; D200 |
| 7E.03 | 140 | 52.4% | 45% | 40 | 35 | 283 | 52.9% | 22% | 80 | 35 | 2PNRH, A200 ; D200 |
| 6F.03 | 135 | 56.9% | 44% | 7 | 45 | 272 | 57.4% | 21% | 13 | 35 | 3PRH ; "3PNRH", A200 ; A200 |
| 6B.03 | 70 | 51.9% | 41% | 20 | 30 | 141 | 52.4% | 20% | 40 | 30 | 2PNRH, A100 ; A200 |

Teaching takeaways (from the tables, not vendor statements):
- **Turndown.** Adding a second GT halves the plant minimum load, because one unit can shut down. This is a clean visual for the 1x1 vs 2x1 concept.
- **Pressure ratio vs exhaust temperature by class.** H-class runs at PR about 22-24 with exhausts of 626-658 °C. E/B-class runs at PR about 13 with exhausts of 547-588 °C. Aeros run at PR 25-45 with exhausts of 414-552 °C.
- **Heat rate units.** Heat rates are given in both Btu/kWh and kJ/kWh. They make a good worked example of efficiency = 3,412 / HR (Btu/kWh). Example: 9HA.02 SC HR 7,740 gives the printed 44.0%. That check is derived here, not printed in the source.

### 3.3 Aeroderivative and industrial-class table (mixed sources, mind the basis)

| Machine | Output (SC) | SC efficiency | Shafts / architecture | Combustor / NOx | Start | Pressure ratio | Exhaust | H2 (vendor) | Basis / source |
|---|---|---|---|---|---|---|---|---|---|
| TM2500 SAC | 34.6 / 36.9 MW | 34.8 / 36.4% | LM2500-based, trailer-mounted (2 trailers) | SAC, 25 ppm | 5 min | 26.4 / 26.5 | 530 / 526 °C | 75% (+G4 SAC, package changes) | Net ISO, CAT p.59, p.76. TMF |
| TM2500 DLE | 34.5 / 34.4 MW (34.2 / 34.3 in TMB) | 39.5 / 39.9% (39 / 39.6%) | LM2500+G4 on 2 trailers | DLE, 25 ppm, waterless | 5 min (cold) | 25.2 / 24.7 | 525 °C | 35% (TMF) | Net ISO, TMF p.1. TMB p.5 |
| LM2500XPRESS+G5 DLE (25 ppm) | 36.3 / 36.8 MW | 39.0 / 39.5% | Modular skids, 10 modules | DLE, 25 ppm | 5 min | 25.6 / 25.8 | 552 / 549 °C | 35% | Net ISO, CAT p.58, p.76 |
| LM6000 PC (marine) | 46.1 MW | "42%" headline | Two-shaft, direct-coupled LPT at 3,600 rpm, no free PT | Annular | - | - | 456 °C | - | Shaft, 59 °F, no losses. LMA p.1 |
| LM6000 PC SAC Sprint | 50.7 / 51.1 MW | 39.6 / 39.7% | Two-spool | SAC, 25 ppm | 5 min | 32.8 / 32.6 | 449 / 454 °C | 100% (SAC) | Net ISO. CAT p.76 |
| LM6000 PF (BH) | 43.3 MWe (PG). 44.1 MW (MD) | 41.2% / 41.4% | Co-axial twin shaft. 5 LP + 14 HP compressor stages, 2 HPT + 5 LPT stages | DLE 1.5, 15 ppm | - | - | 457 / 463 °C | 9% vol experience | ISO 15 °C, no losses. BH21 p.5 |
| LM6000 PF+ DLE Sprint | 57.0 / 56.9 MW | 41.0% | Two-spool | DLE, 25 ppm | 5 min | 35.4 | 488 °C | 35% (DLE) | Net ISO. CAT p.77 |
| LM6000PF+ (BH) | 52.5 MWe (PG). 53.8 MW (MD) | 41% / 42% | As PF, 3,930 rpm | DLE 1.5, 25 ppm | - | - | 496 / 498 °C | 9% vol experience | ISO, no losses. BH25 p.5 |
| SGT-800 | 47.5-57.0 MW | 37.7-40.1% (gross) | Industrial GT. 15-stage compressor, 3-stage turbine, 6,608 rpm turbine speed, gearbox in package | Dual-fuel DLE, ≤15-20 ppm | 10 min | 20.1-21.8 | 541-565 °C | 75% vol (target 100%) | ISO, gross. SGT p.1-2. SGP |
| LMS100 PA+ | 112.9 / 115.8 MW | 43.0 / 43.9% | Intercooled. Clutch for synchronous condensing | DLE, 25 ppm | 8 min | 44.6 | 419 / 414 °C | 30%+ | Net ISO. CAT p.56, p.77 |

Aero CC column (for the same deck slide, CAT p.76-77):

| Machine | 1x1 CC | 2x1 CC |
|---|---|---|
| TM2500 DLE | 47.9 / 47.5 MW at 55.0 / 55.3% | 96.5 / 95.8 MW at 55.4 / 55.7% |
| LM6000 PF+ Sprint (25 ppm) | 72.2 MW at 55.6 / 55.7% | 145.6 / 144.9 MW at 56.0 / 55.8% |
| LMS100 PA+ | 134.6 / 137.2 MW at 51.4 / 52.0% | 269.9 / 274.8 MW at 51.6 / 52.1% |
| SGT-800 (SCC-800) | 66.6-80.7 MW at 53.8-58.0% | 135.4-163.1 MW at 54.7-58.6% |

Teaching point: in CC, the hot-exhaust SGT-800 and the DLE TM2500 beat the much more efficient but cool-exhaust LMS100. The intercooled LMS100's 414-419 °C exhaust leaves little heat for the bottoming cycle. This is a good illustration of the trade-off between topping-cycle efficiency and exhaust energy (derived from the tables).

---

## 4. HRSG, steam turbine, condenser and generator content (GE Vernova catalog)

### 4.1 Steam turbines (CAT p.61-62, p.78)
- **Market position**:
  - GE Vernova steam turbines equip about 40% of the world's CC steam turbine capacity. More than 1,200 CC steam turbines in 80+ countries, over 195 GW.
  - Can be "installed and operational in eight months or less" (CAT p.61).
- **600 Series (reheat, for CC)** (CAT p.62):
  - STF-A650 (axial exhaust): 185 bar, 600/600 °C, 100-300 MW.
  - STF-D600 (side or down exhaust): 180 bar, 600/600 °C, 150-700 MW.
  - STF-D650: 220 bar, 600/620 °C, 150-700 MW.
  - All available at 50 and 60 Hz.
- **200 Series (non-reheat)** (CAT p.62):
  - STF-A200: single casing, axial exhaust, can be fully assembled and frame-mounted. 140 bar, 565 °C, 50-250 MW.
  - STF-D200: two casings, dual LP flow. 140 bar, 565 °C, 150-400 MW.
- **Design features worth narrating** (CAT p.61):
  - High-reaction 3-D blading.
  - Welded and monobloc rotors, with 80+ years of welded-rotor experience.
  - Single bearing between sections, for a shorter shaft and no load shifting.
  - Shrink-ring construction.
  - Last-stage blades up to 48" (50 Hz) and 50" (60 Hz). LSBs deliver 10% or more of total steam turbine output.
  - Brush seals and abradable coatings.
  - Axial or side exhaust gives a lower centerline. Down exhaust is used where space is tight.
  - Extractions for process steam, district heating or carbon capture.
- **Services** (CAT p.26-27):
  - Maintenance intervals extended from 3 to 6 years, or from 25k to 50k EOH.
  - Opflex ST Agility cuts start time by 0.5-1 h.
  - Heat conservation (warm air keeping the rotor warm) gives up to 57% shorter starts and up to $9,000 fuel saved per start.
  - Turbomax 7+ rotor stress controller.

### 4.2 HRSGs (CAT p.63, p.30)
- **Fleet**: 100+ years of boiler experience and more than 1,300 HRSGs installed.
- **Three product types** (CAT p.63). A good three-panel animation:
  - **Horizontal drum**: the "most popular". Gas flows horizontally and water is heated in vertical tubes by natural circulation.
  - **Horizontal once-through (OT)**: no HP drum, for more flexibility, efficiency and daily cycling.
  - **Vertical drum**: vertical gas flow across horizontal tubes. Suits small sites and heavy fuel oil.
- **Single-row harp front end**: "three times less stress than conventional multi-row harps", enabling fast starts and low turndown (CAT p.63).
- **OT technology** (CAT p.63):
  - 2.5M operating hours.
  - Feedwater flow can vary for better part-load and ambient performance.
  - Higher HP pressure.
  - Needs only a 3% condensate polisher vs a typical 50%.
- **Options**: supplementary firing, SCR and CO catalysts, noise abatement, exhaust bypass (CAT p.63).
- **Prefabrication levels** (CAT p.63): harp bundle, modules, C-frame, fully assembled. Each is matched to site crane access, transport and labor cost. This works as a "constructability spectrum" graphic.
- **Example image caption**: Towantic, 7HA.01 2x1, 805 MW multi-shaft (CAT p.63).
- **Services** (CAT p.30):
  - Pressure parts have a typical engineering life of 25-30 years. Cycling accelerates life consumption.
  - PressureWave+ explosive pressure-wave cleaning takes about half the time of conventional cleaning and needs no scaffolding.
  - An HRSG review is needed after a GT upgrade, because the GT exhaust temperature and flow change.
  - Pressure-part replacement can give up to 25 years of extended life.
- **Hydrogen impacts on HRSG/SCR** (CAT p.9): higher flame temperature may raise NOx, so a larger SCR may be needed. Duct burner upgrades may also be needed.

### 4.3 Water-cooled condensers (CAT p.64)
- Deaerating surface condensers for once-through or cooling-tower heat rejection.
- They must accept full-flow desuperheated steam bypass. GE says it handles this without operational or lifetime restrictions.
- Cylindrical shell: up to about 50 MWe steam turbine output, 5-14 m tubes.
- Rectangular shell: from 50 MWe up to the largest units, tubes up to 18 m.
- Standardized tube bundles of 870-7,300 tubes.
- Units can be floor-mounted (axial or lateral) to simplify the turbine foundation.
- The ft² conversions in the surface-area row contain apparent typos (see section 6).

### 4.4 Generators (CAT p.66-67, p.78, p.22, p.28-29)
- **Installed base**: more than 12,200 turbine generators (CAT p.66).
- **Three cooling families** (CAT p.66):
  - Air-cooled: simple, prepackaged.
  - Hydrogen-cooled: low gas density, high specific heat and high thermal conductivity, used for high efficiency.
  - Water-cooled: used where the output exceeds what air or H2 cooling can handle.
- **Range chart** (CAT p.66):
  - Air: 45-260 MVA at 60 Hz, 45-400 MVA at 50 Hz.
  - H2: 282-710 MVA at 60 Hz, 280-750 MVA at 50 Hz.
  - Water: 408-875 MVA at 60 Hz, 670-1,100 MVA at 50 Hz.
- **Appendix table** (CAT p.78):

| Family | Output | Paired with | Models (MVA, Hz) | Max MVA (50/60 Hz) | Efficiency (50/60 Hz) | Terminal voltage (50/60 Hz) |
|---|---|---|---|---|---|---|
| Air-cooled | 30-320 MW | LM/TM2500, LM6000, LMS100, B/E/F-class GTs. Small STs | A35 (105/145), A39 (200), A70 (260, 60), A74 (295, 50), A78 (400, 50) | 400 / 260 | up to 98.9% / 98.8% | up to 21 / 18 kV |
| Hydrogen-cooled | 240-605 MW | F/H-class | H35 (285), H53 (355/405), H65 (450/545), H78 (750), H84 (625/710) | 750 / 710 | up to 99.0% / 99.02% | up to 23 / 26 kV |
| Water-cooled | 530-920 MW | H-class | W84 (790), W86 (975/875), W88 (1,100) | up to 1,100 / 875 | up to 99.08% / 98.98% | up to 24 / 25 kV |

- Rated power factor is 0.8 at 50 Hz and 0.85 at 60 Hz (CAT p.78).
- **Design features** (CAT p.66):
  - Class F insulation.
  - Tetraloc and re-tightenable end-winding systems, with sliding axial supports for cycling.
  - Core suspension to cut vibration.
  - The rotor does not need to come out for planned maintenance. Robotic rotor-in inspection.
  - Units ship with the rotor installed.
  - Availability is "0.38% above the industry average" (CAT p.67).
- **Factories** (CAT p.67): Schenectady, Richmond, Morelia, Birr, Wroclaw, Bucharest, Jebel Ali, Hangzhou.
- **Services** (CAT p.22, p.28-29):
  - Robotic air-gap and retaining-ring scans with the rotor in place.
  - Bump test (end-winding vibration) and UT stator cooling-water flow test.
  - CUPROPLEX online copper-oxide removal. APLETEC water-box leak repair.
  - Stator and rotor FlexPACKs for cycling duty.
  - Service range 20 to 1,090+ MVA. 1,000+ rewinds in the last decade.

### 4.5 Plant configurations and scope (CAT p.14-15)
- **SC vs CC single-shaft vs CC multi-shaft table**:
  - SC: lowest capex and shortest build. Lower efficiency and higher specific emissions.
  - Single-shaft CC: smallest footprint and highest MW/m², lower $/kW than multi-shaft, but a longer build than SC.
  - Multi-shaft CC: redundancy, phased construction and large steam extractions, but higher capex and $/kW.
- **Scope ladder**:
  - Equipment Only: GE guarantees equipment performance.
  - Engineered Equipment Package (GT + ST + generator + HRSG + controls + condenser): GE guarantees CC performance, operability and near-field acoustics.
  - Turnkey: GE guarantees plant emissions, far-field acoustics and commercial operation date.
- **HA "prime package"**: stackable modules with segregated work zones (CAT p.15).

### 4.6 Hydrogen, CCS and controls content usable in a decarbonization module
- **H2 plant-impact map** (CAT p.9). Each subsystem needs changes:
  - Combustion: flame speed.
  - Fuel accessories: larger volumes, welded piping, leak detection.
  - Enclosure: ventilation and H2 detection for low-luminosity flames.
  - Controls: combustion dynamics.
  - HRSG/SCR: NOx and duct burners.
- **Ammonia** (CAT p.10): liquefies at -33 °C vs -253 °C for H2. GE and IHI are developing a 100% ammonia combustor for the 6F, 7F and 9F, targeted for 2030.
- **CCS** (CAT p.10): adding capture "would roughly double [a gas plant's] capital cost and its footprint". More than 95% capture is achievable.
- **Net Zero Teesside** (CAT p.11, p.13): 9HA.02 with exhaust gas recirculation, up to 742 MW, up to 2 Mt CO2/yr captured.
- **Controls** (CAT p.69-72):
  - Mark VIe platform. OpFlex software (start-up agility, turndown).
  - Autonomous tuning: up to 1% fuel reduction and up to 14% lower NOx and CO.
  - Operator training simulators.

---

## 5. Visuals worth recreating

| Visual | Source | Why |
|---|---|---|
| Three-block rating table layout (SC / 1x1 / 2x1) | CAT p.47 (any of p.47-59). TMF p.1 | Teaches how vendors present SC vs CC and why 2x1 halves the minimum load. Recreate as an animated build |
| Heavy-duty appendix matrix incl. pressure ratio, exhaust temperature and flow | CAT p.75 | Basis for a scatter of pressure ratio vs exhaust temperature by class, and a bar ladder of SC MW |
| Aero appendix matrices | CAT p.76-77 | Aero vs heavy-duty contrast (higher PR, cooler exhaust, 5-min starts, 50% turndown) |
| TM2500 DLE annotated two-trailer layout (air filter, GT, ventilation fan, exhaust silencer, generator, switchgear, control house, axles, fuel skids) | TMB p.5 | Ideal exploded or labelled animation of a mobile genset |
| Deployment timeline: TM2500 about 3 months vs GT plant 18-24 months vs CC plant 36-48 months | TMB p.4 | Simple bar or timeline animation for "fast power" |
| LM6000 marine module and the "Max power vs ambient temperature" chart (title only survives in the text) | LMA p.1-2 | Ambient derate concept. The SGT-800 chart below has more recoverable data |
| SGT-800 power and heat rate vs compressor intake temperature (-40 to +50 °C), nominal and hot-climate | SGT p.2 | Best source in this group for an "ISO vs site" derate chart |
| SGT-800 cutaway with callouts 1 Compressor (15 stages, 3 VGV rows), 2 DLE combustor, 3 Turbine (3 stages) | SGT p.1 | Clean industrial-GT anatomy animation |
| Siemens portfolio ladder 4-564 MW split into 50 Hz / 60 Hz / 50-or-60 Hz | SGT p.2 | Shows why big frames are frequency-specific (direct-drive 3,000 vs 3,600 rpm) and smaller units are geared or aero |
| Baker Hughes horizontal bar chart of kW by model (Frame vs Aeroderivative vs Industrial) | BH21 p.2. BH25 p.2 | Size ladder of mechanical-drive machines (bar values not in text, so redraw qualitatively) |
| LM6000 package concepts: single-lift offshore, mini-skid engine swap | BH21 p.4. BH25 p.4 | Maintainability story (engine exchange) |
| Steam turbine family ladder by output (600 Series reheat vs 200 Series non-reheat) | CAT p.62 | Bottoming-cycle sizing |
| HRSG types (horizontal drum, horizontal OT, vertical drum) and 4 prefabrication levels | CAT p.63 | HRSG module visuals |
| Generator cooling-method range chart (air, H2, water vs MVA, 50/60 Hz) | CAT p.66. Table CAT p.78 | Strong visual for the AC generator module |
| H2-enabled plant subsystem map | CAT p.9 | Decarbonization module |
| CO2 reduction bars for replacing coal (renewables alone 25-45%, CCGT 50-60%, renewables + CCGT 62-78%, + 4-h batteries 68-80%) | CAT p.7 | Context slide (vendor analysis, so label it) |
| Gas Power milestones timeline (1949 Frame 3 at 17% to 2016 record 62.22%) | CAT p.12 | Opening "history of the gas turbine" animation |
| SC vs CC single-shaft vs multi-shaft pros and cons table | CAT p.15 | Plant configuration module |
| CCS flow (capture, compress, transport, store about 1 km underground or use for EOR) | CAT p.10 | Decarbonization module |

---

## 6. Conflicts, edition differences, marketing claims, ISO vs site

### 6.1 Baker Hughes LM6000PF (2021) vs LM6000PF+ (2025)
- **Product**: the 2021 edition covers the **PF**. The 2025 file (same layout) covers the **PF+**. Subtitles change from "proven performance" to "success". The tagline changes from "Supporting customer projects across applications since 2004" to "High performance, flexibility and best cost per kW in its power class" (BH21 p.1, p.3. BH25 p.1, p.3).
- **Fleet**: 1,300 units and 40M+ h (2021) vs 1,400 units and 55M+ h (2025). The aircraft-heritage line is the same in both: 5,000+ engines, 450M flight hours.
- **Ratings**:
  - PF mechanical drive: 44.1 MW, 41.4%, 15 ppm, 463 °C, 3,600 rpm. Power generation 43.3 MWe, 41.2%.
  - PF+ mechanical drive: 53.8 MW, 42%, 25 ppm, 498 °C, 3,930 rpm. Power generation 52.5 MWe, 41%.
  - Note that the uprate costs NOx (15 to 25 ppm) and raises the speed.
- **Internal inconsistency in BH21**: the text says "44.5 MW shaft power" (p.3) but the datasheet says 44.1 MW (p.5).
- **NOx wording**: both editions also say DLE 1.5 gives "less than 25 ppm NOx at 75-100% load", which is looser than the PF's 15 ppm table value.
- **Package text**:
  - The 2021 edition promises an engine swap "in less than 24 hours". The 2025 edition drops the 24-hour figure.
  - The 2025 edition adds an "integrated starting skid inside GTBox" and an offshore single-lift mechanical-drive package. It restricts the aerosol fire protection to onshore.
  - Package dimensions, weights and inspection intervals (HGP 25k h, major 50k h) are identical in both. They may have been carried over unchanged.
- **Size-chart list**: the 2025 chart drops "LM2500+/PGT25+ Xtend 9ppm" and "NovaLT5-1".
- **Projects**: 2021 lists Australia LNG and the Norwegian Sea offshore. 2025 lists Australia onshore, US floating LNG and onshore, and petrochemical power in South Korea and the UK.

### 6.2 LM6000 across vendors
- **Output depends on the basis.**
  - The GE Aerospace PC is 46.1 MW and the PG 52.7 MW, as shaft output with no losses at 59 °F (LMA p.1).
  - The GE Vernova PC SAC is 46.5/46.8 MW net, and the Sprint 50.7/51.1 MW. The catalog does not list a "PG" at all. The PF+ variants (54-57 MW) cover the same size slot (CAT p.76-77).
  - Baker Hughes lists PC, PG, PF and PF+ separately (BH25 p.2).
- **PF ratings disagree.** GE Vernova's PF DLE is 45.4/45.3 MW at 43.1/43.5% net (CAT p.76). Baker Hughes's PF power generation figure is 43.3 MWe at 41.2% (BH21 p.5). Differences in auxiliaries, losses and package may explain this, but the sources do not reconcile it.
- **Fleet counts differ** (snapshots from different dates and vendors):
  - more than 1,200 units and 36M h (LMA p.2)
  - more than 1,320 units shipped and 40M h (CAT p.57)
  - more than 1,500 units sold and about 60M h (TMW selector)
  - 1,400 units and 55M+ h (BH25 p.3)
- **Efficiency headlines vary**: "42%" (LMA), "41%" (CAT p.57), "over 42%" (BH25). All are on different bases.
- **Speed**: 3,600 rpm for PC and PF. The PG is 3,850 rpm (LMA) and the PF+ 3,930 rpm (BH25). A power generation unit at 50 Hz would need a gearbox or a different arrangement, which none of these sources explain.

### 6.3 TM2500 conflicts (all GE Vernova documents)
- **Plant turndown**: 35% for both 1x1 and 2x1 (TMF) vs 50% / 25% (CAT p.59, p.76).
- **2x1 RR hot start**: 30 min (TMF) vs 35 min (CAT p.59, p.76).
- **H2 capability**: "Up to 35%" (TMF) vs 75% for the +G4 SAC with package changes (CAT p.59) vs 75% (TMW California case).
- **DLE ratings**: 34.5/34.4 MW, 39.5/39.9% (TMF, CAT) vs 34.2/34.3 MW, 39/39.6% with a 20 MW/min ramp (TMB p.5). TMB is the older edition (03/2025 vs 09/2025).
- **"Waterless" vs the assumptions**: TMB p.5 assumptions say "water injection to 25 ppm NOx", yet the same brochure calls the DLE waterless (TMB p.3). This is probably a copy-paste artifact from a SAC datasheet, so flag it if the line is quoted. TMF and CAT also append the "2PNRH" note to SC-only tables.
- **Headline output**: "~37 MW", "Up to 37 MW" (TMW, TMF, CAT) applies to the SAC at 60 Hz (36.9 MW). The DLE is about 34.5 MW. TMB says ">34 MW" and CAT p.16 says "up to 36 MW".
- **Time to power**: about 14 days install (TMW), under 30 days from park trailer to commissioning, under 3 months from NTP (TMB), 30 days from contract (TMF), under 3 weeks once on site (TMB p.3), and 42 days in the Bahamas case (TMW). These measure different intervals, so define the interval when you narrate.
- **Hours**: TM2500 fleet over 8M h (TMW) vs "over 6 million hours" (CAT p.16). The "140 million hours" figure belongs to the whole LM2500 family (TMB p.2, TMW). TMW says "~140 million accumulated hours" for "mobile aeroderivative ... models", which blurs the two.
- **Access to electricity**: TMB p.2 says 1.3 billion people lack electricity. CAT p.6 and p.9 cite IEA at about 750 million. These are different vintages or definitions. Use the IEA figure with a date.

### 6.4 Catalog-internal inconsistencies
- **GT13E2 2x1 ramp**: 28 MW/min (p.51) vs 36 (p.75).
- **6F.03 bottoming cycle**: "3PRH" (1x1) vs "3PNRH" (2x1) (p.75). The 2x1 start (35 min) is quicker than the 1x1 (45 min) (p.54).
- **9F fleet**: ">450 units" (CAT p.49) vs ">400 units" (TMW selector).
- **Steam turbine output ranges**, p.62 vs p.78:
  - STF-A650 100-300 vs 85-300 MW
  - STF-D600 150-700 vs 180-700 MW
  - STF-A200 50-250 vs 70-220 MW
  - STF-D200 150-400 vs 150-340 MW
  - STF-D600 pressure 180 bar (p.62) vs 185 bar (p.78)
  - Use p.62 or quote "about" ranges.
- **Aero appendix footnotes**: p.76 says the numbers were "updated for 2024" and p.77 says "for 2022".
- **Condenser surface-area conversions** (p.64): "6000 m² (640600 ft²)" and "35000 m² (38000 ft²)" are mis-converted. Use the m² values only.
- **IEA statistics** (p.6): the sentence "coal accounted for 36% of fossil fuels, natural gas ... 22%" is ambiguous. It probably means share of total generation. Avoid quoting it.
- **7F fleet geography**: "~175 GW ... in 11 countries" appears in both CAT p.50 and TMW. It seems low for 950 units but is printed twice, so quote it with care or omit it.

### 6.5 Siemens SGT-800
- **Efficiency headline**: "> 40% simple cycle efficiency" (SGT p.1) vs a table maximum of 40.1% **gross** (SGT p.2). Net would be lower.
- **CC efficiency headline**: "> 58.5%" (SGT p.1) is reached only by the 2x1 upper bound (58.6%). The 1x1 maximum is 58.0%.
- **H2**: the 2017 brochure only says the combustor tolerates "high content of ... hydrogen". The later poster claims 75% vol and a 100% target "latest by 2025" (SGP). The poster's 2025 target date has passed relative to these sources and no document confirms it was met.
- **Market-share and reliability claims** (>60% share, >99.4% reliability) are unaudited vendor statements (SGP).

### 6.6 Marketing claims to label as vendor claims
- "Highest simple cycle efficiency gas turbine in the world" for the LMS100 (CAT p.56).
- 9HA at the heart of "one of the world's most efficient combined-cycle power plants" (CAT p.47).
- Up to $8M/yr saved switching a diesel genset to a gas TM2500 (TMF. CAT p.59).
- "50% lower emissions than diesel generators" (TMB p.3).
- Recip engines' methane slip "almost 150 times that of a gas turbine" (TMW).
- "Several times the operating experience of its competitors combined" (TMW).
- Generator availability "0.38% above the industry average" (CAT p.67).
- Mark VIe DCS "+3.9% availability" vs non-GE DCS, with an assumed $5.2M/yr value (CAT p.70).
- Coal-replacement CO2 percentages (CAT p.7).
- Fleet capacity factor below 40%, and about 700 Mt CO2 displaced if fleets ran at 50% (CAT p.8).
- H2 percentages are capability statements that usually need hardware or package changes (CAT p.59 says so explicitly for the TM2500). Several sources say "by volume" (SGP) and others do not specify.

### 6.7 ISO vs site conditions (and gross vs net)
- **GE Vernova heavy-duty**: net plant, ISO, natural gas. CC at 1.2 inHg once-through condenser. "Actual performance will vary with project-specific conditions and fuel" (CAT p.47-55, p.75).
- **GE Vernova aero**: net, ISO, includes inlet and exhaust losses, excludes BOP (CAT p.56-59, p.76-77. TMF).
- **GE Aerospace LM6000**: 59 °F, sea level, 60% RH, **no inlet or exhaust losses**, average performance (LMA p.1). The chart note says losses of 4/6 inches of water.
- **Baker Hughes**: ISO 15 °C, no inlet or exhaust losses, sea level, 60% RH (BH21 p.5, BH25 p.5).
- **Siemens**: ISO, natural gas. SC is **gross** efficiency. CC is net plant (SGT p.2).
- **Site case**: Algeria TM2500s face 113 °F summer peaks (TMW). Good motivation for the ambient-derate lesson.
- **Course rule**: always put the basis (ISO, gross/net, losses, Hz) on screen next to any number. Do not rank machines across vendors on headline efficiency alone.

---

## 7. Suggested use in the course and estimated depth

| Course module | Use from this group | Depth / screen time |
|---|---|---|
| Intro: what a gas turbine plant is, size ladder | Milestones timeline (CAT p.12). Siemens portfolio ladder (SGT p.2). The "24 MW to 1,600+ MW" span (CAT p.16) | 2-3 min |
| Brayton cycle and pressure ratio | Real PR vs exhaust temperature data across classes (CAT p.75-77. SGT p.2). Heat rate to efficiency conversion example | 3-4 min, one animated scatter |
| Heavy-duty frame classes (B/E, F, HA) and 50 vs 60 Hz | Tables 3.1 and 3.2. 9HA vs 7HA as the 50/60 Hz scaling pair. 6B/6F geared for both | 6-8 min |
| Aeroderivatives vs heavy-duty | Table 3.3. LM6000 architecture (direct-drive LPT, two spools, 5+14 compressor stages, 2+5 turbine stages). LMS100 intercooling. Start times (5-10 min) vs heavy-duty | 6-8 min |
| Mobile and fast power | TM2500 layout and timeline (TMB p.4-5). Install claims, with a defined interval. Cases (TMW) | 3-4 min |
| Combustion and emissions (SAC vs DLE/DLN, AFS) | TM2500 SAC vs DLE trade-off (efficiency up, output down, no water). LM6000 RQM. DLN2.6+/AFS turndown (CAT p.36, p.41). DLN1+ sub-5 ppm (CAT p.39) | 4-5 min |
| Combined cycle and HRSG | CC uplift per model (Table 3.2). HRSG types, harp, OT, prefabrication (CAT p.63). Exhaust-energy teaching point (LMS100 vs SGT-800) | 6-8 min |
| Steam turbines and condensers | 600/200 Series ladder, LSB facts, condenser types (CAT p.61-64) | 3-4 min |
| AC generators | Cooling-method chart and model table, efficiency up to about 99%, PF 0.8/0.85, terminal voltage (CAT p.66, p.78). Generator inspection services (CAT p.22, p.28) | 4-5 min (pairs with notes F) |
| Flexibility (ramp, turndown, starts) | Ramp, turndown and start columns. 1x1 vs 2x1 turndown. Footnote definitions of start times (CAT p.75) | 3-4 min |
| Ratings, ISO vs site, reading a datasheet | Section 6.7. SGT-800 ambient chart. Gross vs net. Vendor-claim literacy (6.6) | 4-5 min. A worthwhile "how to read a spec sheet" episode |
| Upgrades and lifecycle | AGP (+8-13% MW, -2.5% HR), 7F repower, 9EMax, flange-to-flange, inspection intervals (32k FFH, 50k h aero MOH) (CAT p.35-44) | 2-3 min (optional) |
| Decarbonization | H2 plant-impact map (CAT p.9). Ammonia and CCS (CAT p.10). Project examples (CAT p.11, p.13). SGT-800 H2 claims (SGP) | 4-5 min |

**Overall judgment.** CAT is the backbone data source for any lineup or spec visual. Its appendix tables (p.75-78) are internally consistent with the product pages, apart from the few items in 6.4. Use TMF and TMB for the mobile-power story. Use LMA and BH21/BH25 mainly for the LM6000's mechanical architecture, and quote their ratings only with the basis attached. Use SGT/SGP as a non-GE counterpoint and for the best ambient-performance chart in the group. None of these documents covers detailed internal engineering such as blade cooling or combustor physics, so pair them with the textbook-type sources from the other note groups.
