---
id: models/solar-turbines
title: Solar Turbines (Caterpillar) Taurus, Mars and Titan gensets
type: model
covers: [Solar Turbines, Caterpillar, Taurus 60, Taurus 65, Taurus 70, Mars 100, Titan 130, Titan 250, Titan 350, SMT-130, PGM130, SoLoNOx, Mercury 50, xAI Southaven, Colossus, Stella Power, Socrates]
as_of: 2026-11
related: [models/siemens-industrial, models/reciprocating-engines, concepts/emissions, concepts/data-center-power, concepts/frequency-conversion, concepts/generators-switchgear-gsu, cases/data-center-projects, data/prices, data/model-ratings, concepts/maintenance-and-life]
---

# Solar Turbines (Caterpillar): Taurus, Mars and Titan

Solar Turbines, part of Caterpillar, leads the small industrial gas-turbine class (roughly 5–40 MW). Its gensets climb in steps from the 5.7 MW Taurus 60 to the 38 MW Titan 350. Every Solar genset drives a 4-pole generator through an epicyclic gearbox, so each model can be built for 50 or 60 Hz. Many units come out of oil and gas; since 2025 data centers buy Titan 130s and 350s by the dozen.

**Source caveat (read first):** Solar's website blocked every download in the research session, so current Solar ratings come from Solar's own product pages **as shown in a web-search index (index only)**, cross-checked against two older Solar documents (Titan 250 specification 2008 "Preliminary"; Titan 130 oil-and-gas genset sheet ©2009). Check every figure against the current Solar datasheet before quoting it — course research note H1 §1.1; fact-check log 11/2026.

## At a glance

ISO, natural gas, generator-set output (kWe at the generator terminals); efficiencies calculated from heat rate (3,600 ÷ kJ/kWh) unless noted.

| Model | MWe (basis) | Shafts (genset) | Heat rate kJ/kWe-h (Btu/kWh) | Efficiency | Combustor, NOx | Start | Role | Source | Label |
|---|---|---|---|---|---|---|---|---|---|
| Taurus 60 | 5.67 MWe ISO (5,670 kWe) | Single | 11,430 (10,830) | 31.5% (calc.) | SoLoNOx or conventional (ppm not given) | not stated | Oil and gas, industry | Solar product page, undated, index only | [OEM] |
| Taurus 65 | 6.5 MWe ISO (6,500 kWe) | Single | 10,945 (10,375) | 32.9% (calc.) | as above | not stated | Oil and gas, industry | Solar product page, index only | [OEM] |
| Taurus 70 | 8.18 MWe (PG page; about 8.2 MW) / 7.965 MWe (oil-and-gas page) ISO | Single | 10,505 (9,955) | 34.3% (calc.) | as above | not stated | Oil and gas, industry | Solar product pages, index only | [OEM] |
| Mars 100 | 11.35 MWe ISO (11,350 kWe; about 11.4 MW) | Two-shaft only | 10,935 (10,365) | 32.9% (calc.) | as above | not stated | Oil and gas | Solar product page, index only | [OEM] |
| Titan 130 (current) | 16.53 MWe ISO (16,530 kWe) | Single | 10,160 (9,630) | 35.4% (calc.) | SoLoNOx (14 injectors) or conventional (21) | "~90 s to full load" claimed for PGM130 package | Data centers (SMT-130, PGM130), oil and gas | Solar product page, index only | [OEM] |
| Titan 130 (older build) | 15.0 MWe ISO (15,000 kWe) | Single | 10,230 | about 35% | as above | — | Oil and gas | Solar / Global Power Supply Titan 130 genset sheet, ©2009 | [OEM-old] |
| Titan 250 | 23.1 MWe ISO (23,100 kWe) | Two-shaft only | 9,260 (labels muddled on sheets) | about 38.9% (calc.); Solar says "40% shaft efficiency" | SoLoNOx 9, 15 or 25 ppm, or conventional | not stated | Data centers, oil and gas | Solar product page, index only | [OEM] |
| Titan 350, 34 MW rating | 34.0 MWe ISO (34,000 kWe) | Two-shaft only | 9,130 (8,655) | 39.4% (calc.); listed 39.3% | SoLoNOx 9, 15 or 25 ppm | not stated | Data centers (xAI Southaven) | Solar product page, index only | [OEM] |
| Titan 350, 38 MW rating | 38.0 MWe ISO (38,000 kWe) | Two-shaft only | 8,965 (8,495) | 40.2% (calc. and DirectIndustry listing) | SoLoNOx 9, 15 or 25 ppm | not stated | Data centers | Solar product page, index only; DirectIndustry listing, index only | [OEM] |

