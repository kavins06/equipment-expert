# Compare offers

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder; all knowledge is under `knowledge/` (start at `knowledge/INDEX.md`).

1. For each offer run `workflows/screen-offer.md` steps 2–3 (extraction and gate checks).
2. **Normalise** all offers: rating at ISO and at the buyer's site if known; net vs gross; frequency; price per kW on the same scope; counters on the same basis.
3. Add each offer's **scope gaps** (`workflows/check-package-scope.md`) and coming shop visits (`workflows/maintenance-position.md`) to its effective price.
4. Weigh **risk**: seller chain, documents, origin, payment terms (`knowledge/concepts/deal-mechanics-and-risk.md`, `knowledge/checklists/red-flags-and-scams.md`).
5. **Output:** side-by-side table (model and variant, rating and basis, Hz, combustor, year, hours and starts, last major work, scope, gaps, location, price and $/kW same scope, documents, red flags); ranking for the stated buyer with deciding reasons; what would change the ranking; questions for each seller.
