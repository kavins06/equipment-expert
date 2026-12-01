---
id: checklists/seller-question-bank
title: Seller question bank
type: checklist
covers: [questions to ask a seller, broker reply, information request, first ten questions, ownership and mandate, serial numbers, rating basis, combustor, counters, LLP sheet, borescope, preservation log, scope and exclusions, price basis, inspection access, model-specific questions, TM2500 Gen 8, LM6000 PD PF SPRINT, SGT-600 DLE generation, Titan 130 rating, slots, rentals, permits]
as_of: 2026-11
related: [checklists/offer-screening, checklists/documents-to-request, checklists/red-flags-and-scams, cases/transactions-and-offers, concepts/value-and-pricing]
---

# Seller question bank

## How to use

- Send questions **in one message**, numbered. A serious seller answers within days; a chain that can't usually goes quiet, and that is useful too.
- Ask for **numbers and documents, not adjectives**. Each question below says why it matters and what a good answer looks like.
- Start with section A (the first ten). Add the sections that fit the offer. Do not release the buyer's name or proof of funds until A1–A3 are answered and verified.
- Full screening sequence: [checklists/offer-screening](offer-screening.md). Documents list: [checklists/documents-to-request](documents-to-request.md).

## A. The first ten questions (every offer)

| # | Question | Why it matters | Good answer looks like |
|---|---|---|---|
| A1 | Who owns the unit, and how are you connected to them? Please send the owner's name and a signed mandate. | Daisy chains add margin and remove accountability; know who controls the machine first | Owner named; mandate signed by the owner; owner confirmed by you on an independently found number |
| A2 | Where exactly is it, and in what state? Country and site; installed, crated or in storage; when it last ran. | A real seller knows; "confidential until proof of funds" is a warning sign | Site address or plant name; state; last-run date |
| A3 | What is it, exactly? Maker, model, variant, year built, and serial numbers for engine, generator and package, with nameplate photos. | Serials are the checkable facts; engines move between packages | Three serials, dated photos of each plate |
| A4 | What is the rating, and on what basis? ISO or site, gross or net, measured where, at what frequency, from which datasheet edition. | A MW figure without its basis isn't a fact | e.g. "45.3 MW net, ISO, 60 Hz, incl. inlet/exhaust losses, GE Vernova catalog 10/2025" |
| A5 | What combustor and emissions kit does it have? SAC/water injection or DLE (which generation); guaranteed NOx and CO; is an SCR and CO catalyst included? | Decides permit fit; recent US permits need 2–2.5 ppm NOx with SCR | Combustor type and generation; ppm at 15% O₂ on gas (and liquid); SCR/CO catalyst in or out |
| A6 | What are the counters? Fired hours, fired starts and trips by load, since new and since the last hot section / HGP and major; hours on liquid fuel; SPRINT or water-injection hours. | Remaining life is the biggest price driver | A table per engine serial, ideally a controller printout |
| A7 | Can you send the maintenance file? Inspection and shop-visit reports, the latest borescope report with video, the life-limited parts sheet (aero), and the service-bulletin compliance list. | "Documented" means this file; buyers accept used units "if documented" | Dated reports with named depot/inspector; LLP sheet with cycles used/limit/remaining |
| A8 | How has it been stored? The preservation log: method, indoors or outdoors, humidity records and checks. | Storage is condition; keep RH ≤ ~40%, corrosion accelerates above ~60% | A log with readings and dates; dehumidifier/nitrogen/heater checks |
| A9 | What exactly is included, and what is excluded? Full scope, exclusions and spares lists, including generator breaker, switchgear, step-up transformer, controls, software licences and drawings. | Missing electrical gear is long-lead (GSU ≈144 weeks, switchgear ≈44 weeks, Wood Mackenzie Q2 2025) | A line-by-line list; "by others" items named |
| A10 | What is the price basis, and can our independent inspector visit? Price with its scope, delivery point and date, plus written permission for an inspection and a witnessed run test. | A price without scope can't be compared; refusal to allow inspection ends the deal | Price + scope + Incoterm/delivery point + validity date; inspection dates offered |

