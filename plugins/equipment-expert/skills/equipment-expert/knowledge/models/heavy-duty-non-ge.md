---
id: models/heavy-duty-non-ge
title: Non-GE heavy-duty frames (Siemens / Omterra SGT5 and SGT6, Mitsubishi M501 / M701 / J-class, Ansaldo and ex-Alstom GT24 / GT26 / GT36 / GT13E2, others)
type: model
covers: [SGT6-2000E, SGT6-5000F, SGT6-8000H, SGT6-9000HL, SGT5-2000E, SGT5-4000F, SGT5-8000H, SGT5-8000HL, SGT5-9000HL, SCC6, SCC5, Bristow, Mitsubishi J-class, M501DA, M501F, M501G, M501J, M701D, M701J, M701JAC, Joetsu, Ansaldo, GT24, GT26, GT36, GT13E2, Alstom, Westinghouse 501F, V94, Siemens Energy backlog, MHI backlog]
as_of: 2026-11
related: [models/ge-heavy-duty, models/siemens-industrial, models/mitsubishi-aero-and-h25, concepts/gas-turbine-principles, concepts/cycles-and-steam-side, concepts/maintenance-and-life, concepts/frequency-conversion, concepts/market-2024-2026, data/lead-times, data/prices, data/maintenance-intervals, cases/us-peaker-and-cc-plants]
---

# Non-GE heavy-duty frames

Heavy-duty "frame" turbines are built like steam turbines: heavy horizontally split casings opened in place, a single shaft turning the generator directly at exactly 3,000 rpm (50 Hz) or 3,600 rpm (60 Hz). This file covers Siemens/Omterra (SGT5 = 50 Hz, SGT6 = 60 Hz), Mitsubishi (M501 = 60 Hz, M701 = 50 Hz family, J-class), and the Alstom lineage now split between GE (GT13E2) and Ansaldo (GT26, GT36). GE frames are in [models/ge-heavy-duty](ge-heavy-duty.md). Siemens frame ratings are **gross**; GE's catalog ratings are **net**.

## At a glance

Siemens: simple cycle, ISO, gross, natural gas — Siemens portfolio catalog, 2019, p.11–31, p.64 [OEM-old] unless marked.

| Model | MW (basis) | Hz / drive | Efficiency / heat rate | Combustor, NOx | Start / ramp | Role | Source | Label |
|---|---|---|---|---|---|---|---|---|
| SGT6-2000E | 117 MW gross ISO | 60 Hz, 3,600 rpm direct | 35.4%; 10,169 kJ/kWh | Two silo combustors | Up to 27 MW/min | Utility, industry | Siemens portfolio catalog, 2019, p.31 | [OEM-old] |
| SGT5-2000E | 187 MW gross ISO | 50 Hz, 3,000 rpm | 36.5%; 9,863 kJ/kWh | Two silo combustors; burns HFO/crude | — | Utility, industry | Siemens 2019, p.29 | [OEM-old] |
| SGT6-5000F | 215 / 260 MW gross ISO (two ratings) | 60 Hz direct | 39.5 / 40.0%; 9,114 / 9,000 kJ/kWh | ULN combustor, NOx ≤9 ppm | 200 MW in 10 min from turning gear; 40 MW/min | Utility CC, peaking | Siemens 2019, p.25 | [OEM-old] |
| SGT5-4000F | 329 MW gross ISO | 50 Hz direct | 41.0%; 8,780 kJ/kWh | Annular walk-in combustor | — | 50 Hz utility CC | Siemens 2019, p.21 | [OEM-old] |
| SGT6-8000H | 310 MW gross ISO | 60 Hz direct | >40%; <9,000 kJ/kWh | Can-annular | — | Utility CC | Siemens 2019, p.64 | [OEM-old] |
| SGT5-8000H | 450 MW gross ISO | 50 Hz direct | >41%; <8,780 kJ/kWh | Can-annular | — | 50 Hz utility CC | Siemens 2019, p.15 | [OEM-old] |
| SGT6-9000HL | 405 MW gross ISO (2019); about 440 MW (2026) | 60 Hz direct | 42.6%; 8,451 kJ/kWh | Can-annular, 12 or 16 cans | 85 MW/min | Utility CC, now peaking too | Siemens 2019, p.11; Green Gas Turbines blog citing Siemens, 08/2026 | [OEM-old] / [trade-press] |
| SGT5-8000HL | 481 MW gross ISO | 50 Hz direct | 42.6%; 8,447 kJ/kWh | Can-annular | 85 MW/min | 50 Hz utility CC | Siemens 2019, p.11 | [OEM-old] |
| SGT5-9000HL | 593 MW gross ISO | 50 Hz direct | 42.8%; 8,411 kJ/kWh | Can-annular | 85 MW/min | 50 Hz utility CC | Siemens 2019, p.11 | [OEM-old] |
| GT13E2-210 (ex-Alstom, now GE Vernova) | 210 MW net ISO | 50 Hz | 38.0%; 8,980 Btu/kWh | NOx 15 ppm | Start 25/15 min (conv./peak); ramp 14/36 MW/min | 50 Hz utility, industry | GE Vernova Gas Power catalog, 10/2025, p.51, p.75 | [OEM] |
| GT24 (ex-Alstom, 60 Hz) | 187.7 MW | 60 Hz | 36.9%; PR 32 | Sequential (reheat) combustion | — | Utility | NETL Gas Turbine Handbook ch.1.1, c.2006, p.7 | [gov] |
| GT26 (ex-Alstom, now Ansaldo, 50 Hz) | 281 MW | 50 Hz | 38.3%; PR 32 (35 per UKERC) | Sequential (reheat) combustion | Min load 10% SC / 15% CC | Utility CC | NETL HB c.2006, p.7; UKERC/ETI 09/2016, p.13, p.31–32 | [gov] / [independent] |
| Mitsubishi J-class | No rating in inputs | 50 and 60 Hz models | Joetsu CC record 63.62% | — | — | Very large utility CC | KTH thesis 2023 citing Guinness | [independent] |

