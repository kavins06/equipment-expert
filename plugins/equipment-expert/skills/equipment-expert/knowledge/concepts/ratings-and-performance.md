---
id: concepts/ratings-and-performance
title: Ratings and performance - heat rate, LHV/HHV, ISO vs site, derates, inlet cooling, gross/net, degradation, part load
type: concept
covers: [heat rate, efficiency, heat rate to efficiency conversion, Btu/kWh, kJ/kWh, LHV, HHV, ISO conditions, site rating, ambient temperature derate, altitude derate, humidity, inlet cooling, evaporative cooler, fogging, wet compression, chiller, SPRINT, water injection power, steam injection, gross vs net, net at GSU high side, inlet and exhaust losses, 50 vs 60 Hz rating, degradation, water wash, performance test, ASME PTC 22, liquidated damages, part load, turndown, minimum load, starts, ramp rate, worked site translation]
as_of: 2026-11
related: [concepts/plant-basics, concepts/gas-turbine-principles, concepts/cycles-and-steam-side, concepts/site-fit, concepts/emissions, concepts/fuels, concepts/value-and-pricing, models/ge-lm6000, models/ge-lm2500-tm2500, models/ge-lms100, data/rules-of-thumb, data/model-ratings]
---

# Ratings and performance

## Key facts

- **Heat rate and efficiency are the same thing in two forms.** Efficiency (LHV) = 3,412.14 / heat rate (Btu/kWh) = 3,600 / heat rate (kJ/kWh); 1 Btu/kWh = 1.055 kJ/kWh (checked against GE Vernova LMS100 factsheet GEA35742, 09/2025, Siemens SGT-800 poster 2023 and Siemens Energy CC technical data ©2025 p.13) [general-practice]. Lower heat rate is better. GE's 2025 LMS100 sheet: 7,935 Btu/kWh at 50 Hz -> 43.0%, exactly as printed (GE Vernova LMS100 factsheet GEA35742, 09/2025) [OEM].
- **Heat rate is money.** A 2008 GE contract for three LM6000PD-SPRINT DLE units in Peru set liquidated damages of $13,550 per Btu/kWh above guaranteed heat rate and $785 per kW short (GE–Empresa Eléctrica Nueva Esperanza contract, SEC Exhibit 10.11, 09/2008, Art. 10) [OEM-old]. Fuel is 50-80% of a plant's operating budget; saving $1/MMBtu on an LM2500 running 8,000 h is worth about $2.1M/yr (GE Vernova aero fuel-flexibility white paper GEA34108, 2024, p.16) [OEM].
- **LHV vs HHV.** Turbine makers quote LHV (water vapour in the exhaust not condensed); permits and gas suppliers often use HHV. LHV ≈ 90% of HHV for natural gas (SNC-Lavalin for BC Ministry of Environment, 03/2013, p.12) [gov]. Mariposa's permit gives fuel input in HHV (481 MMBtu/hr max per turbine) but heat rate in LHV (8,591 Btu/kWh) (Mariposa FDOC, BAAQMD, 11/2010, p.22, p.87) [permit].
- **ISO conditions ("brochure weather"):** 15 °C (59 °F), 1.013 bar (sea level), 60% RH, efficiency on LHV (UKERC/ETI GT review, 09/2016, p.27) [independent]. Real sites rarely match.
- **Hot days cost MW.** Simple cycle: +10 °C ≈ -7% power and ≈ -2.5% efficiency (relative). Combined cycle: +10 °C ≈ -4.5% power and ≈ -0.9% efficiency (UKERC, 09/2016, p.28, citing Gas Turbine World 2016) [independent]. Humidity matters much less.
- **Altitude costs MW but not efficiency.** Simple cycle: +100 m ≈ -1.1% power, no efficiency change; combined cycle: +100 m ≈ -1.2% power, < -0.1% efficiency (UKERC, 09/2016, p.28) [independent].
- **Real derate examples.** TM2500: ISO 33.6/35.9 MW net vs about 31 MW at 30 °C (GE 2017 catalog, 12/2016) [OEM-old]. Same LM6000PC Sprint at 59 °F: 49.7 MW at Mariposa near sea level vs 42,286 kW at La Luz, 5,100-5,175 ft, about 15% less; the altitude rule predicts about 17% (Mariposa FDOC, BAAQMD, 11/2010, p.13; La Luz Title V application, NMED/PNM, 02/2022, p.60) [permit].
- **Inlet cooling and SPRINT recover hot-day MW.** Peru LM6000s chilled 89.8 °F inlet air to 46 °F (Peru contract, 09/2008, Option D) [OEM-old]. SPRINT spray intercooling: +4% output and efficiency above 90 °F (Pico Staff Assessment, CEC, 03/2003, p.344) [permit]; about +15% output for water-injected and +11% for DLE models at ISO (GE literature cited in Mariposa FDOC, 11/2010, p.11-12) [permit]. Ratings often assume these systems.
- **Gross vs net.** Gross is at the generator terminals; net subtracts auxiliaries; some sellers quote net at the GSU high side. Gross-to-net gap about 1.8% power and 0.6% (relative) efficiency (UKERC, 09/2016, p.28) [independent]. LMS100: GT gross 115/118 MW vs SC plant net 112/115 MW at 50/60 Hz (GE 2017 catalog, 12/2016) [OEM-old].
- **Makers use different bases.** Siemens simple-cycle data are gross with no intake/exhaust losses; GE aero sheets are net including inlet and exhaust losses but excluding balance of plant (Siemens GT portfolio, 2019, p.5; GE Vernova catalog GEA35421, 10/2025, p.56-59, p.76) [OEM-old/OEM].
- **Degradation.** About 2-3% from the new rating; up to 5% between overhauls; recoverable to within 1-1.5% after overhaul (UKERC, 09/2016, p.28) [independent]. Peru contract table: -0.32% power and +0.15% heat rate by 801-1,000 h (Peru contract, 09/2008, Att. 11) [OEM-old].
- **Part load is expensive.** LM6000PC Sprint at 59 °F, 5,100 ft: 8,488 Btu/kWh at 100% load, 8,964 at 75%, 10,094 at 50%: about 19% worse at half load (La Luz performance deck, NMED/PNM, 02/2022, p.60) [permit]. Generic: at 50% load simple cycle keeps about 80% of full-load efficiency, combined cycle about 90% (UKERC, 09/2016, p.6, p.31) [independent].
- **Contract tests are "new and clean".** The Peru test had to run before 200 fired hours, within 3 days after an off-line water wash, to ASME PTC 22-1997, with SPRINT on (Peru contract, 09/2008, Att. 5) [OEM-old]. A used unit will not match those numbers.
- **Data-center buyers size on guaranteed MW at their worst day.** The hot-day number decides how many units they need.

