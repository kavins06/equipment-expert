# Knowledge base conventions

The knowledge base in `plugins/equipment-expert/skills/equipment-expert/knowledge/` is what the Equipment Expert skill reads to act as an expert power-equipment trader. It was rebuilt from first principles out of the Power Equipment Trader's Course (28 video lessons, an engineering reference course, five research notes and seven study notes on the original public documents): restructured around machines, concepts, data, cases and checklists, merged, deduplicated and reconciled, with every figure traced to its original document.

Follow these conventions when you add or change knowledge, so the skill keeps working.

## How to update

- **A new or changed figure:** put it in its canonical home (table below), in the figure format, with its original source and trust label. Add the document to `sources.md` if it is new. If it contradicts an existing figure, keep both and record the resolution in the file's "Conflicts and gaps" and in `conflicts-and-gaps.md`.
- **A new model family:** add `models/<maker>-<family>.md` using the model template, add its rows to `data/model-ratings.md`, and add it to `INDEX.md` (file catalog and entity index).
- **A new topic:** add `concepts/<topic>.md` using the concept template, link it from `INDEX.md` question routing, and add new terms to `glossary.md`.
- **Keep the headings.** The skill's playbooks and the index rely on the template headings.
- **Check:** every link resolves, every file has front matter, no figure without basis, date, source and label.

## Principles

1. **Organise by what an expert knows, not by lesson.** A fact about the LM6000's NOx belongs in the LM6000 file and the emissions concept, not in "lesson C2".
2. **Explain from first principles.** For concepts: what it is, why it physically/commercially works that way, how big the effect is (numbers), what it means for a deal, how people get it wrong.
3. **Every fact, nothing invented.** Keep every number, name, date and example from your inputs that falls in your domain. Never add a figure that is not in the inputs. If you add standard engineering explanation that no input states, mark it `[general-practice]`.
4. **Dense and precise, not chatty.** Write for an AI reader: tables for figures, short declarative sentences, no narration voice ("in this video", "you'll see"), no filler. Plain words first, then the precise term.
5. **Reconcile, don't hide.** When inputs disagree, give both with sources and dates and say which to trust and why. Record it under "Conflicts and gaps".
6. **Neutral audience.** Write for any trader. Never "your sourcing list", "IRG", or the course author's private business. The phrase "priority models" may be used for: GE LM6000 PD/PF, LM2500 family/TM2500, Siemens SGT-800, SGT-600/700, Solar Titan 250/350, heavy-duty frames 400 MW+, Wärtsilä 34SG and Bergen recips, other 10–60 MW units; typical buyer preferences: 60 Hz, new/zero-hour or documented used, simple cycle, DLE where required, no Chinese-made equipment.

## Figure format (mandatory)

Every figure states value + unit + basis + date + source + trust label:

`45.4 MW net, ISO, 60 Hz — GE Vernova Gas Power catalog, 10/2025 [OEM]`

- **Basis** where relevant: ISO vs site (with conditions), gross vs net vs shaft, 50 vs 60 Hz, LHV vs HHV, fired vs factored hours, simple vs combined cycle, installed vs equipment-only scope.
- **Source:** name the ORIGINAL document in short form (publisher, title or type, date, page if the input gives one), e.g. `Mariposa FDOC, BAAQMD, 2010, p.12`, `Reuters, Nov 2026`, `GE GER-3620P, 2021`. Resolve note keys (`MEP-FDOC`, `CAT`, `SE19`, `GEV25`) using the key tables in the notes and the cheat-sheet. If the input only gives a course tag, follow it into the research/source note to find the original; if you still cannot, write `course research note H2 §4` as the source.
- In tables, put source and label in their own columns.

## Trust labels (use exactly these)

