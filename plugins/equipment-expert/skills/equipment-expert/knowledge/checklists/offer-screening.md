---
id: checklists/offer-screening
title: Offer-screening checklist (end to end)
type: checklist
covers: [screen an offer, broker sheet, offer sheet fields, five-minute screen, traffic light, seller chain, identity, serial numbers, rating basis, frequency gate, combustor gate, electrical scope gate, hours and starts, maintenance records, preservation, emissions fit, fuel, site fit, commercial terms, price view, red flags, walk-away]
as_of: 2026-11
related: [checklists/seller-question-bank, checklists/documents-to-request, checklists/site-inspection, checklists/red-flags-and-scams, concepts/value-and-pricing, cases/transactions-and-offers, data/prices, data/lead-times]
---

# Offer-screening checklist

## How to use

- Work top to bottom; the order follows the capstone screen: **who is selling → what it is → will it fit → what condition → what it's worth → what to ask**.
- Mark each item **green** (answered and fine), **amber** (missing or needs numbers) or **red** (fails).
- **Two reds in sections 1–3 → do not take the offer to a buyer yet.** Send the seller one precise list of what's missing, not "send more info" (question list: [checklists/seller-question-bank](seller-question-bank.md)).
- **Gates first, price last.** Frequency, combustor/emissions and electrical scope can each make an offer useless to a particular buyer; check them before spending time on price.
- Replace adjectives with facts: "low hours", "excellent condition", "ready to ship" are worth nothing until they come with serial numbers, counters, reports and a date.
- Any item in section 12 is a reason to stop or walk away.
- Worked examples: [cases/transactions-and-offers](../cases/transactions-and-offers.md#typical-first-offer-the-five-minute-screen) (five-minute screen) and [the capstone](../cases/transactions-and-offers.md#the-capstone-offer-worked-end-to-end).

Header to fill: Offer · Date received · Buyer (and its duty: backup / bridge / prime / peaker / base load) · Source / broker · Screened by.

## 0. Place it (two minutes)

| # | Check | Why it matters | See |
|---|---|---|---|
| 0.1 | Family placed: aeroderivative, industrial, heavy-duty frame or reciprocating engine | Family drives buyer, price, permits, spares, maintenance style and lead time | [concepts/market-2024-2026](../concepts/market-2024-2026.md#placing-an-offer-on-the-market-map), [concepts/technology-selection](../concepts/technology-selection.md) |
| 0.2 | MW band and buyer match: data centers mostly want 20–60 MW blocks that start fast and arrive soon; utilities/IPPs buying 400 MW+ look at H-class frames and combined cycle | Tells you who might buy it and which questions come next | [concepts/data-center-power](../concepts/data-center-power.md) |
| 0.3 | Three fields confirmed before anything else: exact model and variant, frequency, rating basis | Most offer errors sit in these three | below |

## 1. Identity and seller chain

| # | Check | Why it matters | See |
|---|---|---|---|
| 1.1 | Owner named, with a signed mandate linking each broker to the owner | Daisy chains add margin at each layer and remove accountability; often nobody in the chain can deliver. Know who controls the machine before anything else | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 1.2 | Owner confirmed on a phone number you found yourself, not one from the email | Scammers impersonate real dealers with fake websites and paperwork (FTC, 09/2026) | [checklists/red-flags-and-scams](red-flags-and-scams.md) |
| 1.3 | Exact location: country, site, installed / crated / in storage; when it last ran | A real seller can say where it is. "Confidential until proof of funds" is a warning sign, not a negotiating style | [checklists/site-inspection](site-inspection.md) |
| 1.4 | Maker, model, exact variant and year built | "LM6000, about 50 MW" can mean units worth very different money (PC vs PD vs PF vs PF+) | [models/ge-lm6000](../models/ge-lm6000.md) |
| 1.5 | Serial numbers for engine, generator and package, with nameplate photos | A package has at least three nameplates. Engines move between packages; serials are the checkable facts. No serials, stop | [concepts/records-and-inspections](../concepts/records-and-inspections.md) |
| 1.6 | Engine serial matches the package documents and any permit | A loaner or lease engine may be in the package. Orange Grove's permit names engine serials 191-617 and 191-638, and even a like-for-like loaner needed a permit amendment | [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md) (Orange Grove) |
| 1.7 | If offered from a known plant: permit filings checked for build year, serials and duty | Permits are free intelligence (e.g. La Luz Unit 1 S/N 191-770, built 2013, installed 10/2015) | [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md) |
| 1.8 | Title chain: original OEM sale and every bill of sale since | A turbine has no title certificate; a gap in the chain needs an answer | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 1.9 | Lien search in the seller's home state (US) | A lender may hold a blanket lien over all of a company's assets | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 1.10 | Certificate of origin for engine, generator and package | Components can come from different places; buyers that exclude Chinese-made equipment need it on paper. Confirm where each unit was packaged | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 1.11 | All parties (sellers, brokers, end user) screened against sanctions lists | A party that won't name the end user is a warning sign in itself | [checklists/red-flags-and-scams](red-flags-and-scams.md) |

## 2. Model, variant and rating basis

| # | Check | Why it matters | See |
|---|---|---|---|
| 2.1 | Variant decoded (e.g. LM6000 PC/PD/PF/PF+; SGT-800 rating; Titan 130 15 vs 16.5 MW; TM2500 "Gen 8" = fleet shorthand) | One model name covers several ratings and combustors | [data/model-ratings](../data/model-ratings.md) |
| 2.2 | Rating stated with its basis: ISO or site, gross or net, measured where, with or without inlet/exhaust losses, SPRINT on or off | A MW figure without its basis isn't a fact yet. GE Vernova lists LM6000 PF DLE at about 45.4/45.3 MW net ISO (50/60 Hz) incl. losses; Baker Hughes lists PF at 43.3 MWe ISO without losses. Siemens simple-cycle ratings are gross; GE aero package ratings are net | [concepts/ratings-and-performance](../concepts/ratings-and-performance.md) |
| 2.3 | Electrical (generator-terminal) MW, not shaft or compressor-drive MW | Titan 350: 38 MW genset vs 39 MW shaft. SGT-700: 35.2 vs 36.2 MW | [models/solar-turbines](../models/solar-turbines.md), [models/siemens-industrial](../models/siemens-industrial.md) |
| 2.4 | Datasheet edition year noted | Ratings and bases change between editions (e.g. Siemens 2019 net vs 2025 gross) | [models/siemens-industrial](../models/siemens-industrial.md) |
| 2.5 | Name lineage and rebrands checked (OGT-xxx = SGT-xxx, Omterra 2026; ABB GT10 → Alstom → SGT-600; P&W aero → Mitsubishi) | Same machine can appear under several names | [concepts/technology-selection](../concepts/technology-selection.md) |
| 2.6 | Simple-cycle or combined-cycle figure? | The same engine's SC and CC efficiency can differ by about 14 points | [concepts/cycles-and-steam-side](../concepts/cycles-and-steam-side.md) |
| 2.7 | Generator build vs mechanical-drive build | Many used two-shaft units come from compressor drive and need a gearbox, generator and controls to convert | [models/solar-turbines](../models/solar-turbines.md) |
| 2.8 | Recip engines: cylinder count, version, 60 Hz rating at terminals, tolerance | Engine ratings carry about a 5% tolerance; some models lose output at 60 Hz (J920 about −10%) | [models/reciprocating-engines](../models/reciprocating-engines.md) |

## 3. Gates: frequency, combustor and electrical scope

| # | Check | Why it matters | See |
|---|---|---|---|
| 3.1 | Frequency: 50 or 60 Hz, generator rpm, and how the turbine reaches it | A gate, not a detail. US, Canadian and Mexican buyers need 60 Hz. A 50 Hz direct-drive frame can't practically serve a 60 Hz grid | [concepts/frequency-conversion](../concepts/frequency-conversion.md) |
| 3.2 | Drive train: direct drive, gearbox or free power turbine | LM6000 PC/PD/PF drive the generator directly at 3,600 rpm (60 Hz, no gearbox); PF+ runs 3,930 rpm and needs a gearbox; SGT-800 (6,608 rpm) and Solar gensets (1,500 rpm 50 Hz / 1,800 rpm 60 Hz) are geared. PG, PH and PF+ need a gearbox at either frequency | [concepts/electrical-basics](../concepts/electrical-basics.md) |
| 3.3 | If 50 Hz: OEM confirms the conversion path in writing, plus a 60 Hz rating sheet | "Dual frequency" means two ratings. No public source gives reliable conversion costs: "adds cost and time, varies by unit" | [concepts/frequency-conversion](../concepts/frequency-conversion.md) |
| 3.4 | Combustor: SAC/water injection or DLE, and which DLE generation | The combustor sets the starting emissions. Older SGT-600 DLE <25 ppm vs current 3rd-gen ≤9 ppm | [concepts/emissions](../concepts/emissions.md) |
| 3.5 | Guaranteed NOx and CO (ppm at 15% O₂) on gas, and on liquid if dual fuel | Water injection about 25 ppm on gas, 42 on liquid; DLE 9–25 ppm. TM2500: NOx 25 ppm both versions, CO 57 ppm SAC vs 25 DLE. LM6000 PF 15 ppm vs PF+ 25 ppm | [concepts/emissions](../concepts/emissions.md) |
| 3.6 | SCR and CO catalyst: included, condition, and do they travel with the unit | Recent permits land at 2–2.5 ppm NOx, which needs an SCR; gas engines generally need one in the US. EIA's reference aero plant assumes DLE + SCR + CO catalyst (01/2024) | [data/emission-limits](../data/emission-limits.md) |
| 3.7 | Electrical scope listed line by line: generator, generator breaker, switchgear, GSU, auxiliary transformer — or "by others"? | "Complete" means nothing until you've seen the list. Switchgear ≈44 weeks and GSU ≈144 weeks (Wood Mackenzie, Q2 2025); a missing GSU can sink a delivery date | [concepts/generators-switchgear-gsu](../concepts/generators-switchgear-gsu.md), [data/lead-times](../data/lead-times.md#4-electrical-equipment) |

## 4. Hours, starts and remaining life

| # | Check | Why it matters | See |
|---|---|---|---|
| 4.1 | Fired hours and fired starts, since new and since last major shop visit | "Low hours" alone tells you very little; hours and starts wear parts differently | [concepts/maintenance-and-life](../concepts/maintenance-and-life.md) |
| 4.2 | Hours belong to which serial number (engine vs package) | One Solar Taurus 65 package showed 80,200 hours, its engine 2,700 | [cases/transactions-and-offers](../cases/transactions-and-offers.md#listings-and-offer-patterns) |
| 4.3 | Trips by load band | A full-load trip on a GE frame uses about eight starts of hot-section life; on an LM6000 HPT stage-2 disk one trip counts as 2.67 cycles (2010 GE document) | [concepts/maintenance-and-life](../concepts/maintenance-and-life.md) |
| 4.4 | Hours by fuel (gas vs liquid) and peak-fire hours | Diesel halves LM intervals and counts 1.5× on GE frames | [concepts/fuels](../concepts/fuels.md) |
| 4.5 | SPRINT / water-injection hours | SPRINT water can erode front (stage-0) compressor blades (seen around 55,000 h) | [models/ge-lm6000](../models/ge-lm6000.md) |
| 4.6 | Position on the maintenance track: hours/starts to next hot section, HGP or major | The distance to the next big shop visit is a big part of price (LM6000 hot section ~25,000–30,000 h, €1.3–2.2M; major ~50,000–60,000 h, €3.5–4.5M; VBR 01/2025) | [concepts/value-and-pricing](../concepts/value-and-pricing.md#remaining-life-adjustment) |
| 4.7 | Life-limited parts sheet (aero): each disk and shaft, cycles used, limit, remaining | A part at its limit is scrapped however good it looks | [concepts/maintenance-and-life](../concepts/maintenance-and-life.md) |
| 4.8 | Rotor life (frame): fired starts and hours vs OEM rotor limit | GE's baseline rotor inspection for B, E and F class is at 5,000 fired starts | [data/maintenance-intervals](../data/maintenance-intervals.md) |
| 4.9 | "New / unused / zero-hour / refurbished" translated into counters and who did the work | No law or standard defines these words for used turbines | [concepts/maintenance-and-life](../concepts/maintenance-and-life.md) |
| 4.10 | Duty pattern known (peaker, base load, cycling) and matched to the buyer | A data center burns hours; a peaker burns starts. Permits allow far more than actual use (Mariposa 5,200 h permitted vs ~600 h actual peaker use) | [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md) |

## 5. Maintenance records and inspections

| # | Check | Why it matters | See |
|---|---|---|---|
| 5.1 | Full inspection history with dates and counters (CI, HGP, major; or hot section and overhaul) | "Documented" means this file. Buyers' engineers ask for it on day one | [checklists/documents-to-request](documents-to-request.md) |
| 5.2 | Latest borescope report: date, engine serial, named inspector, video | A summary without video and a name is weak evidence; a camera sees surfaces only | [concepts/records-and-inspections](../concepts/records-and-inspections.md) |
| 5.3 | Shop visit reports: depot name and level, parts replaced / repaired / re-used | An engine sold "as removed" has no workscope: treat as unknown condition | [concepts/records-and-inspections](../concepts/records-and-inspections.md) |
| 5.4 | OEM-approved parts and repairs | Non-approved parts can be a real risk and can affect warranties | [concepts/records-and-inspections](../concepts/records-and-inspections.md) |
| 5.5 | Service bulletin / TIL compliance list with status and dates | Open items, especially Alerts, are bills the next owner pays | [concepts/records-and-inspections](../concepts/records-and-inspections.md) |
| 5.6 | Hardware revisions (e.g. 7F wheel slot design) and rotor build date | Known problems may or may not have been dealt with | [models/ge-heavy-duty](../models/ge-heavy-duty.md) |
| 5.7 | Timeline check: no long empty stretches; borescope after every severe event | Every gap becomes a written question for the seller | [concepts/records-and-inspections](../concepts/records-and-inspections.md) |
| 5.8 | Seller counters match the controller's own logs | If the controller says more hours, the controller usually wins | [checklists/site-inspection](site-inspection.md) |
| 5.9 | Who supports the unit after sale; any service agreement and whether it transfers | Orphan models (e.g. LM5000 as a complete unit) are worth far less. A base-load LTSA can make a peaker expensive | [concepts/value-and-pricing](../concepts/value-and-pricing.md) |
| 5.10 | Generator: capability curve, test curves, insulation resistance / PI history, rewind history | Starts wear generators too; winding condition shows in insulation tests | [concepts/generators-switchgear-gsu](../concepts/generators-switchgear-gsu.md) |

## 6. Physical condition and preservation

| # | Check | Why it matters | See |
|---|---|---|---|
| 6.1 | Preservation log: method, indoors/outdoors, humidity readings, checks | Storage is condition. No log means budget for opening inspections | [concepts/condition-and-storage](../concepts/condition-and-storage.md) |
| 6.2 | Humidity kept at or below about 40% (corrosion speeds up sharply above about 60%) | Idle machines corrode from moist air | [concepts/condition-and-storage](../concepts/condition-and-storage.md) |
| 6.3 | Fresh independent borescope with video, compressor and hot section | An old report on an idle unit says little about today (LM6000 interval: every 4,000 h, 450 cycles or annually) | [concepts/records-and-inspections](../concepts/records-and-inspections.md) |
| 6.4 | Site walkdown by an independent or OEM inspector the buyer will accept | Look for torn filters, leaks, corrosion, open ports and cannibalised parts | [checklists/site-inspection](site-inspection.md) |
| 6.5 | Dated photos of every nameplate, all four sides, filter house, controller screens, terminal box, loose-part crates | Real units have real, messy, dated pictures | [checklists/site-inspection](site-inspection.md) |
| 6.6 | Oil sample to a lab; vibration and bearing-temperature trends | Water, acid and metal in oil show storage damage and bearing wear | [concepts/condition-and-storage](../concepts/condition-and-storage.md) |
| 6.7 | Run test if it can run, with method and pass marks agreed in advance and witnessed | A test designed after the fact proves nothing | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 6.8 | Inlet and compressor: filter class, element condition, wash records, coastal exposure | Dust erodes, fine dust fouls, salt gets through poor filters | [concepts/condition-and-storage](../concepts/condition-and-storage.md) |
| 6.9 | Transport history (air-ride for aero engines) | An LM6000 bearing was damaged on the road while the engine wasn't running | [concepts/condition-and-storage](../concepts/condition-and-storage.md) |

## 7. Emissions and permit fit

| # | Check | Why it matters | See |
|---|---|---|---|
| 7.1 | Buyer's permit assumptions: NOx limit, starts, annual tons, minimum load | A synthetic minor permit caps hours or fuel and limits how hard the unit runs | [concepts/emissions](../concepts/emissions.md) |
| 7.2 | DLE load window vs buyer's expected load | DLE holds low emissions only above roughly half load; AI loads swing fast | [concepts/emissions](../concepts/emissions.md) |
| 7.3 | Startup emissions fit inside the permit for the buyer's start count | At Mariposa, startups and shutdowns add about 30% to annual NOx | [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md) |
| 7.4 | Unit needs a new permit at the new site | An air permit generally belongs to a site, not a machine | [cases/us-peaker-and-cc-plants](../cases/us-peaker-and-cc-plants.md) |

## 8. Fuel

| # | Check | Why it matters | See |
|---|---|---|---|
| 8.1 | Unit fuel spec vs buyer's gas analysis: Wobbe index, heating value, contaminants | A fuel mismatch can cost a buyer months. LM6000 DLE needs modified Wobbe 40–60 | [concepts/fuels](../concepts/fuels.md) |
| 8.2 | Required gas pressure vs site supply (LM6000 about 675 ± 20 psig at the baseplate) | Low pipeline pressure means a fuel gas compressor in someone's scope | [concepts/fuels](../concepts/fuels.md) |
| 8.3 | Dew-point margin and liquids (DLE: at least 50 °F superheat) | Liquid in the gas can cause flashback in DLE premixers | [concepts/fuels](../concepts/fuels.md) |
| 8.4 | Dual fuel: hardware fitted, permit allows liquid firing, liquid-fuel hours known | Diesel costs engine life and emits more NOx | [concepts/fuels](../concepts/fuels.md) |
| 8.5 | Hydrogen claim: which combustor, by volume or energy, demonstrated or not | 5% hydrogen by volume is only about 1.6% of fuel energy | [concepts/fuels](../concepts/fuels.md) |
| 8.6 | Firm gas transport for the buyer's site | Interruptible gas can be cut off when the pipe is busiest | [concepts/data-center-power](../concepts/data-center-power.md) |

## 9. Site fit

| # | Check | Why it matters | See |
|---|---|---|---|
| 9.1 | Estimated MW at the buyer's design temperature and elevation, labelled as an estimate | About 7% lost per 10 °C above ISO and about 1.1% per 100 m. Never pass on the brochure figure alone (capstone: 50 → ~42 MW at 38 °C, illustrative) | [concepts/site-fit](../concepts/site-fit.md), [data/rules-of-thumb](../data/rules-of-thumb.md) |
| 9.2 | Rating assumptions: inlet cooling, SPRINT, new and clean | Ratings may assume systems that need water or power | [concepts/ratings-and-performance](../concepts/ratings-and-performance.md) |
| 9.3 | Water: injection, SPRINT or inlet-cooling demand vs site supply | DLE simple cycle needs very little; water-injected and SPRINT units need demineralised water (LM6000 SPRINT ~22 gpm per unit) | [concepts/site-fit](../concepts/site-fit.md) |
| 9.4 | Noise: package guarantee vs limit at the nearest homes, night running | Enclosures and silencers on a used unit may need upgrading | [concepts/site-fit](../concepts/site-fit.md) |
| 9.5 | Start time and minimum load vs buyer's duty | Aeros start in about 5–10 minutes; combined cycle needs 30–70 minutes hot | [concepts/site-fit](../concepts/site-fit.md) |
| 9.6 | Data-center duty: backup, bridge or prime; genset rating class (standby / prime / continuous) | A standby rating is the wrong number for a bridge buyer | [concepts/data-center-power](../concepts/data-center-power.md) |
| 9.7 | Island-mode questions: block load, N+1/N+2, batteries, black start, torsional behaviour | Island sites have no grid to lean on | [concepts/data-center-power](../concepts/data-center-power.md) |
| 9.8 | Weights, dimensions and route: cranes, roads, bridges, port | A machine that can't get out of the building isn't worth its catalog price. Single-lift LM6000 package about 280 t (20 × 5 m); single-lift SGT-800 about 305 t | [checklists/site-inspection](site-inspection.md) |
| 9.9 | Generator kV, Hz, MVA and power factor vs buyer's grid rules | A 0.95 power factor machine may not meet the reactive range at full output | [concepts/electrical-basics](../concepts/electrical-basics.md) |
| 9.10 | GSU match: LV side = generator, HV side = grid, MVA ≥ generator, right frequency | A transformer is only useful if all four match | [concepts/generators-switchgear-gsu](../concepts/generators-switchgear-gsu.md) |
| 9.11 | Where the MW are measured: generator terminals, after auxiliaries, or HV side of the transformer | Differences are several percent | [concepts/ratings-and-performance](../concepts/ratings-and-performance.md) |
| 9.12 | Synchronizing, trip and fault history with follow-up inspections | Out-of-phase events damage generators, transformers and shafts | [concepts/generators-switchgear-gsu](../concepts/generators-switchgear-gsu.md) |

## 10. Value

| # | Check | Why it matters | See |
|---|---|---|---|
| 10.1 | Price view with a date and a scope, checked against public signals | Used prices are indications, not quotes. Nov 2026 public signals: new about $2–2.5M/MW (Aurora); used about $1.5–1.7M/MW, refurbished about $1.3M/MW (one broker, scope not stated) | [data/prices](../data/prices.md) |
| 10.2 | Remaining life priced: next shop-visit bill subtracted if due | LM6000 hot section about €1.3–2.2M, major about €3.5–4.5M (one consultant's table, early 2025) | [concepts/value-and-pricing](../concepts/value-and-pricing.md#remaining-life-adjustment) |
| 10.3 | Missing scope (SCR, GSU, switchgear, emissions kit) quoted separately | Lead time may matter more than price | [data/lead-times](../data/lead-times.md) |
| 10.4 | Dismantling, shipping, import and re-permitting quoted by a rigging/logistics firm | No public benchmark; costs vary widely by unit and route | [concepts/value-and-pricing](../concepts/value-and-pricing.md) |
| 10.5 | Availability vs buyer's date: when can it run at site, including long-lead add-ons | New LM6000 3–5 years (10/2025); aeros ~40 months; large frames ~6 years: speed is the premium | [data/lead-times](../data/lead-times.md) |
| 10.6 | Units with no counters or records kept out of the number | An undocumented engine cannot be valued | [cases/transactions-and-offers](../cases/transactions-and-offers.md#the-capstone-offer-worked-end-to-end) |

## 11. Commercial terms and risk

| # | Check | Why it matters | See |
|---|---|---|---|
| 11.1 | Scope, exclusions and spares lists attached to the contract | No standard scope list exists; agree it line by line | [concepts/packages-and-scope](../concepts/packages-and-scope.md) |
| 11.2 | Control software, licences, manuals and drawings included | Easy to forget, hard to replace | [concepts/packages-and-scope](../concepts/packages-and-scope.md) |
| 11.3 | Performance guarantee at stated conditions, or "as is, where is" | Used units often have no guarantee; protection is then the inspection and run test. A real guarantee states conditions, test method and remedy (Peru 2008: $785/kW short, $13,550 per Btu/kWh) | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 11.4 | Remaining OEM warranty and service agreement: do they transfer? | Many don't | [concepts/value-and-pricing](../concepts/value-and-pricing.md) |
| 11.5 | Payment by escrow or verified letter of credit, in milestones | Money moves only when agreed conditions are met | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 11.6 | Delivery term, risk transfer point and insurance for every leg | The contract must say exactly where risk passes | [concepts/deal-mechanics-and-risk](../concepts/deal-mechanics-and-risk.md) |
| 11.7 | Shipping preservation good for the expected wait | One vendor says standard packaging lasts only six to twelve months | [concepts/condition-and-storage](../concepts/condition-and-storage.md) |
| 11.8 | Slot offers: transferability confirmed in the OEM contract | A slot is a place in the queue, not a machine (LG&E/KU paid $25 million to hold one for 2030) | [cases/transactions-and-offers](../cases/transactions-and-offers.md#slots-and-reservations) |

## 12. Red flags (any one: stop or walk away)

| # | Red flag | Why | See |
|---|---|---|---|
| 12.1 | Proof of funds or bank messages (MT 760 / MT 799) demanded before any details | Classic chain and scam pattern | [checklists/red-flags-and-scams](red-flags-and-scams.md) |
| 12.2 | Advance fee of any kind, or requests to block funds | FBI-documented scam pattern | same |
| 12.3 | Offer to sell a standby letter of credit (SBLC) | The FBI says SBLCs are not traded or bought and sold | same |
| 12.4 | Wire transfer as the only way to pay | No escrow, no protection | same |
| 12.5 | Bank details change late in the deal | Confirm by phone with someone you already know before any money moves | same |
| 12.6 | No serial numbers, or nameplate photos that look like brochure or listing images | Can't confirm the machine exists | same |
| 12.7 | Refusal or repeated delay of an inspection | A seller who refuses an inspection is giving you the answer | same |
| 12.8 | Only the broker can show the machine; owner's site staff absent | Ask why | same |
| 12.9 | Hours that don't match the controller logs | Condition can't be trusted | same |
| 12.10 | Missing logbooks or no borescope history | Nobody can prove the condition, whatever the price | same |
| 12.11 | Reports or certificates that can't be verified with the issuer | Treat them as false | same |
| 12.12 | "Easy conversion", "hydrogen-ready" or "Gen 8" with no supporting documents | Claims to verify, not facts | same |
| 12.13 | Price far below the public signals with a deposit needed today | The oldest scam: selling a machine you don't have (FBI IC3 logged about 26,967 complaints and $54.0 million of losses for fake vehicle and outdoor-equipment sales, May 2014–Dec 2017) | same |

## Before sending anything to the buyer

- Answers pass the gates (frequency, combustor and emissions, electrical scope).
- Seller chain verified (mandate, owner confirmed independently).
- No section-12 red flag.
- Price view written as a dated range with its scope, and site MW written as an estimate.
- Verdict stated honestly, e.g. "worth pursuing only with documents, an independent inspection and quotes for the missing scope".

## Conflicts and gaps

- LM6000 interval figures used in 4.6 are typical, secondhand values (VBR 25–30k / 50–60k h vs GE 25k / 48–50k h); not guarantees.
- Storage humidity thresholds (40% / 60% RH) come from a 2018 vendor article and a ~2008 case; old but consistent.
- No public source gives frequency-conversion cost, rental rates or dismantling/shipping benchmarks; items 3.3 and 10.4 depend on quotes.
