---
id: concepts/site-fit
title: Site fit - ambient, altitude, water, noise, grid, start time and minimum load
type: concept
covers: [site rating, ISO vs site, hot day derate, altitude derate, inlet cooling, evaporative cooler, fogging, chiller, SPRINT, site guarantee, measurement point, degradation, water use, demineralised water, noise limits, dBA, grid connection, GSU lead time, power factor, start time, minimum load, turndown, part-load heat rate, site-fit check]
as_of: 2026-09
related: [concepts/ratings-and-performance, data/rules-of-thumb, concepts/emissions, concepts/fuels, concepts/data-center-power, concepts/generators-switchgear-gsu, concepts/packages-and-scope, cases/us-peaker-and-cc-plants, models/ge-lm6000]
---

# Site fit

## Key facts

- **The same engine makes different MW at different sites.** LM6000PC Sprint: about 50 MW per unit near sea level (Mariposa, CA); 42 MW permitted per unit at 5,175 ft (La Luz, NM); GE ISO brochure 43,850 kW; GE site guarantee at La Luz 39,191 kW at 90 °F, 18% RH, 5,100 ft. (Mariposa FDOC, BAAQMD, 11/2010, p.6, p.22 [permit]; La Luz Title V application, NMED, 02/2022, p.10, p.50, p.53 [permit])
- **ISO conditions:** 15 °C, 1.013 bar (sea level), 60% RH. A turbine swallows a roughly fixed volume of air; hot, high or humid air weighs less, so less fuel burns and less power comes out. Humidity matters much less. (UKERC/ETI review, 09/2016, p.27 [independent]; NETL Gas Turbine Handbook, c.2006, p.19, p.51 [gov])
- **Heat:** simple cycle about −7% power and −2.5% efficiency (relative) per +10 °C; combined cycle about −4.5% power and −0.9% efficiency per +10 °C. (UKERC, 09/2016, p.28, citing GTW 2016 [independent])
- **Altitude:** about −1.1% power per +100 m with no efficiency change (simple cycle); −1.2% power and <−0.1% efficiency (combined cycle). La Luz (≈1,577 m): rule gives ≈17%; permits show ≈15% (42.3 vs 49.7 MW at 59 °F) and ≈18% less heat input (395.5 vs 481 MMBtu/h). (UKERC p.28 [independent]; derived [course-synthesis])
- **Hot plus high stacks:** up to −40% at 2,700 ft on a 115 °F day (trade article, vendor-adjacent). (AOGR, ~10/2026 [trade-press])
- **Real hot-day data:** TM2500 33.6/35.9 MW net ISO (50/60 Hz) vs about 31 MW at 30 °C; SGT-A45 44.0 → 39.6 MW at 30 °C (60 Hz) and 41.0 → 39.3 MW (50 Hz). (GE 2017 catalog, 12/2016 [OEM-old]; Siemens gas turbine portfolio, 2019, p.55 [OEM-old])
- **Inlet cooling and SPRINT recover hot-day output, not free efficiency;** all use water, power or both. SPRINT added about 4% output and efficiency above 90 °F at Pico. (Pico Staff Assessment, CEC, 03/2003, p.344 [permit])
- **Ask four things about any rating:** measured where (terminals, net of auxiliaries, GSU high side), at what ambient, at what power factor, new or used. Gross vs net is about 1.8% power; degradation 2–3% from new and up to 5% between overhauls. (UKERC p.28 [independent]; course research note H3 §5.4 [course-synthesis])
- **Water separates sites.** DLE simple cycle uses little process water; a water-injected LM6000 with SPRINT can use ≈24,000 lb/h of demineralised water (13,398 + 10,505); combined cycle uses most (Pico 655 gpm average). Recips with closed radiators need almost none. (La Luz application, p.53 [permit]; Pico SA p.162 [permit]; Wärtsilä study, 2026 [vendor-claim])
- **Noise:** LM6000 package guaranteed at 85 dBA at 3 ft (1 m); what matters is the level at homes: Santa Clara 55 dBA day / 50 night (Pico); data-center plants 45–60 dBA at nearby homes. Pico used 8–25 ft sound walls to cut boundary noise from 78 to 60 dBA. (La Luz p.54 [permit]; Pico SA p.101, p.109, p.231 [permit]; Wärtsilä, 2026 [vendor-claim])
- **Grid:** package generators make about 13.8 kV; a GSU steps up to 115–138 kV; GSU lead time about 144 weeks (WoodMac, Q2 2025); reactive capability typically 0.95 leading to 0.90–0.95 lagging. (Wood Mackenzie via EEPower, 27 Aug 2025 [analyst]; FERC Order 827, 2016 [gov]; CAISO white paper, 2019 [gov])
- **Start time:** aero simple-cycle hot start 5–10 min; frame simple cycle 12–30 min; combined-cycle hot start 30–70 min. **Minimum load:** frames "not capable of operating at less than 60% capacity" (Mariposa filing); aeros efficient from 25 MW; DLE emissions floor about 50%. (UKERC p.32 [independent]; Mariposa FDOC p.11 [permit])

