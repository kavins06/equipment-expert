# Compare offers

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder.

Goal: put two or more offers on the same basis and rank them for a stated buyer.

## Steps

1. For **each offer**, run the extraction and gate checks of `workflows/screen-offer.md` (steps 2–3) and note what is given, vague or missing.
2. **Normalise** every offer to one basis: rating at ISO and, if the buyer's site is known, at site (per `workflows/buyer-fit.md` step 4); net vs gross; frequency; price per kW on the same scope; counters (hours, starts, trips) on the same basis (factored vs actual; each maker counts differently, lesson D2).
3. **Scope gaps:** for each offer, list what the buyer would still need to buy (per `workflows/check-package-scope.md`) and the long-lead items. Add the cost and time of the gaps to the offer before comparing prices.
4. **Life and value:** place each unit on its maintenance track (`workflows/maintenance-position.md`) and adjust for coming shop visits (`workflows/value-check.md` step 4).
5. **Risk:** seller chain, documents, origin, payment terms (lesson D6, `knowledge/research/H4-diligence.md` §8).
6. **Output:**
   - a side-by-side table (rows: model and variant, rating and basis, Hz, combustor, year, hours and starts, last major work, scope, gaps, location, price and $/kW on the same scope, documents, red flags);
   - ranking for the stated buyer, with the two or three reasons that decide it;
   - what would change the ranking, and the questions to send each seller.
