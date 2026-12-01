---
id: checklists/site-inspection
title: Site inspection checklist (used gas turbine or genset)
type: checklist
covers: [pre-visit verification, nameplates, walkdown, enclosure, filter house, preservation evidence, borescope, controller counters, alarm and trip logs, oil sample, vibration, run test, inlet and compressor, generator checks, switchgear and transformer, liquid fuel system, emissions kit, transport and logistics, photo list, traffic-light inspection report]
as_of: 2026-11
related: [concepts/condition-and-storage, concepts/records-and-inspections, concepts/maintenance-and-life, concepts/deal-mechanics-and-risk, checklists/documents-to-request, checklists/red-flags-and-scams]
---

# Site inspection checklist

Use: a starting list, not an OEM procedure — built from GE GER-3620P standby/running inspection content (03/2021) [OEM], Turbomachinery Magazine's testing framework (05/2017) [trade-press] and FBI/FTC fraud advice [gov], assembled in course research note H4 §6 [course-synthesis]. Do steps 1–3 before travel. Use a named, independent or OEM inspector the buyer will accept. Record every finding with a dated photo. End with a traffic-light report.

## Before travel

1. ☐ **Confirm the unit exists and who controls it**: call the owner's site office on a number you found yourself, not the broker's.
   Why: scammers impersonate real dealers (FTC alert, 09/2026 [gov]). → [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md)
2. ☐ **Get written access** for your inspector, the owner's site staff present, and permission for borescope, oil sample, controller download and (if possible) a witnessed run test.
   Why: a seller who refuses an inspection is giving you the answer. If only the broker can show the machine, ask why.