Efficiency rises with size from about 32% at the bottom of the ladder to about 40% at the top (course synthesis). Industrial turbines of this kind: 5–10 minutes from cold start to full power and 32–38% simple-cycle efficiency — AOGR article, 2026 (vendor-adjacent author) [trade-press].

## Identity and variants

- **Maker:** Solar Turbines, a Caterpillar company (US). Not Chinese-made; still confirm packager and component origin per unit (course research note H1 §8).
- **Ladder:** Taurus 60 / 65 / 70 (about 6–8 MW), Mars 100 (about 11 MW), Titan 130 (about 16.5 MW), Titan 250 (about 23 MW), Titan 350 (34 or 38 MW). The Titan 350 was **introduced in 2022** and is Solar's newest and largest engine — Solar mechanical-drive page, index only [OEM].
- **Single-shaft vs two-shaft (genset):** Taurus 60/65/70 and Titan 130 are offered as single-shaft engines for power generation; **Mars 100, Titan 250 and Titan 350 are offered only as two-shaft engines** with a free power turbine — Solar "Gas Turbine Ratings" page, undated, index only [OEM]. Two-shaft engines are built to drive pipeline compressors at varying speed, and Solar uses the same engine in both markets.
- **Package names = same engine:** SMT-130 and PGM130 are packages built around the Titan 130 engine — course research note H5 §8 [course-synthesis].
- **Rating traps:**
  - Titan 130: older sheets 15,000 kWe at 10,230 kJ/kWe-h; current 16,530 kWe. Used listings show both. A third figure, 14.8 MW, appears in a 2013 BC government report (an older rating).
  - Titan 350: **34 and 38 MWe** are generator-set ratings; **35 and 39 MW** on the ratings table and mechanical-drive pages are **shaft** ratings for compressor drive. Same machine, different measurement — Solar pages, index only [OEM].
  - Taurus 70: 8,180 kWe on the power-generation page vs 7,965 kWe on the oil-and-gas page at the same heat rate; probably a different package or generator, unconfirmed — Solar pages, index only [OEM].
  - Titan 250 heat rate: third-party listings print "8,775 Btu/hp-hr" beside 9,260 kJ/kW-hr; 9,260 kJ/kWh is about 8,777 Btu/kWh, so "hp-hr" is a typo. The 2008 preliminary spec lists "9000 kJ/kW-hr (6360 Btu/kW-hr)"; 6,360 Btu is per hp-hr (a shaft figure, about 9,000 kJ/kWh), so that document mislabels it too. Use 23.1 MW and about 39% for the genset and say "check datasheet" — course research note H1 §1.3 [course-synthesis].
- **Mercury 50 (recuperated):** 4.6 MW at 38.5%, PR 10, 4–7 efficiency points above its non-recuperated siblings — UKERC/ETI review, 09/2016, p.17–18 [independent]. Recuperation helps simple cycle and hurts combined cycle.

## Design and package

### Drive train and generator
- **Gearbox:** every Solar genset drives the generator through an epicyclic gearbox (sun gear, three planets, ring): "1500 rpm (50 Hz) or 1800 rpm (60 Hz)"; "Frequency: 50 or 60 Hz" — Solar / Global Power Supply Titan 130 genset sheet, ©2009 [OEM-old].
- **Generator (Titan 130 sheet, ©2009)** [OEM-old]:
  - 4-pole, salient-pole, 3-phase, 6-wire, wye-connected synchronous generator.
  - 6,600 to 13,800 VAC.
  - Enclosures/cooling: ODP, TEAAC or TEWAC.
  - NEMA Class F insulation with Class B temperature rise.
  - Brushless exciter with permanent-magnet generator (PMG) pilot.
  - Efficiency quoted "measured at generator terminals".