## Identity and variants

### Model numbers tell the frequency
- **Siemens:** SGT6 = 60 Hz (3,600 rpm), SGT5 = 50 Hz (3,000 rpm) — Siemens portfolio catalog, 2019 [OEM-old]. GE equivalent: 7 = 60 Hz, 9 = 50 Hz.
- **Mitsubishi:** M501 (60 Hz) and M701 (50 Hz) families, e.g. M501DA, M501F, M501G, M701D, M701J, M701JAC — NETL HB c.2006, p.41; UKERC/ETI 09/2016, p.11–13 [gov] / [independent]. The 50/60 Hz meaning of 501/701 is standard industry naming, not stated in inputs [general-practice].
- **Why separate models:** a frame turns its generator directly, so the 60 Hz version spins faster and is built smaller. The 50 Hz model is about 1.4–1.5 times the output of its 60 Hz sibling — UKERC/ETI review, 09/2016, p.10 [independent]. Examples: SGT5-8000H 450 MW vs SGT6-8000H 310 MW (Siemens 2019, p.64) [OEM-old]; GE 9HA.01 448 MW vs 7HA.01 290 MW (GE Vernova catalog, 10/2025) [OEM].
- **Why no gearbox:** a GE patent notes that above about 60 MW gearboxes become very bulky and prohibitively expensive — GE US Patent 5,694,026 via course research note H3 §2.1 [OEM-old]. So a 50 Hz frame offered into a 60 Hz market is the wrong product; it cannot practically be converted (see [concepts/frequency-conversion](../concepts/frequency-conversion.md)).

### Class letters
The letters E, F, G, H, HL, J are firing-temperature generations; each step fires hotter and compresses harder — NETL HB c.2006, p.12 [gov]. Course summary (from GE catalog data, 10/2025) [course-synthesis]:

| Class | Pressure ratio | Exhaust | SC efficiency | CC efficiency |
|---|---|---|---|---|
| E | ≈13 | 547–588 °C | 34–37% | ≈52–55% |
| F | ≈17–19 | 623–652 °C | ≈38.5% | ≈60% |
| H | ≈22–24 | 626–658 °C | 42–44% | 62–64%+ |

Optimum pressure ratio rises with firing temperature: about 13 for E-class, about 23 for H-class — UKERC/ETI, 09/2016, p.12 [independent]. Frames run pressure ratios of 12–24 vs up to 42 for aeros, and exhausts of about 630 °C vs about 450 °C — UKERC/ETI, 09/2016, p.10, p.30 [independent]. Rule of thumb: +55 °C (100 °F) firing temperature gives +10–13% power and +2–4% efficiency — NETL HB c.2006, p.35 [gov].

### Lineage and renames
| Machine | Lineage | Source | Label |
|---|---|---|---|
| Siemens SGT5/SGT6 | Siemens Energy, rebranding to Omterra from 2026 (SGT → OGT across the range); older Siemens names: V-frames (e.g. V94.2K, V94.3A); Siemens Westinghouse name used c.2006; Westinghouse Power Generation patents acquired | Omterra pages ©2026; NETL HB c.2006; UKERC/ETI 09/2016, p.42–48; Siemens SGen-1000A brochure 2012, p.3 | [OEM] / [gov] / [independent] / [OEM-old] |
| Westinghouse 501F / 501FD | 501F-class frames in US plants (e.g. NV Energy Silverhawk 2x1 501FD); OEM attribution not given in inputs | BC / SNC-Lavalin 2013, p.37–39; CCJ No. 53, 2017, p.92–94 | [gov] / [trade-press] |
| Alstom GT13, GT24, GT26 | Alstom's power business went to GE; the GT26 went to Ansaldo; GE still services the ex-Alstom annular/silo fleet (GT13, GT24, GT26) and sells the GT13E2 | UKERC/ETI 09/2016, p.27; GE GER-3620P, 2021, p.28; GE Vernova catalog 10/2025, p.51 | [independent] / [OEM] |
| Mitsubishi | Mitsubishi Heavy Industries / MHPS / Mitsubishi Power; merged thermal business with Hitachi in 2014 | NETL H2 review 08/2022; Mitsubishi pages | [gov] / [OEM] |
| Ansaldo GT36 | Ansaldo H-class (0–50% H2 claim) | KTH thesis, 2023, p.18 | [independent] |

