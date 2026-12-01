---
id: D2
title: "Hours, starts and life"
video_duration: "9:23"
type: course-lesson
---

# D2: Hours, Starts and Life

_Fired versus factored hours, starts and trips, life-limited parts, and what "new", "unused" and "zero-hour" really mean_

Low hours" is the most common claim on an offer sheet, and on its own it tells you very little.
By the end of this video you'll know how turbines really use up their life, and how to estimate how much is left before the next big bill.

## Same name, different lives

_Sources: D_products §2.2 (ORAP operating profiles, 12 months to Jan 2010: LM2500 135 units avg 5,014 h, 37 starts; LM6000 257 units avg 2,945 h, 106 starts; LMS100 11 units avg 1,308 h, 175 starts)_

Here's how three of GE's aeroderivative fleets were actually used, from a 2010 reliability survey.

The average LM2500 ran about 5,000 hours a year with 37 starts. The average LM6000 ran about 2,900 hours with 106 starts. The LMS100s ran about 1,300 hours, but started 175 times.

Some machines run steadily for days. Others start and stop every day to chase peaks.

Those two lives wear a turbine in different ways, which is why hours alone can't tell you how much life is left.

**On screen:**

Fleet operating profiles (ORAP, 12 months to Jan 2010):

| Model | Units | Hours / year | Starts / year |
|---|---|---|---|
| LM2500 | 135 | 5,014 h | 37 |
| LM6000 | 257 | 2,945 h | 106 |
| LMS100 | 11 | 1,308 h | 175 |

Scatter plot, hours vs starts: peaking ↖ … base load ↘

hours ≠ life


## Two clocks

_Sources: H4_diligence §1.3 (base-load running wears hot parts by creep, oxidation and corrosion; starts and stops wear them by thermal-mechanical fatigue; GE counts hours and starts separately, whichever limit is reached first, GER p.5)_

Think of every hot part as having two clocks: one counts hours, the other counts starts.

Running steadily at high temperature slowly stretches and eats the metal. Engineers call that creep, oxidation and corrosion. The hours clock tracks it.

Every start and stop heats the parts and cools them again. That cycling cracks metal by fatigue, and the starts clock tracks it.

GE counts both, and the inspection falls due when either clock hits its limit, whichever comes first.

**On screen:**

Two clocks on a hot blade:
- hours clock (steady hot running): creep · oxidation · corrosion
- starts clock (hot-cold cycles): thermal fatigue, crack at the blade root
- whichever comes first


## Which hours?

_Sources: H4_diligence §1.3 (ask for fired hours, fired starts since each inspection), §2.3 (TSN, CSN tracking in aviation LLP records), §5 (counters since new and since each inspection); H2_market_value §5.1 (package vs engine hours)_

First, pin down which hours you're being quoted. Fired hours count only time with a flame in the combustor. That's the number that wears hot parts.

Package hours and engine hours can differ, as D1 showed. Always ask which serial number the hours belong to.

Aviation gives us useful labels: time since new, time since overhaul, and cycles since new. Ask for the same on an aeroderivative.

The question that matters is never just "how many hours?" It's how many fired hours and starts since new, and since each major shop visit.

**On screen:**

Hour counters:
- operating hours (rotor turning) vs fired hours (flame lit; lower)
- package hours vs engine hours
- TSN · time since new · TSO · time since overhaul · CSN · cycles since new
- Ledger: since new · since last major · since last HGP / hot section


## Factored hours

_Sources: H4_diligence §1.3 (maintenance factor MF = factored ÷ actual; fuel severity 1.0 gas, 1.5 distillate, 2–3 crude, 3–4 residual; 100 °F overfiring ≈ factor of 6 for B/E class, GER worked example); H2_market_value §5.1 (GE Vernova: LM intervals halved when running on diesel, CCJ 2025)_

Makers then adjust the hours for how hard the machine was run. GE calls the result factored hours, and the multiplier the maintenance factor.

Fuel is the first adjustment. On a GE frame, natural gas counts one for one, but every hour on distillate oil counts as one and a half.

Running hotter than normal, called peak firing, costs much more. In GE's formula for B and E class frames, firing 100 °F hotter makes each hour count about six times.

Aeroderivatives work the same way: GE says LM-engine intervals are halved on diesel. So ask for hours by fuel, and peak-fire hours.

**On screen:**

actual hours × maintenance factor = factored hours
- Fuel: gas ×1.0 · distillate ×1.5 · crude ×2–3 · residual ×3–4
- Peak firing: +100 °F firing → ×6
- LM intervals halved on diesel


## Starts and trips

_Sources: H4_diligence §1.3 (trip severity 8:1 from 80–100% load, 10:1 from peak, 2:1 from full-speed-no-load, GER Figure 19; worked example 145 starts, 5 peaking-fast starts, 20 base-load trips → starts-based MF 1.8); D_products §2.2 (LM6000 HPT stage-2 disk 6,200 cycles, trip factor Kt 2.67)_

