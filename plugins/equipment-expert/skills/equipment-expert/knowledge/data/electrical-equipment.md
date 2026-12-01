---
id: data/electrical-equipment
title: Electrical equipment figures (generators, switchgear, GCBs, GSUs)
type: data
covers: [generator ratings, generator cooling ranges, Siemens SGen, GE generator families, generator efficiency, power factor values, terminal voltage, generator nameplates, generator circuit breaker ratings, switchgear, GSU sizes, transformer lead times, transformer prices, synchronizing limits, grid power-factor rules, frequency converter projects, generator inspection intervals]
as_of: 2026-11
related: [concepts/electrical-basics, concepts/generators-switchgear-gsu, concepts/frequency-conversion, data/lead-times, data/prices, data/model-ratings, data/maintenance-intervals]
---

# Electrical equipment figures

**How to use.** Each row carries value, basis, date, source and trust label. Generator ratings are in MVA at a stated power factor; MW = MVA × PF. OEM family ranges are nominal marketing ranges, not a quote for a specific frame. Pre-2020 OEM documents are labelled [OEM-old]: physics holds, product data may be superseded. Lead times and prices here are restated from Wood Mackenzie; their canonical home is [data/lead-times](lead-times.md) and [data/prices](prices.md). Explanations are in [concepts/electrical-basics](../concepts/electrical-basics.md) and [concepts/generators-switchgear-gsu](../concepts/generators-switchgear-gsu.md).

## Generator ranges by cooling

| Family | Range | Frequency | Paired turbines / use | Date | Source | Label |
|---|---|---|---|---|---|---|
| GE air-cooled | 45–260 MVA | 60 Hz | LM/TM2500, LM6000, LMS100, B/E/F GTs, small STs | 10/2025 | GE Vernova catalog GEA35421, p.66 | [OEM] |
| GE air-cooled | 45–400 MVA | 50 Hz | same | 10/2025 | GE catalog p.66 | [OEM] |
| GE hydrogen-cooled | 282–710 MVA | 60 Hz | F/H-class | 10/2025 | GE catalog p.66 | [OEM] |
| GE hydrogen-cooled | 280–750 MVA | 50 Hz | F/H-class | 10/2025 | GE catalog p.66 | [OEM] |
| GE water-cooled | 408–875 MVA | 60 Hz | H-class | 10/2025 | GE catalog p.66 | [OEM] |
| GE water-cooled | 670–1,100 MVA | 50 Hz | H-class | 10/2025 | GE catalog p.66 | [OEM] |
| Siemens SGen-100A-4P (air, 4-pole salient) | 25–70 MVA (50 Hz), 25–65 MVA (60 Hz) | both | industrial CHP, optional gearbox | 2013 | Siemens brochure p.3 | [OEM-old] |
| Siemens SGen-100A-2P (air, 2-pole) | 25–370 MVA | both | GT/ST plants | c. 2016–18 | Siemens brochure p.1, p.3 | [OEM-old] |
| Siemens SGen-1000A (air, 2-pole) | 165–350 MVA (50 Hz), 165–310 MVA (60 Hz) | both | combined cycle | 2012 | Siemens brochure p.3 | [OEM-old] |
| Siemens SGen-3000W (H₂ rotor/core + water stator) | 540–1,300 MVA (cover); "up to 1,300 MVA" both frequencies (table) | both | large steam, single-shaft CCGT | 2021 | Siemens Energy fact sheet p.1, p.3 | [OEM] |
| Siemens SGen-3000W (2008 edition) | 675–940 MVA (50 Hz), 600–1,270 MVA (60 Hz) | both | — | 2008 | Siemens brochure p.2 | [OEM-old] |
| Textbook ladder: air/TEWAC | low-to-mid MVA (example GE 7A6 on MS6001FA, 82 MVA at 0.85 PF) | — | small units | 11/2026 | reference course R1 ch. 10 | [general-practice] |
| Textbook ladder: hybrid water/hydrogen | 600–2,235 MVA (Siemens SGen-3000W, GE GEN-W) | — | largest units | 11/2026 | reference course R1 ch. 10 | [general-practice] |

## GE generator models (appendix table)

Source: GE Vernova catalog GEA35421, 10/2025, p.78 [OEM]. Rated PF 0.8 at 50 Hz and 0.85 at 60 Hz.