## How it works

### ISO is a lab condition

- ISO: 15 °C (59 °F), 1.013 bar, 60% RH, sea level, LHV. GE GT catalog ratings are at generator terminals with inlet/exhaust losses excluded and unity power factor; GE plant ratings are net with losses and 0.8 PF. GE Aerospace LM6000 marine data: 59 °F, sea level, 60% RH, no inlet or exhaust losses. (UKERC p.27 [independent]; GE 2017 catalog appendix [OEM-old]; GE Aerospace LM6000 datasheet, 2025 [OEM])
- Power depends on air **mass**; the compressor takes a fixed **volume**. Hotter or thinner air means less mass. Hot ambient also raises compressor work and lowers efficiency. (NETL Handbook p.19, p.51 [gov]; UKERC p.28 [independent]) Full derate rules: [data/rules-of-thumb](../data/rules-of-thumb.md); concept: [concepts/ratings-and-performance](ratings-and-performance.md).

### Hot days

- Rule: simple cycle +10 °C ≈ −7% power, −2.5% relative efficiency. (UKERC p.28 [independent])
- The hottest afternoon is when power is most needed: peakers and data-center cooling loads peak when turbines are weakest. Peaks come in summer late afternoons. (Mariposa FDOC p.10–11 [permit])
- Ask for the buyer's **design temperature**. Wärtsilä's data-center modelling used 38 °C design ambient. (Wärtsilä "Power solutions for AI" study, 2026 [vendor-claim]) Algeria TM2500s face 113 °F summer peaks. (GE Vernova TM2500 page [OEM])
- Recips hold rating in heat up to a design limit; INNIO claims full power and efficiency up to 122 °F (50 °C) for VoltaGrid packs; high-ambient turbochargers and aftercoolers must be ordered and paid for. (POWER, 2 Mar 2026 [vendor-claim]; AOGR, ~10/2026 [trade-press])

### Altitude

- Rule: +100 m ≈ −1.1% power, no efficiency change. Worked example: La Luz at 1,577 m (5,175 ft; "about 1,580 metres"): 15.8 × 1.1% ≈ 17% (illustrative). (UKERC p.28 [independent]; derived [course-synthesis])
- Evidence: at the same 59 °F, Mariposa vendor data 49.7 MW vs La Luz deck 42,286 kW: about 15% less. Heat input 395.5 MMBtu/h HHV at 12.18 psia ambient (La Luz) vs 481 MMBtu/h (Mariposa): 395.5 ÷ 481 = 0.82, about 18% less fuel because there is less air. (Mariposa FDOC p.13, p.22; La Luz p.41, p.60 [permit]; derived [course-synthesis])
- High, sunny US data-center states: Utah, New Mexico, Colorado. (Course synthesis [course-synthesis])
- Quick check: a site at 1,000 m loses about 11% from altitude alone. (Derived from UKERC rule [course-synthesis])

### Getting megawatts back: inlet cooling and SPRINT

