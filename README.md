# Equipment Advisor

A free, open-source (MIT) plugin that gives Claude and ChatGPT/Codex trader-level knowledge of power-generation equipment: gas turbines (aeroderivative, industrial and heavy-duty), reciprocating gas engines, generators, switchgear and transformers, data-center buyers, condition and life, value and deal risk.

It is built from a 28-lesson course, five deep research notes, a glossary, a model cheat-sheet and an offer-screening checklist (about 662 KB of knowledge in all).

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

Knowledge lives in `plugins/equipment-advisor/knowledge/`: `INDEX.md` (start here), `lessons/` (all 28 lessons as clean text), `core/` (glossary, model cheat-sheet, screening checklist, course index), `research/` (five deep research notes), `provenance/` (fact-check log) and `exam/` (recap questions to test the advisor).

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
- Source tags such as `D_products §2.2` in lesson files refer to the original research notes from which the lessons were written. The five research notes (`research/H1` to `H5`) are included; the underlying source notes are not.

## Testing it

Ask the questions in `knowledge/exam/recap-questions.md` and compare answers. Then paste a real offer sheet and run `screen-offer`.

## License

Free and open source under the [MIT License](LICENSE). Use it, change it and share it. Contributions are welcome through pull requests.
