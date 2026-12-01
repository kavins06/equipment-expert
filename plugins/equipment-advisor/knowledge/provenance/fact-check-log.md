# Fact-check log: Power Equipment Trader's Course scripts

Date: 2026-11-29. Scope: all 27 scripts in `video/course/scripts/` (a1–e2, except a3).

## Method
- Every number in every narration line and on-screen visual label was string-matched by script against `video/sources/notes/*.md` and `video/course/research/*.md`. That covers about 2,065 numeric tokens in 827 narration lines, plus the visual labels. The numbers with no match (about 40) were then checked by hand.
- About 420 key claims were checked by hand in context. These were model ratings, dates, ratios, prices, lead times, product claims, regulations, project facts and attributions. A claim counted as supported only when the source said the same thing about the same model, rating basis and year.
- Checked against the STYLE_GUIDE known errors:
  - LMS100 ramp: B3 already says 50 MW/min and calls GE's "500" a typo. Correct.
  - Siemens gross vs net: B4 handles it correctly. A7 has been fixed (see below).
  - CE Delft "42 Hz": not used in any script.
  - "Slip" in synchronous generators: A5, B8 and C4 all say correctly that there is none.
- Checked across scripts for the same model given different numbers.
- Checked for claims that would mislead a trader: ISO vs site rating, gross vs net, nominal vs site, shaft vs electrical, and stale prices.
- The script format is unchanged. Wherever a caption changed, its `say:` form was changed to match.

## Changes made

