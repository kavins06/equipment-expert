# Compare models

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder; all knowledge is under `knowledge/` (start at `knowledge/INDEX.md`).

1. Read the model file for each model (`knowledge/models/`) and its rows in `knowledge/data/model-ratings.md`. For a technology-level comparison (aero vs frame vs recip vs fuel cell), read `knowledge/concepts/technology-selection.md`.
2. Put every model on the **same basis** (ISO or site, net or gross, 50 or 60 Hz, edition year). If the sources use different bases, show both and say so.
3. Compare: output band, efficiency or heat rate, start and ramp, part load and turndown, combustor and NOx (and water use), fuel flexibility, maintenance intervals and life-limited parts, package and what is usually missing, mobility, fleet size and support, price signals (`knowledge/data/prices.md`), typical buyers and real projects.
4. **Fit** by use case (data-center bridge or prime, peaker, IPP or baseload, industrial CHP) using `knowledge/concepts/data-center-power.md` and `knowledge/concepts/site-fit.md`.
5. Output: a compact comparison table, then a recommendation by use case, then what the knowledge does not cover. Mark vendor claims as claims.