| Family | Output | Paired with | Models (MVA, Hz) | Max MVA (50/60 Hz) | Efficiency (50/60 Hz) | Terminal voltage (50/60 Hz) |
|---|---|---|---|---|---|---|
| Air-cooled | 30–320 MW | LM/TM2500, LM6000, LMS100, B/E/F-class GTs, small STs | A35 (105/145), A39 (200), A70 (260, 60), A74 (295, 50), A78 (400, 50) | 400 / 260 | up to 98.9% / 98.8% | up to 21 / 18 kV |
| Hydrogen-cooled | 240–605 MW | F/H-class | H35 (285), H53 (355/405), H65 (450/545), H78 (750), H84 (625/710) | 750 / 710 | up to 99.0% / 99.02% | up to 23 / 26 kV |
| Water-cooled | 530–920 MW | H-class | W84 (790), W86 (975/875), W88 (1,100) | up to 1,100 / 875 | up to 99.08% / 98.98% | up to 24 / 25 kV |

GE also claims its Mark VIe control system gives "+3.9% availability" versus non-GE control systems, valued at an assumed $5.2M/yr (same catalog, p.70) [vendor-claim]. Other GE generator facts (same catalog, p.22, p.28–29, p.66–67) [OEM]: more than 12,200 turbine generators installed; Class F insulation; Tetraloc and re-tightenable end windings with sliding axial supports; core suspension; robotic rotor-in inspection; ships with rotor installed; availability "0.38% above the industry average" [vendor-claim]; factories in Schenectady, Richmond, Morelia, Birr, Wroclaw, Bucharest, Jebel Ali, Hangzhou; service range 20 to 1,090+ MVA; 1,000+ rewinds in the last decade.

## Siemens SGen range

Master table (latest edition of each document). Speeds are derived from 120 f / P; the brochures do not print rpm.

| Parameter | SGen-100A-4P (2013) | SGen-100A-2P (c. 2016–18) | SGen-1000A (2012) | SGen-3000W (2021) |
|---|---|---|---|---|
| Poles / rotor | 4-pole, solid salient pole | 2-pole | 2-pole | 2-pole |
| Speed 50/60 Hz (derived) | 1,500 / 1,800 rpm | 3,000 / 3,600 rpm | 3,000 / 3,600 rpm | 3,000 / 3,600 rpm |
| MVA, 50 Hz | 25–70 | 25–370 | 165–350 | up to 1,300 (cover 540–1,300) |
| MVA, 60 Hz | 25–65 | 25–370 | 165–310 | up to 1,300 |
| Design PF | 0.80–0.90 | 0.80 (50 Hz) / 0.85 (60 Hz) | 0.8–0.9 | 0.8 (50 Hz) / 0.85 (60 Hz) |
| Efficiency | up to 98.5% | up to 98.9% | >98.8% | up to 99% |
| Terminal voltage 50 Hz | 6.3–15.0 kV | 6.3–20 kV | 10.5–20 kV | up to 27 kV |
| Terminal voltage 60 Hz | 6.3–13.8 kV | 6.3–20 kV | 13.8–18 kV | up to 26 kV |
| Cooling | TEWAC, CACA or OAC; rotor indirectly air-cooled | air | air, OAC or TEWAC | H₂ rotor and core + water-cooled stator bars (hollow stainless steel) |
| Insulation | MICALASTIC, GVPI | GVPI | Class F, MICALASTIC GVPI | Class F |
| Excitation | brushless standard (optional PMG); static optional | not stated | static or brushless | bolt-on static |
| Environment | welded casing, enclosure | −20 to +50 °C; C3, C5-M optional | indoor and outdoor | outdoor capable |
| Weight | — | — | — | up to 425 t (50 Hz) / 390 t (60 Hz) |
| Cycling | "long service life" | up to 10,000 start/stop cycles | — | 10,000 start/stops without rotor removal |
| Label | [OEM-old] | [OEM-old] | [OEM-old] | [OEM] |

Edition changes (data drift) — Siemens brochures [OEM-old] vs 2021 fact sheet [OEM]:

| Item | Older edition | Newer edition |
|---|---|---|
| SGen-1000A PF | 0.85 (2008) | 0.8–0.9 (2012) |
| SGen-1000A efficiency | up to 98.94%, "record" for air-cooled (2008) | >98.8% (2012) |
| SGen-1000A enclosure | IP55 (IEC34-5), outdoor (2008) | outdoor and indoor (2012) |
| SGen-3000W range | 675–940 MVA (50 Hz), 600–1,270 MVA (60 Hz) (2008) | 540–1,300 MVA / up to 1,300 MVA (2021) |
| SGen-3000W voltage | 15–21 kV (50 Hz), 16–27 kV (60 Hz) (2008) | up to 27 kV (50 Hz), up to 26 kV (60 Hz) (2021) |
| SGen-3000W PF | 0.85 both (2008) | 0.8 (50 Hz) / 0.85 (60 Hz) (2021) |
| SGen-3000W enclosure | IP64 (2008) | outdoor capable (2021) |
| SGen-3000W blower / coolers / seal | multi-stage blower; four vertical coolers; carbon-ring "Performance Plus" seal (2008) | 1-stage axisymmetric blower; axial coolers integral to frame; gland seals (2021) |
| SGen-3000W excitation | static or brushless (2008) | bolt-on static (2021) |
| Publisher | Siemens AG / Siemens Power Generation | Siemens Energy (spun off) |

References in Siemens brochures [OEM-old]:

| Plant | Net plant output | Generator | Source |
|---|---|---|---|
| Wesel waste incineration | — | SGen5-100A-4P, 27.7 MVA, 10.5 kV | SGen-100A-4P 2013 p.4 |
| BEC Cuijk wood-fired CHP | — | SGen5-100A-4P, 38.1 MVA, 10.5 kV | same |
| Stora Enso Eilenburg paper mill | — | SGen5-100A-4P, 42.2 MVA, 10.5 kV | same |
| Jebel Ali L2, UAE | 410 MW | 256 MVA (SGen-1000A) | SGen-1000A 2012 p.4 |
| Simmering 1, Austria | 894 MW | 315 MVA | same |
| Ambarli, Turkey | 560 MW | 350 MVA | same |

Fleet claims: SGen-100A-2P more than 1,900 references, built in Erfurt; SGen-1000A brochure: more than 9,000 generators built and more than 700 GW installed over 100 years; Westinghouse Power Generation patents acquired. [OEM-old]

## Generator efficiency

| Machine | Efficiency | Date | Source | Label |
|---|---|---|---|---|
| Siemens SGen-100A-4P | up to 98.5% | 2013 | brochure p.3 | [OEM-old] |
| Siemens SGen-100A-2P | up to 98.9% ("world class") | c. 2016–18 | brochure p.2–3 | [OEM-old] |
| Siemens SGen-1000A | up to 98.94% at rated load (2008); >98.8% (2012) | 2008 / 2012 | brochures | [OEM-old] |
| Siemens SGen-3000W | up to 99% | 2008 / 2021 | brochure / fact sheet | [OEM-old] / [OEM] |
| GE air / H₂ / water families | up to 98.9/98.8%; 99.0/99.02%; 99.08/98.98% (50/60 Hz) | 10/2025 | GE catalog p.78 | [OEM] |
| Illustrative loss | ≈1.1% of output at 98.9%: ≈3 MW of heat on 370 MVA at 0.8 PF (296 MW) | — | derived arithmetic | [illustrative] |

## Generator voltage and speed by unit

