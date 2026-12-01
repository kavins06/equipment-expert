---
id: E2
title: "Screening an offer end to end"
video_duration: "10:18"
type: course-lesson
---

# E2: Capstone: Screening an Offer End to End

_One offer sheet, worked from start to finish: who's selling, what it is, will it fit, what condition, what it's worth, and what to ask_

This is the whole job, done once from start to finish. An offer lands, a buyer is waiting, and you have an hour to decide whether it deserves a week of everyone's time.
We'll use a training example built from real model data and real market figures. It's a composite, not a live listing, but every step is one you'll repeat on real offers.

## The offer lands

_Sources: D_products §2.2 (sec_lm6000_exhibit Att. 1: LM6000PD SPRINT "up to 50.0 MW (ISO)"; air-cooled, 2-pole, 13.8 kV, 60 Hz, brushless generator; PD = DLE); offer hours, dates, location and scope are illustrative inventions for a training composite and are labelled as such on screen_

Here's the offer: two GE LM6000 PD SPRINT gensets, with dry low emissions combustors, built for 60 hertz.

The sheet says up to 50 megawatts each, with a 13.8 kilovolt generator.

Engine 1 shows 22,000 hours since its last hot section. Engine 2's hours are "on request". Both shut down in 2021, and the units sit in South America.

The package excludes the emissions catalyst and the step-up transformer. Price is on request, and it came through a broker.

And here's the buyer: a data center developer in Texas who needs two units of bridge power for 2027. Let's work through it.

**On screen:**

Broker offer sheet (TRAINING EXAMPLE · NOT A REAL LISTING):
- 2 × GE LM6000 PD SPRINT gensets · DLE · 60 Hz
- Rating: up to 50 MW each (ISO, with SPRINT) · generator 13.8 kV, air-cooled, brushless
- Engine 1: 22,000 h since hot section · Engine 2: hours on request · shut down 2021, preserved · located in South America
- Scope: GT, generator, enclosure, controls, inlet/exhaust · SCR not included · GSU not included · Price: on request · Offered via broker

Buyer: Data center developer · Texas · bridge power · 2 units · 2027


## Step 1: Who is selling?

_Sources: H4_diligence §8.2 (broker chains add margin, dilute accountability, often nobody can deliver [SNIPPET, VENDOR]); §8.1 (IC3 2019: fake SBLCs and MT 799/760, advance fees; FTC 15 Sep 2026: wire-only payment demands); §8.4 (call the owner or OEM on an independently found number; insist on a direct line or signed mandate before releasing proof of funds); tile D6_

Before any engineering, find out who actually controls the equipment. Many offers pass through several brokers, and each layer adds margin and removes accountability.

Ask for a signed mandate that links the broker to the owner, and for the owner's name and the equipment's location.

Then confirm it yourself, by calling the owner on a number you found independently, not one from the email.

Watch for the classic warning signs: demands for proof of funds or bank messages before you've seen details, advance fees, and insistence on wire payment only.

Never release your buyer's information until the chain checks out. D6 covers deal mechanics and scams in depth.

**On screen:**

Diagram, seller chain: owner? — broker B? — broker A — you — buyer
- Mandate between owner and first broker; signature line filled only when verified
- Owner reached on a number found independently
- Warning flags: proof of funds / MT760 before details · advance fee · wire only
- Client file: release only to a verified chain


## Step 2: Decode the machine

_Sources: D_products §2.2 (PD DLE 25 ppm on gas; SPRINT boosts PD to up to 50.0 MW ISO, ~22 gpm water; SPRINT erosion of stage-0 LPC blades at ~55,000 h TSN; LP rotor 3,600 rpm direct 60 Hz drive); H3_electrical §2.5 (50 Hz LM6000 uses gearbox); H4_diligence §5 (nameplate photos and serials matched to documents); tiles B3_

Now decode it. LM6000 PD means the dry low emissions version, rated around 25 parts per million NOx on gas.

SPRINT means water sprayed between the compressors for extra power: about 22 gallons a minute of demineralised water per unit. Over many hours, that spray can erode the front compressor blades.

At 60 hertz, the PD's low-pressure shaft drives the generator directly at 3,600 rpm, so there's no gearbox to inspect.

"Up to 50 megawatts" is an ISO rating with SPRINT running. It's not what the buyer will see in Texas.