- **Evaporative cooler:** wetted media, 1.5–3 mbar pressure drop, longer filter house, on or off; best on dry days. **Fogging:** nozzles at about 140 bar bring air to 90–95% RH with negligible pressure drop; good retrofit. **High fogging / wet compression:** droplets <50 µm evaporate inside the compressor (about 1.2% of air mass flow on GT24/26); 3–4 or more times the water of evaporative cooling. **Chillers:** cool below wet bulb, need no injection water, but use parasitic power (mechanical) or a large ammonia inventory (absorption). Efficiency differences between options are "relatively insignificant". (NETL Handbook p.48–51 [gov]; UKERC p.14 [independent]; Pico SA p.345 [permit])
- Water injection for power matters most in hot, dry, air-conditioning-peaking regions; little where the peak is in winter. Inlet spray on a Trent 60 has no effect below about 7 °C. (UKERC p.14–15 [independent])
- **SPRINT** (LM6000 spray intercooling): atomised demineralised water sprayed at the inlet bellmouth and between the LP and HP compressors, atomised with 8th-stage HP bleed air. LM6000 is controlled on compressor discharge temperature, so cooling it lets the throttle advance. Gains: +4% output and efficiency above 90 °F (Pico); about +15% output for water-injected and +11% for DLE models at ISO (GE literature in Mariposa FDOC); 10–40% (DOE study). LM6000PD "up to 50.0 MW (ISO)" with SPRINT using about 22 gpm of water. SPRINT is off at 50% load. SPRINT water erodes stage-0 LPC blades (seen at about 55,000 h). (Pico SA p.344; Mariposa FDOC p.11–12; La Luz p.60, p.85 [permit]; GE LM6000 contract, 09/2008 [OEM-old]; GE for DOE/NETL NGGT study, 12/2001, p.23 [gov]; GE LM6000 engine session deck, 2010, p.25 [OEM-old])
- Steam injection: most GTs accept steam equal to about 5% of compressor air for about +17.5% power (surge-limited); 501-KH5 STIG 41.9% vs 30.6%; MHPS H-50 Smart AHAT 57 → 70 MW and 37.8% → 45%. (UKERC p.16 [independent])
- Real installations: Peru LM6000s chilled 89.8 °F air to 46 °F; Orange Grove has a chiller cooling tower (mist eliminator ≤0.001%); Pico used inlet chilling; Mariposa high-efficiency filtration with vendor data on evaporative cooling; La Luz evaporative cooling. (GE contract, 09/2008 [OEM-old]; Orange Grove petition, CEC, 08/2021, p.35; Pico SA p.13; Mariposa FDOC p.13, p.22; La Luz p.53, p.60 [permit])
- Check whether a site rating assumes inlet cooling, and whether the buyer has the water and space for it.

### Reading a site guarantee

- La Luz GE guarantee (LM6000PC Sprint): 39,191 kW; 8,775 Btu/kWh LHV; at 90 °F, 18% RH, evaporative cooling to 64.5 °F, 5,100 ft; uncontrolled NOx 25 ppm, CO 110 ppm, VOC 6.3 ppm; PM10 4 lb/hr; 10-minute start to base load; NOx water 13,398 lb/hr; Sprint water ≤10,505 lb/hr; 85 dBA at 3 ft. Change any condition and the number changes. (La Luz p.53–54 [permit])
- Peru LM6000PD-SPRINT DLE guarantee: 47,925 kW at generator terminals, 8,355 Btu/kWh (8,815 kJ/kWh) LHV, at 89.8 °F with inlet chilled to 46 °F, 120 ft elevation, 13.8 kV / 60 Hz, new and clean (<200 h); ISO SPRINT rating "up to 50.0 MW". (GE contract, 09/2008, Att. 6 [OEM-old])
- **Measurement point:** gross at generator terminals → net of auxiliaries → net at the GSU high side; MW falls at each step. ProEnergy quotes PE6000 net 48,972 kW "measured at the high-voltage bushings". (course research note H3 §5.4 [course-synthesis]; ProEnergy brochure, 01/2026 [vendor-claim])
- **Degradation:** 2–3% from new; up to 5% between overhauls; recoverable to within 1–1.5% after overhaul. Peru contract table: −0.32% power / +0.15% heat rate by 801–1000 h. (UKERC p.28 [independent]; GE contract Att. 11 [OEM-old])