- **Titan 130 package contents (©2009 sheet)** [OEM-old]: generator; solid-state voltage regulation; generator control with automatic synchronization (manual optional); kW control option; generator bearing and winding temperature monitoring; 120 VDC battery and charger; direct-drive AC start system.
- "Can be built for either frequency" does not mean "can switch": gearbox and generator are frequency-specific. A 50 Hz Titan 130 offered to a 60 Hz buyer is a "maybe": change the gearbox, usually the generator, auxiliaries, protection, and get OEM sign-off (medium difficulty) — course research note H3 §2; see [concepts/frequency-conversion](../concepts/frequency-conversion.md).

### Engines
| Item | Titan 130 | Titan 250 | Taurus 70 | Source | Label |
|---|---|---|---|---|---|
| Compressor | 14-stage axial, PR 17.1:1, inlet air 49.8 kg/s | 16-stage axial, PR 24:1 | 14-stage, PR 16.5:1 (2009 mechanical-drive spec) | Titan 130 sheet ©2009; Titan 250 TPS 2008 preliminary; Turbomachinery Magazine 07/2014; Taurus 70 TPS via manualsonline, index only | [OEM-old] / [trade-press] |
| Combustor | Single annular: conventional with 21 fuel injectors, or SoLoNOx lean-premix with 14 | Lean-premix DLE or conventional | — | as above | [OEM-old] |
| Turbine | 3-stage axial power turbine, max 11,220 rpm (about 11,000 rpm) | 2-stage gas-producer turbine at firing temperature 1,204 °C (about 1,200 °C); 3-stage power turbine with all-shrouded blades | — | as above | [OEM-old] / [trade-press] |
| Fuel | Natural gas, or dual fuel (gas and distillate) | — | — | Titan 130 sheet ©2009 | [OEM-old] |

- Titan 250 cycle and mechanical design are "similar to that of the 15 MW Titan 130"; Solar claims it gives "50 percent more power in the same footprint as the Titan 130" [vendor-claim] — Turbomachinery Magazine, 07/2014 [trade-press]; Solar Titan 250 page, index only.
- Mars 100, Titan 350 and Taurus 60/65 pressure ratios and Titan 350 stage count: not found in any source (gap).
- Unit-count comparison: a 20 MW plant needs about six Jenbacher J620s, two J920s, or one Titan 250 — course research note H1 §5.4 [course-synthesis].

## Performance details

- **Ambient and altitude:** quote the buyer's site rating, not ISO. Turbines lose roughly 7% output per +10 °C and about 1.1% per +100 m (rule of thumb; see [concepts/ratings-and-performance](../concepts/ratings-and-performance.md)) — course research note H5 §13 [course-synthesis]. No Solar-specific derate curve in the inputs.
- **Part load:** a Solar Mars 100 keeps 67% of its full-load efficiency at 50% load (simple cycle) — UKERC/ETI review, 09/2016, p.31 [independent].
- **Minimum continuous load (emissions):** Solar units list minimum continuous loads of about half of rating, e.g. Titan 130 7.7 MW of 14.8 MW (older rating) — BC Ministry of Environment / SNC-Lavalin turbine emissions report, 2013, p.64 [gov].
- **Start:** the only Solar figure is Stella Power's PGM130 claim, "approximately 90 seconds" to full load — Business Wire, 4 Aug 2026, index only [vendor-claim]. Class figure 5–10 min cold to full power — AOGR, 2026 [trade-press].
- **Redundancy arithmetic (100 MW data-center load):** 16 MW Titan 130 blocks plus one spare vs 38 MW Titan 350 blocks plus one spare: the larger block means a much larger idle spare (course synthesis, illustrative) [illustrative].

## Emissions and fuel