Finally, ask for nameplate photos and serial numbers for each engine, generator and package. B3 covers the letters in detail.

**On screen:**

Offer line decoded:
- LM6000: two-spool engine
- PD: DLE · 25 ppm NOx (gas)
- SPRINT: spray between compressors · ≈22 gpm demineralised water · watch stage-0 compressor blade erosion
- 60 Hz: LP shaft drives the generator directly, 3,600 rpm · no gearbox on PC/PD at 60 Hz
- up to 50 MW: caveat — ISO, with SPRINT on
- Checklist: engine serials · package serial · nameplate photos


## Step 3: Will it fit the buyer?

_Sources: A_fundamentals §2.4 (UKERC p.28: −7% power per +10 °C, simple cycle); H5_datacenter §5 (Wärtsilä modelling used 38 °C design ambient [OEM]); [CALC] (38 − 15) × 0.7%/°C ≈ 16%, illustrative; D_products §2.2 (DLE GT turndown 50%; LM6000 5-min start); H5 §3, §12 (batteries for AI swings); H5 §8–9 (Memphis 2 ppm with SCR; SemiAnalysis: 5 ppm floor for new large base-load turbines [ANALYST, interpretation contested])_

Start with megawatts at site. On a 38 °C design day, the rule of about 7 percent per 10 degrees takes each unit from 50 to roughly 42 megawatts. That's an estimate.

The load is an AI campus that swings fast, and a DLE unit holds its emissions only above about half load. Expect the buyer to add batteries.

Start time is fine. An LM6000 starts in about five minutes, which suits bridge duty.

Emissions are the problem. Recent data center permits, like Memphis at 2 parts per million, have demanded catalysts. Twenty-five parts per million won't do, and the SCR isn't included.

So far: right frequency, right combustor, but a missing catalyst the buyer must source and permit.

**On screen:**

Texas data-center site fit:
- Ambient 15 °C → 38 °C: one unit 50 → ≈42 MW; 23 °C × ~0.7%/°C ≈ −16% · illustrative
- Swinging AI-campus load; DLE floor at 50% load; battery alongside the turbines
- LM6000: about 5 min start; bridge duty OK
- Emissions: PD DLE 25 ppm → SCR (not included, flagged) → 2–2.5 ppm, recent permits
- Scorecard: 60 Hz ✓ · DLE ✓ · SCR ✗


## Step 4: Fuel, water and wires

_Sources: D_products §2.2 (LM6000 gas supply 675 ± 20 psig; DLE modified Wobbe 40–60, ≥50 °F superheat; SPRINT ~22 gpm; 13.8 kV generator); H3_electrical §4.3–4.4 (WoodMac Q2 2025: GSU ~144 weeks, switchgear ~44 weeks); tiles C3_

Fuel first. The LM6000 needs gas at about 675 psi at the baseplate. If the Texas pipeline delivers less, the buyer needs a compressor.

The DLE combustor also needs gas within its Wobbe range and well above its dew point, so ask for the site's gas analysis. C3 showed why.

Water: SPRINT needs demineralised water, so the site needs a supply and a treatment skid, or the buyer runs without SPRINT and loses output.

Wires: the generator makes 13.8 kilovolts, but the step-up transformer isn't included. In 2025 those took around 144 weeks, which could sink a 2027 date.

Add it up: a compressor, perhaps, plus water treatment, a transformer and an SCR. That's real scope, money and time on top of the turbines.

**On screen:**

Package utility connections:
- Gas: needs 675 ± 20 psig vs site pipeline: ? (compressor skid)
- Fuel spec: DLE: modified Wobbe 40–60 · ≥50 °F superheat · site gas analysis?
- Water: SPRINT ≈22 gpm per unit · demineralised (water-treatment skid)
- Electrical: 13.8 kV → step-up transformer ≈144 weeks (2025); switchgear ≈44 weeks
- Compressor skid, water treatment and step-up transformer = buyer's extra scope ($)


## Step 5: Hours and life

_Sources: H4_diligence §2.1 (VBR: LM6000 hot section every 25,000–30,000 h, major 50,000–60,000 h [VENDOR]); H2_market_value §7 (VBR Jan 2025: LM6000 hot section €1.3–2.2 M, major €3.5–4.5 M, indicative); H4 §2.3 (LLP sheet: part number, serial, cycles since new, limit, remaining; aviation practice as model); D_products §2.2 (2010 GE doc: HPT stage-2 disk 6,200 cycles, trip factor Kt 2.67 [OLD]); tile D2_

