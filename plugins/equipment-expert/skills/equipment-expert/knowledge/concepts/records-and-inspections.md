---
id: concepts/records-and-inspections
title: Maintenance records, borescopes, shop reports, bulletins and after-sale support
type: concept
covers: [maintenance file, inspection history, borescope report, shop visit report, depot overhaul, ASP, Level 4 depot, Level 2 center, as removed, OEM-approved parts, service bulletins, product bulletins, TIL, bulletin categories, timing codes, hardware revisions, 7F wheel cracking, known field issues LM6000 LMS100 LM2500 FT8, controller logs, records gaps, LTSA, CSA, OEM support status, WTUI, factory test record, documentation and price]
as_of: 2026-11
related: [concepts/maintenance-and-life, concepts/condition-and-storage, concepts/deal-mechanics-and-risk, data/maintenance-intervals, checklists/documents-to-request, checklists/red-flags-and-scams, models/ge-lm6000, models/ge-lms100, models/ge-lm2500-tm2500, models/ge-heavy-duty, models/mitsubishi-aero-and-h25, concepts/value-and-pricing]
---

# Maintenance records, inspections and support

## Key facts

- A used turbine is only as good as its paperwork. Buyers typically accept used units "if documented"; documentation is a price driver, not paperwork — course research note H2 §5.8, from USP&E buyer guide via search summary [broker]; course synthesis [course-synthesis].
- There are no mandatory disclosure standards or governing body for used-turbine sellers; diligence falls on the buyer ("buyer beware") — USP&E guide via search snippet [broker]; CCJ "Due diligence gotchas", ~2016–2019 [trade-press].
- A file worth having: a GE Frame 5 (MS5001PA, DLN-1, 24.5 MW cogeneration) ran about 115,000 fired hours and 1,500 starts from 1997, with 12 CIs, 6 HGPs and 3 majors, all documented; an original row 2 bucket failed on 10/10/2016 and the unit was synchronized and loaded on 12/01/2016 because spares were on the shelf — CCJ No. 53 "2018 Outage Handbook", 2Q/2017, p.95–97 [trade-press].
- A recent borescope video plus written report, by a named independent or OEM inspector and tied to the engine serial number, is the single most useful condition document on a used unit — course research note H4 §3 [course-synthesis], supported by GER-3620P, 03/2021, p.4 [OEM].
- GE frames: borescope at each CI or annually on gas and distillate (semi-annually on heavy fuel oil), and after any severe trip, high vibration, high exhaust spread or compressor surge — GE GER-3620P, 2021, Fig. 3, p.29 [OEM]. LM6000: field inspection limits "4000 hours, 450 cycles or annually, whichever comes first" — GE LM6000 Engine Session deck, 2010, p.57 [OEM-old]; an independent firm recommends every 4,000–8,000 h — VBR, accessed 11/2026 [vendor-claim].
- A borescope sees surfaces only; sub-surface cracks need fluorescent penetrant or other NDT on removed parts — course research note H4 §3 [course-synthesis], ProEnergy depot gate 2 [vendor-claim].
- GE warns non-approved parts and repairs "may represent a significant risk" and that warranties depend on approved practices — GER-3620P, 2021, p.4 [OEM].
- An engine sold "as removed" has no workscope: treat it as unknown condition. OEM depot overhaul, independent shop overhaul and "as removed" are very different propositions — course research note H2 §5.2 [course-synthesis].
- GE aero correspondence: Service Bulletins cover the engine, Product Bulletins the package; category Alert, Campaign, Routine or Optional; planning Immediate or Periodic; eight timing codes from "prior to startup" to "at first depot visit". GE frames get Technical Information Letters (TILs) — CCJ No. 81, 2025, p.28 [trade-press]; GER-3620P, 2021, p.4, p.36 [OEM].
- Open bulletins are deferred cost the next owner pays; bulletin compliance is a value item — course research note H4 §9 [course-synthesis].
- Hardware revision matters: 7F turbine-wheel cooling slots changed in 1995 (original), 2002 (contoured) and 2005 (enhanced); the original is most crack-prone; 16 cracks from 0.04 in to more than 2 in were found since 2013 and three units had wheels condemned in 2017 — CCJ No. 53, 2Q/2017, p.28–30, citing GE TIL 1945 [trade-press].
- Cross-check the seller's counters against the control system (for example GE Mark V/VI). If the controller says more hours, the controller usually wins — course research note H4 §6.5, §8.3 [course-synthesis].
- GE licenses Authorized Service Providers (ASPs). Level 4 shops do full overhauls (2017: IHI Kure and Mizuho, MTU Germany, TCT Airdrie); Level 2 centers do quick-response work, rotable exchanges and lease engines (IHI Cheyenne, MTU Dallas) — CCJ No. 53, 2Q/2017, p.72, p.76–77 [trade-press].
- Support status: LMS100 (81 units at the start of 2024) is supported only by GE, with no ASPs; LM5000 is no longer supported as an integral unit by the OEM or ASPs — CCJ No. 81, 2025, p.26, p.34 [trade-press].
- The three ASPs (IHI, MTU, TCT) stopped presenting shop findings at the Western Turbine Users (WTUI) meeting after WTUI 33 (2024) — CCJ No. 81, 2025, p.14, p.26 [trade-press]. Fleet knowledge is harder to get, so the unit's own file is worth more.
- Service agreements travel: LTSA/CSA terms, starts allowances and overage charges are often simply assumed by a new owner and can be costly if written for an old duty cycle — CCJ "Due diligence gotchas", ~2016–2019 [trade-press].
- A factory test copy is valuable on a "new" unit: GE Schenectady units had to test within one sigma of historical data before shipment — CCJ factored-hours column, 2025 [trade-press].

