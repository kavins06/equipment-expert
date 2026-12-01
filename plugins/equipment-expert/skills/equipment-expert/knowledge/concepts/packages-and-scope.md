---
id: concepts/packages-and-scope
title: Packages and scope - what a "complete package" contains
type: concept
covers: [complete package, bare engine, single-lift package, baseplate, engine serial number, lease engine, generator, gearbox, clutch, synchronous condenser, inlet filter house, exhaust, stack, enclosure, fire protection, fuel skid, water injection skid, SPRINT skid, lube oil, starter, water wash, battery, controls, switchgear, GSU, balance of plant, eBOP, emissions kit, scope levels, equipment only, engineered package, turnkey, mobile packages, TM2500, LM2500XPRESS, modular, spares, documents]
as_of: 2026-11
related: [concepts/emissions, concepts/fuels, concepts/site-fit, concepts/generators-switchgear-gsu, concepts/data-center-power, checklists/offer-screening, checklists/documents-to-request, concepts/value-and-pricing, models/ge-lm6000, models/ge-lm2500-tm2500, models/reciprocating-engines]
---

# Packages and scope

## Key facts

- **"Complete package" can mean a ready-to-run plant or an engine on a stand.** A bare LM6000 marine engine is 16,340 lb (7,411 kg, ≈7.4 t), 4.9 × 2.16 × 2.05 m; a Baker Hughes LM6000PF single-lift power-generation package (engine, generator, enclosure, auxiliaries on one base) is 20 × 5 m and 280 t. They are worth very different amounts. (GE Aerospace LM6000 marine datasheet, 2025, p.1 [OEM]; Baker Hughes LM6000PF overview, 2021 [OEM])
- **The engine and the package have different serial numbers;** aero engines move in and out of packages (lease engines, exchanges). Orange Grove may run an identical borrowed engine for up to 120 days while its own is overhauled off-site. Match engine, generator, gearbox and package nameplates to the documents. (Orange Grove petition, CEC 08-AFC-04C, 08/2021, p.3–5 [permit]; course research note H4 §5 [course-synthesis])
- **Typical generator scope language:** air-cooled, 2-pole, 13.8 kV, 60 Hz, brushless excitation (GE contract for three LM6000s in Peru, 2008). (GE LM6000PD contract, SEC Exhibit 10.11, 09/2008, Att. 1 [OEM-old])
- **Gearboxes** sit between turbine and generator where speeds differ: SGT-800 (about 6,600 rpm), LM6000 PG/PH (LP at 3,930 rpm; gearbox at any frequency), every Solar genset (1,500 rpm for 50 Hz, 1,800 rpm for 60 Hz). (SimTurbo SGT-800 blog, 08/2026 [unverified]; GE LM6000 engine session deck, 2010, p.117, p.148 [OEM-old]; Solar Titan 130 sheet [OEM-old])
- **The GSU is usually outside the package** and takes about 144 weeks (WoodMac, Q2 2025): whether it is included can matter more than anything else on the sheet. Switchgear about 44 weeks. (Wood Mackenzie via EEPower, 27 Aug 2025, and via POWER, 2 Jan 2026 [analyst])
- **Emissions kit** (SCR with ammonia system, CO catalyst, CEMS) is often sold separately. (Course synthesis [course-synthesis]) See [concepts/emissions](emissions.md).
- **OEM ratings exclude balance of plant;** GE's LM6000 ratings say "balance of plant equipment excluded". (GE Vernova LM6000 product information [OEM])
- **Three scope levels (GE):** Equipment Only (GE guarantees the equipment); Engineered Equipment Package (GT + ST + generator + HRSG + controls + condenser; guarantees CC performance, operability, near-field acoustics); Turnkey (guarantees plant emissions, far-field acoustics, commercial operation date). There is no standard industry scope matrix; most used offers sit at Equipment Only. (GE Vernova Gas Power catalog, 10/2025, p.14–15 [OEM]; course research note H3 §5 [course-synthesis])
- **Mobile and modular packages buy speed:** TM2500 on two trailers, 27.9 × 3.04 m, 8.2 m high, with generator, switchgear and control house; LM2500XPRESS in 10 modules, 95% factory assembled, 27 electrical interconnects vs 130+; Wärtsilä 20V34SG Balancer genset ships as 13.1 × 3.35 × 4.6 m, 136 t dry. (GE Vernova TM2500 page and brochure, 2025 [OEM]; GE Vernova catalog, 10/2025, p.58 [OEM]; Wärtsilä 34SG Balancer leaflet, 04/2022 [OEM])
- **Missing pieces become long-lead purchases** for the buyer; generator and GSU are the slowest. A full package is worth much more than a bare engine. (course research note H2 §5.3 [course-synthesis])

