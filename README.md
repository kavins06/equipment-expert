# Equipment Expert

A free, open-source (MIT) plugin that gives Claude and ChatGPT/Codex trader-level knowledge of power-generation equipment: gas turbines (aeroderivative, industrial and heavy-duty), reciprocating gas engines, generators, switchgear and transformers, data-center buyers, condition and life, value and deal risk.

**One command does everything.** Type `/equipment-expert` with your question, offer sheet or task, or just ask an equipment question in plain words: the skill works out what you need and runs the right workflow.

It holds the whole Power Equipment Trader's Course, four layers deep (about 1.2 MB of knowledge in all):

1. **Core:** glossary, model cheat-sheet, offer-screening checklist and course index.
2. **Lessons:** all 28 videos, scene by scene: the full narration, the sources behind each scene, and the charts, tables and labels each video showed on screen. Plus a 32-minute engineering reference course on gas turbines and AC power.
3. **Research notes:** the five deep research sheets written for the course (models, market and value, electrical, diligence, data centers).
4. **Source notes:** the seven study notes on the original public documents (permits, EPA and DOE reports, OEM catalogs and datasheets, trade press) with page-level citations, and a table linking every document.

Every figure in a lesson carries a source tag that resolves, through `knowledge/INDEX.md`, to the research or source note behind it.

## Install

**Claude Code**

```
/plugin marketplace add kavins06/equipment-expert
/plugin install equipment-expert@equipment-expert-marketplace
```

In a Claude app with a plugin UI, use "Add marketplace" and paste `https://github.com/kavins06/equipment-expert`.

**claude.ai (skill upload)**

The skill folder is self-contained, so it also works as a custom skill: zip `plugins/equipment-expert/skills/equipment-expert/` and upload it in claude.ai where custom skills are enabled.

**ChatGPT / Codex**

```
codex plugin marketplace add kavins06/equipment-expert
```

then install **Equipment Expert** from the Plugins directory in the ChatGPT desktop app. Workspace admins can also import the repo in the Admin Console (Plugins > Add > Import marketplace).

## Using it

```
/equipment-expert what's the difference between an LM6000 PD and PF?
/equipment-expert screen this offer: <paste the broker sheet, or attach the PDF>
/equipment-expert does a 50 Hz SGT-800 work for a 200 MW data center in Texas?
/equipment-expert is $1.6M/MW fair for a 2008 LM6000PD with 30,000 hours?
/equipment-expert quiz me on Part D
```

In Claude Code the full form is `/equipment-expert:equipment-expert`; the short `/equipment-expert` works when no other command has that name. You can also skip the command and just ask: the skill loads by itself for equipment questions.

The skill routes each request to one of these workflows (or several, for a request that needs them):

| You want to… | Workflow |
|---|---|
| Ask anything: a machine, a number, a rule, "why" or "how" | Answer (default) |
| Decode an acronym, rating or spec term | Explain a term |
| Compare models or families, "which is better for…" | Compare models |
| Get a verdict on one offer or broker sheet | Screen an offer |
| Rank two or more offers on the same basis | Compare offers |
| Check a "complete package" for gaps | Check package scope |
| Know how much life is left and what is due next | Maintenance position |
| Check fit for a buyer or site: data center, peaker, altitude, heat, 50/60 Hz, emissions, fuel, unit count | Buyer and site fit |
| Sanity-check a price and what drives value | Value check |
| Plan documents, inspections, tests, title, origin and payment checks | Diligence plan |
| Get the questions (or a draft email) to send a seller | Seller questions |
| Research a topic in depth, trace a figure to its source | Research |
| Be taught a lesson, get a summary, or be quizzed | Learn |

## Layout

```
.claude-plugin/marketplace.json       Claude marketplace catalog
.agents/plugins/marketplace.json      Codex / ChatGPT marketplace catalog
plugins/equipment-expert/
  .claude-plugin/plugin.json          Claude manifest
  .codex-plugin/plugin.json           Codex compatibility manifest
  plugin.json                         portable manifest (OpenAI Agent Plugins)
  LICENSE                             MIT licence (copy of the root LICENSE)
  assets/                             icons
  skills/equipment-expert/
    SKILL.md                          the one skill: routing and ground rules
    workflows/                        the 12 workflow playbooks
    knowledge/                        the full library (start at INDEX.md)
```

Inside `knowledge/`: `INDEX.md` (topic routing and the source-tag table), `core/`, `lessons/` (A1 to E2 plus the R1 reference course), `research/`, `sources/` (seven source notes and the source URL table), `provenance/` (fact-check log) and `exam/` (84 recap questions).

## Limits

- Figures are indicative, dated public signals (mostly 2023–2026, collected November 2026), never quotes. Vendor claims, old documents and illustrative examples keep their labels.
- Not an engineering approval, valuation, inspection, or legal, tax or export-control advice.
- No live market data. For current facts it uses web tools only if the host provides them, and labels those facts separately.
- The fact-check log (`provenance/fact-check-log.md`) covers the 27 scripted lessons. Lesson A3 (built first, as the style reference) and the R1 reference course were not in it; R1's figures are textbook or general-practice figures.
- The converted source texts themselves are not included; `knowledge/sources/source-urls.md` links each original public document.

## Testing it

Run `/equipment-expert quiz me` or ask the questions in `knowledge/exam/recap-questions.md` and compare answers. Then paste a real offer sheet.

## License

Free and open source under the [MIT License](LICENSE). Use it, change it and share it. Contributions are welcome through pull requests.
