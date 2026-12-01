# Value check

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder.

Goal: say whether an asking price (or a price the user is considering) is in a plausible range, and what moves it up or down. This is a reasoned price view from dated public signals, never a valuation or a quote.

## Steps

1. **Read** lesson `D5` (all scenes, especially the **On screen** price-signal and overhaul-cost tables), `knowledge/research/H2-market-and-value.md` (§1 demand shock, §2 lead times, §3 new-equipment benchmarks, §4 used price indications and how to reconcile them, §5 what makes a used unit worth more or less), and lesson `B1` for the market map.
2. **Normalise the price.** Turn it into $/kW or $M/MW on a stated basis (ISO or site, gross or net), and list exactly what the price includes (engine only, package, generator, controls, GSU, emissions kit, spares, delivery, installation, balance of plant). Prices for different scopes are not comparable.
3. **Place it against the signals.** Compare with the dated signals in D5 and H2 §3–4 (new, used well-maintained, refurbished, fleet and installed-plant transactions). Quote each with its source, date and scope, and say how far each is from the user's case.
4. **Adjust for the value drivers** in order of weight (D5, H2 §5): remaining life and position in the maintenance cycle (use the `workflows/maintenance-position.md` logic: a unit just before a hot section or major is worth the fresh-unit price minus the coming shop visit); completeness; combustor and emissions configuration; frequency; model popularity, vintage and OEM support; documentation; location, dismantling and shipping; warranty; lead-time premium in today's market.
5. **Output:**
   - one-line view: low / in range / high / cannot tell, and why;
   - the normalised price and its scope;
   - the signals used (source, date, scope) and the adjustments, as a short table;
   - what would change the view (the facts to get from the seller);
   - a reminder that this is an indicative, dated view and not a valuation; recommend a professional appraisal or independent engineer for a real decision.