| Unit | Generator | Voltage | Speed / poles | PF | Date | Source | Label |
|---|---|---|---|---|---|---|---|
| Brush BDAX 72-290ER (≈70 MW GT) | air-cooled turbogenerator | 13.80 kV | 3,600 rev/min, 60 Hz | 0.850 | 21 Jun 2011 | Brush data sheet (CAISO filing) | [OEM-old] |
| GE LM6000PD SPRINT (Peru contract) | air-cooled, 2-pole, brushless | 13.8 kV | 3,600 rpm, 60 Hz | — | 26 Sep 2008 | GE contract, SEC Exhibit 10.11 | [OEM-old] |
| GE TM2500 DLE | air-cooled, brushless | 13.8 kV (60 Hz) / 11.5 kV (50 Hz) | 2-pole (inferred from free PT at 3,000/3,600 rpm) | 0.90 | 03/2025 | GE TM2500 DLE brochure p.5 | [OEM] |
| GE TM2500+ (2008 launch) | Brush 170ER | — | — | — | 2 Dec 2008 | GE Energy press release, 2 Dec 2008 | [OEM-old] |
| GE LMS100 | 2-pole, 3-phase, brushless; air-cooled std, TEWAC option; NEMA Class F, Class B rise | not recoverable | 3,600 rpm PT (60 Hz sheet) | 0.85 continuous | 10/2013 | GE fact sheet GEA18632B (decoded) | [unverified] |
| Solar Titan 130 | salient pole, 3 phase, 6 wire, wye, synchronous; PMG exciter; NEMA Class F, Class B rise; ODP/TEAAC/TEWAC | 6,600–13,800 VAC | 4-pole, 1,500/1,800 rpm | — | ©2009 | Solar data sheet | [OEM-old] |
| Stewart & Stevenson GTS-3200 (Kawasaki M1T-21) | 4-pole Kato or Leroy-Somer, brushless PMG; 4,000 kVA alternator, 3,200 kW | 480 V or 13.8 kV | 1,800 rpm, 60 Hz | 0.8 ("load application capacity") | ©2023 | S&S spec sheet | [OEM] |
| GE 7A6 on MS6001FA | air/TEWAC | — | — | 0.85 (82 MVA) | 11/2026 | reference course R1 ch. 10 | [general-practice] |
| Wärtsilä 34SG | direct-coupled at engine speed | — | 750 rpm (50 Hz) / 720 rpm (60 Hz) | — | 11/2026 | Wärtsilä page | [OEM] |
| SGen5-100A-4P references | 4-pole | 10.5 kV | 1,500 rpm (derived) | — | 2013 | Siemens brochure | [OEM-old] |
| Mariposa (4×LM6000PC Sprint) | — | 13.8 kV → 230 kV export | — | — | Nov 2010 | Mariposa FDOC, BAAQMD | [permit] |
| Pico (2×LM6000PC Sprint + STG) | — | 13.8/115 kV step-up | — | — | Mar 2003 | Pico CEC Staff Assessment p.355 | [permit] |
| Shipboard shaft generators (converted supply ships) | — | 440 V / 60 Hz or 400 V / 50 Hz | — | — | July 2022 | CE Delft p.94, p.111 | [independent] |

## Grid and synchronizing limits

| Rule | Value | Where | Date | Source | Label |
|---|---|---|---|---|---|
| FERC pro forma LGIA | 0.95 leading – 0.95 lagging at continuous rated output | POI | 16 Jun 2016 (Order 827, citing Order 2003) | FERC | [gov] |
| FERC Order 827 (non-synchronous) | 0.95/0.95 dynamic | high side of generator substation | effective 21 Sep 2016 | FERC | [gov] |
| CAISO synchronous generators | 0.95 leading – 0.90 lagging | generator terminals | 4 Oct 2019 | CAISO white paper | [gov] |
| Sync closing angle | ±10° | breaker | 04/2024 | IEEE PSRC J20 (C50.12/C50.13) | [independent] |
| Sync voltage difference | 0 to +5% | generator vs system | 04/2024 | IEEE PSRC J20 | [independent] |
| Sync slip | ±0.067 Hz (synchroscope 4 rpm) | — | 04/2024; 2012 | IEEE PSRC J20; SEL/Thompson | [independent] |
| 180° out-of-phase | 2 pu voltage; 6 pu current vs 5 pu bracing | J20 example (X''d 0.20, GSU 0.10, system 0.033 pu) | 04/2024 | IEEE PSRC J20 | [independent] |
| Island frequency hold | ±4.5% transient for 100% block load; ±0.3% steady | ISO 8528-5 | ©2023 | S&S GTS-3200 | [OEM] |

## Switchgear and generator breakers

| Item | Rating | Application | Date | Source | Label |
|---|---|---|---|---|---|
| GCB standard | IEEE C37.013 → IEC/IEEE 62271-37-013:2021, 1 kV to 38 kV | generator breakers | 2021 | IEC webstore | [independent] |
| Siemens GMSG-GCB | 15 kV, draw-out vacuum, up to 63 kA short-time, up to 4,000 A fan-cooled | 10–80 MW machines in standard metal-clad switchgear | accessed 11/2026 | Siemens page | [OEM] |
| Siemens 3AH36/37/38 | up to 500 MVA and 110 kA | larger generators | accessed 11/2026 | Siemens page | [OEM] |
| GE Vernova GCBs | to 30,000 A natural, 40,000 A enhanced cooling; 3,000+ installations | plants 50–1,500 MW | accessed 11/2026 | GE Vernova Grid Solutions | [OEM] |
| 7EA generator breaker retrofill | 5,000 A, 63 kA, self-cooled; under a week per position | replaces Magne-Blast / PACS cells | 2025 | CCJ No. 81, p.104–106 | [trade-press] |
| LMS100 package option | 15 kV-rated generator breaker | LMS100 | 10/2013 | GE fact sheet (decoded) | [unverified] |
| MV switchgear class | 5–38 kV | metal-clad lineups | — | course research note H3 §4.3 | [general-practice] |
| SF₆ breaker leakage (GHG inventory) | 150 lb at 0.1% leak (Mariposa); 85 lb at 1% (La Luz) | plant HV breakers | Nov 2010; Feb 2022 | Mariposa FDOC p.35; La Luz Title V p.36 | [permit] |

