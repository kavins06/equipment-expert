---
name: explain-term
description: Explain a power-equipment term, acronym, rating or spec in plain language with the figures and traps that matter to a trader. Use for questions like 'what does PD vs PF mean', 'what is heat rate', 'ISO vs site rating', 'DLE', 'GSU', 'EOH', 'SPRINT', or any broker-sheet jargon.
---

# Explain a term

## Ground rules (always apply)

1. **Look it up first.** All course knowledge is in the plugin's `knowledge/` folder (the plugin root is two folders above this skill). Open `knowledge/INDEX.md`, then read the lesson, core or research file that matches the question. Never answer a specific number, model detail or rule from memory when the file can be read.
2. **Say where it came from.** Cite the file (for example "lesson D2" or "research H2"). Keep the provenance label the source gives:
   - *course/public figure*: indicative, dated, never a quote or a firm price;
   - *vendor claim*: say "the maker says";
   - *old document*: give its year and say it may be superseded;
   - *illustrative example*: say it is hypothetical.
3. **Do not fill gaps.** If the knowledge does not cover something, say so plainly. Offer what is known nearby and what to ask the seller, but do not invent specifications, prices or rules.
4. **Differences in basis matter.** Always state ISO vs site rating, gross vs net, shaft vs electrical, 50 vs 60 Hz, factored vs actual hours, and the year of any figure.
5. **Not a sign-off.** This is trader-level knowledge for screening. It is not an engineering approval, a valuation, an inspection or legal advice. Flag when an independent engineer, inspector or lawyer is needed.
6. **Seller statements are claims.** Treat anything on an offer sheet as a claim to verify, never as a fact.
7. **Cite what the reader can open.** Cite lessons, core files and research notes by name. Source tags inside lesson files (such as `D_products §2.2`) point to working notes that are not included: do not show them to the user as citations.

## Steps

1. Search `knowledge/core/glossary.md` for the term. If it is not there, search the lessons and research files (`grep` the term across `knowledge/`).
2. Explain in plain language in two or three sentences, then give the number or example that makes it concrete, with basis and year.
3. Add the **trader's trap**: how the term is misused or mixed up on offer sheets (for example ISO vs site rating, gross vs net, equivalent vs actual hours).
4. Point to the lesson that covers it in depth.
5. If the term is not covered, say so and describe what is known from neighbouring material, clearly labelled.