## B. Identity, title and origin

| # | Question | Why |
|---|---|---|
| B1 | Which engine serial is in the package today, and is it the original? Has the engine ever been exchanged or replaced by a lease or partial-life engine? | Package and engine hours can differ (one Taurus 65 package: 80,200 h vs engine 2,700 h); permits may name engine serials |
| B2 | Does the engine serial match the air permit and package documents? Which plant did it run at? | Permits list serials (e.g. Orange Grove 191-617 and 191-638); filings show build year and duty |
| B3 | Can you show the title chain: original OEM sale and every bill of sale since? | A turbine has no title certificate |
| B4 | Are there liens? Who financed the owner? | Lenders may hold blanket liens |
| B5 | What are the certificates of origin for engine, generator and package, and where was it packaged? | Components can come from different countries; some buyers exclude Chinese-made equipment |
| B6 | Who is the end user, if this is part of a chain? | Refusal to name the end user is a fraud and sanctions warning sign |

## C. Rating, frequency and drive train

| # | Question | Why |
|---|---|---|
| C1 | Is the MW figure electrical at the generator terminals, or shaft/compressor-drive power? | Titan 350 39 MW shaft vs 38 MWe; SGT-700 36.2 vs 35.2 MW |
| C2 | Please send site performance curves (output and heat rate vs ambient, altitude, load). | ~7% per 10 °C above ISO and ~1.1% per 100 m; part-load heat rate rises (La Luz LM6000: ~19% worse at 50% load) |
| C3 | Does the rating assume inlet cooling, SPRINT, or new-and-clean condition? | "Up to 50 MW" on an LM6000 PD SPRINT is ISO with SPRINT on |
| C4 | What frequency is the generator, at what rpm, and how does the turbine reach it (direct, gearbox, free power turbine)? | 60 Hz is a gate for North American buyers; PF+ (3,930 rpm) needs a gearbox |
| C5 | If 50 Hz: has the OEM confirmed a conversion path in writing, and is there a 60 Hz rating sheet? | Conversion cost and time are unpublished and unit-specific |
| C6 | Generator kV, MVA, power factor and cooling? | Must match buyer's grid rules and the GSU (LV = generator kV, HV = grid kV, MVA ≥ generator, right Hz) |
| C7 | Is this a generator build or a mechanical-drive build? | Mechanical-drive units need gearbox, generator and controls to convert |

## D. Condition, life and maintenance

| # | Question | Why |
|---|---|---|
| D1 | Where is each engine on its track: hours and starts to the next hot section/HGP and major? Which interval did you assume? | LM6000 hot section ~25,000–30,000 h (€1.3–2.2M), major ~50,000–60,000 h (€3.5–4.5M), VBR 01/2025 |
| D2 | Who did the last overhaul (OEM depot, independent shop), what level, and which parts were replaced, repaired or re-used? | "As removed" = unknown condition |
| D3 | Which service bulletins / TILs are open, and which Alerts? | Open items are the next owner's bill |
| D4 | Are all parts and repairs OEM-approved? | Non-approved parts can affect warranty and LTSA eligibility |
| D5 | Can we download the controller logs (hours, starts, trips, alarms)? | Controller logs beat seller counters |
| D6 | Any severe events (trips at load, surge, high vibration, overspeed, out-of-phase sync), and was a borescope done after each? | Trips consume life; an LM6000 HPT stage-2 disk trip counts as 2.67 cycles (2010 GE document) |
| D7 | Generator insulation resistance / PI history, test curves and rewind history? | Starts wear generators too |
| D8 | How was it transported in the past (air-ride for aero engines)? | An LM6000 bearing was damaged on the road while the engine wasn't running |
| D9 | Will you allow a fresh independent borescope with video, an oil sample and a witnessed run test with pass marks agreed in advance? | Old reports on idle units say little about today |