| Label | Meaning |
|---|---|
| `[OEM]` | Manufacturer datasheet, catalog, factsheet, press release (current) |
| `[OEM-old]` | Manufacturer document 2019 or earlier, may be superseded |
| `[permit]` | Regulatory filing or permit (CEC, BAAQMD, SDAPCD, NMED, etc.): strong for that plant |
| `[gov]` | Government or agency report (EPA, DOE, NETL, EIA, FTC) |
| `[independent]` | Academic, engineering body, insurer, standards, independent engineering firm |
| `[trade-press]` | Industry press and news (Reuters, POWER, Utility Dive, CCJ, Turbomachinery Mag) |
| `[analyst]` | Market analysts (Wood Mackenzie, SemiAnalysis, Aurora, S&P) |
| `[broker]` | Broker, dealer, reseller or seller statement: a claim |
| `[vendor-claim]` | Marketing claim by a supplier not yet proven in service |
| `[course-synthesis]` | The course author's reasoning or synthesis, not a document |
| `[general-practice]` | Standard engineering knowledge not stated by a source |
| `[unverified]` | Single weak source, decoded/garbled text, or flagged doubtful |
| `[illustrative]` | Hypothetical example, not real data |

## File templates

All files start with YAML front matter:

```
---
id: <path without .md, e.g. models/ge-lm6000>
title: <title>
type: concept | model | data | case | checklist
covers: [short list of topics/models for search]
as_of: <latest date of figures in the file, e.g. 2026-11>
related: [other ids]
---
```

### Concept file (`concepts/*.md`)
```
# <Title>
## Key facts            (8–20 bullets: what an expert knows cold, each with its figure and source)
## How it works         (first-principles explanation, subsections as needed)
## Figures              (tables of all relevant numbers, with basis, date, source, label)
## What it means for a deal   (implications, rules of thumb, how it moves value or fit)
## Traps and red flags  (how it is misread on offer sheets; seller tricks)
## Questions to ask     (specific, checkable)
## Conflicts and gaps
## Sources              (list of original documents cited in this file, with dates)
```

### Model file (`models/*.md`)
```
# <Maker> <family>
## At a glance          (one table, one row per variant/rating: MW + basis, Hz/drive, efficiency or heat rate, combustor + NOx, start time, role, source, label)
## Identity and variants   (lineage, how to tell variants apart, naming traps, renames)
## Design and package   (shaft layout, speed, gearbox, generator, package contents, footprint/weight, mobile vs stationary)
## Performance details  (site/hot-day figures, SPRINT/water injection, part load, ramp, turndown)
## Emissions and fuel
## Maintenance and life (intervals with basis, life-limited parts, lease engines, known issues and bulletins)
## Fleet, market and value   (units sold, support status, price signals, demand)
## Buyers and real projects  (data centers, peakers, plants using it)
## Trader's checklist   (what to verify, what to ask, red flags specific to this family)
## Conflicts and gaps
## Sources
```

### Data file (`data/*.md`): one or more tables with every row carrying basis, date, source, label; a short "How to use" note above; a "Conflicts and gaps" section.

### Case file (`cases/*.md`): one file per group of cases; for each case: what it is, equipment, figures, what happened, lessons for a trader, sources.

### Checklist file (`checklists/*.md`): ordered, checkable items, each with "why it matters" and a link to the concept or model file that explains it.

## Cross-references and canonical homes

Each kind of fact has ONE canonical home. Other files may restate a figure briefly (same value, same source) but should link to the home: `see [models/ge-lm6000](../models/ge-lm6000.md#maintenance-and-life)`.

| Fact | Canonical home |
|---|---|
| Model ratings, intervals, variants, package specifics | the model file |
| Price signals, lead times | `data/prices.md`, `data/lead-times.md` |
| Generic maintenance intervals by class, inspection types | `concepts/maintenance-and-life.md` and `data/maintenance-intervals.md` |
| Permit emission limits of real plants | `cases/us-peaker-and-cc-plants.md` + `data/emission-limits.md` |
| Data-center projects | `cases/data-center-projects.md` |
| Term definitions | `glossary.md` (built later; you may define terms inline too) |

## Style reminders

- Units: MW, kW, MWe, MVA, kV, rpm, °C (add °F when the source gives it), Btu/kWh and kJ/kWh as given, ppm (state O₂ correction, e.g. ppmvd @15% O₂, when given), $/kW, $M/MW.
- Dates as YYYY or MM/YYYY; say "as of" for market facts.
- Headings exactly as in the templates (the playbooks and the index rely on them). Add subsections freely.
- No emojis. No marketing adjectives. Keep sentences short.
- Do not cite course lessons as sources; cite the original document. Use `[course-synthesis]` for the course author's own reasoning and "course research note H1–H5" only where no original document is recorded.