3. ☐ **Agree the run-test method and pass marks in writing** before the visit (parameters, corrections, tolerances, witness).
   Why: a test designed after the fact proves nothing (GER-3620P p.29 [OEM]; TM 05/2017 [trade-press]). → [deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md#how-a-performance-test-works)
4. ☐ **Have the documents in hand** (serial list, counters, maintenance file, preservation log) to check against on site. → [checklists/documents-to-request](documents-to-request.md)

## Identity

5. ☐ **Photograph every nameplate** (engine, generator, gearbox, package) and match serials to the documents.
   Why: serials that don't match nameplates, and plate tampering, are fraud signs (course research note H4 §8.3 [course-synthesis]).
6. ☐ **Check the engine serial in the package** against package documents and any permit.
   Why: lease, pool or partial-life engines move between packages. → [concepts/maintenance-and-life](../concepts/maintenance-and-life.md#lease-pool-and-partial-life-engines)

## Walkdown (filter house, enclosure, generator, exhaust stack, skids)

7. ☐ **Filter house**: torn or stained elements, water stains, filter class.
8. ☐ **Enclosure and package**: corrosion, roof leaks, water ingress, open or unsealed ports.
9. ☐ **Missing parts / cannibalisation**: compare with the scope list.
   Why: stored units are sometimes stripped to keep other machines running. → [concepts/condition-and-storage](../concepts/condition-and-storage.md#the-walkdown)
10. ☐ **Preservation evidence**: dehumidifier running, humidity card colour (blue = dry), heaters on, pressure on nitrogen gauges, logs on site.
    Why: storage is condition; corrosion speeds sharply above about 60% RH; practice is ≤ 40% (PE 06/2018; CCJ ~2008 [trade-press]).
11. ☐ **Auxiliaries and package instrumentation**: vibration monitoring, instruments, gas regulating station, ammonia system, lube and fuel skids.
    Why: for peakers most forced outages come from package and BOP (23 LMS100 peakers: BOP 37%, package 33% of incidents, ORAP via CCJ 2017 [trade-press]).
12. ☐ **Exhaust stack, ducts and expansion joints.**
    Why: the Frame 5 plant now inspects exhaust duct and expansion joints at every CI (CCJ 2017 [trade-press]).

## Look inside

13. ☐ **Fresh borescope** by an independent or OEM inspector, compressor and hot section, with video tied to the engine serial.
    Why: an old report on an idle unit says little about today; a camera sees surfaces only (sub-surface cracks need shop NDT). → [concepts/records-and-inspections](../concepts/records-and-inspections.md#the-borescope-report)
14. ☐ **Aim the borescope** at known fleet issues for the model (e.g. LM6000 HPC stage 3–5 dovetails, VSV bushings, combustor dome; 7F wheel slots at HGP/major).
    → [records-and-inspections](../concepts/records-and-inspections.md#known-field-issues-by-model-from-user-groups-and-depot-findings)
15. ☐ **Inlet and compressor**: erosion (particles > 5 µm, repair only) vs fouling (< 1 µm, washable); salt deposits on coastal units (salt < 5 µm passes poor filters) (CCJ 2017 [trade-press]).

## Controller and records on site

16. ☐ **Pull counters** from the control system (e.g. GE Mark V/VI): fired hours, fired starts, trips. Photograph the screens with a date.
    Why: compare with the seller's sheet; the controller usually wins.
17. ☐ **Pull alarm and trip logs**: high vibration, high exhaust spread, surge.
    Why: they point to history worth asking about; each severe event should have a follow-up borescope (GER-3620P p.29 [OEM]).
18. ☐ **Check control-system condition and obsolescence** (legacy controls, communication load).
    Why: Mark V command traffic above 10 commands per second shut down lube-oil pumps on an F-class unit (GE PSIB 20170519A, CCJ 2017 [trade-press]).

## Tests

19. ☐ **Lube oil sample** to a lab: water, acid, metals.
    Why: oil absorbs water in storage and turns acidic (Pratt & Whitney 04/2020 [OEM]).
20. ☐ **Vibration and bearing-temperature trends** (not just today's reading); oil-debris monitor history if fitted.
21. ☐ **Run test** if it can run: exhaust temperature vs load, exhaust temperature spread, vibration, bearing temperatures, lube oil pressure, fuel flow and pressure, start time, coast-down time; buyer witnesses.
    Why: GE's minimum running-inspection list (GER-3620P p.29 [OEM]); a wide spread can point to combustor trouble.
22. ☐ **Liquid-fuel transfer test** (dual-fuel units the buyer needs on liquid).
    Why: check valves stick after long runs on gas (CCJ 2025 [trade-press]). → [condition-and-storage](../concepts/condition-and-storage.md#liquid-fuel-system-readiness-dual-fuel-units)

## Generator, switchgear, transformer

23. ☐ **Skilled visual inspection** of the generator (end windings), a shift or more.
    Why: best single assessment tool (Maughan, CCJ 2017 [trade-press]).
24. ☐ **Insulation resistance and polarization index** (megger, resistance over ten minutes) and their history; hipot only on the buyer specialist's call.
25. ☐ **Heaters ran while idle; no water ingress; terminal box condition.**
26. ☐ **Switchgear and transformer**: insulation tests and records; breaker type and rating (e.g. under-rated original 7EA Magne-Blast/PACS breakers).
    → [concepts/condition-and-storage](../concepts/condition-and-storage.md#generator-and-electrics)

## Emissions kit

27. ☐ **SCR and CO catalyst**: present, age, hours, test results; ammonia system, injection grid, piping and heaters (warping from heating with no flow).
    Why: catalyst life 1,000–40,000 h depending on operation (CCJ 2025 [trade-press]).

## Logistics

28. ☐ **Rigging access, crane reach, weights and dimensions, road permits, bridges, route to port, port crane.**
    Why: a TM2500 rides on trailers almost 28 m long (27.9 m package [OEM]); an SGT-800 single lift weighs about 305 t [OEM-old]. A machine that can't get out of the building isn't worth its catalog price. → [condition-and-storage](../concepts/condition-and-storage.md#logistics-reality)
29. ☐ **Transport method** for aero engines (air-ride truck) and shipping preservation rating.

## Photo list (if you cannot go, brief someone with this)

30. ☐ Nameplates × 3 (engine, generator, package) · all four sides · filter house · control screen with counters · generator terminal box · crates and loose parts — all date-stamped [general-practice].

## Report

31. ☐ **Inspection report** with a traffic light (green / amber / red) per area: identity, package and preservation, internal condition (borescope), controller/records match, tests, generator/electrical, logistics.
    Why: the document the buyer's engineers read first [course-synthesis].