### Other makers and models named in the inputs (not heavy-duty)
| Maker / model | Figure | Source | Label |
|---|---|---|---|
| Kawasaki M1T-21 in Stewart & Stevenson GTS-3200 set | Turbine 22,000 rpm, output 1,800 rpm at 60 Hz; 4-pole Kato or Leroy-Somer alternator, brushless PMG | Stewart & Stevenson GTS-3200 spec sheet, ©2023 | [OEM] |
| Kawasaki GPB17D / GPB50D | Air-bleed systems to stay compliant at part load (single-digit and 15 ppm systems) | Wikipedia "Dry low emission", 11/2026 | [unverified] |
| Kawasaki micro-mix combustor | 100% H2 (2020 demo); conflicting account of DLN vs water injection (~50 ppm NOx) | NETL H2 review, 08/2022, p.21 | [unverified] |
| EGT Typhoon | Below 10 ppmvd with radial inward-injection pilot burners | Wikipedia "Dry low emission", 11/2026 | [unverified] |
| MAN gas turbines | DLE 20% H2; diffusion 60% | NETL H2 review, 08/2022 | [gov] |
| Baker Hughes NovaLT5-1 | Listed in the 2021 Baker Hughes size chart, dropped in 2025 | Baker Hughes LM6000PF overviews 2021/2025 | [OEM] |
| Boom Supersonic "Superpower" | 42 MW turbines; 1.21 GW to Crusoe | Baxtel, 29 Apr 2026 | [trade-press] |

## Design and package

### Combustor types
| Type | Example | Source | Label |
|---|---|---|---|
| Silo (two tall external chambers lined with ceramic tiles) | SGT5-2000E / SGT6-2000E; cold-end generator drive | Siemens 2019, p.32 | [OEM-old] |
| Annular (one ring; walk-in, replaceable heat shields, hybrid burners) | SGT5-4000F | Siemens 2019, p.22 | [OEM-old] |
| Can-annular (ring of 12–16 cans) | SGT-8000H, SGT-9000HL | Siemens 2019, p.12, p.18 | [OEM-old] |
| Sequential / reheat (fuel burned twice) | GT24 / GT26: the only commercial example | UKERC/ETI 09/2016, p.13 | [independent] |

### Siemens architecture highlights (Siemens portfolio catalog, 2019, key-feature cutaways) [OEM-old]
- **HL class (p.12):** 12-stage compressor with VIGV plus 2 fast-acting VGV stages; can-annular, 12 or 16 cans, dual fuel; 4-stage fully air-cooled turbine; single tie-bolt rotor with Hirth serrations (allows on-site de-stacking); Hydraulic Clearance Optimization (HCO); **vane 1 and blades 1 and 4 replaceable without lifting the cover**.
- **8000H (p.18):** VIGV plus 3 VGV stages; 4-stage turbine.
- **4000F (p.22):** 15-stage compressor; annular combustor with replaceable heat shields; hybrid burners; 4-stage turbine.
- **5000F (p.26):** 4-stage turbine; ULN combustor giving single-digit NOx down to 30% load; external rotor air cooler.
- **2000E (p.32):** two silo combustors with ceramic tiles; cold-end generator drive; emissions-compliant to 45% load; fast-acting IGVs help stabilise grid frequency.

### Mitsubishi steam cooling
- G and H class use closed-loop **steam cooling** instead of open air-film cooling: steam from the bottoming cycle at about 5 MPa, up to about 600 °C, through the combustor liners (G and H), and in the H class also through stage-1 and stage-2 blades, vanes and blade rings. No cooling air mixes into the gas path, so mixing losses fall and thermal fatigue in cyclic part load is reduced. Interlocks watch steam temperature, steam-to-shell pressure difference (leak detection) and liner ΔP — NETL HB c.2006, p.28, p.41–45 [gov]; engineering reference guide (course R1) [general-practice].
- Later MHI 701JAC (and GE 9HA) went back to **air** cooling for operating flexibility (less coupling between gas turbine and steam cycle); the 701J was steam-cooled, as was GE's first H at Baglan Bay (2002) — UKERC/ETI, 09/2016, p.12–13 [independent].

### Weight and logistics
| Item | Weight | Source | Label |
|---|---|---|---|
| SGT6-8000H | about 289 t, before the generator | Siemens 2019, p.64 | [OEM-old] |
| SGT6-9000HL | 305 t | Siemens 2019, p.11 | [OEM-old] |
| SGT5-8000H | 445 t | Siemens 2019, p.15 | [OEM-old] |
| Siemens SGen-3000W water-cooled generator (540–1,300 MVA) | up to 425 t (50 Hz) / 390 t (60 Hz) | Siemens Energy SGen-3000W fact sheet, 2021, p.3 | [OEM] |
| Frame 9F (older) for comparison | about 400 t for about 200 MW (vs LM6000 6 t for 40 MW) | NETL HB c.2006, p.35 | [gov] |

A frame purchase is a heavy-haul project: multi-axle trailers, cranes, roads and bridges become part of the price (course synthesis). See [models/ge-heavy-duty](ge-heavy-duty.md) for GE generator weights.

## Performance details

