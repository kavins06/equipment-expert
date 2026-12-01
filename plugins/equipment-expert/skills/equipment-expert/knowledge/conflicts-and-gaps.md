---
id: conflicts-and-gaps
title: Conflicts and gaps register
type: register
covers: [known source errors, corrections made, low-confidence claims, conflicting figures, rating editions, gross vs net, ISO vs site, maintenance interval conflicts, emissions conflicts, price and lead-time conflicts, project-count conflicts, permit-document inconsistencies, knowledge gaps, what to ask instead]
as_of: 2026-11
related: [glossary, data/model-ratings, data/maintenance-intervals, data/prices, data/lead-times, data/emission-limits, cases/us-peaker-and-cc-plants, cases/data-center-projects]
---

# Conflicts and gaps register

One place for three things: (1) **known source errors** — figures in source documents or course material that are wrong, and the corrections already made; (2) **conflicts** — two or more sources giving different values, with which to trust and why; (3) **gaps** — what the knowledge does not cover, the nearest fact available and what to ask instead. Consolidated from every file's "Conflicts and gaps" section, every agent's build notes and the course fact-check log (11/2026). Each row names the KB file that carries the detail.

## How to use

- Before quoting a figure that appears here, use the resolution column and say which source and date you are using.
- Most "conflicts" are not errors but **basis** (gross vs net vs shaft; ISO vs site; 50 vs 60 Hz; with or without SPRINT, inlet cooling or losses), **edition** (a rating uprated between catalogs) or **scope** (turbine only vs package vs installed plant). Check those three first.
- Trust order when sources truly disagree, all else equal: permit conditions and signed contracts > current OEM datasheet (newest edition) > older OEM document > independent/agency report > trade press > analyst > broker or vendor claim > search-summary or index-only text. A dated transaction with documents beats any price indication.
- A gap is not a reason to guess. Give the nearest dated fact, label it, and turn the gap into a question for the seller, OEM or buyer.

## Known source errors

### Errors in source documents (do not repeat them)

