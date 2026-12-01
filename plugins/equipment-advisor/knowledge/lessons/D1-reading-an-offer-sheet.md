---
id: D1
title: "Reading an offer sheet"
video_duration: "9:11"
type: course-lesson
---

# D1: Reading an Offer Sheet

_Every field a broker should send you, what each one tells you, and the red flags that end a deal in minutes_

An offer sheet is a promise in a few lines of text. Your job is to find out, quickly, whether there is a real machine behind it, and whether it fits your buyer.
By the end of this video you'll be able to screen an offer in minutes, field by field, and know exactly what to ask for next.

## A typical first offer

_Sources: G_products_supplement §2.4 (LM6000 PF DLE as a catalog model); H4_diligence §5 (documents to request), §8 (red flags)_

Here's the kind of offer that lands in your inbox every week: a GE LM6000 PF, 60 hertz, DLE combustor.

Low hours, excellent condition, ready to ship, price on request.

It sounds great, but almost nothing on it can be checked. There's no serial number, no rating basis, no hours or starts, no location, and no owner.

A good offer sheet answers five questions: what exactly is it, what will it do, what condition is it in, what comes with it, and who can actually sell it. Let's go through the fields in that order.

**On screen:**

Broker offer sheet:
- GE LM6000 PF · 60 Hz · DLE
- low hours · excellent condition · ready to ship · price on request

Missing fields (flagged): serial no. · rating basis · hours & starts · location · who owns it

screen in minutes


## Identity: model, variant, serial numbers

_Sources: C_permits_case_studies §2.3 (Orange Grove LM6000PC Sprint serials 191-617 and 191-638 on the permit); H2_market_value §5.1 (Taurus 65 listing: 80,200 package hours vs 2,700 engine hours); H4_diligence §2.2 (engine exchange; serial number may matter for permits), §5 (nameplate photos and serials)_

Start with identity. A gas turbine package has at least three nameplates that matter: the engine, the generator and the package itself, each with its own serial number.

Serials are real, checkable facts. The Orange Grove peaker's air permit even lists its two LM6000 engine serial numbers, 191-617 and 191-638.

Aeroderivative and industrial engines get swapped in and out of packages, so the hours can differ wildly. One Solar Taurus 65 listing showed 80,200 hours on the package but only 2,700 on its engine.

So ask for the maker, model, exact variant, year built, and every serial number, with nameplate photos. If a seller won't give serials, stop there.

**On screen:**

Diagram: package with three nameplates (engine, generator, package skid), each with its own serial field.
- Engine plate: S/N 191-617 (Orange Grove example)
- Engine swapped, package plate unchanged: package 80,200 h · engine 2,700 h (Taurus 65 listing)
- Checklist: OEM · model · variant · year built · serial numbers


## Rating and its basis

_Sources: G_products_supplement §2.4 and §6.2 (PF DLE 45.4/45.3 MW net, CAT p.76; Baker Hughes PF power generation 43.3 MWe; bases differ), §6.7 (GE Vernova aero net incl. losses; Baker Hughes no losses)_

Next, the rating. The same model can carry different numbers depending on who wrote the sheet.

GE Vernova lists an LM6000 PF DLE at about 45 megawatts net at 60 hertz. Baker Hughes lists its LM6000 PF at about 43 megawatts.

Neither is wrong. The bases differ: ISO conditions, gross or net, with or without inlet and exhaust losses.

So a megawatt figure without its basis isn't a fact yet. Ask for the basis, and for site curves if your buyer's site is hot or high. A4 shows how to translate the number.

**On screen:**

Ratings for the same machine:

| Source | Rating | Basis |
|---|---|---|
| LM6000 PF DLE · GE Vernova | 45.3 MW net, 60 Hz | ISO · net · incl. inlet/exhaust losses · 60 Hz |
| LM6000PF · Baker Hughes | 43.3 MWe | ISO · no inlet/exhaust losses |

Temperature and altitude reduce both ratings · site rating: see A4


## Frequency and the drive train

_Sources: G_products_supplement §2.4 (LM6000 load coupled to LP shaft at 3,600 rpm; Baker Hughes PF+ 3,930 rpm), §2.6 (SGT-800 6,608 rpm, geared), §6.2 (speeds); H1_models §1.2 (Solar gensets geared: 1,500 rpm 50 Hz, 1,800 rpm 60 Hz)_

Frequency is the next field, and it's a gate, not a detail. An LM6000 PC or PF turns its generator directly at 3,600 rpm, which makes 60 hertz with no gearbox.

The PF plus runs faster, at 3,930 rpm, so it needs a gearbox.