## E. Emissions, fuel, water

| # | Question | Why |
|---|---|---|
| E1 | Guaranteed NOx and CO at 15% O₂ on gas and on liquid, and at what load range? | Water injection ~25 ppm gas / 42 liquid; DLE 9–25 ppm; DLE holds only above ~half load |
| E2 | Does the SCR/CO catalyst come with the unit, what is its age and condition, and does it fit the exhaust temperature? | Simple-cycle exhaust needs high-temperature catalyst or dilution air |
| E3 | What startup emissions does the OEM guarantee? | Startups added about 30% of annual NOx at Mariposa |
| E4 | What fuel spec does the unit need (Wobbe range, heating value, pressure, superheat)? | LM6000: ~675 ± 20 psig at baseplate; DLE modified Wobbe 40–60, ≥50 °F superheat |
| E5 | Is dual-fuel hardware fitted and how many hours on liquid? | Diesel halves LM intervals and raises NOx |
| E6 | For any hydrogen claim: which combustor, % by volume or energy, demonstrated where? | 5% H₂ by volume ≈ 1.6% of fuel energy |
| E7 | Water demand for injection, SPRINT or inlet cooling, and water quality required? | LM6000 SPRINT ~22 gpm demineralised per unit |

## F. Scope, logistics and delivery

| # | Question | Why |
|---|---|---|
| F1 | Weights and dimensions of each lift; crane and road access; export route and port? | Single-lift LM6000 ~280 t (20 × 5 m); single-lift SGT-800 ~305 t |
| F2 | "Ready to ship" from when, from where, with which export papers? | Needs a date and paperwork, not a phrase |
| F3 | How long is the shipping preservation good for? | One vendor says standard packaging lasts 6–12 months |
| F4 | What spares, special tools, manuals, as-built drawings and control-software licences come with it? | Easy to forget, hard to replace |
| F5 | Is the noise guarantee available (near-field dBA at 3 ft; far-field)? | Site noise limits at nearest homes |

## G. Commercial and contract

| # | Question | Why |
|---|---|---|
| G1 | Is there any performance guarantee, at what conditions, measured how (e.g. ASME PTC 22), with what remedy? Or "as is, where is"? | Peru 2008 LM6000 contract: $785 per kW short, $13,550 per Btu/kWh over guarantee |
| G2 | Which OEM warranty, LTSA/CSA or service agreement exists, and does it transfer? | Many don't; a base-load CSA can make a peaker expensive |
| G3 | Will you accept escrow or a verified letter of credit with milestone payments? | Wire-only is a red flag |
| G4 | Which delivery term, where does risk pass, and who insures each leg? | Contract must say exactly where risk passes |
| G5 | What does the price include, and in which currency and date? | Price views need scope and date |

## H. Model-specific questions

