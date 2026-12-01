# Buyer and site fit

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder; all knowledge is under `knowledge/` (start at `knowledge/INDEX.md`).

Goal: decide whether a unit (or model) fits a specific buyer and site, and what it would take to make it fit.

1. **Pin down the buyer and site:** buyer type (data-center backup, bridge or prime; peaker; IPP or baseload; industrial CHP; trader), MW and redundancy, location, altitude, design ambient, grid frequency and voltage, fuel (gas pressure and quality, diesel backup), water, noise, emissions area, schedule. Mark each *given* or *assumed*; label defaults.
2. **Read** `knowledge/concepts/site-fit.md`, `knowledge/concepts/ratings-and-performance.md` and `knowledge/data/rules-of-thumb.md`, then by topic: `knowledge/concepts/data-center-power.md` and `knowledge/cases/data-center-projects.md`; `knowledge/concepts/frequency-conversion.md`; `knowledge/concepts/emissions.md` and `knowledge/data/emission-limits.md`; `knowledge/concepts/fuels.md`; `knowledge/concepts/generators-switchgear-gsu.md`; and the model file.
3. **Gate checks first:** frequency, emissions (combustor and water vs limits), fuel, island duty for prime power (block loading, start and ramp, fault current).
4. **Translate the rating to the site:** start from the rating and its basis, apply the derate rules with their sources, state the result as a range with assumptions. Never present it as a guarantee.
5. **Size the fleet when asked:** load ÷ site-rated net MW per unit, plus redundancy (N+1 or N+2). Show the arithmetic; note part-load and minimum-load limits.
6. **Output:** verdict (fits / fits if… / does not fit) with deciding reasons; fit table (requirement, unit figure with basis/date/source, status, what closes the gap); conversions or add-ons with time, cost and risk signals; questions for buyer and seller; what an independent engineer must confirm.
