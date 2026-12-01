# Model cheat sheet

The gas turbines and gas engines covered in the course, with their main ratings, roles and inspection intervals.

**Read this first**

- **Rating basis.** Gas turbine figures are ISO conditions (15 °C, sea level, 60% RH, natural gas, LHV) unless marked otherwise. Each figure says whether it is **net** (after plant losses), **gross** (at the generator terminals, no inlet/exhaust losses) or **shaft** power. GE aero package figures are mostly net; Siemens/Omterra figures are gross; engine figures are at the generator terminals with a 5% tolerance. Don't rank units across bases without saying so (A4, B4).
- **50/60 Hz.** Where two numbers are given as "a / b", the first is 50 Hz and the second 60 Hz.
- **Efficiency.** Simple-cycle LHV. Heat rate in Btu/kWh or kJ/kWh as the source prints it. Efficiency = 3,412 ÷ Btu/kWh = 3,600 ÷ kJ/kWh.
- **"—"** means no figure in the course sources. Ask the seller for the datasheet.
- **Source tags** in square brackets are listed at the end. Every rating changes between editions: always note the edition year next to a number.
- These are reference figures, not site ratings or guarantees. Translate to the buyer's site (A4, C5).

---

## 1. Aeroderivatives

| Model | OEM | Type / layout | MW (basis) | Hz / drive | SC eff. / heat rate | Typical role | Inspection intervals | Trader notes |
|---|---|---|---|---|---|---|---|---|
| LM2500 (base) | GE Vernova | CF6-derived; single-spool gas generator + free power turbine; 16-stage compressor | 23.8 / 24.8 gross GT [GE17] | 50 or 60 Hz; PT at 3,600 rpm direct on 60 Hz sets [H1] | 33.9 / 35.1% [GE17] | Industrial power, cogeneration, marine | Hot section ~25,000 h, overhaul ~48,000 h; halved on diesel [GEV] | First at sea 1969. Marine sheets quote shp: don't compare with MW (B2). |
| LM2500+ | GE Vernova | Adds "zero stage": 17-stage compressor; first unit 1998 | ~29 MW genset at 38% (60 Hz) [WIKI] | 50 or 60 Hz | ~38% [WIKI] | Power, cogeneration | As LM2500 [GEV] | 25–30% more power than base [GE06]. Watch for PGT25+ mechanical-drive builds at ~6,400 rpm (B2). |
| LM2500+G4 | GE Vernova | +6% airflow over the +; 17 stages; PR ~24.6 | 34.5 / 37.1 gross GT [GE17] | 50 or 60 Hz | 35.3 / 37.2% [GE17] | Power, mobile (TM2500 DLE), XPRESS core | As LM2500 [GEV] | Known weak spot: stage-1 blade oxidation, esp. wet SAC units (B2). |
| LM2500XPRESS (+G5 DLE) | GE Vernova | Modular package around the G4/G5; 10 modules, ~95% factory-built | 36.3 / 36.8 net [GEV25] | 50 or 60 Hz | 39.0 / 39.5% net [GEV25] | Data-center bridge/prime, grid reserve | As LM2500 [GEV] | 5-min start; 27 site interconnects vs 130+. Install claims (13–30 days) are best cases (B2). |
| TM2500 SAC | GE Vernova | LM2500-family engine on 2 trailers (~28 m), with generator, switchgear and control house | 34.6 / 36.9 net [GEV25]; 2017: 33.6 / 35.9 net, ~31 MW at 30 °C [GE17] | 50 or 60 Hz; 11.5 kV / 13.8 kV generator | 34.8 / 36.4% net [GEV25] | Bridge and emergency power, mobile | As LM2500 [GEV] | Needs water injection for 25 ppm NOx. "Gen 8" is a rental-fleet label, not a GE model (B2). |
| TM2500 DLE | GE Vernova | LM2500+G4 on 2 trailers | 34.5 / 34.4 net [GEV25] | 50 or 60 Hz | 39.5 / 39.9% net [GEV25] | Bridge power, sites without water | As LM2500 [GEV] | 25 ppm NOx with no water; CO 25 vs 57 ppm for SAC (D1). |
| LM6000 PC SAC Sprint | GE Vernova | Two-spool (5+14 compressor stages); LP shaft drives generator; no free PT | 50.7 / 51.1 net [GEV25]; marine PC 46.1 MW shaft [LMA] | 60 Hz direct at 3,600 rpm; 50 Hz needs gearbox | 39.6 / 39.7% net [GEV25] | Peakers, cogeneration, small CC | Borescope every 4,000 h / 450 cycles / annually [GE10]; hot section ~25,000–30,000 h, major ~50,000–60,000 h [VBR] (GE/BH: 25,000 / 50,000 [BH21]) | Water injection, 25 ppm NOx; needs demin water. Mariposa, Orange Grove, La Luz, Pico all use it (E1). |
| LM6000 PD (SPRINT) | GE | As PC, DLE combustor | Up to 50.0 MW ISO with SPRINT [GE08]; site guarantee 47,925 kW at 89.8 °F with inlet chilling [GE08] | 60 Hz direct | 8,355 Btu/kWh at site [GE08] | Peakers, data-center bridge | As PC | DLE 25 ppm. SPRINT ~22 gpm demin water; can erode stage-0 blades (~55,000 h) (B3). |
| LM6000 PF DLE | GE Vernova | As PC, DLE 1.5 combustor | 45.4 / 45.3 net [GEV25]; BH packaging 43.3 MWe [BH21] | 60 Hz direct at 3,600 rpm | 43.1 / 43.5% net [GEV25] | Peakers, data centers | As PC | 15 ppm NOx. Only 31 sold by early 2010 (E1). DLE turndown 50% vs 25% for SAC (B3). |
| LM6000 PF+ (DLE Sprint) | GE Vernova | Faster LP spool (3,930 rpm) | 57.0 / 56.9 net [GEV25]; BH 52.5 MWe [BH25] | Gearbox at either frequency | 41.0% net [GEV25] | Peakers, CC, data centers | As PC | 25 ppm NOx. Sometimes sold as VELOX. 1x1 CC ~75.8 MW at 54.9% [GG25]. |
| LM6000 PG / PH | GE | Same core, LP spool at 3,930 rpm; PG = SAC, PH = DLE | ~55–60 MW [GE10] | Gearbox at either frequency [GE10] | — | Peakers, repowering | As PC | >93% part commonality with PC [GE10]. One more component (gearbox) to inspect (B3). |
| PE6000 | ProEnergy | Retired CF6-80C2 airline cores, overhauled, with new LP parts | ~48 MW [PE]; 48,972 kW net at HV bushings [PE] | 60 Hz | — | Data-center bridge power | — | 75 packages built since 2020 (B3). Different basis from a gross terminal rating (B8). |
| LMS100 PA+ | GE Vernova | Intercooled; 6FA-based LP compressor + intercooler + CF6-based supercore; 5-stage PT | 112.9 / 115.8 net [GEV25]; 2017: 118 gross GT vs 115 net plant [GE17] | 50 or 60 Hz, PT direct, no gearbox | 43.0 / 43.9% net [GEV25]; 7,935 Btu/kWh at 50 Hz [GE-LMS] | Peakers, cycling plants | Hot section 25,000 h, overhaul 50,000 h, fired hours with no start multipliers [GE-LMS] | 8-min start; ramp 50 MW/min (sheets printing 500 are a typo). Cool exhaust (~415 °C): 1x1 CC only ~137 MW at 52%. GE-only support (D3). |
| SGT-A35 (RB211; OGT-A35) | Siemens / Omterra | Two-spool gas generator (GT61, GT62) + free PT | GT61: 33.7 DLE / 34.5 gross; GT62: 31.8 DLE / 32.1 gross [SE26] | High-speed PT + gearbox, or 3,600 rpm direct-drive PT for 60 Hz | GT61: 39.1–39.4% gross, 9,137–9,199 kJ/kWh [SE26] | Offshore, pipeline, bridge power | Gas generator swap on site ≤24 h [SE26]; >3 years base load between overhauls (RR, via broker) [SW] | No hot lockout. >900 sold. DLE 25 ppm. Ask for module pedigree, IP-compressor borescope, offshore salt history, controls (B4). |
| SGT-A65 (Trent 60) | Siemens / Omterra | Three-shaft | 59.6–70.8 gross [SE19] | 3,000 / 3,600 direct | 41.3–43.8% gross [SE19] | Peakers, fast reserve | — | Cold start to full power <7 min (vendor) [SE19]. |
| SGT-A45 mobile | Siemens / Omterra | A65 core without LP compressor; 3 trailers | 41.0 / 44.0 gross; ~39.3 / 39.6 at 30 °C [SE19] | 3,000 / 3,600 | 38.9 / 40.4% gross [SE19] | Mobile power | — | Water injection for NOx (B4). |
| SGT-A05 (Allison 501-K) | Siemens / Omterra | Small aero | 4.0–5.8 gross [SE19] | Geared (14,200–14,600 rpm output) | 29.7–33.2% gross [SE19] | Small power, black start | — | Full power in ~60 s [SE19]. |
| FT8 MOBILEPAC | Mitsubishi Power Aero | JT8D-derived; free PT at generator speed; 2 trailers | 28.5 / 30.9 [MHI] | Dual frequency, no gearbox | 34.7 / 36.7% [MHI] | Mobile and emergency power | Fixed 25,000 h hot section (users call it outdated for cycling) [E] | Water injection, not DLE. 10-min cold start. >150 delivered [MHI]. |
| FT4000 SWIFTPAC 70 / 140 | Mitsubishi Power Aero | PW4000-derived; 1 or 2 engines on one generator | 70.2 / 71.9 (one engine); 140.5 / 144.2 (two) [MHI] | 3,000 / 3,600 direct | 40.4 / 41.5%; 40.5 / 41.6% [MHI] | Peakers | — | 140 MW figure is with water injection and inlet cooling [MHI]. |

