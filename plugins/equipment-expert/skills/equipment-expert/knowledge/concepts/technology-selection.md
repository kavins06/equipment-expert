---
id: concepts/technology-selection
title: Technology selection and the market map (aeroderivative vs industrial vs heavy-duty vs reciprocating engine vs fuel cell)
type: concept
covers: [market map, aeroderivative, industrial gas turbine, heavy-duty frame, reciprocating engine, fuel cell, microturbine, size ladder, MW bands, who makes what, OEM lineage, Omterra, 50/60 Hz by family, engines vs turbines, data-center technology choice, lead time by class, cost per kW by class]
as_of: 2026-11
related: [data/model-ratings, models/reciprocating-engines, models/ge-lm2500-tm2500, models/ge-lm6000, models/ge-lms100, models/ge-heavy-duty, models/proenergy-pe6000, models/siemens-industrial, models/siemens-aero, models/heavy-duty-non-ge, models/solar-turbines, models/mitsubishi-aero-and-h25, concepts/data-center-power, concepts/ratings-and-performance, concepts/gas-turbine-principles, concepts/frequency-conversion, concepts/emissions, concepts/site-fit, data/lead-times, data/prices]
---

# Technology selection and the market map

Every offer says "gas turbine" or "genset". A trailer unit, an industrial machine, a heavy-duty frame and a gas engine are different businesses: different buyers, prices, lead times, permits, spares and maintenance. Almost everything about an offer follows from which family it is in. This file places any unit on the map and says when each technology wins.

## Key facts

- Four generating families matter to a trader: **aeroderivative** turbines (jet-engine cores), **industrial** turbines (a bit of both), **heavy-duty frames** (built like steam turbines) and **reciprocating gas engines**. Fuel cells compete for the same data-center buyer. — Green Gas Turbines, "Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison", 12/2025 (upd. 08/2026); Siemens gas turbine portfolio, 2019, p.51 [trade-press] [OEM-old]
- **Frames climb fast:** they start around 45 MW (old 6B), pass 240 MW with the 7F (7F.05 239 MW) and reach 430–570 MW with H-class. — GE Vernova catalog 10/2025 [OEM]
- **Size bands per unit:** gas engines about 3.5–19 MW; small industrial turbines about 6–38 MW (Solar Taurus 60 at 5.7 MW to Titan 350 at 38 MW); aeros about 25–116 MW; heavy-duty frames from 45 MW (6B.03) to 571 MW (9HA.02). GE alone spans a 24 MW LM2500 to a 1,600+ MW 2x1 9HA.02 plant. — course synthesis of OEM ratings; GE Vernova Gas Power catalog, 10/2025, p.16 [course-synthesis] [OEM]
- **Aeros compress harder:** pressure ratio up to about 42:1 vs 12–24:1 for frames, so higher simple-cycle efficiency but cooler exhaust (about 450 °C vs about 630 °C for a frame) and less gain from adding a steam cycle. — UKERC (Davison), 2016, p.10; GE LMS100 brochure, 2003 [independent] [OEM-old]
- **Frames win combined cycle at scale:** H-class plants pass 64% (GE 7HA.03 1x1 640 MW at 63.9%; Siemens SCC5-9000HL >64% gross). — GE Vernova catalog 10/2025 p.48; Siemens Energy CC technical data, 2025 [OEM]
- **Engines win simple-cycle efficiency and part load:** large gas engines reach about 45–50% at the generator terminals vs about 33–40% for small turbines, and hold it at part load by switching units off. — course research note H1 §5 (Wärtsilä, Jenbacher data) [course-synthesis]
- **Turbines win MW per unit and per tonne:** SGT-700 package about 170 t for 35 MW vs 20V34SG Balancer 136 t for about 10 MW and 18V50SG 377 t for about 19 MW. — Omterra OGT-700 page ©2026; Wärtsilä leaflets 2022 [OEM]
- **Heat:** turbines lose roughly 7% of output per +10 °C (and about 1.1% per +100 m); engines hold rating up to a design limit. — UKERC 2016 p.28 (citing GTW 2016); AOGR 2026 [independent] [trade-press]
- **Start to full load:** Cat G3516 Fast Response ≈7 s (claim); Wärtsilä 34SG <2 min fast start; SGT-A05 60 s; LM2500XPRESS ≈5 min; LM6000 5 min; LMS100 8 min; TM2500 <10 min; GE 7HA.03 10 min to full GT load; H-25 22 min. — OEM pages and catalogs, 2019–2026 [OEM] [vendor-claim]
- **"Aeros for peaking, frames for baseload" is only a first guess:** a 7HA.03 reaches full GT load in 10 min and ramps 75 MW/min; Siemens HL ramps 85 MW/min; a 420 MW SGT6-9000HL is being built as a peaker at Bristow, Oklahoma (COD 2029). — Green Gas Turbines 2026, citing GE 2025 and Siemens [trade-press]
- **Frequency is fixed by family:** big frames turn the generator directly at 3,000 or 3,600 rpm, so they are born 50 Hz or 60 Hz (GE 9 = 50 Hz, 7 = 60 Hz; Siemens SGT5 = 50 Hz, SGT6 = 60 Hz). Geared units (Solar, SGT-800, 6B/6F) are offered at both. Aeros with a free power turbine run it at 3,000 or 3,600 rpm; the classic LM6000 drives a 60 Hz generator from its LP shaft. Engines run at generator speed (34SG 750/720 rpm). — Siemens portfolio 2019; GE catalog 2017/2025; Wärtsilä 2026 [OEM] [OEM-old]
- **Maintenance philosophy differs:** aeros swap the engine or core (GE lease-engine change-out 24–48 h; SGT-A35 gas generator ≤24 h); frames are opened in place on factored hours and starts (Siemens HL 33,000 EBH / 1,250 equivalent starts); engines are serviced one unit at a time on hours (Cat top-end ~20,000 h, major ~80,000 h). — GE 2005 service page in LM6000 deck 2010 p.134; Omterra OGT-A35 page ©2026; Siemens portfolio 2019 p.11; SemiAnalysis 2026 [OEM-old] [OEM] [analyst]
- **Lead times, late 2026 (US):** recip engines about 1–2 years; small/medium frames about 2 years; aeros about 40 months (LM6000 and SGT-A35 "three to five years"); new heavy-duty or large CC about 6 years, OEM slots 2030–31. — Enverus via Pipeline & Gas Journal, 09/2026; IEEE Spectrum, 20 Oct 2025; Wood Mackenzie via Reuters, 9 Nov 2026 [analyst] [trade-press]
- **Cost per kW:** aeros cost roughly twice as much per kW as big frames. EIA 2023-dollar reference: aero simple-cycle plant ≈$1,606/kW; H-class simple-cycle plant ≈$836/kW. These are pre-surge baselines; 2026 market prices are well above them. — EIA / Sargent & Lundy, Jan 2024 [gov]
- **Data-center sweet spot:** most bridge and prime purchases sit in 20–60 MW blocks; utilities and IPPs buying 400 MW+ look at H-class frames and combined cycle. Phases run 100–500 MW, campuses 1–4 GW. — course synthesis; course research note H5 §10 [course-synthesis]
- **Comparative engine-vs-turbine numbers almost all come from Wärtsilä, GE or vendor-adjacent authors.** There is no neutral, quantified study. Teach the logic, do not promise a winner. — course research note H5 §14 [course-synthesis]