### Siemens simple-cycle detail (2019 catalog, gross ISO) [OEM-old]
| Model | PR | Exhaust flow kg/s | Exhaust °C | Other |
|---|---|---|---|---|
| SGT5-9000HL | 24.0 | 1,050 | 670 | GT turndown to 30% |
| SGT5-8000HL | 24.0 | 850 | 680 | as HL |
| SGT6-9000HL | 24.0 | 725 | 670 | as HL |
| SGT5-8000H | 21.0 | 935 | 630 | >1 M fired hours (series) |
| SGT6-8000H | 21.0 | 650 | 645 | — |
| SGT5-4000F | 20.1 | 724 | 599 | 350+ sold, 17 M EOH |
| SGT6-5000F | 17.0 / 19.5 | 478 / 586 | 612 / 592 | GT turndown 30%; CC turndown 20% |
| SGT5-2000E | 12.8 | 558 | 536 | ~300 sold + 270 licensed |
| SGT6-2000E | 12.0 | 368 | 532 | — |

### Siemens combined cycle
| Plant | 2019, net | 2025, gross | Source | Label |
|---|---|---|---|---|
| SCC5-9000HL 1x1 | 870 MW, >63% | 880 MW 1x1 / 1,760 MW 2x1, >64% | Siemens 2019 p.11–31; Siemens Energy CC technical data ©2025, p.7–14 | [OEM-old] / [OEM] |
| SCC5-8000HL 1x1 | 708 MW, >63% | — | Siemens 2019 | [OEM-old] |
| SCC6-9000HL 1x1 | 595 MW, >63% | 655 MW 1x1 / 1,310 MW 2x1, >64%, turndown <40% | as above | [OEM-old] / [OEM] |
| HL plant turndown | 40% (1x1) | <40% | as above | |
| SCC5-8000H | 665 MW at 61% | 675 MW at 62.4% (1x1); 1,350 MW at 62.4% (2x1) | as above | |
| SCC6-8000H | 460 MW at 61% | 472 MW at 61.9% | as above | |
| SCC5-4000F | 1S: 475 MW at 59.7% | 570 MW at 62.0% (385 MW GT version); 485 MW for the 329 MW version | as above | |
| SCC6-5000F | 1x1 325 / 387 MW at 59.5 / 59.6% | 391 MW at 60.5% (1 GT, 260 MW rating); 2x1 790 MW at 60.7% | as above | |
| SCC5-2000E | 275 MW at 53.3% | 290 MW at 55.6% | as above | |
| SCC6-2000E | 174 MW at 52.2% | 174 MW at 52.2% | as above | |

- F/H/HL plants use triple-pressure reheat steam above 600 °C — Siemens Energy CC technical data, ©2025 [OEM]. Below 5,625 kJ/kWh means above 64.0% (derived check: 3,600 ÷ 5,625 = 64.0%; Siemens Energy CC technical data, ©2025, p.13 [OEM]).
- **Siemens SGT6-9000HL, 2026:** 440 MW simple cycle, 655 MW CC at more than 64%, 85 MW/min — Green Gas Turbines blog citing Siemens, 08/2026 [trade-press].
- 1x1 = 1 GT + 1 HRSG + 1 ST; 2x1 = 2 GT + 2 HRSG + 1 ST; "1S" = single shaft (GT and ST on one generator) — Siemens 2019, p.21, p.25 [OEM-old].

### Speed and flexibility
- "Aeros for peaking, frames for baseload" is only a first guess now: the Siemens HL ramps at 85 MW/min, and a 420 MW SGT6-9000HL is being built as a peaker — Green Gas Turbines, 08/2026 [trade-press].
- SGT6-5000F: 200 MW in 10 min from turning gear; 40 MW/min — Siemens 2019, p.25 [OEM-old]. SGT6-2000E up to 27 MW/min (p.31).
- Siemens hot starts (restart within 12 hours): more than 40% less CO and about 35% shorter startup — Siemens V-frame user conference, reported in COMBINED CYCLE Journal No. 53, 2017, p.58 [trade-press].
- Older view: frame units (GE Frame 7, Siemens SGT6-5000) of 80–190 MW are "not capable of operating at less than 60% capacity", vs aeros of 14.3–50 MW running efficiently from 25 MW — Mariposa Energy Project FDOC, BAAQMD, 11/2010, p.11 [permit].
- Siemens FP10 fast-start combined cycle (259 MW) at about 75% load: about 8,000 Btu/kWh vs 8,566 for Mariposa's LM6000 peakers (about 6% better), but about $234 M incremental capital vs $185 M (+$49 M) — Mariposa response to comments, CEC docket 09-AFC-3, 10/2010, p.2–3 [permit].
- **GT24/GT26 sequential combustion:** best part-load efficiency, holding 93% of full-load efficiency at 50% load (CC); minimum load 10% (SC) / 15% (CC) — UKERC/ETI, 09/2016, p.31–32 [independent]. High fogging / wet compression capacity about 1.2% of air mass flow for the GT24/26 — NETL HB c.2006, p.50–51 [gov].
- Generic frame ranges: simple-cycle frame ramp 5–33%/min (mostly 7–15%/min); simple-cycle hot starts 12–30 min; minimum load 30–50% for simple-cycle frames (some up to 85%), 38–60% for frame-based CC — UKERC/ETI, 09/2016, p.32 [independent].

