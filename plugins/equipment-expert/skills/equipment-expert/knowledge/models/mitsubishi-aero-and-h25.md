---
id: models/mitsubishi-aero-and-h25
title: Mitsubishi Power aeroderivatives (FT8 MOBILEPAC / SWIFTPAC, FT4000 SWIFTPAC) and the H-25 (plus ex-Hitachi H-50 / H-80)
type: model
covers: [FT8, FT8 MOBILEPAC, FT8 SWIFTPAC, FT4000, FT4000 SWIFTPAC 70, FT4000 SWIFTPAC 140, H-25, Mitsubishi Power Aero, PW Power Systems, Pratt & Whitney, JT8D, PW4000, Hitachi H-25, H-50 AHAT, H-80]
as_of: 2026-11
related: [models/ge-lm2500-tm2500, models/siemens-aero, models/heavy-duty-non-ge, models/siemens-industrial, concepts/emissions, concepts/maintenance-and-life, cases/data-center-projects, cases/transactions-and-offers, data/model-ratings]
---

# Mitsubishi Power aeroderivatives and the H-25

Mitsubishi offers two aeroderivative families inherited from Pratt & Whitney (the about 30 MW FT8 and the 70/140 MW FT4000) and the 41 MW single-shaft H-25 industrial machine inherited from Hitachi. Large Mitsubishi J-class frames are in [models/heavy-duty-non-ge](heavy-duty-non-ge.md). All Mitsubishi aeros use **water injection** for NOx, not DLE, so they need demineralised water. Mitsubishi is a Japanese OEM, which fits a "no Chinese-made equipment" rule; still confirm the packaging location of each unit.

## At a glance

| Model | MW (basis) | Hz / drive | Efficiency / heat rate | Combustor, NOx | Start | Role | Source | Label |
|---|---|---|---|---|---|---|---|---|
| FT8 MOBILEPAC | 30,941 kW (30.9 MW, 60 Hz) / 28,528 kW (28.5 MW, 50 Hz), ISO base | Dual frequency; free PT at generator speed 3,000/3,600 rpm, no gearbox | 36.7%, 9,825 kJ/kWh (60 Hz); 34.7%, 10,376 kJ/kWh (50 Hz) | Cannular; water injection | 10 min cold to full power | Mobile and emergency power | Mitsubishi Power Aero, FT8 MOBILEPAC page, undated, downloaded 11/2026 | [OEM] |
| FT4000 SWIFTPAC 70 (one engine) | 71,928 kW (71.9 MW, 60 Hz) / 70,154 kW (70.2 MW, 50 Hz), ISO base | Free PT 3,000/3,600 rpm direct, no gear | 41.5%, 8,686 kJ/kWh (60 Hz); 40.4% (50 Hz) | Annular; water injection | 10 min cold to full power | Peakers | Mitsubishi Power, FT4000 SWIFTPAC page, undated, downloaded 11/2026 | [OEM] |
| FT4000 SWIFTPAC 140 (two engines, one generator) | 144,243 kW (144.2 MW, 60 Hz) / 140,500 kW (140.5 MW, 50 Hz), **with water injection and inlet air cooling** | as above | 41.6% (60 Hz); 40.5% (50 Hz) | Annular; water injection | 10 min | Peakers | as above | [OEM] |
| H-25 | 41.0 MW, ISO base, simple cycle | Single shaft, 7,280 rpm, gearbox; 50/60 Hz | 36.2% LHV; 9,949 kJ/kWh | 10 combustion cans; NOx 15 ppm, CO 9 ppm @15% O2 | 22 min (simple cycle); 55 min (CC) | Industry, CHP, CC | Mitsubishi Power, H-25 Series page, undated, downloaded 11/2026 | [OEM] |
| H-25 (older build) | about 29.9 MW | — | — | — | — | — | Hitachi brochure, index only | [unverified] |

## Identity and variants

### Corporate lineage
- **FT8:** developed in the 1980s by Pratt & Whitney as a derivative of the **JT8D** airliner engine; launched 1991 — Mitsubishi Power Aero company history page, undated, index only [OEM].
- **FT4000:** gas generator derived from the **PW4000**, stated as more than 90% common — same source [OEM].
- **Ownership:** MHI bought Pratt & Whitney Power Systems in **May 2013** and renamed it PW Power Systems; it became **Mitsubishi Power Aero LLC in April 2021** — same source [OEM]. Older paperwork and rental fleets still say "Pratt & Whitney FT8 MobilePac" (e.g. Construction Briefing, 03/2025).
- **H-25:** comes from the Hitachi line; MHI and Hitachi merged their thermal businesses in **2014**. Mitsubishi's Americas page rounds it to "40 MW class" — Mitsubishi Power pages, index only [OEM].