Now life. Engine 1 is 22,000 hours past its last hot section, and LM6000 hot sections typically fall at 25,000 to 30,000 hours. The next one, at roughly 1.3 to 2.2 million euros, is close.

Further out, a major overhaul around 50,000 to 60,000 hours runs about 3.5 to 4.5 million euros. Ask where each engine sits against that too.

Engine 2 has no hours at all on the sheet. Until it does, you can't value it.

Hours aren't enough for an aero engine. Ask for the life-limited parts sheet: every disk and shaft, with cycles used and cycles left.

Starts and trips matter here. In one GE document, a trip uses up the life of more than two and a half normal cycles on a key turbine disk. D2 goes deeper.

**On screen:**

Engine life bars:
- Engine 1: 22,000 h since last hot section; next hot section ≈25,000–30,000 h: €1.3–2.2 M (indicative)
- Engine 1: major overhaul ≈50,000–60,000 h: €3.5–4.5 M
- Engine 2: no data; flagged: can't price
- LLP sheet columns: part · serial · cycles used · limit · remaining
- Example row: HPT stage-2 disk · limit 6,200 cycles (2010 GE document)
- One trip = × 2.67 cycles on that disk


## Step 6: Condition after storage

_Sources: H4_diligence §4 (Power Engineering 2018 [OLD, VENDOR] and CCJ ~2008: RH ≤40%, corrosion exponential above ~60%; preservation log contents; "new" or idle units not automatically good); D_products §2.2 (LM6000 field inspection interval: 4,000 h, 450 cycles or annually); H4 §3 (fresh independent borescope with video tied to serial); H4 §5–6 (control-system logs, bulletin compliance list, site inspection, run test, oil sample); tiles D3, D4_

These units have been idle since 2021. Stored machines corrode unless the air inside is kept dry; the usual target is 40 percent humidity or less, and corrosion speeds up sharply above 60.

So ask for the preservation log: how the units were sealed, the humidity records, and the checks on desiccant, nitrogen and heaters. No log means budget for opening inspections.

LM6000 inspection limits call for a borescope every 4,000 hours, 450 cycles or once a year, whichever comes first. After five idle years, insist on a fresh, independent borescope with video.

Pull the control-system logs to check hours, starts and trips against the seller's figures, and get the list of service bulletins done and still open.

Then send an independent inspector to the site. D3 and D4 show how to read these records and run that visit.

**On screen:**

Storage condition, 2021 → 2026:
- Humidity: OK ≤40% RH; flagged: 60%: corrosion accelerates
- Preservation log: method · humidity records · desiccant/nitrogen checks · heater checks
- Borescope: every 4,000 h, 450 cycles or annually
- Control logs: trips and alarms · service bulletins: done / open
- Inspection: independent · witnessed run test if possible · oil sample


## Step 7: What is it worth?

_Sources: H2_market_value §4 (Magica/Reuters 9 Nov 2026: Origin Partners used $1.5–1.7 M/MW, refurbished ~$1.3 M/MW [broker]; In Practise 26 Jan 2026: aeros resell for $1–1.5 M/MW [HEARSAY]; scope not stated; rule: quote only as wide, dated, sourced ranges); H2 §7 (VBR: LM6000 hot section €1.3–2.2 M); H2 §2 (IEEE Spectrum 20 Oct 2025: new LM6000 3–5 years); H3_electrical §4.4 (GSU ~144 weeks); [CALC] 2 × 50 MW × $1.0–1.7 M ≈ $100–170 M, illustrative; tile D5_

Now value, as an indicative range only. In 2026, public indications for used aeroderivatives, from one broker and one industry interview, ran from roughly 1 to 1.7 million dollars per megawatt, without saying what scope that covers. That's a very wide bracket.

From that, subtract what the buyer inherits: Engine 1's hot section, coming due soon.

Then price the missing scope separately. The SCR and the step-up transformer need their own quotes, and the transformer's lead time may matter more than its price.

On the plus side, availability is worth money. New LM6000s were quoted at three to five years in 2025, so units that can run in 2027 carry a premium.

And Engine 2 stays out of the number until it has hours and records. D5 explains how each factor moves price.

**On screen:**

