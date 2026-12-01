---
id: quiz
title: Question bank for the Power Equipment Trader's Course
type: quiz
covers: [self-test, recap questions, quiz, exam, scenario questions, offer screening practice, recall, apply, judge an offer]
as_of: 2026-11
related: [curriculum, checklists/offer-screening, checklists/seller-question-bank, concepts/plant-basics, concepts/maintenance-and-life, cases/transactions-and-offers]
---

# Question bank

## How to run a quiz

1. **One question at a time.** Ask it, wait for the learner's answer, do not show the answer first.
2. **Mark it.** Right, partly right or wrong. For numbers, accept the stated rounding; for "judge an offer" questions, mark the reasoning and the first question asked, not the wording.
3. **Explain.** Give the answer in one or two sentences, with the reason from first principles, then the figure with its basis and date.
4. **Cite.** Name the KB file (and section) that holds the answer, so the learner can read further. Say the trust label when it matters (vendor claim, broker statement, illustrative).
5. **Order.** Start with recall, then apply, then judge. Within a topic, recap questions come first.
6. **Adapt.** Two misses on a topic: teach that file's Key facts, then ask the next question on the same topic.

**Labels used below.**
- `R##` = one of the 84 course recap questions (same number as the course's self-test). The lesson code is the lesson the question came from. "KB adds" gives precision the KB holds (basis, date, source) beyond the original answer.
- `N##` = new question written from the KB's Key facts and At a glance tables. Difficulty: **recall** (know the fact), **apply** (use it in a calculation or comparison), **judge** (decide what to do with an offer or claim). The lesson code is the closest lesson.
- Every answer names its KB file. Figures follow the KB's sources; "illustrative" marks worked examples, not real data.

**Counts.** 84 recap questions + 131 new questions (63 recall, 34 apply, 34 judge) = 215. Topics: 18.

---

## 1. Power, plants and cycles

#### R1 · A1
**Q.** What's the difference between a megawatt and a megawatt-hour?
**A.** A megawatt is a rate of power. A megawatt-hour is an amount of energy: one megawatt for one hour. KB adds: a 200 MW plant running 600 h makes 120,000 MWh.
**KB:** `concepts/plant-basics.md` (Power, energy and capacity)

#### R2 · A1
**Q.** A 200 megawatt peaker runs 600 hours. Roughly what is its capacity factor?
**A.** About 7%: 600 of the 8,760 hours in a year (6.8%). KB adds: the California Energy Commission puts actual peaker use at about 600 h/yr with 200 starts (cited in the Mariposa permit, BAAQMD, 2010).
**KB:** `concepts/plant-basics.md` (Capacity factor)

#### R7 · A3
**Q.** Where does a simple-cycle gas turbine lose most of its fuel energy?
**A.** As hot exhaust going up the stack. KB adds: in a simple-cycle LM6000 peaker about 40 of every 100 fuel units become electricity (Mariposa, 40% gross, 8,591 Btu/kWh LHV at 59 °F); LM6000 exhaust is about 440–500 °C.
**KB:** `concepts/cycles-and-steam-side.md` (Simple cycle); `concepts/plant-basics.md` (Key facts)

#### R8 · A3
**Q.** What does "2x1" mean on a combined-cycle spec sheet?
**A.** Two gas turbines, each with an HRSG, feeding one steam turbine.
**KB:** `concepts/cycles-and-steam-side.md` (Combined cycle)

#### R9 · A3
**Q.** Why does a data center bridge project usually want simple cycle?
**A.** Fast starts, compact, cheaper, and quicker to deliver. KB adds: GE's comparison puts about 3 months for a TM2500 against 36–48 months for a combined-cycle plant (GE TM2500 DLE brochure, 03/2025).
**KB:** `concepts/cycles-and-steam-side.md` (Simple cycle; The steam side adds time)

#### R19 · A7
**Q.** Name the three sections inside an HRSG, from the cold end to the hot end.
**A.** The economiser, the evaporator with its drum, and the superheater (plus a reheater at the hot end on reheat designs).
**KB:** `concepts/cycles-and-steam-side.md` (Inside the HRSG)

#### R20 · A7
**Q.** Why does warmer cooling water reduce a steam turbine's output?
**A.** It weakens the condenser vacuum, so the last blades can extract less work from the steam. KB adds: water-cooled condenser pressure is about 0.034–0.051 bar at ISO; +1 °C cooling water raises it about 0.59 kPa (UKERC 2016; KTH thesis 2023).
**KB:** `concepts/cycles-and-steam-side.md` (The condenser and vacuum)

#### R21 · A7
**Q.** What does "3PRH" mean on a spec sheet?
**A.** Three pressure levels with reheat: the HRSG design used behind heavy-duty F and H class turbines. KB adds: about 2,400–2,685 psia (165–185 bar) and 585–600 °C; aeros pair with 2PNRH (two pressures, no reheat) at about 900 psia.
**KB:** `concepts/cycles-and-steam-side.md` (Key facts; Inside the HRSG)

#### N01 · A1 · recall
**Q.** What capacity factor makes a California plant "baseload", and how does Mariposa stay a peaker?
**A.** 60% capacity factor, equal to 5,256 h/yr. Mariposa caps each turbine at 5,200 h/yr and 300 starts.
**Source:** California Title 20 §2900, cited in the Mariposa Final Determination of Compliance, BAAQMD, 11/2010 [permit].
**KB:** `concepts/plant-basics.md`

#### N02 · A1 · apply
**Q.** ORAP fleet averages (12 months to 01/2010): LM6000 257 units, 2,945 h and 106 starts a year; LMS100 11 units, 1,308 h and 175 starts. Roughly how many hours per start does each run, and what does that tell you?
**A.** LM6000 about 28 h per start; LMS100 about 7.5 h per start. The LMS100 fleet is cycling hard, so its starts clock, not its hours, is likely to set its next inspection.
**Source:** GE LM6000 Engine Session deck, 2010, p.12 [OEM-old]; arithmetic derived.
**KB:** `concepts/plant-basics.md`; `concepts/maintenance-and-life.md`

#### N03 · A3 · recall
**Q.** Give GE's figures for the LM6000PF+ SPRINT in simple cycle and in a 1x1 combined cycle.
**A.** 56.9 MW at 41.0% simple cycle vs 75.8 MW at 54.9% in a 1x1 CC, net ISO: about +19 MW (+33%) from the same fuel and about 14 points of efficiency.
**Source:** GE factsheet 09/2025, cited by Green Gas Turbines 12/2025 [OEM].
**KB:** `concepts/cycles-and-steam-side.md`

#### N04 · A3 · apply
**Q.** Why does a 2x1 combined cycle have a much lower plant minimum load than a 1x1, and by how much on a GE 9HA?
**A.** In a 2x1 one gas turbine can shut down and the other carries the plant. GE 9HA: 33% minimum load for a 1x1 vs 15% for a 2x1.
**Source:** GE Vernova Gas Power catalog, 10/2025, p.75 [OEM].
**KB:** `concepts/cycles-and-steam-side.md`

#### N05 · A3 · judge
**Q.** A seller offers "a 147 MW combined-cycle plant" built on two LM6000PC Sprint units. What do you ask first?
**A.** Whether 147 MW is with duct firing. Pico (2 × LM6000PC Sprint, 2x1) is 122 MW at 48.4% LHV unfired and 147 MW at 45.7% with duct firing: the extra MW cost efficiency. Then ask for HRSG, steam turbine, condenser and cooling scope.
**Source:** Pico Staff Assessment, California Energy Commission, 03/2003, p.13, p.342 [permit].
**KB:** `concepts/cycles-and-steam-side.md`

#### N06 · A3 · recall
**Q.** What share of fuel energy can gas turbine cogeneration use, and what does a cogeneration buyer need?
**A.** Up to 84% (EPA). It needs a year-round heat user next door.
**Source:** EPA AP-42 §3.1, 04/2000, p.2 [gov].
**KB:** `concepts/cycles-and-steam-side.md`

#### N07 · A7 · recall
**Q.** What is the typical engineering life of HRSG pressure parts, and what happens to an HRSG after a gas turbine upgrade?
**A.** About 25–30 years, consumed faster by cycling. After a GT upgrade the HRSG needs a review because exhaust temperature and flow change.
**Source:** GE Vernova Gas Power catalog, 10/2025, p.30 [OEM].
**KB:** `concepts/cycles-and-steam-side.md`

---

## 2. How a gas turbine works, and how it fails

#### R4 · A2
**Q.** What are the three main parts of a gas turbine?
**A.** The compressor, the combustor and the turbine (together, on one or more shafts, the gas generator).
**KB:** `concepts/gas-turbine-principles.md` (Key facts)

#### R5 · A2
**Q.** Why does a gas turbine need a starter, and why can it then run by itself?
**A.** The starter gets air flowing; once fuel is burning, the turbine on the same shaft drives the compressor itself.
**KB:** `concepts/gas-turbine-principles.md` (Gas generator, power extraction and why it spins itself; Start sequence)

#### R6 · A2
**Q.** Which parts wear out fastest, and why?
**A.** The hot section: combustor and first turbine stages, because they face the hottest gas. KB adds: LM6000 depot data show HPT stage-1 nozzle trailing-edge burning at about 28,000 h (GE, 2010).
**KB:** `concepts/gas-turbine-principles.md` (What wears out, and why it drives value)

#### N08 · A2 · recall
**Q.** How much of a gas turbine's own turbine work goes to driving its compressor?
**A.** About half or more: about 50% (NETL handbook), 50–70% (UKERC), about 48% in one modelled 450 MW-class plant.
**Source:** NETL Gas Turbine Handbook, c.2006, p.35 [gov]; UKERC/ETI review, 09/2016, p.13 [independent]; KTH thesis, 10/2023 [independent].
**KB:** `concepts/gas-turbine-principles.md`

#### N09 · R1 · apply
**Q.** Aeros compress up to about 42:1, frames 12–24:1. What does that do to simple-cycle efficiency and to combined-cycle gain? Use the LMS100 as the example.
**A.** Higher pressure ratio gives higher simple-cycle efficiency but cooler exhaust, so less heat for a steam cycle. The LMS100 (PR 44.6, 43.9% simple cycle) exhausts at only 414–419 °C, so its 1x1 CC reaches only 51.4/52.0%.
**Source:** UKERC/ETI review, 09/2016, p.10 [independent]; GE Vernova catalog, 10/2025, p.56, p.76–77 [OEM].
**KB:** `concepts/gas-turbine-principles.md`; `concepts/cycles-and-steam-side.md`

#### N10 · R1 · recall
**Q.** What limits a compressor's pressure ratio, and what is surge?
**A.** Aerodynamic stall, not metal strength: a stage fails aerodynamically before it fails mechanically. Stall can grow into surge, a violent flow reversal through the compressor. Surge events in a unit's history are a red flag.
**Source:** engineering reference guide, 11/2026 [general-practice].
**KB:** `concepts/gas-turbine-principles.md`

#### N11 · A2 · recall
**Q.** What does a free power turbine give an operator, and what risk does it add?
**A.** The gas generator runs at its own speed, so one core can serve both frequencies and part load is better; but the power turbine can overspeed ("rush") on a sudden load loss.
**Source:** UKERC/ETI review, 09/2016, p.10; Raddum MSc thesis, 2020, p.13, p.16 [independent].
**KB:** `concepts/gas-turbine-principles.md`

#### N12 · R1 · recall
**Q.** What does raising firing temperature by 55 °C (100 °F) do to power and efficiency?
**A.** About +10–13% power and +2–4% efficiency.
**Source:** NETL Gas Turbine Handbook, c.2006, p.35 [gov].
**KB:** `concepts/gas-turbine-principles.md`; `data/rules-of-thumb.md`

#### N13 · R1 · judge
**Q.** A seller says a unit with only 800 hours is "as good as new". Using the 800-hour failure case, what do you ask for?
**A.** Exhaust-temperature spread trends and alarm settings, and whether spread protection was active. In that case a combustor liner burned through, a fragment blocked part of the stage-1 nozzle ring, the distorted gas path fatigued the stage-4 blade roots, and a blade let go, destroying the casing. Low hours is not low risk.
**Source:** engineering reference guide, 11/2026 [unverified: plant, model and date not given].
**KB:** `cases/engineering-failure-cases.md` (1.1 The 800-hour failure)

#### N14 · A2 · recall
**Q.** Compare power-to-weight for an LM6000 and a Frame 9F.
**A.** LM6000 about 6 tons for 40 MW vs Frame 9F about 400 tons for about 200 MW. A bare LM6000 marine engine is 7,411 kg (16,340 lb), 4.9 m long.
**Source:** NETL Gas Turbine Handbook, c.2006, p.35 [gov]; GE Aerospace LM6000 marine datasheet, 2025 [OEM].
**KB:** `concepts/gas-turbine-principles.md`

#### N15 · D4 · judge
**Q.** A seller of an LMS100 peaker stresses that the supercore was just overhauled, "so reliability is not a question". What does fleet data say?
**A.** For peakers, most forced outages come from the package and balance of plant. 23 peaking LMS100s (11/2015–10/2016): forced-outage incidents 37% BOP, 33% package, 15% supercore; the hot SCR caused the most incidents. Ask for the package and BOP outage history.
**Source:** ORAP data in COMBINED CYCLE Journal No. 53, 2Q/2017, p.80–81 [trade-press].
**KB:** `cases/engineering-failure-cases.md`; `concepts/condition-and-storage.md`

---

## 3. Ratings, site fit and rules of thumb

#### R10 · A4
**Q.** A sheet shows a heat rate of 8,530 Btu per kilowatt-hour. What's the efficiency?
**A.** About 40%: 3,412 divided by 8,530. KB adds: use 3,412.14 Btu/kWh (or 3,600 ÷ kJ/kWh); the result is on the same basis (LHV or HHV, gross or net) as the heat rate.
**KB:** `concepts/ratings-and-performance.md` (Heat rate and efficiency)

#### R11 · A4
**Q.** What are ISO conditions?
**A.** 15 °C, sea-level pressure and 60 percent relative humidity. KB adds: 59 °F, 1.013 bar; efficiency stated on LHV (UKERC 2016).
**KB:** `concepts/ratings-and-performance.md` (ISO conditions and rating bases)

#### R12 · A4
**Q.** Why does a turbine make less power on a hot day?
**A.** Hot air is thinner, so the turbine swallows less air and can burn less fuel. KB adds: it takes in a roughly fixed volume of air; hot ambient also raises compressor work and lowers efficiency.
**KB:** `concepts/ratings-and-performance.md` (Hot days)

#### R58 · C5
**Q.** About how much simple-cycle output is lost for every 10 °C above ISO?
**A.** About 7 percent. KB adds: and about 2.5% (relative) efficiency; combined cycle about 4.5% power (UKERC 2016, citing Gas Turbine World 2016).
**KB:** `concepts/site-fit.md` (Hot days); `data/rules-of-thumb.md`

#### R59 · C5
**Q.** A buyer's site sits at 1,000 metres. Roughly how much output will a turbine lose from altitude alone?
**A.** About 11 percent, at roughly 1.1 percent per 100 metres (simple cycle; efficiency unchanged).
**KB:** `concepts/site-fit.md` (Altitude)

#### R60 · C5
**Q.** Two offers quote 40 megawatts. What four things do you ask before comparing them?
**A.** Where it's measured, at what ambient, at what power factor, and whether it's a new or used rating. KB adds: gross vs net is about 1.8%; degradation 2–3% from new and up to 5% between overhauls.
**KB:** `concepts/site-fit.md` (Key facts)

#### N16 · A4 · apply
**Q.** Mariposa's permit gives fuel input as 481 MMBtu/h per turbine and heat rate as 8,591 Btu/kWh. What trap hides in those two numbers?
**A.** They are on different bases: fuel input is HHV, heat rate is LHV. Turbine makers quote LHV; permits and gas suppliers often use HHV. For natural gas LHV is about 90% of HHV.
**Source:** Mariposa FDOC, BAAQMD, 11/2010, p.22, p.87 [permit]; SNC-Lavalin for BC Ministry of Environment, 03/2013, p.12 [gov].
**KB:** `concepts/ratings-and-performance.md`

#### N17 · A4 · apply
**Q.** GE's 2017 catalog lists the LMS100 at 115/118 MW and at 112/115 MW (50/60 Hz). Explain the gap.
**A.** 115/118 MW is GT gross at the generator terminals; 112/115 MW is simple-cycle plant net. The generic gross-to-net gap is about 1.8% of power.
**Source:** GE 2017 catalog (12/2016) [OEM-old]; UKERC/ETI review, 09/2016, p.28 [independent].
**KB:** `concepts/ratings-and-performance.md`

#### N18 · A4 · recall
**Q.** How much does a gas turbine typically degrade, and how much is recovered at overhaul?
**A.** About 2–3% from the new rating, up to 5% between overhauls, recoverable to within 1–1.5% after overhaul.
**Source:** UKERC/ETI review, 09/2016, p.28 [independent].
**KB:** `concepts/ratings-and-performance.md`; `data/rules-of-thumb.md`

#### N19 · A4 · judge
**Q.** A seller sends the original GE acceptance-test result for a used LM6000 as proof of today's output. Why is that not enough?
**A.** Contract tests are "new and clean": the 2008 Peru test had to run before 200 fired hours, within 3 days after an off-line water wash, to ASME PTC 22-1997, with SPRINT on. A used unit will not match; ask for a recent run test with agreed corrections.
**Source:** GE–Empresa Eléctrica Nueva Esperanza contract, SEC Exhibit 10.11, 09/2008, Att. 5 [OEM-old].
**KB:** `concepts/ratings-and-performance.md`

#### N20 · A4 · recall
**Q.** At 50% load, how much of its full-load efficiency does a simple-cycle plant keep, compared with a combined cycle?
**A.** Simple cycle about 80%, combined cycle about 90%.
**Source:** UKERC/ETI review, 09/2016, p.6, p.31 [independent].
**KB:** `concepts/ratings-and-performance.md`

#### N21 · C5 · apply
**Q.** GE's ISO brochure gives the LM6000PC at 43,850 kW. What did GE guarantee at La Luz, and under what conditions?
**A.** 39,191 kW at 90 °F, 18% relative humidity and 5,100 ft. The permit itself allows about 42 MW per unit at 5,175 ft. Change a condition and the number changes.
**Source:** La Luz Title V application, NMED, 02/2022, p.10, p.50, p.53 [permit].
**KB:** `concepts/site-fit.md`

#### N22 · C5 · judge
**Q.** A buyer's site has no spare water. The offer is a water-injected LM6000 with SPRINT. What is the issue, and how big?
**A.** The unit needs demineralised water for NOx control and SPRINT: about 24,000 lb/h per unit (13,398 lb/h NOx water + 10,505 lb/h SPRINT, La Luz guarantee). Options: supply water plus a treatment skid, run without SPRINT and lose output, or choose a DLE unit, which needs very little water in simple cycle.
**Source:** La Luz Title V application, NMED, 02/2022, p.53 [permit].
**KB:** `concepts/site-fit.md`

#### N23 · C5 · apply
**Q.** An LM6000 package is guaranteed at 85 dBA at 3 ft. Why doesn't that settle noise, and what did Pico face?
**A.** What matters is the level at the nearest homes. Santa Clara's limits for Pico were 55 dBA day and 50 dBA night; Pico used 8–25 ft sound walls to cut boundary noise from 78 to 60 dBA. Data-center plants face about 45–60 dBA at nearby homes.
**Source:** La Luz application, p.54 [permit]; Pico Staff Assessment, CEC, 03/2003, p.101, p.109, p.231 [permit]; Wärtsilä study, 2026 [vendor-claim].
**KB:** `concepts/site-fit.md`

#### N24 · C5 · judge
**Q.** One document says SPRINT adds about 4% output; another says about 15% for water-injected and 11% for DLE models. Which is right?
**A.** Both, at different conditions: 4% output and efficiency above 90 °F at Pico; about 15%/11% at ISO in GE literature. Quote any SPRINT gain with its basis.
**Source:** Pico Staff Assessment, CEC, 03/2003, p.344 [permit]; GE literature cited in Mariposa FDOC, 11/2010, p.11–12 [permit].
**KB:** `concepts/site-fit.md`; `concepts/ratings-and-performance.md`

#### N25 · C5 · apply
**Q.** Using the screening rule of about 0.7% power per °C above 15 °C, estimate a 50 MW (ISO) simple-cycle unit at a 35 °C design day.
**A.** 20 °C above ISO × 0.7% ≈ 14% loss, so about 43 MW. Illustrative: the rule assumes dry air and no inlet cooling; check against the OEM's site curve.
**Source:** derived from UKERC/ETI review, 09/2016, p.28 (−7% per +10 °C) [course-synthesis].
**KB:** `data/rules-of-thumb.md`

#### N26 · A4 · recall
**Q.** What does each extra inch of water column of inlet pressure drop cost?
**A.** About 0.3% output and about 0.1% heat rate (use the average of clean and dirty filter pressure drop).
**Source:** EPRI filter study in COMBINED CYCLE Journal No. 53, 2Q/2017, p.89 [trade-press].
**KB:** `data/rules-of-thumb.md`; `concepts/gas-turbine-principles.md`

---

## 4. Electrical side and 50/60 Hz

#### R13 · A5
**Q.** A two-pole generator runs at 3,600 rpm. What frequency does it make?
**A.** 60 hertz (rpm = 120 × f ÷ poles).
**KB:** `concepts/electrical-basics.md` (Poles set the speed)

#### R14 · A5
**Q.** A generator is rated 50 MVA at a power factor of 0.85. How many megawatts can it deliver?
**A.** About 42.5 megawatts: 50 times 0.85.
**KB:** `concepts/electrical-basics.md` (Real power, reactive power and MVA)

#### R15 · A5
**Q.** Why can't a 60 hertz heavy-duty frame simply be sold into a 50 hertz grid?
**A.** It drives its generator directly at 3,600 rpm, so it's built as a 60 hertz model and isn't practical to convert. KB adds: the 50 Hz sibling is a separate, larger model (7HA.01 290 MW vs 9HA.01 448 MW, GE 10/2025).
**KB:** `concepts/frequency-conversion.md` (Three drive trains (plus the LM6000))

#### R43 · B8
**Q.** Why do large generators use hydrogen instead of air for cooling?
**A.** Hydrogen carries heat away far better, about 14 times better according to Siemens, so the same frame can carry more power. KB adds: at 5–6 bar, with shaft seals (Siemens SGen-3000W brochure, 2008); GE hydrogen-cooled range 282–710 MVA at 60 Hz.
**KB:** `concepts/generators-switchgear-gsu.md` (Cooling sets the rating)

#### R44 · B8
**Q.** What's one practical benefit of a generator breaker?
**A.** The generator can be tripped or synchronized while the step-up transformer stays energised and keeps feeding the plant's auxiliaries. KB adds: it also clears generator-fed faults faster, protecting the GSU.
**KB:** `concepts/generators-switchgear-gsu.md` (The generator circuit breaker (GCB))

#### R45 · B8
**Q.** A 60 hertz, 13.8 kilovolt generator is run at 50 hertz. What happens to its voltage?
**A.** It must drop to about 11.5 kilovolts, and its MVA rating usually falls too, roughly to five-sixths, subject to the maker's re-rating.
**KB:** `concepts/frequency-conversion.md` (Option C: re-rate at reduced voltage)

#### R55 · C4
**Q.** Why can't a 50 hertz 9HA.01 simply be converted to 60 hertz?
**A.** It drives its generator directly at 3,000 rpm, and its turbine is designed for that speed. The 60 hertz market gets a separate, smaller model. KB adds: 9HA.01 448 MW vs 7HA.01 290 MW (GE 10/2025; 2017 catalog 446 vs 289).
**KB:** `concepts/frequency-conversion.md` (Key facts)

#### R56 · C4
**Q.** A 60 hertz, 13.8 kilovolt generator is run at 50 hertz. Roughly what voltage can it make?
**A.** About 11.5 kilovolts, five-sixths of the original, because volts per hertz must stay the same.
**KB:** `concepts/frequency-conversion.md` (Key facts)

#### R57 · C4
**Q.** A listing says "dual frequency". What should you ask for?
**A.** Both rating sheets. Dual-frequency units have a different output at each frequency, and the change may still need a different generator. KB adds: LMS100 112.9 MW at 50 Hz vs 115.8 MW at 60 Hz, net (GE 09/2025).
**KB:** `concepts/frequency-conversion.md` (Dual-rated units still have two ratings)

#### N27 · A5 · recall
**Q.** What are the standard synchronizing limits for closing a generator breaker?
**A.** Closing angle ±10°, generator voltage 0 to +5% of system, slip ±0.067 Hz (IEEE C50.12/C50.13).
**Source:** IEEE PSRC Working Group J20 report, 04/2024 [independent].
**KB:** `concepts/electrical-basics.md`

#### N28 · A5 · apply
**Q.** A Brush generator is rated 82.974 MVA at 0.850 PF. What MW and roughly how many MVAr can it carry at full rating?
**A.** 70.528 MW (82.974 × 0.85), carrying about 43.7 MVAr (derived).
**Source:** Brush electrical data sheet, 06/2011 [OEM-old].
**KB:** `concepts/electrical-basics.md`

#### N29 · B8 · judge
**Q.** A buyer's grid operator requires 0.90 lagging at full output. The offered generator is rated 0.95 PF. What do you flag?
**A.** A 0.90 or 0.95 PF generator has less reactive range than a 0.85 machine of the same MW and may fail a 0.90-lagging requirement at full output. Ask for the capability curve. Typical US rules: FERC default 0.95 leading to 0.95 lagging at the point of interconnection; CAISO 0.95 leading to 0.90 lagging at the terminals.
**Source:** course research note H3 §7.4 [course-synthesis]; FERC Order 827, 06/2016 [gov]; CAISO white paper, 10/2019 [gov].
**KB:** `concepts/electrical-basics.md`

#### N30 · B8 · recall
**Q.** Give GE's generator cooling ladder at 60 Hz.
**A.** Air-cooled 45–260 MVA; hydrogen-cooled 282–710 MVA; water-cooled 408–875 MVA (H-class).
**Source:** GE Vernova Gas Power catalog, 10/2025, p.66 [OEM].
**KB:** `data/electrical-equipment.md`; `concepts/generators-switchgear-gsu.md`

#### N31 · B8 · judge
**Q.** A used 7EA peaker generator has about 2,000 starts but under 15,000 hours. The seller calls it "low hours". What does field experience say?
**A.** Starts age generators: one 7EA generator needed a rewind at about 2,000 starts, under 15,000 hours and about 30 years old; running heaters while offline "seems to matter". Ask for rewind history, insulation resistance and polarization index, and heater records.
**Source:** user forum reported in COMBINED CYCLE Journal No. 81, 2025, p.61–62 [trade-press].
**KB:** `concepts/generators-switchgear-gsu.md`

#### N32 · B8 · recall
**Q.** How have GSU demand and prices moved since 2019, and what is the lead time?
**A.** GSU demand +274% (2019–2025), prices +45% since 2019; lead time about 144 weeks (about 2.8 years). Power transformers: +116% demand, +77% price, 128 weeks.
**Source:** Wood Mackenzie Q2 2025, via EEPower 08/2025 and POWER 01/2026 [analyst].
**KB:** `concepts/generators-switchgear-gsu.md`; `data/electrical-equipment.md`

#### N33 · B8 · judge
**Q.** A seller mentions in passing that the unit "once closed out of phase but runs fine". What do you ask?
**A.** For the event record and a GSU and generator inspection after it. Out-of-phase closing at 180° puts 2 per-unit voltage across the breaker (IEEE example: 6 pu current, above 5 pu bracing); one GSU faulted after a 180° event and was destroyed by a second.
**Source:** IEEE PSRC Working Group J20, 04/2024 [independent].
**KB:** `concepts/generators-switchgear-gsu.md`; `concepts/electrical-basics.md`

#### N34 · C4 · recall
**Q.** What does a gearbox cost in power, and why are big machines direct-drive?
**A.** About 2% of turbine power. Above about 60 MW, gearboxes "become very bulky and their cost is prohibitive", so big machines drive the generator directly and are frequency-specific.
**Source:** NETL Gas Turbine Handbook, c.2006, p.4 [gov]; GE US Patent 5,694,026 [OEM-old].
**KB:** `concepts/frequency-conversion.md`

#### N35 · C4 · apply
**Q.** A static frequency converter is about 96% efficient at full load. What does that mean for a 60 Hz buyer running a 50 Hz unit through one?
**A.** A few percent of every MWh is lost for the life of the plant, on top of the converter's cost and footprint; and published efficiencies apply to small units (250 kVA–10 MVA).
**Source:** ABB SureWave brochure (marketing) [OEM].
**KB:** `concepts/frequency-conversion.md`

#### N36 · C4 · judge
**Q.** A broker offers a 50 Hz SGT-800 to a Texas buyer: "it's geared, just swap the gearbox". What do you ask before believing it?
**A.** Who quotes the conversion and its schedule (no public cost data exist), whether the generator, auxiliaries, protection and controls also change, and whether the OEM approves. Compare the discount with conversion cost, time and risk against a unit that is already 60 Hz.
**Source:** course research notes H3 §2, H2 §5 [course-synthesis].
**KB:** `concepts/frequency-conversion.md`; `models/siemens-industrial.md`

#### N37 · C4 · apply
**Q.** GE's TM2500 substation uses a 42 MVA GSU at 13.8 kV for 60 Hz and 35 MVA at 11.5 kV for 50 Hz. What rule does that illustrate?
**A.** Volts per hertz: 35/42 ≈ 0.83 ≈ 5/6, the same ratio as 11.5/13.8 kV and 50/60 Hz (derived).
**Source:** GE eBOP brochure GEA12798A, 2014 [OEM-old].
**KB:** `concepts/frequency-conversion.md`; `data/electrical-equipment.md`

#### N38 · B8 · recall
**Q.** To which standard are generator circuit breakers tested?
**A.** IEEE C37.013, now the dual-logo IEC/IEEE 62271-37-013:2021 (1–38 kV).
**Source:** IEC webstore listing [independent].
**KB:** `data/electrical-equipment.md`

---

## 5. Packages and scope

#### R16 · A6
**Q.** Name four systems a complete gas turbine package should include besides the engine.
**A.** For example: generator, enclosure, inlet and exhaust, fuel and lube-oil systems, and controls.
**KB:** `concepts/packages-and-scope.md` (How it works)

#### R17 · A6
**Q.** What does "balance of plant" mean?
**A.** Everything else a power plant needs around the package: foundations, gas and water supply, transformer, switchyard and more. KB adds: GE's LM6000 ratings say "balance of plant equipment excluded".
**KB:** `concepts/packages-and-scope.md` (Balance of plant (not in the package))

#### R18 · A6
**Q.** Why does it matter whether the step-up transformer is included?
**A.** Because a new one can take close to three years to get, sometimes longer than the turbine itself. KB adds: about 144 weeks (Wood Mackenzie, Q2 2025).
**KB:** `concepts/packages-and-scope.md` (Key facts)

#### N39 · A6 · recall
**Q.** What are GE's three scope levels, and what does each guarantee?
**A.** Equipment Only (GE guarantees the equipment); Engineered Equipment Package (GT, ST, generator, HRSG, controls, condenser; guarantees CC performance, operability, near-field acoustics); Turnkey (plant emissions, far-field acoustics, commercial operation date). Most used offers sit at Equipment Only; there is no standard industry scope matrix.
**Source:** GE Vernova Gas Power catalog, 10/2025, p.14–15 [OEM]; course research note H3 §5 [course-synthesis].
**KB:** `concepts/packages-and-scope.md`

#### N40 · A6 · judge
**Q.** An offer reads "LM6000PF complete package" but the only photo shows an engine on a transport stand. What do you ask?
**A.** For the full scope and exclusions list with nameplate photos of engine, generator and package. A bare LM6000 marine engine is about 7.4 t (7,411 kg); a Baker Hughes LM6000PF single-lift package is about 280 t, 20 × 5 m. They are worth very different amounts.
**Source:** GE Aerospace LM6000 marine datasheet, 2025 [OEM]; Baker Hughes LM6000PF overview, 2021 [OEM].
**KB:** `concepts/packages-and-scope.md`

#### N41 · A6 · recall
**Q.** What does the LM2500XPRESS package change compared with a conventional package?
**A.** 10 modules, 95% factory assembled, 27 electrical interconnects instead of 130+, about 5 min start: it buys installation speed.
**Source:** GE Vernova Gas Power catalog, 10/2025, p.58 [OEM].
**KB:** `concepts/packages-and-scope.md`; `models/ge-lm2500-tm2500.md`

#### N42 · A6 · recall
**Q.** What emissions kit is often sold separately from a package?
**A.** The SCR with its ammonia system, the CO (oxidation) catalyst and the CEMS.
**Source:** course synthesis [course-synthesis].
**KB:** `concepts/packages-and-scope.md`

---

## 6. Market map and technology choice

#### R22 · B1
**Q.** How is an aeroderivative usually maintained when its core needs major work?
**A.** The whole engine is swapped for a lease or spare engine, and the removed one goes to a depot. KB adds: GE lease-engine change-out 24–48 h; whole-engine exchange in a 2–3 day outage (GE Vernova aero repair page).
**KB:** `concepts/technology-selection.md` (Aeroderivatives: jet-engine cores); `concepts/maintenance-and-life.md`

#### R23 · B1
**Q.** Why are big heavy-duty frames built as separate 50 hertz and 60 hertz models?
**A.** They drive the generator directly at 3,000 or 3,600 rpm, so the turbine's speed fixes the frequency.
**KB:** `concepts/technology-selection.md` (Key facts)

#### R24 · B1
**Q.** A Titan 350 is listed at 39 megawatts. Why might a generator set make only 38?
**A.** The 39 is shaft power for a compressor drive. Electrical output at the generator terminals is lower. KB adds: Solar lists the Titan 350 genset at 34 or 38 MWe ISO; 35 and 39 MW are the shaft ratings.
**KB:** `models/solar-turbines.md` (Identity and variants)

#### N43 · B1 · recall
**Q.** Give the rough per-unit size bands of the four families.
**A.** Gas engines about 3.5–19 MW; small industrial turbines about 6–38 MW (Taurus 60 5.7 MW to Titan 350 38 MW); aeros about 25–116 MW; heavy-duty frames from 45 MW (6B.03) to 571 MW (9HA.02).
**Source:** course synthesis of OEM ratings; GE Vernova catalog, 10/2025 [course-synthesis]/[OEM].
**KB:** `concepts/technology-selection.md`

#### N44 · B1 · apply
**Q.** Rank these by time to full load: LMS100, Wärtsilä 34SG (fast start), TM2500, SGT-A05, LM6000, GE 7HA.03 (GT), H-25 (simple cycle).
**A.** SGT-A05 60 s; 34SG under 2 min; LM6000 5 min; LMS100 8 min; TM2500 under 10 min; 7HA.03 about 10 min to full GT load; H-25 22 min.
**Source:** OEM pages and catalogs, 2019–2026 [OEM]/[vendor-claim].
**KB:** `concepts/technology-selection.md`

#### N45 · B1 · recall
**Q.** What did the EIA's 2023-dollar reference costs show for an aero simple-cycle plant vs an H-class simple-cycle plant, and how should you use them now?
**A.** About $1,606/kW vs about $836/kW: aeros cost roughly twice as much per kW. They are pre-surge baselines; 2026 market prices are well above them.
**Source:** EIA / Sargent & Lundy, 01/2024 [gov].
**KB:** `concepts/technology-selection.md`; `data/prices.md`

#### N46 · B1 · judge
**Q.** A data-center buyer asks you flatly: "engines or turbines, which wins?" How do you answer?
**A.** Teach the logic, do not promise a winner. Almost all comparative numbers come from Wärtsilä, GE or vendor-adjacent authors; no neutral, quantified study exists. Compare on the site's duty: part load, heat, start time, load steps, emissions, water, weight and lead time.
**Source:** course research note H5 §14 [course-synthesis].
**KB:** `concepts/technology-selection.md`

#### N47 · B6 · recall
**Q.** What does GE quote for a 7HA.03 in 1x1 and 2x1 combined cycle?
**A.** 1x1: 640 MW at 63.9%, minimum load 26%. 2x1: 1,282 MW at more than 64.0%, ramp 150 MW/min.
**Source:** GE Vernova Gas Power catalog, 10/2025, p.48 [OEM].
**KB:** `data/model-ratings.md`

---

## 7. GE aeroderivatives (LM2500, TM2500, LM6000, LMS100, PE6000)

#### R25 · B2
**Q.** What physical change made the LM2500+ different from the base LM2500?
**A.** An extra "zero stage" at the front of the compressor: 17 stages instead of 16. KB adds: first unit 1998 (Dordrecht); the +G4 (11/2005) then added about 6% airflow.
**KB:** `models/ge-lm2500-tm2500.md` (LM2500 lineage)

#### R26 · B2
**Q.** How does the LM2500's gas generator turn its power turbine?
**A.** Only through the hot gas. There's no shaft between them: they're aerodynamically coupled.
**KB:** `models/ge-lm2500-tm2500.md` (Engine layout)

#### R27 · B2
**Q.** A TM2500 SAC makes more megawatts than the DLE. What does the DLE offer instead?
**A.** Higher efficiency and low NOx without water injection. KB adds: at 60 Hz, net ISO: SAC 36.9 MW at 36.4% vs DLE 34.4 MW at 39.9%, both 25 ppm NOx (GE 09/2025).
**KB:** `models/ge-lm2500-tm2500.md` (At a glance)

#### R28 · B3
**Q.** What drives the generator on a classic LM6000 PC or PD?
**A.** The low-pressure shaft itself, at 3,600 rpm. There's no separate power turbine.
**KB:** `models/ge-lm6000.md` (Engine architecture)

#### R29 · B3
**Q.** Which LM6000 letters indicate dry low emissions combustion?
**A.** PB, PD, PF and PH. (PA, PC and PG are water-injected.)
**KB:** `models/ge-lm6000.md` (Decoding the letters)

#### R30 · B3
**Q.** What does SPRINT do, and what does it cost the engine?
**A.** It sprays water mist into the compressor to add power on hot days, but it can erode the front compressor blades. KB adds: stage-0 LPC erosion seen at about 55,000 h since new (GE, 2010); it uses demineralised water.
**KB:** `models/ge-lm6000.md` (SPRINT (spray intercooling))

#### R62 · D1
**Q.** An LM6000 PF and an LM6000 PF plus: which one needs a gearbox for 60 hertz?
**A.** The PF plus, because its LP shaft runs at 3,930 rpm instead of 3,600.
**KB:** `models/ge-lm6000.md` (At a glance)

#### N48 · B2 · apply
**Q.** At 50 Hz, how do the TM2500 SAC and DLE compare in MW, and how does that differ from 60 Hz?
**A.** At 50 Hz they are almost equal: SAC 34.6 MW vs DLE 34.5 MW net (34.8% vs 39.5%). At 60 Hz SAC leads: 36.9 vs 34.4 MW. The DLE's efficiency advantage holds at both.
**Source:** GE TM2500 factsheet GEA35745, 09/2025; GE Vernova catalog, 10/2025, p.59, p.76 [OEM].
**KB:** `models/ge-lm2500-tm2500.md`

#### N49 · B2 · judge
**Q.** A listing says "TM2500 Gen 8, up to 35 MW, ready to ship". What do you ask?
**A.** "Gen 8" is APR Energy's rental-fleet label ("TM2500 GEN8"), not a GE model; no GE document defines the generations. Ask for engine model (LM2500+G4 or other), combustor, generator, trailer count, build year and serials, and the rating basis.
**Source:** APR Energy TM2500 GEN8 material [broker]; course research note H1 [course-synthesis].
**KB:** `models/ge-lm2500-tm2500.md`

#### N50 · B3 · apply
**Q.** A buyer has SCR planned but no water. Compare an LM6000 PF DLE and a PC SAC SPRINT at 60 Hz.
**A.** PF DLE: 45.3 MW net at 43.5%, 15 ppm uncontrolled, no water. PC SAC SPRINT: 51.1 MW net at 39.7%, 25 ppm, needs demineralised water for both NOx injection and SPRINT. Without water the PF fits; the PC does not.
**Source:** GE Vernova Gas Power catalog, 10/2025, p.76 [OEM].
**KB:** `models/ge-lm6000.md`

#### N51 · D2 · apply
**Q.** An LM6000 PC HPT stage-2 disk has seen 2,700 normal cycles and 300 trips. Using GE's trip factor, how much life remains? (Illustrative.)
**A.** Limit 6,200 cycles; trip factor Kt 2.67. Used: 2,700 + 300 × 2.67 ≈ 3,501 cycles; remaining about 2,699 cycles. At the limit the disk is scrapped however good it looks.
**Source:** GE GEK 105059 LM6000 PC critical parts life, c.2007, p.4–5 [OEM-old]; arithmetic illustrative.
**KB:** `data/maintenance-intervals.md` (LM6000 PC life-limited parts)

#### N52 · B3 · judge
**Q.** An LMS100 offer sheet says "emergency ramp up to 500 MW/minute". Do you pass it on?
**A.** No. It is a typo on several sheets; GE's 2025 factsheet says 50 MW/min for simple cycle and 1x1 (100 MW/min for a 2x1). Correct it before it reaches the buyer.
**Source:** GE LMS100 factsheet, 09/2025; GE Vernova catalog, 10/2025, p.56 [OEM]; course fact-check log.
**KB:** `models/ge-lms100.md`

#### N53 · B3 · recall
**Q.** Who supports the LMS100, and how big is the fleet?
**A.** GE only, with no authorized service providers (GE works with the Aero Alliance JV with Baker Hughes); 81 units at the start of 2024.
**Source:** COMBINED CYCLE Journal No. 81, 2025, p.26, p.34 [trade-press].
**KB:** `models/ge-lms100.md`; `concepts/records-and-inspections.md`

#### N54 · B3 · judge
**Q.** A developer compares a ProEnergy PE6000 at 48,972 kW with a GE LM6000 PF+ at 56.9 MW. What is wrong with the comparison, and what is the PE6000?
**A.** Different bases: 48,972 kW is net after auxiliaries and GSU losses at the high-voltage bushings; the GE figure is net of inlet and exhaust losses but before GSU losses. The PE6000 is a rebuilt CF6-80C2 airliner core packaged by ProEnergy, not a GE product: ask about OEM support, parts pedigree and continuous-duty suitability.
**Source:** PROENERGY Turnkey Projects brochure, 01/2026 [vendor-claim]; GE Vernova catalog, 10/2025 [OEM].
**KB:** `models/proenergy-pe6000.md`

#### N55 · D5 · recall
**Q.** What does one overhaul consultant put on LM2500(+) shop visits?
**A.** Hot section €550k–€1.2M (interval 3–4 years); major €1.8–2.5M (6–8 years). No price year stated.
**Source:** VBR Turbine Partners table, 01/2025 [vendor-claim].
**KB:** `data/prices.md`

---

## 8. Siemens/Omterra, Solar and Mitsubishi

#### R31 · B4
**Q.** A listing says "OGT-600". What is it?
**A.** A Siemens SGT-600, sold under Omterra's new name.
**KB:** `models/siemens-industrial.md` (The Omterra rename (2026))

#### R32 · B4
**Q.** Why does the SGT-800 need a gearbox?
**A.** Its turbine turns at about 6,600 rpm, much faster than any generator speed. KB adds: older documents give 6,608 rpm; both 50 and 60 Hz packages include a gearbox.
**KB:** `models/siemens-industrial.md` (SGT-800)

#### R33 · B4
**Q.** Two SGT-600s both say "DLE". What should you ask?
**A.** Which DLE generation is fitted: older units were rated below 25 parts per million, current ones 9 or less. KB adds: current 3rd-generation dual-fuel DLE, ≤9 ppmvd (Omterra OGT-600 page, 2026); older DLE <25 ppmv over 50–100% load (NETL handbook).
**KB:** `models/siemens-industrial.md` (At a glance)

#### R34 · B5
**Q.** Which Solar models are offered only as two-shaft engines?
**A.** The Mars 100, Titan 250 and Titan 350.
**KB:** `models/solar-turbines.md` (At a glance)

#### R35 · B5
**Q.** How does one Solar model serve both 50 and 60 hertz?
**A.** Through its gearbox and generator: 1,500 rpm for 50 hertz, or 1,800 for 60 hertz.
**KB:** `models/solar-turbines.md` (Drive train and generator)

#### R36 · B5
**Q.** Why might a SoLoNOx unit break its emissions limits in a data center?
**A.** If it runs below roughly half load, NOx and carbon monoxide rise. KB adds: Solar's SoLoNOx low-emission window is 60–100% load on gas (65–100% on liquid); five N+1 units sharing a load may each sit near 60%.
**KB:** `models/solar-turbines.md` (Emissions and fuel); `concepts/emissions.md`

#### N56 · B4 · judge
**Q.** A seller lists "SGT-800, 62 MW". What do you check?
**A.** Which rating it was built or upgraded to (45, 50, 56, 57 or 62 MW), and that 62 MW is gross ISO at the terminals with no inlet or exhaust losses (41.1%). Compare with GE net figures only after converting the basis.
**Source:** Siemens Energy SGT-800 poster, 2023 [OEM].
**KB:** `models/siemens-industrial.md`

#### N57 · B4 · apply
**Q.** An SGT-A35 GT61 is offered in gearbox and direct-drive 60 Hz versions, both DLE. How do their ratings differ?
**A.** Geared (4,850 rpm power turbine + gearbox) DLE: 33.7 MW gross ISO at 39.1%. Direct-drive 3,600 rpm DLE: 32.2 MW at 37.8%. Ask which build it is.
**Source:** Omterra OGT-A35 page, 2026 [OEM].
**KB:** `models/siemens-aero.md`

#### N58 · B4 · recall
**Q.** What is the SGT-A05 good for?
**A.** Small power and black start: 4.0–5.8 MW gross ISO, full power within 60 s; derived from the Allison 501-K.
**Source:** Siemens gas turbine portfolio catalog, 2019, p.59 [OEM-old].
**KB:** `models/siemens-aero.md`

#### N59 · B5 · apply
**Q.** One Titan 130 sheet says 15.0 MWe, another 16.53 MWe. Which is right?
**A.** Both, for different builds: 15.0 MWe ISO on the ©2009 genset sheet (older build); 16.53 MWe ISO on the current product page. Ask the build year and rating basis.
**Source:** Solar / Global Power Supply Titan 130 sheet, ©2009 [OEM-old]; Solar product page [OEM].
**KB:** `models/solar-turbines.md`

#### N60 · B5 · recall
**Q.** How much of its full-load efficiency does a Solar Mars 100 keep at 50% load?
**A.** 67%, in simple cycle.
**Source:** UKERC/ETI review, 09/2016, p.31 [independent].
**KB:** `models/solar-turbines.md`

#### N61 · B1 · recall
**Q.** Describe the Mitsubishi FT8 MOBILEPAC rating and drive.
**A.** 30.9 MW at 60 Hz / 28.5 MW at 50 Hz, ISO base; free power turbine at generator speed (3,000/3,600 rpm), no gearbox, dual frequency; water injection; 10 min cold to full power.
**Source:** Mitsubishi Power Aero FT8 MOBILEPAC page, downloaded 11/2026 [OEM].
**KB:** `models/mitsubishi-aero-and-h25.md`

#### N62 · B1 · judge
**Q.** A seller quotes an FT4000 SWIFTPAC 140 at 144.2 MW for a dry site with no chiller. What is the problem?
**A.** The 144.2 MW (60 Hz) rating is with water injection and inlet air cooling. Without water and chilling the site output will be lower; ask for the dry, uncooled site rating.
**Source:** Mitsubishi Power FT4000 SWIFTPAC page, downloaded 11/2026 [OEM].
**KB:** `models/mitsubishi-aero-and-h25.md`

#### N63 · B1 · recall
**Q.** What is the Mitsubishi H-25's layout and start time?
**A.** 41.0 MW ISO simple cycle, single shaft at 7,280 rpm with a gearbox (50/60 Hz), 36.2% LHV, NOx 15 ppm; 22 min start in simple cycle, 55 min in combined cycle.
**Source:** Mitsubishi Power H-25 Series page, downloaded 11/2026 [OEM].
**KB:** `models/mitsubishi-aero-and-h25.md`

---

## 9. Heavy-duty frames

#### R37 · B6
**Q.** What does the class letter, E, F or H, roughly tell you?
**A.** The generation: how hot and how hard the machine fires, and so how efficient it is. KB adds: E about 34–37% simple cycle, F about 38.5%, H 42–44% (62–64%+ CC) (GE 10/2025, class summary derived).
**KB:** `models/ge-heavy-duty.md` (Frame classes (GE data))

#### R38 · B6
**Q.** Can a GE 9HA serve a 60 hertz grid?
**A.** Not in practice. It's built to turn at 3,000 rpm for 50 hertz; the 60 hertz equivalent is the 7HA.
**KB:** `models/ge-heavy-duty.md` (Naming and frequency rules)

#### R39 · B6
**Q.** Why does a frame's start count matter so much?
**A.** Each start adds a large chunk of wear, so inspections fall due after a set number of starts as well as hours. KB adds: e.g. 7F.03 HGP at 24,000 factored hours or 900 factored starts, whichever first (GER-3620P, 2021).
**KB:** `concepts/maintenance-and-life.md` (Two clocks: why hours and starts are counted separately); `data/maintenance-intervals.md`

#### N64 · B6 · apply
**Q.** A buyer needs deep turndown from a 60 Hz frame. Compare the 7F.04 and 7HA.03.
**A.** GT turndown 49% on the 7F.04 (201 MW) vs 20% on the 7HA.03 (430 MW); the 7HA.03 also ramps 75 MW/min vs 30.
**Source:** GE Vernova Gas Power catalog, 10/2025 [OEM].
**KB:** `models/ge-heavy-duty.md`

#### N65 · B6 · apply
**Q.** Check GE's printed 9HA.02 efficiency from its heat rate.
**A.** 3,412 ÷ 7,740 Btu/kWh = 44.0%, as printed (571 MW, net, simple cycle, ISO).
**Source:** GE Vernova Gas Power catalog, 10/2025 [OEM].
**KB:** `models/ge-heavy-duty.md`

#### N66 · D2 · recall
**Q.** How does peak firing count against life on GE B/E-class frames?
**A.** Ap = e^(0.018 × ΔTfire °F): 100 °F of overfiring makes each hour count about 6.
**Source:** GE GER-3620P, 2021, worked example [OEM].
**KB:** `concepts/maintenance-and-life.md`

#### N67 · D2 · recall
**Q.** When does GE baseline a rotor inspection on B, E and F frames?
**A.** At 5,000 fired starts; GE asks owners to contact it 1–2 years before rotor end of life.
**Source:** GE GER-3620P, 2021, Figs. 44–46, p.35–36 [OEM].
**KB:** `concepts/maintenance-and-life.md`

#### N68 · B6 · recall
**Q.** What are GE's baseline intervals for the 7HA.02/9HA.02, and how do they differ from the .01?
**A.** CI and HGP 25,000 factored hours or 720 factored starts; major 50,000 h or 1,440 starts. The 7HA.01/9HA.01 allow 900 starts at CI/HGP and 1,800 at the major.
**Source:** GE GER-3620P rev P, 2021, Fig. 36, p.29 [OEM].
**KB:** `data/maintenance-intervals.md`

#### N69 · B6 · recall
**Q.** Name a large Siemens frame being built as a peaker, and its ramp rate.
**A.** A 420 MW SGT6-9000HL peaking plant at Bristow, Oklahoma (announced 06/2026, COD 2029); Siemens HL ramps 85 MW/min.
**Source:** Green Gas Turbines blog citing Siemens, 08/2026 [trade-press]; Siemens portfolio catalog, 2019 [OEM-old].
**KB:** `models/heavy-duty-non-ge.md`

#### N70 · B6 · apply
**Q.** Siemens lists the SGT5-8000H at 450 MW and the SGT6-8000H at 310 MW. What rule does that show?
**A.** A 50 Hz direct-drive frame is about 1.4–1.5× the output of its 60 Hz scaled sibling (450/310 ≈ 1.45).
**Source:** UKERC/ETI review, 09/2016, p.10 [independent]; Siemens gas turbine portfolio, 2019, p.64 [OEM-old].
**KB:** `data/rules-of-thumb.md`; `models/heavy-duty-non-ge.md`

#### N71 · B6 · recall
**Q.** What minimum load does the ex-Alstom GT26 reach?
**A.** 10% in simple cycle and 15% in combined cycle (sequential combustion).
**Source:** UKERC/ETI review, 09/2016, p.31–32 [independent].
**KB:** `models/heavy-duty-non-ge.md`

---

## 10. Reciprocating gas engines

#### R40 · B7
**Q.** Why can a 34SG drive its generator without a gearbox?
**A.** Its crankshaft turns at generator speed: 720 rpm for 60 hertz, 750 for 50.
**KB:** `models/reciprocating-engines.md` (At a glance; Speed, poles and frequency)

#### R41 · B7
**Q.** When demand falls, how does an engine plant stay efficient?
**A.** It switches some engines off and runs the rest near full load. KB adds: Wärtsilä quotes minimum load 10% per unit and 1% per plant.
**KB:** `models/reciprocating-engines.md` (Part load and plant minimum load)

#### R42 · B7
**Q.** What emissions equipment do gas engines generally need in the US?
**A.** An SCR, a selective catalytic reduction system, to cut NOx. KB adds: Wärtsilä rates the 34SG at a 90 ppm NOx basis @15% O₂.
**KB:** `models/reciprocating-engines.md` (Emissions and fuel)

#### N72 · B7 · apply
**Q.** The Wärtsilä 18V50SG turns 500 rpm at 50 Hz and 514 rpm at 60 Hz. What does that imply about its generators?
**A.** Different pole counts: 120 × 50 ÷ 500 = 12 poles at 50 Hz; 120 × 60 ÷ 514 ≈ 14 poles at 60 Hz (derived). Output 18.434 MW (50 Hz) vs 18.875 MW (60 Hz), about 50% efficiency.
**Source:** Wärtsilä 50SG leaflet, 05/2022 [OEM]; arithmetic derived.
**KB:** `models/reciprocating-engines.md`

#### N73 · B7 · recall
**Q.** What overhaul rhythm is reported for large Caterpillar gas engines?
**A.** Top-end about 20,000 h, major about 80,000 h (operating hours).
**Source:** SemiAnalysis, via course research note H5 §7 [analyst].
**KB:** `models/reciprocating-engines.md`

#### N74 · B7 · judge
**Q.** A turbine seller tells your data-center buyer that engines emit "150 times" more methane. How do you treat it?
**A.** As a vendor claim (GE, TM2500 page). The direction is supported (spark-ignited engines have methane slip that turbines do not), but the multiple is GE's marketing; label it so and let the buyer's permit engineer quantify it.
**Source:** GE Vernova TM2500 web page [vendor-claim].
**KB:** `models/reciprocating-engines.md`

#### N75 · B7 · recall
**Q.** What did Liberty Energy order for data-center power in 05/2026?
**A.** 45 Bergen B36:45V20 AG1 gensets, 11.2 MWe each, island-capable with Piller SHIELD, more than 500 MW, prime duty.
**Source:** Powertrain International, 14 May 2026 [trade-press].
**KB:** `cases/data-center-projects.md`

#### N76 · B7 · judge
**Q.** A buyer hears "Wärtsilä engines ship in 8–10 months". How do you present engine lead times?
**A.** As conflicting, dated statements: 8–10 months factory delivery is Wärtsilä marketing; others say "a year or two" (TechRepublic, 12/2025), 8–14 months (dealer), or "two to three years, or longer for medium-speed" (AOGR, 2026). Plan on about 1–2 years, some faster, against about 40 months for aeros.
**Source:** as listed [vendor-claim]/[trade-press]/[broker].
**KB:** `data/lead-times.md`

---

## 11. Data-center buyers

#### R3 · A1
**Q.** Name the three ways a data center can use on-site generation.
**A.** Backup, bridge and prime power. KB adds: bridge-then-backup is "the most popular approach" (xAI Colossus 1, SemiAnalysis 09/2026).
**KB:** `concepts/data-center-power.md` (The three jobs)

#### R46 · C1
**Q.** A seller lists a genset's standby rating. Why is that the wrong number for a bridge-power buyer?
**A.** Standby covers limited hours, typically 200 a year or less. Bridge power runs around the clock, so you need the prime or continuous rating. KB adds: ISO 8528-1 classes; some standby models allow up to 500 h; quote prime/continuous at site conditions.
**KB:** `concepts/data-center-power.md` (Genset rating classes (ISO 8528-1) and Uptime tiers)

#### R47 · C1
**Q.** What does N plus 2 mean?
**A.** Two spare units beyond what the load needs, so one can be in maintenance while another fails. KB adds: in island mode the spares must be on site; no public N+2 rule exists.
**KB:** `concepts/data-center-power.md` (Redundancy and unit size)

#### R48 · C1
**Q.** Why do AI training sites often put batteries beside their gas turbines?
**A.** GPU load swings by tens of megawatts in fractions of a second. Batteries absorb the swings that would otherwise stress the turbine shafts. KB adds: swings near 2–3 Hz sit near shaft torsional modes; xAI added 150 MW of Tesla Megapacks at Colossus 1 (analyst-reported).
**KB:** `concepts/data-center-power.md` (AI load swings)

#### N77 · C1 · recall
**Q.** What transient does ISO 8528-5 class G3 allow, and what does a turbine packager quote for a full block load?
**A.** G3: −15%/+10% transient frequency with recovery within 3 s. A turbine packager quotes ±4.5% for a 100% block load.
**Source:** Kohler Power Systems Topics 143 [OEM]; Stewart & Stevenson GTS-3200 sheet, 2023 [OEM].
**KB:** `concepts/data-center-power.md`

#### N78 · C1 · apply
**Q.** Using the contract rule of about 0.2 MMcf/day per MW, how much gas does a 300 MW on-site plant need?
**A.** About 60 MMcf/day (the source contract: 150 MMcf/d for about 750 MW). Then check firm transport, delivery pressure and backup fuel.
**Source:** SemiAnalysis, 10 Sep 2026 [analyst]; arithmetic derived.
**KB:** `concepts/data-center-power.md`

#### N79 · C1 · judge
**Q.** Why will a data-center developer pay a premium for a unit that can deliver this year?
**A.** Time is worth far more than power cost: on-site power may be only 5–10% of a fitted data center's capital cost (Wärtsilä); a 12-month delay to a 500 MW site costs about €1.1 billion of revenue (Wärtsilä); contracts put revenue at $9.7M to $20–25M per MW-year (Modo). First slots for new turbines are now past 2030 (SemiAnalysis).
**Source:** Wärtsilä study, 2026 [vendor-claim]; Modo Energy, 09/2026 [analyst]; SemiAnalysis, 09/2026 [analyst].
**KB:** `concepts/data-center-power.md`

#### N80 · C1 · recall
**Q.** How much current do spinning machines and inverters deliver into a fault, and why does it matter on an island site?
**A.** Engines and turbines 5–10× rated current; inverter sources about 1.2–2×. With no grid, the site's own units must supply fault current to trip protection, plus all reactive power and frequency control.
**Source:** SemiAnalysis, 10 Sep 2026 [analyst].
**KB:** `concepts/data-center-power.md`; `concepts/electrical-basics.md`

#### N81 · C1 · recall
**Q.** What did xAI install and get permitted at Colossus 1 in Memphis?
**A.** Solar SMT-130 turbines (about 16 MW each; 35 seen early 2025), with 15 permanent units approved 07/2025 with SCR to 2 ppm, plus 150 MW of Tesla Megapacks.
**Source:** The Register, 05/2025 [trade-press]; Greater Memphis Chamber, 07/2025 [unverified].
**KB:** `cases/data-center-projects.md`

---

## 12. Emissions and permits

#### R49 · C2
**Q.** A diffusion flame runs with lots of excess air overall. Why does it still make high NOx?
**A.** The NOx forms in near-perfect-mixture hot spots at the flame. The extra air is added afterwards and can't undo it. KB adds: hot spots about 1,900 °C (3,400–3,500 °F) (EPA AP-42).
**KB:** `concepts/emissions.md` (Why a hot flame makes NOx)

#### R50 · C2
**Q.** Why might a DLE unit be a poor fit for a site that runs mostly at 40 percent load?
**A.** DLE only holds low emissions inside its load window, often above about half load. Below it, NOx and carbon monoxide climb. KB adds: LM6000 DLE turndown 50% vs 25% SAC (GE 2017); analysts put the floor at about 35% with turndown upgrades.
**KB:** `concepts/emissions.md` (DLE's load window and fuel sensitivity)

#### R51 · C2
**Q.** Why do simple-cycle plants need special SCR catalysts or cooling air?
**A.** Their exhaust is hotter than a standard catalyst's best temperature range, so the catalyst must tolerate heat or the gas must be cooled. KB adds: exhaust above 863 °F vs a standard catalyst's 600–700 °F best range; hence about 2.0 ppm for combined cycle vs 2.5 ppm for simple cycle (Mariposa FDOC, 2010).
**KB:** `concepts/emissions.md` (Key facts)

#### N82 · C2 · recall
**Q.** What NOx does NSPS KKKK allow, by unit size?
**A.** 42 ppm (electric) below 50 MMBtu/h; 25 ppm for 50–850 MMBtu/h; 15 ppm above 850 MMBtu/h. Real permits are far lower (2–2.5 ppm).
**Source:** BC Ministry of Environment / SNC-Lavalin report, 03/2013, p.27–28 [gov].
**KB:** `data/emission-limits.md`

#### N83 · C2 · recall
**Q.** What tonnage lines decide how hard a US permit is?
**A.** Potential to emit above 250 t/yr pushes a simple-cycle plant into PSD (100 t/yr for combined cycle); 100 t/yr triggers Title V; ozone areas such as Dallas and Houston draw the line at 25 t. Synthetic-minor caps avoid review but limit running.
**Source:** SemiAnalysis, 10 Sep 2026 [analyst].
**KB:** `concepts/emissions.md`

#### N84 · C2 · recall
**Q.** What does water injection do besides cutting NOx?
**A.** NOx −60% or more at a water/fuel weight ratio typically below 1; power +5–6%; efficiency −2–3%; CO and VOC rise; it needs demineralised water for life.
**Source:** EPA AP-42 §3.1, 04/2000, p.6 [gov].
**KB:** `concepts/emissions.md`

#### N85 · C2 · recall
**Q.** How dirty is a startup at Mariposa?
**A.** Up to 14.2 lb NOx per 30-minute startup per LM6000PC Sprint; startups and shutdowns add about 30% to annual NOx.
**Source:** Mariposa FDOC, BAAQMD, 11/2010, p.29–31, p.97, p.115–116 [permit].
**KB:** `concepts/emissions.md`

#### N86 · C2 · apply
**Q.** In 2010, what would upgrading Mariposa to LM6000PF 15 ppm DLN have cost, and why was it not required?
**A.** About +$1.5 million per turbine, about $25,000 per ton of NOx avoided, above the $17,500/ton cost-effectiveness threshold.
**Source:** Mariposa response to comments, CEC docket 09-AFC-3, 10/2010, p.6–7 [permit].
**KB:** `concepts/emissions.md`

#### N87 · C2 · judge
**Q.** An offer sheet says "NOx 25 ppm". What do you ask?
**A.** Uncontrolled or after SCR? On gas or liquid? At which load? (Vendor guarantees apply at 100% load.) Then: which combustor, and is an SCR and CO catalyst included? Recent US permits need 2–2.5 ppm.
**Source:** course synthesis [course-synthesis].
**KB:** `concepts/emissions.md`

#### N88 · C2 · apply
**Q.** Mariposa permits each turbine 5,200 h, but the plant cap is 16,900 h. Why do the numbers not add up?
**A.** On purpose: 4 × 5,200 = 20,800 h exceeds the 16,900 h combined cap to give flexibility. The emissions basis is 16,900 ÷ 4 = 4,225 h per turbine (4,000 steady + 150 startup + 75 shutdown hours).
**Source:** Mariposa FDOC, BAAQMD, 11/2010, p.19, p.35, p.96, p.111 [permit].
**KB:** `data/emission-limits.md`

#### N89 · C2 · judge
**Q.** A seller says converting a SAC LM6000 to DLE is "a bolt-on". Is it?
**A.** No: DLE is bulkier and needs new controls and fuel systems and OEM involvement. Price a SAC unit as SAC.
**Source:** Wikipedia "Dry low emission", 11/2026 [unverified]; course synthesis [course-synthesis].
**KB:** `concepts/emissions.md`

#### N90 · C2 · judge
**Q.** Oracle's Project Jupiter tried synthetic-minor caps 1.1 t below the 250 t line. What happened, and what is the lesson?
**A.** The caps were ruled not "practically enforceable"; the plan moved to 245 t, was then withdrawn, and the site switched to Bloom fuel cells (about 37 t/yr NOx). A permit can decide which equipment is usable at all.
**Source:** SemiAnalysis, 2025–2026 [analyst].
**KB:** `data/emission-limits.md`; `cases/data-center-projects.md`

---

## 13. Fuels

#### R52 · C3
**Q.** What does it mean when two gases have the same Wobbe index?
**A.** They deliver the same energy through the same fuel valve, so the turbine treats them alike. KB adds: Wobbe = heating value ÷ √(specific gravity) (UKERC 2016).
**KB:** `concepts/fuels.md` (The Wobbe index)

#### R53 · C3
**Q.** A used LM6000 ran half its life on diesel. Why should that lower its value?
**A.** Diesel halves maintenance intervals on LM engines, so the unit has used more life than its hour meter shows. KB adds: GE Vernova via CCJ 2025; GE frames count distillate at 1.5×.
**KB:** `concepts/fuels.md` (Dual fuel and diesel backup)

#### R54 · C3
**Q.** A brochure says "20 percent hydrogen". About how much of the fuel's energy is that?
**A.** Only about 7 percent, because hydrogen carries less than a third of methane's energy per cubic metre. Always ask whether a figure is by volume or energy. KB adds: CH₄ 35.91 vs H₂ 10.78 MJ/Nm³ LHV (UKERC 2016); 5 vol% ≈ 1.6% of energy.
**KB:** `concepts/fuels.md` (Why hydrogen is different)

#### N91 · C3 · recall
**Q.** How much Wobbe variation do different machines tolerate?
**A.** E-class frames (6B.03, 9E) more than ±30%; LM6000PF ±25%; F/HA frames ±15%. Global LNGs fall within ±5.1% of nominal; beyond ±10% an LM6000 may need separate fuel trains.
**Source:** UKERC/ETI review, 09/2016, Table 7 [independent]; GE aero fuel-flex whitepaper GEA34108, 2024 [OEM]; GE LM6000 spec, 09/2008 [OEM-old].
**KB:** `concepts/fuels.md`

#### N92 · C3 · apply
**Q.** A buyer's pipeline delivers 450 psig. The offer is an LM6000. What follows?
**A.** The LM6000 needs 675 ± 20 psig at the baseplate, so someone must supply a fuel gas compressor (Pico built its own compressor station on a 0.26-acre parcel about 500 ft away). Put the compressor in somebody's scope and schedule.
**Source:** GE LM6000 spec, 09/2008 [OEM-old]; Pico Staff Assessment, CEC, 03/2003, p.14 [permit]; 450 psig is illustrative.
**KB:** `concepts/fuels.md`

#### N93 · C3 · recall
**Q.** What contaminant limits does an aero impose, and what does ash do?
**A.** Na + K ≤0.2 ppm fuel-equivalent from all sources; vanadium <0.2 ppm, so aeros cannot burn vanadium-bearing fuel. Ash deposits can derate a unit by up to 15%.
**Source:** GE LM6000 spec, 09/2008 [OEM-old]; GE whitepaper GEA34108, 2024 [OEM]; NETL handbook, c.2006, p.64 [gov].
**KB:** `concepts/fuels.md`

#### N94 · C3 · judge
**Q.** A seller says an LM2500XPRESS is "hydrogen-ready up to 75%". What do you ask?
**A.** Which combustor, by volume or energy, demonstrated or not. GE's web page says "up to 75%", but the DLE fact sheet says 35%, and GE aero DLE stood at 5% in 2024. At 75 vol% the energy share is far lower than 75%.
**Source:** GE Vernova LM2500 page, 2026 [vendor-claim]; GE Vernova whitepaper GEA34108, 2024 [OEM].
**KB:** `concepts/fuels.md`

#### N95 · C3 · recall
**Q.** What does the US EPA require for gas to be called "natural gas"?
**A.** Only at least 70% methane, so pipeline gas varies by place and sometimes hour to hour.
**Source:** GE Vernova whitepaper GEA34108, 2024, p.6 [OEM].
**KB:** `concepts/fuels.md`

---

## 14. Hours, life and records

#### R64 · D2
**Q.** Why do makers count starts as well as hours?
**A.** Hours wear hot parts by creep and oxidation, while starts wear them by thermal fatigue. Either can set the next inspection.
**KB:** `concepts/maintenance-and-life.md` (Two clocks: why hours and starts are counted separately)

#### R65 · D2
**Q.** On a GE frame, roughly how many normal starts is one full-load trip worth?
**A.** About eight. KB adds: from 80–100% load 8; from peak load 10; from full-speed-no-load 2 (GER-3620P, 2021, Fig. 19).
**KB:** `concepts/maintenance-and-life.md` (Factored starts and trips (GE frames))

#### R66 · D2
**Q.** A seller calls an engine "zero-hour". What should you ask?
**A.** Zero hours since what? Ask for the time and cycles since new, since the overhaul, and who did the work. KB adds: no legal or industry definition exists for "zero-hour", "new", "unused" or "refurbished".
**KB:** `concepts/maintenance-and-life.md` (Status labels: new, unused, zero-hour, refurbished)

#### R67 · D3
**Q.** What does a hot gas path inspection add to a combustion inspection?
**A.** The turbine stages: the fixed nozzles, the rotating blades, and the shrouds. KB adds: plus a compressor borescope (GER-3620P, 2021).
**KB:** `concepts/maintenance-and-life.md` (The frame inspection ladder)

#### R68 · D3
**Q.** Name four things a useful borescope report should have.
**A.** A date, the engine serial number, a named inspector, and the video.
**KB:** `concepts/records-and-inspections.md` (The borescope report)

#### R69 · D3
**Q.** Why does an open service bulletin matter to a buyer?
**A.** It's work the maker requires that hasn't been done yet, so the next owner pays for it.
**KB:** `concepts/records-and-inspections.md` (Bulletins: the maker's to-do list)

#### N96 · D2 · apply
**Q.** What is a maintenance factor, and what did GE's example unit end at?
**A.** MF = factored ÷ actual hours (or starts); MF 2 halves the interval. GE's example (145 normal starts, 5 peaking-fast starts, 20 base-load trips a year) ends at a starts-based MF of 1.8, mostly from the trips.
**Source:** GE GER-3620P, 2021 [OEM].
**KB:** `concepts/maintenance-and-life.md`

#### N97 · D2 · recall
**Q.** How do Siemens and ex-Alstom units count life, and what is the SGT-800's major interval?
**A.** They fold starts into equivalent operating hours (EOH). SGT-800 (OGT-800): up to 60,000 EOH between majors. Siemens HL: 33,000 equivalent base-load hours or 1,250 equivalent starts. Every OEM counts equivalent hours differently.
**Source:** Omterra OGT-800 page, 11/2026; Siemens SGT-800 brochure, 2017 [OEM]; Siemens portfolio catalog, 2019 [OEM-old]; TWI FAQ [independent].
**KB:** `concepts/maintenance-and-life.md`

#### N98 · D2 · judge
**Q.** An LM6000 PD is offered as "low hours, 18,000 h". The counters show 2,400 fired starts, 30 trips from full load, no liquid fuel, no hot section yet. How do you read it? (Illustrative.)
**A.** About 7.5 h per start: a peaker's life, with heavy cycling and trips adding wear. "Low hours" says little; the starts and trips, the borescope and the LLP sheet decide where it is on its track.
**Source:** course worked example [illustrative].
**KB:** `concepts/maintenance-and-life.md` (Worked screen of a "low hours" claim [illustrative])

#### N99 · D3 · apply
**Q.** What did a well-kept Frame 5 maintenance file buy its owner?
**A.** A 24.5 MW MS5001PA cogeneration unit (about 115,000 fired hours, 1,500 starts since 1997, 12 CIs, 6 HGPs, 3 majors, all documented) lost a row-2 bucket on 10/10/2016 and was synchronized and loaded on 12/01/2016, because spares were on the shelf.
**Source:** COMBINED CYCLE Journal No. 53, 2Q/2017, p.95–97 [trade-press].
**KB:** `concepts/records-and-inspections.md`

#### N100 · D3 · apply
**Q.** A used 7F is offered. Why ask for the turbine-wheel revision?
**A.** 7F wheel cooling slots changed in 1995 (original), 2002 (contoured) and 2005 (enhanced); the original is most crack-prone. 16 cracks from 0.04 in to more than 2 in were found since 2013, and three units had wheels condemned in 2017 (GE TIL 1945).
**Source:** COMBINED CYCLE Journal No. 53, 2Q/2017, p.28–30 [trade-press].
**KB:** `concepts/records-and-inspections.md`; `cases/engineering-failure-cases.md`

---

## 15. Condition, storage and inspection

#### R70 · D4
**Q.** Above roughly what humidity does corrosion in stored equipment speed up sharply?
**A.** About 60 percent. Good practice keeps it at or below 40. KB adds: above about 40% pollutants such as SO₂ speed corrosion (Power Engineering, 06/2018; CCJ c.2008).
**KB:** `concepts/condition-and-storage.md` (How idle machines decay)

#### R71 · D4
**Q.** Why pull the counters from the turbine's control system?
**A.** To check the seller's hours, starts and trips against the machine's own record. KB adds: e.g. GE Mark V/VI; if the controller says more hours, the controller usually wins.
**KB:** `concepts/condition-and-storage.md` (Look inside and read the controller)

#### R72 · D4
**Q.** When should the test method and pass marks for a run test be agreed?
**A.** In the contract, before the test, with the buyer witnessing it.
**KB:** `concepts/condition-and-storage.md` (Oil, vibration and a run test)

#### N101 · D4 · apply
**Q.** Contrast two laid-up plants: what made the difference?
**A.** Araucaria (Brazil, 484 MW 2×1 501FD2) was laid up four years after 2002 acceptance tests, recommissioned in seven weeks and ran above 98% availability. A ~287 MW CCGT whose HRSGs were mothballed for 10 years showed stress-corrosion cracks and needed a full fitness-for-service campaign. Layup practice and its records decide the outcome.
**Source:** CCJ "Equipment Layup", c.2008 [trade-press]; TWI South-East Asia news, 02/2021 [independent].
**KB:** `concepts/condition-and-storage.md`

#### N102 · D4 · recall
**Q.** What is good water/steam-side layup practice?
**A.** Drain, back-fill with nitrogen at about 7 psig and check oxygen quarterly; space heaters on automatic, checked quarterly; exercise equipment weekly to quarterly; turn pump shafts by hand quarterly.
**Source:** CCJ "Equipment Layup", c.2008 [trade-press].
**KB:** `concepts/condition-and-storage.md`

#### N103 · D4 · judge
**Q.** An aero engine will be trucked 2,000 km to the buyer. What do you insist on, and why?
**A.** An air-ride truck and a proper shipping preservation rating. An LM6000 No. 4B bearing showed deep outer-race flaking at 6 and 12 o'clock, done while not running, because no air-ride truck was used.
**Source:** COMBINED CYCLE Journal No. 53, 2Q/2017, p.78 [trade-press]; distance illustrative.
**KB:** `checklists/site-inspection.md`; `concepts/condition-and-storage.md`

#### N104 · D4 · recall
**Q.** What can oil-debris monitoring such as MetalSCAN do, and not do?
**A.** It "will not avoid bearing damage, but will avoid secondary damage": a canary, not a cure. Bearing surface fatigue is a leading cause of unplanned aero engine removals.
**Source:** WTUI forum in COMBINED CYCLE Journal No. 81, 2025, p.58–59, p.88 [trade-press].
**KB:** `concepts/condition-and-storage.md`

#### N105 · D4 · recall
**Q.** Before an inspector travels, what written permissions do you get?
**A.** Written access for your inspector with the owner's site staff present, and permission for borescope, oil sample, controller download and, if possible, a witnessed run test.
**Source:** course site-inspection checklist [course-synthesis].
**KB:** `checklists/site-inspection.md`

#### N106 · D4 · judge
**Q.** A "new, unused" turbine has sat in its OEM shipping crate for four years with no preservation log. How do you price it?
**A.** As an unknown: standard OEM shipping packaging is typically good for only 6–12 months (weak source), and without a log there is no evidence of humidity control. Budget opening inspections and limit warranty exposure.
**Source:** vendor blog via search snippet [unverified]; course research note H4 §4.3 [course-synthesis].
**KB:** `concepts/condition-and-storage.md`

---

## 16. Offers, value and the market

#### R61 · D1
**Q.** Why can an aeroderivative package and its engine show very different hours?
**A.** Because engines get swapped between packages. Each serial number carries its own hours. KB adds: one Solar Taurus 65 listing showed 80,200 package hours and 2,700 engine hours (broker listing).
**KB:** `concepts/maintenance-and-life.md` (Which hours: the counter ledger)

#### R63 · D1
**Q.** A broker asks for proof of funds before telling you where the unit is. What should you do?
**A.** Treat it as a red flag. Ask for the location, serials and a mandate from the owner first. KB adds: the FBI lists "proof of funds" requests among bank-instrument fraud red flags (IC3, 03/2019).
**KB:** `checklists/red-flags-and-scams.md` (A. Money and bank-paper flags (stop))

#### R73 · D5
**Q.** Two identical LM6000s: one just overhauled, one due for its major. Roughly how should their prices relate?
**A.** The due unit should be worth about the fresh one minus the cost of the major, which an independent firm puts at several million euros. KB adds: €3.5–4.5M for an LM6000 major (VBR, 01/2025, no price year).
**KB:** `concepts/value-and-pricing.md` (Remaining-life adjustment)

#### R74 · D5
**Q.** Why can a package with its step-up transformer be worth much more than one without?
**A.** Because a new step-up transformer can take close to three years to arrive, longer than the turbine. KB adds: about 144 weeks (Wood Mackenzie, Q2 2025).
**KB:** `concepts/value-and-pricing.md` (Key facts)

#### R75 · D5
**Q.** What two things must every used price you quote carry?
**A.** A date and a scope. Used prices are indications, not quotes.
**KB:** `concepts/value-and-pricing.md` (Key facts)

#### N107 · D5 · apply
**Q.** PREPA paid $306,598,756.47 for 14 TM2500s. Why is about $880/kW not a used-turbine price?
**A.** The units were installed, connected, nearly new, emergency-deployed, with balance of plant ("related equipment"), FEMA-funded up to 90%: about $21.9M per unit, $880/kW at 25 MW each. It is an installed-fleet price, not a bare-unit price.
**Source:** Puerto Rico Energy Bureau, Case MI2024-0005, closed 03/2024 [permit]; per-unit figures derived.
**KB:** `concepts/value-and-pricing.md`; `data/prices.md`

#### N108 · D5 · judge
**Q.** Reuters (11/2026) quotes used units at $1.5–1.7M/MW and a sale of two used 14.5 MW Solar units at $12.5M. How do you reconcile them?
**A.** You cannot directly: $12.5M is about $0.43M/MW (ReflowX), the other is a broker's range (Origin Partners), and neither states scope. Small units vary far more. New equivalents of the Solar pair were "about $35 million" with a five-year wait.
**Source:** ReflowX and Origin Partners, quoted in Reuters, 11/2026 [broker].
**KB:** `cases/transactions-and-offers.md`; `data/prices.md`

#### N109 · D5 · judge
**Q.** Wood Mackenzie forecasts $600/kW for new turbines by end-2027; Aurora says $2–2.5M/MW. Which do you use?
**A.** Neither as a like-for-like price. Woodmac's $600/kW (+195% since 2019) is turbine-only; Aurora's $2–2.5M/MW has no stated scope and is far higher, suggesting packaged genset or plant scope. Normalise scope before comparing.
**Source:** Wood Mackenzie press release, 04/2026 [analyst]; Aurora via Reuters, 11/2026 [analyst].
**KB:** `data/prices.md`; `concepts/value-and-pricing.md`

#### N110 · D5 · recall
**Q.** What equipment cost per unit does the EIA's aero reference plant imply?
**A.** $155.9M for CTs, SCRs and CO catalysts across 4 × 54 MW: about $39M per unit, about $740/kW (2023 dollars, derived).
**Source:** EIA / Sargent & Lundy, 01/2024 [gov]; derivation course research note H2 §3 [course-synthesis].
**KB:** `data/prices.md`

#### N111 · D5 · recall
**Q.** How tight was global gas turbine supply at end-2025?
**A.** Orders reached 110 GW against factory capacity of 60–70 GW a year; utilisation about 90% in 2025; Wood Mackenzie expected orders to peak in 2026.
**Source:** Wood Mackenzie press release, 04/2026; Wood Mackenzie via APPA, 07/2025 [analyst].
**KB:** `concepts/market-2024-2026.md`

#### N112 · D5 · judge
**Q.** A seller says "data centers are the whole market; prices can only rise". What does Siemens Energy's backlog say?
**A.** Data-center customers were about €15 billion of Siemens Energy's backlog, "less than 10% of the total"; grid reliability, coal replacement, load growth and industry matter too. And demand may not hold: GE Vernova's Q3 2026 gas GW grew only 6 GW; SoftBank cancelled surplus reservations.
**Source:** Utility Dive, 10–11/2026 [trade-press].
**KB:** `concepts/market-2024-2026.md`

#### N113 · D5 · recall
**Q.** How far out was GE Vernova selling delivery slots, and how big was its gas backlog in Q3 2026?
**A.** Selling 2031 delivery slots (08/2026); Gas Power backlog plus slot reservations grew from 116 to 122 GW in Q3 2026, with at least 130 GW expected by year-end.
**Source:** GE Vernova Q3 2026 press release (SEC 8-K), 10/2026 [OEM]; OilPrice.com, 08/2026 [trade-press].
**KB:** `concepts/market-2024-2026.md`; `data/lead-times.md`

#### N114 · D1 · recall
**Q.** Which three fields do you confirm on any offer before anything else?
**A.** Exact model and variant, frequency, and rating basis.
**Source:** course synthesis [course-synthesis].
**KB:** `checklists/offer-screening.md` (0. Place it (two minutes))

#### N115 · D1 · apply
**Q.** Write a rating answer that would satisfy question A4 of the seller question bank for an LM6000 PF.
**A.** For example: "45.3 MW net, ISO, 60 Hz, including inlet and exhaust losses, GE Vernova catalog 10/2025": value, basis (ISO/site, gross/net, where measured), frequency and the datasheet edition.
**Source:** GE Vernova catalog, 10/2025 [OEM].
**KB:** `checklists/seller-question-bank.md`

#### N116 · D5 · recall
**Q.** Why is an orphan model worth far less, and give an example.
**A.** Popular, supported fleets are easier to resell, service and finance. The LM5000 is no longer supported as an integral unit by the OEM or ASPs.
**Source:** COMBINED CYCLE Journal No. 81, 2025, p.26 [trade-press].
**KB:** `concepts/value-and-pricing.md`

#### N117 · D5 · recall
**Q.** What did a rental-company CEO say about TM2500-class lead times in 03/2025?
**A.** "A two or three year wait right now" for mobile turbines.
**Source:** New APR Energy CEO, Construction Briefing, 26 Mar 2025 [broker].
**KB:** `data/lead-times.md`

---

## 17. Deal mechanics and scams

#### R76 · D6
**Q.** A turbine has no title certificate. How do you check ownership?
**A.** Follow the paper trail from the original maker's sale through every bill of sale, run a lien search, and get a written title warranty. KB adds: in the US a UCC lien search in the seller's state of incorporation; watch for blanket liens over all company assets.
**KB:** `concepts/deal-mechanics-and-risk.md` (Title and the ownership chain)

#### R77 · D6
**Q.** A broker offers to sell you a standby letter of credit. What does the FBI say?
**A.** Standby letters of credit are not traded or bought and sold. It's a scam pattern. KB adds: fraudsters also fake SWIFT MT 799/MT 760 messages (FBI IC3 PSA, 03/2019).
**KB:** `concepts/deal-mechanics-and-risk.md` (Bank instruments and advance fees)

#### R78 · D6
**Q.** Why must the run test method be agreed before the test?
**A.** So the result means something: conditions, corrections and pass marks are fixed in advance, and the buyer witnesses it.
**KB:** `concepts/deal-mechanics-and-risk.md` (How a performance test works)

#### N118 · D6 · recall
**Q.** How big is the "selling a machine you don't have" scam in FBI data?
**A.** About 26,967 complaints and $54.0 million adjusted losses from fake vehicle and outdoor-equipment sales, 05/2014–12/2017.
**Source:** FBI IC3 PSA "Fraudulent online vehicle sales", 01/2018 [gov].
**KB:** `concepts/deal-mechanics-and-risk.md`

#### N119 · D6 · apply
**Q.** In GE's 2008 LM6000 contract, what were the liquidated damages, and what would a 500 kW shortfall cost? (Illustrative.)
**A.** $785 per kW short and $13,550 per Btu/kWh over guaranteed heat rate; minimum performance guarantees 95% of output and 105% of heat rate. 500 kW × $785 = $392,500.
**Source:** GE–Empresa Eléctrica Nueva Esperanza contract, SEC Exhibit 10.11, 09/2008 [OEM-old]; arithmetic illustrative.
**KB:** `concepts/deal-mechanics-and-risk.md`; `cases/transactions-and-offers.md`

#### N120 · D6 · recall
**Q.** How long did that contract's warranty run?
**A.** 12 months after meeting guarantees, 8,000 fired hours, or 30 months after readiness to ship, whichever came first.
**Source:** same contract, 09/2008 [OEM-old].
**KB:** `concepts/deal-mechanics-and-risk.md`

#### N121 · D6 · recall
**Q.** What steadiness did the contract's performance test demand, and what is one test point?
**A.** Inlet temperature T2 within ±4 °F, barometer ±0.5%, power ±2%; one test point = six sets of readings at 10-minute intervals over 50 minutes; ASME PTC 22-1997, SPRINT on.
**Source:** same contract, 09/2008 [OEM-old].
**KB:** `concepts/deal-mechanics-and-risk.md`

#### N122 · D6 · judge
**Q.** A broker offers "one of SoftBank's surplus turbine slots". What do you know?
**A.** SoftBank reserved more than 13 GW (vs 9.2 GW needed), cancelled the surplus and took a $3.7 billion charge; cancelled orders usually go back to the OEM, not to traders. A slot is a paid place in a queue, and slot rights may not be transferable: ask for the OEM's written consent to assignment.
**Source:** Beinsure and Panabee citing WSJ, 11/2026 [trade-press]; course research note H2 §9 [course-synthesis].
**KB:** `concepts/deal-mechanics-and-risk.md`; `cases/transactions-and-offers.md`

#### N123 · D6 · judge
**Q.** Two days before payment you receive an email with new wiring instructions from the seller. What do you do?
**A.** Stop. Confirm by phone with a known contact on a number you already had, not one in the email. Late bank-detail changes are a classic fraud pattern; pay only through escrow or a bank-verified letter of credit.
**Source:** FTC consumer alert, 09/2026 [gov]; FBI advance-fee PSA [gov].
**KB:** `checklists/red-flags-and-scams.md`

#### N124 · D6 · judge
**Q.** The seller's nameplate photos look like brochure images and no serials are given. Next step?
**A.** Stop until real, dated nameplate photos with serial numbers for engine, generator and package arrive, and confirm the unit exists through the owner's site on a number you found yourself.
**Source:** course red-flag checklist [course-synthesis]; FTC consumer alert, 09/2026 [gov].
**KB:** `checklists/red-flags-and-scams.md`

#### N125 · D6 · recall
**Q.** Which documents should the preservation log on an idle unit contain?
**A.** Location (indoor/outdoor), method, dated humidity readings, desiccant/nitrogen checks, heater checks, rotor-turning records, and whether the OEM storage procedure was followed.
**Source:** course documents checklist [course-synthesis].
**KB:** `checklists/documents-to-request.md`

#### N126 · D6 · recall
**Q.** What did Fermi America sign for its Texas campus in 2025?
**A.** A long-term capital lease for seven GE TM2500s, 157.5 MW nameplate (22.5 MW each, derived), part of the initial 500 MW at "Project Matador".
**Source:** Power Technology, 11/2025 [trade-press].
**KB:** `cases/transactions-and-offers.md`

---

## 18. Case studies: real plants and the capstone offer

#### R79 · E1
**Q.** Why did Mariposa choose aeroderivatives instead of a frame turbine?
**A.** It needed to run a single unit at 25 megawatts, and frames can't run below about 60 percent load. KB adds: the filing names GE Frame 7 and Siemens SGT6-5000 (80–190 MW) as "not capable of operating at less than 60% capacity" (Mariposa FDOC, 2010, p.11).
**KB:** `cases/us-peaker-and-cc-plants.md` (Case 2)

#### R80 · E1
**Q.** Why did Orange Grove need a permit amendment just to use a loaner engine?
**A.** Its permit was written around specific engines, so even an identical temporary swap needed approval, with daily emission caps. KB adds: up to 120 days per repair and per rolling 12 months (2021 petition).
**KB:** `cases/us-peaker-and-cc-plants.md` (Case 3)

#### R81 · E1
**Q.** At La Luz, how much worse is the heat rate at half load than at full load?
**A.** About 19 percent, rising from roughly 8,490 to 10,090 Btu per kilowatt-hour. KB adds: 8,488 → 10,094 Btu/kWh at 59 °F, 5,100 ft (La Luz performance deck, NMED, 02/2022, p.60).
**KB:** `cases/us-peaker-and-cc-plants.md` (Case 4); `concepts/ratings-and-performance.md`

#### R82 · E2
**Q.** What should you verify before doing any engineering on an offer?
**A.** Who controls the equipment: the owner, the mandate and the location, confirmed through contacts you found yourself.
**KB:** `cases/transactions-and-offers.md` (Step 1 — Who is selling?)

#### R83 · E2
**Q.** The sheet says "up to 50 megawatts". Why won't the Texas buyer see that?
**A.** It's an ISO rating with SPRINT on. On a hot Texas design day, output drops by roughly 7 percent for every 10 degrees above 15 °C. KB adds: at 38 °C, (38 − 15) × ~0.7% ≈ 16%, so roughly 42 MW per unit (illustrative; SPRINT may hold somewhat more).
**KB:** `cases/transactions-and-offers.md` (Step 3 — Will it fit the buyer?)

#### R84 · E2
**Q.** Engine 1 is 22,000 hours past its hot section. How does that affect price?
**A.** The next hot section is close, so its indicative cost of about 1.3 to 2.2 million euros should come off the price. KB adds: LM6000 hot sections typically at 25,000–30,000 h (VBR, 01/2025, vendor claim).
**KB:** `cases/transactions-and-offers.md` (Step 5 — Hours and life)

#### N127 · E1 · apply
**Q.** How can permit filings help you check an offered LM6000?
**A.** They name serials, build dates and duty: Orange Grove's permit names engines 191-617 and 191-638; La Luz Unit 1 is S/N 191-770, built 2013, installed 10/2015. Match the offered serials to the filings.
**Source:** Orange Grove petition, CEC 08-AFC-04C, 08/2021; La Luz Title V application, NMED, 02/2022, p.10–12 [permit].
**KB:** `cases/us-peaker-and-cc-plants.md`; `checklists/offer-screening.md`

#### N128 · E1 · recall
**Q.** Why did Mariposa reject the LM6000 PF in 2010?
**A.** Cost, a short track record (31 units by March 2010) and output: 4 × 46.8 MW gross less 6 MW parasitic = 181.2 MW, short of the 184 MW July requirement. A fast-start combined cycle was also rejected at +$49M for about 6% better heat rate.
**Source:** Mariposa filings, 2010 [permit].
**KB:** `models/ge-lm6000.md`

#### N129 · E1 · recall
**Q.** Compare the permitted hours of the four LM6000PC Sprint plants.
**A.** Pico: baseload/load-following, 30–100% capacity factor. Mariposa: 5,200 h per turbine, 16,900 total, 300 starts per turbine. Orange Grove: 6,400 h combined. La Luz: 8,760 h with up to 1,000 starts per turbine.
**Source:** CEC, BAAQMD, SDAPCD and NMED filings, 2003–2022 [permit].
**KB:** `cases/us-peaker-and-cc-plants.md`

#### N130 · E2 · judge
**Q.** The capstone waterfall starts at $1.0–1.7M/MW × about 100 MW = $100–170M. Why is that only a starting view?
**A.** The per-MW range combines one broker's figure and one interview remark with unclear scope; it is applied to ISO MW, not site MW; Engine 1's next hot section (€1.3–2.2M) comes off; SCR, CO catalyst and GSU are extra scope with quotes and lead time still needed; Engine 2 cannot be priced until documented. It is a view, not a quote.
**Source:** Origin Partners via Reuters, 11/2026 [broker]; In Practise, 01/2026 [unverified]; VBR, 01/2025 [vendor-claim]; course synthesis [illustrative].
**KB:** `cases/transactions-and-offers.md`

#### N131 · E2 · apply
**Q.** In the capstone, what water does SPRINT need, and what are the buyer's options?
**A.** About 22 gpm of demineralised water per unit: supply water plus a treatment skid, or run without SPRINT and lose output.
**Source:** GE LM6000PD-SPRINT contract specification, SEC Exhibit 10.11, 2008 [OEM-old].
**KB:** `cases/transactions-and-offers.md`