## How it works

### The core: base and engine

- Every package starts with a base: a heavy steel frame or skid. On it sits the gas turbine. On an aeroderivative the engine has its own serial number and history; the package has another. (Course synthesis [course-synthesis])
- Aero engines and modules are swapped rather than repaired in place (LMS100 supercore in 24 h (2003) or under 4 days (2026); SGT-A35 gas generator within 24 h; LM-family lease-engine change-out 24–48 h). (GE LMS100 brochure GEA13640, 11/2003 [OEM-old]; GE Vernova LMS100 page, ©2026 [OEM]; Omterra OGT-A35 page, 2026 [OEM]; GE Vernova "Scaling power for AI", ©2026 [vendor-claim])
- Orange Grove's 2021 petition: identical temporary replacement engine allowed for up to 120 days per repair (and 120 days per rolling 12 months), emissions held to ≤100 lb/day each of NOx, CO, VOC, SOx and PM10 so the swap stays below new-permit thresholds. Its units are serials 191-617 and 191-638. (Orange Grove petition, 08/2021, p.3–5, p.10–11 [permit])
- Ask whether the engine is original, exchanged or partial-life. A Solar Taurus 65 listing showed 80,200 hours on the package but only 2,700 on its engine. (course research note H4 §5 [course-synthesis]; course research note H2 §5.1 [broker])

### Generator, gearbox and coupling

- Generator package: generator, its controls (voltage regulation, automatic synchronisation, monitoring) and its cooling. Solar Titan 130 package lists generator, solid-state voltage regulation, generator control with automatic synchronisation, bearing and winding temperature monitoring, 120 VDC battery and charger, direct-drive AC start system. (Solar Titan 130 sheet ©2009 [OEM-old])
- Direct drive: LM6000 PC/PF LP rotor at 3,600 rpm drives a 60 Hz 2-pole generator with no gearbox; SGT-A35 synchronous power turbine at 3,600 rpm; FT8 MobilePac free power turbine at 3,000/3,600 rpm. Geared: SGT-800, SGT-750 (6,100 rpm), LM6000 PG/PH, SGT-400/600/700, Solar, SGT-A35 high-speed PT (4,800–4,850 rpm). (GE Aerospace LM6000 datasheet, 2025 [OEM]; Omterra pages, 2026 [OEM]; Mitsubishi Power Aero FT8 page [OEM]; Siemens portfolio, 2019, p.64 [OEM-old])
- A **clutch** (SSS) lets the generator keep spinning with the turbine stopped, as a synchronous condenser supporting grid voltage. TVA's LM6000s have SSS 240T clutches built into the gearbox; TVA expects 2–4 units to run continuously as condensers; 16 more units at Kingston (up to 850 MW). LMS100 returns to full real power in 8 minutes from condenser mode. (SSS Clutch case study, 2022 [vendor-claim]; GE Vernova catalog, 10/2025, p.56 [OEM])
- If the generator is missing, it is a major long-lead item the buyer must source elsewhere.

### Air in, gas out

- **Inlet:** filter house (often taller than the engine), ducting, and options: evaporative cooler, chiller coil, anti-icing for cold sites. Mariposa specified high-efficiency inlet filtration. (Mariposa FDOC, BAAQMD, 11/2010, p.22 [permit])
- **Exhaust:** collector, silencer, stack. LM6000 exhaust about 440–500 °C; LM6000 marine genset inlet duct 8.36 m², exhaust duct 5.29 m². Stacks: Pico 95 ft, Mariposa ≥79.5 ft, Orange Grove ≥80 ft, La Luz 45 ft (10 ft diameter, 851 °F, 119.6 ft/s). (GE 2017 catalog, 12/2016 [OEM-old]; GE Aerospace LM6000 datasheet p.2 [OEM]; Pico SA p.231; Mariposa FDOC p.102; Orange Grove PTO p.11; La Luz p.17, p.41 [permit])
- **Emissions kit** in much of the US: ammonia injection grid, SCR, oxidation catalyst, aqueous ammonia tank and truck unloading pad, CEMS shelter with DAHS, stack test ports and platforms. (La Luz p.26, p.53–55; Mariposa FDOC p.22 [permit])