## How it works

### Heat rate and efficiency

- Heat rate = fuel energy in / electricity out, in Btu/kWh (US) or kJ/kWh. 1 kWh = 3,412.14 Btu = 3,600 kJ, so efficiency = 3,412.14 / HR(Btu/kWh) = 3,600 / HR(kJ/kWh).
- **Check the arithmetic on every sheet.** If 3,412 / HR does not give the printed efficiency, the sheet mixes bases (gross/net, LHV/HHV) or has a typo.

| Printed heat rate | Computed efficiency | Printed efficiency | Source | Label |
|---|---|---|---|---|
| 7,935 Btu/kWh (LMS100, 50 Hz) | 43.0% | 43.0% | GE LMS100 factsheet GEA35742, 09/2025 | [OEM] |
| 7,935 Btu/kWh | = 8,372 kJ/kWh | | same | [OEM] |
| 8,591 Btu/kWh LHV (Mariposa) | ≈ 40% | 40% gross | Mariposa FDOC, BAAQMD, 11/2010, p.87 | [permit] |
| 8,530 Btu/kWh (quiz example) | ≈ 40% | n/a | course synthesis | [illustrative] |
| 7,740 Btu/kWh (9HA.02 SC) | 44.0% | 44.0% | GE Vernova catalog, 10/2025, p.75 | [OEM] |
| 8,759 kJ/kWh (SGT-800 62 MW) | 41.1% | 41.1% (gross) | Siemens Energy SGT-800 poster, 2023 | [OEM] |
| < 5,625 kJ/kWh (Siemens HL CC) | > 64.0% | > 64.0% | Siemens Energy CC technical data, 2025, p.13 | [OEM] |
| 8,224 Btu/kWh (LM6000 PC marine) | ≈ 41.5% [derived] | "42%" headline | GE Aerospace LM6000 datasheet, ©2025, p.1 | [OEM] |

- Mechanical-drive heat rates may be quoted in Btu/hp·h: SGT-750 41 MW at 6,121 Btu/hph = 8,209 Btu/kWh (Siemens GT portfolio, 2019, p.63) [OEM-old].
- **Why heat rate is money:** fuel dominates operating cost. In one LCOE model fuel was 76% of the total (KTH thesis, 10/2023, p.39) [independent]. GEV's $2.1M/yr example: $1/MMBtu x 8,000 h on an LM2500 (GEA34108, 2024, p.16) [OEM].
- **Guarantees price heat rate.** Peru LM6000PD-SPRINT DLE contract (09/2008) [OEM-old]: guarantee 47,925 kW at generator terminals and 8,355 Btu/kWh (8,815 kJ/kWh) LHV at 89.8 °F ambient, inlet chilled to 46 °F, 120 ft elevation, inlet loss below 5 inH2O, exhaust loss below 6 inH2O, 13.8 kV / 60 Hz, new and clean; the ISO SPRINT rating was "up to 50.0 MW". Minimum performance guarantees 95% of output and 105% of heat rate. Liquidated damages $785/kW short and $13,550 per Btu/kWh over.

### LHV and HHV