| Item | Figure | Source | Label |
|---|---|---|---|
| SoLoNOx | Solar's name for dry low emissions (lean premix). Offered at 9, 15 or 25 ppm NOx on natural gas for Titan 250 and Titan 350 | Solar product pages, index only | [OEM] |
| Low-emission range | 60–100% load on gas; 65–100% on liquid. Below that, guide vanes open fully, temperature control ends, pilot fuel rises; NOx and CO both rise | Oil & Gas UK / PI Ltd technical note ENV002, 2015, p.12 (advocacy document) | [independent] |
| Minimum compliant load | About half of rating (Titan 130: 7.7 of 14.8 MW) | BC / SNC-Lavalin, 2013, p.64 | [gov] |
| DLE floor in data centers | DLE holds emissions only above "roughly half of rated load, or about 35% with turndown upgrades" | SemiAnalysis, 09/2026 | [analyst] |
| Hydrogen | SoLoNOx 20% H2 (2019–2022 snapshot) | NETL H2/NG review, 08/2022, p.14–21 | [gov] |
| Hydrogen (rig) | Titan 130 DLN handles 65% H2 coke-oven gas in rig tests | UKERC/ETI, 09/2016, p.49–52 | [independent] |
| Fuel tolerance | Industrial turbines like Solar's are rugged and fuel-tolerant with heavier construction | AOGR, 2026 | [trade-press] |

- Which SoLoNOx build (9, 15 or 25 ppm) a unit has can decide a permit. Data-center permits have demanded SCR on top (2 ppm at xAI Memphis) — see [concepts/emissions](../concepts/emissions.md).
- In an N+1 plant, five units sharing a load may each sit near 60%, close to the SoLoNOx floor; fast AI load swings can push them below it (course synthesis; SemiAnalysis 09/2026 [analyst]).

## Maintenance and life

- **No current OEM interval schedule for any Solar model** was found in the inputs — course research note H4 §10. Ask the seller for Solar's maintenance plan and the engine's overhaul history.
- **Engines are exchanged, so package hours and engine hours differ.** A Solar Taurus 65 package listing showed **80,200 package hours but 2,700 engine hours** (engine exchanged) — Exapro listing via search summary, course research note H2 §5 [broker]. Always ask which hours belong to which serial number.
- Ask for the Solar service-bulletin compliance list with status and dates (course research note H4 §7) [course-synthesis].
- Solar fleets are widely supported after decades in oil and gas; well-supported fleets are easier to service, resell and finance — Pipeline & Gas Journal 09/2026 via course research note H2 §5 [trade-press].
- No Solar-specific failure modes or bulletins in the inputs (gap).

## Fleet, market and value

| Item | Figure | Source | Label |
|---|---|---|---|
| Used sale, two Solar units | Two 14.5 MW Solar Turbines units: $12.5 million total, about $430,000/MW ($0.43M/MW); new equivalents "about $35 million" and a five-year wait | ReflowX marketplace via Reuters/Magica, 9 Nov 2026 | [broker] |
| Market signals, all used units (context) | Well-maintained used $1.5–1.7M/MW; refurbished about $1.3M/MW (Origin Partners, broker); new $2–2.5M/MW (Aurora). "Prices can vary much more widely for smaller units" | Reuters/Magica, 9 Nov 2026 | [broker] / [analyst] |
| Resale | Solar Titan/Taurus listed among popular, still-supported fleets that are easier to resell, service and finance | PGJ, 09/2026 | [trade-press] |
| Product line | Solar markets a dedicated "Data Center Power" line | Solar site, index only | [OEM] |

- The $430k/MW sale sits far below the $1.5–1.7M/MW broker band: small, older units vary much more; scope and condition are not stated. Do not use one figure to price another unit. Canonical price list: [data/prices](../data/prices.md).
- **Bridge fleets return:** as bridge projects connect to the grid, expect Solar fleets to come back onto the secondary market — SemiAnalysis 09/2026 via course research note H5 §13 [analyst].
- **Why data centers buy Solar:** 16–38 MW blocks allow one spare for N+1 without a huge idle machine; fuel-tolerant industrial design; large service network; fast delivery of standard packages (course synthesis).

## Buyers and real projects

Canonical project details: [cases/data-center-projects](../cases/data-center-projects.md).