## 2. Industrial turbines

| Model | OEM | Type / layout | MW (basis) | Hz / drive | SC eff. / heat rate | Typical role | Inspection intervals | Trader notes |
|---|---|---|---|---|---|---|---|---|
| SGT-400 (OGT-400) | Siemens / Omterra | Twin shaft; can-annular DLE | 12.9 or 14.3 gross [OMT26] | 50/60 Hz via gearbox | 35.0 / 35.6% gross; 10,294 / 10,103 kJ/kWh [OMT26] | Industry, oil and gas, CHP | — | NOx <10 ppm. Mechanical-drive shaft ratings are higher (B4). |
| SGT-600 (OGT-600) | Siemens / Omterra | Twin shaft; ex-ABB GT10 | 24.5 gross [OMT26] | 50/60 Hz via gearbox | 33.6% gross; 10,720 kJ/kWh [OMT26] | Industry, oil and gas, CHP | — | Ask which DLE generation: older <25 ppm, current 9 ppm or less. Low gas pressure 24.5 bar(a). 363 sold (B4). |
| SGT-700 (OGT-700) | Siemens / Omterra | Twin shaft; derived from SGT-600; same 18.8 × 4.6 m package | 32.6 or 35.2 gross [OMT26] | 50/60 Hz via gearbox | 36.8 / 38.0% gross; 9,778 / 9,466 kJ/kWh [OMT26] | Industry, oil and gas, CHP | — | Mechanical drive 36.2 MW shaft vs 35.2 genset. Package ~170 t. 165 sold (B4). |
| SGT-750 | Siemens / Omterra | Twin shaft, free high-speed PT | 39.8 gross [SE19] | Geared (6,100 rpm) | 40.3% gross; 8,922 kJ/kWh [SE19] | Industry, CHP, CC | TBO printed as 34,000 / 68,000 OH and 45,000 / 90,000 OH; layout unclear [SE19] | NOx <9 ppm (B4). |
| SGT-800 (OGT-800 expected) | Siemens / Omterra | Single shaft, two bearings; 15-stage compressor; ex-ABB GTX100 | 45 / 50 / 56 / 57 / 62 gross (2023) [SE23]; older 47.5–54 [SE19] | 50/60 Hz via gearbox (turbine ~6,600 rpm) | 38.4–41.1% gross; 62 MW: 8,759 kJ/kWh [SE23] | Industry, CHP, CC, data centers | Up to 60,000 EOH between majors; 48-h core exchange (vendor) [OMT26] | Ask which rating. NOx ≤15 ppm to 54 MW, up to 20 at 57 MW. 2x1 CC 182 MW at ~60.6% gross (2025) [SE25]. Single-lift package ~305 t. |
| Taurus 60 / 65 / 70 | Solar Turbines (Caterpillar) | Single shaft (genset) | 5.67 / 6.5 / 8.18 (or 7.965) MWe [SOL] | 50/60 Hz via epicyclic gearbox (1,500 / 1,800 rpm) | 11,430 / 10,945 / 10,505 kJ/kWh (≈31.5 / 32.9 / 34.3%) [SOL] | Oil and gas, industry | — | Taurus 70 shows two outputs on two Solar pages (B5). |
| Mars 100 | Solar Turbines | Two-shaft only | 11.35 MWe [SOL] | 50/60 Hz via gearbox | 10,935 kJ/kWh (≈32.9%) [SOL] | Oil and gas | — | Often ex-compressor drive (B5). |
| Titan 130 | Solar Turbines | Single shaft (genset); 14-stage compressor, PR ~17:1 | 16.53 MWe current; older sheets 15.0 [SOL] | 50/60 Hz via gearbox; 4-pole salient-pole generator | 10,160 kJ/kWh (≈35.4%) [SOL] | Data centers (SMT-130, PGM130), oil and gas | — | SoLoNOx (14 injectors) or conventional (21). PGM130 "~90 s to full load" is a marketing claim (B5). |
| Titan 250 | Solar Turbines | Two-shaft only; 16-stage, PR 24:1 | 23.1 MWe [SOL] | 50/60 Hz via gearbox | ~39% (heat-rate labels muddled on sheets) [SOL] | Data centers, oil and gas | — | SoLoNOx 9, 15 or 25 ppm. First unit 2009 on a pipeline compressor (B5). |
| Titan 350 | Solar Turbines | Two-shaft only; introduced 2022 | 34 or 38 MWe (35 / 39 are shaft ratings) [SOL] | 50/60 Hz via gearbox | 9,130 / 8,965 kJ/kWh (≈39.4 / 40.2%) [SOL] | Data centers (e.g. xAI Southaven) | — | SoLoNOx 9, 15 or 25 ppm; low emissions only above roughly half load (B5). |
| H-25 | Mitsubishi Power | Single shaft, 7,280 rpm, gearbox | 41.0 [MHI] | 50/60 Hz via gearbox | 36.2%; 9,949 kJ/kWh [MHI] | Industry, CHP, CC | — | 22-min start. Older listings may be a ~29.9 MW build: check the plate [MHI]. |