- Burning natural gas makes water vapour. **LHV** assumes the vapour leaves as steam and its latent heat is lost. **HHV** counts the extra heat from condensing it, so HHV is the bigger number for the same fuel.
- Turbine datasheets: LHV (the GT convention; UKERC, 09/2016, p.27). Air permits and gas bills: often HHV.
- The same machine looks less efficient on an HHV basis. Convert before comparing: LHV ≈ 0.9 x HHV for natural gas (BC report, 03/2013, p.12) [gov].
- Check: Mariposa 481 MMBtu/hr HHV x 0.9 ≈ 433 MMBtu/hr LHV; / ~50 MW ≈ 8,660 Btu/kWh, close to the permit's 8,591 LHV [derived, illustrative].
- EPA, AP-42 and NGGT studies may quote HHV (NGGT used $4/MMBtu HHV in its 2001 cost model; NGGT Systems Study, 12/2001, p.41) [gov].

### ISO conditions and rating bases

- ISO reference: 15 °C, 1.013 bar, 60% RH, LHV (UKERC, 09/2016, p.27) [independent]; 15 °C (59 °F), 60% RH, sea level (GE 2017 catalog appendix) [OEM-old].
- **Rating bases to line up before comparing two sheets:** net vs gross; LHV vs HHV; with or without inlet/exhaust losses; simple vs combined cycle (Green Gas Turbines, 12/2025) [trade-press]; plus 50 vs 60 Hz, power factor, fuel, and whether inlet cooling or SPRINT is on.

| Publisher | Basis | Source | Label |
|---|---|---|---|
| GE Vernova heavy-duty (2025) | Net plant, ISO, natural gas; CC with once-through condenser at 1.2 inHg | GE Vernova catalog, 10/2025, p.75 | [OEM] |
| GE Vernova aero (2025) | Net, ISO, includes inlet and exhaust losses, excludes BOP | GE Vernova catalog, 10/2025, p.56-59, p.76-77; TM2500 factsheet | [OEM] |
| GE 2017 catalog | GT ratings at generator terminals, inlet/exhaust losses excluded, unity PF; plant ratings net with losses, 0.8 PF | GE 2017 catalog appendix note, 12/2016 | [OEM-old] |
| GE 2017 aero tables | gross at generator terminals | GE 2017 catalog | [OEM-old] |
| GE Aerospace LM6000 marine | 59 °F, sea level, 60% RH, no inlet/exhaust losses (chart note: losses 4/6 inH2O) | GE Aerospace datasheet, ©2025 | [OEM] |
| Baker Hughes LM6000PF/PF+ | ISO 15 °C, sea level, 60% RH, no inlet/exhaust losses | Baker Hughes overviews, 2021, 2025 | [OEM] |
| Siemens SC and mechanical drive | Gross, no intake/exhaust losses | Siemens GT portfolio, 2019, p.5 | [OEM-old] |
| Siemens CC | Net (2019 catalog); gross (2025 CC sheet) | Siemens GT portfolio 2019; Siemens Energy CC data 2025 | [OEM-old]/[OEM] |
| LMS100 launch (2003) | 59 °F, 60% RH, 0/0 losses, spec gas LHV 19,000 Btu/lb | GE LMS100 brochure GEA13640, 11/2003, p.7 | [OEM-old] |
| PROENERGY PE6000 | Net 48,972 kW per unit after auxiliaries and GSU losses, at HV bushings | PROENERGY brochure, 01/2026 | [OEM] |
| Solar Titan 130 | Efficiency "measured at generator terminals" | Solar Titan 130 sheet, 2009 | [OEM-old] |

- **Dual-rated units still differ by frequency:** LMS100 112.9 MW (50 Hz) vs 115.8 MW (60 Hz) (GE LMS100 factsheet, 09/2025) [OEM]; SGT-A45 41 vs 44 MW (Siemens GT portfolio, 2019) [OEM-old].
- **GE's "~57 MW" LM6000PF+ headline is net ISO** (GE Vernova catalog, 10/2025, p.57) [OEM]. LM6000 PC "about 46 MW" is shaft power (46,123 kW, 61,851 shp, GE Aerospace datasheet, ©2025), not generator output (fact-check log, 11/2026).

### Hot days

- A GT swallows a roughly fixed **volume** of air each second. Hot air is less dense, so each gulp holds less mass; less fuel can be burned and less power comes out. Hot ambient also raises compressor work and lowers efficiency (NETL Handbook ch.1.1, c.2006, p.19, p.51; UKERC, 09/2016, p.28) [gov/independent].
- Humidity has a much smaller effect than temperature or altitude (NETL Handbook, c.2006, p.19, p.51) [gov].
- Hot hours are exactly when peakers and data-center cooling loads peak. GE's Algerian TM2500s face 113 °F summer peaks (GE Vernova TM2500 web page, undated) [OEM]. One vendor's data-center study used a 38 °C design ambient (Wärtsilä study, 2026) [OEM].
- Exhaust temperature rises on hot days: SGT-A45 477 -> 501 °C (50 Hz) and 483 -> 498 °C (60 Hz) from 15 to 30 °C (Siemens GT portfolio, 2019, p.55) [OEM-old].

### Altitude

