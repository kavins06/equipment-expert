# Screen an offer

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder; all knowledge is under `knowledge/` (start at `knowledge/INDEX.md`).

Goal: turn an offer into a fast pursue / pursue only if… / pass view with specific questions.

1. Read `knowledge/checklists/offer-screening.md`, the model file for the unit (`knowledge/models/`), and `knowledge/checklists/red-flags-and-scams.md`. The worked example in `knowledge/cases/transactions-and-offers.md` shows the full method on a real offer.
2. **Extract** every field: model and variant, rating and its basis, frequency, voltage, fuel and combustor, year, hours, starts, trips, last major work and who did it, location and possession, scope included and excluded, documents offered, price and its basis and scope, seller and chain. Mark each *given*, *vague* or *missing*.
3. **Gate checks first** (any can end the screen): frequency vs buyer (`knowledge/concepts/frequency-conversion.md`), rating basis, package vs bare engine, serial numbers matching across engine, generator and package, origin and export constraints, seller's possession and title (`knowledge/concepts/deal-mechanics-and-risk.md`).
4. **Condition and life:** apply `workflows/maintenance-position.md`. Do not accept hours alone.
5. **Scope:** apply `workflows/check-package-scope.md`; price each gap as a long-lead purchase (`knowledge/data/lead-times.md`).
6. **Value:** apply `workflows/value-check.md` (signals in `knowledge/data/prices.md`). Indicative and dated, never a quote.
7. **Fit**, if a buyer is known: apply `workflows/buyer-fit.md`.
8. **Output:** one-line verdict with the two or three reasons; a field table (value, given/vague/missing, why it matters); red flags; the questions to send, ordered by importance (`workflows/seller-questions.md`); what the buyer's engineer will ask for first; assumptions and what you could not verify.