Solar figures come from Solar's product pages as indexed online (downloads were blocked). Check the current datasheet before quoting (B5).

## 3. Heavy-duty frames

GE figures: GE Vernova catalog 10/2025, simple cycle, net, ISO [GEV25]. Siemens figures: 2019 portfolio, gross, ISO [SE19] unless marked. Intervals: GE GER-3620P (2021), factored hours / starts, whichever comes first, for current hardware on gas at base load [GER].

| Model | OEM | Class | MW (basis) | Hz / drive | SC eff. / heat rate | Typical role | Inspection intervals (CI · HGP · major) | Trader notes |
|---|---|---|---|---|---|---|---|---|
| 6B.03 | GE Vernova | B / E | 45 net | 50/60 Hz, geared | 33.4%; 10,216 Btu/kWh | Industry, cogeneration | 12,000 h/450 s (DLN) · 32,000/1,200 (PIP hardware) · 64,000/2,400 [GER] | >1,100 built. For unknown hardware assume shorter intervals (24,000 · 48,000) [GER]. |
| 6F.03 | GE Vernova | F | 88 net (2017: 82) | 50/60 Hz, geared | 36.8%; 9,277 Btu/kWh | Industry, CHP, CC | 24,000/900 · 24,000/900 · 48,000/2,400 [GER] | One of only two geared GE frames (with 6B). |
| 7E.03 | GE Vernova | E | 90 net | 60 Hz direct | 33.8%; 10,107 Btu/kWh | Utility, industry | 12,000/450 (DLN) · 32,000/1,200 (PIP) · 64,000/2,400 [GER] | Older 7EAs offered as refurbished plants (B6). |
| 9E.03 / 9E.04 | GE Vernova | E | 132 / 147 net | 50 Hz direct | 34.3% / 36.9%; 9,960 / 9,238 Btu/kWh | Utility, industry; many fuels | 9E.03: 12,000/450 · 32,000/900 (AGP) · 64,000/2,400; 9E.04: 32,000/900 · 32,000/900 · 64,000/1,800 [GER] | 50 Hz only. GE says >52 fuel types (B6). |
| 7F.04 / 7F.05 | GE Vernova | F | 201 / 239 net | 60 Hz direct | 38.5% both; 8,873 / 8,871 Btu/kWh | Utility CC, mid-merit | 7F.03: 24,000/900 · 24,000/900 · 48,000/2,400; 7F.04: 32,000/950 · 32,000/1,250 · 64,000/2,500; 7F.05 as 7F.03 [GER] | Workhorse: first in 1990, >950 installed. Ask for wheel-slot revision history (cracking on original design) (B6, D3). |
| 7HA.01 / .02 / .03 | GE Vernova | H | 290 / 384 / 430 net | 60 Hz direct | 42.0 / 42.6 / 43.3%; 8,120 / 8,009 / 7,884 Btu/kWh | Utility CC, large IPP | .01: 25,000/900 · 25,000/900 · 50,000/1,800; .02: 25,000/720 · 25,000/720 · 50,000/1,440 [GER] | 7HA.03: 10 min to full load, 75 MW/min; 1x1 CC 640 MW at 63.9% [GEV25]. New units sold as slots years ahead (B6). |
| 9HA.01 / .02 | GE Vernova | H | 448 / 571 net | 50 Hz direct | 42.9 / 44.0%; 7,960 / 7,740 Btu/kWh | 50 Hz utility CC | As 7HA.01 / .02 [GER] | Can't serve a 60 Hz grid in practice (C4). |
| SGT6-2000E | Siemens / Omterra | E | 117 gross | 60 Hz direct | 35.4%; 10,169 kJ/kWh | Utility, industry | — | Two silo combustors (B6). |
| SGT6-5000F | Siemens / Omterra | F | 215 / 260 gross | 60 Hz direct | 39.5 / 40.0% | Utility CC, peaking | — | Up to 40 MW/min; NOx ≤9 ppm [SE19]. |
| SGT6-8000H | Siemens / Omterra | H | 310 gross | 60 Hz direct | >40% | Utility CC | — | ~289 t before the generator (B6). |
| SGT6-9000HL | Siemens / Omterra | HL | 405 gross (2019) [SE19]; ~440 (2026, via greengas) [GG26] | 60 Hz direct | 42.6%; 8,451 kJ/kWh | Utility CC, now peaking too | 33,000 EBH / 1,250 equivalent starts [SE19] | 85 MW/min ramp; key vanes/blades replaceable without lifting the cover. 420 MW HL peaker in Oklahoma, due 2029 (B6). |
| SGT5-4000F / 8000H / 9000HL | Siemens / Omterra | F / H / HL | 329 / 450 / 593 gross | 50 Hz direct | 41.0 / >41 / 42.8% | 50 Hz utility CC | HL: 33,000 EBH / 1,250 ES [SE19] | 50 Hz only. SCC5-9000HL >64% CC (2025, gross) [SE25]. |
| J-class | Mitsubishi Power | J | — | 50 and 60 Hz models | — | Very large utility CC | — | New deliveries around 2031 (executives' statements). Joetsu CC record 63.62% (2022) (B6). |

## 4. Reciprocating gas engines

Generator-terminal ratings with about 5% tolerance (B7).

| Model | OEM | Type / layout | MW (basis) | Hz / drive | Efficiency / heat rate | Typical role | Overhaul intervals | Trader notes |
|---|---|---|---|---|---|---|---|---|
| 34SG (12V / 16V / 20V) | Wärtsilä (Finland) | 4-stroke lean-burn spark-ignited; 340 mm bore | 5.84 / 7.83 / 9.80 at 50 Hz; 5.58 / 7.49 / 9.39 at 60 Hz [WRT] | 750 rpm (50 Hz) / 720 rpm (60 Hz), direct | 48.0–48.9%; 20V: 7,363 / 7,374 kJ/kWh [WRT] | Peaking, grid balancing, data centers | — (no public figure in sources) | Grid in 30 s, full load <2 min fast start. NOx basis 90 ppm: needs SCR in the US. Upgrade of up to 20% exists, so older units may carry a different rating (B7). |
| 34SG Balancer (20V) | Wärtsilä | Power-optimised 34SG | 10.78 / 10.37 [WRT22] | 750 / 720 rpm | 47.6 / 47.5%; 7,560 kJ/kWh [WRT22] | As 34SG | — | ~10% more output for ~1.3 points less efficiency. Ships ~136 t (B7). |
| 50SG (18V) | Wärtsilä | 500 mm bore | 18.43 / 18.88 [WRT22] | 500 / 514 rpm | 50.2 / 50.0%; 7,165 / 7,207 kJ/kWh [WRT22] | Large plants | — | Gains slightly at 60 Hz. ~377 t: heavy-haul (B7). |
| B36:45 V20 (AG1 / AG2) | Bergen Engines (Norway; Langley) | Medium-speed gas engine | 11.2 (AG1) / 12.5 (AG2) MWe [BRG26] | 720 rpm (60 Hz) / 750 rpm (50 Hz) | — ("up to 50%" is a 2018 family claim) [RR18] | Data centers (Liberty, Crusoe) | Up to 60,000 h before first major [H5] | No current public datasheet: ask the seller. Bundled with Piller UPS and Marelli alternators (B7). |
| J620 | INNIO Jenbacher (Austria) | V20, 1,500 rpm, pre-chamber | 3.35–3.51 / up to 3.49 [JEN26] | 50 Hz direct; 60 Hz via gearbox | 44.8–45.8%; 8,036 kJ/kWh (std) [JEN26] | Small plants, CHP | Up to 60,000 h before first major [JEN26] | ~37 t genset. |
| J920 FleXtra | INNIO Jenbacher | 20-cyl, 1,000 rpm (50 Hz); 3 modules | 10.6 / 9.5 [JEN26] | 50 / 60 Hz | Up to 48.7% [JEN26] | Data centers (Oracle/VoltaGrid), CHP | Majors at 60,000–80,000 h [H5] | Loses ~10% at 60 Hz. Start 2–5 min depending on version (B7). |
| G3516 Fast Response | Caterpillar | High-speed gas genset | — | — | — | Data-center prime/backup | Cat large engines: top-end ~20,000 h, major ~80,000 h (secondhand) [H5] | ~7 s zero to full load (advertised) [H5]. 2 GW for one West Virginia campus (B7). |

---

## Source tags

| Tag | Source (as recorded in the course notes) | Basis / date |
|---|---|---|
| BH21 / BH25 | Baker Hughes LM6000PF (2021) and LM6000PF+ (2025) overviews (notes G §2.4) | ISO, no losses |
| BRG26 | Powertrain International on Liberty/Bergen, May 2026; Piller news (index only) (H1 §5.3) | MWe |
| E | Course note E_om_outages.md (user-group comments) | — |
| GE06 | GE LM2500 evolution backgrounder, 2006 (H1 §3.2) | Shaft, marine |
| GE08 | 2008 GE LM6000 PD SPRINT contract for Peru, SEC filing (D §2.2) | ISO and stated site conditions |
| GE10 | GE LM6000 engine session deck, 2010 (D §2.2) | — |
| GE17 | GE Gas Power Systems product catalog, 2017 (D §2.2, 2.3, 2.9) | GT gross or plant net, as marked |
| GE-LMS | GE Vernova LMS100 factsheet and 2025 sheet (D §2.1, A4) | Net ISO |
| GER | GE GER-3620P, Heavy-Duty GT O&M Considerations, rev. P, 2021 (H4 §1.2) | Factored hours / starts, gas, base load |
| GEV | GE Vernova statement on LM intervals (H2 §5) | Typical, not guaranteed |
| GEV25 | GE Vernova "Gas Power Products and Services" catalog, 10/2025, and TM2500 factsheet 09/2025 (G §3.1, 3.3) | Net, ISO, natural gas |
| GG25 / GG26 | Green Gas Turbines, citing GE 09/2025 factsheet and Siemens (D §2.8, 4.1) | As cited |
| H1, H5 | Course research sheets H1_models.md and H5_datacenter.md (secondhand trade-press figures) | As stated there |
| JEN26 | INNIO Jenbacher J620 and Type 9 pages, 2026 (H1 §5.4–5.5) | Generator terminals, +5% tolerance |
| LMA | GE Aerospace LM6000 marine datasheet, 2025 (G §2.4) | Shaft, 59 °F, no losses |
| MHI | Mitsubishi Power FT8, FT4000 and H-25 pages, downloaded Nov 2026 (H1 §4) | ISO base |
| OMT26 | Omterra (ex-Siemens Energy) product pages, 2026 (H1 §2; H4) | Gross, ISO |
| PE | ProEnergy figures as cited in B3 and B8 (H2 §8) | 48,972 kW net at HV bushings |
| RR18 | Rolls-Royce B36:45 launch release, 2018 (H1 §5.3) | Marketing claim |
| SE19 | Siemens gas turbine portfolio, 2019 (D §2.6–2.8, 4.1) | Gross, ISO |
| SE23 | Siemens Energy SGT-800 poster, 2023 (D §2.5) | Gross, ISO |
| SE25 | Siemens Energy combined-cycle technical data, 2025 (D §2.5, 2.8) | Gross |
| SE26 | Siemens/Omterra SGT-A35 page, 2026 (D §2.4) | Gross, ISO, no intake/exhaust loss |
| SOL | Solar Turbines product pages, undated, index only (H1 §1) | MWe, ISO; check current datasheet |
| SW | SecondWatt broker dossier on RB211 (D §2.4) | Broker source |
| VBR | VBR Turbine Partners LM6000 page, accessed 2026 (H4 §2.1, H2 §7) | Vendor; secondhand OEM guidance |
| WIKI | Wikipedia, LM2500 (citing GE data sheets) (H1 §3.2) | Secondary |
| WRT / WRT22 | Wärtsilä 34SG page (2026) and 34SG Balancer / 50SG leaflets (2022) (H1 §5.1–5.2) | Generator terminals, 25 °C air, 5% tolerance |

## Gaps (no figure in the course sources)

- Bergen B36:45 heat rate, start time, footprint and weight.
- Wärtsilä 34SG and Bergen overhaul intervals.
- Mars 100, Titan 350, Taurus 60/65 pressure ratios; current Solar start times.
- Inspection intervals for the Siemens industrial range (other than SGT-800 and SGT-750) and Solar.
- LM6000 PG/PH current ratings and efficiency.
- Mitsubishi J-class ratings.
- Caterpillar G3516 rating.