- Thinner air at height: about -1.1% power per +100 m in simple cycle, efficiency unchanged (UKERC, 09/2016, p.28) [independent].
- La Luz (5,175 ft ≈ 1,580 m [derived]): rule predicts 15.8 x 1.1% ≈ -17%, i.e. output 100% -> about 83% [derived]. Permits at the same 59 °F: 42.3 vs 49.7 MW, about -15% (42/50 = 0.84 if nominal figures are mixed) (fact-check log, 11/2026, from La Luz deck and Mariposa Table 1) [permit]. Heat input 395.5 MMBtu/hr HHV at 12.18 psia ambient at La Luz vs 481 MMBtu/hr HHV at Mariposa: about 18% less fuel because there is less air to burn it with (La Luz, p.41, p.60; Mariposa FDOC, p.22) [permit; ratio derived].
- **Hot and high stack.** One trade article cites losses of up to 40% at 2,700 ft on a 115 °F day (American Oil & Gas Reporter, P. Gregg, HiVolt Energy, ~10-11/2026) [trade-press; vendor-adjacent].
- High-elevation US data-center regions include Utah, New Mexico and Colorado (course synthesis) [course-synthesis].

### Inlet cooling and power augmentation

| Method | How | Figures | Best when | Source | Label |
|---|---|---|---|---|---|
| Evaporative cooler (media) | Water evaporates from wetted media into inlet air | 1.5-3 mbar pressure drop; needs longer filter house; on or off | Hot, dry days | NETL Handbook, c.2006, p.49 | [gov] |
| Fogging | Nozzles at about 140 bar bring air to 90-95% RH | negligible pressure drop; good retrofit | Hot, dry | NETL Handbook, p.49-50 | [gov] |
| High fogging / wet compression | Droplets <50 µm evaporate inside the compressor (intercooling) | capacity about 1.2% of air mass flow (GT24/26); needs corrected TIT formula or pulsations and CO rise; wet compression injects 3-4+ times the water of evaporative cooling | | NETL Handbook p.50-51; UKERC 09/2016 p.14 | [gov]/[independent] |
| Chiller (mechanical or absorption) | Refrigeration coils cool air, can go below wet bulb, no injection water | Peru LM6000s 89.8 °F -> 46 °F; mechanical chillers use parasitic power; absorption chillers need a large ammonia inventory | Hot, humid days | Peru contract 09/2008; Pico 03/2003 p.345; UKERC p.14 | [OEM-old]/[permit]/[independent] |
| SPRINT (LM6000) | Atomised demineralised water sprayed at the inlet bellmouth and between LPC and HPC, atomised with 8th-stage bleed air; lowers compressor discharge temperature, which is the LM6000's main control limit, so the throttle can advance | +4% output and efficiency above 90 °F (Pico); about +15% (water-injected) / +11% (DLE) at ISO (GE via Mariposa); +10-40% power (NGGT); PD to "up to 50.0 MW (ISO)"; Peru customer supplies about 22 gpm | Hot days | Pico p.344; Mariposa FDOC p.11-12; NGGT 12/2001 p.23; Peru contract Option C; La Luz p.85 | [permit]/[gov]/[OEM-old] |
| Inlet spray (Trent 60, SGT-A65 ISI) | Water spray into inlet | No effect below about 7 °C | Warm, dry | UKERC, 09/2016, p.14-15 | [independent] |
| Steam injection / STIG | Steam ≈5% of compressor air | about +17.5% power, limited by surge margin | Where steam is available | UKERC, 09/2016, p.16 | [independent] |
| Water injection (NOx) | Water into combustor | adds mass flow; Shunde residual-oil case +9-10 MW at 1.3x fuel flow | | NETL Handbook, p.40 | [gov] |

- **Mechanisms of the power gain:** denser air, reduced compressor work, more turbine mass flow (NETL Handbook, c.2006, p.48) [gov].
- **Inlet cooling is not free efficiency.** It mainly recovers hot-day output; the effect depends on the model (course synthesis from UKERC/ETI gas turbine review, 09/2016, p.14–15) [course-synthesis]. Efficiency differences between cooling options are "relatively insignificant" (Pico, 03/2003, p.345) [permit].
- **Water augmentation matters most in hot, dry, air-conditioning-peaking regions,** little where the peak is in winter (UK) (UKERC, 09/2016, p.14-15) [independent].
- The intercooled LMS100 claims a "low hot-day lapse rate" and sustained hot-day power, with an evaporative cooling option (GE LMS100 launch brochure, 11/2003, p.3, p.5-6) [OEM-old]. The SGT-A35 is "optimized for hot climates" (Omterra page, ©2026) [OEM].
- **Water quantities (simple cycle, LM6000PC Sprint):** La Luz guarantee case NOx water 13,398 lb/hr and SPRINT water ≤10,505 lb/hr (90 °F); deck at 59 °F: NOx water 15,608 lb/hr and SPRINT 6,932 lb/hr at full load, SPRINT off at 50% (La Luz, 02/2022, p.53, p.60) [permit]. Pico: 93 gpm NOx water + 17 gpm SPRINT for two units (Pico, 03/2003, p.162) [permit].

### Gross, net and where it is measured