## GSUs and substations

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| GE TM2500 packaged substation | 2 × 42 MVA GSU containers, 13.8 kV (60 Hz) → 145 kV-class GIS (138/115 kV at 60 Hz; 132/110 kV at 50 Hz); 40 kA short-circuit; 650 kV BIL | 2014 | GE eBOP brochure GEA12798A | [OEM-old] |
| TM2500 GSU at 50 Hz | 35 MVA, 11.5 kV | 2014 | same | [OEM-old] |
| eBOP install claim | "from 3-4 months to 3-4 weeks"; cost "up to 50%" lower | 2014 | same | [vendor-claim] |
| Typical GSU ratio | 11–13.8 kV → 115–138 kV, up to 500 kV | — | course research note H3 §4.4 | [general-practice] |
| PE6000 delivery voltage | up to 500 kV; 48,972 kW net at HV bushings | Jan 2026 | PROENERGY brochure | [OEM] |
| Osman Khan powership substation | 100–420 kV | July 2022 | CE Delft p.81 | [independent] |
| Shark / Seal class powerships | 70–170 kV / 36–170 kV | July 2022 | CE Delft p.86–119 | [independent] |

## Supply chain: lead times, demand and prices

Canonical home: [data/lead-times](lead-times.md), [data/prices](prices.md).

| Item | Value | Period | Source | Label |
|---|---|---|---|---|
| GSU lead time | ≈144 weeks (≈2.8 years) | Q2 2025 | Wood Mackenzie via EEPower, 27 Aug 2025 | [analyst] |
| GSU lead time (alternative readings) | 143 weeks (search summary); "surpassed 160 weeks by Q1 2026" (one article, uncorroborated) | Q2 2025; Q1 2026 | search summaries | [unverified] |
| Power transformer lead time | 128 weeks (≈2.5 years); both >100 weeks since 2023 | Q2 2025 | WoodMac via EEPower | [analyst] |
| MV switchgear lead time | ≈44 weeks average | Q2 2025 | WoodMac via POWER, 2 Jan 2026 | [analyst] |
| GSU demand | +274% | 2019–2025 | WoodMac via EEPower / POWER | [analyst] |
| Power transformer demand | +116% | 2019–2025 | same | [analyst] |
| Power transformer supply deficit | 30% (projected) | 2025 | same | [analyst] |
| GSU price | +45% | since 2019 | WoodMac via POWER | [analyst] |
| Power transformer price | +77% | since 2019 | same | [analyst] |
| MV circuit-breaker price | +47% | since 2021 | same | [analyst] |
| MV switchgear price | +50% | since 2021 | same | [analyst] |
| Transformer import tariffs | up to 50% on some imports; Section 232 steel/aluminium expansion | 2025–26 | POWER, 2 Jan 2026 | [trade-press] |
| Siemens Energy North Carolina grid-equipment hub | sold out for first two years | 17 Nov 2026 | Utility Dive | [trade-press] |
| PROENERGY slot reservation | "continual 2 GW" for generators, GSUs and switchgear | Jan 2026 | PROENERGY brochure | [vendor-claim] |
| Turbine generator (30–60 MVA) lead time | no public figure | — | gap | — |

## Generator inspection and life data

