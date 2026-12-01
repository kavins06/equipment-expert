# Research

Playbook for the equipment-expert skill. Apply the ground rules in `SKILL.md`. Paths are relative to the skill folder.

Goal: a thorough, sourced answer or briefing on a topic, a model, a market question or a single figure, built from every layer of the knowledge.

## Steps

1. **Scope the question** in one line: what exactly must be answered, for which model, market or year.
2. **Search every layer** for the topic (use `grep -ril` across `knowledge/` with the key terms and model names, including spelling variants such as "LM6000PF", "LM6000 PF", "PF"): core, lessons (narration and **On screen** blocks), research notes, source notes. Read the matching sections, not just the hits.
3. **Follow the evidence chain** for every figure that matters: lesson → source tag → research or source note section → the original document in `knowledge/sources/source-urls.md`. Record the basis, date and provenance label at each step.
4. **Reconcile:** where figures differ, show each with its source and date and explain why they differ (basis, edition, scope, vendor vs independent). Check `knowledge/provenance/fact-check-log.md` for known corrections.
5. **Outside the course:** only if the user wants current facts and you have tools for it (ground rule 9). Keep outside findings in a separate, clearly labelled section with source and date.
6. **Output:** a briefing with the answer first, then the evidence (a table of figures with basis, date and source), the disagreements and which to trust, what it means for a deal, and the gaps the knowledge does not cover. For a single-figure trace, show the chain step by step.