| Project | Equipment | Figures | Source | Label |
|---|---|---|---|---|
| xAI Colossus 2, Southaven, Mississippi (serving Memphis) | 7 × Solar Titan 350, each "more than 35 MW" | xAI total about 460 MW installed or under construction across both sites, 09/2025 | Tom's Hardware, 18 Sep 2025 | [trade-press] |
| xAI Southaven permit | 41 permanent turbines approved (to replace 27 unpermitted temporary units) for xAI affiliate MZX Tech, 10 Mar 2026; SemiAnalysis calls it a "1.2 GW plant"; models of the 41 not stated | Mississippi Free Press, 10 Mar 2026; SemiAnalysis 09/2026 | [trade-press] / [analyst] |
| xAI Southaven, later count | 69 turbines with no air permit (31 Jul 2026) | Mississippi Today, index only | [unverified] |
| xAI Colossus 1, Memphis | Solar SMT-130 packages, about 16 MW each; 12 per Tom's Hardware; 15 permanent units approved 07/2025 as "secondary emergency backup" with SCR limiting NOx to 2 ppm; one report says the 15-unit permit covers up to 247 MW (index only) | Tom's Hardware 18 Sep 2025; Greater Memphis Chamber 2 Jul 2025 (advocacy) | [trade-press] / [unverified] |
| Stella Power (IPP backed by Arroyo Investors) | "Large quantity" of PGM130 (Titan 130) packages, "over 16 megawatts" ISO each, full load in "approximately 90 seconds", for data centers | Business Wire, 4 Aug 2026, index only | [vendor-claim] |
| Meta, New Albany, Ohio (Williams "Socrates" North and South) | Per plant 3 × Titan 250 (67 MW) + 9 × PGM 130 (140 MW) per Cleanview; two 200 MW plants, 400 MW committed, target Q3–Q4 2026; Williams says "turbine and engine"; Ohio Power Siting Board approved Socrates South 9 Jun 2025 (index only) | Williams fact sheet 08/2025; Cleanview, index only | [vendor-claim] / [unverified] |
| Meta, Utah (Williams Project Aquila) | Titan 250, expected online 2027 | Cleanview tracker, index only | [unverified] |
| Behind-the-meter tracker | 48 × Titan 350 at 38 MW across 4 plants | Cleanview tracker, index only | [unverified] |
| Stargate Abilene, Texas | Permit documents mention an initial 360 MW from five LM2500XPRESS plus Solar Titan 350s; site described as grid-powered with gas mainly as backup | Cleanview "Stargate Abilene", index only | [unverified] |
| Titan 250 launch unit | Started 2009 driving a pipeline compressor at a gas transmission site in Tennessee; "30,000 horsepower (22.3 MW) of shaft output at 40% efficiency" | Turbomachinery Magazine, 1 Jul 2014 | [trade-press] |

- Other uses: oil and gas field power, offshore platforms and FPSOs, industrial CHP — course research note H1 §1.7.
- Treat tracker counts as unverified until a permit is seen. Turbine counts at xAI sites vary by date and source (12, 15, 27, 35, 41, 69) — course research note H5 §14.

## Trader's checklist

1. **Model and rating together:** Titan 130 15.0 or 16.53 MW? Titan 350 34 or 38 MWe (35/39 MW are shaft)? Taurus 70 8,180 or 7,965 kWe? Get the rating plate.
2. **Genset or ex-compressor drive:** Mars, Titan 250 and 350 are two-shaft only and likely ex-oil and gas. Confirm a generator package with the right gearbox, generator and controls.
3. **Frequency:** gearbox (1,500 vs 1,800 rpm) and generator nameplate (Hz and kV, 6.6–13.8 kV). A 50 Hz, 11 kV package is a different product for a 60 Hz buyer.
4. **SoLoNOx build:** 9, 15 or 25 ppm (or conventional combustor). Remind the buyer that low emissions hold only above roughly half to 60% load.
5. **Hours:** engine serial number and engine hours separately from package hours (Taurus 65 example: 80,200 vs 2,700 h). Ask when and why the engine was exchanged.
6. **Site rating:** quote site output, not ISO.
7. **Current datasheet:** every Solar figure in public sources is index-only; check the current datasheet.
8. **Package scope:** voltage regulator, synchronizer, battery/charger, start system, enclosure, controls (see [concepts/packages-and-scope](../concepts/packages-and-scope.md)).

Red flags: shaft MW quoted as MWe; "90 s to full load" quoted as a guarantee; package hours quoted as engine hours; no gearbox/generator frequency stated; tracker counts presented as permits.

## Conflicts and gaps

