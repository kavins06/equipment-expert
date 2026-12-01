# Buyer and site fit

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder.

Goal: decide whether a unit (or a model) fits a specific buyer and site, and what it would take to make it fit.

## Steps

1. **Pin down the buyer and the site.** Collect what the user gives: buyer type (data center backup, bridge or prime; utility peaker; IPP or baseload; industrial CHP; trader), MW needed and redundancy, site location, altitude, design ambient temperature, grid frequency and voltage, fuel available (pipeline gas pressure and quality, diesel backup), water, noise limits, emissions permit area, schedule. Mark each as *given* or *assumed*; use stated defaults (ISO conditions, 60 Hz US) only when labelled.
2. **Read** lesson `C5` (site fit) and `A4` (datasheet numbers, hot day, altitude, gross vs net), then by topic:
   - data-center buyers: lesson `C1`, `knowledge/research/H5-data-centers.md` (§1 prime, bridge, backup; §3 AI load swings; §4 island mode and block loading; §5 N+1; §7 recips vs turbines; §8 real projects);
   - frequency: lesson `C4` and `knowledge/research/H3-electrical.md`;
   - emissions and permits: lesson `C2`, `knowledge/sources/B_emissions.md`, and real permit limits in `knowledge/sources/C_permits_case_studies.md`;
   - fuel: lesson `C3`;
   - electrical interconnection and GSU: lessons `A5`, `B8`.
3. **Gate checks first** (any one can end it): frequency (a 50 Hz direct-drive frame is effectively not convertible; see C4 options and time, cost, risk); emissions (SAC/water injection vs DLE vs SCR against the permit area's limits); fuel (gas pressure, quality, dual fuel); island duty for prime power (block loading, start and ramp, fault current).
4. **Translate the rating to the site.** Start from the rating and its basis (ISO, gross or net, year), apply the hot-day and altitude effects the lessons give (A4, C5 and their On screen figures), and state the result as a range with its assumptions. Never present a derated figure as a guarantee.
5. **Size the fleet when asked.** Units needed = load ÷ site-rated net MW per unit, plus redundancy (N+1 or N+2 per C1 and H5 §5). Show the arithmetic and note part-load efficiency and minimum-load limits (C5).
6. **Output:**
   - verdict: fits / fits if… / does not fit, with the two or three deciding reasons;
   - a fit table: requirement, unit's figure (basis, year, source), fit status, what closes the gap;
   - the conversions or add-ons needed (gearbox, generator swap, SCR, inlet chilling, fuel compressor, GSU) with the time, cost and risk signals the knowledge gives (dated, never quotes);
   - questions for the buyer and for the seller;
   - what an independent engineer must confirm.
