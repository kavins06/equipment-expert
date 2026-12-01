# Equipment Advisor

A free, open-source (MIT) plugin that gives Claude and ChatGPT/Codex trader-level knowledge of power-generation equipment: gas turbines (aeroderivative, industrial and heavy-duty), reciprocating gas engines, generators, switchgear and transformers, data-center buyers, condition and life, value and deal risk.

It holds the whole Power Equipment Trader's Course, four layers deep (about 1.2 MB of knowledge in all):

1. **Core:** glossary, model cheat-sheet, offer-screening checklist and course index.
2. **Lessons:** all 28 videos, scene by scene: the full narration, the sources behind each scene, and the charts, tables and labels each video showed on screen. Plus a 32-minute engineering reference course on gas turbines and AC power.
3. **Research notes:** the five deep research sheets written for the course (models, market and value, electrical, diligence, data centers).
4. **Source notes:** the seven study notes on the original public documents (permits, EPA and DOE reports, OEM catalogs and datasheets, trade press) with page-level citations, and a table linking every document.

Every figure in a lesson carries a source tag that resolves, through `knowledge/INDEX.md`, to the research or source note behind it.

## Install

**Claude (Claude Code or the Claude apps with plugin support)**

In Claude Code:

```
/plugin marketplace add kavins06/equipment-expert
/plugin install equipment-advisor@equipment-advisor-marketplace
```

In an app with a plugin UI, use "Add marketplace" and paste `https://github.com/kavins06/equipment-expert`.

**ChatGPT / Codex**

```
codex plugin marketplace add kavins06/equipment-expert
```

then install **Equipment Advisor** from the Plugins directory in the ChatGPT desktop app. Workspace admins can also import the repo in the Admin Console (Plugins > Add > Import marketplace).

## What is inside

| Skill | Use it to |
|---|---|
| `equipment-advisor` | Ask anything; routes to the right knowledge |
| `screen-offer` | Screen an offer sheet or listing end to end |
| `explain-term` | Decode acronyms, ratings and spec terms |
| `compare-models` | Compare models or families |
| `check-package-scope` | Check a "complete package" for gaps |
| `maintenance-position` | Place a unit on its maintenance and life track |

Knowledge lives in `plugins/equipment-advisor/knowledge/`: `INDEX.md` (start here, with topic routing and the source-tag table), `core/` (glossary, model cheat-sheet, screening checklist, course index), `lessons/` (A1 to E2 plus the R1 reference course), `research/` (five deep research notes), `sources/` (seven source notes and the source URL table), `provenance/` (fact-check log) and `exam/` (recap questions to test the advisor).

## Layout

```
.claude-plugin/marketplace.json     Claude marketplace catalog
.agents/plugins/marketplace.json    Codex / ChatGPT marketplace catalog
plugins/equipment-advisor/
  .claude-plugin/plugin.json        Claude manifest
  LICENSE                           MIT licence (copy of the root LICENSE)
  plugin.json                       portable manifest (OpenAI Agent Plugins)
  .codex-plugin/plugin.json         Codex compatibility manifest
  skills/                           the six skills
  knowledge/                        the full library
  assets/                           icons
```

## Limits

- Figures are indicative, dated public signals, never quotes. Vendor claims, old documents and illustrative examples keep their labels.
- Not an engineering approval, valuation, inspection or legal advice.
- No live market data. It knows the course and its research, nothing more.
- The fact-check log (`provenance/fact-check-log.md`) covers the 27 scripted lessons. Lesson A3 (built first, as the style reference) and the R1 reference course were not in it; R1's figures are textbook or general-practice figures.
- The converted source texts themselves are not included; `knowledge/sources/source-urls.md` links each original public document.

## Testing it

Ask the questions in `knowledge/exam/recap-questions.md` and compare answers. Then paste a real offer sheet and run `screen-offer`.

## License

Free and open source under the [MIT License](LICENSE). Use it, change it and share it. Contributions are welcome through pull requests.