### Variants and naming traps
- **FT8 MOBILEPAC** = trailer-mounted FT8 (two trailers). **FT8 SWIFTPAC** = the fixed (non-trailer) FT8 package, single or twin engine; its spec table did not extract (gap) — course research note H1 §4.2.
- **FT4000 SWIFTPAC 70** = one engine; **SWIFTPAC 140** = two gas generators driving one double-ended generator. Mitsubishi calls the 140 the "most powerful aero-derivative package available in its class" [vendor-claim]. The 140 MW figure is stated "with water injection, inlet air cooling", so it is not comparable with a dry ISO rating.
- **H-25 builds:** current 41.0 MW; an older Hitachi brochure shows about 29.9 MW, and a Turbomachinery article mentions an uprate to 42 MW (both index only) [unverified]. Older listings may be a much smaller H-25 build: check the rating plate.

## Design and package

### FT8 MOBILEPAC
| Item | Figure | Source | Label |
|---|---|---|---|
| Layout | Cannular combustor; free power turbine at generator speed (3,000/3,600 rpm), no reduction gear | FT8 MOBILEPAC page, downloaded 11/2026 | [OEM] |
| Start system | Hydraulic start; no turning gear needed | same | [OEM] |
| Package | Two trailers (power and control), in-line or parallel; footprint 80 × 54 ft in parallel; air-transportable | same | [OEM] |
| Exhaust flow | 92 kg/s | same | [OEM] |
| Dual frequency | One unit can run at 50 or 60 Hz | same | [OEM] |

### FT4000 SWIFTPAC
- Annular combustor; free power turbine at 3,000/3,600 rpm; no reduction gear — FT4000 SWIFTPAC page, downloaded 11/2026 [OEM].
- Twin layout: two gas generators drive one double-ended generator. Mitsubishi says this lowers cost and area per MW, and recommends a **separate HRSG and SCR for each engine** — same source [OEM].

### H-25
| Item | Figure | Source | Label |
|---|---|---|---|
| Rotor | Single rotor (single shaft), cold-end drive | H-25 Series page, downloaded 11/2026 | [OEM] |
| Compressor | 17 stages | same | [OEM] |
| Combustor | 10 combustion cans | same | [OEM] |
| Turbine | 3 stages | same | [OEM] |
| Speed | 7,280 rpm rated, so a gearbox drives the generator; that is how it serves 50 and 60 Hz | same | [OEM] |
| Exhaust | 114 kg/s at 569 °C (suits CHP and combined cycle) | same | [OEM] |

The H-25 is often called an "industrial heavy-duty" machine (single shaft, cans, heavy construction) even though it is geared like an industrial turbine (course research note H1 §4.4).

## Performance details

| Item | FT8 MOBILEPAC | FT4000 SWIFTPAC | H-25 | Source | Label |
|---|---|---|---|---|---|
| Start | 10 min cold to full power | 10 min cold to full power | 22 min simple cycle; 55 min CC | Mitsubishi pages, downloaded 11/2026 | [OEM] |
| Turndown | — | — | 50% | H-25 page | [OEM] |
| Ramp | — | — | 3.4 MW/min | H-25 page | [OEM] |
| Combined cycle | — | Separate HRSG/SCR per engine recommended | 1-on-1 60.1 MW at 54.0%; 2-on-1 121.4 MW at 54.5% | Mitsubishi pages | [OEM] |

- The H-25's 22-minute start compares with 10 minutes for the FT8/FT4000 and 5 minutes for the LM2500XPRESS: much slower than an aero (course research note H1 §4.4) [course-synthesis].
- Dual-frequency aeros still have different ratings at 50 and 60 Hz (FT8: 28.5 vs 30.9 MW; FT4000: 70.2 vs 71.9 MW) because the power turbine runs at a different speed (course synthesis).

## Emissions and fuel

| Item | Figure | Source | Label |
|---|---|---|---|
| FT8 / FT4000 NOx control | Water injection (not DLE); needs demineralised water | Mitsubishi pages, 11/2026 | [OEM] |
| Water demand in data-center use | SemiAnalysis names the FT8 MobilePac as a water-injected mobile aero, creating a continuing water demand that DLE avoids | SemiAnalysis, 10 Sep 2026 | [analyst] |
| H-25 | NOx 15 ppm, CO 9 ppm @15% O2 | H-25 Series page, 11/2026 | [OEM] |
| H-25 fuels | Natural gas, off-gas, light oil, kerosene, bio-ethanol | same | [OEM] |
| MHI hydrogen (company level) | Diffusion up to 100% H2; DLN about 30%; multi-cluster combustor 100% (target 2024); MHI "100% by 2025" target | NETL H2/NG turbine review, 08/2022, p.14–21 | [gov] |

