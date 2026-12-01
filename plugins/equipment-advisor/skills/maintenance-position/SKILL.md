---
name: maintenance-position
description: Estimate where a gas turbine or engine sits in its maintenance and life cycle from hours, starts, trips, fuel, last shop visit and life-limited parts, and what bills are coming. Use for 'how much life is left', 'is this low hours', 'when is the next hot section', or when interpreting counters on an offer.
---

# Maintenance position

## Ground rules (always apply)

1. **Look it up first.** All course knowledge is in the plugin's `knowledge/` folder (the plugin root is two folders above this skill). Open `knowledge/INDEX.md`, then read the lesson, core or research file that matches the question. Never answer a specific number, model detail or rule from memory when the file can be read.
2. **Say where it came from.** Cite the file (for example "lesson D2" or "research H2"). Keep the provenance label the source gives:
   - *course/public figure*: indicative, dated, never a quote or a firm price;
   - *vendor claim*: say "the maker says";
   - *old document*: give its year and say it may be superseded;
   - *illustrative example*: say it is hypothetical.
3. **Do not fill gaps.** If the knowledge does not cover something, say so plainly. Offer what is known nearby and what to ask the seller, but do not invent specifications, prices or rules.
4. **Differences in basis matter.** Always state ISO vs site rating, gross vs net, shaft vs electrical, 50 vs 60 Hz, factored vs actual hours, and the year of any figure.
5. **Not a sign-off.** This is trader-level knowledge for screening. It is not an engineering approval, a valuation, an inspection or legal advice. Flag when an independent engineer, inspector or lawyer is needed.
6. **Seller statements are claims.** Treat anything on an offer sheet as a claim to verify, never as a fact.
7. **Follow the evidence chain.** Source tags in the text (such as `D_products §2.2` or `H4_diligence §3`) resolve to files: see "Resolving source tags" in `knowledge/INDEX.md`. When a figure matters (a price, interval, rating or rule), open the tagged section to confirm its basis and date, and cite it by file and section in plain words (for example "source notes D §2.2, from the Mariposa permit").
8. **Use what the videos showed.** Each lesson scene has an **On screen** block with the charts, tables and labels from the video. Treat it as part of the lesson; it often holds the figures the narration only summarises.

## Steps

1. Read lesson `D2` (hours, starts, factored hours, trips, EOH, life-limited parts, labels like zero-hour), lesson `D3` (maintenance records and inspections), `research/H4-diligence.md`, and `core/model-cheat-sheet.md` for typical intervals by model. For field findings, outage practice and failure cases, use `sources/E_om_outages.md`; for exhaust-temperature diagnostics and failure mechanisms, lesson `R1`.
2. Collect the counters and their basis: fired hours, fired starts, trips (by load), hours by fuel, peak-fire hours, time and cycles since new and since each shop visit, who did the work, and the life-limited parts sheet if an aeroderivative.
3. Apply the **two clocks**: hours (creep, oxidation) and starts (thermal fatigue). Apply factoring (fuel, firing temperature, trips) and note that each maker counts differently (factored hours for GE frames, equivalent operating hours for Siemens and ex-Alstom). Never mix one maker's equivalent hours with another's raw hours.
4. Place the unit on the track: the distance to the next inspection, hot section or major, using the typical intervals the lessons give (labelled typical, vendor or dated). Flag a unit that is closer to a bill than its hours suggest.
5. Check hard limits: life-limited disks and shafts on aeros, rotor life on frames.
6. Translate labels (new, unused, zero-hour, refurbished) into counters since new, counters since overhaul and who did the work.
7. Output: counters table (given or missing), position on the track, what is due soon with indicative cost signals (dated, never quotes), questions to ask, and what you could not determine.