### Part load

- La Luz performance decks (5,100 ft, 59 °F, evaporative cooling): 42,286 kW at 8,488 Btu/kWh LHV (100%); 31,721 kW at 8,964 (75%); 21,156 kW at 10,094 (50%); exhaust 838 / 769 / 735 °F; water injection 15,608 lb/hr and Sprint 6,932 lb/hr at full load; uncontrolled CO 13 / 14 / 19 ppm. At 38 °F, no inlet conditioning: 42,378 kW at 8,482 (100%), 10,119 at 50%, CO 27–34 ppm. At 90 °F with evaporative cooling: 40,219 kW at 8,538 (100%), 9,075 (75%), 10,289 (50%), CO 7–11 ppm. Heat rate is about 19% worse at 50% load; one fully loaded CT beats two at 50%. (La Luz p.60–66 [permit]; Pico SA p.343 [permit])
- At 50% load simple cycle keeps about 80% of full-load efficiency, combined cycle about 90%. Twin-shaft machines hold part-load efficiency better. (UKERC p.6, p.31 [independent])

### Water

- DLE simple cycle: little process water. Water-injected peaker per unit (La Luz guarantee): NOx water ≈13,400 lb/h + SPRINT ≤10,505 lb/h (≈10,500) ≈ 24,000 lb/h, all lost up the stack; needs a demineraliser skid. (La Luz p.53 [permit])
- Combined cycle with cooling tower uses most. Pico (3 cycles of concentration), annual average: reclaimed supply 655 gpm (0.94 mgd), 465 gpm to the cooling tower, 364 gpm evaporated, 182 gpm blowdown to sewer; peak (summer, fully fired) 1,260 gpm (1.8 mgd), 770 gpm evaporation, 385 gpm blowdown; about 1,057 AF/yr. Demineralised water to the CTGs 110 gpm (93 NOx + 17 Sprint); HRSG makeup 11–17 gpm. Backup well limited to 45 days/yr (57 million gal/yr, stated as 140 AF; ≈175 AF by calculation). (Pico SA p.157, p.162, p.167 [permit])
- Water policy: California Water Code §13550 requires reclaimed water where available (Pico). Mariposa took service water from the Byron Bethany Irrigation District through a new pump station and a 6-inch, 1.8-mile pipe. (Pico SA p.157 [permit]; Mariposa FDOC p.11 [permit])
- Cooling-tower drift can spread Legionella: drift eliminators and biocides. (Pico SA p.129–134 [permit])
- Intervenors argue water-injection water use counts against water-injected units vs DLE. (Mariposa RTC, CEC 09-AFC-3, 10/2010, p.7 [permit])
- Some mobile aeros use water or steam injection for NOx (SemiAnalysis names the FT8 MobilePac), creating a continuing water demand; DLE avoids it. Recip plants: closed-loop radiators, near-zero process water. (SemiAnalysis, 10 Sep 2026 [analyst]; Wärtsilä study, 2026 [vendor-claim])

### Noise

- Equipment: LM6000 package 85 dBA at 3 ft (1 m) near field; Peru contract also 65 dBA at 400 ft far field. TM2500+ (2008) 88 dBA average. (La Luz p.54 [permit]; GE contract, 09/2008 [OEM-old]; GE Energy press release, 2 Dec 2008 [OEM-old])
- Community: Pico (Santa Clara ordinance) 55 dBA day / 50 dBA night at residences; condition NOISE-6: 45 dBA Leq at nearest apartments, 63.3 dBA Leq at the boundary. Unmitigated boundary 78 dBA, mitigated 60 dBA with sound walls 8–25 ft. Plant noise at receptors 41–45 dBA, +2 dBA at residences. Method: compare with ambient L90 (four quietest night hours); ≤5 dBA increase insignificant, 5–10 "adverse", >10 clearly significant. (Pico SA p.99–115, p.231 [permit])
- Main sources: CTGs, STG, air inlets, HRSG stacks, gas compressors, transformers, pumps. Commissioning steam blows: up to 110 dBA at 100 ft, silencer −20–30 dBA, condition ≤80 dBA at 100 ft daytime; low-pressure "QuietBlow" about 36 h at about 80 dBA; receptors 71–75 dBA (high pressure) vs 45–49 dBA (low pressure). (Pico SA p.106–109, p.114 [permit])
- Data-center plants: limits at nearby homes typically 45–60 dBA; Wärtsilä's 214 MW Texas engine plant models 40–45 dBA beyond the boundary; Southaven residents complained of droning noise. (Wärtsilä, 2026 [vendor-claim]; Mississippi Free Press, 2026 [trade-press])
- La Luz: 200 m to the nearest residence; 82.5 km to the Bosque del Apache Class I area (relevant to air modelling). (La Luz p.5 [permit])