Siemens' SGT-800 and every Solar genset are geared too, which is why they're offered at both 50 and 60 hertz.

The priority list prefers 60 hertz. If the sheet says 50, or says nothing, ask before anything else. C4 covers whether a conversion is realistic.

**On screen:**

Drive trains (turbine → generator):
- LM6000 PC / PF: 3,600 rpm → 60 Hz direct, no gearbox (OK)
- 3,930 rpm · PF+: gearbox needed
- SGT-800 · 6,608 rpm: gearbox
- Solar · 1,800 rpm for 60 Hz: gearbox

Requirement: 60 Hz · see C4: 50 vs 60 Hz


## Combustor, emissions and fuel

_Sources: G_products_supplement §2.3 (TM2500 NOx/CO at baseload: SAC 25/57 ppm, DLE 25/25 ppm), §6.1 (PF 15 ppm vs PF+ 25 ppm); D_products §2.2 (fuel spec: gas supply 675 ± 20 psig at baseplate; DLE needs modified Wobbe 40–60); H1_models §2.2 (SGT-600: ask which DLE generation is fitted); H2_market_value §5.10 (diesel firing halves LM intervals)_

Then the combustor. SAC units cut NOx by injecting water. DLE units do it dry, by premixing fuel and air. B3 and C2 explain both.

The emissions guarantee belongs on the sheet. GE lists the TM2500 at 25 ppm NOx for both versions, but CO at 57 ppm for SAC against 25 for DLE.

Even within one model it changes. The LM6000 PF is rated at 15 ppm NOx, while the bigger PF plus is 25. On an older Siemens SGT-600, ask which DLE generation is fitted.

Fuel matters too: gas only or dual fuel, and the gas pressure it needs. An LM6000 wants about 675 psig at the baseplate. And ask how many hours ran on liquid fuel, because diesel wears hot parts faster.

**On screen:**

Combustor: SAC + water injection vs DLE · dry
- TM2500 SAC: NOx 25 ppm · CO 57 ppm
- TM2500 DLE: NOx 25 · CO 25
- LM6000: PF · 15 ppm · PF+ · 25 ppm (NOx rises as output rises)
- Fuel inlets: gas · liquid · liquid-fuel hours?
- gas supply 675 psig (LM6000)


## Condition fields

_Sources: H4_diligence §1.3 (fired hours, fired starts, trips since each inspection), §3 (borescope report as the most useful condition document), §5 (maintenance history); H2_market_value §5.1–5.2 (hours relative to next overhaul drive price; overhaul status)_

Now condition. Words like new, unused and zero-hour mean different things to different sellers. D2 pins them down.

Ask for numbers instead: fired hours and fired starts since new, and since the last major shop visit.

Ask when the last inspections were, and what's next due. On a frame that's the combustion, hot gas path and major inspections; on an aero, the hot section and overhaul.

And ask for the latest borescope report, with its date and the inspector's name. D3 and D4 show how to read the records and run an inspection.

**On screen:**

Condition fields:
- Label: new · unused · zero-hour · used · overhauled (?)
- Counters: fired hours · fired starts
- Timeline: last CI / HGP / major, or last hot section / overhaul
- Borescope image with date stamp
- See D2 · D3 · D4


## Scope: what comes with it

_Sources: H2_market_value §5.3 (full package contents; missing pieces mean long-lead items), §5.4 (EIA reference plant DLE + SCR + CO catalyst); H3_electrical §4 (switchgear average 44 weeks, GSU about 144 weeks, WoodMac Q2 2025)_

Next, scope. "Complete package" should mean the engine, generator, enclosure, controls, fuel and lube skids, and the inlet and exhaust systems. A6 walks through each one.

Check the electrical side by name. Is the switchgear included? The step-up transformer? Or are they "by others"?

That matters because those items are scarce. In mid-2025, Wood Mackenzie put switchgear at about 44 weeks and step-up transformers at about 144 weeks, close to three years.

And ask whether the emissions kit comes along: the SCR and CO catalyst that US buyers usually expect. B8 covers the electrical scope in depth.

**On screen:**

Scope of supply:
- Included: engine · generator · enclosure · controls · fuel & lube skids · inlet & exhaust
- by others?: switchgear · step-up transformer (GSU)
- Lead times: switchgear ≈ 44 weeks · GSU ≈ 144 weeks (WoodMac, Q2 2025)
- emissions kit: SCR + CO catalyst (?)
- See A6 · B8


## Location, availability and logistics

_Sources: G_products_supplement §2.4 (Baker Hughes LM6000 single-lift power generation package 20 × 5 m, 280 t), §2.6 (SGT-800 single lift 305 t); H4_diligence §6.9 (logistics: rigging access, weights, export route), §8.2 (refusal to disclose project location is a warning sign)_