- Meter 1: **gross** at generator terminals. Meter 2: **net** after plant auxiliaries (pumps, fans, controls). Meter 3: **net at the HV side** of the step-up transformer, after its losses (course research note H3 §5.4) [course-synthesis].
- Gross vs net gap about 1.8% power and 0.6% relative efficiency (UKERC, 09/2016, p.28) [independent]. Mariposa: 200 MW nominal vs 194 MW net at 59 °F [permit].
- Inlet and exhaust losses are another basis: GE aero ratings include them, Siemens SC excludes them; each extra inch H2O of inlet loss costs about 0.3% output (CCJ No. 53, 2Q/2017, p.89) [trade-press].
- Data-center buyers think in net MW delivered at their bus; equipment sheets usually do not.

### Degradation and recovery

- Output slips slowly from new-and-clean. Causes: compressor fouling (partly recoverable by washing), erosion, hot-section wear, seal and clearance growth (permanent until overhaul) [general-practice; mechanisms in [gas-turbine-principles](gas-turbine-principles.md#inlet-filtration-fouling-erosion-and-washing)].
- UKERC rule: about 2-3% below the new rating in service; up to 5% between overhauls; recoverable to within 1-1.5% of new after overhaul (UKERC, 09/2016, p.28) [independent].
- Peru contract degradation allowance (power / heat rate) [OEM-old]: 201-400 h -0.11% / +0.06%; 401-600 h -0.17% / +0.09%; 601-800 h -0.24% / +0.12%; 801-1,000 h -0.32% / +0.15%.
- A compressor water wash recovers part of the loss between overhauls (Peru contract spec MID-TD-0000-5, 09/2008) [OEM-old].
- Real fleet: Green Country lost about 20 MW of its 795 MW contract capacity to degradation before upgrades (CCJ No. 53, 2Q/2017, p.20-21) [trade-press].

### Performance testing

Peru LM6000 contract test protocol (09/2008, Att. 5) [OEM-old]:
- Run before 200 fired hours, "new and clean", after an off-line water wash no more than 3 days before; ASME PTC 22-1997.
- Steady state: compressor inlet temperature T2 within ±4 °F, barometer within ±0.5%, power within ±2%. One test point = six reading sets at 10-minute intervals over 50 minutes. SPRINT on.
- Results corrected to guarantee conditions with site curves; measurement tolerance 2σ combined by root-sum-square; instrument accuracies e.g. wattmeter ±0.5%, fuel meter ±0.8%.
- Warranty 12 months after meeting guarantees, 8,000 fired hours, or 30 months after readiness to ship, whichever first.
- Noise guarantee 85 dBA average at 3 ft (1 m) horizontal and 5 ft above grade; 65 dBA at 400 ft.

### Part load

**Mechanics** (UKERC, 09/2016, p.25) [independent]:
1. First close IGVs (and on some units variable stators) to cut mass flow. Because ṁ√T/P is roughly constant, turbine inlet pressure and pressure ratio fall with flow. At constant TIT the exhaust temperature rises: reasonably efficient, and helps an HRSG.
2. When IGVs reach their limit, TIT must drop: efficiency falls faster, and in a CC superheat can no longer be held.
3. Twin-shaft or free-power-turbine machines can let gas-generator speed fall at low load, holding efficiency better (NGGT 12/2001 p.27, p.30; UKERC p.10).

**LM6000PC Sprint part-load and ambient data at 5,100 ft (La Luz performance decks, NMED/PNM, 02/2022) [permit]:**

| Case | Load | Output | Heat rate (Btu/kWh LHV) | Exhaust | Uncontrolled CO | Page |
|---|---|---|---|---|---|---|
| 59 °F, evaporative cooling | 100% | 42,286 kW | 8,488 | 838 °F | 13 ppm | p.60 |
| | 75% | 31,721 kW | 8,964 | 769 °F | 14 ppm | p.60 |
| | 50% | 21,156 kW | 10,094 | 735 °F | 19 ppm | p.60 |
| 38 °F, no inlet conditioning | 100% | 42,378 kW | 8,482 | | 27-34 ppm range | p.63 |
| | 50% | | 10,119 | | | p.63 |
| 90 °F, evaporative cooling | 100% | 40,219 kW | 8,538 | | 7-11 ppm range | p.66 |
| | 75% | | 9,075 | | | p.66 |
| | 50% | | 10,289 | | | p.66 |
| Guarantee: 90 °F, 18% RH, evap to 64.5 °F | 100% | 39,191 kW | 8,775 | | 110 ppm (guarantee sheet) | p.53-54 |

- **Efficiency retained at 50% load** (UKERC, 09/2016, Table 1, p.31) [independent]: simple cycle about 80%; combined cycle about 90%; Solar Mars 100 67%; LMS100 84%; SGT-800 CC 55.6% -> 48.3% (87%); 9F CC 89%; GT26 CC 93%.
- Operators would rather run one machine fully than two at half load (Pico, 03/2003, p.343) [permit].
- **Turndown (GT minimum load):** LM6000 SAC 25%, DLE 50%; LMS100 15% (GE 2017 catalog) [OEM-old]. DLE units stay emissions-compliant only above about 50% load (35% with upgrades) (SemiAnalysis, 09/2026; GE catalogs) [analyst/OEM]. Detail in [emissions](emissions.md).

<a id="starts-ramps-and-minimum-load"></a>
### Starts, ramps and minimum load

- **Four clocks for "start time":** command to breaker closure; to emissions-compliant minimum load; to full GT load; to full CC plant load. Thermal state (hot, warm, cold) matters (Green Gas Turbines, 12/2025) [trade-press]. GE "RR Hot" CC times assume rapid-response technology, a hot start and purge credit; conventional/peaking times count from turning gear to full speed, full load and synchronised (GE Vernova catalog, 10/2025, p.75) [OEM].
- **Ranges (UKERC, 09/2016, p.32) [independent]:** SC hot starts 12-30 min frames, 5-10 min aeros. Ramp: SC frames 5-33%/min, mostly 7-15%/min; CC 7-45%/min, typically about 10%/min; aeros 87-120%/min SC and 62-88%/min CC; LMS100 44-46%/min. Generic 20%/min for GTs vs about 6%/min for steam plant (Raddum thesis, 2020, p.8) [independent].
- **Minimum load:** 30-50% for SC frames (some as high as 85%); 38-60% frame-based CC; 19-42% aero-based CC; GT26 10%/15% (UKERC, p.32) [independent]. Mariposa FDOC: frames (GE Frame 7, Siemens SGT6-5000, 80-190 MW) "not capable of operating at less than 60% capacity", aeros (14.3-50 MW) run efficiently from 25 MW up (Mariposa FDOC, 11/2010, p.11) [permit].
- **MW/min vs %/min:** a 57 MW LM6000 at about 50 MW/min covers most of its rating per minute; a 430 MW 7HA.03 at 75 MW/min adds more MW in absolute terms (Green Gas Turbines, 12/2025) [trade-press].
- **LM6000 ramp:** GE gives 30 MW/min plant ramp for PF+ simple cycle and 50 MW/min for a 1x1 CC; Green Gas Turbines about 50 MW/min (fact-check log, 11/2026). Mariposa FDOC: more than 12 MW/min, with a general statement of up to 25 MW/min for SC turbines (p.65-66) [permit]. Canonical: [models/ge-lm6000](../models/ge-lm6000.md).
- **Cycling costs money:** a cold start costs about 1.5-3x a hot start; capital-and-maintenance cost per MW of capacity per hot start $19 (aero), $32 (large frame SC), $35 (CC); per cold start $32, $103, $79 (UKERC, 09/2016, p.37) [independent]. Maintenance factors (NETL Handbook, c.2006, p.66) [gov]: residual or crude fuel x3 and distillate x1.5 vs gas; starting every fired hour instead of every 1,000 h x3; peaking at 110% rating x3.
- Benchmark history: in 2001 the LM6000 had "fast start", the 6FA did not; targets were under 10 min for aero/hybrid and 30 min for heavy duty (NGGT Systems Study, 12/2001, p.24, p.32, p.35) [gov].

### Translating a rating to a site (worked example)

1. Rating: TM2500, 60 Hz, 35.9 MW net ISO (GE 2017 catalog) [OEM-old].
2. Buyer design day: 30 °C, near sea level. That is +15 °C above ISO.
3. Rule: 15 x 0.7%/°C ≈ -10.5% (0.105) -> 35.9 x 0.895 ≈ 32 MW [illustrative].
4. GE's own hot-day figure: about 31 MW at 30 °C. The rule is a screening tool, not a guarantee. Ask for site performance curves.

Second example: a 50 MW-class unit at a 38 °C design day: (38 - 15) x 0.7%/°C ≈ 16% -> about 42 MW [illustrative]. This applies a dry-air rule to a rating that may assume SPRINT; real hot-day output with SPRINT may be somewhat higher (fact-check log, 11/2026).

Pin down four things before passing any rating to a buyer: ambient temperature, elevation, gross or net, and whether inlet cooling or SPRINT is assumed.

## Figures

### Derate and correction rules

| Rule | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Ambient, SC | +10 °C -> ≈ -7% power, ≈ -2.5% efficiency (relative) | simple cycle | 09/2016 (citing GTW 2016) | UKERC, p.28 | [independent] |
| Ambient, CC | +10 °C -> ≈ -4.5% power, ≈ -0.9% efficiency | combined cycle | 09/2016 | UKERC, p.28 | [independent] |
| Altitude, SC | +100 m -> ≈ -1.1% power, no efficiency change | simple cycle | 09/2016 | UKERC, p.28 | [independent] |
| Altitude, CC | +100 m -> ≈ -1.2% power, < -0.1% efficiency | combined cycle | 09/2016 | UKERC, p.28 | [independent] |
| Gross vs net | ≈ 1.8% power, 0.6% relative efficiency | generic | 09/2016 | UKERC, p.28 | [independent] |
| Degradation | 2-3% from new; up to 5% between overhauls; to within 1-1.5% after overhaul | generic | 09/2016 | UKERC, p.28 | [independent] |
| Inlet pressure drop | +1 inH2O -> ≈ -0.3% output, ≈ +0.1% heat rate | 7FA fleet study | 2Q/2017 | CCJ No. 53, p.89 | [trade-press] |
| LHV/HHV | LHV ≈ 90% of HHV (natural gas) | generic | 03/2013 | BC report (SNC-Lavalin), p.12 | [gov] |
| Hot + high | up to -40% at 2,700 ft and 115 °F | anecdote | ~10-11/2026 | AOGR (HiVolt Energy) | [trade-press] |

### Published ISO vs site examples

| Machine | ISO | Site / hot day | Date | Source | Label |
|---|---|---|---|---|---|
| TM2500 (60 Hz net) | 35.9 MW (33.6 MW 50 Hz) | ≈ 31 MW at 30 °C | 12/2016 | GE 2017 catalog | [OEM-old] |
| TM2500 SAC (2025) | 34.6 / 36.9 MW net (50/60 Hz) | n/a | 09/2025 | GE TM2500 factsheet GEA35745 | [OEM] |
| SGT-A45 | 41.0 MW (50 Hz), 44.0 MW (60 Hz) at 15 °C | 39.3 MW (-4% [derived]) / 39.6 MW (-10% [derived]) at 30 °C | 2019 | Siemens GT portfolio, p.55 | [OEM-old] |
| LM6000PC Sprint | 43,850 kW, 8,468 kJ/kWh, PR 28.5:1, 851 °F exhaust (GE brochure) | 49.7 MW at 59 °F near sea level (Mariposa, evap cooling, Sprint) | 2022; 2010 | La Luz p.50; Mariposa FDOC p.13 | [permit] |
| LM6000PC Sprint | | 42,286 kW at 59 °F, 5,100 ft; 39,191 kW guaranteed at 90 °F, 5,100 ft | 02/2022 | La Luz p.53, p.60 | [permit] |
| LM6000PD-SPRINT DLE | up to 50.0 MW ISO with SPRINT | 47,925 kW at 89.8 °F, inlet chilled to 46 °F, 120 ft | 09/2008 | Peru contract, Att. 1, Att. 6 | [OEM-old] |
| LM6000 PC vs DLE PD/PF | PC 49.7 MW at 8,566 Btu/kWh; PD about 46.9 MW and PF about 46.8 MW at about 8,276-8,283 Btu/kWh (all 59 °F) | | 11/2010 | Mariposa FDOC Table 1, p.13 | [permit] |

### Inlet cooling figures

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| Evaporative media ΔP | 1.5-3 mbar | c.2006 | NETL Handbook, p.49 | [gov] |
| Fogging pressure / outlet RH | ~140 bar; 90-95% RH | c.2006 | NETL Handbook, p.49-50 | [gov] |
| High fogging droplet size / capacity | < 50 µm; ~1.2% of air mass flow (GT24/26) | c.2006 | NETL Handbook, p.50-51 | [gov] |
| Wet compression water | 3-4+ times evaporative cooling | 09/2016 | UKERC, p.14 | [independent] |
| Inlet spray cut-off (Trent 60) | no effect below ~7 °C | 09/2016 | UKERC, p.14-15 | [independent] |
| Peru chiller | 89.8 °F -> 46 °F | 09/2008 | Peru contract, Option D | [OEM-old] |
| Steam injection | ~5% of compressor air -> ~+17.5% power | 09/2016 | UKERC, p.16 | [independent] |
| SPRINT gain | +4% output and efficiency above 90 °F | 03/2003 | Pico, p.344 | [permit] |
| SPRINT gain | ~+15% (water-injected), ~+11% (DLE) at ISO | 11/2010 | GE literature in Mariposa FDOC, p.11-12 | [permit] |
| SPRINT gain | +10-40% power | 12/2001 | NGGT Systems Study, p.23 | [gov] |
| Vendor claims | fogging +20% or more; wet compression another 10-15% (advert) | 2025 | CCJ No. 81, p.59 | [vendor-claim] |

## What it means for a deal

- **Check the arithmetic first.** Divide 3,412 by the heat rate; if it does not match the printed efficiency, the sheet mixes bases or has an error.
- **Never pass an ISO rating to a buyer as their MW.** A data center in Texas or a desert peaker needs its hot-day number. Use the rules to screen, then ask for site curves. The hot-day number sets the unit count.
- **Line up the basis before comparing offers:** gross/net (and where measured), LHV/HHV, with or without inlet and exhaust losses, SC or CC, 50 or 60 Hz, inlet cooling/SPRINT on or off.
- **Price heat rate.** At $13,550 per Btu/kWh (2008 contract scale) or $2.1M/yr per $1/MMBtu, small efficiency differences matter for baseload and bridge buyers; much less for a 600 h/yr peaker.
- **Discount for degradation.** A used unit runs below its new-and-clean rating until overhauled; ask for recent test or trend data rather than the catalog figure.
- **Part-load and turndown decide fit for island and AI load.** A DLE unit below about 50% load may leave emissions compliance; heat rate at 50% is about 19% worse on an LM6000.
- **Augmentation needs water.** SPRINT, fogging and water injection need demineralised water supply and treatment; a rating that assumes them is worth less at a dry site.

## Traps and red flags

- ISO rating quoted as if it were site output; no ambient or elevation stated.
- Efficiency on one basis, heat rate on another (HHV fuel input divided by LHV-rated output).
- Siemens gross SC figure compared with GE net figure.
- A rating that silently assumes SPRINT, evaporative cooling or chillers not included in scope.
- Shaft power quoted as electrical output (LM6000 PC 46,123 kW is shaft).
- A CC MW figure with duct firing compared to an unfired figure.
- "Net" output quoted at the GSU high side compared with "net" at generator terminals less auxiliaries.
- Performance test results from the new-and-clean acceptance test presented as current capability of a used unit.
- Heat rate that does not change with load or ambient on a "site" performance sheet.

## Questions to ask

1. What are the conditions behind the rating: ambient temperature, RH, elevation, inlet and exhaust losses, fuel and heating value, power factor, frequency?
2. Is output gross at terminals, net of auxiliaries, or net at the GSU high side? Is efficiency LHV or HHV?
3. Does the rating assume SPRINT, water injection, evaporative cooling, fogging or chillers? Are those systems included and working?
4. Can you provide site performance curves (output and heat rate vs ambient, and at 100/75/50% load)?
5. When was the last performance test, under what standard, and what were the corrected results? When was the last water wash and hot-section overhaul?
6. What is the minimum emissions-compliant load, and the start time to that load and to full load (hot, warm, cold)?

## Conflicts and gaps

- **LM6000 altitude comparison:** 42 vs 50 MW mixes nominal and site numbers (about 16%); the like-for-like 59 °F comparison is 42.3 vs 49.7 MW, about 15% (fact-check log, 11/2026). Use 15%.
- **TM2500 worked example:** GE's 31 MW hot-day figure belongs to the 2017 catalog's 35.9 MW SC net rating, not the 2025 36.9 MW rating (fact-check log, 11/2026).
- **LM6000 ratings vary by source and condition:** 43,850 kW ISO brochure; 42 MW permitted at La Luz; 39,191 kW guaranteed at 90 °F and 5,100 ft; 48.5-50 MW in California; 50.0 MW ISO with SPRINT (PD 2008). These are ISO vs site and variant differences, not errors.
- **Mariposa heat rate:** 8,591 Btu/kWh LHV (p.87) vs 8,566 Btu/kWh (Table 1, p.13, with evaporative cooling).
- **La Luz uncontrolled CO:** 7-34 ppm in decks vs 110 ppm on the guarantee sheet vs 40 ppm used in calculations (34 ppm plus a 17.65% safety factor). Do not quote a single "typical" value.
- **Start/ramp numbers are definition-sensitive.** Generic 20%/min (Raddum, 2020) vs UKERC frame 7-15%/min typical and aero up to 120%/min. Always say which class and which clock.
- **SPRINT gain varies by source and condition** (+4% above 90 °F; +11-15% at ISO; +10-40%). Quote with conditions.
- **Gap:** inputs give no humidity correction factor, and no generic HHV/LHV ratio other than the BC "≈90%" figure.

## Sources

- GE–Empresa Eléctrica Nueva Esperanza contract for three LM6000PD-SPRINT DLE units (Caleta Cruz, Peru), SEC Exhibit 10.11, 09/2008.
- BAAQMD, Mariposa Energy Project FDOC, 11/2010.
- PNM / Trinity Consultants, La Luz Title V renewal application (P-263), NMED, 02/2022.
- California Energy Commission, Pico Power Project Staff Assessment, 03/2003.
- UKERC/ETI, J. Davison, GT hydrogen review, 09/2016 (ambient rules citing Gas Turbine World 2016).
- NETL/DOE Gas Turbine Handbook ch.1.1 (Soares), c.2006.
- GE Power Systems for DOE/NETL, NGGT Systems Study, 12/2001.
- SNC-Lavalin for BC Ministry of Environment, Regulatory Overview of Natural Gas Fuelled Turbine Emissions, 03/2013.
- GE Vernova Gas Power catalog GEA35421, 10/2025; LMS100 factsheet GEA35742, 09/2025; TM2500 factsheet GEA35745, 09/2025; TM2500 web page (undated); aero fuel-flexibility white paper GEA34108, 2024.
- GE Power 2017 Offerings catalog GEA32624, 12/2016; GE LMS100 launch brochure GEA13640, 11/2003.
- GE Aerospace LM6000 marine datasheet, ©2025; Baker Hughes LM6000PF/PF+ overviews, 2021 and 2025.
- Siemens GT portfolio catalog, 2019; Siemens Energy SGT-800 poster, 2023; Siemens Energy CC technical data, 2025; Omterra OGT-A35 page, ©2026.
- PROENERGY turnkey brochure, 01/2026; Solar Titan 130 sheet, 2009.
- I. W. Sudiasa, MSc thesis, KTH, 10/2023; A. Raddum, MSc thesis, Umeå University, 2020.
- COMBINED CYCLE Journal No. 53 (2Q/2017) and No. 81 (2025).
- Green Gas Turbines, Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison, 12/2025 (updated 08/2026).
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 09/2026; American Oil & Gas Reporter (P. Gregg), ~10-11/2026; Wärtsilä data-center study, 2026.
- Course fact-check log, 11/2026 (corrections applied).