Canonical generic intervals: [data/maintenance-intervals](maintenance-intervals.md).

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| BRUSH inspection ladder | annual/8,000 h minor; Level 1 25,000 h; Level 2 50,000 h; Level 3 100,000 h (rotor out); design life ≈30 years | 2024–25 | ProEnergy PEC2024 via CCJ No. 81, p.101–102 | [trade-press] |
| Brush OEM rotor-out (forum quote) | 50,000 h; robot crawler may extend to 100,000 h | 2024–25 | CCJ No. 81, p.61 | [trade-press] |
| GE GEK 103566 (1994) | minor 30 months; major 60 months; first major after 1 year | 1994 | Ilie in CCJ No. 53, p.62 | [trade-press] |
| GE GEK 103566 Rev J (2014) | hours/starts-based; some plants 6–10 years between majors | 2014 | CCJ No. 53, p.63 | [trade-press] |
| GE GEK 103566 Rev L (2017) | rotor out only for repair; borescopic and robotic inspections | 2017 | CCJ No. 53, p.63 | [trade-press] |
| 7EA rewind case | ≈2,000 starts, <15,000 h, ≈30 years | 2025 | CCJ No. 81, p.61–62 | [trade-press] |
| 8 rotors pulled at 12 years | 12–15k h, 5,500–6,000 starts; only cleaning needed | 2025 | same | [trade-press] |
| First rotor-out at 138k h | after robotic inspections at 50k and 100k h; minimal findings | 2025 | same | [trade-press] |
| Jacking-oil hoses | replace every 5 years minimum | 2025 | same | [trade-press] |
| Siemens SGen design cycles | up to 10,000 start/stop cycles | c. 2016–21 | Siemens SGen-100A-2P; SGen-3000W 2021 | [OEM-old] / [OEM] |
| Siemens GVPI fleet | >1,650 windings since 1988, 25.5 million h, 322,000 start/stops, no insulation-caused stator failures reported | 2017 | Siemens in CCJ No. 53, p.58 | [vendor-claim] |
| Stator restack | >100 days → as few as 20 with bonded core "donuts" | 2017 | same | [vendor-claim] |
| Loop-test kit | 480 V at 100 A vs plant 4,160 or 6,900 V at 100–700 A | 2017 | same | [vendor-claim] |
| FT8 AVR + synchronizer upgrade (Brush A30 → A3100; SEL 700G) | planned 37 days, done in 14 | 2025 | CCJ No. 81, p.87 | [trade-press] |
| LMS100 peaker fleet (23 units) | generator 4% of forced-outage incidents, 1% of forced-outage hours | Nov 2015–Oct 2016 | ORAP in CCJ No. 53, p.80–81 | [trade-press] |
| Stator cooling-water chemistry | low-DO <50 ppb; high-DO >2 ppm; H₂ purity >98% if gas-to-water leaks | 2017 | EPRI catalog p.27–28, p.80–85 | [independent] |
| Insulation stress | most designs below ≈70 V/mil; lab failure above ≈200 V/mil | 2017 | Maughan, CCJ No. 53, p.36 | [trade-press] |

## Frequency conversion references

| Item | Value | Date | Source | Label |
|---|---|---|---|---|
| Yamama Cement SFC | 4 × 20 MW PCS6000, 60 Hz generators → 50 Hz line | accessed 11/2026 | Hitachi Energy page | [OEM] |
| N'Kossa II LPG vessel SFC | 2 × PCS100, 1,650 kVA each, 60 ↔ 50 Hz | undated | ABB article (search excerpt for kVA) | [OEM] |
| ABB SureWave SFC efficiency | ≈96% full load, 250 kVA–10 MVA | undated | ABB brochure (marketing) | [OEM] |
| GE 7FA conversion paper | 175 MW ISO at 60 Hz, 60 → 50 Hz options | 2003 | ASME IJPGC (abstract) | [independent] |
| Gearbox loss | ≈2% of turbine power | c. 2006 | NETL handbook p.4 | [gov] |
| Gearbox practical limit | above ≈60 MW | pre-2020 | GE US Patent 5,694,026 | [OEM-old] |

## Conflicts and gaps

- GSU lead time 144 vs 143 vs ">160" weeks: use about 144 weeks (WoodMac Q2 2025).
- Siemens SGen-3000W and SGen-1000A edition differences (table above): cite 2021 for SGen-3000W; SGen-1000A band appears superseded by SGen-100A-2P (inference).
- SGen-3000W cover (540–1,300 MVA) vs its own table ("up to 1,300 MVA", no lower bound).
- LMS100 generator data come from a font-corrupted, decoded 2013 fact sheet; generator voltage is not recoverable.
- TM2500 DLE PF 0.90 (GE 03/2025) is higher than the 0.85 typical of 60 Hz generators; check it against the buyer's reactive requirement.
- Gaps: no public lead time or price for 30–60 MVA turbine generators; no GSU impedance, losses or condition-test data; no switchgear interrupting ratings for named packages beyond the LMS100 15 kV option.