| # | Error as printed | Where | Correct reading | Basis for correction | KB file |
|---|---|---|---|---|---|
| E1 | LMS100 ramp "500 MW/min" | GE LMS100 factsheets 2017, 2019 and web page 2026 [OEM] | **50 MW/min** simple cycle (2x1 plant 100 MW/min) | Typo carried through several GE documents; course fact-check log 11/2026 | [models/ge-lms100](models/ge-lms100.md#conflicts-and-gaps) |
| E2 | Siemens CC figures read as one basis | Siemens 2019 portfolio (CC **net**) vs Siemens Energy 2025 CC sheet (CC **gross**) | SCC-800 2x1 at the 57 MW rating: 163.1 MW net, 58.6% (2019) = 164.8 MW gross, 59.1% (2025); the "182 MW, 60.6%" 2x1 is the **62 MW** rating, **gross** | Basis changed between editions; fact-check log corrected a7 and b4 scripts | [models/siemens-industrial](models/siemens-industrial.md#combined-cycle-gross-vs-net-changes-by-document-year) |
| E3 | "42 Hz" frequency | CE Delft floating-power-plant report | No such grid frequency; do not reuse. Same report: CO₂ unit errors; fleet count 95 vs 94; Karpowership 24 vs 25; Lomonosov 35 vs 38.5 MWe; Sturgis 1976 vs 1977; SeaFloat 61% vs 60% | Internal inconsistencies; flagged by electrical build notes | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#application-note-floating-power-plants) |
| E4 | "Slip" in a synchronous generator | Some web/text sources | **No slip** in a synchronous machine: rpm = 120 × f ÷ poles exactly (SEL/Thompson, IEEE CPRE 2012 [independent]). Synchronizing "slip" (±0.067 Hz) is only the frequency difference across the breaker | Physics; fact-check log confirms course scripts say there is none | [concepts/electrical-basics](concepts/electrical-basics.md#poles-set-the-speed) |
| E5 | Condenser surface areas in ft² | GE Vernova catalog GEA35421, 10/2025 | ft² values mis-converted; **use the m² values** only | Conversion check (foundations build notes) | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |
| E6 | SCC6-5000F single-GT block headed "2 × 1"; SCC5-4000F 1x1 shown at 570 MW; SGT-800 1x1 table columns headed "35 MW / 33 MW rating" | Siemens Energy CC technical data, 2025 [OEM] | SCC6-5000F block (391 MW) is a single-GT block; 570 MW belongs to the 385 MW-version GT (329 MW version gives 485 MW); SGT-800 columns are the 62/57/56/50/45 MW ratings (header copied from SGT-700 page) | Values match other tables | [models/heavy-duty-non-ge](models/heavy-duty-non-ge.md#conflicts-and-gaps) |
| E7 | SGT-A35 table column "GT61 34 MW" at 38.1 MW (headline 37.4 MW) | Omterra OGT-A35 page, ©2026 | Treat 38.1 MW as a GT30-class rating; 2019 catalog GT30 = 37.4 MW (60 Hz) / 36.6 MW (50 Hz) gross | Label inconsistent with other GT61 columns (32–34.5 MW) | [models/siemens-aero](models/siemens-aero.md#conflicts-and-gaps) |
| E8 | Titan 250 heat rate "8,775 Btu/hp-hr"; 2008 spec "9000 kJ/kW-hr (6360 Btu/kW-hr)" | Third-party pages; Solar TPS250GS/908 Preliminary, 2008 | Units mislabelled (hp-hr vs kW-hr). Use **23.1 MW, about 39%** (9,260 kJ/kWh ≈ 8,777 Btu/kWh) | Unit arithmetic | [models/solar-turbines](models/solar-turbines.md#conflicts-and-gaps) |
| E9 | TM2500+ "41.1 percent efficiency" | GE Energy press release, 12/2008 | Do not use; all other data give 35–37% SAC and about 39–40% DLE | Inconsistent with every other source | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#conflicts-and-gaps) |
| E10 | TM2500 DLE "waterless" and "water injection to 25 ppm NOx" in one brochure | GE Vernova TM2500 DLE brochure GEA31885B, 03/2025, p.3 vs p.5 | DLE is dry; the water-injection assumption is a copy-paste artifact | Factsheet 09/2025 confirms dry DLE | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#conflicts-and-gaps) |
| E11 | Baker Hughes HGP 25,000 h / major 50,000 h called "LM2500-class" | Course cheat sheet, research note H4, lesson on-screen data | The source is the Baker Hughes **LM6000PF** overview (2021) and PF+ overview (2025). For the LM2500 use GE Vernova's ~25,000 / ~48,000 h (via CCJ 2025) | Checked against the source document (G_products §2.4) | [data/maintenance-intervals](data/maintenance-intervals.md#conflicts-and-gaps) |
| E12 | SB 310 "1500-hr start limits" | 2017 text in COMBINED CYCLE Journal No. 53, p.79 | Means **1,500 starts** | 2025 source says "every 1500 starts"; context | [concepts/records-and-inspections](concepts/records-and-inspections.md#conflicts-and-gaps) |
| E13 | NETL Gas Turbine Handbook: "flame temperatures in excess of 3600 °F (roughly 200 degrees C)"; "low NOx means lower CO"; Frame 9F "only about 34 percent efficient" | NETL Handbook ch.1.1, c.2006 [gov] | 3,600 °F ≈ 1,980 °C; at low load CO rises as NOx falls (UKERC 2016 p.21); 9F.03–9F.06 are 37.8–41.1% (UKERC 2016) — the 34% reflects an early-1990s 9F | Arithmetic; newer sources | [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#conflicts-and-gaps) |
| E14 | KTH thesis: condenser 0.3 bar; 0.278 vs 0.287 bar; generator 90% vs 0.97; "compressor power 369.5 MW"; carbon-capture case; LCOE abstract vs results; 95%/8,332 h vs 90%/8,322 h | Sudiasa, MSc thesis, KTH, 10/2023 [independent] | Typical condenser 0.034–0.051 bar (UKERC); 369.5 MW is net GT work (compressor 270.8 MW); CCS case implausible (354.64 → 351.32 g/kWh with no penalty); results show baseline LCOE lowest (46.35 vs 46.97 USD/MWh) | Internal checks | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) — use KTH only for GT mass balance and the intercooling paradox |
| E15 | Wikipedia "Dry low emission": DLE "nitrous oxide filtration technology"; table header "15% NOx"; "equivalence ratio 1.4–3.0"; diffusion "15–25 ppm" | Wikipedia, accessed 11/2026 [unverified] | NOx is nitric oxide + NO₂, not N₂O; header means 15% O₂; 1.4–3.0 is the inverse convention; diffusion figure garbled | Definitions | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| E16 | GE steam-turbine ranges differ inside one catalog: STF-A650 100–300 vs 85–300 MW; STF-D600 150–700 vs 180–700 MW and 180 vs 185 bar; STF-A200 50–250 vs 70–220 MW; STF-D200 150–400 vs 150–340 MW | GE Vernova catalog 10/2025, p.62 vs p.78 | Use p.62 or "about" ranges | Internal inconsistency | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |
| E17 | GE catalog internal: 6F.03 bottoming "3PRH" (1x1) vs "3PNRH" (2x1); 6F.03 2x1 start 35 min quicker than 1x1 45 min; 1x1 ST "STF-A100" not in ST section; GT13E2 2x1 ramp 28 (p.51) vs 36 MW/min (p.75); 9F fleet >450 vs >400; 7F "~175 GW in 11 countries" low for 950 units | GE Vernova catalog, 10/2025 | Quote with page; ask GE for the specific configuration | Internal inconsistency | [models/ge-heavy-duty](models/ge-heavy-duty.md#conflicts-and-gaps) |
| E18 | Omterra page inconsistencies: SGT-400 "165K hours / 118K starts" vs 12.7 M fleet hours; SGT-600 H₂ 75% vs 60%; SCC-600 2x1 51.6% labelled gross (table) and net (text); SGT-700 CC 100 MW/54.7% gross vs 91.6 MW/53.1% net vs 92.6 MW/53.7% gross | Omterra product pages, ©2026 | Trust 12.7 M fleet hours (165K is probably the fleet leader); quote the lower H₂ figure; ask Omterra for the basis | Same-page contradictions | [models/siemens-industrial](models/siemens-industrial.md#conflicts-and-gaps) |
| E19 | Generator voltage "~11 kV to 25 kV" and "often 11,000 V to 33,000 V" in one article; "large generators cannot use permanent magnets because they are too heavy"; SGen-3000W 4.2–4.5 × 10–12 m | wymhacks.com, 12/2025 [unverified] | Siemens tables give 6.3–27 kV; adjustable field strength is the decisive reason against PMs; dimensions unpublished by Siemens | OEM tables | [concepts/electrical-basics](concepts/electrical-basics.md#conflicts-and-gaps) |
| E20 | SGT-800 "55.6 MW" for the 56 MW rating; 574 °C exhaust for 45 MW | SimTurbo blog, 08/2026 [unverified] | 56 MW; 547 °C (Siemens Energy poster 2023 [OEM]) | Likely transcription errors | [models/siemens-industrial](models/siemens-industrial.md#conflicts-and-gaps) |
| E21 | LMS100 2013 fact-sheet figures | GE LMS100 fact sheet 10/2013, font-corrupted text, decoded | Verify against the original PDF before quoting; generator voltage not recoverable | Decoding uncertainty | [models/ge-lms100](models/ge-lms100.md#conflicts-and-gaps) |
| E22 | EU limits in the BC report | SNC-Lavalin for BC MoE, 03/2013 [gov] | Doubtful: units printed as MWh, directive superseded | Regulatory snapshot as of 2013–2015 | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| E23 | Permit-document slips: Orange Grove petition cites "Title 22 Section 1769" (CEC siting rules are **Title 20**, §1701 et seq.) and has a condition 56(o) cross-reference error; Mariposa SO₂ footnote 0.034 for 0.34; Mariposa HRA memo dated 2009 vs 2010; Pico pipeline "approximately 3 miles" (p.4) vs 2.0 miles elsewhere; Pico AFC "submitted October 2001" vs filed 7 Oct 2002 | CEC/SDAPCD 08/2021; BAAQMD 11/2010; CEC 03/2003 [permit] | Use the corrected reading; trust the permit conditions over narrative | Cross-reading the documents | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |
| E24 | Mariposa Appendix footnote: 2.5 ppm "reflects dry low-NOx combustors" | Mariposa FDOC, BAAQMD, 11/2010 | The plant chose the **water-injected** LM6000PC Sprint; trust the body | Body text and conditions | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| E25 | Pico backup well "57 million gallons = 140 acre-feet" | Pico Staff Assessment, CEC, 03/2003 | 57 MG ≈ 175 AF by calculation; treat 140 as questionable | Arithmetic | [concepts/site-fit](concepts/site-fit.md#conflicts-and-gaps) |

### Corrections already made in the course material (fact-check log, 11/2026)

The course scripts were corrected before the KB was built; the KB uses the corrected values. 22 changes in 17 scripts (17 corrections, 5 softenings).

| Topic | Was | Now | Reason / source | KB file |
|---|---|---|---|---|
| TM2500 headline | "~35 MW" | **~37 MW** (36.9 MW SAC, net ISO, 60 Hz) | Cited factsheet value | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#at-a-glance) |
| LM6000 "46 MW" | "bolted to a generator, about 46 MW" | PC delivers about **46 MW at the shaft** (46,123 kW shaft) | Shaft vs electrical | [models/ge-lm6000](models/ge-lm6000.md#at-a-glance) |
| La Luz altitude loss | 42 vs 50 MW, "about 16%" | **42.3 vs 49.7 MW at 59 °F, about 15%** (Mariposa Table 1 vs La Luz deck, both with evap cooling) | 42/50 mixed nominal and site figures; rule predicts ~17% | [concepts/ratings-and-performance](concepts/ratings-and-performance.md#altitude) |
| TM2500 hot-day example | 36.9 × 0.895 ≈ 33 MW vs GE 31 MW | **35.9** × 0.895 ≈ 32 MW vs GE ~31 MW | GE's 31 MW hot-day figure belongs to the 2017 catalog's 35.9 MW rating | [concepts/ratings-and-performance](concepts/ratings-and-performance.md#conflicts-and-gaps) |
| EIA reference costs | $1,600/kW aero, $840/kW H-class, unqualified | Same, labelled **pre-surge baselines** (2023$) | H2 [CONFLICT]: S&P ~$2,400/kW H-class CC (2025) | [data/prices](data/prices.md#conflicts-and-gaps) |
| 80,200 h package / 2,700 h engine listing | Shown as an LM2500 / aero example | **Solar Taurus 65** (industrial) listing | H2 §5 | [concepts/maintenance-and-life](concepts/maintenance-and-life.md#which-hours-the-counter-ledger) |
| LM6000 engine weight | "about seven and a half tonnes" | **a little over seven tonnes** (7,411 kg bare) | GE Aerospace datasheet | [concepts/packages-and-scope](concepts/packages-and-scope.md#conflicts-and-gaps) |
| LM6000 ramp | "up to 50 MW/min" | **roughly 30–50 MW/min** | GE: 50 MW/min for 1x1 CC, 30 MW/min PF+ SC plant; only Green Gas gives ~50 for the engine | [models/ge-lm6000](models/ge-lm6000.md#start-ramp-turndown) |
| SCC-800 2x1 | 163.1 net (2019) vs 164.8 gross (2025), unqualified | Same, **at the 57 MW rating** | Otherwise contradicts 182 MW (62 MW rating) | [models/siemens-industrial](models/siemens-industrial.md#combined-cycle-gross-vs-net-changes-by-document-year) |
| Titan 130 minimum load | "Solar's own tables ... 7.7 of 14.8 MW" | **BC emissions report** lists ~half rating; 7.7 MW at an **older 14.8 MW** rating | Attribution and rating basis (BC report p.64) | [models/solar-turbines](models/solar-turbines.md#conflicts-and-gaps) |
| H-class EIA cost | "about $840/kW" | adds "set before the recent price surge" | Stale price | [data/prices](data/prices.md#2-installed-plant-cost-kw) |
| xAI load jitter | stated as fact at xAI | **attributed to SemiAnalysis** (analyst) | Single analyst source | [concepts/data-center-power](concepts/data-center-power.md#ai-load-swings) |
| H₂ flame speed | "more than ten times faster" | **roughly ten times** | Sources give 14×, 10×, 6× | [concepts/fuels](concepts/fuels.md#conflicts-and-gaps) |
| LM6000 H₂ start fuel | "calls for a separate start fuel above 5%" | "a separate start fuel **may be needed** above 5% H₂" | GE fuel spec wording | [models/ge-lm6000](models/ge-lm6000.md#emissions-and-fuel) |
| 9HA.01 / 7HA.01 | 446 / 289 MW | **448 / 290 MW** | Harmonised to the 2025 GE catalog (2017 catalog gave 446/289) | [models/ge-heavy-duty](models/ge-heavy-duty.md#at-a-glance) |
| Altitude rule check | "about 17%, matches the drop from 50 to 42 MW" | "close to the **~15%** drop the permits show" | Consistency with corrected altitude case | [concepts/site-fit](concepts/site-fit.md#altitude) |
| Peak-firing formula | "GE's worked example" (general) | "GE's formula for **B and E class** frames" | Ap = e^(0.018 × ΔT) is B/E-specific (GER-3620P) | [concepts/maintenance-and-life](concepts/maintenance-and-life.md#factored-hours-ge-frames) |
| Hot-section bill | "a multi-million bill" | **€1.3–2.2M** for an LM6000 (VBR table, early 2025, no price year) | Sourced, dated range | [data/prices](data/prices.md#5-overhaul-repair-and-refurbishment-costs) |
| Used aero prices | "brokers put used aeros at $1–1.7M/MW" | $1.5–1.7M/MW = Origin Partners (broker, via Reuters 11/2026); $1–1.5M/MW = **interviewer's remark** (In Practise, hearsay) | Attribution | [concepts/value-and-pricing](concepts/value-and-pricing.md#conflicts-and-gaps) |
| Recent-permit NOx | "2–5 ppm, typical recent permits" | **2–2.5 ppm** | Memphis 2, Mariposa/Orange Grove/La Luz 2.5; 5 ppm is the ammonia-slip limit | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| SGT-800 2x1 CC | "about 182 MW at just over 60%" | adds "**quoted gross**" | Siemens 2025 CC data are gross | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |

### Low-confidence claims (supported, but the source is weak, old or interested)

| Claim | Why it is weak | How to use it | KB file |
|---|---|---|---|
| All current Solar ratings (incl. Titan 350 34/38 MW, Taurus 70 8,180/7,965 kW) | Solar downloads blocked; search-index text only | Quote as "Solar page, index only"; ask for the package datasheet | [models/solar-turbines](models/solar-turbines.md#conflicts-and-gaps) |
| Bergen B36:45 ratings; Crusoe ~750 MW deal | No current public datasheet; 27-unit snippet does not reconcile | Ask Bergen for the sheet and unit count | [models/reciprocating-engines](models/reciprocating-engines.md#conflicts-and-gaps) |
| Wärtsilä: €1.1 bn per year of delay; on-site power 5–10% of capex; 20–30% redundancy; LCOE 15–30% below turbines | OEM study, 2026 [vendor-claim] | Present as Wärtsilä's claim beside GE's counter-claims | [concepts/data-center-power](concepts/data-center-power.md#conflicts-and-gaps) |
| INNIO full power up to 50 °C; Stella Titan 130 ~90 s to full load; GE XPRESS 13-day install and 11–12 diesel gensets per XPRESS; GE methane-slip argument | Vendor claims | Attribute; ask for a test record | [models/reciprocating-engines](models/reciprocating-engines.md#conflicts-and-gaps) |
| Origin Partners $1.5–1.7M/MW; In Practise $1–1.5M/MW; VBR overhaul costs (€1.3–2.2M hot section, €3.5–4.5M major); EIA $836/$1,606 per kW | No scope; hearsay; no price year; pre-surge | Wide dated ranges only, scope stated | [data/prices](data/prices.md#conflicts-and-gaps) |
| Memphis 2 ppm approval | Chamber of commerce press release, not the permit | Cite as such; check the permit | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| Oracle NM switch to Bloom fuel cells; xAI 10–20 MW jitter; Liberty batteries ~50% of gas capacity | SemiAnalysis (paid-research teaser) | Attribute to the analyst | [cases/data-center-projects](cases/data-center-projects.md#conflicts-and-gaps) |
| "48 Titan 350s", Meta Utah Titan 250 | Cleanview tracker, index only | Treat tracker counts as unverified | [models/solar-turbines](models/solar-turbines.md#buyers-and-real-projects) |
| Stargate Abilene gas as prime | Some reports describe the site as grid-powered with gas mainly as backup | Say "for the Stargate campus", not "powers Stargate" | [cases/data-center-projects](cases/data-center-projects.md#stargate-abilene-texas-openai--oracle--crusoe) |
| Storage humidity thresholds 40% / 60% RH | 2018 vendor-authored article and a ~2008 CCJ case; Energy Institute 2026 guide unread | Old but consistent; use as practice, not a standard | [concepts/condition-and-storage](concepts/condition-and-storage.md#conflicts-and-gaps) |
| Static frequency converter ~96% efficiency | ABB marketing, small units (250 kVA–10 MVA) | Say "for small units" | [concepts/frequency-conversion](concepts/frequency-conversion.md#option-d-static-frequency-converter-sfc) |
| SGT-A35 ~30 MW bridge power | Single broker dossier (SecondWatt) | [broker] | [models/siemens-aero](models/siemens-aero.md#buyers-and-real-projects) |
| Frame 9F "about 400 tons for about 200 MW" | Older handbook (NETL, c.2006, p.35) | Say "an older Frame 9F" | [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#conflicts-and-gaps) |
| WTUI "since 2024" (ASPs stopped presenting) | Reported in a 2025 source; first year approximate | "after WTUI 33" | [concepts/records-and-inspections](concepts/records-and-inspections.md#conflicts-and-gaps) |
| Capstone hot-day estimate (38 °C, about 42 MW) | Applies a dry-air rule to a SPRINT-assisted rating | Label [illustrative]; real SPRINT output may be higher | [cases/transactions-and-offers](cases/transactions-and-offers.md#conflicts-and-gaps) |
| Combustion and HRSG temperatures | One modelled plant (KTH) and an encyclopedia | Illustrations only | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |
| 800-hour liner burn-through failure | Engineering reference guide names no plant, model or date | [unverified] lesson, not a case citation | [cases/engineering-failure-cases](cases/engineering-failure-cases.md#11-the-800-hour-failure-combustor-liner-burn-through-to-blade-root-fatigue) |
| Shipping packaging good for 6–12 months | Single vendor-blog snippet | [unverified] | [concepts/condition-and-storage](concepts/condition-and-storage.md#conflicts-and-gaps) |
| GE Xtend "up to 50,000 hours" (LM2500/TM2500 hot section); GE Vernova claim to extend SGT-800 intervals by up to 40,000 h / 900 starts | Search snippets | [unverified] / [vendor-claim] | [concepts/maintenance-and-life](concepts/maintenance-and-life.md#conflicts-and-gaps) |
| GE Vernova 2025 order progression 46 → 83 GW; Q2/Q3 2026 firm/reservation splits; "only 6 GW" Q3 2026 | Search summaries and trade press, not the 8-K | Quote with source type | [concepts/market-2024-2026](concepts/market-2024-2026.md#conflicts-and-gaps) |
| USP&E broker-fraud material; FBI 2020 PPE PSA; lien guides | Search snippets only (pages blocked); USP&E is an interested dealer | Use as pointers, not authority | [concepts/deal-mechanics-and-risk](concepts/deal-mechanics-and-risk.md#conflicts-and-gaps) |
| ISO 8528-5 G3 limits | Vendor (Kohler) summary, undated | Confirm against the standard | [concepts/electrical-basics](concepts/electrical-basics.md#conflicts-and-gaps) |
| Combustion-system start-time claims (shell warming "up to 75%", heat conservation "up to 57%") | Vendor statements | [vendor-claim] | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |
| CSA value anecdotes | Single-user opinions | Anecdote only | [concepts/records-and-inspections](concepts/records-and-inspections.md#conflicts-and-gaps) |

## Conflicts

Resolution key: **basis** = same machine, different measurement basis; **edition** = product uprate or newer document; **scope** = different things counted; **unresolved** = ask.

### Model ratings and identity

| # | Topic | Value A (source, date) | Value B (source, date) | Resolution / which to trust and why | KB file |
|---|---|---|---|---|---|
| C1 | LM6000 PF rating | 45.4 / 45.3 MW net, ISO, 50/60 Hz (GE Vernova catalog, 10/2025) | 43.3 MWe, ISO, no inlet/exhaust losses (Baker Hughes LM6000PF overview, 2021) | **Unresolved** by sources; different packagers and bases. Quote packager and basis | [models/ge-lm6000](models/ge-lm6000.md#conflicts-and-gaps) |
| C2 | LM6000 PC rating | 46,123 kW **shaft**, no losses (GE Aerospace marine sheet, ©2025) | 46.5 / 46.8 MW **net** (GE Vernova, 10/2025); 43,850 kW ISO (older GE brochure in La Luz Title V, 02/2022) | **Basis** and edition; name packager, basis and edition | [data/model-ratings](data/model-ratings.md#conflicts-and-gaps) |
| C3 | LM6000PC Sprint output by site | 43,850 kW ISO brochure; 48.5–50 MW per unit in California (Mariposa FDOC, 11/2010) | 42 MW permitted at 5,175 ft (La Luz, 02/2022); 39,191 kW guaranteed at 90 °F, 18% RH, 5,100 ft | **Basis** (ISO vs site, SPRINT); not an error | [concepts/site-fit](concepts/site-fit.md#key-facts) |
| C4 | LM6000 efficiency headline | "42%" (GE Aerospace); "over 42%" (Baker Hughes 2025) | "41%" (GE Vernova catalog p.57); 40% (NETL c.2006); 41.2% (NGGT 2001); 40.1–42% by variant (UKERC 2016) | **Basis** and variant; always name variant and date | [models/ge-lm6000](models/ge-lm6000.md#conflicts-and-gaps) |
| C5 | LM6000 PG speed | 3,930 rpm LP spool (GE 2010 deck; Baker Hughes PF+ 2025) | 3,850 rpm (GE Aerospace marine "mechanical drive", 2025) | **Unresolved**; different builds. A gearbox is needed at either frequency either way | [concepts/frequency-conversion](concepts/frequency-conversion.md#conflicts-and-gaps) |
| C6 | LM6000 gearbox | Course notes: PC/PD/PF need a gearbox at 50 Hz (H3) | GE Aerospace sheet does not explain the 50 Hz arrangement; PF+ 60 Hz gearbox inferred from 3,930 rpm, not stated by GE | Treat PF+ gearbox at 60 Hz as **[course-synthesis]**; confirm with the packager | [models/ge-lm6000](models/ge-lm6000.md#conflicts-and-gaps) |
| C7 | LM6000 fleet | >800 vs >900 units within the same 2010 GE deck | Later snapshots differ by vendor and date | Always date a fleet figure | [models/ge-lm6000](models/ge-lm6000.md#fleet-size-dated-snapshots) |
| C8 | TM2500 SAC rating | 35.9 MW net ISO 60 Hz (GE 2017 catalog, 12/2016) | 36.9 MW (GE Vernova factsheet, 09/2025) | **Edition**; use 36.9 for new data, 35.9 with the 31 MW hot-day figure | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#conflicts-and-gaps) |
| C9 | TM2500 DLE rating | 34.5 / 34.4 MW at 39.5 / 39.9% (factsheet, 09/2025) | 34.2 / 34.3 MW at 39 / 39.6%, ramp 20 MW/min (brochure, 03/2025) | Trust the **newer factsheet** (09/2025) | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#conflicts-and-gaps) |
| C10 | TM2500 headline output | "~37 MW / up to 37 MW" (SAC, 60 Hz) | ">34 MW" (DLE brochure); "up to 36 MW" (catalog p.16) | **Basis** (SAC vs DLE, frequency); DLE ≈34.5 MW | [data/model-ratings](data/model-ratings.md#conflicts-and-gaps) |
| C11 | TM2500 turndown, start | Turndown 35% (factsheet 09/2025); start 5 min cold metal (2017 plant page; 2025); 2x1 hot start 30 min | Turndown 50% 1x1 / 25% 2x1 (catalog); 10 min hot (2017 appendix); 2x1 hot start 35 min; TM2500+ "under 10 minutes" (2008) | **Definition** (GT vs plant; clock); quote with source | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#conflicts-and-gaps) |
| C12 | TM2500 / LM2500 fleet | TM2500 >8M h (web); LM2500 family >2,600 units / 140M+ h (GE 2025) | TM2500 "over 6 million" h (catalog p.16); 1,161 machines / >40M h (WTUI 2024 via CCJ) | **Scope** (all applications vs tracked industrial units; web blurs TM2500 and family) | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#fleet-size-dated) |
| C13 | Lease/sale TM2500 ratings | 22.5 MW each, 7 units = 157.5 MW (Fermi lease, 11/2025) | "approximately 25 MW" each (PREPA sale, 03/2024) | No basis stated in either; GE ratings are 34.4–36.9 MW. **Ask** | [data/model-ratings](data/model-ratings.md#conflicts-and-gaps) |
| C14 | LMS100 ratings over time | ~100 MW at 46% DLE (2003, gross, zero losses); 115/118 MW gross GT (2017) | 117/117 MW net at 43.5/44.3% (2019); 112.9/115.8 MW net at 43.0/43.9% (2025) | **Basis** (gross vs net, losses) plus PA → PA+; the 46% was never repeated. Use 2025 | [models/ge-lms100](models/ge-lms100.md#conflicts-and-gaps) |
| C15 | LMS100 details | Start 10 min (2003, 2013); plant min load 13% 1x1 / 6% 2x1 (2017); California fleet 3 GW (2017); supercore swap 24 h with PT module (2003); PR 42 (2003) / 42.5 (2017); exhaust <427 °C (2003), 440/432 °C (2019) | Start 8 min (2017+); plant min load 28% (2025); 2.8 GW (2019, 2025); "<4 days" (2026 web); PR 44.6 (2025); 419/414 °C (2025) | **Edition** and possibly definition (min load emissions-compliant?); use 2025 | [models/ge-lms100](models/ge-lms100.md#conflicts-and-gaps) |
| C16 | LMS100 1x1 CC by frequency | 50 Hz higher (142 vs 140 MW) (2019 sheet) | 60 Hz higher (2017, 2025) | Likely a 2019 sheet quirk; use 2025 | [models/ge-lms100](models/ge-lms100.md#conflicts-and-gaps) |
| C17 | "Highest simple-cycle efficiency" | GE: LMS100 "the highest simple cycle efficiency gas turbine in the world" (2019, 2025 factsheets; "one of the highest" 2026 web) | SGT-A65 43.8% gross (Siemens 2019); 9HA.02 43.9% net (GE 2017) | Same range; present each as the OEM's **[vendor-claim]** | [models/siemens-aero](models/siemens-aero.md#conflicts-and-gaps) |
| C18 | "Only 3-shaft machine" | Siemens on the SGT-A65 | LMS100 also has three rotating systems | Marketing wording | [models/siemens-aero](models/siemens-aero.md#conflicts-and-gaps) |
| C19 | GE frame ratings by edition | 2017 catalog (12/2016): 9HA.01 446; 7HA.01 289; 7HA.02 372; 9HA.02 544; 6F.03 82; 6B.03 44; 7E.03 91; 7F.05 241 MW at 39.8%; 9E.03 34.6%; 9HA.01 1x1 CC 659 MW | 2025 catalog (10/2025): 448; 290; 384; 571; 88; 45; 90; 239 MW at 38.5%; 34.3%; 680 MW. UKERC 2016: 9HA.02 519 MW | **Edition**; quote the 2025 catalog and name the edition (course harmonised to 448/290) | [models/ge-heavy-duty](models/ge-heavy-duty.md#conflicts-and-gaps) |
| C20 | First GE H-class | 2002 (UKERC 2016) | 2003 (GE catalog milestone) | Minor; say "early 2000s, Baglan Bay" | [models/ge-heavy-duty](models/ge-heavy-duty.md#conflicts-and-gaps) |
| C21 | SGT-800 ratings by edition | 47.5–53 MW (pre-2015) → 47.5–54 (~2015) → 47.5–57 (2017/2019 catalog) | 49.9–62.5 MW (2019 interactive) → 45–62 MW (2023 poster) | **Edition**; trust 2023 for current units; older units carry older ratings — check the plate | [models/siemens-industrial](models/siemens-industrial.md#conflicts-and-gaps) |
| C22 | SGT-800 details | NOx ≤20 ppm at 57 MW (2017 brochure); speed 6,608 rpm (older docs); 54 MW PR 21.4 (2017/2019 catalog) | 15–18 ppm (2019 catalog); 6,600 rpm; PR 21.6 (2019 interactive; Raddum 2020 for 57 MW) | NOx: trust newer for 2019-build hardware, but ask; speed "about 6,600 rpm"; PR unresolved (minor) | [models/siemens-industrial](models/siemens-industrial.md#conflicts-and-gaps) |
| C23 | SGT-800 fleet | 300 → 325 → 350 → 370 units | 620 | Growth plus counting basis (units sold vs installations); date it | [models/siemens-industrial](models/siemens-industrial.md#fleet-market-and-value) |
| C24 | SGT-750 | 38.15 MW / 40.2% (UKERC 2016); 39.81 MW, NOx <15 (Siemens ~2015) | 39.8 MW / 40.3%, NOx <9 (Siemens 2019; Raddum 2020) | **Edition** (uprates); use 2019 | [models/siemens-industrial](models/siemens-industrial.md#conflicts-and-gaps) |
| C25 | SGT-600 DLE NOx | <25 ppmv (NETL handbook, c.2006) | ≤9 ppmvd 3rd-gen DLE (Omterra, 2026) | **Generation** change; ask which DLE generation is fitted | [models/siemens-industrial](models/siemens-industrial.md#conflicts-and-gaps) |
| C26 | SGT-A35 gas-generator change | Within 24 h (Siemens/Omterra, ©2026) | As little as 8 h (Rolls-Royce via SecondWatt broker dossier, 11/2026) | Plan on **24 h**; 8 h is a best case from a broker source | [models/siemens-aero](models/siemens-aero.md#conflicts-and-gaps) |
| C27 | SGT-A35 RB older ratings | 33.1 / 33.7 MW at 3,429 rpm (engineering reference guide, not fact-checked) | Omterra 2026 tables (31.8–34.5 MW GT61/GT62) | Use **Omterra**; reference values are older textbook data | [models/siemens-aero](models/siemens-aero.md#conflicts-and-gaps) |
| C28 | SGT-A35 fleet | 750 → 800 units; 36 M → 38 M h | 900+ units; 50 M h | Growth over time; date it | [models/siemens-aero](models/siemens-aero.md#conflicts-and-gaps) |
| C29 | SGT-A65 | 53.1–66.0 MW, "under 10 minutes" (Siemens ~2015) | 59.6–70.8 MW, cold start "<7 minutes" (Siemens 2019) | **Edition** (uprate) | [models/siemens-aero](models/siemens-aero.md#conflicts-and-gaps) |
| C30 | Siemens heavy-duty ratings | SGT6-9000HL 405 MW (2019); SCC6-9000HL 595 MW net (2019); SCC5-9000HL 870 MW net >63% (2019); SGT5-8000H 425 MW (~2015); SGT6-5000F 250 MW; SGT5-4000F 40.7% | ~440 MW (2026, via Green Gas Turbines, secondary); 655 MW gross (2025); 880 MW gross >64% (2025); 450 MW (2019); 215/260 MW; 41.0% | **Edition plus basis** (net → gross); quote 440 MW as "2026, secondary source" | [models/heavy-duty-non-ge](models/heavy-duty-non-ge.md#conflicts-and-gaps) |
| C31 | GT24/GT26 pressure ratio | 32 (NETL handbook, c.2006) | 35 for GT26 (UKERC 2016) | Use **UKERC**; reheat machines are the exception to class ranges | [models/heavy-duty-non-ge](models/heavy-duty-non-ge.md#conflicts-and-gaps) |
| C32 | Solar Taurus 70 | 8,180 kWe (Solar power-gen page, index only) | 7,965 kWe (Solar oil-and-gas page, index only) | **Unresolved**; ask for the package datasheet | [models/solar-turbines](models/solar-turbines.md#conflicts-and-gaps) |
| C33 | Solar Titan 130 | 16,530 kWe (current page) | 15,000 kWe (older sheet, ©2009); 14.8 MW (BC report, 03/2013) | Older builds carry older ratings; **check the plate** | [models/solar-turbines](models/solar-turbines.md#conflicts-and-gaps) |
| C34 | Solar Titan 350 | 34 / 38 MWe (genset) | 35 / 39 MW (shaft) | **Basis** (generator vs shaft); 39.4% calculated vs 39.3% listed at 34 MW is rounding | [models/solar-turbines](models/solar-turbines.md#conflicts-and-gaps) |
| C35 | Mitsubishi H-25 | 41.0 MW (current page) | "40 MW class" (Americas page); ~29.9 MW (older Hitachi brochure); 42 MW uprate (Turbomachinery, index only) | Different builds; **check the plate** | [models/mitsubishi-aero-and-h25](models/mitsubishi-aero-and-h25.md#conflicts-and-gaps) |
| C36 | Wärtsilä 50SG | 18.8 / 19.2 MW at ">48%" (POWER launch article, pre-2020) | 18.434 / 18.875 MW at 50.2 / 50.0% (Wärtsilä leaflet, 2022) | Trust the **2022 leaflet** | [models/reciprocating-engines](models/reciprocating-engines.md#conflicts-and-gaps) |
| C37 | Jenbacher J920 | Start 5 min (INNIO brochure 2020); efficiency 48.7% headline | Start 2 min (Jenbacher page ©2026); 49.1 / 49.9% (PowerPack brochure, index only, different basis) | Start "2–5 min by version"; trust **48.7%** as headline | [models/reciprocating-engines](models/reciprocating-engines.md#conflicts-and-gaps) |
| C38 | Jenbacher J620 Fast Start | 3,114 kW (overview line) | 3,043 kW (table), same page ©2026 | **Unresolved** | [models/reciprocating-engines](models/reciprocating-engines.md#conflicts-and-gaps) |
| C39 | Bergen efficiency | "up to 50%" | No model datasheet | 2018 family-level marketing maximum, not a model figure | [models/reciprocating-engines](models/reciprocating-engines.md#conflicts-and-gaps) |
| C40 | ProEnergy PE6000 | "13 sets, 650 MW" to Crusoe (TechRepublic, 12/2025) → 50 MW per "set" | About 48 MW per unit, sold as two-turbine blocks (IEEE Spectrum, 10/2025); 48,972 kW net at HV bushings (ProEnergy, 01/2026) | 13 × 48 = 624 MW fits single units, not blocks (~1.25 GW). "Set" undefined: **ask**. "About 48 MW" fits the net HV figure rounded | [models/proenergy-pe6000](models/proenergy-pe6000.md#conflicts-and-gaps) |
| C41 | CC efficiency record | 62.22% Bouchain 9HA.01 (GE, 2016; reference guide calls it "the record") | 63.62% Joetsu Unit 1 (12/2022, via Guinness/KTH); Siemens HL ">64%" gross (2025 OEM claim) | All **time-stamped** claims; quote with date and basis | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |
| C42 | CC efficiency in a 2006 handbook | ">60% CC now common" | "typically 58–60%" (same NETL chapter, c.2006) | Internally inconsistent; 60%+ optimistic for 2006 | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |
| C43 | Aero vs frame performance table | Reference guide: ceilings 42% aero / 38% frame (undated, not fact-checked) | Current OEM: LMS100 43.9%, 9HA.02 44.0% SC net (10/2025) | Current OEM figures govern; table is textbook | [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#conflicts-and-gaps) |
| C44 | Variant drift (UKERC vs thesis) | SGT-750 38.15 MW / 40.2%; SGT-800 53 MW / 39% (UKERC 2016) | 39.8 MW / 40.3%; 57 MW / 40.1% (Raddum 2020) | **Edition**; canonical values in model files | [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#conflicts-and-gaps) |
| C45 | APR Energy fleet deal parties | Atlas Corp named | Fortress Investment Group named (same article) | Buyer/seller account muddled; no price. **Unresolved** | [cases/transactions-and-offers](cases/transactions-and-offers.md#conflicts-and-gaps) |
| C46 | Generator SGen-3000W | 600–1,270 MVA; older voltages, PF, blower, coolers, seals, excitation (Siemens 2008) | Up to 1,300 MVA (540 MVA lower bound on cover, none in table) (Siemens 2021) | Cite **2021** as current | [data/electrical-equipment](data/electrical-equipment.md#conflicts-and-gaps) |
| C47 | Generator SGen-1000A | PF 0.85; "up to 98.94%" (2008, "world record") | PF 0.8–0.9; ">98.8%" (2012) | Use **2012**; 1000A band (165–350 MVA) sits inside SGen-100A-2P (25–370 MVA): probable rebrand (inference) | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#conflicts-and-gaps) |
| C48 | Stator cooling conductor | Hollow copper (wymhacks, 12/2025) | Hollow stainless steel (Siemens SGen-3000W, 2021) | Both exist; for SGen-3000W follow **Siemens** | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#conflicts-and-gaps) |

### Performance, starts and site

| # | Topic | Value A (source, date) | Value B (source, date) | Resolution / which to trust and why | KB file |
|---|---|---|---|---|---|
| P1 | LM6000 ramp | 50 MW/min: 1x1 CC plant (GE); GT from 25% load (GE 2017 catalog); Green Gas Turbines (2025/26) | 30 MW/min plant ramp, PF+ simple cycle (GE factsheet 09/2025) | Say "**about 30–50 MW/min**", name the configuration (fact-check log) | [models/ge-lm6000](models/ge-lm6000.md#start-ramp-turndown) |
| P2 | Aero ramp generally | "Up to 30 MW per minute" (reference guide) | LM6000 up to 50 MW/min; LMS100 50 MW/min (never 500) | Use ≈30–50 MW/min for aeros; reference guide is textbook | [concepts/technology-selection](concepts/technology-selection.md#conflicts-and-gaps) |
| P3 | Generic ramp rule | 20%/min (Raddum, 2020) | UKERC 2016: frames 7–15%/min typical; aeros up to 120%/min | Always name the class | [data/rules-of-thumb](data/rules-of-thumb.md#conflicts-and-gaps) |
| P4 | Plant ramp in permits | >12 MW/min (plant) | Up to 25 MW/min (general footnote) | Plant vs unit and different documents; quote with page | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |
| P5 | LM6000 start time | 10 min (GE 2010 deck, includes synchronizing); La Luz guarantee 10-min start to base load with SCR purge | 5 min (GE 2017 and 2025 catalogs, 2026 web: hot start to full power) | Different **clocks and eras**; define the clock | [models/ge-lm6000](models/ge-lm6000.md#start-ramp-turndown) |
| P6 | SPRINT gain | +4% output and efficiency above 90 °F (Pico Staff Assessment, CEC, 03/2003) | ~+15% (water-injected) / +11% (DLE) at ISO (GE via Mariposa FDOC, 11/2010); +10–40% (DOE NGGT study, 12/2001) | **Condition-dependent**; quote with ambient and model | [concepts/site-fit](concepts/site-fit.md#conflicts-and-gaps) |
| P7 | Altitude derate at La Luz | Rule (−1.1% per 100 m) gives ~17% | Permits: 42.3 vs 49.7 MW at 59 °F = ~15% | Rule is for **screening only**; use permit-to-permit 15% | [data/rules-of-thumb](data/rules-of-thumb.md#conflicts-and-gaps) |
| P8 | Hot-day rule vs GE | Rule gives ~32 MW for a TM2500 at 30 °C | GE: ~31 MW (2017 rating) | Rule is approximate; use OEM curves where available | [data/rules-of-thumb](data/rules-of-thumb.md#conflicts-and-gaps) |
| P9 | Mariposa heat rate | 8,591 Btu/kWh LHV (FDOC p.87) | 8,566 Btu/kWh at 59 °F with evaporative cooling (FDOC Table 1 p.13; RTC p.3) | Same permit, different **conditions**; quote with page | [concepts/plant-basics](concepts/plant-basics.md#conflicts-and-gaps) |
| P10 | Frame minimum load | "Frames not capable of operating at less than 60% capacity" (Mariposa FDOC, 2010, applicant/agency text) | GE 2025 GT turndown 20–49%; 2x1 plant minimum 15–27% (GE Vernova catalog, 10/2025) | Different **eras and definitions** (emissions-compliant vs mechanical; plant configuration) | [models/ge-heavy-duty](models/ge-heavy-duty.md#conflicts-and-gaps) |
| P11 | DLE minimum compliant load | ~60% gas / 65% liquid (PI Ltd / Oil & Gas UK, 02/2015, offshore advocacy); SoLoNOx 60–100% | RB211/Trent 44–49% (Rolls-Royce data in BC report, 03/2013); Solar ~50% (BC 2013); ~50%, ~35% with upgrades (SemiAnalysis, 09/2026); LM6000 DLE GT turndown 50% (GE) | **Model- and upgrade-specific**; ask for the unit's compliant load range in writing | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| P12 | Availability | 88–90% typical plants (WSP, ~2025) | "Low-to-mid 90%" turbines (AOGR, ~10/2026, vendor-adjacent); NERC GADS 1996–2000 CC 90.96% | **Scope** (plant vs turbine) and date; quote with source | [concepts/plant-basics](concepts/plant-basics.md#conflicts-and-gaps) |
| P13 | Compressor work share | ~50% (NETL handbook, c.2006) | 50–70% (UKERC, 2016); ~48% modelled (KTH, 2023) | Compatible: "**half or more**" | [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#conflicts-and-gaps) |
| P14 | Pressure ratio by class | NETL: industrial ~16:1, aero ~30:1 (but GT24/26 32:1 in the same book) | UKERC 2016: frames 12–24, GT26 35; aeros up to 42 | Use **UKERC**; reheat machines are the exception | [concepts/technology-selection](concepts/technology-selection.md#conflicts-and-gaps) |
| P15 | Inlet particle sizes | >5 µm erode, <1 µm cause most fouling (EPRI study via CCJ 2017) | <5 µm foul, >10 µm erode (reference guide) | Overlapping; prefer the **dated EPRI/CCJ** figures | [concepts/gas-turbine-principles](concepts/gas-turbine-principles.md#conflicts-and-gaps) |
| P16 | Time-to-power claims | TM2500: 14 days install; 30 days from contract; <3 weeks on site; 42 days (Bahamas). XPRESS: 13 days / 2 weeks / <30 days | TM2500 <3 months NTP to commissioning; Taiwan 180 MW XPRESS project about 10 months | Each claim measures a **different interval**; talk project schedules | [data/lead-times](data/lead-times.md#conflicts-and-gaps) |
| P17 | Steam-side start | 6F.03 2x1 35 min | 6F.03 1x1 45 min (same catalog) | Catalog oddity (see E17) | [concepts/cycles-and-steam-side](concepts/cycles-and-steam-side.md#conflicts-and-gaps) |

### Maintenance, life and condition

| # | Topic | Value A (source, date) | Value B (source, date) | Resolution / which to trust and why | KB file |
|---|---|---|---|---|---|
| M1 | LM6000 hot section / major | 25,000–30,000 h / 50,000–60,000 h (VBR Turbine Partners, accessed 11/2026 [vendor-claim]) | ~25,000 h / ~48,000 h for LM engines (GE Vernova at WTUI, via CCJ 2025 [trade-press]); 25,000 / 50,000 h (Baker Hughes LM6000PF 2021 and PF+ 2025, identical, possibly carried over [OEM]) | Trust **GE Vernova (latest OEM statement)**; present all as typical, not guaranteed. WTUI users warned 25,000 h is treated as a planning certainty when parts sometimes fall short | [concepts/maintenance-and-life](concepts/maintenance-and-life.md#conflicts-and-gaps) |
| M2 | Year-based aero intervals | 3–4 years hot section; 6–8 years major (VBR) | Hour-based figures (GE) | Year figures assume a duty; **hours are more reliable** | [data/maintenance-intervals](data/maintenance-intervals.md#conflicts-and-gaps) |
| M3 | 6B.03 / 7E.03 HGP | 24,000 h / 1,200 starts; major 48,000 / 2,400 (GER-3620P, 2021, Fig. 7 example) | 32,000 / 64,000 h with PIP hardware (Fig. 36) | Unknown hardware → **shorter** figure; longer only with proof of PIP | [data/maintenance-intervals](data/maintenance-intervals.md#conflicts-and-gaps) |
| M4 | 6F.03 interval | 32k (catalog/web, combustion and HGP) | 24,000 h (GER-3620P Fig. 36) | Hardware or edition difference; **ask** which applies | [models/ge-heavy-duty](models/ge-heavy-duty.md#conflicts-and-gaps) |
| M5 | Frame rotor life | 144,000 factored hours | 200,000 factored hours | F vs B/E assignment **garbled** in extraction; CCJ uses 200,000 for B/E. Verify against GER-3620P Fig. 44 before quoting | [data/maintenance-intervals](data/maintenance-intervals.md#conflicts-and-gaps) |
| M6 | Aero major turnaround | GE "<50 days" (engine exchange) | ProEnergy 120 days after induction (own engine) | **Not comparable**: pool swap vs your own engine back | [data/lead-times](data/lead-times.md#conflicts-and-gaps) |
| M7 | LM6000 borescope interval | 4,000 h / 450 cycles / annually, whichever first (GE 2010 deck [OEM-old]) | Every 4,000–8,000 h (VBR [vendor-claim]) | Use **GE** as the OEM figure (dated); vendor range is a recommendation | [concepts/records-and-inspections](concepts/records-and-inspections.md#conflicts-and-gaps) |
| M8 | LMS100 cycling | "No multipliers for cycling" (GE 2003/2005) | Field cycling damage; SAC failed its 25,000-h life goal (CCJ 2017, 2025) | Treat GE's statement as a **launch-era claim** | [concepts/maintenance-and-life](concepts/maintenance-and-life.md#conflicts-and-gaps) |
| M9 | FT8 hot-section interval | Fixed 25,000 h (Mitsubishi) | Users call for cycle-based intervals (FT8 users, 2024) | Hours-only counting **understates** peaker wear | [models/mitsubishi-aero-and-h25](models/mitsubishi-aero-and-h25.md#conflicts-and-gaps) |
| M10 | Generator rotor-out interval | GEK 103566: 60-month major (1994) → repair-driven only (Rev L, 2017) | BRUSH Level 3 at 100,000 h (CCJ 2025); Brush 50,000 h (forum quote) | **Philosophy and model** differences; quote no single interval | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#conflicts-and-gaps) |
| M11 | Robotic vs rotor-out inspection | "Comparable and very often superior" (EPRI, 2000); one site reached 138k h on RoGIS plus inspections | Robot "unlikely to meet the quality level" of direct visual (Ilie, 2017); expensive, may lead to rotor removal anyway (Maughan); forum: RoGIS potentially "unreliable" | **Present both sides**; judgment per unit | [concepts/condition-and-storage](concepts/condition-and-storage.md#conflicts-and-gaps) |
| M12 | Hipot | "Powerful but controversial" (Maughan, CCJ 2017) | Questions remain after ~100 years of use; VLF equivalence studied (EPRI) | **Judgment call**; agree before testing | [concepts/condition-and-storage](concepts/condition-and-storage.md#conflicts-and-gaps) |
| M13 | Global VPI reliability | >1,650 GVPI windings since 1988, 25.5 M h, 322,000 starts, no insulation-caused stator failures (Siemens via CCJ No. 53 [OEM claim]) | "Numerous VPI stator failures since 2017!!!" (AGTServices advert, CCJ No. 81 [vendor-claim]) | **Both interested parties**; no neutral data | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#conflicts-and-gaps) |
| M14 | 18Mn-18Cr retaining rings | Some OEMs recommend time-based inspection | EPRI: damage event-driven, not time-based; GEK 103566J targets 18Mn-5Cr rings | Follow EPRI logic for 18-18; replace or inspect 18-5 more often | [concepts/condition-and-storage](concepts/condition-and-storage.md#conflicts-and-gaps) |
| M15 | Insulation resin | Maughan: resin type matters little (labelled controversial) | Other practice | Opinion; not a rule | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#conflicts-and-gaps) |
| M16 | Rotor turning in storage | GE does not recommend long-term barring (forum) | Turn 180° every six months (utility manual) | Both low-grade; **follow the OEM manual** | [concepts/condition-and-storage](concepts/condition-and-storage.md#conflicts-and-gaps) |
| M17 | SCR catalyst life | 1,000 h | 40,000 h | "Depends on duty"; not a design number | [data/maintenance-intervals](data/maintenance-intervals.md#conflicts-and-gaps) |

### Emissions, permits and fuels

| # | Topic | Value A (source, date) | Value B (source, date) | Resolution / which to trust and why | KB file |
|---|---|---|---|---|---|
| F1 | SCR NOx removal | 65–90% (EPA AP-42, 04/2000) | >90% and 90–95% (BC MoE, 03/2013); 80–90% (UKERC, 2016); ~90% (La Luz, 02/2022) | Technology improved and baselines differ: use "**about 90%**" | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F2 | SCR temperature window | Conventional: 450–850 °F (EPA 2000); 315–400 °C (BC 2013); 200–425 °C, zeolite to ~580 °C (UKERC 2016); best 600–700 °F (Mariposa 2010) | High-temperature formulations: 400–600 °C (BC); >800 °F (Mariposa); 800–1,000 °F "typical" (La Luz 2022) | Consistent once **catalyst type** is stated; simple-cycle plants use high-temperature catalysts | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F3 | NOx vs load | NOx falls at lower load (EPA, BC) | DLE NOx rises below ~60% (pilot enrichment) (PI Ltd, 2015) | Both correct for different hardware | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F4 | DLE maturity | "Not yet fully mature" (PI Ltd, 2015, offshore, advocacy) | "Well developed" (BC, 2013); majority of new turbines lean premix (EPA, 2000) | **Context**: onshore pipeline gas favours DLE; variable offshore gas does not | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F5 | DLE NOx cut | "Up to 90%" (PI Ltd) | "Up to 97%" (Wikipedia) | Quote ppm outcomes instead (9–25 ppm before SCR) | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F6 | Steam-injection efficiency | 2–3% penalty (EPA, 2000) | "No significant reduction" (BC, 2013) | System vs turbine **accounting**; unresolved | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F7 | Water-injection NOx | 42 ppm (1980s–90s) → 25 ppm present (BC) | 25 ppm gas / 42 ppm liquid (GE LM6000 deck 2010; Mariposa) | Consistent once **fuel and era** are noted | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F8 | NOx formation mechanisms | Three: thermal, prompt, fuel (EPA) | Two (BC); BC names inlet air temperature as a driver | Use **EPA**; present flame temperature as the driver | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |
| F9 | La Luz uncontrolled CO | 40 ppm in calculations (34 ppm max + 17.65% margin) | 110 ppm on the GE guarantee sheet; 7–34 ppm in performance decks | Depends on conditions; **do not quote one "typical"** value | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| F10 | Ammonia slip limit | 5 ppm (California permits) | 10 ppm (La Luz, NM) | Both real; **jurisdictions differ** | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| F11 | Mariposa startup and annual limits | Text: startup 14.2 lb NOx, 17.3 lb CO, 1.4 lb POC; NOx 45.9 tpy, CO 27.3 tpy (Table 14); daily 1,130 / 949 / 97 lb (Table 12); Appendix arithmetic 18.79 lb CO / 1.60 lb POC; POC cost-effectiveness $8,822/ton (text) | Conditions: per-event 14.1 lb CO, 1.1 lb POC (17.3 and 1.4 are hourly); 45.6 / 27.2 tpy (condition 20a); 1,100 / 934 / 95 lb (condition 19); $13,339/ton (worksheet); shutdown 3.2 / 2.7 / 0.12 lb are 15-min limits vs manufacturer 8-min 2.7 / 2.4 / 0.047 lb | Trust the **permit conditions** (BAAQMD lowered some limits after comments) | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |
| F12 | Mariposa PM limits | PDOC: 2.5 lb/hr hourly PM10; Table 32 footnote steady-state SOx/PM 0.91 / 2.5 lb/hr; commissioning PM10/SOx 17.6 lb/day, 0.91/2.5 lb/hr | FDOC: annual facility limit 2.53 tpy lower; Table 2b 2.2 lb/hr is an average; elsewhere 1.35 / 2.2 lb/hr; 20 lb/day | Use the **FDOC conditions** | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| F13 | Combustor at Pico | Water injection with "standard combustors" (Pico SA p.13–14, p.249, p.272; water balance shows NOx water) | "Dry low-NOx combustors" (efficiency section, p.342) | **Water injection** is more credible | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |
| F14 | La Luz minor figures | Ammonia tank 6,000 gal; CO₂ factor 53.02 kg/MMBtu (text) | 4,962 gal; 53.06 kg/MMBtu (table) | Minor; quote with page | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |
| F15 | GWP vintages | CH₄ 21, N₂O 310 (Mariposa, 2010) | CH₄ 25, N₂O 298 (La Luz, 2022) | Different IPCC vintages; use the one the permit uses | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |
| F16 | EPA January 2026 turbine rule | 5 ppm NOx floor (SemiAnalysis, 09/2026 [analyst]) | Law-firm and SELC readings: loophole closed vs permitting relief | Rule text **not read**; check the Federal Register before relying on 5 ppm | [data/emission-limits](data/emission-limits.md#conflicts-and-gaps) |
| F17 | LM6000 NOx wording | PF 15 ppm (GE table) | Baker Hughes DLE 1.5 "<25 ppm at 75–100% load" | Different packager statements and load ranges; ask for the guarantee | [models/ge-lm6000](models/ge-lm6000.md#conflicts-and-gaps) |
| F18 | Hydrogen capability, GE aeros | LM6000 DLE 35%, SAC 100% (GE Vernova catalog 2025); TM2500 +G4 SAC 75% with package changes; LM2500XPRESS "up to 75%" (web ©2026) | GE 2024 fuel white paper (text largely from ~2018): aero DLE 5%, SAC 35–85%; TM2500 factsheet 35%; XPRESS DLE fact sheet 35%; Baker Hughes 9% vol experience; LM6000 needs separate start fuel above 5% | High values are **capability with hardware changes**; quote the combustor-specific, demonstrated figure | [concepts/fuels](concepts/fuels.md#conflicts-and-gaps) |
| F19 | Hydrogen capability, Siemens | SGT-800 75% capability (2023); "100% by 2025" target; SGT-600 75% | SGT-800 30% in a real project (Leipzig Süd); SGT-600 60% on the same page; 2025 target not confirmed met | Trust the **demonstrated** figure | [concepts/fuels](concepts/fuels.md#conflicts-and-gaps) |
| F20 | Hydrogen flame speed | 770 vs 54 cm/s, ≈14× (UKERC) | ~3 vs ~0.3 m/s, 10×; 2.82 vs 0.45 m/s, ≈6× (KTH) | Say "**roughly ten times**" (fact-check log) | [concepts/fuels](concepts/fuels.md#conflicts-and-gaps) |
| F21 | Data-center permit ppm | xAI Memphis 2 ppm with SCR (chamber press release) | Permit text not seen; Southaven and Stargate ppm not found | Treat as [unverified] until the permit is read | [concepts/emissions](concepts/emissions.md#conflicts-and-gaps) |

### Electrical

| # | Topic | Value A (source, date) | Value B (source, date) | Resolution / which to trust and why | KB file |
|---|---|---|---|---|---|
| L1 | Reactive-power requirement | 0.95 leading – 0.95 lagging at the POI (FERC Order 827, 06/2016) | 0.95 leading – 0.90 lagging at generator terminals (CAISO, 10/2019) | Both valid in context; **the grid operator's rule governs**. Later FERC amendments not confirmed | [concepts/electrical-basics](concepts/electrical-basics.md#conflicts-and-gaps) |
| L2 | GSU lead time | 144 weeks (Wood Mackenzie Q2 2025, via EEPower 08/2025) | 143 weeks (search summary, slight fall); ">160 weeks by Q1 2026" (one article, uncorroborated) | Use **144 weeks with its date** (≈2.5–3 years) | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#conflicts-and-gaps) |
| L3 | Generator re-rated at 50 Hz | Same output (Eng-Tips forum) | 5/6 of output (Eng-Tips forum) | **Neither**; use the volts-per-hertz principle qualitatively; OEM re-rating required | [concepts/frequency-conversion](concepts/frequency-conversion.md#conflicts-and-gaps) |
| L4 | TM2500 without gearbox / dual frequency | Reseller: TM2500 converts without a gearbox; dual-frequency pair ~22/19 MW (60/50 Hz) | Not in any GE document; GE ratings 34.4–36.9 MW | **Do not use** reseller figures; GE ratings govern | [concepts/frequency-conversion](concepts/frequency-conversion.md#conflicts-and-gaps) |
| L5 | LM2500 50 Hz power-turbine speed | 3,000 rpm (industry practice) | Baker Hughes 1,500–3,150 rpm is an operating range; no downloaded GE document confirms | Treat 3,000 rpm as [general-practice] | [concepts/frequency-conversion](concepts/frequency-conversion.md#conflicts-and-gaps) |
| L6 | Pico transformers | Three-winding step-up transformers, STG sharing one (Pico SA p.14) | A dedicated 13.8/115 kV transformer per generator (p.355) | **Unresolved** | [concepts/generators-switchgear-gsu](concepts/generators-switchgear-gsu.md#conflicts-and-gaps) |
| L7 | TM2500 DLE power factor | 0.90 PF (GE brochure, 03/2025) | 0.85 typical for 60 Hz generators (GE catalog) | Not an error: check the 0.90 machine against the buyer's reactive requirement | [data/electrical-equipment](data/electrical-equipment.md#conflicts-and-gaps) |

### Market, prices and lead times

| # | Topic | Value A (source, date) | Value B (source, date) | Resolution / which to trust and why | KB file |
|---|---|---|---|---|---|
| K1 | Used-turbine price level | $1.5–1.7M/MW used, ~$1.3M/MW refurbished (Origin Partners via Reuters, 11/2026 [broker]) | ~$0.43M/MW for 2 × 14.5 MW Solar (ReflowX via Reuters, 11/2026 [broker]); $1–1.5M/MW (In Practise interviewer remark, 01/2026 [unverified]) | Factor of 3+; **no scope** stated. Trust: documented transactions (PREPA) > broker indications > interview remarks; none is a quote | [concepts/value-and-pricing](concepts/value-and-pricing.md#conflicts-and-gaps) |
| K2 | Used vs new benchmarks | Used $1.5–1.7M/MW (Origin, 11/2026) | EIA aero plant $1,606/kW (2023$, 01/2024); Woodmac new turbine ~$600/kW by end-2027 (turbine only) | Explained by **scope** (package vs turbine), **scarcity premium** (3–6 years saved for a buyer earning $10–25M/MW-year) and **size** [course-synthesis] | [data/prices](data/prices.md#conflicts-and-gaps) |
| K3 | EIA vs market | EIA $836/kW H-class SC; $1,606/kW aero SC (2023$, 01/2024 [gov]) | S&P ~$2,400/kW new GE H-class CC (05/2025); BNEF $2,157/kW CC average (2025) | Use recent figures for today; EIA only as a **2023 baseline** and for the aero ≈ 2× frame ratio | [data/prices](data/prices.md#conflicts-and-gaps) |
| K4 | Aero lead time | ~40 months (Enverus via PGJ, 09/2026); LM6000 / SGT-A35 3–5 years (IEEE Spectrum, 10/2025) | 12–24 months (reference guide "2026 projection") | Trust the **dated market** sources; guide is textbook | [concepts/technology-selection](concepts/technology-selection.md#conflicts-and-gaps) |
| K5 | Frame lead time | ~6 years (Wood Mackenzie via Reuters, 11/2026) | 4–6 years (reference guide) | Consistent at the top end; use the dated figure | [concepts/technology-selection](concepts/technology-selection.md#conflicts-and-gaps) |
| K6 | Recip lead time | "A year or two" (TechRepublic, 12/2025); 8–10 months factory (Wärtsilä marketing); 8–14 months (USP&E) | "Two to three years or longer for medium-speed" (AOGR, 2026); "a month to a year or more" (TechRepublic, 03/2026) | Different **products, scopes and dates**; plan "about 1–2 years, some faster"; ask for a dated slot | [data/lead-times](data/lead-times.md#conflicts-and-gaps) |
| K7 | Siemens Energy Q3 FY2026 backlog | ~69–70 GW | 95 GW (69 GW firm + 26 GW reservations; search summary) | Sources differ on reservations; use the **FY2026 earnings release** (104 GW commitments incl. 39 GW SRAs, 11/2026) | [concepts/market-2024-2026](concepts/market-2024-2026.md#conflicts-and-gaps) |
| K8 | Data-center demand scale | 29.6 GW US BTM gas through 2030 (Enverus, 09/2026); 75 GW orders (SemiAnalysis, 09/2026) | ~10 GW operating/under construction (Wärtsilä); six operating sites ~1 GW (S&P); >35 GW by 2030 (Omdia) | **They count different things**; quote with basis | [concepts/data-center-power](concepts/data-center-power.md#conflicts-and-gaps) |
| K9 | Revenue per MW | $100B per GW-year (SemiAnalysis, aggressive) | $9.7–25M per MW-year from public contracts (Modo Energy, 09/2026) | Prefer **Modo** | [concepts/data-center-power](concepts/data-center-power.md#conflicts-and-gaps) |
| K10 | Engines vs turbines: land, redundancy, LCOE, GHG | Wärtsilä: 20–30% thermal redundancy vs 85–95% oversizing for CCGT; LCOE 15–30% lower | GE: hundreds of engines for 500 MW; ~42% lower GHG (GWP20) for aeros vs high-speed engines | Both OEM; **no neutral study**. Teach the logic, do not promise a winner | [concepts/technology-selection](concepts/technology-selection.md#conflicts-and-gaps) |
| K11 | Overhaul costs | VBR table (01/2025): LM6000 HS €1.3–2.2M, major €3.5–4.5M; LM2500(+) HS €550k–1.2M, major €1.8–2.5M | Frame figures from search-summary vendor content | No price year; **orders of magnitude** only | [data/prices](data/prices.md#conflicts-and-gaps) |

### Data-center projects and deals

| # | Topic | Value A (source, date) | Value B (source, date) | Resolution / which to trust and why | KB file |
|---|---|---|---|---|---|
| D1 | xAI turbine counts | Colossus 1: 35 seen early 2025; 15 permanent approved 07/2025 | 12 permanent (another report); Southaven: 7 (09/2025), 41 permitted (03/2026), 69 reported (07/2026); also 27 | **Different dates, sites, permanent vs temporary**; date every count | [cases/data-center-projects](cases/data-center-projects.md#conflicts-and-gaps) |
| D2 | Stargate Abilene XPRESS | ~35 MW per unit; 29 units "nearly 1 GW", 1.015 GW (GE, DCD) | 34 MW per unit; 986 MW (Tom's Hardware, 07/2025) | Rounding and basis; gas as prime vs backup also disputed. Say "for the Stargate campus" | [models/ge-lm2500-tm2500](models/ge-lm2500-tm2500.md#conflicts-and-gaps) |
| D3 | Colossus 2 batteries | 720 Megapacks ≈2.8 GWh (Canary) | 3.3 GWh (company); "2,000 MW" (MLGW CEO) | Energy vs power and different counts; quote with source | [cases/data-center-projects](cases/data-center-projects.md#conflicts-and-gaps) |
| D4 | Meta Socrates equipment | Turbines and engines (Williams) | Solar turbines only (Cleanview, index only) | **Unresolved**; trust the developer statement over a tracker | [cases/data-center-projects](cases/data-center-projects.md#conflicts-and-gaps) |
| D5 | Crusoe–Bergen | "Approximately 750 MW" of B36:45V20AG2 at 12.5 MWe (Piller, index only) | 27 units mentioned (≈340 MW) | **Unresolved**; unit count or scope unclear | [cases/transactions-and-offers](cases/transactions-and-offers.md#conflicts-and-gaps) |
| D6 | July 2026 load-loss event | ~3,000 MW (Texas RE) | ~3,800 MW (NRC-hosted deck summary) | Use **Texas RE** (~3,000 MW) | [cases/data-center-projects](cases/data-center-projects.md#conflicts-and-gaps) |
| D7 | VoltaGrid batteries | "Zero reliance on battery storage" (VoltaGrid) | Joule (1.1 GWh) and Monarch use BESS | Marketing claim for one design, not an industry norm | [concepts/data-center-power](concepts/data-center-power.md#conflicts-and-gaps) |
| D8 | Mariposa hours | 4 × 5,200 h = 20,800 h per-turbine caps | 16,900 h combined cap | **Intentional** permit flexibility, not an error | [concepts/plant-basics](concepts/plant-basics.md#conflicts-and-gaps) |
| D9 | Pico other figures | STG enclosure 57 ft (AFC) | ~25 ft (staff) | Trust staff assessment; minor | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |
| D10 | Dated permit content | Pico (2003): Cal-ISO protocols, NERC 1996–2000, "typical baseload ~35%"; Mariposa (2010): EMx/XONON status, 2003/2009-dollar costs, 600 h/200 starts | Current practice | Use as **historical** evidence; La Luz Unit 2 and Orange Grove current status unknown | [cases/us-peaker-and-cc-plants](cases/us-peaker-and-cc-plants.md#conflicts-and-gaps) |

## Gaps

What the knowledge does not cover, by topic, with the nearest available fact and the question to ask instead. "Nearest fact" values carry the same caveats as their home files.

### Model ratings and data

| Gap | Nearest available fact | Ask instead |
|---|---|---|
| LM6000 PG/PH current ratings and efficiency | ~55–60 MW chart value, ">93% part commonality with PC" (GE deck, 2010 [OEM-old]); PG marine 52,689 kW shaft (GE Aerospace, 2025) | Packager datasheet with basis, edition and gearbox arrangement |
| Official GE definition of TM2500 "Gen 4/6/8" | "GEN8" is APR Energy fleet shorthand, "up to 35 MW" [vendor-claim] | Engine model (LM2500, + or +G4), SAC/DLE, generator model, build year, trailer count |
| LM2500+ and base LM2500 current GE Vernova package ratings | 2017 catalog and marine/Wikipedia data only | Current GE or Baker Hughes datasheet |
| Mitsubishi J-class (M501J/M701J/JAC) and M701 MW ratings | Joetsu CC record 63.62% (2022) | Mitsubishi Power datasheet |
| Ansaldo GT26/GT36 current ratings | GT26 281 MW, 38.3% (NETL c.2006 [gov]) | Ansaldo datasheet |
| FT8 SWIFTPAC (fixed) ratings; FT8/FT4000/H-25 package weights, NOx guarantees, prices; H-25 fleet unit count | FT8 MOBILEPAC 30,941 kW (60 Hz); FT8 footprint; H-25 fleet hours | Mitsubishi Power package sheet and guarantee |
| Kawasaki M1T-21 MW; SGT-300, SGT-100, SGT-500 ratings | Names only | OEM sheet |
| Solar current datasheets (all ratings index-only); Mars 100 / Titan 350 / Taurus 60/65 pressure ratios; Titan 350 stage count; Solar weights and dimensions | Index-only Solar page ratings (e.g. Titan 130 16,530 kWe) | Solar package datasheet for the exact unit |
| SGT-800 ambient derate values | Curve exists in the 2017 brochure, values not extracted | OEM ambient curve for the rating |
| Caterpillar G3516/G3520 ratings and efficiency; mtu ratings beyond the 20V4000 L64; J620 start time; Bergen heat rate, start time, footprint, weight | G3516 Fast Response ~7 s start [vendor-claim]; mtu 2.8 MW, 45 s [vendor-claim] | Current OEM sheets |
| PE6000 heat rate, start, ramp, combustor, NOx before SCR, generator, footprint, weight, price, frequency arrangement, 50 Hz offer | 48,972 kW net at HV bushings (ProEnergy, 01/2026) | ProEnergy performance guarantee sheet |
| LMS100 generator voltage | Decoded 2013 fact sheet (corrupted) | Current GE generator data sheet |
| 9HA.02 2x1 data beyond the catalog | GE Vernova catalog, 10/2025 | GE plant proposal |
| Siemens SGT5/SGT6 generator pairings and weights; OEM of Silverhawk/Araucaria 501FD units | Westinghouse 501F lineage | Nameplates and OEM records |
| Fuel-cell ratings, prices and lead times | Analyst mentions only (Bloom, SemiAnalysis) | Vendor quote |
| Microturbine data | Reference-guide PowerWorks 250 [unverified] | Vendor sheet |

### Maintenance, records and condition

| Gap | Nearest available fact | Ask instead |
|---|---|---|
| Current OEM-published LM6000, LM2500, TM2500 interval schedules | ~25,000 h hot section / ~48,000 h overhaul for LM engines, halved on diesel (GE Vernova via CCJ 2025 [trade-press]) | The unit's OEM manual interval page and the last shop report's next-due date |
| Solar Titan/Taurus intervals, overhaul costs, known issues, bulletins | None in inputs | Solar service history and next-overhaul quote |
| SGT-400/600/700 intervals and start times; SGT-750 TBO meaning ("34/68 kOH; 45/90 kOH"); Siemens industrial known issues | SGT-800 up to 60,000 EOH between majors (Omterra, 2026) | Omterra maintenance plan for the serial number |
| Siemens F/H intervals other than HL (33,000 EBH / 1,250 ES) and 2000E | HL figures (Siemens 2019 [OEM-old]) | OEM LTSA schedule |
| SGT-A35 Siemens-published hot-section/overhaul interval; SGT-A65/A45/A05 maintenance data | Broker-quoted Rolls-Royce figures | Omterra service letter and last shop report |
| FT4000 and H-25 intervals and known issues | FT8 fixed 25,000 h hot section | Mitsubishi Power maintenance plan |
| Wärtsilä 34SG and Bergen overhaul schedules; Cat G3520H (secondhand only) | Cat top-end ~20,000 h, major ~80,000 h (SemiAnalysis [analyst]) | OEM maintenance schedule and parts list |
| 7HA.03 row in GER-3620P interval table | 7HA.01 25,000 / 25,000 / 50,000 h; 900 / 900 / 1,800 starts (GER-3620P, 2021) | GE LTSA or interval letter |
| DLE2 current NOx and turndown (LMS100, LM6000 PH) | LMS100 NOx 25 ppm (2019 [OEM-old]) | Current guarantee |
| Industrial back-to-birth LLP practice | Aviation TRUEngine practice (GE Aerospace) | LLP sheet with traceability for each disk and shaft |
| Numeric surge-margin values and OEM EGT-spread alarm limits for named machines | Qualitative: spread shows combustor faults | OEM alarm/trip settings and trend data |
| Acceptance values for generator insulation tests (IR, PI, hipot) | Qualitative guidance (Maughan) | Test history plus the tester's acceptance criteria |
| Standard used-turbine condition-report format | Site-inspection checklist in this KB | Named independent inspector's report template |
| Current recip preservation guidance; Energy Institute 2026 guide unread | Turbine practice: RH ≤ ~40% | OEM preservation procedure |
| Used HRSG and steam-turbine prices and condition benchmarks; HRSG inspection-interval table | HRSG pressure parts typically 25–30 years (GE Vernova 10/2025) | NDT/FAC survey and remaining-life assessment |

### Performance and site

| Gap | Nearest available fact | Ask instead |
|---|---|---|
| Humidity correction factor | "Humidity matters much less" than temperature (UKERC 2016) | OEM correction curves |
| Numeric output loss for air-cooled vs wet-tower condenser | Qualitative: ACC "gives up some output on hot days" | Heat-balance at the buyer's design day |
| Generator and GSU loss rule | Gross-to-net ~1.8% power (UKERC 2016) | Generator efficiency and GSU load-loss test data |
| HHV/LHV ratio other than ~90% | LHV ≈ 90% of HHV (BC 2013) | Gas analysis with both values |
| Solar and recip hot-day curves | Turbines ~−7% per +10 °C (UKERC); engines hold rating to a design limit | OEM site-performance run at buyer conditions |
| Start-time and load-step data for SMT-130/PGM130/Titan 350 in data-center service | Stella "~90 s" claim [vendor-claim] | Witnessed start and load-step test record |
| Data-center site noise measurements | Plants 45–60 dBA at nearby homes [vendor-claim] | Noise study for the site |
| Water use of Siemens/Solar DLE units | DLE uses little process water (qualitative) | OEM water balance |
| Post-2020 US peaker capacity-factor statistics | ~600 h/yr, 200 starts (CEC, cited 2010) | EIA/ISO data for the buyer's market |

### Emissions and fuels

| Gap | Nearest available fact | Ask instead |
|---|---|---|
| General formula for 15% O₂ correction | Mariposa worked example (FDOC 2010) | The permit's own correction method |
| Quantitative flame-temperature vs NOx curves | Qualitative: NOx rises exponentially with flame temperature (EPA AP-42) | — |
| Post-2015 EU and Canadian limits | BC report snapshot (2013–2015), doubtful EU units | Current regulation in the buyer's jurisdiction |
| H/J-class DLE performance; DLE behaviour under AI-type load swings | Analyst: DLE floor ~half load, ~35% with upgrades | OEM statement for the duty cycle |
| Southaven and Stargate permit ppm; Pico air limits; outcome of the SELC Memphis appeal; EPA 2026 rule text | Memphis 2 ppm (press release); fact-check log | Read the permits and the Federal Register |
| Recip methane-slip measurements | GE's claim and engine makers' dispute | Stack-test data |
| Solar and Wärtsilä fuel specifications | GE LM6000PD spec (2008): 850–1,200 Btu/scf, Wobbe 45–60, 675 ± 20 psig, 50 °F superheat | The OEM fuel spec for the exact unit vs the buyer's gas analysis |
| Fuel gas compressor cost; compression parasitic load | Pico built its own compressor station on 0.26 acre (CEC 2003) | EPC quote |

### Electrical

| Gap | Nearest available fact | Ask instead |
|---|---|---|
| Cost or duration of any named 50 ↔ 60 Hz conversion (LM6000, LM2500/TM2500, Titan, SGT-800) | Options and qualitative risk; SFC ~96% for small units | OEM or packager conversion quote with schedule and re-rating |
| OEM work content for aero power-turbine frequency change (TM2500, LMS100) | None | OEM letter |
| Lead time and price of a 30–60 MVA turbine generator | GSU 144 weeks; switchgear 44 weeks (WoodMac Q2 2025) | Generator OEM quote |
| IEEE C50.13 base/peak rating definitions | IEC 60034-3 contents only (paywalled standard) | Generator data sheet with rating basis |
| Protection-relay function list, isolated-phase bus and auxiliary-transformer sizing, GSU impedance/losses, GSU condition tests (DGA), switchgear interrupting ratings beyond the LMS100 15 kV option, synchronizing acceptance values beyond IEEE limits | Chain from generator to grid; IEEE sync limits ±10°, 0 to +5%, ±0.067 Hz | Single-line diagram, relay settings, GSU test reports |
| FERC post-2016 amendments; NERC MOD-025-3 status; grid planning content | FERC Order 827 (2016); CAISO (2019) | Interconnection agreement |

### Market, value and deals

| Gap | Nearest available fact | Ask instead |
|---|---|---|
| Public used-turbine price index | Scattered 11/2026 signals: $0.43–1.7M/MW, no scope | Comparable transactions with scope and date |
| Mobile-turbine rental rates ($/kW-month or $/MWh) | Terms 2–5 years [vendor-claim] | Rental quote |
| Dismantling, rigging, shipping, import cost benchmarks | None | Logistics quote |
| Authoritative 2025–26 recip $/kW | Search-summary figures only | OEM budget price |
| Prices for APR fleet deal, Fermi lease, Crusoe orders, Peru contract, SoftBank slot resale; slot-transfer market | LG&E/KU $25M reservation fee; one SemiAnalysis slot-assignment data point | Ask the counterparty; do not infer |
| LMS100, GE frame, LM2500/TM2500 bare-unit, non-GE frame, Siemens industrial, FT8/FT4000/H-25 used prices; Solar prices beyond ReflowX | PREPA ~$880/kW installed TM2500s with BOP (03/2024) | Broker indications with scope, then a valuation waterfall |
| Overhaul costs with a price year; € to $ conversion | VBR € table (01/2025, no price year) | Current depot quote in the deal currency |
| Delivery terms, Incoterms, transit insurance and "as is, where is" practice for turbines | General trade practice only [general-practice] | Contract draft naming delivery point, risk transfer and insurer for each leg |
| Export-control classification and sanctions documentation for turbines | Screen every party against sanctions lists | Trade-compliance counsel |
| Control-software licence transfer practice | None | OEM licence terms |
| Standard industry scope matrix; cost of missing package items (generator, switchgear, enclosure) | GE scope levels (Equipment Only / EEP / Turnkey); GSU and switchgear lead times | Line-by-line scope list from the seller |

### Data-center buyers

| Gap | Nearest available fact | Ask instead |
|---|---|---|
| Public N+2 rule for islanded turbine plants | N+1/N+2 definitions (WSP); Monte Carlo sizing advice | Buyer's reliability target and redundancy design |
| Neutral, quantified engine-vs-turbine study | Wärtsilä vs GE claims (both OEM) | Buyer's own study or independent engineer |
| PPA prices; $/kW for BTM plants | ~$5B per GW of IT capacity (SemiAnalysis); revenue $9.7–25M/MW-year (Modo) | Buyer's budget and contract terms |
| Confirmed Jenbacher model for VoltaGrid; NERC 07/2025 white paper | INNIO: 92 power packs of 25 MW for 2,300 MW | Developer or OEM confirmation |
| Named data-center project with a Siemens industrial turbine; SGT-A65/A45/A05 US projects | None | Omterra reference list |