### Mitsubishi efficiency ladder
| Model (c.2004 table) | Firing temperature | SC efficiency | CC efficiency | Source | Label |
|---|---|---|---|---|---|
| M501DA | 1,250 °C | 34.9% | 51.4% | NETL HB c.2006, p.41, Table 5 | [gov] |
| M501F | 1,350 °C | 35.3% | 52.8% | same | [gov] |
| F3 | 1,400 °C | 37.0% | 57.1% | same | [gov] |
| G (steam-cooled combustor) | 1,500 °C | 38.7% | 58.0% | same | [gov] |
| G1 | — | 39.1% | 58.4% | same | [gov] |
| H (steam-cooled turbine and combustor) | — | — | 60.0% | same | [gov] |
| M701D (1984) | TIT 1,100 °C | — | below 50% | UKERC/ETI 09/2016, p.11–12 | [independent] |
| J-class | 1,600 °C | — | above 61% | UKERC/ETI 09/2016, p.11–12 | [independent] |

- **Records:** Joetsu Unit 1, Japan, 63.62% CC efficiency on 8 Dec 2022, 572 MW, TIT 1,650 °C (reported via Guinness) — KTH MSc thesis, 2023, p.14–15 [independent]. Ilijan (Philippines), steam-cooled, tested at 57.8% and 1,285.7 MW net — NETL HB c.2006, p.44 [gov].
- OEM record claims are time-stamped: Siemens HL "record-holder… exceeding 64%" (2025) vs GE Bouchain 62.22% "world record" (2016 catalog). Both are OEM claims [vendor-claim].

## Emissions and fuel

| Item | Figure | Source | Label |
|---|---|---|---|
| SGT6-5000F, Mitsubishi M501DA (and GE 7EA) | 9 ppm NOx at full load, ISO, pipeline gas (vendor data) | BC / SNC-Lavalin, 2013, p.65–67 | [gov] |
| SGT6-5000F | NOx ≤9 ppm; single-digit NOx down to 30% load (ULN) | Siemens 2019, p.25–26 | [OEM-old] |
| Siemens HL | Down to 2 ppm with SCR | Siemens documents (original page not identified in the inputs) | [unverified] |
| SGT5/6-2000E | Emissions-compliant to 45% load; burns HFO and crude (Shoaiba crude-oil CC) | Siemens 2019, p.29–32 | [OEM-old] |
| Westinghouse 501F plants (California) | 1.5–2.5 ppm NOx and 2–6 ppm CO with SCR plus oxidation catalyst (with GE 7FA, LM6000 plants) | BC / SNC-Lavalin, 2013, p.37–39 | [gov] |
| GT13E2-210 | NOx 15 ppm; H2 30%+ | GE Vernova catalog, 10/2025, p.75 | [OEM] |
| Siemens DLE on E/F/H frames | Up to 30% H2 (2019–2022 snapshot); H2DeCarb 50–60% | NETL H2 review, 08/2022, p.14–21 | [gov] |
| MHI | Diffusion up to 100% H2; DLN about 30%; multi-cluster 100% (target 2024); "100% by 2025" target | NETL H2 review, 08/2022 | [gov] |
| Ansaldo | FlameSheet retrofit up to 40% H2; GT36 0–50% H2 (2023) | NETL H2 review 08/2022; KTH thesis 2023, p.18 | [gov] / [independent] |
| GT26 | Accepts about 10% H2 on existing hardware; reheat (SEV) combustors especially sensitive to autoignition | UKERC/ETI, 09/2016, p.41, p.51 | [independent] |
| Diluent tolerance | Adding compressor stages (V94.2K) is one fix when diluents threaten surge margin | UKERC/ETI, 09/2016, p.42–43 | [independent] |
| H2 in an F-class (V94.3A study) | H2 with no diluent: +0.75 points CC, +1.36 points SC vs natural gas; steam dilution about −1 to −1.3 points; N2 0 to −0.4 points; PR rises from 17 to 18.5 (steam) or 19.7 (N2); output up to a third higher | Chiesa study via UKERC/ETI, 09/2016, p.47–48 | [independent] |

Forward-looking H2 dates (MHI 100% by 2025, Siemens first 100% DLE by 2023) were not confirmed as met in the inputs. Treat H2 percentages as capability claims needing hardware changes (see [concepts/fuels](../concepts/fuels.md)).

## Maintenance and life