| Script | Scene / line | Before -> After | Reason / source | Type |
|---|---|---|---|---|
| a1 | S5 visual | "TM2500 ~35 MW" -> "TM2500 ~37 MW" | Scene cites G §2.3 TM2500 SAC 36.9 MW at 60 Hz (net ISO); label now matches the cited figure | corrected |
| a2 | S1 L3 | "Bolted to a generator, this engine makes about 46 megawatts" -> "In its PC version, this engine delivers about 46 megawatts at the shaft, and that shaft drives the generator" | G §2.4: PC 46,123 kW is shaft power, not generator output; avoids shaft vs electrical confusion | corrected |
| a4 | S7 L4 + visual | "42 MW against about 50, roughly 16 percent less" / "42 ÷ 50 MW ≈ –16%" -> "at the same 59 °F: about 42 against about 50, roughly 15 percent less" / "42.3 ÷ 49.7 MW ≈ –15%" | C §3.2: Mariposa Table 1 PC 49.7 MW at 59 °F vs La Luz deck 42,286 kW at 59 °F (both with evap cooling) = 14.9% less; 42/50 mixed nominal with site figures | corrected |
| a4 | S11 L1, L3 + visual | TM2500 "about 37 MW net ISO" (36.9) -> "about 36 MW ... GE's 2017 catalog" (35.9); "36.9 × 0.895 ≈ 33 MW" -> "35.9 × 0.895 ≈ 32 MW"; "about 33 megawatts" -> "about 32 megawatts" | D §3.5: GE's 31 MW hot-day figure belongs to the 2017 catalog's 35.9 MW SC net rating; the worked example compared the rule applied to the 2025 36.9 MW rating with a hot-day figure for a different rating. Also matches S6 visual "ISO 35.9 MW" | corrected |
| b1 | S9 L4 | EIA 2023 costs "$1,600/kW aero, $840/kW H-class" -> same + "Those are pre-surge baselines; today's market prices are well above them." | H2 §EIA reference costs flagged [CONFLICT]: EIA numbers now well below market ($2,400/kW H-class CC per S&P 2025). Prevents a trader anchoring on stale prices | softened (context added) |
| b2 | S10 L4 | "One listing showed 80,200 hours on a package but only 2,700 on its engine" -> "One Solar Taurus 65 listing showed ... and LM2500 engines move between packages in the same way" | H2 §5: the 80,200/2,700 listing is a CAT/Solar Taurus 65, not an LM2500/TM2500; in an LM2500 video it implied the wrong model (b5 S9 correctly attributes it) | corrected |
| b3 | S2 L5 | "about seven and a half tonnes" -> "a little over seven tonnes" | G §2.4: bare engine 7,411 kg; also matches a2 S1 "about seven tonnes" | corrected |
| b3 | S6 L2 + visual chip | "ramps at up to 50 megawatts a minute" (chip "50 MW/min" -> "≈30–50 MW/min") -> "ramps at roughly 30 to 50 megawatts a minute" | G §2.4 / D §2.2: GE quotes 50 MW/min as the 1x1 CC plant ramp and 30 MW/min plant ramp for PF+ simple cycle (greengas); only greengas gives ~50 MW/min for the engine. Softened to the sourced range | softened |
| b4 | S10 L3 | "The same SCC-800 two-by-one plant appears as 163.1 MW net in 2019, and 164.8 gross in 2025" -> adds "at the 57-megawatt rating" | D §6 item 11: comparison is at the 57 MW rating; without it, it contradicts S4/a7 "182 MW" for the 2025 2x1 (62 MW rating) | corrected (clarified) |
| b5 | S7 L4 | "Solar's own tables list minimum continuous loads of about half the rating. For a Titan 130 that's 7.7 of 14.8 MW" -> "A British Columbia emissions report lists Solar minimum continuous loads of about half the rating. For a Titan 130, at an older 14.8-megawatt rating, that's 7.7 megawatts" | B_emissions §2.7 (BC p.64): the figure comes from a BC government report, not Solar's tables; 14.8 MW is neither the 15 nor the 16.5 MW rating used elsewhere in b5 | corrected (attribution + rating basis) |
| b6 | S1 L3 | "In the EIA's 2023 reference costs, an H-class peaking plant came in at about 840 dollars per kilowatt" -> adds "set before the recent price surge" | H2 §EIA [CONFLICT]: EIA numbers now well below market | softened (context added) |
| b8 | S10 L3 | "At xAI's first Memphis site, AI loads jumped by 10 to 20 megawatts several times a second" -> "analysts at SemiAnalysis reported AI loads jumping by 10 to 20 megawatts several times a second" | H5 §3: single analyst source (SemiAnalysis), not an operator or OEM statement | softened (attributed) |
| c3 | S8 L1 | "Its flame travels more than ten times faster than a methane flame" -> "roughly ten times faster" | A_fundamentals §2.10: sources give 770 vs 54 cm/s (14x), ~3 vs ~0.3 m/s (10x) and 2.82 vs 0.45 m/s (6x); notes say "roughly an order of magnitude" | softened |
| c3 | S8 L5 | "that LM6000 spec calls for a separate start fuel above 5 percent hydrogen" -> "says a separate start fuel may be needed above 5 percent hydrogen" | D §2.2 fuel spec: "Above 5% H2 a separate start fuel may be needed" | corrected (wording) |
| c4 | S1 L1, S1 visual, S3 L1, S3 visual | 9HA.01 "446 MW", 7HA.01 "289 MW" -> "448 MW" (GE's current catalog), "290 MW" | Internal inconsistency: B1 S6 and B6 S5 use 448/290 (G §3.1, 2025 GE catalog); C4 used 2017 catalog 446/289. Harmonised to current catalog; sources line updated | corrected (consistency) |
| c5 | S4 L2 | "it should lose about 17 percent, which roughly matches the drop from 50 to 42 megawatts" -> "close to the roughly 15 percent drop the permits show, from about 50 to 42 megawatts at the same temperature" | C §3.2: 49.7 MW (Mariposa Table 1, 59 °F) vs 42.3 MW (La Luz deck, 59 °F) = ~15%; matches corrected A4 S7 | corrected (consistency) |
| d1 | S2 L3 | "Aeroderivative engines get swapped ... One listing showed 80,200 hours on a package but only 2,700 on its engine" -> "Aeroderivative and industrial engines ... One Solar Taurus 65 listing showed 80,200 hours on the package..." | H2 §5.1 (cited in the scene's own sources line): the listing is a Solar Taurus 65, an industrial turbine, not an aeroderivative | corrected |
| d2 | S4 L3 | "In GE's own worked example, firing 100 °F hotter makes each hour count about six times" -> "In GE's formula for B and E class frames, ..." | H4 §1.3: Ap = e^(0.018 × ΔT) is the B/E-class peak-firing formula, not a general rule for all frames | corrected (scope) |
| d2 | S7 L4 | "about to need a hot section, a multi-million bill" -> "which one overhaul consultant's table, published in early 2025, puts at roughly 1.3 to 2.2 million euros for an LM6000" | H2 §7 (VBR table, Jan 2025, [MARKETING]): LM6000 hot section €1.3–2.2M; replaced a vague figure with the sourced, dated range | corrected (sourced range) |
| e2 | S8 L1 + visual | "In 2026, brokers put used aeroderivatives at roughly 1 to 1.7 million dollars per megawatt" -> "public indications ..., from one broker and one industry interview, ran from roughly 1 to 1.7 million dollars per megawatt"; visual "(2026, brokers, scope unclear)" -> "(2026, broker + interview remark, scope unclear)" | H2 §5: $1.5–1.7M/MW is Origin Partners (broker, via Reuters Nov 2026); $1–1.5M/MW is an interviewer's remark in an In Practise transcript, flagged [HEARSAY], not a broker quote | corrected (attribution) |
| e2 | S4 visual | "2–5 ppm, typical recent permits" -> "2–2.5 ppm, recent permits" | C §2.2–2.4 and H5 §8: Memphis 2 ppm, Mariposa/Orange Grove/La Luz 2.5 ppm; no source gives 5 ppm NOx for recent permits (5 ppm is the ammonia-slip limit) | corrected |
| a7 | S1 L2 | "about 182 megawatts at just over 60 percent efficiency" -> adds ", quoted gross." | D §2.5/§3.9: Siemens 2025 CC figures are gross (style guide known issue: Siemens 2025 sheets gross vs 2019 net); visual already said gross but narration did not | corrected (basis stated) |

Totals: 22 changes in 17 scripts. 17 were corrections (wrong number, wrong attribution, wrong scope, inconsistency or basis), and 5 were softened or put in context.

Scripts with no changes needed: a5, a6, b7, c1, c2, d3, d4, d5, d6, e1. Their numbers all trace to the cited notes, including some checked line by line: the Peru LM6000 contract figures, the Mariposa startup math, the KKKK limits, the GE factored-hours rules, the PREPA deal, the Reuters price signals and the WoodMac lead times.

## Remaining low-confidence claims (supported, but the source itself is weak or flagged)
- **Solar ratings (b1, b5, c4):** taken from the search index of Solar's product pages, because downloads were blocked (H1 says so). The Titan 350 34/38 MW and Taurus 70 8,180/7,965 kW figures need checking against current datasheets. b5 already says this on screen.
- **Bergen B36:45 (b7):** there is no current public datasheet. The Crusoe "about 750 MW" Bergen agreement does not reconcile with the 27-unit snippet (H1 flag 12).
- **Vendor claims, attributed in the scripts but unverified:**
  - Wärtsilä: €1.1 bn per year of delay, on-site power at 5–10% of capex, and 20–30% redundancy (c1, b7).
  - INNIO: full power up to 50 °C (b7).
  - Stella: Titan 130 at about 90 s to full load (b5).
  - GE: XPRESS installs in 13 days, and 11–12 diesel gensets per XPRESS (b2, c1).
  - GE's methane-slip argument (b7).
- **Price signals (d5, e2):**
  - Origin Partners' $1.5–1.7M/MW states no scope.
  - The $1–1.5M/MW aero figure is an interviewer's remark ([HEARSAY]).
  - The VBR overhaul costs (€1.3–2.2M hot section, €3.5–4.5M major) are marketing figures with no stated price year.
  - The EIA $836/$1,606 per kW figures are pre-surge. b1 and b6 now say so.
- **Data-center project facts from analysts or advocacy sources:**
  - Shelby County 2 ppm approval: a chamber of commerce press release.
  - Oracle NM withdrawal and switch to Bloom fuel cells: SemiAnalysis.
  - xAI 10–20 MW load jitter: SemiAnalysis.
  - Liberty batteries at about 50% of gas capacity: the CFO, quoted by SemiAnalysis.
  - The "48 Titan 350s" and Meta Utah Titan 250: Cleanview tracker, index only. b5 already calls tracker counts unverified.
  - Stargate Abilene: some reports describe the site as grid-powered, with gas mainly as backup (H5). c1 and b2 present the XPRESS order only as "for the Stargate campus", which is accurate.
- **LM6000 ramp rate (b3):** sources conflict. GE gives a 30 MW/min plant ramp for the PF+ and 50 MW/min for a 1x1 CC; greengas gives about 50 MW/min. The script now says 30–50.
- **LM6000 hot-section and major intervals (d2, e2):** the 25–30k h and 50–60k h figures are secondhand typical values (H2 §5). GE/Baker Hughes give 25k and 50k h, and GE Vernova gives 25k and 48k h. The scripts present both as typical, not guarantees.
- **Storage humidity thresholds (d4, e2):** the 40%/60% RH figures come from a 2018 vendor article and a ~2008 CCJ case (H4 flags them as old but consistent).
- **Static frequency converter efficiency of about 96% (c4):** ABB marketing figure for small units (250 kVA–10 MVA). The script labels it "for small units".
- **SGT-A35 "roughly 30-megawatt bridge power" (b4):** comes from a single broker dossier (SecondWatt).
- **GE 6F.03 rating (b6 S4):** "about 88 MW" is the 2025 catalog figure; the 2017 catalog gives 82 MW. It is consistent within the course.
- **"Frame 9F about 400 tonnes for about 200 MW" (a2 S1):** from an older handbook (HB p.35). The script already says "an older Frame 9F".
- **d3 "since 2024" (WTUI):** the authorised service providers stopped presenting after WTUI 33, reported in a 2025 source. The exact first year is approximate.
- **e2 site estimate (38 °C, about 42 MW):** applies the dry-air rule of thumb to a rating that assumes SPRINT. It is labelled as illustrative. Real hot-day output with SPRINT may be somewhat higher.
- **a7 S3 / c2 S3 combustion and HRSG temperatures:** taken from one modelled plant (KTH) and an encyclopedia (Wikipedia). They are fine as illustrations.
