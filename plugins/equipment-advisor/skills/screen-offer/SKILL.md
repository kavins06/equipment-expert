---
name: screen-offer
description: Screen a used power-equipment offer, broker sheet or listing (gas turbine, genset, package) and produce a prioritized list of what is solid, what is missing, red flags and the questions to send the seller. Use when the user pastes or describes an offer, asks 'is this worth pursuing', or wants a screening checklist.
---

# Screen an offer

Goal: turn an offer into a fast go / ask-more / pass view with specific questions.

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

1. Read `knowledge/core/offer-screening-checklist.md`, lesson `E2`, lesson `D1`, and lesson `D5`. Read `D2`, `D3`, `D4` and `D6` for the areas the offer touches.
2. **Extract** from the offer: model and variant, rating and its basis (ISO or site, gross or net), frequency (50 or 60 Hz), voltage, fuel and combustor type, year, hours, starts, trips, last major work, location, what is included (scope), documents offered, price and its basis. Mark each field *given*, *vague* or *missing*.
3. **Gate checks first** (they can end the screen): frequency vs buyer, ratings on the right basis, package vs bare engine, whether engine, generator and package serial numbers match, origin and export constraints.
4. **Condition and life**: use skill `maintenance-position` logic (both clocks, factored hours, trips, life-limited parts). Do not accept hours alone.
5. **Scope and gaps**: use skill `check-package-scope` logic. Price each gap as a long-lead purchase for the buyer.
6. **Value signals**: what drives price per lesson D5 (including its **On screen** price-signal and overhaul-cost tables) and `research/H2-market-and-value.md`. Treat any price as an indicative, dated signal, never a quote.
   - For permit-related questions (hours caps, NOx limits, who holds the permit), compare against the real permits in `sources/C_permits_case_studies.md` and lesson E1.
7. **Output**:
   - one-line verdict (pursue / pursue only if... / pass) with the two or three reasons;
   - a table of fields: value, status (given / vague / missing), why it matters;
   - red flags;
   - the exact questions to send the seller, ordered by importance;
   - what the buyer's engineer will ask for first.
8. State assumptions and anything you could not verify. Do not invent missing values.