## How it works

### Aeroderivatives: jet-engine cores
- Built from flight-engine cores (CF6-80C2 for LM6000 and PE6000, CF6 for LM2500, RB211 for SGT-A35, Trent 60 for SGT-A65, JT8D for FT8, PW4000 for FT4000). Light, power-dense, multi-spool, low thermal mass. — R1 reference course (textbook); course research note H1 §3–4 [general-practice] [course-synthesis]
- Rolling-element (anti-friction) bearings, vs hydrodynamic fluid-film journal and thrust bearings on frames. — R1 reference course ch. 9 [general-practice]
- High pressure ratio (modern dual-spool aeros >30:1; LMS100 42:1 to 44.6:1) gives high simple-cycle efficiency. Pressure ratio directly raises simple-cycle thermal efficiency, which is why aeros lead in simple cycle; lower-ratio frames historically added regenerators or steam bottoming cycles to match. — R1 ch. 4 [general-practice]; GE LMS100 brochure 2003 p.3; GE Vernova catalog 10/2025 p.77 [OEM-old] [OEM]
- Cooler exhaust (aeros 414–500 °C in GE/Siemens data; frames 599–680 °C) means a smaller CC gain: aeros pair with 2-pressure non-reheat bottoming cycles at about 900 psia / 62 bar; F/H frames use 3-pressure reheat at about 2,400–2,685 psia (165–185 bar) and 585–600 °C. — GE catalog 2017 appendix; Siemens Energy CC data 2025 [OEM-old] [OEM]
- Maintained like aircraft engines: when the core needs major work, the whole engine (or supercore, or gas generator) is swapped for a lease or spare unit and the removed one goes to a depot. GE says its aeros can do "short 15-minute cycles several times per day without affecting maintenance intervals"; the LMS100 counts actual fired hours with "no multipliers for cycling". — Green Gas Turbines 2026; GE LMS100 brochure 2003 p.4 [trade-press] [OEM-old]
- Trade-offs: tighter tolerances, more sensitive to fuel quality (need better fuel-gas conditioning, tight fuel-pressure control) and shorter major-overhaul intervals than industrial turbines. Mobile trailer packages suit bridge and emergency use; larger aeros are widely used as permanent prime power. — AOGR 2026; R1 ch. 9 [trade-press] [general-practice]

### Heavy-duty frames: built like steam turbines
- Purpose-built stationary machines: large single blocks, casings split horizontally and opened on site; the top half is lifted by crane to reach blades. Big, rugged, the best CC efficiency, fewer auxiliaries per GW. A serious problem can take the whole unit down for weeks. — Green Gas Turbines 2026; Siemens portfolio 2019 p.51 [trade-press] [OEM-old]
- Single rotor directly coupled to the generator: separate 50 Hz and 60 Hz models; the 60 Hz model is roughly a scaled-down 50 Hz model, ratio about 1.4–1.5× (9HA.01 448 MW vs 7HA.01 290 MW; SGT5-8000H 450 MW vs SGT6-8000H 310 MW). Above ~60 MW gearboxes get bulky and costly. — GE catalog 10/2025; Siemens portfolio 2019 p.64; course research note H3 §1.2 [OEM] [OEM-old]
- Class letters track firing temperature (generation): E (PR ≈13, exhaust 547–588 °C, SC 34–37%, CC ≈52–55%), F (PR ≈17–19, 623–652 °C, ≈38.5%, CC ≈60%), H (PR ≈22–24, 626–658 °C, SC 42–44%, CC 62–64%+). — GE Vernova catalog 10/2025 p.75 (course synthesis of the table) [OEM]
- Fuel tolerant: frames accept a broader range including high-hydrogen gas, crude and residual oils (GE 9E: more than 52 fuel types). — R1 ch. 9 [general-practice]; GE catalog 10/2025 p.52 [OEM]
- Life counted in factored hours and starts (whichever comes first) and done in place; see [concepts/maintenance-and-life](maintenance-and-life.md).

### Industrial turbines: the middle
- Siemens SGT-400/600/700/750/800, Solar Taurus/Mars/Titan, GE 6B/6F, Mitsubishi H-25. They borrow features from both families. — Green Gas Turbines 2026 [trade-press]
- **Single-shaft** (SGT-800 at about 6,600 rpm; Solar Taurus and Titan 130 gensets; H-25 at 7,280 rpm) drive the generator through a gearbox. **Two-shaft** (Solar Mars 100, Titan 250, Titan 350; SGT-400/600/700/750) use a free power turbine that turns the load at its own speed, which suits pipeline-compressor drive. — Solar "Gas Turbine Ratings" page (index only); Omterra pages ©2026; Mitsubishi H-25 page [OEM]
- Hot exhausts (about 529–596 °C) suit cogeneration and combined cycle. — Omterra pages ©2026; Siemens SGT-800 poster 2023 [OEM]
- Many were built to drive pipeline compressors, so used units often come out of oil and gas. Shaft power is not electrical output: Titan 350 is 39 MW as a compressor drive but 38 MWe as a genset; SGT-700 36.2 MW shaft vs 35.2 MW genset. — Solar pages (index only); Omterra OGT-700 page ©2026 [OEM]
- Industrial turbines are rugged, fuel-tolerant, heavier; 5–10 min cold start to full power; 32–38% simple-cycle efficiency. — AOGR 2026 [trade-press]