**Conflicts**
- **Taurus 70:** 8,180 vs 7,965 kWe (two Solar pages). Unresolved; ask for the package datasheet.
- **Titan 130:** 15,000 kWe (older sheet) vs 16,530 kWe (current page) vs 14.8 MW (BC report 2013). Older builds and older ratings; check the plate.
- **Titan 350:** 34/38 MWe vs 35/39 MW. Generator vs shaft basis.
- **Titan 250 heat-rate units:** mislabelled in several documents (hp-hr vs kW-hr). Use 23.1 MW and about 39%.
- **Titan 350 efficiency at 34 MW:** 39.4% (calc.) vs 39.3% (listed). Rounding.
- **SoLoNOx floor:** 60% (gas) / 65% (liquid) per the 2015 offshore note vs about half of rating per the 2013 BC report vs about 35% with upgrades (SemiAnalysis 2026). Model- and upgrade-specific; ask for the unit's compliant load range.
- **xAI turbine counts:** 12 vs 15 vs 35 at Colossus 1; 7 (09/2025) vs 41 permitted (03/2026) vs 69 reported (07/2026) at Southaven. Different dates and permanent vs temporary units.
- **Meta Socrates:** Williams says "turbine and engine"; Cleanview lists only Solar turbines.

**Gaps**
- No downloadable current Solar datasheet; all current ratings are index-only.
- Pressure ratios for Mars 100, Titan 350, Taurus 60 and 65; Titan 350 stage count.
- Current Solar start times (only the Stella "~90 s" claim).
- Solar inspection intervals, overhaul costs, known issues and bulletins.
- Package weights and dimensions for any Solar model.
- Price signals beyond the single ReflowX sale.

## Sources
- Solar Turbines product pages (Taurus 60/65/70, Mars 100, Titan 130/250/350-34MW/350-38MW power-generation pages; "Gas Turbine Ratings"; mechanical-drive pages), undated, viewed via search index 11/2026 — [OEM]
- Solar Turbines / Global Power Supply, "Titan 130 Gas Turbine Generator Set, Oil & Gas Applications", ©2009 — [OEM-old]
- Solar Turbines, Titan 250 Turbomachinery Package Specification TPS250GS/908, "Preliminary", ©2008 — [OEM-old]
- Solar Turbines, Taurus 70 TPS (2009 mechanical drive), via manualsonline, index only — [OEM-old]
- Turbomachinery Magazine, "Titan 250", 1 Jul 2014 — [trade-press]
- DirectIndustry listing, Titan 350, index only — [OEM]
- Business Wire, "Stella Power Company Secures Major Turbine Order from Caterpillar's Solar Turbines…", 4 Aug 2026, index only — [vendor-claim]
- Cleanview, "Behind the meter tracker" and "Stargate Abilene" report, undated, index only — [unverified]
- Tom's Hardware, "xAI's new gas turbine facility gets halfway to Elon Musk's 1-gigawatt 'AI factory' goal", 18 Sep 2025 — [trade-press]
- Mississippi Free Press, xAI Southaven permit, 10 Mar 2026 — [trade-press]; Mississippi Today, 31 Jul 2026, index only — [unverified]
- Greater Memphis Chamber press release, 2 Jul 2025 (advocacy) — [unverified]
- Williams, "Socrates North and South Power Solution" fact sheet, 08/2025 (developer statement) — [vendor-claim]
- SemiAnalysis, data-center power research, 10 Sep 2026 — [analyst]
- AOGR article on on-site power for data centers, 2026 (vendor-adjacent author) — [trade-press]
- Reuters / Magica, used and new turbine prices, 9 Nov 2026 (ReflowX, Origin Partners, Aurora) — [broker] / [analyst]
- Pipeline & Gas Journal, 09/2026 — [trade-press]
- Exapro used Taurus 65 listing, via search summary — [broker]
- Oil & Gas UK / PI Ltd, "Offshore Gas Turbines and Dry Low NOx Burners", Technical Note ENV002 Rev01, 2015 — [independent]
- SNC-Lavalin for BC Ministry of Environment, "Regulatory Overview of Natural Gas Fuelled Turbine Emissions", 2013 — [gov]
- J. Davison, UKERC/ETI review, 09/2016 — [independent]; US DOE/NETL hydrogen turbine review, 08/2022 — [gov]