| Offer says | Ask | Why |
|---|---|---|
| "TM2500 Gen 4/6/8" | Engine model (LM2500, LM2500+ or +G4), SAC or DLE, generator model, trailer count, build year | "Gen 8" is APR Energy fleet shorthand; no GE definition |
| "TM2500, 25 MW" / "22.5 MW" | Rating basis and site; why below GE's 34–37 MW ISO | PREPA and Fermi deals used these non-ISO figures |
| "LM6000, about 50 MW" | PC, PD, PF or PF+? SPRINT? 50 or 60 Hz? Which catalog/packager rating? | PC SAC; PD/PF DLE (PF 15 ppm, PF+ 25 ppm); GE 45.4/45.3 MW net (50/60 Hz, 10/2025) vs Baker Hughes 43.3 MWe for PF |
| "LM6000 PD SPRINT" | SPRINT hours, demin water history, stage-0 LPC blade condition at last inspection | SPRINT erosion seen ~55,000 h |
| "SGT-600 DLE" | Which DLE generation is fitted? | Older 18 EV burners <25 ppm vs current 3rd-gen ≤9 ppm |
| "OGT-xxx" | Confirm it is the SGT-xxx (Omterra rename 2026); datasheet year; gross or net | Siemens 2019 sheets net vs 2025 gross |
| "Titan 130" | 15 MW (older) or 16.5 MW (current) build and rating? | Both appear in listings |
| "Titan 350, 39 MW" | Shaft or genset? | 39 MW shaft vs 38 MWe |
| "SGT-A35 bridge power, ~30 MW" | Was it offshore? Gas generator version (GT61/GT62)? Power turbine (high-speed + gearbox, or 3,600 rpm direct)? | Single broker dossier claim; ratings 31.8–34.5 MW gross |
| Recip engine | Cylinder count and version; 60 Hz rating at terminals; tolerance; standby/prime/continuous rating | ~5% tolerance; J920 −10% at 60 Hz |
| Frame (6B, 7E, 7F) | Factored hours and starts; rotor build date; 7F wheel slot design (1995 / 2002 / 2005); rotor life vs 5,000 fired starts | Known 7F wheel cracking; GE rotor inspection baseline |
| Combined-cycle plant | HRSG, steam turbine and its generator, condenser, cooling, water treatment, pumps, piping and controls: in or out? | A CC price without the steam side is a GT price |
| Slot / reservation | OEM, slot year, firm order or reservation, fee paid, is it assignable? | A slot is a place in the queue, not a machine (LG&E/KU $25 million fee for 2030) |
| Bridge / rental fleet unit | Contract end date, owner, hours and starts added during bridge duty, site conditions it ran in | Bridge fleets return after 2–5 year rentals / 5–7 year bridge life |

## I. Data-center buyer fit (to confirm with the buyer, not the seller)

| # | Question | Why |
|---|---|---|
| I1 | Backup, bridge or prime duty? Required availability (N+1/N+2), batteries, black start? | Sets rating class and redundancy |
| I2 | Design ambient and elevation? | For the site MW estimate (e.g. 38 °C design day) |
| I3 | Permit target: NOx ppm, starts per year, annual tons, synthetic minor caps? | 2 ppm (xAI Memphis) to 2.5 ppm peaker permits |
| I4 | Gas: firm or interruptible transport, delivery pressure, analysis? | ~675 psig for an LM6000; interruptible gas can be cut |
| I5 | When must power flow, and who supplies GSU, switchgear, SCR? | Long-lead items can sink the date |

## Reply templates

**Typical first offer (no serials, no basis, no counters, no location/owner):**
"Thank you. Before we can show this to a buyer, please send: (1) serial numbers for engine, generator and package with nameplate photos; (2) the rating basis and site curves; (3) hours, starts and last inspections per engine; (4) the full scope list; (5) location and the owner's mandate."

**Capstone reply (two LM6000 PD SPRINT units), subject "LM6000 PD × 2: information request":**
1. Owner name, mandate, location
2. Serials and nameplate photos
3. Hours, starts, trips per engine since new, last hot section and major
4. LLP sheet
5. Latest borescope video and report
6. Service bulletin list
7. Preservation log
8. Fuel and SPRINT water history
9. Scope, exclusions, spares
10. Price basis and inspection access

## Answers that end the conversation

- Proof of funds, MT760/MT799 or bank "blocking" demanded before any details.
- Any advance fee; wire-only payment; late change to bank details.
- No serials, or photos that look like brochure images.
- Inspection refused or repeatedly delayed.
- Hours that don't reconcile with controller logs; missing logbooks; no borescope history.
- Documents the issuer can't verify (call the OEM or bank on a number you found yourself).
- Price far below public signals with a deposit needed today.

See [checklists/red-flags-and-scams](red-flags-and-scams.md).

## Conflicts and gaps

- Interval and cost figures quoted in question D1 are typical secondhand values (VBR, 01/2025) and marketing ranges without a price year.
- No public reference exists for conversion cost, rental rates or shipping cost; questions C5, F1 and G5 depend on quotes.