| Item | Interval / figure | Basis | Source | Label |
|---|---|---|---|---|
| Siemens HL (SGT5/SGT6-9000HL, 8000HL) | 33,000 EBH or 1,250 equivalent starts | Equivalent base hours / equivalent starts; factors vary by frame and LTSA | Siemens portfolio catalog, 2019, p.11 | [OEM-old] |
| Siemens SGTx-2000E with upgraded (Si3D) parts | About 41,000 EOH and 1,500 starts | EOH | Siemens V-frame user conference, CCJ No. 53, 2017, p.61 | [trade-press] |
| Siemens rotor/casing inspection (RCIE) | Due at 100,000 EOH; Siemens working toward 200,000 EOH on baseload 2000E units; data from more than 100 SGTx-2000E and 48 SGTx-4000F overhauls since 2009 | EOH | CCJ No. 53, 2017, p.60 | [trade-press] |
| Ex-Alstom fleet inspection scheme (GT13, GT24, GT26) | Type A = borescope and visual without opening; Type B = A plus functional checks; Type C = opening and major inspection | — | GE GER-3620P, 2021, p.28 | [OEM] |
| Ex-Alstom rotor life | GT13 E1/E2 rotors 144,000 OH minimum; GT24/GT26 rotors 150,000 OH; GE asks owners to contact it 1–2 years before end of life | Operating hours | GE GER-3620P, 2021, p.35–36 | [OEM] |
| Generic industry baseline | Combustor inspection 8,000 EOH; HGP 24,000 EOH; major about 48,000–50,000 EOH; each OEM counts EOH differently | EOH | TWI Ltd FAQ, undated | [independent] |
| Large-frame major overhaul cost | "Several million dollars, varies by unit"; vendor content: 7FA-class major $4–8 M plus 10–15% contingency; $2–18 M depending on class and findings; OEM end-of-life assessment ending in a new rotor about $25 M | — | course research note H2 §7 (search summaries) | [unverified] |

- **How it is counted:** Siemens and the ex-Alstom fleet convert each start into equivalent hours (EOH, linear or elliptical); GE counts factored hours and starts separately — GE GER-3620P, 2021, p.5 [OEM]. On a frame every start eats into the inspection clock, so a peaking frame's records are read in starts as much as hours. See [concepts/maintenance-and-life](../concepts/maintenance-and-life.md) and [data/maintenance-intervals](../data/maintenance-intervals.md).
- Work is done in place with the casing open; a major outage takes weeks (course synthesis). The HL's replace-without-lifting design (vane 1, blades 1 and 4) shortens that.
- A seller listing "C-inspection done" on a GT24/GT26 means a full opening under the ex-Alstom A/B/C scheme.
- **Siemens generator notes** (CCJ No. 53, 2017, p.58) [trade-press]: emergency starts from standstill without lift oil can damage bearings (inspect according to the number of emergency starts); bonded stator-core "donuts" cut restack time from more than 100 days to as few as 20; a compact loop-test kit needs 480 V at 100 A instead of a plant-supplied 4,160 or 6,900 V at 100–700 A; Global VPI: more than 1,650 windings since 1988, 25.5 million hours and 322,000 start/stop cycles with "no stator failures attributed to insulation" (OEM claim; an AGTServices ad claims "numerous VPI stator failures since 2017") [vendor-claim].
- **Known issue case (501FD plant):** NV Energy Silverhawk, 520 MW summer peak, 2x1 501FD combined cycle: repeated cold-reheat tee cracks (July 2013 to Jan 2017, 18–55 h lost each) from feedwater leaking past the attemperator block valve — CCJ No. 53, 2017, p.92–94 [trade-press]. A steam-side failure; details in [cases/engineering-failure-cases](../cases/engineering-failure-cases.md).

## Fleet, market and value

### Siemens Energy (fiscal year ends 30 Sep)
| Item | Figure | Source | Label |
|---|---|---|---|
| Group backlog FY2026 | Record €164 bn; orders €68.1 bn | Turbomachinery Magazine, 13 Nov 2026; Siemens Energy Q4 FY2026 earnings release, 11 Nov 2026 | [trade-press] / [OEM] |
| Gas Services | Orders +46% to €32.8 bn; backlog +35% to €74 bn | same | [OEM] |
| Gas turbine orders FY2026 | Record 42 GW of unit orders; year-end commitments 104 GW incl. 39 GW of slot reservations expected to convert in FY2027 | same | [OEM] |
| Q3 FY2026 gas-turbine backlog | About 69–70 GW; one summary gave 95 GW (69 GW firm + 26 GW reservations) | Utility Dive / search summaries, 2026 | [trade-press] |
| Data-center share | More than 60% of US gas-turbine orders linked to AI data centers (2025); data-center customers about €15 bn of backlog, "less than 10% of the total" (CFO) | Utility Dive, 17 Nov 2026 | [trade-press] |
| Outlook | Orders at roughly the current pace through 2030, "possibly through 2035" (CEO); Q4 FY2026 gas orders "moderated somewhat" (project phasing, CFO) | Utility Dive, 17 Nov 2026 | [trade-press] |
| Capacity and investment | About €4 bn manufacturing investment by 2030; Charlotte, NC factory restart reported for 2028; medium GT capacity about 50 → 80 units/yr | Utility Dive 11/2026; PGJ 09/2026; Turbomachinery 11/2026 | [trade-press] |
| Service | GT service revenue expected to more than double by 2035; new 20-year service contracts about 5 percentage points higher margin | same | [trade-press] |

### Mitsubishi Heavy Industries (MHI / Mitsubishi Power)
| Item | Figure | Source | Label |
|---|---|---|---|
| FY2025 orders | 35 large-frame gas turbines (16 GW) | Utility Dive, 13 Aug 2026 | [trade-press] |
| Large-frame backlog | 35 GW, up from 23 GW a year earlier | same | [trade-press] |
| Delivery of orders booked in quarter to Jun 2026 | 2028–2030; MHI plans to double production capacity vs 2024 but not immediately double order intake | same | [trade-press] |
| Later statement | "We're talking about delivery at around 2031"; 2028 and 2029 slots "almost full" (Akihiro Ondo, CEO Mitsubishi Power Asia Pacific) | Energy Connects (Bloomberg), 28 Oct 2026 | [trade-press] |

