---
id: cases/engineering-failure-cases
title: Engineering failure cases - what breaks in turbines, steam plants and their auxiliaries, and what a trader learns
type: case
covers: [800-hour liner burn-through failure, exhaust temperature spread, 7F turbine wheel cracking, GE TIL 1945, Frame 5 bucket liberation, stress corrosion cracking, LM6000 HPC dovetail, VSV bushing wear, LMS100 combustor liner, LMS100 LPC vane ring corrosion, LM6000 hot section findings, LM2500 power turbine distress, LM6000 bearing transport damage, LM6000 LPT mid-shaft cracks, oil leaks, FT8 synchronous condensing, blade installed backwards, Effingham drifting trip switches, Mark V communication overload, Towantic flex hoses, Mariposa ammonia piping, Silverhawk cold reheat tee, HRSG flow-accelerated corrosion, Grain stack collapse, steam turbine water induction, overspeed stop valves, Gallatin rotor, oil demulsibility, valve stem binding, generator retaining ring torsional, Deely stator core, out-of-phase synchronizing, dual-fuel check valves, fuel gas contamination, hot corrosion]
as_of: 2026-11
related: [concepts/gas-turbine-principles, concepts/cycles-and-steam-side, concepts/maintenance-and-life, concepts/records-and-inspections, concepts/condition-and-storage, concepts/generators-switchgear-gsu, concepts/fuels, models/ge-lm6000, models/ge-lms100, models/ge-lm2500-tm2500, models/ge-heavy-duty, checklists/red-flags-and-scams, checklists/documents-to-request]
---

# Engineering failure cases

Why this file exists: a used unit's value depends on what has already gone wrong and what is likely to go wrong next. These cases show the mechanisms behind the documents a trader asks for (borescope reports, trip logs, bulletins, transport and storage records). Most come from trade press and user-group reports (COMBINED CYCLE Journal) and from EPRI research abstracts; they are field histories, not OEM statements. Wear and interval figures for each model live in the model files.

**Common lessons across all cases**
1. Low hours do not mean low risk. A unit failed catastrophically at 800 h; a bearing was ruined while the engine was not running.
2. Trips, starts and cycling cause much of the damage. Ask for trip and start history, not only hours.
3. Many failures sit outside the core engine: package, controls, instrumentation, fuel systems, piping, HRSG.
4. Known fleet issues are documented in OEM bulletins (GE TILs, service bulletins). A unit without bulletin compliance records carries open risk.
5. Field data beat assumptions: historian data and cheap temporary instruments found root causes that "bad weld" or "bad bearing" stories hid.

---

## 1. Gas turbine hot section and rotor

### 1.1 The 800-hour failure: combustor liner burn-through to blade-root fatigue

- **What:** an industrial gas turbine with only 800 service hours suffered a catastrophic failure (engineering reference guide, supplied 11/2026; plant, model and date not given) [unverified].
- **Sequence:**
  1. A combustor liner burned through; a fragment lodged against one quadrant of the first-stage turbine nozzle ring.
  2. The blockage created severe circumferential temperature distortion in the gas path.
  3. Every fourth-stage blade passed through the distorted zone once per revolution: rapid repeated thermal and structural shock.
  4. Cyclic thermal fatigue cracked the stage-4 blade roots.
  5. A blade root severed: severe rotor unbalance, bearing collapse, casing destroyed, fire.
