# Equipment Expert

A free, open-source (MIT) plugin that gives Claude and ChatGPT/Codex trader-level knowledge of power-generation equipment: gas turbines (aeroderivative, industrial and heavy-duty), reciprocating gas engines, generators, switchgear and transformers, data-center buyers, condition and life, value and deal risk.

**One command does everything.** Type `/equipment-expert` with your question, offer sheet or task, or just ask an equipment question in plain words: the skill works out what you need and runs the right workflow.

It knows the whole Power Equipment Trader's Course (28 video lessons, an engineering reference course, five research notes and seven study notes on the original public documents), **rebuilt from first principles as a knowledge base for an AI**: not transcripts, but the knowledge an expert carries, organised the way an expert thinks.

| Shelf | What it holds |
|---|---|
| `models/` | 11 machine families (GE LM2500/TM2500, LM6000, LMS100, heavy-duty frames, ProEnergy PE6000, Siemens industrial and aero, non-GE frames, Solar, Mitsubishi, reciprocating engines): variants, package, performance, emissions, maintenance, value, buyers, trader's checklist |
| `concepts/` | 19 topics from first principles to deal implications: plant basics, turbine principles, cycles and steam side, ratings and derates, electrical, generators and GSUs, 50/60 Hz conversion, data-center power, emissions, fuels, site fit, packages, maintenance and life, records, condition, deal risk, market, value, technology selection |
| `data/` | Lookup tables: ~300 model ratings, maintenance intervals, price signals, lead times, permit emission limits, electrical equipment, rules of thumb |
| `cases/` | Real plants and permits (Mariposa, Pico, Orange Grove, La Luz), data-center projects, transactions and offers, engineering failures |
| `checklists/` | Offer screening, seller question bank, documents to request, site inspection, red flags and scams |
| Registers | `glossary.md` (274 terms), `sources.md` (245 original documents), `conflicts-and-gaps.md`, `curriculum.md` (the course mapped to the knowledge), `quiz.md` (215 questions) |

Every figure carries its value, unit, basis (ISO or site, gross or net, 50 or 60 Hz…), date, original source and a trust label (`[OEM]`, `[permit]`, `[gov]`, `[broker]`, `[trade-press]`…). A coverage check confirmed that 99.5% of the 5,134 distinct figures in the course material are in the knowledge base (the rest are section numbers, chart axes and similar), and that no figure in it is absent from the course material except unit conversions and labelled arithmetic.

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
    knowledge/                        the knowledge base (start at INDEX.md)
docs/knowledge-conventions.md         how the knowledge is written and how to update it
```

Inside `knowledge/`: `INDEX.md` (question routing, file catalog and entity index), `models/`, `concepts/`, `data/`, `cases/`, `checklists/` and the registers. To add or change knowledge, follow `docs/knowledge-conventions.md`.

## Limits

- Figures are indicative, dated public signals (mostly 2023–2026, collected November 2026), never quotes. Vendor claims, old documents and illustrative examples keep their labels.
- Not an engineering approval, valuation, inspection, or legal, tax or export-control advice.
- No live market data. For current facts it uses web tools only if the host provides them, and labels those facts separately.
- The course's fact-check covered 27 of its 28 lessons; the A3 lesson and the engineering reference course were not fact-checked, so figures from them carry weaker labels (`[general-practice]`, `[unverified]`) where no original document backs them.
- The original documents are not included; `knowledge/sources.md` gives each one's reference and link (72% have a public link).
- `knowledge/conflicts-and-gaps.md` lists 131 known disagreements between sources and 68 gaps the knowledge does not cover.

## Testing it

Run `/equipment-expert quiz me` (215 questions in `knowledge/quiz.md`) and compare answers. Then paste a real offer sheet.

## License

Free and open source under the [MIT License](LICENSE). Use it, change it and share it. Contributions are welcome through pull requests.