## How it works

### What a complete file contains

| Section | Content | Why |
|---|---|---|
| Inspection history | Every CI, HGP, major (or aero hot section, overhaul) with date, counter readings, workscope | Places the unit on its track; shows deferred work |
| Shop visit reports | Depot name and level, induction and return serials, parts replaced / repaired / re-used, OEM vs non-OEM | Shows what was actually renewed |
| Borescope reports | Latest and historical, with video, inspector name, engine serial | Condition evidence between shop visits |
| Bulletin compliance list | Each SB/PB/TIL: number, subject, category, status, date done | Open items = bills |
| Counters | Fired hours, fired starts, trips by load, fast starts, peak-fire, fuel-type hours, injection hours, since new and since each inspection | Feed factored hours (GER-3620P Figs. 41–42 [OEM]) |
| Operating logs and trends | GE minimum running list: load vs exhaust temp, vibration, fuel flow and pressure, bearing metal temp, lube oil pressure, exhaust temps and spread, start time, coast-down time | Deviations show damage or drift (GER-3620P p.29 [OEM]) |
| Trip and event history | High vibration, high spreads, surge and other severe events, each with a follow-up borescope | GER-3620P p.29 [OEM]; TM recommends compiling major events, modifications, failures and repairs over the machine's life (Turbomachinery Magazine, 05/2017, extracting Ganesan 2004 [trade-press]) |
| Performance tests | Original factory or commissioning test vs current trend | Shows degradation (Turbomachinery Magazine, 05/2017 [trade-press]) |
| Aero specifics | Engine and module serials, LLP sheet, last depot shop visit report, original / exchanged / partial-life | Engine identity and LLP cycles matter more than the package |
| Generator | Capability curve, test curves, insulation resistance / PI history, rewind history | See [condition-and-storage](condition-and-storage.md#generator-and-electrics) |
| Preservation records | For idle or new units | See [condition-and-storage](condition-and-storage.md) |
| Spares list | Agreed in the contract; neither the OEM's nor either party's list is automatically right | Turbomachinery Magazine, 05/2017 [trade-press] |
| Contracts that travel | LTSA/CSA terms, starts allowances, overage charges | CCJ "Due diligence gotchas" [trade-press] |
| Documentation for value | OEM factory test records, as-built drawings, full service and overhaul history, logbooks, borescope reports | USP&E guide via search summary [broker] |

Full request list: [checklists/documents-to-request](../checklists/documents-to-request.md).

### The Frame 5 file: what good records buy

- Unit: GE Frame 5 MS5001PA, DLN-1, 24.5 MW, cogeneration. About 115,000 fired hours and 1,500 starts since 1997. 12 CIs, 6 HGPs, 3 majors, which "typically revealed little beyond normal wear and tear" — CCJ No. 53, 2Q/2017, p.95 [trade-press].
- CIs at 8,000-hour intervals. Removing the liquid-fuel parts for each CI took three shifts, reinstalling them three more. The plant hoped to double the CI interval with a more robust hot-section coating, which needed the insurer's approval — p.96.
- Event: 10/10/2016 trip on high vibration while planning a spring 2017 major. An original row 2 bucket failed (root cause from two independent studies: stress corrosion cracking plus fatigue), with heavy downstream damage — p.95.
- Response: repairs and the third major combined into one turnkey outage; contractor staff on site within two days; disassembly within the week; on ratchet 11/27; synchronized and loaded 12/01 — p.95–97.
- Outage scope (p.97): turbine and generator majors; ninth-stage hook-fit modification; new second-stage buckets, nozzles and shrouds; repaired first-stage parts; rotor shop inspection with anti-rock coating on stage 1 dovetails; low- and high-speed balance; generator stator corona repairs plus flux probe; exciter rebuild; removal of liquid-fuel and trip-oil systems; electric fuel valves; exhaust refurbishment; gearbox refurbishment; lube tank re-epoxy.
- Upgrades: converted to gas only (the plant had never burned oil successfully; it burned nozzles and liners); removing liquid-fuel parasitic loads added 280 kW; hydraulic SRV/GCV and splitter valves replaced with electric valves; electronic overspeed trip verifiable at 500 rpm "without stressing the unit"; hot-section hardware upgraded for 32k-hour service (oxidation-resistant coatings, hardfaced transition pieces, segmented second-stage nozzles); load-gear area temperature fell from 625F to about 400F after exhaust-seal repairs — p.96–98.
- Lessons: keep a full set of spare hot-gas-path parts ("two of everything") — a spare second stage saved this outage; cut an access hatch in the exhaust plenum for faster rotor removal; inspect the exhaust duct and expansion joints at every CI; audit control logic before converting hydraulic to electric valves (shielded cable recommended) — p.96–99.

### The borescope report

- Method: an optical probe, rigid or flexible, through radial access ports in the compressor casing, turbine shell and shrouds. It sees the intermediate compressor stages, the first three turbine bucket stages and the nozzle partitions without removing casings. GE heavy-duty units have the ports built in; GER Appendix E maps them by frame — GER-3620P, 2021, p.4 [OEM].
- Looks for: gas-path fouling; erosion, corrosion or coating spalling; displaced parts; deformation or object damage; material loss; nicks, dents and cracks; rubbing. Also checks everything upstream from the filter house to the compressor inlet — GER-3620P, 2021, p.4 [OEM].
- Report must have: date, engine serial number, named inspector, video attached (not just a summary).
- Limits: pass/fail limits are the OEM's. Third-party threshold numbers seen online (for example "liner bulging > 1.5 mm") come from vendor blogs and should not be used — course research note H4 §3 [course-synthesis].
- Field value: LMS100 FOD events were usually found at periodic borescopes (CCJ No. 53, 2Q/2017, p.83); LM6000 11th-stage check-valve problems turn up at the 4,000- and 8,000-hour borescopes; HPC stage 14 leading-edge distress typically appears at the first or second borescope after an overhaul (CCJ No. 81, 2025, p.30); an LM6000 SAC dome-plate separation was found at a scheduled borescope with no abnormal readings beforehand (CCJ No. 81, p.32) [trade-press]. An independent firm calls the borescope "the only way" to examine an LM6000's health — VBR [vendor-claim]; a USP&E guide calls it the most important technical verification step — via search snippet [broker].
- Bent J-clamps on the LM6000 CRF can be monitored by borescope; the real trigger for repair is oil, not the bend itself — CCJ No. 53, 2Q/2017, p.79 [trade-press].

### Reading a shop visit report

- Header: total fired hours, hours since last overhaul/refurbishment, and firing temperature and operating mode for each hot-section part — Power Engineering "Gas Turbine Component Repair: Know Thy Vendor", via search summary, date not confirmed [trade-press].
- Depot gates (ProEnergy 5-stage process, cut sheet 02/2026 [vendor-claim]): (1) induction and disassembly; (2) cleaning plus fluorescent penetrant and dimensional inspection; (3) component repair and recoat; (4) assembly and balancing; (5) load test — overhauled LM6000 PC/PD engines are string-tested on a load bank. ProEnergy claims 150+ overhauls and hot sections and runs PC/PD/PF lease engines.
- MTU's Berlin-Brandenburg test cell runs engines under real load — CCJ No. 53, 2Q/2017, p.76–77 [trade-press].
- Parts table: replaced new / repaired / re-used; OEM or non-OEM. ASPs have access to GE documents and parts, approved repair vendors and "departure records" for minor deviations — CCJ No. 53, 2Q/2017, p.72, p.76 [trade-press].
- Repair economics: Liburdi claims repairs at 25–30% of replacement cost — CCJ No. 81, 2025, p.90, advertising [vendor-claim].
- Low residual value: one Spanish SGT-500 assessment said a unit needing a complete overhaul has "very limited residual value" and could not even be treated as a source of spare parts — via search summary, date not confirmed [unverified].
- Who services the unit afterwards: OEM, authorised depot (ASP level), or a capable independent. Wood Mackenzie warned that overhauled turbines can have "uncertain maintenance histories, limited remaining life and weak long-term servicing" — Reuters via Magica, 11/2026 [analyst].

### Bulletins: the maker's to-do list

- Classification (GE aero, CCJ No. 81, 2025, p.28 [trade-press]):
  - Service Bulletin (SB) = engine; Product Bulletin (PB) = package.
  - Category: Alert · Campaign · Routine · Optional. An open Alert is a very different matter from an open Optional.
  - Planning: Immediate or Periodic.
  - Timing codes: (1) prior to startup, (2) at first opportunity, (3) prior to a time or cycle, (4) first exposure, (5) at component part exposure, (6) at component part repair or replacement, (7) when convenient, (8) at first depot visit.
- GE frames: Technical Information Letters (TILs). GE says borescope planning should draw on the O&M manual and TILs, and safety TILs should be followed — GER-3620P, 2021, p.4, p.36 [OEM]. Siemens/Omterra and Solar issue equivalents.
- Technical bulletins are "a standard part of the gas turbine industry" and often require corrective action; on new purchases make post-signing bulletin work an OEM obligation at no extra cost — Power Engineering "What you should know before buying a gas turbine", 01/2013 [trade-press].
- Bulletin numbers named in the inputs (examples, not a complete list):

| Bulletin | Model | Subject | Source |
|---|---|---|---|
| SB 310 | LM6000 | HPC stage 3–5 blades: 1,500-start limit; coating refresh every 1,500 starts | CCJ No. 53 p.79; CCJ No. 81 p.30 [trade-press] |
| SB 349 | LM6000 | VSV S1/S2 inner-shroud bushing wear containment (remove HPC case, exchange shroud) | CCJ No. 81 p.30 [trade-press] |
| SB 184 | LMS100 | Torque IGV lever-arm nuts (fleet containment) | CCJ No. 53 p.84 [trade-press] |
| SB 147 (software) + SB 144 (hardware) | LMS100 | Booster (LPC) airfoil liberation after carbon-steel vane rings corroded; no liberation from impact damage since SB 144 | CCJ No. 53 p.84 [trade-press] |
| SB 133 | LMS100 | SAC replaced by G14 combustor (thicker liners, better cooling) | CCJ No. 53 p.84 [trade-press] |
| SB 175 / SB 174 | LMS100 | HPT stage 1 blades with better cooling / improved stage 2 nozzles | CCJ No. 53 p.84 [trade-press] |
| PB IND-328 | LM2500 | Software monitoring each T48 probe and spread during sub-idle; shuts down if limits exceeded (power-turbine blade distress) | CCJ No. 81 p.26 [trade-press] |
| SBs 304–306, 309 | LM2500 | Nitride bearings 4B, 5R, 7B: hard-particle contamination | CCJ No. 81 p.26 [trade-press] |
| SB 254 / 256 | LM6000 | #1 and #3 Teflon oil-seal delamination fixed with plasma thermal-spray seals | GE LM6000 deck, 2010 [OEM-old] |
| SB 208 / 243 | LM6000 | SAC swirler wear, liberation, cracking (G39/G42 combustor fixes) | GE LM6000 deck, 2010 [OEM-old] |
| TIL 1945 | 7F | Turbine-wheel dovetail cooling-slot cracking | CCJ No. 53 p.28–30 [trade-press] |
| TIL-2299 | 7HA.01 (Towantic) | Inlet bleed heat flex hose failures; the 15-ft exclusion zone around enclosure doors blocked oil firing until four explosion-proof cameras per GT compartment restored dual-fuel capability | CCJ No. 81 p.68–70 [trade-press] |
| PSIB 20170519A | GE Mark V | Command traffic above the recommended 10 commands per second from all sources shut down lube-oil pumps on an F-class unit | CCJ No. 53 p.101 [trade-press] |

### Hardware revisions: the 7F wheel story

- Three inspection areas on 7F wheels: first- and second-stage cooling slots at the bottom of the dovetails (feed cooling air to stage 1 and 2 buckets), the lock-wire tabs (lock wire = snap-ring holding buckets axially), and the balance-weight groove — CCJ No. 53, 2Q/2017, p.28 [trade-press].
- Findings: Advanced Turbine Support found 16 cracks, 0.04 in to more than 2 in long, growing from first-stage cooling slots of the original design since 2013; in 2017 three units had wheels condemned — p.28.
- Why: high-nickel alloy discs sensitive to surface imperfections; high stress and temperature favour intergranular cracking; high ambient temperature, humidity and corrosive environments raise risk; rotors made before 1997 lacked full shot-peen coverage (after 1996 all F-class wheels shipped fully peened); slot profile 1995 original, 2002 contoured, 2005 enhanced — p.28–30.
- Detection: remove buckets at HGP or major; clean dovetails (steam or CO2 blasting preferred); eddy-current array probes — p.28.
- Fixes: blend, polish and peen (BPP) the cooling slot to a better radius with compressive stress, then fluorescent penetrant; a cracked lock-wire tab can be blended off in place; if three or more consecutive tabs on a wheel are cracked, blending is not OEM-approved and the disc likely needs engineering disposition and condemnation — p.28.
- Lesson: discussed for 20 years, yet staff turnover means "no plant manager can ever assume 'everyone knows this'" — p.28–30.
- Deal use: on any used frame ask the rotor build date and which hardware revisions it carries; the bulletin and the record show whether a known problem was dealt with.

### Known field issues by model (from user groups and depot findings)

Use these to aim the borescope and the bulletin review. Model files hold the canonical model story.

| Model | Issue | Figures | Source |
|---|---|---|---|
| LM6000 | HPC stage 3–5 dovetail events: VSVs off schedule and "edge of contact" wear the dovetail coating → LCF/HCF liberation → stall with secondary damage. Fix: titanium → Inconel 718 blades, more generous dovetail | SB 310 1,500-start limit (source text says "1500-hr start limits"; context means starts). One case: most stage 3–5 blades scrapped, 3–9 spool non-repairable | CCJ No. 53 p.79; CCJ No. 81 p.30, p.32 [trade-press] |
| LM6000 | VSV S1/S2 inner-shroud bushing wear (load-following, peaking) | Earliest after 13,000 h and 1,600 starts; SB 349 | CCJ No. 81 p.30 [trade-press] |
| LM6000 | Cycling VSV wear on bushings, actuator guides, rub buttons; black carbon "smoking" at a lever arm = rubbing; a badly secured VSV causes a stall | "If its smoking, its rubbing" | Allied Power, CCJ No. 81 p.64–65 [trade-press] |
| LM6000 | SAC splash/dome plate separation within 2,000 h of quick-start peak-load operation after a combustor overhaul | Found at scheduled borescope | CCJ No. 81 p.32 [trade-press] |
| LM6000 | Fuel nozzles on a daily-start unit with more than 25k service hours: 21 of 30 T800-coated nozzles unserviceable (primary-swirler wear, cracking) | — | CCJ No. 81 p.32 [trade-press] |
| LM6000 PC (SAC) | Stage 3 nozzle airfoil liberated in base-load, high-humidity service with inlet water vaporizing and water injection | 106,000 h and 1,165 starts | CCJ No. 81 p.32 [trade-press] |
| LM6000 | LPT mid-shaft thread cracks (corrosion where nickel plating depleted); plating removal now mandatory at inspection; no repair for cracked threads | At least 10 shafts | CCJ No. 53 p.79–80 [trade-press] |
| LM6000 | No. 4B bearing outer-race flaking at 6 and 12 o'clock from road transport without an air-ride truck (engine not running) | — | CCJ No. 53 p.78 [trade-press] |
| LM6000 | SPRINT water erodes stage-0 LPC blades | Seen at about 55,000 h TSN | GE LM6000 deck, 2010, p.25 [OEM-old] |
| LM6000 (2010 depot findings) | VIGV bushing wear; #1/#3 Teflon oil-seal delamination; SAC swirler wear; HPT S1 nozzle trailing-edge burning; HPT S2 nozzle oxidation (worse in peakers; serviceability limit expanded to 1.2 in² missing material per vane); LPT S1 nozzle platform thermal-fatigue cracking (more in peaking); LPT S5 blade shank separation (tip-shroud wear, flutter); 11th-stage check-valve flap flutter | VIGV about 31,000 h; seals 5,000–15,000 h; HPT S1 nozzle about 28,000 h; LPT S5 about 40,000 h | GE LM6000 deck, 2010, p.24–111 [OEM-old] |
| LM6000 DLE | High NOx/CO after overhaul; new premixers cut NOx from about 28 to about 15 ppm and CO from about 22 to under 5 ppm; premixer shroud wear limit tightened from 0.008 in to 0.004 in | — | GE LM6000 deck, 2010, p.80–84 [OEM-old] |
| LMS100 | SAC did not meet its original 25,000-hour life goal: liner cracks from thermal fatigue grow by HCF, forcing engine removal → G14 combustor (SB 133) | — | CCJ No. 53 p.84 [trade-press] |
| LMS100 | HPT stage 1 blade mid-span trailing-edge erosion and cracking → SB 175; SB 174 stage 2 nozzles | — | CCJ No. 53 p.84 [trade-press] |
| LMS100 | Booster (LPC) airfoil distress after carbon-steel vane rings corroded (reduced damping); same phenomenon on some Frame 7s → SB 147 + SB 144 | — | CCJ No. 53 p.84 [trade-press] |
| LMS100 | HPC S3–5 and VSV fleet containment: at first opportunity, then every 2,000 h or 225 starts, or annually | — | CCJ No. 53 p.84 [trade-press] |
| LMS100 | A variable-geometry blade installed turned 180 degrees came loose and "trashed the engine"; the OEM-affiliated provider was strong on the supercore but weak on the frame-derived LPC and lacked LPC tooling | — | CCJ No. 53 p.82–83 [trade-press] |
| LM2500+G4 | HPT stage 1 blade trailing-edge oxidation, especially wet SAC units → early maintenance, higher scrap | — | CCJ No. 81 p.26 [trade-press] |
| LM2500 | Power-turbine blade distress from uncompensated combustion at startup → PB IND-328 | — | CCJ No. 81 p.26 [trade-press] |
| LM2500 | Spline wear from inadequate oil-bath level, usually found when the engine will not start after a shutdown | — | CCJ No. 81 p.26 [trade-press] |
| LM6000 / LM2500 | Oil leaks through loose connections: two plants lost 350 gal and about 1,200 gal. Replace loose Swagelok-type fittings, never retighten; mixed Swagelok and Let-Lock/Hamlet fittings may leak | — | CCJ No. 53 p.83; CCJ No. 81 p.26, p.30 [trade-press] |
| FT8 | Inlet icing, airfoil fatigue, stage 8 and 9 blade failures; strict policies after surge events. Carbon oil seals and bearings wear, leak and coke; poor lubrication during synchronous condensing (windmilling) caused rotor lock-ups and tie-rod failures → SSS clutches, supplemental lube, seals replaced at every hot-section inspection | — | FT8 Users Group 2024, CCJ No. 81 p.85–86 [trade-press] |
| RB211 / SGT-A35 (used units) | Check module pedigree; IP compressor borescope (blade distress on high-hour -C/-G units); HPT coating loss; offshore salt corrosion; WLE water-train fouling; legacy control obsolescence | — | SecondWatt RB211 dossier, 11/2026 [broker] |

### Finding the gaps

1. Lay every inspection on a timeline against hours and starts. Long empty stretches need an explanation.
2. Pull alarm logs, trip logs and counters from the control system (for example GE Mark V/VI) and compare with the seller's sheet. The Mark V recorded hours by exhaust-temperature band — CCJ factored-hours column, 2025 [trade-press]. Illustration: seller 18,000 h vs control-system log 21,400 h [illustrative].
3. Every severe event (hard trip, high vibration, high exhaust spread, compressor surge) should have a follow-up borescope — GER-3620P, 2021, p.29 [OEM]. If not, ask why.
4. Flag repairs with no named vendor and reports with no named inspector — course research note H4 §8.3 [course-synthesis].
5. Interview the outside experts the owner relied on (service firm, inspector); records alone may not tell the story — CCJ "Due diligence gotchas" [trade-press].
6. Every gap becomes a written question to the seller.

### Support and contracts that travel

- **LTSA/CSA.** A new owner often takes over the agreement, including its starts allowance and overage charges. If written for a base-load plant and the buyer is a peaker, it can turn a cheap unit into an expensive one (e.g. a starts allowance of 200 per year with overage charged [illustrative]) — CCJ "Due diligence gotchas" [trade-press]; course research note H4 §9 [course-synthesis]. Single-user experiences: one site found a CSA fee reasonable but expectations unmet; another, with no CSA, found GE had "skin in the game" once a CSA was signed — CCJ No. 53, 2Q/2017, p.83 [trade-press] (opinions, not data).
- **Non-OEM parts and repairs** can affect warranty and LTSA eligibility — GER-3620P, 2021 [OEM]; Power Engineering, 01/2013 [trade-press].
- **Who can service the model.** OEM, ASP (and its level), or capable independent. LMS100: GE only, working with the Aero Alliance JV with Baker Hughes (CCJ No. 81, 2025, p.26, p.34). LM5000: more than 100 engines 10 years before 2017, about three dozen in 2017; 28 of 102 built still running at the end of 2022; no longer supported as an integral unit (CCJ No. 53 p.72; CCJ No. 81 p.26) [trade-press]. IHI has been a GE-authorized Level 4 LM6000 depot since 1995 (CCJ No. 81, p.21) [trade-press].
- **Fleet scale (always quote with date).** LM6000: about 1,250 engines in 2017, one-third DLE (CCJ No. 53 p.76); more than 1,300 SAC and DLE units at end 2023 (CCJ No. 81 p.30). LM2500 family: more than 40 million operating hours on 1,161 machines (CCJ No. 81 p.26). LMS100: first commercial operation at Groton, SD about 11 years before 2017; 61 units in 01/2017 with more than 525,000 fleet hours and 78,500 starts by 12/31/2016 (CCJ No. 53 p.80); 81 units at the 2024 meeting (CCJ No. 81 p.26) [trade-press].
- **Outage execution.** Lock key field-service people into the contract; assign a plant "checker" beside the contractor; use hold points (CCJ No. 53 p.82–83). A major outage can have more than 150 contractor staff on site; Woodbridge gives each contractor a site safety trifold costing under $350 (CCJ No. 53 p.27) [trade-press].
- **Knowledge loss.** 80–90% of experienced GE installation and commissioning field staff from the early-2000s boom have left; knowledge silos between maintenance, engineering and operations undermine outage planning (CCJ No. 81 p.64); Towantic set up a two-year rolling operator requalification using 22 written system exams (CCJ No. 81 p.68) [trade-press].
- **Commissioning documentation matters.** Woodbridge's 612-circuit heat-trace system was poorly installed and documented; an audit by the original designer plus a plain-language guide cut troubleshooting from about 60 to 10 man-hours per week — CCJ No. 53, 2Q/2017, p.22–24 [trade-press].
- **Arc-flash labelling (Woodbridge):** incident-energy cap 25 cal/cm²; PPE kits by band: green below 1.2 cal/cm², blue "Kit A" 1.2–12, yellow "Kit B" 12–40, red "No Energized Work" above 40 — CCJ No. 53, 2Q/2017, p.24–27 [trade-press]. Ask whether a used plant's electrical study and labels are current.
- **Interval trend.** OEMs and owners keep lengthening intervals and doing more inspection without disassembly (robotic or borescope), driven mainly by budget pressure. Warning: a defect cheap to repair at five years may fail catastrophically before ten — R. Ilie on GEK 103566, CCJ No. 53, 2Q/2017, p.62–63 [trade-press]. Longer intervals depend on better monitoring, and monitoring has blind spots [course-synthesis].
- **End-of-life maintenance.** When a plant has a fixed retirement date, each PM task is re-screened as "continue as is", "modify" or "omit"; watch the cumulative risk of many small omissions — EPRI 3002011414, 06/2017, p.15–16 [independent]. A unit from a plant run to retirement may carry deferred work.

## Figures

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Frame 5 history | ~115,000 fired h; 1,500 starts; 12 CI / 6 HGP / 3 majors | MS5001PA DLN-1, 24.5 MW, since 1997 | 2017 | CCJ No. 53 p.95 | [trade-press] |
| Frame 5 forced outage | Trip 10/10/2016 → loaded 12/01/2016 | Row 2 bucket; SCC plus fatigue | 2017 | CCJ No. 53 p.95–97 | [trade-press] |
| Frame 5 gas-only conversion | +280 kW | Liquid-fuel parasitic loads removed | 2017 | CCJ No. 53 p.96 | [trade-press] |
| Borescope interval, GE frames | Each CI or annually (gas, distillate); semi-annually (HFO) | Whichever first; plus after severe events | 2021 | GER-3620P Fig. 3 | [OEM] |
| Borescope interval, LM6000 | 4,000 h / 450 cycles / annually | Field inspection limits | 2010 | GE LM6000 deck p.57 | [OEM-old] |
| Borescope interval, LM6000 | 4,000–8,000 h | Recommendation | accessed 11/2026 | VBR | [vendor-claim] |
| 7F wheel cracks | 16 cracks, 0.04 in to > 2 in | Original-design first-stage cooling slots, since 2013 | 2017 | CCJ No. 53 p.28 | [trade-press] |
| 7F wheels condemned | 3 units | — | 2017 | CCJ No. 53 p.28 | [trade-press] |
| LMS100 units | 61 (01/2017); 81 (2024) | Fleet count | 2017; 2025 | CCJ No. 53 p.80; No. 81 p.26 | [trade-press] |
| LM6000 fleet | ~1,250 (2017, one-third DLE); >1,300 (end 2023) | Engines | 2017; 2025 | CCJ No. 53 p.76; No. 81 p.30 | [trade-press] |
| LM5000 survivors | 28 of 102 built | Running at end 2022 | 2025 | CCJ No. 81 p.26 | [trade-press] |
| Factory test | Within one sigma of history | GE Schenectady units before shipment | 2025 | CCJ column | [trade-press] |

## What it means for a deal

1. **Ask for the whole file on day one**: every inspection with date and counters, every shop visit report, borescope reports with video, bulletin compliance list, LLP sheet (aero), event history. Buyers' engineers ask for it first.
2. **Read it for open items**: bulletins not done (especially Alerts), empty stretches, events with no follow-up borescope, non-OEM repairs, repairs nobody will put their name to. Each is a cost or risk that moves to the buyer; price it or make the seller fix it.
3. **Know who supports the unit after sale**: OEM, ASP level, capable independent; whether a service agreement transfers and what it costs at the buyer's duty. Orphan models (LM5000 as a complete unit) are worth far less; LMS100 depends on GE alone.
4. **Prefer files that name names**: depot, inspector, serials in and out. Anonymous work is unverifiable work.
5. **On a new or unused unit, ask for the factory test record** and make post-signing bulletin work an OEM obligation where you can.
6. **On frames, check hardware revision and rotor build date** against known fleet issues (7F wheel slots).

## Traps and red flags

- Hours that don't reconcile with control-system logs.
- Reports with no named inspector; borescope "summary" with no video or serial.
- Repairs with no named vendor; non-OEM parts with no approval record.
- Engine "as removed" sold as if overhauled.
- Missing logbooks or no borescope history — nobody can prove condition, whatever the price (USP&E guide via search summary [broker]).
- A depot report for a different serial than the engine in the package.
- Bulletin list that shows only "done" items, or none at all.
- A severe event (trip, surge, high vibration) with no follow-up inspection.
- OEM inspection reports and service letters that cannot be verified with the issuer — call the OEM service office on a number you found yourself (course research note H4 §8.3 [course-synthesis]).
- An LTSA/CSA presented as an asset with no copy of its starts allowance and overage terms.
- Third-party "pass/fail" borescope thresholds quoted from vendor blogs instead of OEM limits.

## Questions to ask

1. Send the inspection history: each CI/HGP/major (or hot section/overhaul) with date, fired hours, fired starts and workscope.
2. Latest borescope report: date, engine serial, inspector name and firm, and the video?
3. Last shop visit: which depot and ASP level, which serials left and came back, parts replaced/repaired/re-used, OEM or non-OEM?
4. Bulletin and TIL compliance list: number, category, status, date done. Which are open, and who pays?
5. Trip and event log with follow-up inspection for each severe event?
6. Can our inspector pull counters and alarm/trip logs from the controller?
7. (Frames) Rotor build date and hardware revisions (e.g. 7F wheel slot design)?
8. Is there an LTSA/CSA? Send it: starts allowance, overage charges, transfer terms.
9. Who has serviced the unit, and who will service it after the sale? Any outside experts we can talk to?
10. (New/unused) Factory test record and as-built drawings?

## Conflicts and gaps

- **LM6000 borescope interval.** GE 2010 deck: 4,000 h / 450 cycles / annually. VBR (vendor): 4,000–8,000 h. Use GE's as the OEM figure (dated); the vendor range is a recommendation.
- **"1500-hr start limits" (SB 310).** The 2017 text literally says hours; context and the 2025 source ("every 1500 starts") mean starts.
- **WTUI "since 2024".** The ASPs stopped presenting after WTUI 33, reported in a 2025 source; the exact first year is approximate.
- **Fleet counts change over time** (LM6000, LMS100, LM5000): always quote with date.
- **CSA value anecdotes** are single-user opinions.
- **Gaps:** no source on how industrial LM owners maintain back-to-birth LLP records; no current OEM interval schedules for LM6000/LM2500/TM2500/Solar; USP&E material seen only via search snippets.

## Sources

- GE Vernova, GER-3620P *Heavy-Duty Gas Turbine Operating and Maintenance Considerations*, Rev P, 03/2021 [OEM]
- Combined Cycle Journal No. 53, "2018 Outage Handbook", 2Q/2017 (7F wheel article citing GE TIL 1945; Frame 5 outage; WTUI 2017 LM6000/LMS100 breakouts; Woodbridge; Ilie on GEK 103566) [trade-press]
- Combined Cycle Journal No. 81, aeroderivative O&M issue, 2025 (WTUI 33, Allied Power, FT8 Users Group 2024, Towantic) [trade-press]
- Combined Cycle Journal, "Updating calculations of maintenance intervals, factored hours", 2025 [trade-press]
- Combined Cycle Journal, "Practical plant economics: Is the plant worth the price? Due diligence 'gotchas'" (J. Schroeter), ~2016–2019 [trade-press]
- Turbomachinery Magazine, "When used turbomachinery is bought", 05/2017 (Ganesan, 2004 Turbomachinery Symposium) [trade-press]
- Power Engineering, "What you should know before buying a gas turbine", 01/2013 [trade-press]
- Power Engineering, "Gas Turbine Component Repair: Know Thy Vendor", date not confirmed, via search summary [trade-press]
- ProEnergy, Depot Services cut sheet, 02/2026 [vendor-claim]; VBR Turbine Partners, LM6000 page, accessed 11/2026 [vendor-claim]
- GE, LM6000 Engine Session deck, 2010 [OEM-old]
- EPRI, catalog 3002011414, 06/2017 [independent]
- SecondWatt, RB211 dossier, 11/2026 [broker]
- USP&E, "How to Buy a Used Gas Turbine", 2025–26, via search summary [broker]
- Reuters via Magica, "AI developers seek used turbines amid six-year waits", 11/2026 (Wood Mackenzie comment) [analyst]