Where is it? A real seller can tell you the country, the site, and whether the unit is installed, crated, or in storage.

When can it ship, and from where? A unit already in North America saves months of shipping, import and repackaging.

Ask for weights and dimensions. A single-lift LM6000 package weighs about 280 tonnes, and a single-lift SGT-800 about 305. That decides cranes, roads and ports.

And if the location is "confidential until proof of funds", treat that as a warning sign, not a negotiating style.

Also ask how soon it can really ship. "Ready to ship" should come with a date, and with the export papers to back it.

**On screen:**

Location and logistics:
- where is it, exactly? · installed / crated / in storage
- available when? · shipping route to North America
- LM6000 single-lift package ≈ 280 t · SGT-800 single-lift ≈ 305 t (crane lift)
- location: undisclosed (flagged)
- availability date + export papers


## Who's selling: owner or broker chain

_Sources: H4_diligence §8.2 (daisy chains: each layer adds margin, dilutes accountability; refusal to disclose location or end user is a warning sign; USP&E, snippet, vendor), §8.4 (direct line to owner or signed mandate before releasing proof of funds), §8.1 (POF/MT760 and fake bank instruments), §6.1 (avoid sellers who refuse inspection)_

The last question is who can actually sell it. The best case is the owner, or a broker with a direct, written mandate from the owner.

Often you're at the end of a daisy chain: broker after broker, each adding margin, and none of them able to deliver.

Ask each party to show how it connects to the owner. A signed mandate, or a direct line to the owner, should come before you release your buyer's proof of funds.

Two demands should stop you cold: proof of funds or a bank message before any details, and a refusal to allow an inspection. D6 covers these scams.

**On screen:**

Diagram: owner → you
- direct: single link
- Broker chain of five nodes, each + margin; the link to the owner weakens with each node
- signed mandate connects the whole chain
- Red flags: send POF / MT760 first · no inspection


## The five-minute screen

_Sources: synthesis of scenes 2–9; H4_diligence §5 (documents to request), §8.3 (warning signs: serials that don't match, reused photos, hours that don't reconcile)_

Let's screen the first offer again. Identity: no serial numbers. That's red.

Rating: no basis, so amber. Frequency and combustor are stated, 60 hertz and DLE, so those are green.

Condition is just "low hours", and scope isn't stated, so both are amber. Neither kills the deal yet, but both need numbers.

Location and owner are unknown. That's red, and two reds mean you don't take this to a buyer yet.

Instead you send a short reply asking for the missing fields. A real seller answers within days. A chain that can't usually goes quiet, and that answer is useful too.

**On screen:**

Five-minute screen of the offer:

| Check | Result |
|---|---|
| identity: no serials | flagged |
| rating: no basis | caution |
| frequency: 60 Hz | OK |
| combustor: DLE | OK |
| condition: 'low hours' | caution |
| scope: unstated | caution |
| location / owner: unknown | flagged |

Reply asks for: serials + nameplate photos · rating basis + site curves · hours, starts, last inspections · scope list · location + mandate


## What it means for a deal

_Sources: synthesis of scenes 1–10_

What does this mean for your deals? First, replace adjectives with facts. "Low hours" and "excellent condition" are worth nothing until they come with serial numbers, counters and reports.

Second, check the gates before you spend time on price: frequency, combustor and emissions, and electrical scope. Any one of them can make an offer useless to a particular buyer.

Data-center buyers in particular need 60 hertz, a permit-friendly combustor and a complete package, because they're buying speed to power.

Third, find the owner. Know who controls the machine before your buyer's proof of funds or your own reputation goes anywhere.

Next, we'll look at the most important numbers on the sheet: hours, starts, and how much life is really left.

**On screen:**

Deal cards:
1. Facts, not adjectives (serials, basis, numbers)
2. Gates first (60 Hz, combustor, scope); offer-sheet fields: Frequency · Combustor / ppm · GSU & switchgear
3. Find the owner (mandate before POF)

Next: D2 · Hours, starts and life


## Quick check

Quick check. Try to answer each question before the answer appears.

Why can an aeroderivative package and its engine show very different hours?

Because engines get swapped between packages. Each serial number carries its own hours.

An LM6000 PF and an LM6000 PF plus: which one needs a gearbox for 60 hertz?

The PF plus, because it runs at 3,930 rpm instead of 3,600.

A broker asks for proof of funds before telling you where the unit is. What should you do?

Treat it as a red flag. Ask for the location, serials and a mandate from the owner first.

That's reading an offer sheet. See you in the next video.
