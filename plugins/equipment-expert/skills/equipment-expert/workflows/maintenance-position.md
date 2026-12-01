# Maintenance position

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder; all knowledge is under `knowledge/` (start at `knowledge/INDEX.md`).

1. Read `knowledge/concepts/maintenance-and-life.md`, `knowledge/data/maintenance-intervals.md`, the model file's "Maintenance and life" section, and `knowledge/concepts/records-and-inspections.md`. For failure mechanisms and exhaust-temperature diagnostics, see `knowledge/concepts/gas-turbine-principles.md` and `knowledge/cases/engineering-failure-cases.md`.
2. Collect the counters and their basis: fired hours, fired starts, trips by load, hours by fuel, peak-fire hours, time and cycles since new and since each shop visit, who did the work, life-limited parts sheet (aeros), last borescope.
3. Apply the **two clocks** (hours: creep and oxidation; starts: thermal fatigue) and the maker's counting method (factored hours for GE frames, equivalent operating hours for Siemens and ex-Alstom, fired hours with no start multiplier for the LMS100, etc.). Never mix one maker's equivalent hours with another's raw hours.
4. Place the unit on its track: distance to the next inspection, hot section or major, using the intervals for that model (basis and date). Flag a unit closer to a bill than its hours suggest (trips, diesel, peak firing, starts-limited).
5. Check hard limits: life-limited disks and shafts on aeros, rotor life on frames.
6. Translate labels (new, unused, zero-hour, refurbished, overhauled) into counters since new, since overhaul, and who did the work.
7. Output: counters table (given or missing), position on the track, what is due soon with cost signals from `knowledge/data/prices.md` (dated, never quotes), questions to ask, what you could not determine.
