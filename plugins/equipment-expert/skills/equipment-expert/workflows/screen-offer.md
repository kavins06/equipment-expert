# Screen an offer

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder.

Goal: turn an offer into a fast go / ask-more / pass view with specific questions.

## Steps

1. Read `knowledge/core/offer-screening-checklist.md`, lesson `E2`, lesson `D1`, and lesson `D5`. Read `D2`, `D3`, `D4` and `D6` for the areas the offer touches.
2. **Extract** from the offer: model and variant, rating and its basis (ISO or site, gross or net), frequency (50 or 60 Hz), voltage, fuel and combustor type, year, hours, starts, trips, last major work, location, what is included (scope), documents offered, price and its basis. Mark each field *given*, *vague* or *missing*.
3. **Gate checks first** (they can end the screen): frequency vs buyer, ratings on the right basis, package vs bare engine, whether engine, generator and package serial numbers match, origin and export constraints.
4. **Condition and life**: use the `workflows/maintenance-position.md` logic (both clocks, factored hours, trips, life-limited parts). Do not accept hours alone.
5. **Scope and gaps**: use the `workflows/check-package-scope.md` logic. Price each gap as a long-lead purchase for the buyer.
6. **Value signals**: what drives price per lesson D5 (including its **On screen** price-signal and overhaul-cost tables) and `knowledge/research/H2-market-and-value.md`. Treat any price as an indicative, dated signal, never a quote.
   - For permit-related questions (hours caps, NOx limits, who holds the permit), compare against the real permits in `knowledge/sources/C_permits_case_studies.md` and lesson E1.
7. **Output**:
   - one-line verdict (pursue / pursue only if... / pass) with the two or three reasons;
   - a table of fields: value, status (given / vague / missing), why it matters;
   - red flags;
   - the exact questions to send the seller, ordered by importance;
   - what the buyer's engineer will ask for first.
8. State assumptions and anything you could not verify. Do not invent missing values.