- GE claims its LM2500XPRESS is the only aero with dual-fuel DLE meeting 15 ppm [vendor-claim]; the FT8 and FT4000 use water injection, so a buyer without water, or with a strict permit, will need SCR plus a water treatment plant (course synthesis; see [concepts/emissions](../concepts/emissions.md)).
- Recommended: one SCR per FT4000 engine (Mitsubishi) [OEM].

## Maintenance and life

| Item | Figure | Source | Label |
|---|---|---|---|
| FT8 hot-section interval | Fixed 25,000 h; users say this is outdated for peaking and cyclic plants and want cycle-based intervals | FT8 Users Group 2024, reported in COMBINED CYCLE Journal No. 81, 2025, p.86 | [trade-press] |
| Inspection ladder offered | Baseload Power offers interval-based inspections from 8,000 to 100,000 operating hours for FT8, LMS100, LM6000 and LM2500 | CCJ No. 81, 2025, p.90 | [trade-press] |

**Known issues (FT8 Users Group 2024, CCJ No. 81, 2025, p.84–92)** [trade-press]:
- Compressor: inlet icing, airfoil fatigue, stage 8 and stage 9 blade failures. Users recommend strict policies after surge events.
- Bearings and seals: carbon oil seals and bearings wear, leak and coke, blocking oil flow. Poor lubrication during synchronous-condenser operation (windmilling) caused rotor lock-ups and tie-rod failures. Fixes: SSS clutches, supplemental lube, and replacing seals at every hot-section inspection.
- Generator inspections: leave dirt in place at the first inspection (it is diagnostic); end-winding resonance "bump" test with a calibrated hammer; EL CID for lamination shorts; DC leakage and polarization index; stress-corrosion cracking of rotor retaining rings made of 4340 steel on EM generators (these are not the 18-5/18-18 non-magnetic rings EPRI discusses).
- Controls upgrade case: AVR upgrade (Brush A30 to A3100) and SEL 700G synchronizer, planned at 37 days, done in 14.
- A 2011 Brush electrical data sheet filed with CAISO in a Pratt & Whitney Power Systems comment on reactive power is a template for an FT8-class generator nameplate (course research note H3) [OEM-old].

Mitsubishi publishes no H-25 or FT4000 intervals in the inputs (gap).

## Fleet, market and value

| Item | Figure | Source | Label |
|---|---|---|---|
| FT8 MOBILEPAC fleet | Launched 2004; over 150 units delivered, including Algeria 54 units (2013–2015) and Mexico 10 units (2022–2024) | FT8 MOBILEPAC page, 11/2026 | [OEM] |
| FT4000 first US contract | 120 MW simple-cycle unit, August 2013 | MHI history page, index only | [OEM] |
| H-25 fleet | Over 12.5 million commercial operating hours (as of 01/2025) | H-25 Series page, 11/2026 | [OEM] |
| Rental fleet deal | APR Energy fleet of 20 GE TM2500s and 10 Pratt & Whitney FT8 MobilePacs, about 850 MW, changed hands in a deal completed 31 Dec 2024; Duos/New APR deployed it at data centers; price not stated; buyer/seller account muddled (Atlas Corp and Fortress Investment Group both named) | Construction Briefing, 26 Mar 2025 | [trade-press] |

- Mobile rental terms of 2–5 years are typical for bridge power (course research note H5 §6); FT8 MobilePacs come back to market when bridge contracts end (course synthesis; see [cases/transactions-and-offers](../cases/transactions-and-offers.md)).
- No FT8, FT4000 or H-25 price signal in the inputs (gap). General aero signals: [data/prices](../data/prices.md).

## Buyers and real projects

| Project | Equipment | Outcome | Source | Label |
|---|---|---|---|---|
| Oracle Project Jupiter, Doña Ana County, New Mexico (West microgrid) | 34 GE TM2500 + 20 Mitsubishi FT8 (54 turbines, about 1,677 MW), filed 17 Nov 2025, sized as a "synthetic minor" just under the 250 t/yr major-source line | After 7,155 public comments, withdrew 27 Apr 2026 and switched to Bloom fuel cells; NM Supreme Court stayed the air-permit proceeding 23 Aug 2026 | SemiAnalysis, 10 Sep 2026 | [analyst] |
| APR / New APR data-center deployments | 10 FT8 MobilePacs (with 20 TM2500s) | Deployed at data centers | Construction Briefing, 26 Mar 2025 | [trade-press] |
| Algeria | 54 FT8 MOBILEPACs, 2013–2015 | Delivered | Mitsubishi FT8 page | [OEM] |
| Mexico | 10 FT8 MOBILEPACs, 2022–2024 | Delivered | Mitsubishi FT8 page | [OEM] |
| US | FT4000, 120 MW simple cycle | First US contract, 08/2013 | MHI history page, index only | [OEM] |