Valuation waterfall (illustrative, indicative figures only):
- Start: used aero indications $1.0–1.7 M per MW (2026, broker + interview remark, scope unclear) × ≈100 MW ISO = $100–170 M range
- Down: next hot section, Engine 1: €1.3–2.2 M
- Add-on scope: SCR + CO catalyst: quote needed · GSU: quote + ≈144 weeks
- Up: available now vs new LM6000 in 3–5 years
- Engine 2 portion: unpriceable until documented


## Step 8: The reply to the broker

_Sources: H4_diligence §5 (documents to request: identity and ownership, counters, LLP sheet, borescope reports, bulletin compliance, preservation records, spares list); H2_market_value §5 (value drivers); D_products §2.2 (SPRINT erosion; liquid fuel effects via H2 §5.10)_

So the reply to the broker is a precise list, not "send more info". First: the owner's name, the signed mandate and the exact location.

Then serial numbers with nameplate photos, and hours, starts and trips for each engine since new and since its last hot section and major overhaul.

Then the life-limited parts sheet, the latest borescope video and report, and the list of service bulletins.

Then the preservation log, the history of fuel and SPRINT water use, and the full scope, exclusions and spares list.

And finally, the basis for the price and permission for an independent inspection. A serious seller answers this list quickly.

**On screen:**

Email draft, subject: LM6000 PD × 2: information request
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


## Step 9: Red flags and walk-away

_Sources: H4_diligence §8.3 (warning signs: serials not matching, reused photos, hours not reconciling with control logs, reports with no named inspector; verify documents with the issuer); §8.1 (FBI 2020 PSA: last-minute changes to wiring instructions [SNIPPET]); H2_market_value §5.1 (USP&E buyer guide: missing logbooks, hours that don't add up, high starts relative to hours [MARKETING]); H4 §8.4 (inspect before any deposit)_

Some answers end the deal. Hours that don't match the control-system logs are the first.

Missing logbooks or no borescope history means nobody can prove the condition, whatever the price.

A seller who refuses or keeps delaying an inspection is telling you something.

Verify reports and certificates with whoever issued them, using contact details you found yourself. If they can't be verified, treat them as false.

And if payment instructions suddenly change, stop. Confirm by phone with a known contact before a single dollar moves.

**On screen:**

Red flags:
- hours don't reconcile with control logs
- no logbooks or borescope history
- inspection refused or delayed
- documents can't be verified with the OEM or issuer (call the OEM service office, number found independently)
- payment changes: new wiring instructions

Verdict: walk away


## What it means for a deal

_Sources: synthesis of scenes 1–10; cross-references C1–C5, D1–D6_

Put it all on one page for your buyer.

The machine is right: a popular, well-supported engine, at 60 hertz, with DLE. That's why it's on the priority list.

But at their site it makes roughly 42 megawatts per unit, not 50, and it needs an SCR and a transformer that aren't in the offer.

Engine 1 has a hot section coming, and Engine 2 can't be valued yet. The seller chain still has to be verified.

So the honest verdict is: worth pursuing, only with the documents, an independent inspection and quotes for the missing scope. That's a useful answer after one hour.

And that's the job: seller, machine, fit, scope, life, condition, value, questions, red flags. Every offer, every time.

**On screen:**

Screening summary: LM6000 PD × 2 · screen result

| Section | Finding | Light |
|---|---|---|
| Seller | verify chain | amber |
| Machine | right model, 60 Hz, DLE | green |
| Fit | ~42 MW at site, SCR missing | amber |
| Scope | GSU missing, long lead | red |
| Condition | Engine 1 hot section due; Engine 2 undocumented | amber/red |

Verdict: proceed only with documents and inspection


## Quick check

_Sources: scenes 2, 4, 6_

Quick check. Try to answer each question before the answer appears.

Q: What should you verify before doing any engineering on an offer?

A: Who controls the equipment: the owner, the mandate and the location, confirmed through contacts you found yourself.

Q: The sheet says "up to 50 megawatts". Why won't the Texas buyer see that?

A: It's an ISO rating with SPRINT on. On a hot Texas design day, output drops by roughly 7 percent for every 10 degrees above 15 °C.

Q: Engine 1 is 22,000 hours past its hot section. How does that affect price?

A: The next hot section is close, so its indicative cost of about 1.3 to 2.2 million euros should come off the price.

That's the course. Go screen your first real offer.