### Reciprocating gas engines: pulsed combustion
- Four-stroke, lean-burn, spark-ignited; burns in thousands of separate pulses a minute rather than continuously. Medium-speed engines turn the generator directly (34SG 750/720 rpm). Detail: [models/reciprocating-engines](../models/reciprocating-engines.md).
- Why engines are efficient: high simple-cycle efficiency (45–50% medium-speed; 40–48% high-speed per AOGR). Why they keep it at part load: plants switch units off and run the rest near full load (Wärtsilä minimum load 10% per unit, 1% per plant). — AOGR 2026; Wärtsilä 34SG page 2026 [trade-press] [OEM]
- Why they are heavy and many: one 20V34SG is about 10 MW; a 500 MW plant is dozens to hundreds of units with their own controls, foundations, stacks and radiators. — Wärtsilä 2022; GE Vernova ©2026 [OEM] [vendor-claim]
- Emissions: NOx basis 90 ppm @15% O₂ (SCR generally needed in the US) and methane slip. — Wärtsilä leaflets 2022 [OEM]

### Fuel cells and microturbines (context)
- Bloom solid-oxide fuel cells take most fuel-cell orders: 3.8 GW tracked vs 0.03 GW for FuelCell Energy. Chosen mainly to ease air permitting (far less NOx): Oracle Project Jupiter's switch to fuel cells cut NOx to about 37 t/yr, about 92% lower. Examples: Nebius 328 MW; AEP Ohio 72.9 MW at an AWS site; Google 900 MW in Wyoming paired with >1 GW of Mitsubishi J-class turbines. Fuel cells rely on supercapacitors for step loads (ratio near 3:2 on a power basis). A 560 MW Bloom plant in Texas went from application (19 Dec 2025) to authorization (14 Jan 2026) on a $900 standard-permit fee. — SemiAnalysis, 10 Sep 2026 [analyst]
- Fuel cells commonly cost "roughly double the installed capital cost per kilowatt" of engine capacity. — AOGR 2026 [trade-press]
- Oracle Project Jupiter (New Mexico) first filed (17 Nov 2025) for 34 GE TM2500 + 20 Mitsubishi FT8 (54 turbines, about 1,677 MW) as a synthetic minor source; after 7,155 public comments it withdrew (27 Apr 2026) and switched to Bloom fuel cells. — SemiAnalysis, 10 Sep 2026 [analyst]
- Inverter-based sources (batteries, solar, fuel cells) deliver only about 1.2–2× rated current into a fault vs 5–10× for engines and turbines; an all-inverter island "can fail to clear its own short circuits". — SemiAnalysis 2026 [analyst]
- Microturbines: from about 50 kW (NETL handbook c.2006, p.11). Example PowerWorks 250: single-shaft, 250 kW, 45,000 rpm, PR 4:1, from the Ingersoll-Rand KG-2, single-stage radial inflow turbine, for distributed generation such as landfill gas. Capstone 200 kW at 33% (recuperated). — R1 ch. 9 [general-practice]; UKERC 2016 p.17–18 [independent]
- Solar + battery island example: Crusoe and Redwood Materials, Sparks, Nevada: 12 MW solar, 63 MWh second-life EV batteries, grid as backup; 99.2% availability over seven months (24 Mar 2026 release). Small scale; shows why gas dominates for large loads. — SemiAnalysis 2026 [analyst]

### Who makes what, and lineage
| OEM (home) | Products | Lineage notes | Source | Label |
|---|---|---|---|---|
| GE Vernova (USA) | LM2500/LM2500XPRESS, TM2500, LM6000, LMS100; frames 6B, 6F, 7E, 9E, 7F, 9F, 7HA, 9HA, GT13E2 (ex-Alstom) | Aero cores from GE Aerospace; Alstom's power business went to GE | GE Vernova catalog 10/2025; UKERC 2016 p.27 | [OEM] [independent] |
| Baker Hughes | Packages LM6000PF/PF+, LM2500+/PGT25+ | Spun off from GE | Baker Hughes overviews 2021/2025; NETL H2 review 2022 | [OEM] [gov] |
| ProEnergy (USA) | PE6000 (overhauled CF6-80C2 cores + new LP parts) | 75 packages since 2020 | IEEE Spectrum 20 Oct 2025 | [trade-press] |
| Omterra, ex-Siemens Energy (Germany; Finspång, Sweden) | SGT-400/600/700/750/800 (now OGT-400/600/700), SGT-A05/A35/A45/A65, SGT5/SGT6 frames | Rebrand announced July 2026 because the time-limited licence to the Siemens name expires; SGT-800 expected to become OGT-800. ABB GT10 → Alstom → SGT-600; ABB GTX100 (1997) → Alstom → Siemens 2003 → SGT-800; Rolls-Royce RB211 → SGT-A35; Trent 60 → SGT-A65; Allison 501-K → SGT-A05. Siemens acquired Rolls-Royce aero power and Dresser-Rand | Siemens Energy press release, July 2026; Omterra pages ©2026; NETL handbook c.2006 p.8, p.34; UKERC 2016 p.27 | [OEM] [gov] [independent] |
| Solar Turbines, a Caterpillar company (USA) | Taurus 60/65/70, Mars 100, Titan 130/250/350, Mercury 50 | Leading small industrial supplier (roughly 5–40 MW) | Solar pages (index only) | [OEM] |
| Mitsubishi Power (Japan) | FT8, FT4000 (Mitsubishi Power Aero), H-25, M501/M701 and J-class frames | Pratt & Whitney Power Systems bought by MHI May 2013 → PW Power Systems → Mitsubishi Power Aero (April 2021); H-25 from Hitachi (thermal businesses merged 2014) | Mitsubishi Power Aero history page (index only); Mitsubishi H-25 page | [OEM] |
| Ansaldo Energia (Italy) | GT24/GT26 (ex-Alstom), GT36 | Re-entering the US market | UKERC 2016 p.27; Power Engineering (search summary) | [independent] [unverified] |
| Boom Supersonic (new entrant) | 42 MW "Superpower" turbines; 1.21 GW signed with Crusoe | — | Baxtel, 29 Apr 2026 | [vendor-claim] |
| Kawasaki (Japan) | M1T-21 in the Stewart & Stevenson GTS-3200 set (22,000 rpm turbine, 1,800 rpm output at 60 Hz) | — | Stewart & Stevenson spec sheet ©2023 | [OEM] |
| Wärtsilä (Finland) | 34SG, 50SG, 31SG engines | — | Wärtsilä 2022–2026 | [OEM] |
| Bergen Engines (Norway; owner Langley Holdings, UK) | B36:45 | Sold by Rolls-Royce, completed 31 Dec 2021; Langley also owns Piller (UPS) and Marelli (alternators) | Rolls-Royce release 4 Jan 2022 | [OEM] |
| INNIO Jenbacher (Austria) | J620, J624, J920 | — | Jenbacher ©2026 | [OEM] |
| Caterpillar (USA) | G3516 Fast Response, G3520K, G3520H | — | POWER 2026 | [trade-press] |
| Others named | mtu (20V4000 L64), MAN, ERock, Cummins, Bloom (fuel cells) | — | POWER 2026; SemiAnalysis 2026 | [trade-press] [analyst] |

