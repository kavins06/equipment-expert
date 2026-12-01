# Value check

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder; all knowledge is under `knowledge/` (start at `knowledge/INDEX.md`).

Goal: say whether a price is plausible and what moves it. A reasoned, dated view, never a valuation or a quote.

1. Read `knowledge/concepts/value-and-pricing.md`, `knowledge/data/prices.md`, `knowledge/concepts/market-2024-2026.md`, `knowledge/data/lead-times.md`, and the model file's "Fleet, market and value" section.
2. **Normalise** the price to $/kW or $M/MW on a stated rating basis, and list exactly what it includes (engine only, package, generator, controls, GSU, emissions kit, spares, delivery, installation, balance of plant).
3. **Place it** against the price signals of the same scope, quoting each with source, date and scope, and saying how far each is from this case.
4. **Adjust** for the value drivers in their order of weight (from the concept file): remaining life and position in the maintenance cycle (`workflows/maintenance-position.md`; a unit before a shop visit is worth the fresh-unit price minus the coming bill), completeness, combustor and emissions, frequency, model popularity and OEM support, documentation, location and logistics, warranty, lead-time premium.
5. **Output:** one-line view (low / in range / high / cannot tell) and why; normalised price and scope; a table of signals and adjustments; facts that would change the view; reminder that this is not a valuation.