- **Why it could have been caught:** combustion swirl rotates an uneven profile from one can before it reaches the exhaust thermocouples, so a combustor problem shows as a distinct rotated hot/cold signature in corrected EGT (T7/θ). Continuous pattern-distortion monitoring can detect liner burn-through or nozzle blockage early and trip the unit before fatigue breaks a blade [general-practice].
- **Trader lessons:** ask for exhaust-temperature spread trends and alarm settings; check whether spread protection was active; a low-hour unit is not automatically low risk. See [gas-turbine-principles](../concepts/gas-turbine-principles.md#exhaust-and-diagnostics).

### 1.2 GE 7F turbine-wheel cracking (GE TIL 1945)

- **Equipment:** GE 7F heavy-duty rotors (COMBINED CYCLE Journal No. 53, 2Q/2017, p.28-30) [trade-press].
- **Where cracks start:** first- and second-stage cooling slots at the bottom of the dovetails (feed cooling air to stage 1 and 2 buckets); lock-wire tabs (snap ring holding buckets axially); balance-weight groove.
- **Figures:** Advanced Turbine Support found 16 cracks from 0.04 in. to more than 2 in. long growing from first-stage cooling slots of the original design in 7F engines since 2013; in 2017 three units had wheels condemned.
- **Why:** high-nickel disc alloy sensitive to surface imperfections; high stress and temperature favour intergranular cracking; high ambient temperature, humidity and corrosive environments raise risk. Rotors made before 1997 lacked full shot-peen coverage; after 1996 all F-class wheels shipped fully peened. Cooling-slot profile changed three times: original (1995), contoured (2002), enhanced (2005); the original is most crack-prone.
- **Detection and fixes:** remove buckets at HGP or major; clean dovetails (steam or CO2 blasting); eddy-current array probes. Blend, polish and peen cooling slots, confirm with fluorescent penetrant. A cracked lock-wire tab can be blended off in place, but three or more consecutive cracked tabs on a wheel are not OEM-approved for blending: engineering disposition, likely condemned.
- **Lesson quoted:** the issue has been discussed for 20 years, but with staff turnover "no plant manager can ever assume 'everyone knows this'".
- **Trader lessons:** for a used 7F, ask rotor manufacture year, peening status, cooling-slot profile, TIL 1945 inspection results and any condemned or blended wheels. Rotor condition can decide the price of a frame. See [models/ge-heavy-duty](../models/ge-heavy-duty.md).

### 1.3 Frame 5 row-2 bucket liberation and turnkey recovery outage

- **Equipment:** GE MS5001PA (Frame 5), DLN-1, 24.5 MW, cogeneration; about 115,000 fired hours and 1,500 starts since 1997; 12 combustion inspections, 6 HGPs and 3 majors over that period, "typically revealed little beyond normal wear and tear"; CIs at 8,000-hour intervals (CCJ No. 53, 2Q/2017, p.95-99) [trade-press].
- **Event:** on Oct 10, 2016 the unit tripped on high vibration while planning a spring 2017 major. An original row-2 bucket had failed, with heavy downstream damage. Two independent studies found stress corrosion cracking plus fatigue.
- **Response:** repairs combined with the third major into one turnkey outage; contractor staff on site within two days, disassembly within the week; on ratchet Nov 27; synchronised and loaded Dec 1.
- **Scope included:** turbine and generator majors; ninth-stage hook-fit modification; new second-stage buckets, nozzles and shrouds; repaired first-stage parts; rotor shop inspection with anti-rock coating on stage-1 dovetails; low- and high-speed balance; generator stator corona repairs plus flux probe; exciter rebuild; removal of liquid-fuel and trip-oil systems; electric fuel valves; exhaust and gearbox refurbishment; lube tank re-epoxy.
- **Upgrades:** the plant had never burned oil successfully (it burned nozzles and liners), so it went gas-only; removing liquid-fuel parasitic loads added 280 kW; hydraulic SRV/GCV and splitter valves replaced by electric valves; an electronic overspeed trip lets operators verify trip function at 500 rpm "without stressing the unit"; hot-section hardware upgraded for 32k-hour service (oxidation-resistant coatings, hardfaced transition pieces, segmented second-stage nozzles); load-gear area temperature fell from 625 °F to about 400 °F after exhaust-seal repairs. The plant hoped to double the CI interval with a more robust coating, subject to insurer approval.
- **Lessons stated:** keep a full set of spare HGP parts ("two of everything"); a spare second stage saved this outage. Cut an exhaust-plenum access hatch for faster rotor removal. Inspect exhaust duct and expansion joints at every CI. Audit control logic before converting hydraulic to electric valves; use shielded cable.
- **Trader lessons:** a unit with "normal wear" history can still fail from original-design parts; ask which hot-section parts are original, which upgraded, and whether spare HGP sets come with the sale. Interval extensions may need insurer approval.

### 1.4 Aero hot-section findings (LM6000, LMS100, LM2500)

| Engine | Finding | Figures | Fix / bulletin | Source | Label |
|---|---|---|---|---|---|
| LM6000 | HPT stage-1 nozzle trailing-edge burning; HPT stage-2 nozzle oxidation, worse in peakers | about 28,000 h; serviceability limits expanded to 1.2 in² missing material per vane | | GE LM6000 Engine Session deck, 2010, p.24-55, p.103-106 | [OEM-old] |
| LM6000 | LPT stage-1 nozzle platform thermal-fatigue cracking | more common in peaking duty | | same, p.107-108 | [OEM-old] |
| LM6000 | LPT stage-5 blade shank separation (tip-shroud wear and flutter) | about 40,000 h | | same, p.111 | [OEM-old] |
| LM6000 DLE | High NOx/CO after overhaul from premixer wear | new premixers: NOx ≈28 -> ≈15 ppm; CO ≈22 -> <5 ppm; wear limit 0.008 -> 0.004 in | | same, p.80-84 | [OEM-old] |
| LM6000 SAC | Splash/dome plate separated after a combustor overhaul in quick-start peaking duty | within 2,000 h; found at scheduled borescope, no abnormal readings before | | COMBINED CYCLE Journal No. 81, 2025, p.32 | [trade-press] |
| LM6000 | T800-coated fuel nozzles unserviceable (primary-swirler wear and cracking) on a daily-start unit | 21 of 30 nozzles; >25k service hours | | CCJ No. 81, p.32 | [trade-press] |
| LM6000 PC SAC | Stage-3 nozzle airfoil liberated in baseload, high-humidity service with inlet water and water injection | 106,000 h and 1,165 starts | | CCJ No. 81, p.32 | [trade-press] |
| LMS100 | SAC combustor missed its original 25,000-hour life goal: outer/inner liner cracks from thermal fatigue grown by HCF, forcing engine removal | | G14 combustor (SB 133), thicker liners, better cooling | CCJ No. 53, 2Q/2017, p.84 | [trade-press] |
| LMS100 | HPT stage-1 blades mid-span trailing-edge erosion and cracking | | SB 175 blades; SB 174 stage-2 nozzles | CCJ No. 53, p.84 | [trade-press] |
| LM2500+G4 | HPT stage-1 blade trailing-edge oxidation, especially wet SAC units | early maintenance, higher scrap | | CCJ No. 81, p.26 | [trade-press] |
| LM2500 | Power-turbine blade distress from uncompensated combustion at startup (any large fuel-nozzle flow disturbance) | | software monitors each T48 probe and spread during sub-idle and shuts down (PB IND-328) | CCJ No. 81, p.26 | [trade-press] |
| Cyclic duty (LM6000, LMS100) | TBC cracking and spalling; HPT stage 1-2 shroud cracks; tip and trailing-edge erosion; faster wear of variable geometry and skids | | | Allied Power in CCJ No. 81, p.64 | [trade-press] |

- **Trader lessons:** daily-start and peaking engines wear hot sections and nozzles faster than hours suggest; ask duty profile, last combustor and fuel-nozzle work, and bulletin status (G14 combustor, SB 175 blades on LMS100; PB IND-328 on LM2500). See [models/ge-lm6000](../models/ge-lm6000.md), [models/ge-lms100](../models/ge-lms100.md), [models/ge-lm2500-tm2500](../models/ge-lm2500-tm2500.md).

### 1.5 Hot corrosion from ash-bearing fuel

- **Mechanism:** vanadium, sodium and potassium in heavy distillate, crude or residual oil form low-melting salts; V2O5 melts near 675 °C (1,247 °F), dissolves protective oxide scale and causes liquid-phase hot corrosion (engineering reference guide, 11/2026) [general-practice].
- **Field figures:** residual/crude firing needs TIT below 900 °C and blade washing every 100-120 h; ash deposits can derate a unit by up to 15% (NETL Gas Turbine Handbook ch.1.1, c.2006, p.35, p.64) [gov]. Aeros cannot take vanadium-bearing fuel (V < 0.2 ppm; GE Vernova GEA34108, 2024, p.10) [OEM].
- **Trader lessons:** ask for lifetime fuel history; a frame that burned residual or crude oil needs hot-section inspection evidence. See [fuels](../concepts/fuels.md).

---

## 2. Compressor failures

### 2.1 LM6000 HPC stage 3-5 dovetail liberation

- **Mechanism:** VSVs running off schedule plus "edge of contact" (EOC) loading. Dovetail coating wears, an indication starts at the EOC, the dovetail liberates under low- and high-cycle fatigue, then a stall with secondary damage (CCJ No. 53, 2Q/2017, p.79; CCJ No. 81, 2025, p.30, p.32) [trade-press].
- **Fix:** blade material changed from titanium to Inconel 718 with a more generous dovetail; blades under SB 310 carry a 1,500-start limit (text reads "1500-hr start limits", context means starts); coating refresh every 1,500 starts.
- **Case:** stage-3 blades with dovetail-coating wear into the parent metal; most stage 3-5 blades scrapped and the 3-9 spool declared non-repairable.
- **Fleet containment (LMS100 session, 2017):** at first opportunity, then every 2,000 hours or 225 starts, or annually: inspect VSV hardware, check lever arms for off-schedule, torque IGV lever-arm nuts (SB 184), inspect IGV, S1 and S2 inner shrouds and bushings (CCJ No. 53, p.84).

### 2.2 LM6000 VSV bushing wear

- S1/S2 inner-shroud bushing wear in load-following and peaking engines, earliest after 13,000 hours and 1,600 starts; field containment: remove the HPC case, exchange the shroud, apply SB 349 (CCJ No. 81, 2025, p.30) [trade-press]. 2010 depot data: VIGV bushing wear at about 31,000 h (GE LM6000 Engine Session deck, 2010) [OEM-old].
- "If it's smoking, it's rubbing": black carbon around a lever arm signals wear; a badly secured VSV will cause a stall (Allied Power, CCJ No. 81, p.64-65) [trade-press].
- HPC stage-14 leading-edge distress typically appears at the first or second borescope after an overhaul; LM6000 11th-stage check-valve problems turn up at the 4,000- and 8,000-hour borescopes (CCJ No. 81, p.30) [trade-press].

### 2.3 LMS100 booster compressor (LPC) liberations

- Airfoil distress and liberation from impact damage after original carbon-steel vane rings corroded, reducing damping. Fix: SB 147 software plus SB 144 hardware; no liberation from impact damage since SB 144. The same phenomenon is seen on some Frame 7s (CCJ No. 53, 2Q/2017, p.84) [trade-press].
- LMS100 foreign-object damage events were usually found at periodic borescope inspections (CCJ No. 53, p.83).

### 2.4 FT8 compressor and surge

- Inlet icing, airfoil fatigue, stage 8 and 9 blade failures; users recommend strict policies after surge events (FT8 Users Group 2024, CCJ No. 81, 2025, p.86) [trade-press].
- **Trader lessons for section 2:** ask for surge/stall event logs, VSV/IGV inspection records, and SB 310/349 (LM6000) and SB 144/147 (LMS100) status. Surge in the history is a red flag until a post-event inspection is documented.

---

## 3. Bearings, shafts, oil and transport

### 3.1 LM6000 No. 4B bearing ruined in transport

- Deep flaking on the outer race at the 6 and 12 o'clock positions showed the damage happened while the engine was **not running**. Root cause: no air-ride truck for road transport; repeated vertical shocks damaged the bearing (CCJ No. 53, 2Q/2017, p.78) [trade-press].
- **Trader lessons:** require air-ride transport for aero engines and ask for transport records on any engine that has moved. See [deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md), [condition-and-storage](../concepts/condition-and-storage.md).

### 3.2 Other bearing and shaft findings

| Engine | Finding | Figures | Fix | Source | Label |
|---|---|---|---|---|---|
| LM6000 | LPT mid-shaft thread cracks, probably corrosion where nickel plating was depleted | at least 10 shafts | plating removal mandatory at inspection; no repair for cracked threads | CCJ No. 53, 2Q/2017, p.79-80 | [trade-press] |
| LM6000 | #1 and #3 Teflon oil-seal delamination | 5,000-15,000 h | plasma thermal-spray seals (SB 254/256) | GE LM6000 Engine Session deck, 2010 | [OEM-old] |
| LM2500 | Nitride bearings 4B, 5R, 7B events from hard-particle contamination | | SBs 304-306, 309 | CCJ No. 81, 2025, p.26 | [trade-press] |
| LM2500 | Spline wear from inadequate oil-bath level; usually found when the engine will not start after a shutdown | | | CCJ No. 81, p.26 | [trade-press] |
| FT8 | Carbon oil seals and bearings wear, leak and coke; poor lubrication during synchronous condensing (windmilling) caused rotor lock-ups and tie-rod failures | | SSS clutches, supplemental lube, new seals at every hot-section inspection | CCJ No. 81, p.85-86 | [trade-press] |
| Aero fleet | Bearing surface fatigue is a leading cause of unplanned aero engine removals | | | CCJ No. 81, p.88 | [trade-press] |
| Two plants | Oil lost through loose fittings | 350 gal and about 1,200 gal | replace loose Swagelok-type fittings, never retighten; mixed fitting brands may leak | CCJ No. 53, p.83; CCJ No. 81, p.26, p.30 | [trade-press] |

- Oil-debris monitoring: one user with MetalSCAN saw a bearing failure developing and had a replacement engine ready before the unit came out of service (CCJ No. 81, 2025, p.58) [trade-press].

---

## 4. Controls, instruments and auxiliaries

### 4.1 Effingham: drifting exhaust-pressure trip switches

- Two-out-of-three exhaust-duct pressure trip. One trip at 21.9 in. H2O cost 100 MW; another at 23.7 in. cost 147 MW. Switches had drifted down almost 2 in. from their 23.6 in. setpoint only 45 days after calibration. The plant is charged $150 per lost MW. Fix: isolation valves and calibration ports at about $100 per switch so switches can be checked weekly online (CCJ No. 53, 2Q/2017, p.8) [trade-press].

### 4.2 Mark V communication overload

- Heavy command traffic above the recommended 10 commands per second from all sources shut down lube-oil pumps on an F-class unit; GE issued PSIB 20170519A (CCJ No. 53, 2Q/2017, p.101) [trade-press].

### 4.3 Towantic 7HA.01 inlet-bleed-heat flex hoses

- Inlet bleed heat flex hoses failed (TIL-2299). The resulting 15-ft exclusion zone around enclosure doors blocked oil firing; explosion-proof cameras, four per GT compartment, restored dual-fuel capability (CCJ No. 81, 2025, p.68-70) [trade-press].

### 4.4 Mariposa ammonia injection piping

- Ammonia injection needs the AIG at 540 °F and ammonia at 350 °F; preheating cut warm-up from 15 to 5 minutes. Heating the band heater to 800 °F with no flow warped the piping. Ammonia cutoff was moved from breaker-open to fuel-valve closure (CCJ No. 81, 2025, p.56) [trade-press].

### 4.5 Peaker forced outages come from the package and plant

- 23 peaking LMS100s (11/2015-10/2016): the hot SCR caused the most forced-outage incidents (66, mostly at three sites that could not control emissions); the LPC caused the most hours (917 h, about half from VBV trips); incidents split BOP 37%, package 33%, supercore 15% (ORAP data in CCJ No. 53, 2Q/2017, p.80-81) [trade-press]. Arizona Public Service LM6000s: 831 events since 10/2016 caused failed starts or lost generation; top common causes were vibration monitoring, package instrumentation, ammonia system, gas regulating station and power-block gas delivery (CCJ No. 81, 2025, p.38-39) [trade-press].
- **Trader lessons for section 4:** controls, instrumentation and emissions auxiliaries cause real trips and lost MW. Ask for trip logs with causes, control-system version and bulletin status, and calibration records.

---

## 5. Fuel systems

### 5.1 Dual-fuel liquid systems that fail when needed

- Main cause of liquid-fuel failures on dual-fuel units: check valves sticking after long runs on gas. At a refinery with two Frame 6s, only 2 of 50 fuel transfers succeeded in six years with standard check valves; with water-cooled valves the rate was 100% over two years (vendor-linked account, CCJ No. 81, 2025, p.94) [vendor-claim].
- A 7F site skipped monthly verification oil firings (about $60,000 per month for two units) and saved more than $750,000 (CCJ No. 53, 2Q/2017, p.100) [trade-press].

### 5.2 Fuel-gas contamination (REO Cogen)

- Oil carried over from gas compressors fouled the pipeline, causing accelerated nozzle replacement and frequent DLE remapping; hydrolazing and chemical cleaning took CO from 24.8 ppm to 5.8-9 ppm (CCJ No. 81, 2025, p.48) [trade-press].
- **Trader lessons:** "dual fuel" on a sheet is only as good as the last successful transfer. Ask when the unit last ran on liquid and for fuel-gas quality records. See [fuels](../concepts/fuels.md).

---

## 6. Human error in maintenance

- **LMS100 blade installed backwards:** during one outage a variable-geometry blade was installed turned 180 degrees; it came loose and "trashed the engine"; a different team did the next outage well (CCJ No. 53, 2Q/2017, p.82-83) [trade-press].
- **OEM-affiliated provider gaps:** strong on the LMS100 supercore but weak on the frame-derived LPC and lacking LPC tooling (same) [trade-press].
- **Exciter-frame bolts** snapped after over-torquing on reassembly after a generator rotor-out (CCJ No. 81, 2025, p.61-62) [trade-press].
- **Knowledge loss:** 80-90% of experienced GE installation and commissioning field staff from the early-2000s boom have left (CCJ No. 81, p.64) [trade-press].
- **Trader lessons:** ask who did the last overhaul (OEM, authorised service provider, independent), with what QA (hold points, plant checker), and for post-outage vibration and performance data.

---

## 7. Steam side and HRSG

### 7.1 Silverhawk cold-reheat tee: four cracks in "the same weld"

- **Plant:** NV Energy Silverhawk, 2x1 501FD combined cycle, 520 MW summer peak (CCJ No. 53, 2Q/2017, p.92-94) [trade-press].
- **Failures** at the weld where the HP bypass meets the cold-reheat tee: July 2013, Unit A, 55 h lost (first blamed on a shop weld flaw; indication 5 in. on the OD and 24 in. on the ID, plus a second crack); March 2016, Unit A, 8-in. crack, 26 h lost; Sept 2016, Unit A, two cracks of about 10 in., 18 h lost; Jan 2017, Unit B, 18-in. crack, 20 h lost.
- **Root cause found:** eight temporary thermocouples during a start and a 1x1-to-2x1 transition showed the pipe at about 620 °F falling to about 300-360 °F when the bypass valve closed: feedwater was leaking past the attemperator block valve and spraying the pipe. Infrared imaging confirmed a 350-400 °F cold patch. Cracks grew inside-out by thermal fatigue. The alternative theory (condensate backing up from the flash tank) was ruled out with historian data.
- **Fix:** replace block valves; permanent thermocouples alarm when steam falls below saturation; afterwards the bypass ran above 600 °F. A similar problem was found at another NV Energy plant.
- **Lesson:** historian data and cheap temporary instruments can beat assumptions about a "bad weld".

### 7.2 HRSG flow-accelerated corrosion

- FAC is "the No. 1 problem in HRSGs" even though solutions are well known (CCJ No. 53, 2Q/2017, p.3) [trade-press]. A remote-field electromagnetic probe entering through a 203-mm header hole found 60-65% wall loss from FAC near the upper header; a crew can inspect every tube in a header in 3-4 shifts (CCJ No. 81, 2025, p.77) [trade-press].
- GT upgrades and low-load turndown change exhaust flow and temperature, stressing attemperators, superheaters and the cold end (steaming economiser) (CCJ No. 53, p.3). A maintenance manager quoted Bob Seger: "I wish I didn't know now what I didn't know then."

### 7.3 Grain (UK) HRSG stack collapse

- Storm Eunice (2022) folded the stack at the 42-m level, damaging safety-valve nozzles, deforming the LP drum and requiring replacement downcomers; the unit returned to service in August 2023 after shop hydros and inspection-based hydraulic waivers (CCJ No. 81, 2025, p.78-79) [trade-press].

### 7.4 Steam turbine failure mechanisms (EPRI)

Source: EPRI steam turbine-generator research catalog 3002011414, 06/2017 [independent].

| Mechanism | What happened / finding | Page |
|---|---|---|
| Water induction | Water or cold steam enters a hot turbine via connected pipes or drains: warping, rubs, thrust-bearing failures; CC STGs reported significantly bowed rotors from water ingress | p.42, p.234 |
| Overspeed | Main historical cause: stop valves and actuators failing to close fully; better trip logic does not fix poor valve maintenance; mechanical trip tests can cause overspeed by human error | p.128 |
| Rotor burst history | 1974 Gallatin rotor failure started US boresonic programs; near-bore inclusions link by creep and grow by creep-fatigue | p.210 |
| Oil loss | Turbines coasted down with no bearing oil, wrecking bearings, journals and steam path; risk of hydrogen release and fire | p.43 |
| Oil demulsibility | Two CC plants on Group II oil lost demulsibility, each bought about 14,000 gal of new oil, both failed again within six months; 5% Group I oil restored demulsibility in lab tests | p.114-115 |
| Valve stem binding | Magnetite layers (average 119, 246 and 621 µm on three stems) jam stems; 6%/3% hydroxyacetic-formic acid at 200 °F removes about 80% in 5 h | p.134 |
| LP blade corrosion fatigue | Pitting in the phase transition zone grows into fatigue cracks | p.55-56 |
| Casing cracks | Cracks "well in excess of a foot" seldom propagate: driving force near zero at ~0.8 of wall | p.179 |
| Cycling | CC STG sites admitted HRSG, attemperator, generator, control-valve, blade-erosion and bowed-rotor damage after first reporting "minimal" impact | p.233-236 |

- **Trader lessons for section 7:** for used steam-side equipment ask for FAC/tube-thickness surveys, attemperator and bypass-valve records, water-induction protection tests, stop-valve maintenance and overspeed test records, rotor inspection (boresonic/phased-array) and lube-oil analysis. See [cycles-and-steam-side](../concepts/cycles-and-steam-side.md).

---

## 8. Generator failure mechanisms (summary; canonical in electrical files)

- **Torsional interaction (Port Washington Unit 1, 1998):** cracks in the turbine-end 18Mn-18Cr retaining ring; metallurgy showed fretting fatigue at 45 degrees, not the intergranular SCC typical of 18Mn-5Cr rings; root cause sub-synchronous torsional interaction with a nearby steel mill; a similar ring failure occurred at Comanche Unit 2 (EPRI catalog, 06/2017, p.231) [independent].
- **Retaining-ring statistics:** 18Mn-5Cr rings (used until the mid-1980s) are susceptible to SCC with moisture; for 18Mn-18Cr rings about 10% had some damage, nearly half of it arcing, SCC about 0.5% and only in halogen or sulfur environments (EPRI, p.96-97, p.217) [independent].
- **Stator core (Deely #1, San Antonio):** core tightness fell from more than 90% of original in 1992 to 80% of wedges loose and 45% tightness in 1998; after a rewedge many lamination shorts developed and the stator was retired in 2001 (EPRI, p.87-89) [independent].
- **Abnormal events:** the industry sees inadvertent energisation from standstill about every two years and core overfluxing needing partial lamination replacement about every three years (EPRI, p.41, p.223, p.228) [independent].
- **Out-of-phase synchronising:** a few degrees is harmless; at 120 degrees maximum torque can slip couplings; at 180 degrees maximum winding forces "almost certainly" destroy the stator (CCJ No. 53, 2Q/2017, p.41) [trade-press].
- **Cycling and peakers:** a 7EA needed a rewind at about 2,000 starts, under 15,000 hours and about 30 years (CCJ No. 81, 2025, p.61-62) [trade-press].
- Canonical detail: [generators-switchgear-gsu](../concepts/generators-switchgear-gsu.md).

---

## Lessons for a trader (summary table)

| Case | What to ask for |
|---|---|
| 800-hour failure | EGT spread trends and protection settings |
| 7F wheels | Rotor build year, peening, slot profile, TIL 1945 results |
| Frame 5 bucket | Original vs upgraded HGP parts; spare HGP set; bulletin status |
| LM6000/LMS100 hot section | Duty profile, combustor and nozzle history, SB status |
| HPC dovetails, VSVs | Starts count vs 1,500-start limits; VSV inspections; surge logs |
| No. 4B bearing | Transport method (air-ride) and storage records |
| Trip switches, Mark V, SCR | Trip log with causes; controls version; calibration records |
| Dual fuel | Date of last successful liquid-fuel transfer |
| Blade installed backwards | Who did the last overhaul, QA, post-outage data |
| Silverhawk, FAC, Grain | Steam-side inspection reports, attemperator/valve history, structural inspections |
| Steam turbine (EPRI) | Water-induction and overspeed test records, rotor NDE, oil analysis |
| Generator | Synchronising/trip history, ring material, core and wedge test results |

## Sources

- COMBINED CYCLE Journal No. 53, "2018 Outage Handbook", 2Q/2017 (PSI Media).
- COMBINED CYCLE Journal No. 81, aeroderivative O&M focus, 2025 (PSI Media), reporting 2024 user-group meetings (WTUI 33, EHF 2024, ABHUG 2024, FT8 Users Group 2024).
- EPRI, Descriptions of Past Research: Steam Turbines-Generators and Auxiliary Systems, product 3002011414, 06/2017.
- GE, LM6000 Engine Session customer deck, 2010.
- NETL/DOE Gas Turbine Handbook ch.1.1 (Soares), c.2006.
- GE Vernova, Fuel Flexibility of Aeroderivative Gas Turbines white paper GEA34108, 2024.
- Engineering reference guide on GT thermodynamic cycles and AC power generation (educational, supplied 11/2026; not fact-checked; the 800-hour case names no plant or date).