None of these OEMs is Chinese. The priority-list preference for no Chinese-made equipment still requires confirming the packager and component origin of each unit. — course research note H1 §8 [course-synthesis]

## Figures

### Family comparison (textbook ranges vs dated OEM figures)

| Attribute | Aeroderivative | Industrial | Heavy-duty frame | Recip gas engine | Source | Label |
|---|---|---|---|---|---|---|
| Unit output | 20–130 MW (R1); 22–60 MW in data-center use (H5) | 5–40 MW | 40 to >500 MW | 0.5–20 MW (high-speed 1–4.5; medium-speed 10–20) | R1 ch. 9; course research note H5 §7 | [general-practice] [course-synthesis] |
| Simple-cycle efficiency | 34–42% (R1); ~37–41% (H5) | 32–38% | 30–38% (R1); H-class 42–44% (GE 2025) | 40–48% high-speed; ~45–50% medium-speed | R1 ch. 9; AOGR 2026; GE catalog 10/2025 | [general-practice] [trade-press] [OEM] |
| Combined-cycle efficiency | 50–53% (R1) | SGT-800 CC 57–61% | 55–58% (R1); H/HL 62–64%+ (OEM 2025) | not applicable (CHP total 90.3% J620, about 94% J920; Bergen "over 95%" claim) | R1; Siemens CC data 2025; Jenbacher ©2026 | [general-practice] [OEM] |
| Pressure ratio | >30:1 (R1); up to ~42:1; aeros 25–45 (GE 2025) | e.g. SGT-800 18.3–22 | 12–24 (E ≈13, H ≈23); GT26 35 | — | R1 ch. 4; UKERC 2016 p.10, p.12–13; GE catalog 10/2025 | [general-practice] [independent] [OEM] |
| Exhaust temperature | ~450 °C (414–552 °C in GE 2025 data) | ~529–596 °C | ~630 °C (599–680 °C) | — | UKERC 2016; GE catalog 10/2025; Omterra ©2026 | [independent] [OEM] |
| Start to full load | under 10 min | 5–10 min cold start | 30 min to over 1 h (R1); H-class 10 min to full GT load | 7 s (Cat claim) to 2–5 min | R1; AOGR 2026; GE 2025; POWER 2026 | [general-practice] [trade-press] [OEM] [vendor-claim] |
| Ramp | up to 30 MW/min (R1); LM6000 ≈30–50 MW/min | — | 7HA.03 75 MW/min; HL 85 MW/min; 9HA >100 MW/min (R1) | >100% load per minute (Wärtsilä hot ramp) | R1; GE 2025; Siemens 2019; Wärtsilä 2026 | [general-practice] [OEM] [OEM-old] |
| Maintenance | modular core swap; overhaul in the shop | modular, on- or off-site | on-site inspection and overhaul, longer outages | many units, frequent service, one at a time | R1; Omterra ©2026; AOGR 2026 | [general-practice] [OEM] [trade-press] |
| Fuel | clean gas, tight pressure control | fuel-tolerant | broad: high-H₂ gas, crude, residual oils | pipeline gas; trucked LNG for small plants; methane number matters | R1; AOGR; SemiAnalysis | [general-practice] [trade-press] [analyst] |
| Lead time (2026) | ≈40 months (Enverus); 12–24 months (R1 guide's projection: conflicts) | small/medium frames ≈2 years | ≈6 years (US); 4–6 years (R1) | ≈1–2 years | Enverus via PGJ 09/2026; Wood Mackenzie via Reuters 11/2026; R1 | [analyst] [general-practice] |
| Best fit | peaking, grid balancing, offshore, data centers, mobile emergency power | oil and gas, industry, CHP, data centers | utility baseload, industrial CHP, large CC blocks; now peaking too | data centers, peaking, balancing, hot/high sites, part-load duty | R1; course synthesis | [general-practice] [course-synthesis] |

R1 figures are textbook ranges, not fact-checked; prefer the dated OEM figures where both exist.

### Size ladder (one representative rating per model; full table in [data/model-ratings](../data/model-ratings.md))

| Band | Models and MW per unit (basis as in model-ratings) |
|---|---|
| <1 MW | ERock 0.5 MW gensets; PowerWorks 250 microturbine 0.25 MW; Capstone 0.2 MW |
| 1–5 MW | Jenbacher J620 ≈3.3–3.5 MW; mtu 20V4000 L64 2.8 MW; Jenbacher J624 4.25 MW; Siemens SGT-A05 4.0–5.8 MW; Solar Mercury 50 4.6 MW |
| 5–20 MW | Wärtsilä 34SG 5.6–9.8 MW; Solar Taurus 60 5.7, Taurus 65 6.5, Taurus 70 8.2, Mars 100 11.4, Titan 130 16.5 MW; Jenbacher J920 9.5–10.6 MW; Bergen B36:45V20 11.2–12.5 MW; SGT-400 12.9–14.3 MW; Wärtsilä 18V50SG 18.4–18.9 MW |
| 20–40 MW | Solar Titan 250 23.1 MW; SGT-600 24.5 MW; LM2500 23.8–24.8 MW; FT8 MOBILEPAC 28.5–30.9 MW; SGT-A35 31.8–34.5 MW; SGT-700 32.6–35.2 MW; Titan 350 34–38 MW; TM2500 34.4–36.9 MW; LM2500XPRESS 36.3–36.8 MW; SGT-750 39.8 MW |
| 40–75 MW | H-25 41.0 MW; SGT-A45 41–44 MW; Boom Superpower 42 MW (claim); 6B.03 45 MW; LM6000 45–57 MW; PE6000 ≈48 MW; SGT-800 45–62 MW; SGT-A65 59.6–70.8 MW; FT4000 SWIFTPAC 70 70.2–71.9 MW |
| 75–200 MW | 6F.03 88 MW; LMS100 113–116 MW (rounded); 7E.03 90 MW; LMS100 112.9–115.8 MW; SGT6-2000E 117 MW; 9E.03/.04 132/147 MW; FT4000 SWIFTPAC 140 140.5–144.2 MW; SGT5-2000E 187 MW |
| 200–400 MW | 7F.04/.05 201/239 MW; GT13E2 210 MW; SGT6-5000F 215/260 MW; 7HA.01 290 MW; 9F.04 294 MW; SGT6-8000H 310 MW; SGT5-4000F 329 MW; 7HA.02 384 MW |
| 400 MW+ | SGT6-9000HL 405 MW (2019) / ~440 MW (2026); 7HA.03 430 MW; 9HA.01 448 MW; SGT5-8000H 450 MW; SGT5-8000HL 481 MW; 9HA.02 571 MW; SGT5-9000HL 593 MW |

### Where the priority models sit
| Priority model | Family | MW (basis) | Source | Label |
|---|---|---|---|---|
| TM2500, LM2500+/G4/XPRESS | Aero | 34–37 MW (TM2500 SAC 36.9 MW net 60 Hz; XPRESS 36.8 MW net 60 Hz) | GE Vernova catalog 10/2025 | [OEM] |
| LM6000 PD/PF | Aero | 45–57 MW (PF DLE 45.3 MW net 60 Hz; PF+ 56.9 MW net 60 Hz) | GE Vernova catalog 10/2025 | [OEM] |
| SGT-600 / SGT-700 / SGT-800 | Industrial | 24.5 / 32.6–35.2 / 45–62 MW gross | Omterra ©2026; Siemens Energy poster 2023 | [OEM] |
| Solar Titan 250 / 350 | Industrial | 23.1 / 34–38 MWe | Solar pages (index only) | [OEM] |
| 7HA.03, SGT6-9000HL | Heavy-duty | 430 MW net / 405–440 MW gross | GE 10/2025; Siemens 2019; Green Gas Turbines 2026 | [OEM] [OEM-old] [trade-press] |
| Wärtsilä 34SG, Bergen B36:45 | Recip | 5.6–9.4 MW (60 Hz) / 11.2–12.5 MWe | Wärtsilä 2026; Powertrain Intl 05/2026 | [OEM] [trade-press] |

### Flexibility by family (start, ramp, minimum load)

| Metric | Figure | Source | Label |
|---|---|---|---|
| Simple-cycle hot start | frames 12–30 min; aeros 5–10 min | UKERC 2016 p.32 | [independent] |
| CC hot start | 30–70 min (roughly halved from early plants); aero-based CC rapid-response 30 min (LMS100, LM6000); 7HA.03 CC <30 min | UKERC 2016 p.6, p.32; GE LMS100 factsheet 09/2025; GE catalog 10/2025 | [independent] [OEM] |
| Ramp, % of rating per minute | SC frames 5–33%/min (mostly 7–15); CC 7–45%/min (typ. ~10); aeros 87–120%/min SC, 62–88%/min CC; LMS100 44–46%/min | UKERC 2016 p.32 | [independent] |
| MW/min vs %/min | 57 MW LM6000 at ~50 MW/min covers most of its rating per minute; 430 MW 7HA.03 at 75 MW/min adds more MW in absolute terms | Green Gas Turbines 2026 | [trade-press] |
| Minimum load | SC frames 30–50% (some up to 85%); frame CC 38–60%; aero CC 19–42%; GT26 10% / 15%; DLE turbines hold emissions only above roughly half load (~35% with turndown upgrades); LM6000 DLE GT turndown 50% vs SAC 25%; Wärtsilä engines 10% per unit, 1% per plant | UKERC 2016 p.32; SemiAnalysis 2026; GE catalog 2017; Wärtsilä 2026 | [independent] [analyst] [OEM-old] [OEM] |
| Part-load efficiency at 50% load | SC keeps ~80% of full-load efficiency, CC ~90%; Solar Mars 100 keeps 67%; LMS100 84%; SGT-800 CC 55.6% → 48.3% (87%); 9F CC 89%; GT26 CC 93% | UKERC 2016 p.6, p.31 | [independent] |
| Cost of a start (capital + maintenance per MW of capacity) | hot start $19 aero, $32 large-frame SC, $35 CC; cold start $32, $103, $79; cold start ≈1.5–3× a hot start | UKERC 2016 p.37, Table 4 | [independent] |
| Engine starts | Wärtsilä claims "no start cost, limitations nor degradation in number of starts" | Wärtsilä 34SG page 2026 | [vendor-claim] |

### Engines vs aero/small industrial turbines (data-center comparison)

| Factor | Reciprocating gas engines | Aeroderivative / small industrial turbines | Sources and flags | Label |
|---|---|---|---|---|
| Unit size | 0.5–20 MW (high-speed 1–4.5 MW; medium-speed 10–20 MW) | Aero 22–60 MW; small industrial 5–40 MW | course research notes H1, H5 §6 | [course-synthesis] |
| Simple-cycle efficiency | 40–48% (high-speed); ~45–50% (medium-speed) | Industrial 32–38%; aero ~37–41% | AOGR 2026; Wärtsilä/Jenbacher; GE | [trade-press] [OEM] |
| Part load | Holds efficiency; plant shuts units and runs the rest near full load | Output and heat rate fall more steeply below ~50–70% load; DLE compliance only above ~50% (35% with upgrades) | AOGR (vendor-adjacent); SemiAnalysis; GE 2017 | [vendor-claim] [analyst] |
| Start to full load | 7 s (Cat G3516 FR) to 2–5 min (large medium-speed) | LM2500XPRESS 5 min; TM2500 <10 min; industrial 5–10 min | POWER 2026; GE; AOGR | [vendor-claim] [OEM] |
| Load steps (island) | Fast response, but high-BMEP lean-burn engines take smaller ISO 8528-5 steps; often paired with BESS | Must manage rotor thermal stress and surge margin; torsional interaction with AI swings; usually paired with BESS | Kohler; AOGR; GE; SemiAnalysis | [OEM] [vendor-claim] [analyst] |
| Heat / altitude derate | Small up to a design limit; avoidable with high-ambient turbo/aftercooler options | ≈−7% power per +10 °C, ≈−1.1% per +100 m; up to −40% at 2,700 ft on a 115 °F day | UKERC 2016; AOGR 2026 | [independent] [trade-press] |
| Maintenance | Many units, frequent service (Cat top-end 20,000 h, major 80,000 h; Jenbacher majors 60,000–80,000 h; Bergen up to 60,000 h) | Fewer units; LM-family hot section 25,000 h, overhaul 50,000 h; lease-engine swap 24–48 h; major inspections take weeks | SemiAnalysis; H1; GE; AOGR | [analyst] [OEM] |
| Availability approach | Reserve spread over many units; Wärtsilä claims 20–30% thermal redundancy | Spare must be a whole big unit; CCGT needs 85–95% oversizing (Wärtsilä) | Wärtsilä study 2026; AOGR | [vendor-claim] |
| Footprint | Wärtsilä: ~72,700 m² for a 400 MW engine plant vs ~187,700 m² for CCGT; "two and a half times more land" for some turbine configurations | GE: aeros give much higher power density per unit, fewer foundations; one ~35 MW LM2500XPRESS ≈ 11 or 12 diesel gensets | Wärtsilä 2026; GE Vernova 24 Jul 2025 | [vendor-claim] (direct conflict) |
| Capex / O&M | Lowest installed capex, higher O&M per MWh | Higher capex per kW for small units; lower O&M per MW | AOGR (vendor-adjacent) | [vendor-claim] |
| Emissions | Higher methane slip; NOx needs SCR (90 ppm basis) | Lower methane slip; NOx needs DLE + SCR for permits (2 ppm at xAI Memphis) | GE; Wärtsilä; Memphis Chamber 2 Jul 2025 | [vendor-claim] [OEM] |
| Water | Closed-loop radiators, very low process water | DLE low; water-injected units and inlet chilling use water; CCGT high | Wärtsilä; SemiAnalysis | [vendor-claim] [analyst] |
| Lifecycle cost | Wärtsilä claims medium-speed LCOE 15–30% below turbines (EUR 110,000–340,000 per MW per year) | GE claims ~42% lower GHG (GWP20) for aeros vs high-speed engines at a 500 MW, 90% capacity-factor site (index only) | Wärtsilä 2026; GE ©2026 | [vendor-claim] |
| Capital, 400 MW Texas case | Medium-speed engines ~EUR 450 million less capex than CCGT (EUR 590 million including extra storage); Wärtsilä argues EUR per kW of data-center capacity is the right metric | — | Wärtsilä study 2026 (20-year PLEXOS runs, 38 °C design ambient) | [vendor-claim] |
| Lead time (2025–26) | about 1–2 years, some faster | aeros ≈40 months; first turbine slots past 2030 for some | TechRepublic 12/2025; Enverus 09/2026; SemiAnalysis 2026 | [trade-press] [analyst] |

GE's methane-slip case is real physics but uses GWP20, which magnifies methane. Thunder Said Energy concluded no single gas technology is best (index only). — course research note H5 §7 [course-synthesis]

### Speed and money
| Item | Figure | Source | Label |
|---|---|---|---|
| Lead time: recip engines | about 1–2 years; Wärtsilä ~8–10 months factory delivery | TechRepublic 17 Dec 2025; Wärtsilä marketing (search summary) | [trade-press] [vendor-claim] |
| Lead time: small/medium frames | about 2 years | Enverus via PGJ, 09/2026 | [analyst] |
| Lead time: aeros | about 40 months; LM6000 and SGT-A35 "anywhere from three to five years"; mobile TM2500 class "a two or three year wait" (rental CEO, 03/2025) | Enverus 09/2026; IEEE Spectrum 20 Oct 2025; Construction Briefing 26 Mar 2025 | [analyst] [trade-press] [vendor-claim] |
| Lead time: new heavy-duty / large CC | about 6 years to arrive in the US; slots 2030–31 | Wood Mackenzie via Magica/Reuters 9 Nov 2026 | [analyst] |
| Deployment: TM2500 vs plants | TM2500 about 3 months from contract vs heavy-duty GT plant 18–24 months vs CC plant 36–48 months | GE Vernova TM2500 DLE brochure, 03/2025, p.4 | [vendor-claim] |
| EIA reference plant cost (2023 dollars, pre-surge) | aero simple-cycle ≈$1,606/kW; H-class simple-cycle ≈$836/kW | EIA / Sargent & Lundy, Jan 2024 | [gov] |
| Small vs large turbines | capital cost per unit of electricity up to 50% higher for smaller turbines | EPRI (B. Noble) via PGJ, 09/2026 | [trade-press] |
| Recip installed cost | roughly $1,000–1,500/kW installed, varies widely | course research note H2 §3 (search summaries) | [unverified] |
| Fuel cells | roughly double the installed capex per kW of engines | AOGR 2026 | [trade-press] |
| Value of speed to a data center | on-site power 5–10% of data-center capex; 12-month delay at 500 MW ≈ EUR 1.1 billion lost revenue (colocation >EUR 180/kW/month); contracted revenue $9.7M to $20–25M per MW-year | Wärtsilä study 2026; Modo Energy 10 Sep 2026 | [vendor-claim] [analyst] |

Canonical homes: [data/lead-times](../data/lead-times.md), [data/prices](../data/prices.md).

### Redundancy arithmetic (island duty)
| Item | Figure | Source | Label |
|---|---|---|---|
| Reliability some operators want | up to 99.999% supply reliability | WSP Q&A (A. Benson), about 2025 | [independent] |
| Typical power plant availability | 88–90% | WSP, about 2025 | [independent] |
| Realistic turbine availability | "low-to-mid 90% range" (majors take units offline for multiple weeks every few years) | AOGR 2026 | [vendor-claim] |
| Average US grid availability | about 99.93% (~three nines) | SemiAnalysis 2026 | [analyst] |
| Uptime Tier III / Tier IV sites | 99.98% / 99.99% availability in an Uptime study; neither reached 99.999% | Cummins PowerHour FAQ, Oct 2019 | [OEM-old] |
| N+1 / N+2 | N+1 adds one spare; N+2 lets one unit be in maintenance while another fails. No public N+2 rule for islanded turbine plants; buyers size by reliability (Monte Carlo) modelling | WSP; course research note H5 §5 | [independent] [course-synthesis] |
| Unit-size effect | two big turbines: the spare is a whole big turbine; a dozen small engines: reserve spread across the fleet (Wärtsilä: 20–30% vs 85–95% for CC; GE: hundreds of units = hundreds of maintenance events) | Wärtsilä 2026; GE Vernova ©2026 | [vendor-claim] |

### Weight and power density
| Unit | Weight | Output | Source | Label |
|---|---|---|---|---|
| LM6000 (bare engine) | about 6 tons for 40 MW (handbook); 7,411 kg bare marine engine (2025) | 40–46 MW | NETL handbook c.2006 p.35; GE Aerospace LM6000 datasheet 2025 | [gov] [OEM] |
| Frame 9F (older) | about 400 tons | about 200 MW | NETL handbook c.2006 p.35 | [gov] |
| SGT6-8000H (before generator) | about 289 t | 310 MW | Siemens portfolio 2019 | [OEM-old] |
| SGT-A35 package incl. generator | about 166 t (165,700 kg) | 31.8–34.5 MW | Omterra OGT-A35 page ©2026 | [OEM] |
| SGT-700 package | about 170 t | 35 MW | Omterra ©2026 | [OEM] |
| 20V34SG Balancer genset | 136 t | ≈10 MW | Wärtsilä 04/2022 | [OEM] |
| 18V50SG genset | 377 t | ≈19 MW | Wärtsilä 05/2022 | [OEM] |
| Large water-cooled generator for H-class (Siemens SGen-3000W) | up to 425 t (50 Hz) / 390 t (60 Hz): heavy haul | 540–1,300 MVA class | Siemens Energy SGen-3000W fact sheet, 2021, p.2–3 | [OEM] |

## What it means for a deal

1. **Place it first.** Family, MW band and frequency tell you who might buy it and what to ask next. Confirm three fields before anything else: exact model and variant, frequency, and rating basis (ISO or site; gross, net or shaft; with or without losses; edition year).
2. **Match the buyer.**
   - Data-center bridge: speed and mobility (TM2500, trailer Solar SMT-130/Titan, PE6000, Bergen/Jenbacher/Cat gensets). A unit in a yard today skips the queue.
   - Data-center prime: efficiency, reliability, island duty, permits that last decades. Engines and industrial/aero turbines both compete; batteries usually sit alongside.
   - Utilities and IPPs at 400 MW+: H-class frames and combined cycle, sold as delivery slots years ahead.
   - Oil and gas, industry, CHP: industrial turbines with hot exhaust.
3. **When engines win:** blocks of 5–20 MW with fine-grained redundancy; high efficiency in simple cycle; hot sites; frequent starts; part-load duty; little water; short lead time.
4. **When aero/industrial turbines win:** 30–60 MW or more per unit; fewer machines; less weight and fewer foundations per MW; lower methane slip; engine swap in 24–48 h keeps availability; mobile (trailer) delivery.
5. **When frames win:** scale (hundreds of MW per unit), CC efficiency 60–64%, lowest $/kW at scale, fuel flexibility, a steam host. The trade-off is one big unit (efficiency, $/kW) vs many small units (redundancy, speed). Losing one of eight LM6000s cuts output by one-eighth; losing a single 7HA.03 cuts it to zero.
6. **Speed is value.** Per kW, aeros cost roughly twice as much as big frames, and buyers pay that premium for speed, flexibility and small blocks. Lead time pushed many data-center buyers to engines; that is also why a turbine available now commands a premium.
7. **Weigh vendor arguments by logic.** Redundancy, land, lifecycle-cost and GHG numbers come from Wärtsilä or GE. Explain unit density vs redundancy overhead; ask for the buyer's site plan and reliability model.

## Traps and red flags

- **Shaft vs electrical.** Mechanical-drive and marine ratings (shp, shaft MW) are higher than genset MWe: Titan 350 39 vs 38 MW; SGT-700 36.2 vs 35.2 MW; LM2500+G4 47,370 shp vs ~34–37 MW electrical.
- **Gross vs net.** Siemens/Omterra simple-cycle figures are gross; GE Vernova aero package figures are net with inlet/exhaust losses; engine figures are at generator terminals with ±5% tolerance; ProEnergy quotes net at the HV bushings after GSU losses. Do not rank across bases.
- **Renamed machines.** OGT-700 = SGT-700; OGT-A35 = SGT-A35; SGT-600 = ex-ABB GT10; SGT-800 = ex-GTX100; FT8 = ex-Pratt & Whitney. An unfamiliar name is not proof of a knock-off.
- **Ex-pipeline units.** Two-shaft industrial machines are often ex-compressor drives. Is it a genset build or a converted mechanical-drive build (gearbox, generator, controls)?
- **50 Hz frames offered to 60 Hz buyers.** A 9HA or SGT5 cannot serve a 60 Hz grid in practice. Geared and free-power-turbine units can be changed, at a cost; see [concepts/frequency-conversion](frequency-conversion.md).
- **Standby genset ratings** quoted for 24/7 bridge or prime duty.
- **Vendor best cases as facts:** "install in 13 days", "full load in 90 s", "up to 50%", "only aero with dual-fuel DLE", "no start cost". OEM claims under ideal conditions, not guarantees.
- **Stale cost anchors:** EIA $1,606/$836 per kW are 2023-dollar, pre-surge figures.
- **Fast start ≠ cheap start:** each frame start uses life (factored starts); engines and aeros tolerate cycling better.

## Questions to ask

1. Which family, exact model, variant and build (cylinder count for engines; combustor SAC/DLE; rating version)?
2. Frequency of the generator, gearbox and power turbine? Can it be changed, and at what cost?
3. Rating basis: ISO or site; gross, net or shaft; inlet/exhaust losses included; edition year of the datasheet?
4. For the buyer: backup, bridge or prime? Island or grid-tied? What N+1/N+2 and availability target?
5. Site ambient and altitude: what is the site-rated output (turbine) or high-ambient option (engine)?
6. Emissions basis: DLE ppm build, water injection, SCR included (engines: 90 ppm basis)? What NOx does the buyer's permit assume?
7. Part-load profile: will the unit run below ~50% load (DLE floor)? How many units will share the load?
8. Water and gas: is demineralised water available? Firm gas contract and delivery pressure?
9. Lead time and delivery: is the unit physically available, and when can it be on site and permitted?
10. For engines: running hours and overhaul records per engine; upgrade history; SCR and battery scope.

## Conflicts and gaps

- **Aero lead time:** about 40 months (Enverus, 09/2026) and 3–5 years for LM6000/SGT-A35 (IEEE Spectrum, 10/2025) vs 12–24 months in R1's guide projection for 2026. Trust the dated market sources; R1 is textbook, not fact-checked.
- **Frame lead time:** about 6 years (Wood Mackenzie, 11/2026) vs 4–6 years (R1). Consistent at the top end.
- **Aero ramp:** R1 "up to 30 MW per minute" vs GE LM6000 50 MW/min plant ramp and LMS100 50 MW/min (never 500: GE typo). LM6000 plant ramp is 30 MW/min for PF+ simple cycle and 50 MW/min for 1x1 CC; use "≈30–50 MW/min".
- **Combined-cycle record:** R1 cites the GE 9HA 62.22% (Bouchain, 2016); later records: Joetsu Unit 1 63.62% (Dec 2022); Siemens HL ">64%" (2025 OEM claim, gross). Each is time-stamped.
- **Pressure ratio by class:** NETL handbook says industrial ~16:1 and aeros ~30:1 but lists GT24/GT26 at 32:1; UKERC gives frames 12–24 and GT26 35. Use UKERC's ranges with reheat machines as the exception.
- **Engine vs turbine land, redundancy, LCOE, GHG:** Wärtsilä and GE claims conflict directly; no neutral source.
- **Engine lead times** vary by product and source (8–10 months to 2–3 years).
- **Gaps:** no neutral quantified engine-vs-turbine study; no public N+2 rule for islanded turbine plants; no current $/kW benchmark for recips; fuel-cell ratings and lead times not in the inputs; Mitsubishi J-class ratings not in the inputs.

## Sources

- Green Gas Turbines, "Aeroderivative vs Heavy-Duty Gas Turbines: 2026 Comparison", 16 Dec 2025, updated 5 Aug 2026.
- Siemens, "Siemens gas turbine portfolio" (PGDG-B10006-06), ©2017–2019 (0219); Siemens Energy, CC technical data, 2025; Siemens Energy SGT-800 poster, 2023; Omterra product pages ©2026; Siemens Energy Omterra press release, July 2026.
- GE Vernova, "Gas Power Products and Services" catalog (GEA35421), 10/2025; GE "Gas Power Systems 2017 Offerings" catalog (GEA32624), 12/2016; GE LMS100 brochure (GEA13640), 11/2003; GE LMS100 factsheet (GEA35742), 09/2025; GE LM6000 engine session deck, 2010; GE Vernova TM2500 DLE brochure (GEA31885B), 03/2025; GE Vernova, "Going Big… Crusoe", 24 Jul 2025; GE Vernova, "Scaling power for AI", ©2026.
- GE Aerospace, LM6000 marine datasheet, 2025; Baker Hughes LM6000PF/PF+ overviews, 2021/2025.
- Solar Turbines, "Gas Turbine Ratings" and product pages, undated (index only).
- Mitsubishi Power, H-25 page; Mitsubishi Power Aero history page (index only).
- Wärtsilä 34SG page (2026), Balancer leaflet (04/2022), 50SG leaflet (05/2022), "Power solutions for AI" study (2026).
- Jenbacher J620 and Type 9 pages, ©2026; Rolls-Royce releases 2018 and 2022; Powertrain International, 14 May 2026.
- UKERC / ETI (J. Davison), "A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas", Sept 2016.
- NETL Gas Turbine Handbook ch. 1.1 (Soares), c.2006; NETL, "A Literature Review of Hydrogen and Natural Gas Turbines", 12 Aug 2022.
- R1 reference course ch. 3, 4, 9 (educational guide, November 2026; textbook figures, not fact-checked).
- SemiAnalysis, "What Is So Hard About Behind-the-Meter?", 10 Sep 2026.
- The American Oil & Gas Reporter (P. Gregg, HiVolt Energy), 2026.
- POWER, 2 Mar 2026 and 15 Oct 2025; TechRepublic, 17 Dec 2025 and 3 Mar 2026; IEEE Spectrum, "Data Centers Look to Old Airplane Engines for Power", 20 Oct 2025; Pipeline & Gas Journal (Enverus), 09/2026; Magica/Reuters (Wood Mackenzie), 9 Nov 2026; Construction Briefing, 26 Mar 2025; Baxtel, 29 Apr 2026.
- EIA / Sargent & Lundy capital cost report, Jan 2024.
- Modo Energy, 10 Sep 2026; Kohler PST 143, undated; Greater Memphis Chamber press release, 2 Jul 2025.
- Stewart & Stevenson, GTS-3200 spec sheet, ©2023.
