---
id: checklists/documents-to-request
title: Documents to request from a seller (used gas turbines and gensets)
type: checklist
covers: [document request list, nameplate photos, serial numbers, title chain, lien search, certificate of origin, counters, maintenance history, borescope reports, shop visit reports, bulletin compliance, LLP sheet, operating logs, trip history, factory test, preservation log, spares list, LTSA CSA, generator test records, genset records]
as_of: 2026-11
related: [concepts/records-and-inspections, concepts/maintenance-and-life, concepts/condition-and-storage, concepts/deal-mechanics-and-risk, checklists/site-inspection, checklists/red-flags-and-scams, checklists/offer-screening, checklists/seller-question-bank]
---

# Documents to request

Use: send one precise list, in one message, early. A serious seller answers within days; a chain that cannot usually goes quiet, which is also an answer. Mark each item green (received and consistent), amber (partial) or red (refused or inconsistent). Verify documents with the issuer, not the seller. Basis: GE GER-3620P (03/2021) [OEM], CCJ "Due diligence gotchas" (~2016–2019) [trade-press], Turbomachinery Magazine (05/2017) [trade-press], aviation LLP practice, assembled in course research note H4 §5 [course-synthesis].

## A. Identity and ownership

1. ☐ **Nameplate photos and serial numbers** of gas turbine (engine), generator, gearbox (if any) and package, dated.
   Why: engines move between packages; serials are the checkable facts. No serials, stop. → [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md#title-and-the-ownership-chain)
2. ☐ **Engine serial vs package documents vs air permit** (if installed).
   Why: a lease, pool or partial-life engine may be in the package; some permits name engine serials (Orange Grove needed regulator approval to run an identical loaner for up to 120 days, CEC petition 08/2021 [permit]). → [concepts/maintenance-and-life](../concepts/maintenance-and-life.md#lease-pool-and-partial-life-engines)
3. ☐ **Owner's name and a signed mandate** linking each broker to the owner.
   Why: daisy chains add margin and remove accountability. → [deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md#broker-chains)
4. ☐ **Proof of title**: original OEM sale contract or invoice, then every bill of sale to the seller, dated.
   Why: a turbine has no title certificate; a gap needs an answer.
5. ☐ **UCC lien search** (US) in the seller's state of incorporation, plus seller's written lien-free warranty.
   Why: blanket liens cover all company assets; a search finds most liens, not all.
6. ☐ **Certificates of origin** for engine, generator and package; where each was packaged.
   Why: components can come from different countries; buyers excluding Chinese-made equipment need it on paper.
7. ☐ **Customs history and export paperwork** for any border crossing; names of all parties for sanctions screening.
   Why: export-control and sanctions exposure; refusal to name the end user is a warning sign.

## B. Counters (since new and since each CI, HGP/hot section and major)

8. ☐ **Fired hours** (not just operating hours) and which serial they belong to.
   Why: only fired hours wear hot parts; package hours can differ sharply from engine hours (one Solar Taurus 65 listing: 80,200 package h vs 2,700 engine h [broker]). → [maintenance-and-life](../concepts/maintenance-and-life.md#which-hours-the-counter-ledger)
9. ☐ **Fired starts and fast starts.**
   Why: starts wear hot parts by fatigue; inspection falls due on whichever clock runs out first.
10. ☐ **Trips by load band** (FSNL, part load, 80–100%, peak).
    Why: a full-load trip on a GE frame uses about 8 starts of hot-section life, a peak-load trip 10 (GER-3620P, 2021 [OEM]); an LM6000 trip costs the HPT stage-2 disk 2.67 cycles (GEK 105059, ~2007 [OEM-old]).
11. ☐ **Hours by fuel** (gas vs liquid), **peak-fire hours**, **water/steam/SPRINT injection hours**, load steps ≥ 20%.
    Why: distillate counts 1.5× on GE frames; LM intervals are halved on diesel; peak firing +100 °F ≈ ×6 on B/E frames. → [data/maintenance-intervals](../data/maintenance-intervals.md#maintenance-factors-ge-frames)
12. ☐ **Raw counters plus the OEM's EOH rules** for Siemens/ex-Alstom units.
    Why: each OEM counts equivalent hours differently.
13. ☐ **Controller export or screen photos** of counters (e.g. GE Mark V/VI), dated.
    Why: the controller's count usually beats the seller's sheet. → [concepts/condition-and-storage](../concepts/condition-and-storage.md#look-inside-and-read-the-controller)

## C. Maintenance file

14. ☐ **Inspection history**: every CI, HGP, major (or hot section, overhaul) with date, counters, workscope, parts replaced, repair vendor, OEM vs non-OEM parts and repairs.
    Why: "documented" means this file; GE warns non-approved parts and repairs "may represent a significant risk" and warranties depend on approved practices (GER-3620P p.4 [OEM]). → [concepts/records-and-inspections](../concepts/records-and-inspections.md#what-a-complete-file-contains)
15. ☐ **Borescope reports and videos**, latest and historical, with date, engine serial and inspector name.
    Why: the single most useful condition document; a summary without video and a name is weak.
16. ☐ **Shop visit reports**: depot name and ASP level, serials in and out, parts replaced / repaired / re-used, test results.
    Why: "as removed" = no workscope = unknown condition.
17. ☐ **Bulletin compliance list**: every SB/PB/TIL (and Siemens/Omterra, Solar equivalents) with category, status and date done.
    Why: open items, especially Alerts, are bills the next owner pays. → [records-and-inspections](../concepts/records-and-inspections.md#bulletins-the-makers-to-do-list)
18. ☐ **Hardware revisions and rotor build date** (frames), e.g. 7F wheel cooling-slot design (1995 original, 2002 contoured, 2005 enhanced).
    Why: known fleet problems may or may not have been dealt with.
19. ☐ **Rotor life status** (frames): fired starts and factored hours on the rotor vs OEM limit (GE B/E/F baseline 5,000 fired starts [OEM]); any rotor life assessment.
20. ☐ **Trip and event history** with the follow-up inspection for each severe event (trip, high vibration, high exhaust spread, surge), plus major modifications, failures and repairs over the machine's life.
    Why: GE recommends a borescope after each severe event (GER-3620P p.29 [OEM]).
21. ☐ **Operating logs and trends**: load vs exhaust temperature, vibration, fuel flow and pressure, bearing metal temperatures, lube oil pressure, exhaust temperatures and spread, start time, coast-down time.
    Why: GE's minimum running-inspection list; deviations show damage or drift.

## D. Aeroderivative specifics

22. ☐ **Engine and module serial numbers**; is the engine original, exchanged, leased or partial-life?
23. ☐ **Life-limited parts (LLP) sheet**: each disk and shaft with part number, serial, CSN, cycle limit, remaining cycles; back-to-birth records where they exist.
    Why: a part at its limit is scrapped however good it looks (LM6000 PC HPT stage-2 disk 6,200 cycles [OEM-old]). Sensible request, not an industrial standard. → [data/maintenance-intervals](../data/maintenance-intervals.md#lm6000-pc-life-limited-parts)
24. ☐ **Last depot shop visit report** and the OEM's or depot's statement of when the next shop visit is due.

## E. Condition and storage

25. ☐ **Preservation log** (idle, new or unused units): location (indoor/outdoor), method, dated humidity readings, desiccant/nitrogen checks, heater checks, rotor-turning records, OEM storage procedure followed?
    Why: storage is condition; without it budget for opening inspections and possible OEM re-certification. → [condition-and-storage](../concepts/condition-and-storage.md#good-storage-and-its-log)
26. ☐ **Oil analysis history** (water, acid, metals) and oil-debris monitor history if fitted.
27. ☐ **Vibration and bearing-temperature trends.**
28. ☐ **Inlet filter class, change dates, compressor wash records.**
29. ☐ **Transport history** (air-ride for aero engines) and current packaging/preservation rating.
30. ☐ **Recent dated photos**: all four sides, filter house, controller screens with counters, generator terminal box, crates of loose parts.

## F. Generator and electrical

31. ☐ **Generator records**: capability curve, test curves, insulation resistance and polarization index history, rewind history, inspection reports (level and date), heater operation while idle.
    Why: starts and idle moisture age windings. → [condition-and-storage](../concepts/condition-and-storage.md#generator-and-electrics)
32. ☐ **Switchgear and transformer** insulation tests and records; synchronizing, trip and fault history.

## G. Performance

33. ☐ **Original factory or commissioning performance test** and the current performance trend.
    Why: GE Schenectady units had to test within one sigma of historical data before shipment (CCJ 2025 [trade-press]); compare now vs then.
34. ☐ **Rating sheet** with its basis and edition (ISO/site, gross/net, frequency). → [concepts/ratings-and-performance](../concepts/ratings-and-performance.md)

## H. Commercial and contracts

35. ☐ **Scope, exclusions and spares lists**, line by line.
    Why: neither the OEM's nor either party's list is automatically right (TM 05/2017 [trade-press]). → [concepts/packages-and-scope](../concepts/packages-and-scope.md)
36. ☐ **Manuals, as-built drawings, control software and licences.**
37. ☐ **LTSA/CSA** (if any): starts allowance, overage charges, transfer terms.
    Why: an inherited agreement written for base load can make a peaker expensive (CCJ "Due diligence gotchas" [trade-press]).
38. ☐ **Remaining OEM warranty** and OEM confirmation of transferability.
39. ☐ **Price basis**: scope, delivery point, date; written permission for inspection and a witnessed run test.
40. ☐ **Slot offers**: the OEM contract clause on assignment.

## I. Reciprocating gensets

41. ☐ Running hours, starts, oil-analysis history, top-end and overhaul records, fuel gas type (pipeline vs landfill/biogas), service agreement.
    Why: recip wear depends on hours, starts, loading, fuel and oil/water quality; landfill or digester gas shortens intervals. No public 34SG/Bergen overhaul schedule exists, so the engine's own records and service agreement are the evidence. → [concepts/maintenance-and-life](../concepts/maintenance-and-life.md#reciprocating-engines-gensets)

## J. People

42. ☐ **Contacts of the outside experts** the owner relied on (service firm, inspector) for interview.
    Why: records alone may not tell the story (CCJ "Due diligence gotchas" [trade-press]).