- OEMs define backlog differently (Siemens in euros and GW "commitments"; MHI large-frame units only; GE GW incl. slot reservations). Do not add or compare them directly — course research note H2 §2.
- **Lead times (US, 2026):** new heavy-duty / large CC about 6 years to arrive, slots 2030–31 (Wood Mackenzie via Reuters, 9 Nov 2026) [analyst]; small/medium frames about 2 years (Enverus via PGJ, 09/2026) [analyst]. Canonical: [data/lead-times](../data/lead-times.md).
- **Ansaldo Energia is re-entering the US market** — Power Engineering, via search summary, date not given [unverified].
- **Cost baseline:** EIA 2023-dollar reference H-class simple-cycle plant $836/kW (pre-surge) and turbines about 20–30% of CC project cost (Wood Mackenzie, 04/2026) — see [data/prices](../data/prices.md). F-class 2+1 plant (2011 basis) $685/kW total, GT $214/kW; fixed plus variable O&M about $37–38/kW-yr — UKERC/ETI, 09/2016, p.36 [independent].
- **Used frames:** brokers offer older frames (Frame 5, 7EA, 9FA) as refurbished, relocated plants (USP&E inventory, search summary) [broker]. No non-GE used-frame price in the inputs (gap).

## Buyers and real projects

| Project | Equipment | Figures | Source | Label |
|---|---|---|---|---|
| Bristow, Oklahoma | SGT6-9000HL peaking plant | 420 MW, announced 06/2026, COD 2029 | Green Gas Turbines citing Siemens, 08/2026 | [trade-press] |
| Google (Wyoming) | More than 1 GW of Mitsubishi J-class turbines paired with 900 MW of Bloom fuel cells | — | SemiAnalysis, 10 Sep 2026 | [analyst] |
| Lausward Fortuna, Düsseldorf | SCC5-8000H 1S | 603.8 MW(e) plus up to 300 MW(th) | Siemens 2019, p.10–30 | [OEM-old] |
| Beni Suef / New Capital / Burullus, Egypt | 24 × SGT5-8000H | 3 × 4.8 GW | Siemens 2019 | [OEM-old] |
| Keadby II, UK | SGT5-9000HL | 840 MW 1x1 | Siemens 2019 | [OEM-old] |
| Lincoln County, NC (Duke) | HL validation | — | Siemens 2019 | [OEM-old] |
| Marsh Landing (NRG), California | 4 × SGT6-5000F, open cycle | 720 MW | Siemens 2019 | [OEM-old] |
| Shoaiba, Saudi Arabia | 10 × SGT6-2000E | Crude-oil combined cycle | Siemens 2019 | [OEM-old] |
| Joetsu Unit 1, Japan | Mitsubishi J-class CC | 63.62% (2022), 572 MW | KTH thesis 2023 | [independent] |
| Ilijan, Philippines | MHI steam-cooled CC | 57.8%, 1,285.7 MW net (test) | NETL HB c.2006, p.44 | [gov] |
| NV Energy Silverhawk | 2x1 501FD CC | 520 MW summer peak | CCJ No. 53, 2017 | [trade-press] |
| Araucaria, Brazil | 484 MW 2x1 501FD2 combined cycle | Sat in layup four years after its 2002 acceptance tests; recommissioned in seven weeks; then above 98% availability | COMBINED CYCLE Journal, "Equipment Layup", c.2008–09 | [trade-press] |
| GT13E2 fleet (now a GE Vernova product; canonical detail in [models/ge-heavy-duty](ge-heavy-duty.md)) | >190 units, >14 M operating hours; operates −50 °C to +55 °C; two modes (output or availability) | — | GE Vernova catalog, 10/2025, p.51 | [OEM] |

Buyers: utilities and IPPs buying 400 MW+ for efficiency and low $/kW; data centers usually prefer many smaller units for redundancy and speed, but very large campuses now take J-class and HL frames (course synthesis).

## Trader's checklist

1. **Frequency first:** SGT6 / M501 / 7-series serve 60 Hz; SGT5 / M701 / 9-series serve 50 Hz and cannot practically be converted.
2. **What is for sale:** a new frame is usually a factory slot years away (2030–31); check whether the slot is transferable. A used frame is a relocation project (foundations, cranes, steam side, permits).
3. **Rating and edition:** Siemens gross vs GE net; Siemens CC net (2019) vs gross (2025); ratings grow between editions (SGT6-9000HL 405 → 440 MW).
4. **Life:** EOH (Siemens, ex-Alstom) or factored hours and starts (GE). Ask for hours, starts, trips, fuel and the formula used. For Siemens HL: EBH and equivalent starts against 33,000 / 1,250.
5. **Inspection history:** last CI/HGP/major (or A/B/C for ex-Alstom); rotor and casing evaluation (RCIE at 100,000 EOH on 2000E/4000F); rotor end-of-life date.
6. **Upgrades:** which hardware (e.g. Si3D on 2000E) and which interval it supports.
7. **Generator:** weight (up to 390–425 t for the largest Siemens units), cooling, insulation records, emergency-start history.
8. **Emissions:** combustor type and ppm (5000F ≤9 ppm; 2000E compliant only to 45% load); SCR in scope?
9. **Logistics:** 289–445 t gas turbines plus the generator; route survey.
10. **Support:** OEM/LTSA status; ex-Alstom units are serviced by GE (GT13/24) or Ansaldo (GT26).