### Enclosure and safety systems

- Acoustic enclosure over engine and generator; ventilation fans keep it cool and sweep leaked gas (TM2500 callout: turbine ventilation fan). Flame and gas detectors and fire suppression: Pico used CO₂; Baker Hughes LM6000PF+ restricts aerosol fire protection to onshore. (GE TM2500 DLE brochure GEA31885B, 03/2025, p.5 [OEM]; Pico SA p.14 [permit]; Baker Hughes LM6000PF+ overview, 2025 [OEM])
- Noise guarantee: Peru LM6000s 85 dBA average at 3 ft (1 m), 5 ft above grade; 65 dBA at 400 ft. A turbine without its enclosure may not pass a local noise limit. (GE contract, 09/2008 [OEM-old]) See [concepts/site-fit](site-fit.md#noise).

### Fuel and water systems

- Gas fuel skid: filter, heater, control valve; LM6000 wants about 675 psig at the baseplate, dry and superheated. Pipeline pressure is often lower: Pico built a separate compressor station. Dual-fuel units add a liquid fuel skid (diesel, pumps); TM2500 DLE adds diesel fuel boost and purge skids. (GE contract spec, 09/2008 [OEM-old]; Pico SA p.14 [permit]; GE TM2500 DLE brochure p.5 [OEM]) See [concepts/fuels](fuels.md).
- Water-injected (SAC) units and SPRINT need a water-injection skid, a SPRINT skid and a demineralised-water tank. SPRINT alone on an LM6000PD uses about 22 gpm. (GE contract Option C [OEM-old]; La Luz p.26 [permit])

### Lube oil, starting and auxiliaries

- Lube-oil system: tanks, pumps, filters, coolers for bearings on engine, gearbox and generator; heat goes to fin-fan coolers. Starter; water-wash system (inlet spray nozzles; water-washing restores compressor performance). Battery bank keeps controls and emergency oil pumps alive on power loss (Titan 130: 120 VDC battery and charger). Air compressors. TM2500: auxiliary skid / turbine control panel. (La Luz p.26 [permit]; GE TM2500 DLE brochure p.5 [OEM]; Solar Titan 130 sheet [OEM-old]; GE contract MID-TD-0000-5 [OEM-old])
- Baker Hughes LM6000PF+ adds an "integrated starting skid inside GTBox". (Baker Hughes, 2025 [OEM])

### Controls and the electrical package

- Unit control system starts, loads, protects and stops the machine; synchronises to the grid; generator protection relays. Usually inside the package. (course research note H3 §5.1 [course-synthesis])
- Generator breaker and MV switchgear: sometimes in the package, sometimes in electrical balance of plant (eBOP). Mobile units carry more: TM2500 trailers include switchgear and a control house. (GE TM2500 DLE brochure p.5 [OEM])
- Usually outside: GSU; HV breaker, disconnects, surge arresters; auxiliary transformer; MCC and LV switchgear; plant DC system; grounding; cable; control building. GE sells a separate "packaged substation": a TM2500 example uses 2 × 42 MVA GSU containers (13.8 kV secondary) feeding a 145 kV-class GIS (138/115 kV at 60 Hz), with claimed site install falling "from 3-4 months to 3-4 weeks". (GE 2014 eBOP brochure [OEM-old]) Details: [concepts/generators-switchgear-gsu](generators-switchgear-gsu.md).
- Control software and licences, spares and manuals/drawings are easy to forget: agree the spares list in the contract. (course research note H4 §5 [course-synthesis])

### Balance of plant (not in the package)

- Foundations, buildings, roads; gas pipeline and compressor; water treatment and storage tanks; fire-water pump (Mariposa: 220 bhp Cummins diesel fire pump; Orange Grove: Tier 2 (2008) diesel fire pump, 50 h/yr testing); GSU and HV switchyard (SF₆ breakers); CEMS; DCS (Pico: redundant batteries, chargers, inverters); ammonia storage; maintenance building; sometimes a black-start engine (Orange Grove: 965 bhp Cummins GTA38-G2 natural-gas engine, 0.5 h/day and 52 h/yr testing) and an inlet chiller with its own cooling tower. (Mariposa FDOC p.22; Orange Grove PTO p.35, p.52–56; Pico SA p.14 [permit])
- Pico redundancy example: 2×100% HRSG feedwater pumps per HRSG, 3×50% condensate pumps, 3×50% circulating water pumps, 2×100% closed-cycle cooling pumps and heat exchangers. (Pico SA p.349–350 [permit])

### Three levels of scope

| Level | What the seller guarantees | Typical in used market | Source | Label |
|---|---|---|---|---|
| Equipment Only | the equipment's performance | most used offers sit here | GE Vernova catalog, 10/2025, p.14–15 | [OEM] |
| Engineered Equipment Package (GT + ST + generator + HRSG + controls + condenser) | combined-cycle performance, operability, near-field acoustics | rare | same | [OEM] |
| Turnkey | plant emissions, far-field acoustics, commercial operation date | new-build | same | [OEM] |

- Turnkey example: ProEnergy bundles aero engine, generator package, GSUs, switchgear and BOP; PE6000 rated 48,972 kW net per unit at the HV bushings, delivery voltage up to 500 kV; sold as two-turbine blocks with generators, cooling and SCR. (ProEnergy brochure, 01/2026 [vendor-claim]; IEEE Spectrum, 20 Oct 2025 [trade-press])
- Configuration trade-offs (GE): simple cycle lowest capex and shortest build but lower efficiency and higher specific emissions; single-shaft CC smallest footprint, lower $/kW, longer build; multi-shaft CC redundancy and phased build, higher capex. (GE Vernova catalog, 10/2025, p.14–15 [OEM])

### Mobile and modular packages

| Package | Form | Key figures | Date | Source | Label |
|---|---|---|---|---|---|
| GE TM2500 (SAC or DLE, LM2500+G4 on DLE) | two trailers; air filter, turbine, generator, switchgear, control house, steerable axles | 27.9 × 3.04 m, 8.2 m high; ~14 days install; power "within as little as 30 days" of contract; <30 days park-to-commissioning; <3 months NTP to commissioning; Bahamas install 42 days | 2025 | GE Vernova TM2500 page, factsheet 09/2025, DLE brochure 03/2025 | [OEM] |
| TM2500+ (2008) | two trailers (earlier TM2500 used more), ~150 m² (1,600 ft²) | "30 percent increase in power from a footprint 75 percent smaller" | 12/2008 | GE Energy press release | [OEM-old] |
| GE LM2500XPRESS | 10 modules, 95% factory assembled, systems flushed at factory | 27 electrical interconnects vs 130+; ~14 days by 20 people; "<30 days"; "as few as 13 days"; Taiwan Power 180 MW plant ~10 months as a full project | 2025–2026 | GE Vernova catalog p.58; GE Vernova LM2500 page; index-only reports | [vendor-claim] |
| Mitsubishi FT8 MobilePac | two trailers (power and control), in-line or parallel | 80 × 54 ft in parallel; air-transportable | 2026 | Mitsubishi Power Aero page | [OEM] |
| Siemens SGT-A45 mobile | three trailers | installed in under 2 weeks | 2019 | Siemens portfolio p.55 | [OEM-old] |
| Siemens SGT-A35 power-generation direct-drive package | single package | about 165,700 kg; 18.9 × 3.4 × 4.5 m | 2026 | Omterra OGT-A35 page | [OEM] |
| Baker Hughes LM6000PF | single-lift power-generation package; gas turbine package | 20 × 5 m, 280 t; GT package 12 × 4.8 m, 160 t | 2021/2025 | Baker Hughes overviews | [OEM] |
| LM6000 marine genset | baseplate + enclosure | 16.51 × 4.307 m, enclosure 4.909 m high, 302,000 lb (136,985 kg) | 2025 | GE Aerospace LM6000 datasheet p.2 | [OEM] |
| SGT-800 | classic / single-lift | 285,000 kg / 305,000 kg | 2019 | Siemens portfolio p.37 | [OEM-old] |
| Wärtsilä 20V34SG Balancer genset | one block, several identical units | 13.1 × 3.35 × 4.6 m, 136 t dry | 04/2022 | Wärtsilä leaflet | [OEM] |
| Wärtsilä 18V50SG | one block | 18.7 × 5.5 × 6.3 m, 377 t dry | 05/2022 | Wärtsilä 50SG leaflet | [OEM] |

- TM2500 is GE's fastest-to-deploy option: about 3 months vs 18–24 months for a heavy-duty GT plant and 36–48 months for a CC plant (GE claim). Less site work means faster power, which is part of why these packages command a premium with data centers in a hurry. (GE TM2500 DLE brochure, 03/2025, p.4 [vendor-claim]; course synthesis [course-synthesis])

### Components named in real permits (simple-cycle peaker)

Gas turbine generator; water-injection skid; Sprint skid; inlet air filter house; SCR with ammonia injection grid; oxidation catalyst; stack with test ports and platforms; aqueous ammonia tank and truck unloading pad; CEMS shelter with DAHS; fuel flowmeter; fin-fan lube coolers; air compressors; water and wastewater tanks; SF₆ breakers; diesel fire pump; sometimes a black-start engine and an inlet chiller with its own cooling tower. (La Luz Title V application, 02/2022, p.26, p.53–55; Orange Grove PTO, 08/2021, p.35, p.52–56; Mariposa FDOC, 11/2010, p.22 [permit])

## Figures

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Bare LM6000 engine | 16,340 lb (7,411 kg); 4.9 × 2.16 × 2.05 m | marine engine | 2025 | GE Aerospace LM6000 datasheet p.1 | [OEM] |
| LM6000 single-lift package | 20 × 5 m, 280 t | power generation | 2021/2025 | Baker Hughes LM6000PF overviews | [OEM] |
| Generator spec (Peru) | 2-pole, air-cooled, 13.8 kV, 60 Hz, brushless | LM6000PD scope | 09/2008 | GE contract Att. 1 | [OEM-old] |
| SPRINT water | ~22 gpm | LM6000PD | 09/2008 | GE contract Option C | [OEM-old] |
| Package noise | 85 dBA at 3 ft (1 m) | LM6000 guarantee | 09/2008 | GE contract | [OEM-old] |
| Engine loaner window | ≤120 days per repair | Orange Grove | 08/2021 | Orange Grove petition p.3–5 | [permit] |
| GSU lead time | ~144 weeks (≈2.8 years) | Q2 2025 | 08/2025 | WoodMac via EEPower | [analyst] |
| Switchgear lead time | ~44 weeks average | Q2 2025 | 01/2026 | WoodMac via POWER | [analyst] |
| TM2500 footprint | 27.9 × 3.04 m, 8.2 m high, two trailers | SAC and DLE | 2025 | GE Vernova TM2500 page | [OEM] |
| LM2500XPRESS | 10 modules, 95% factory assembly, 27 vs 130+ interconnects | — | 10/2025 | GE Vernova catalog p.58 | [OEM] |
| Diesel gensets replaced | one ~35 MW LM2500XPRESS ≈ 11 or 12 diesel gensets | GE claim | 07/2025 | GE Vernova Crusoe article, 24 Jul 2025 | [vendor-claim] |

## What it means for a deal

1. **Ask for the scope list and the exclusions list** and tick off: engine, generator, gearbox/clutch, enclosure, inlet and exhaust, fuel/water/lube skids, controls and software, switchgear, GSU, emissions kit, spares and documents. Read exclusions more carefully than scope.
2. **Match serial numbers** on engine, generator, gearbox and package nameplates to the documents. Ask if the engine is original, exchanged or a lease engine.
3. **Ask about easy-to-forget items:** control software and licences, spare parts, manuals and drawings. Agree the spares list in the contract (neither the OEM's nor either party's list is automatically right).
4. **Price the gaps.** Every missing piece is a long-lead purchase; GSU and generator are the slowest. A truly complete, 60 Hz, emissions-equipped package with its own GSU and switchgear sells fastest in the US. (course research note H2 key takeaways [course-synthesis]) Pricing: [concepts/value-and-pricing](value-and-pricing.md).
5. **For data-center bridge buyers,** mobile and modular packages with switchgear on board earn a premium because they cut site work. (Course synthesis [course-synthesis])

## Traps and red flags

- "Complete package" that turns out to be a bare engine on a transport stand.
- Engine serial number not matching the package documents; hours quoted for the package but not the engine (or vice versa).
- Generator, GSU or switchgear silently excluded.
- Emissions kit "available" but not included, or catalysts left at the old site.
- Missing control software licences, or controls that cannot be transferred.
- Turnkey-style guarantees implied on an equipment-only sale.
- Enclosure or silencer missing on a unit going near homes.

## Questions to ask

1. Full scope list and exclusions list, with photos of each skid and nameplate?
2. Engine, generator, gearbox and package serial numbers; is the engine original, exchanged or leased?
3. Generator: rating (MVA, PF, kV, Hz), cooling, excitation; included?
4. Switchgear and GSU: included? Ratings? Test reports?
5. Emissions kit: SCR, CO catalyst, ammonia system, CEMS included and in what condition?
6. Fuel and water systems: gas skid, compressor, liquid skid, water injection, SPRINT, demineraliser?
7. Controls: system, software version, licences transferable? Spares list, manuals, as-built drawings?
8. Shipping dimensions and weights; number of lifts or trailers?

## Conflicts and gaps

- **LM6000 bare engine weight:** "a little over seven tonnes" (7,411 kg); earlier "seven and a half tonnes" was corrected. (Course fact-check log, 11/2026)
- **Baker Hughes 2025 edition** drops the 2021 "engine swap in less than 24 hours" promise; package dimensions and HGP/major intervals (25,000 h / 50,000 h) identical in both editions, possibly carried over.
- **TM2500 time to power** is quoted over different intervals (14 days install, 30 days from contract, <3 weeks on site, 3 months from NTP, 42 days Bahamas); define the interval.
- **LM2500XPRESS install** claims (13 days, 2 weeks, <30 days) vs a ~10-month full project in Taiwan: marketing under ideal conditions.
- **Gaps:** no standard industry scope matrix; no public cost for missing items (generator, switchgear, enclosure) beyond GSU price trends; no source on control-software licence transfer practice.

## Sources

- GE Aerospace, "LM6000 Marine Gas Turbine" datasheet, 2025.
- Baker Hughes, LM6000PF overview (2021) and LM6000PF+ overview (2025).
- GE / Empresa Eléctrica Nueva Esperanza LM6000PD-SPRINT contract and specs, SEC Exhibit 10.11, 09/2008.
- GE LM6000 Engine Session deck, 2010; GE Vernova LM6000 product information (via search excerpt); GE 2014 eBOP brochure.
- GE Vernova Gas Power catalog GEA35421, 10/2025; TM2500 factsheet 09/2025; TM2500 DLE brochure GEA31885B, 03/2025; TM2500 and LM2500 web pages, 2026; GE Energy TM2500+ press release, 2 Dec 2008; GE Vernova Crusoe article, 24 Jul 2025.
- Siemens gas turbine portfolio, 2019; Omterra OGT-A35 page, 2026; SimTurbo SGT-800 blog, 08/2026; Solar Titan 130 genset sheet ©2009; Mitsubishi Power Aero FT8 MobilePac page, 2026.
- Wärtsilä 34SG Balancer leaflet 04/2022; 50SG leaflet 05/2022.
- SSS Clutch TVA case study, 2022; ProEnergy turnkey brochure, 01/2026; IEEE Spectrum, 20 Oct 2025.
- Wood Mackenzie via EEPower (27 Aug 2025) and POWER (2 Jan 2026).
- BAAQMD Mariposa FDOC, 11/2010; CEC Pico Staff Assessment, 03/2003; Orange Grove petition with SDAPCD PTO, 08/2021; La Luz Title V application, NMED, 02/2022.