Starts get factored too. A gentle start and stop counts as one. A fast start counts as more.

Trips are the expensive ones. On GE frames, a trip from 80 to 100 percent load uses up about eight starts' worth of hot-section life, and a trip from peak load about ten.

In GE's worked example, a unit with 145 normal starts, five fast starts and 20 trips a year ends up with a factor of 1.8. Its hot-section interval is nearly halved, mostly by the trips.

Aeros count trips the same way. On an LM6000, one trip costs the second-stage turbine disk 2.67 normal cycles. So always ask for the trip history, by load.

**On screen:**

factored starts:
- trip from 80–100% load ×8 · peak-load trip ×10 · no-load trip ×2
- Example year: 145 normal starts · 5 fast starts · 20 trips → maintenance factor 1.8 (life about halved)
- LM6000: trip = 2.67 cycles (HPT stage-2 disk)


## One clock instead of two: EOH

_Sources: H4_diligence §1.3 (EOH alternative used by other OEMs and the ex-Alstom fleet), §1.2 (TWI: each OEM counts equivalent hours differently), §2.1 (OGT-800/SGT-800 up to 60,000 EOH between majors, OEM marketing); G_products_supplement §2.6 (SGT-800 up to 60,000 EOH); D_products §4.4 (Siemens HL 33,000 EBH / 1,250 ES)_

Other makers fold both clocks into one. Siemens and the former Alstom fleet convert every start into a number of equivalent hours, and add them up as equivalent operating hours, or EOH.

Siemens markets its SGT-800 at up to 60,000 equivalent hours between major overhauls.

Its big HL frames are quoted at 33,000 equivalent base-load hours, or 1,250 equivalent starts.

The catch: each maker counts differently. So never compare one seller's "equivalent hours" with another's raw hours. Ask for the raw counters and do the conversion with the maker's rules.

**On screen:**

EOH · equivalent operating hours (starts counted as hours on one clock):
- SGT-800: up to 60,000 EOH between majors (vendor claim)
- Siemens HL: 33,000 EBH / 1,250 equivalent starts
- each OEM counts differently


## Where is it in its cycle?

_Sources: H4_diligence §1.2 (GER-3620P Figure 36: 7F.03 CI/HGP/major 24,000/24,000/48,000 factored hours, 900/900/2,400 starts; 7HA.01 25,000/25,000/50,000, 900/900/1,800), §2.1 (LM6000 hot section 25,000–30,000 h, major 50,000–60,000 h, VBR, vendor, typical); G_products_supplement §2.4 (Baker Hughes LM6000 HGP 25,000 h, major 50,000 h); H2_market_value §5.1 (GE: ~25,000 h hot section, ~48,000 h overhaul for LM engines)_

Now put the factored numbers on a map of the maintenance cycle. On a GE 7F.03 frame, the combustion and hot gas path inspections fall at about 24,000 factored hours, and the major at 48,000.

On a 7HA.01 it's about 25,000 and 50,000 hours. Each also has a starts limit, and whichever comes first sets the date.

Aeroderivatives are typically about 25,000 to 30,000 hours to a hot section, and about 50,000 to 60,000 to a major overhaul. Treat those as typical figures, not guarantees.

So place the unit on its track. One sitting at 23,000 hours is about to need a hot section, which one overhaul consultant's table, published in early 2025, puts at roughly 1.3 to 2.2 million euros for an LM6000.

The same engine just after its hot section is worth much more. D5 puts numbers on that difference.

**On screen:**

Life track, 0 to 50,000 h (factored hours):

| Model | CI | HGP | Major |
|---|---|---|---|
| 7F.03 | 24k · 900 starts | 24k · 900 starts | 48k · 2,400 starts |
| 7HA.01 | 25k | 25k | 50k |

- LM6000: hot section ≈ 25–30k · overhaul ≈ 50–60k
- LM2500-class: HGP 25k · major 50k
- Unit at about 23,000 h on the LM6000 track: hot section due soon (flagged); just after the station: fresh hot section


## Parts with hard limits

_Sources: D_products §2.2 (LM6000PC time-limited components: life counted in cycles; full, partial and trip cycle definitions; HPT stage-2 disk 6,200, HPT stage-1 10,100, LPC stage 0–4 disks 20,000 cycles; each part tracked by part number and serial; 2010 document, old); H4_diligence §2.3 (LLPs, back-to-birth records, TSN/CSN; LLP sheet is a sensible request, not an industrial standard), §1.2 (GE baseline rotor inspection 5,000 fired starts for B, E and F class; GE asks to be contacted 1–2 years before rotor end of life)_

Some parts don't get inspected and repaired. They simply expire. In aeroderivatives, the spinning disks and shafts have hard limits counted in cycles: one cycle is a start, a run to load, and a stop.

On an LM6000, GE listed the second-stage turbine disk at 6,200 cycles, and other disks at 10,000 to 20,000. When a part reaches its limit, it's scrapped, however good it looks.