Data-center model lists in 2024–2026 repeatedly include the Mitsubishi FT8 (course research note H5 §8). Canonical project file: [cases/data-center-projects](../cases/data-center-projects.md).

### Other ex-Hitachi machines named in the inputs
| Model | Figure | Source | Label |
|---|---|---|---|
| Hitachi H-80 | 99.3 MW; PM2.5 about 0.8 kg/h (vendor example) | BC Ministry of Environment / SNC-Lavalin turbine emissions report, 2013, p.17 | [gov] |
| MHPS Smart AHAT (H-50) | Advanced humid air turbine: 57 → 70 MW and 37.8% → 45% | UKERC/ETI review, 09/2016, p.16 | [independent] |
| Hitachi 40 MW AHAT demonstrator (2013) | Claimed hot/cold starts of 30/60 min vs 60/180 min for a combined cycle; ramp 8.3–10%/min vs 5% | UKERC/ETI, 09/2016, p.20 | [independent] |

## Trader's checklist

1. **Which package:** FT8 MOBILEPAC (trailers) or SWIFTPAC (fixed); FT4000 SWIFTPAC 70 or 140. Number of engines per generator.
2. **Rating basis:** ISO base; the 140 MW figure includes water injection and inlet cooling. 50 Hz output is lower than 60 Hz.
3. **Water:** NOx control is water injection. Confirm demineralised-water supply and treatment, and whether the buyer's permit needs SCR on top.
4. **FT8 records:** hot-section hours and cycles (the fixed 25,000 h interval suits baseload, not cycling); surge events; stage 8/9 blade inspections; oil-seal replacement at each hot section; any synchronous-condenser operation.
5. **Generator:** retaining-ring material and inspection (4340 steel rings on EM generators), AVR and synchronizer vintage.
6. **H-25 plate:** 41.0 MW current vs about 29.9 MW older build vs 42 MW uprate. Single-shaft, geared: gearbox and generator are frequency-specific.
7. **Start expectations:** FT8/FT4000 10 min; H-25 22 min simple cycle.
8. **Name on paperwork:** Pratt & Whitney, PW Power Systems or Mitsubishi Power Aero: same lineage.
9. **Origin:** Japanese/US OEM; confirm packager and component origin.

Red flags: "FT8" without package type; 140 MW quoted as a dry ISO rating; no water-treatment scope; H-25 with no rating plate; cycling peaker on the fixed 25,000 h interval with no cycle count.

## Conflicts and gaps

**Conflicts**
- **H-25 rating:** 41.0 MW (current page) vs "40 MW class" (Americas page) vs about 29.9 MW (older Hitachi brochure) vs 42 MW uprate (Turbomachinery, index only). Different builds; check the plate.
- **FT8 interval:** Mitsubishi's fixed 25,000 h hot section vs users' call for cycle-based intervals (2024). Hours-only counting understates wear on peakers.
- **APR fleet deal:** the source names both Atlas Corp and Fortress Investment Group; buyer and seller unclear.

**Gaps**
- FT8 SWIFTPAC (fixed) ratings.
- FT8/FT4000/H-25 package weights (only the FT8 footprint is given), NOx ppm guarantees, prices.
- FT4000 and H-25 maintenance intervals and known issues.
- H-25 fleet unit count (only hours).

## Sources
- Mitsubishi Power Aero, "FT8 MOBILEPAC Gas Turbine Package", undated web page, downloaded 11/2026 — [OEM]
- Mitsubishi Power, "FT4000 SWIFTPAC", undated web page, downloaded 11/2026 — [OEM]
- Mitsubishi Power, "H-25 Series", undated web page, downloaded 11/2026 — [OEM]
- Mitsubishi Power Aero, company history page, undated, index only — [OEM]
- Hitachi H-25 brochure (older) and Turbomachinery article on H-25 uprate, index only — [unverified]
- COMBINED CYCLE Journal No. 81 (2025), FT8 Users Group 2024 report, p.84–92 — [trade-press]
- Construction Briefing, "APR looks to cash in on data centre power gold rush", 26 Mar 2025 — [trade-press]
- SemiAnalysis, data-center power research, 10 Sep 2026 — [analyst]
- SNC-Lavalin for BC Ministry of Environment, turbine emissions report, 2013 — [gov]
- J. Davison, UKERC/ETI review, 09/2016 — [independent]
- US DOE/NETL, hydrogen and natural gas turbines literature review, 08/2022 — [gov]
- Brush Electrical Machines, electrical data sheet, 21 Jun 2011, in PWPS supplemental comments to CAISO — [OEM-old]