## Conflicts and gaps

**Conflicts**
- **SGT6-9000HL rating:** 405 MW (2019 catalog) vs about 440 MW (2026, via Green Gas Turbines). Product uprate; quote 440 MW with "2026, secondary source".
- **SCC6-9000HL 1x1:** 595 MW net (2019) vs 655 MW gross (2025): basis change plus uprate.
- **SCC5-9000HL 1x1:** 870 MW net >63% (2019) vs 880 MW gross >64% (2025).
- **Rating growth between Siemens editions:** SGT5-8000H 425 MW (~2015) vs 450 MW (2019); SGT6-5000F 250 MW vs 215/260 MW; SGT5-4000F efficiency 40.7% vs 41.0%.
- **Errors inside the 2025 Siemens CC sheet:** the SCC6-5000F single-GT block (391 MW) is headed "2 × 1"; the overview lists SCC5-4000F 1x1 at 570 MW, which is the 385 MW-version figure (the 329 MW version is 485 MW).
- **GT24/GT26 pressure ratio:** 32 (NETL HB c.2006, which elsewhere says industrial GTs run about 16:1) vs 35 (UKERC 2016). Use UKERC; reheat machines are the exception to class ranges.
- **GT13E2 2x1 ramp:** 28 MW/min (catalog p.51) vs 36 MW/min (p.75).
- **Siemens Q3 FY2026 backlog:** 69–70 GW vs 95 GW (incl. 26 GW reservations).
- **Efficiency records:** Siemens HL ">64%" (2025) vs GE Bouchain 62.22% (2016) vs Joetsu 63.62% (2022). Different dates, bases and claimants.
- **Global VPI reliability:** Siemens "no insulation-caused stator failures" vs an AGTServices ad; both interested parties.

**Gaps**
- No Mitsubishi J-class (M501J/M701J/JAC) ratings in any input.
- No Ansaldo GT26/GT36 current ratings; only 2006 GT24/GT26 figures.
- No Siemens F/H maintenance intervals besides HL and 2000E.
- No price signals for non-GE frames or slot reservations.
- Siemens SGT5/SGT6 generator pairings and weights per model not in inputs.
- Which OEM built the Silverhawk 501FD units is not stated.

## Sources
- Siemens Power and Gas, "Siemens gas turbine portfolio", ©2017–2019 (PGDG-B10006-06-7600), p.10–32, p.64 — [OEM-old]
- Siemens, gas turbine catalog older edition (PGDG-B10006-04), c.2015–16 — [OEM-old]
- Siemens Energy, "Gas turbines at combined-cycle power plants – Configurations and technical data", ©2025 — [OEM]
- Siemens Energy, SGen-3000W fact sheet, 2021 — [OEM]; Siemens SGen-1000A brochure, 2012 — [OEM-old]
- Green Gas Turbines, "Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison", 12/2025, updated 08/2026 — [trade-press]
- GE Vernova, "Gas Power Products and Services" catalog GEA35421, 10/2025 (GT13E2, GE comparisons) — [OEM]
- GE Vernova, GER-3620P "Heavy-Duty Gas Turbine Operating and Maintenance Considerations", rev. P, 2021 — [OEM]
- COMBINED CYCLE Journal No. 53 (2Q/2017, "2018 Outage Handbook"), Siemens V-frame user conference p.57–61; Silverhawk p.92–94 — [trade-press]
- NETL / C. Soares, Gas Turbine Handbook ch.1.1, c.2006 — [gov]
- J. Davison, UKERC/ETI review of gas turbines and hydrogen, 09/2016 — [independent]
- US DOE/NETL, hydrogen and natural gas turbines literature review, 08/2022 — [gov]
- I W. Sudiasa, KTH MSc thesis, 2023 (Joetsu record, GT36) — [independent]
- SNC-Lavalin for BC Ministry of Environment, "Regulatory Overview of Natural Gas Fuelled Turbine Emissions", 2013 — [gov]
- BAAQMD, Mariposa Energy Project Final Determination of Compliance, 11/2010; Mariposa response to comments, CEC docket 09-AFC-3, 10/2010 — [permit]
- Turbomachinery Magazine, 13 Nov 2026; Siemens Energy Q4 FY2026 earnings release, 11 Nov 2026; Utility Dive, 17 Nov 2026 and 13 Aug 2026; Energy Connects (Bloomberg), 28 Oct 2026; Pipeline & Gas Journal, 09/2026 — [trade-press] / [OEM]
- Wood Mackenzie via Reuters/Magica, 9 Nov 2026; Enverus via PGJ, 09/2026 — [analyst]
- SemiAnalysis, 10 Sep 2026 — [analyst]
- Engineering reference guide (course R1), 11/2026, not fact-checked — [general-practice]
- Stewart & Stevenson GTS-3200 spec sheet, ©2023 — [OEM]; Wikipedia "Dry low emission", 11/2026 — [unverified]; Baxtel, 29 Apr 2026 — [trade-press]