So for any aero, ask for a life-limited parts sheet: each disk and shaft, its serial number, cycles used, its limit, and what's left. Airlines demand this record back to the part's birth.

Heavy frames have a rotor life too. GE's baseline rotor inspection for B, E and F class is at 5,000 fired starts, and GE wants to hear from owners a year or two before the end.

**On screen:**

LM6000 rotor, life-limited disks (full cycle: start → load → stop):
- HPT stage-2 disk 6,200 cycles
- HPT stage-1 disk 10,100
- LPC disks 20,000

LLP sheet columns: part no. · serial · CSN · limit · remaining
Heavy frame: rotor inspection: 5,000 fired starts (GE B, E, F class)


## New, unused, zero-hour, refurbished

_Sources: H4_diligence §4.3 (a "new, never-run" or "zero-hour" unit that has sat for years is not automatically as good as new; ask for the preservation log), §8.2 (no mandatory disclosure standards for used-turbine sellers), §2.3 (TSN/CSN); H2_market_value §5.2 (OEM depot overhaul vs independent shop vs "as removed" are very different propositions)_

Now the labels. New should mean factory-fresh, with an OEM warranty that hasn't started or has just started.

Unused means it has never run, but it may have sat in a yard for years. It has no hours, but it does have an age, and its storage matters. D4 covers that.

Zero-hour usually means zero hours since an overhaul, not since new. The engine may have 40,000 hours behind it and a fresh shop visit. That can be a good unit, but ask what was replaced and what was only inspected.

Refurbished can mean anything from an OEM depot overhaul to a wash and a coat of paint.

No law or standard defines these words for used turbines. So always translate the label into counters since new, counters since overhaul, and who did the work.

**On screen:**

Status terms (TSN / TSO):

| Status | TSN / TSO | Note |
|---|---|---|
| new | 0 / – | factory-fresh |
| unused | 0 / – | years in storage; humidity |
| zero-hour | TSN 40,000 h · TSO 0 h | |
| refurbished / overhauled | ? | who did the work? OEM depot · independent shop · as removed |

words < records


## Screening a "low hours" claim

_Sources: H4_diligence §1.3 (trip severity on GE frames; "a peaker with many trips can be 'older' than its hours suggest"); D_products §2.2 (LM6000 trip factors on disks, e.g. Kt 2.67); H2_market_value §5.1 (USP&E: high starts relative to hours is a reason to ask questions); [illustrative example: the counter values are hypothetical, chosen to show the method]_

Let's screen a claim. A seller offers an LM6000 PD with 18,000 hours and calls it low hours. These counters are illustrative, to show the method.

You ask for the counters. It has 2,400 fired starts, 30 trips from full load, no liquid-fuel hours, and no hot section yet.

That's a peaker's life: about seven and a half hours per start, plus a lot of trips, and trips are hard on hot parts.

So it's older than its hours suggest, and its first hot section may come sooner than the hours alone would say.

Your next questions write themselves: the trip history by load, the life-limited parts sheet, and when the maker or depot says the next shop visit is due.

**On screen:**

Offer: LM6000 PD · 18,000 h · low hours
- Returned data: fired starts 2,400 · trips at full load: 30 · liquid fuel: 0 h · last hot section: never
- Each of the 30 trips counts as eight starts: trips = severe on hot parts
- Life-track marker moves from 18,000 h toward the hot-section station: older than it looks
- Ask for: trip history by load · LLP sheet · next shop visit due?


## What it means for a deal

_Sources: synthesis of scenes 1–10; H4_diligence §9 (key takeaways 1–3)_

What does this mean for a deal? First, never accept hours alone. Ask for fired hours, fired starts and trips by load, since new and since the last shop visit, and the hours on liquid fuel.

Second, place the unit on its maintenance track. How far is it from the next hot section or major? That distance is a big part of its price.

And match the wear to the buyer. A data center running near base load burns hours; a utility peaker burns starts. The same unit can be well matched to one and costly for the other.

Third, check the hard limits: the life-limited parts sheet on an aero, and the rotor life on a frame. A part at its limit has to be replaced, however good it looks.

Next, we'll open the maintenance file itself: inspections, borescope reports and bulletins, and how to spot the gaps.

**On screen:**

Deal cards:
1. Ask for both clocks (fired hours + starts + trips, since new and since last shop visit)
2. Place it on the track (distance to next hot section / major); buyers: data center: many hours · peaker: many starts
3. Check the hard limits (LLP sheet, rotor life)

Next: D3 · Maintenance records and inspections


## Quick check

Quick check. Try to answer each question before the answer appears.

Why do makers count starts as well as hours?

Hours wear hot parts by creep and oxidation, while starts wear them by thermal fatigue. Either can set the next inspection.

On a GE frame, roughly how many normal starts is one full-load trip worth?

About eight.

A seller calls an engine "zero-hour". What should you ask?

Zero hours since what? Ask for the time and cycles since new, since the overhaul, and who did the work.

That's hours, starts and life. See you in the next video.
