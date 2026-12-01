# AGENTS.md

This repository is a plugin marketplace containing one plugin, `equipment-expert`, for power-generation equipment trading. The plugin has one skill, `plugins/equipment-expert/skills/equipment-expert/`, which is self-contained.

If you are an agent without plugin support, use the skill folder directly:

1. Read `plugins/equipment-expert/skills/equipment-expert/SKILL.md` and follow it: its routing table picks the workflow, and its ground rules apply to every answer (look it up first, cite files in plain words, keep provenance labels, state ISO vs site, gross vs net, 50 vs 60 Hz and the year of every figure, say when the knowledge does not cover something).
2. Open the workflow playbook it points to under `workflows/`.
3. Read the knowledge it names under `knowledge/`, starting at `knowledge/INDEX.md`. Resolve source tags such as `D_products §2.2` with the table in `INDEX.md`.