### The grid connection

- Package generators make about 13.8 kV at 60 Hz (TM2500 11.5 kV at 50 Hz); a GSU raises it to transmission voltage (e.g. 115–138 kV). GSU about 144 weeks (≈2.8 years) in Q2 2025; switchgear about 44 weeks. (course research note H3 §3.2, §4.3–4.4, citing GE 2014 eBOP brochure and WoodMac via EEPower/POWER [analyst])
- Reactive power: FERC default 0.95 leading to 0.95 lagging at the point of interconnection; CAISO 0.95 leading / 0.90 lagging at the terminals. Check the generator capability curve. (FERC Order 827, 16 Jun 2016 [gov]; CAISO white paper, 4 Oct 2019 [gov])
- The interconnection study can find remote work: Pico's System Impact Study found two 115 kV breakers at other substations overstressed and needing replacement. (Pico SA p.355–356 [permit])
- Islanded data centers have no utility PF rule but generators must supply all site reactive load. See [concepts/generators-switchgear-gsu](generators-switchgear-gsu.md) and [concepts/data-center-power](data-center-power.md).

### Start time and minimum load

- Starts: hot after ≤8 h down; warm 8–48 h; cold >48–120 h. Simple-cycle hot starts 12–30 min frames, 5–10 min aeros; CC hot starts 30–70 min (UK average CC cold start ~215 min). Orange Grove reaches full power in about 10 minutes; La Luz guarantee 10-minute start. (UKERC p.29, p.32 [independent]; Orange Grove petition p.2–3 [permit]; La Luz p.53 [permit])
- Combined cycle starts slower because HRSG and steam turbine must warm. Fast-start CC limits ranged from 30 min (Blythe II with auxiliary boiler) to 60 min or 3 hours cold (El Segundo, Lodi, Carlsbad). (Mariposa FDOC p.10, p.65; Mariposa RTC p.2–3 [permit])
- Minimum load: frames (GE Frame 7, Siemens SGT6-5000, 80–190 MW) "not capable of operating at less than 60% capacity"; aeros (14.3–50 MW) efficient from 25 MW; Mariposa needed a 25 MW minimum and runs each turbine 25–48.5 MW. Literature: simple-cycle frames 30–50% (some 85%); aero-based CC 19–42%. DLE emissions floor ~50% on many units. (Mariposa FDOC p.6, p.11 [permit]; UKERC p.32 [independent]; [concepts/emissions](emissions.md))
- Data-center start times: Cat G3516 Fast Response ≈7 s; Wärtsilä 34SG fast start <2 min; LM2500XPRESS ≈5 min; TM2500 <10 min. See [concepts/data-center-power](data-center-power.md#island-duty-load-steps-starts-and-faults).

## Figures

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Hot-day rule, simple cycle | −7% power, −2.5% efficiency (relative) per +10 °C | rule of thumb | 2016 | UKERC p.28 (GTW 2016) | [independent] |
| Hot-day rule, combined cycle | −4.5% power, −0.9% efficiency per +10 °C | rule of thumb | 2016 | same | [independent] |
| Altitude rule | −1.1% power per +100 m (SC); −1.2% (CC) | rule of thumb | 2016 | same | [independent] |
| Gross vs net | ~1.8% power; 0.6% relative efficiency | rule of thumb | 2016 | same | [independent] |
| LM6000PC Sprint ISO | 43,850 kW (≈43.9 MW); 8,468 kJ/kWh; PR 28.5:1; 275 lb/s; exhaust 851 °F | ISO brochure | in 02/2022 filing | GE brochure in La Luz application p.50 | [OEM-old] |
| LM6000PC Sprint near sea level | ~50 MW nominal, 481 MMBtu/h HHV max; 49.7 MW at 8,566 Btu/kWh at 59 °F (evap); plant 200 MW nominal = 194 MW net at 59 °F; gross efficiency 40%, 8,591 Btu/kWh LHV (p.87) | site/vendor | 11/2010 | Mariposa FDOC p.6, p.13, p.22, p.87 | [permit] |
| LM6000PC Sprint at 5,175 ft | 42 MW permitted; 42,286 kW at 59 °F | site | 02/2022 | La Luz p.10, p.60 | [permit] |
| La Luz guarantee | 39,191 kW (≈39.2 MW), 8,775 Btu/kWh LHV, 90 °F, 18% RH, evap to 64.5 °F, 5,100 ft | site guarantee | 02/2022 | La Luz p.53–54 | [permit] |
| TM2500 hot day | 33.6/35.9 MW net ISO → ~31 MW at 30 °C | catalog | 12/2016 | GE 2017 catalog | [OEM-old] |
| SGT-A45 hot day | 44.0 → 39.6 MW (60 Hz); 41.0 → 39.3 MW (50 Hz) at 30 °C | ISO 15 °C vs 30 °C | 2019 | Siemens portfolio p.55 | [OEM-old] |
| Hot + high | up to −40% at 2,700 ft, 115 °F | trade article | ~10/2026 | AOGR | [trade-press] |
| SPRINT gain | +4% output and efficiency above 90 °F | Pico | 03/2003 | Pico SA p.344 | [permit] |
| Water, water-injected LM6000 + SPRINT | ≈13,400 + ≤10,505 lb/h ≈ 24,000 lb/h per unit | guarantee | 02/2022 | La Luz p.53 | [permit] |
| Water, CC with tower | 655 gpm avg, 1,260 gpm peak | Pico 2-on-1 LM6000 | 03/2003 | Pico SA p.162 | [permit] |
| Noise, package | 85 dBA at 3 ft | LM6000 guarantee | 02/2022 | La Luz p.54 | [permit] |
| Noise, community | 55 day / 50 night dBA (Pico); 45–60 dBA (data-center homes) | — | 2003 / 2026 | Pico SA p.101; Wärtsilä 2026 | [permit] / [vendor-claim] |
| GSU lead time | ~144 weeks | Q2 2025 | 08/2025 | WoodMac via EEPower | [analyst] |
| Hot start | aero SC 5–10 min; frame SC 12–30 min; CC 30–70 min | — | 2016 | UKERC p.32 | [independent] |

## What it means for a deal

1. **Quote site MW, labelled as an estimate,** from the buyer's design temperature and elevation; never the brochure figure alone. State whether it assumes inlet cooling or SPRINT. (Course synthesis [course-synthesis])
2. **Water and noise:** where water comes from, whether the unit needs injection or inlet-cooling water, and the noise limit at the nearest homes; whether the plant runs at night. Enclosures and silencers on a used unit may need upgrading.
3. **Grid side:** voltage, GSU (in scope? lead time?), PF requirement, remote upgrades.
4. **Duty:** starts per day, time to full power, lowest load; check against DLE floor and frame minimum load.
5. A unit that passes this one-page check is worth an engineer's time; one that fails saves a wasted week.

### One-page site-fit check (worked example: La Luz)

| Check | La Luz answer |
|---|---|
| Site rating (design temp + elevation) | 39,191 kW at 90 °F, 5,100 ft with evaporative cooling; 42 MW permitted |
| Water | ≈24,000 lb/h demineralised per unit (water injection + SPRINT) |
| Noise | 85 dBA at 3 ft; nearest residence 200 m |
| Emissions | 2.5 ppm NOx with SCR; 1,000 starts/yr permitted |
| Start / minimum load | 10-minute start; part load to 50% with heat rate ~19% worse |

Sources: La Luz Title V application, NMED, 02/2022 [permit].

## Traps and red flags

- ISO rating quoted to a hot or high site; "50 MW" for an LM6000 that will make ~39 MW at the buyer's site.
- Ratings that assume SPRINT or inlet chilling the buyer cannot supply (water, space, parasitic power).
- Gross output compared with a competitor's net-at-high-side number.
- "New" rating quoted for a used unit (degradation up to 5% between overhauls).
- No GSU, or a generator PF that cannot meet the grid operator's reactive requirement.
- DLE unit sold to a duty that runs below half load.

## Questions to ask

1. Buyer's design ambient (dry bulb, RH), elevation and the hottest-hour load?
2. Rating basis: gross/net/high side, ISO or site, inlet cooling assumed, PF, new or degraded?
3. Water source, quantity, quality; demineraliser in scope; reclaimed-water rules?
4. Noise limit at nearest homes, distance, night running; enclosure and silencer condition?
5. Interconnection voltage, GSU in scope, PF range required, study results?
6. Starts per day, required time to full load, minimum load, expected capacity factor?

## Conflicts and gaps

- **La Luz altitude drop:** 42 vs 50 MW nominal mixes bases; the like-for-like comparison is 42.3 vs 49.7 MW at 59 °F (≈15%). (Course fact-check log, 11/2026)
- **e2-style hot-day estimates** apply dry-air rules to SPRINT-assisted ratings; real hot-day output with SPRINT may be higher. Label as illustrative.
- **Mariposa heat rate:** 8,591 Btu/kWh LHV (FDOC p.87) vs 8,566 (FDOC p.13; RTC p.3); different conditions (evaporative cooling in Table 1).
- **Pico backup-well arithmetic:** 57 MG/yr called 140 AF; ≈175 AF by calculation. Treat 140 as questionable.
- **SPRINT gain:** 4% (Pico, above 90 °F) vs ~15%/11% at ISO (GE) vs 10–40% (DOE study). Different conditions; quote with basis.
- **Gaps:** no source gives Solar or recip hot-day curves; no data-center site noise measurement; no water-use figures for SGT or Solar DLE units.

## Sources

- BAAQMD, Mariposa Energy Project FDOC, 11/2010; Mariposa Energy LLC Response to Comments, CEC 09-AFC-3, 10/2010.
- PNM / Trinity Consultants, La Luz Energy Center Title V renewal application (with GE brochure, guarantee and performance decks), NMED P-263, 02/2022.
- CEC, Pico Power Project Staff Assessment, 02-AFC-3, 03/2003; Orange Grove Energy petition with SDAPCD PTO, CEC 08-AFC-04C, 08/2021.
- UKERC/ETI (J. Davison), hydrogen GT review incl. rules of thumb citing Gas Turbine World 2016, 09/2016.
- NETL Gas Turbine Handbook ch.1.1, c.2006; GE for DOE/NETL NGGT study, 12/2001.
- GE / Empresa Eléctrica Nueva Esperanza LM6000PD contract, SEC Exhibit 10.11, 09/2008; GE LM6000 engine session deck, 2010; GE 2017 catalog; GE Aerospace LM6000 marine datasheet, 2025; GE Energy TM2500+ release, 12/2008; GE Vernova TM2500 page.
- Siemens gas turbine portfolio, 2019.
- FERC Order No. 827, 16 Jun 2016; CAISO "Evaluation of Generator Reactive Capability", 4 Oct 2019; Wood Mackenzie via EEPower, 27 Aug 2025; POWER, 2 Jan 2026.
- Wärtsilä "Power solutions for AI" study, 2026; POWER, 2 Mar 2026; AOGR (P. Gregg), ~Oct–Nov 2026; SemiAnalysis, 10 Sep 2026; Mississippi Free Press, 2026; ProEnergy brochure, 01/2026.
