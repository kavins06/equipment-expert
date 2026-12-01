---
id: concepts/frequency-conversion
title: 50 vs 60 Hz and frequency conversion
type: concept
covers: [50 Hz, 60 Hz, frequency conversion, dual frequency, dual rating, gearbox change, generator swap, re-rating, volts per hertz, static frequency converter, power turbine speed, direct drive, geared units, free power turbine, LM6000 gearbox, TM2500 Gen 8, 9HA vs 7HA]
as_of: 2026-11
related: [concepts/electrical-basics, concepts/generators-switchgear-gsu, data/electrical-equipment, models/ge-heavy-duty, models/ge-lm6000, models/ge-lm2500-tm2500, models/ge-lms100, models/siemens-industrial, models/siemens-aero, models/solar-turbines, models/mitsubishi-aero-and-h25, models/reciprocating-engines, data/lead-times, concepts/value-and-pricing]
---

# 50 vs 60 Hz and frequency conversion

North America runs at 60 Hz; Europe and much of the world at 50 Hz. Some of the most attractive offers a US trader sees are built for the wrong frequency. Whether a 50 Hz unit can serve a 60 Hz buyer depends almost entirely on how the turbine drives its generator. Direct-drive heavy-duty frames cannot be converted in practice. Geared units and free-power-turbine aeros can, with real work, OEM sign-off and schedule risk. No public source gives a reliable cost or schedule for any named conversion.

## Key facts

- **The speed lock:** rpm = 120 × f ÷ poles; 2-pole 3,000/3,600 rpm, 4-pole 1,500/1,800 rpm; no slip. — SEL/Thompson, IEEE CPRE 2012 [independent]
- **The turbine is speed-specific too:** blading gives rated torque at one speed; a turbine cannot just run 20% faster. — course research note H3 §1.1 [general-practice]
- **Direct-drive frames are separate 50 and 60 Hz models:** 9HA.01 448 MW (50 Hz) vs 7HA.01 290 MW (60 Hz). — GE Vernova catalog GEA35421, 10/2025 [OEM]. 2017 catalog: 446 vs 289 MW [OEM-old]
- **50 Hz frames are about 1.4–1.5× the output of their 60 Hz scaled siblings.** — UKERC/ETI review (Davison), Sept 2016, p.10 [independent]
- **Gearbox loss ≈ 2% of turbine power;** a gearbox lets one design serve both frequencies. — NETL Gas Turbine Handbook ch. 1.1, c. 2006, p.4 [gov]
- **Above about 60 MW, gearboxes "become very bulky and their cost is prohibitive"**, so big machines are direct-drive and frequency-specific. — GE, US Patent 5,694,026 (pre-2020, via search excerpt) [OEM-old]
- **Dual-rated means two ratings:** LMS100 112.9 MW (50 Hz) vs 115.8 MW (60 Hz), net. — GE Vernova LMS100 factsheet GEA35742, 09/2025 [OEM]
- **Volts per hertz:** a 60 Hz, 13.8 kV generator run at 50 Hz makes about 11.5 kV (5/6) and roughly 5/6 of its MVA at the same current. — course research note H3 §2.3 [general-practice]
- **GE's TM2500 substation shows the pairing:** 42 MVA GSU at 13.8 kV (60 Hz) vs 35 MVA at 11.5 kV (50 Hz); 35/42 ≈ 0.83 ≈ 5/6 (derived). — GE eBOP brochure GEA12798A, 2014 [OEM-old]
- **LM6000 PC/PD:** the LP shaft drives a 60 Hz generator directly at 3,600 rpm, so a 50 Hz LM6000 needs a gearbox; PG/PH run the LP spool at 3,930 rpm and need a gearbox at either frequency. — GE LM6000 engine session deck, 2010, p.117, p.148 [OEM-old]
- **Static frequency converter efficiency ≈ 96%** at full load for small units (250 kVA–10 MVA): a few percent lost on every MWh. — ABB SureWave brochure (marketing) [OEM]
- **No public cost or schedule data** for any named 50↔60 Hz conversion. Every number must come from an OEM or packager quote. — course research notes H3 §2, H2 §5 [course-synthesis]
- **Time comparison matters:** new LM6000s were quoted at 3–5 years (Oct 2025); aeroderivatives about 40 months (Sep 2026). A converted unit can still win if the discount covers cost and risk. — IEEE Spectrum, 20 Oct 2025 [trade-press]; Enverus via PGJ, Sep 2026 [analyst]

## How it works

### Three drive trains (plus the LM6000)

1. **Direct drive (locked):** the whole turbine turns at generator speed (3,000 or 3,600 rpm). Heavy-duty frames are built as separate 50 and 60 Hz models; the 60 Hz model is roughly a scaled-down 50 Hz model (9HA vs 7HA, SGT5 vs SGT6). A 60 Hz frame cannot simply be converted to 50 Hz, or the reverse. — GE Power 2017 Offerings catalog (12/2016) [OEM-old]; GE catalog 10/2025 [OEM]; Siemens gas turbine portfolio, 2019, p.64 [OEM-old]
2. **Geared:** the turbine runs fast; a gearbox sets generator speed, so the gear (and generator) sets the frequency. Examples: Solar Titan family, Siemens SGT-800 and SGT-750, GE 6B.03 and 6F.03 ("50/60 geared"), Mitsubishi H-25, Kawasaki M1T-21. — sources in table below
3. **Free power turbine at synchronous speed:** the gas generator spins at its own speed; a separate power turbine is built for 3,000 or 3,600 rpm and drives a 2-pole generator directly. Examples: LM2500/TM2500, LMS100, SGT-A35 synchronous PT, SGT-A65, FT8. Frequency choice moves to the power turbine build, the generator and the controls.
4. **LM6000 (own case):** two spools, no free power turbine; the load couples to the LP turbine shaft. PC/PD: LP at 3,600 rpm, direct 60 Hz drive; 50 Hz needs a gearbox. PG/PH (and PF+): higher LP speed, gearbox at both frequencies. TVA's new LM6000s connect "through a speed reducing gearbox" with a clutch built in. — GE Aerospace LM6000 marine datasheet, 2025 [OEM]; GE 2010 deck [OEM-old]; SSS Clutch case study, 2022 [vendor-claim]

### How each family reaches generator speed

| Model / family | Drive train | Turbine or output speed | Frequency handling | Source | Label |
|---|---|---|---|---|---|
| GE 9HA.01 / 7HA.01 | direct | 3,000 / 3,600 rpm | separate models: 448 MW (50 Hz) vs 290 MW (60 Hz) | GE catalog 10/2025 | [OEM] |
| Siemens SGT5-8000H / SGT6-8000H | direct | 3,000 / 3,600 rpm | 450 MW vs 310 MW | Siemens portfolio 2019, p.64 | [OEM-old] |
| Siemens heavy-duty portfolio | — | — | ladder 4–564 MW split into 50 Hz / 60 Hz / 50-or-60 Hz families | Siemens SGT-800 brochure, 2017, p.2 | [OEM-old] |
| GE 6B.03, 6F.03 | geared | — | "50/60 geared" | GE 2017 catalog | [OEM-old] |
| GE Frame 6B | geared | about 5,100 rpm turbine | reduction gearbox to generator | control.com forum, undated | [unverified] |
| Solar Titan 130 | geared, epicyclic | PT max 11,220 rpm → 1,500 rpm (50 Hz) or 1,800 rpm (60 Hz) | 4-pole salient-pole generator; offered 50 or 60 Hz | Solar Titan 130 sheet, ©2009 | [OEM-old] |
| All Solar gensets | geared | 1,500 / 1,800 rpm output | each model offered for 50 and 60 Hz | course research note H1 §1 (Solar sheet) | [OEM-old] |
| Siemens SGT-800 | geared | about 6,600 rpm (6,608 in older documents) | single-lift: turbine, gearbox, auxiliaries on one base | Siemens portfolio 2019, p.64 | [OEM-old] |
| Siemens SGT-750 | geared, twin shaft | 6,100 rpm | — | Siemens portfolio 2019 | [OEM-old] |
| Siemens SGT-400 / 600 / 700 | twin shaft, geared | PT up to 10,000 rpm (12,075 rpm for 11 MW config) / 7,700 rpm / 6,500 rpm | 50/60 Hz through a gearbox | Omterra pages, ©2026 | [OEM] |
| Mitsubishi H-25 | single shaft, geared, cold-end drive | 7,280 rpm | gearbox serves 50 and 60 Hz | Mitsubishi Power H-25 page, 11/2026 | [OEM] |
| Kawasaki M1T-21 (S&S GTS-3200) | geared | 22,000 rpm turbine → 1,800 rpm (60 Hz) | 4-pole Kato or Leroy-Somer alternator | S&S GTS-3200 sheet, ©2023 | [OEM] |
| GE LM2500 / LM2500+ | free PT | 3,600 rpm (60 Hz, marine data); 50 Hz gensets use a 3,000 rpm PT (industry practice, not confirmed in a GE document) | Baker Hughes LM2500 "Lean offshore" package: "2-pole direct drive generator", "available for 50 and 60 Hz" | Baker Hughes PGT25/LM2500 brochure, ©2025; Wikipedia LM2500 | [OEM] / [independent] |
| GE TM2500 | free PT | 3,000 / 3,600 rpm | "can be applied in either 60 or 50 Hz applications"; separate GE ratings per frequency | GE TM2500+ release, 2 Dec 2008 [OEM-old]; GE Vernova TM2500 page, accessed 11/2026 [OEM] | as stated |
| GE LMS100 | free PT (5-stage) | 3,000 / 3,600 rpm | dual-rated, no gearbox | GE LMS100 launch brochure, 2003, p.5–6 [OEM-old]; GE factsheet 09/2025 [OEM] | as stated |
| Siemens SGT-A35 (RB211) | free PT | high-speed PT 4,800–4,850 rpm (geared) or synchronous PT 3,000/3,600 rpm (direct) | GT30 listed at 3,000/3,600 rpm | Siemens portfolio 2019, p.57, p.66 [OEM-old]; Omterra SGT-A35 page ©2026 [OEM] | as stated |
| Siemens SGT-A65 | free PT | 3,000 / 3,600 rpm direct | — | Siemens portfolio 2019 | [OEM-old] |
| Siemens SGT-A45 mobile | from A65 | — | 41.0 MW (50 Hz) vs 44.0 MW (60 Hz), ISO 15 °C | Siemens portfolio 2019, p.55 | [OEM-old] |
| Mitsubishi FT8 / SWIFTPAC | free PT | 3,000 / 3,600 rpm, no reduction gear | dual frequency: one unit can run at 50 or 60 Hz | Mitsubishi Power FT8 page, 11/2026 | [OEM] |
| GE LM6000 PC / PF | LP shaft drive | 3,600 rpm | direct 60 Hz; 50 Hz needs gearbox | GE Aerospace LM6000 marine datasheet 2025; Wikipedia LM6000 | [OEM] |
| GE LM6000 PG / PH / PF+ | LP shaft + gearbox | PG 3,930 rpm (2010 deck) or 3,850 rpm (2025 marine sheet); PF+ 3,930 rpm | gearbox "regardless of frequency" | GE 2010 deck p.117, p.148 [OEM-old]; GE Aerospace 2025 [OEM]; Baker Hughes LM6000PF+ 2025 [OEM] | as stated |
| Wärtsilä 34SG | engine, direct | 750 / 720 rpm | separate 50/60 Hz ratings | Wärtsilä page 11/2026 | [OEM] |
| Wärtsilä 50SG | engine, direct | 500 / 514 rpm | 18,434 kW (50 Hz) vs 18,875 kW (60 Hz): gains slightly at 60 Hz | Wärtsilä 50SG leaflet, 05/2022 | [OEM] |
| Jenbacher J620 | engine | 1,500 rpm | direct at 50 Hz; gearbox at 60 Hz | INNIO Jenbacher Type 6 sheet (SEDA Malaysia upload), 04/2026 | [OEM] |
| Jenbacher J920 | engine | 1,000 rpm (50 Hz) | 10,606 kW (50 Hz) vs 9,542 kW (60 Hz): about 10% loss at 60 Hz | Jenbacher Type 9 page, ©2026 | [OEM] |

Ratings belong to the model files; this table only shows how frequency is reached. See [models/ge-heavy-duty](../models/ge-heavy-duty.md), [models/ge-lm6000](../models/ge-lm6000.md), [models/solar-turbines](../models/solar-turbines.md), [models/reciprocating-engines](../models/reciprocating-engines.md).

### Dual-rated units still have two ratings

| Unit | 50 Hz | 60 Hz | Basis | Date | Source | Label |
|---|---|---|---|---|---|---|
| GE LMS100 PA+ | 112.9 MW | 115.8 MW | net, ISO | 09/2025 | GE Vernova factsheet GEA35742 | [OEM] |
| GE TM2500 DLE | 34.5 MW | 34.4 MW | net, ISO | 09/2025 | GE Vernova TM2500 factsheet GEA35745 | [OEM] |
| GE TM2500 DLE (older edition) | 34.2 MW | 34.3 MW | 0.90 PF, 13.8/11.5 kV | 03/2025 | GE TM2500 DLE brochure GEA31885B p.5 | [OEM] |
| GE TM2500 SAC | 34.6 MW | 36.9 MW | net, ISO | 09/2025 | GE TM2500 factsheet | [OEM] |
| Siemens SGT-A45 | 41.0 MW | 44.0 MW | ISO 15 °C | 2019 | Siemens portfolio p.55 | [OEM-old] |
| Mitsubishi FT8 (single) | 28,528 kW | 30,941 kW | ISO base | 11/2026 | Mitsubishi Power page | [OEM] |
| Dual-frequency TM2500 pair (reseller listing) | about 19 MW | about 22 MW | ISO claimed | — | dealer listing in search results | [unverified]: does not match GE ratings; do not use |

### Option A: change the gearbox (geared units)

- Keep the turbine at its design speed; fit a gearbox with a new ratio so the output shaft turns at the new generator speed (1,500 → 1,800 rpm for 4-pole, or 3,000 → 3,600 rpm for 2-pole). — course research note H3 §2.1 [general-practice]
- Evidence: Solar's Titan 130 sheet lists the same epicyclic reduction drive at "1500 rpm (50 Hz) or 1800 rpm (60 Hz)"; GE lists 6B.03/6F.03 as "50/60 geared"; Caterpillar promotes gearbox gensets to use one platform across 50 and 60 Hz regions ("The gearbox advantage in 50 Hz generator applications", title only). — Solar ©2009 [OEM-old]; GE 2017 catalog [OEM-old]; Caterpillar white paper [OEM]
- **The generator then turns faster:** it must be rated for the new speed and voltage, or swapped or re-rated. A 4-pole 60 Hz generator at 1,500 rpm makes 50 Hz but at about 5/6 voltage.
- **Auxiliaries set for the old frequency:** AC motors (lube oil pumps, fans, starters), control power transformers, CTs and VTs, protection settings, AVR settings, governor speed reference. A control.com contributor warns of "a rather long list of original 60 Hz equipment that may not like 50 Hz". — [general-practice]; control.com forum [unverified]
- **Paperwork:** OEM approval, new performance guarantees, check that gear ratio and torque fit turbine and coupling limits. Expect it to reset some warranty terms. Needs alignment, vibration checks and a test run.
- **Trade story:** a Frame 6 package converted from 60 to 50 Hz by changing the gearbox and modifying electric motors. — Power Engineering via search summary, date not confirmed [unverified]
- **Risk:** medium.

### Option B: swap the generator

- Where the turbine already delivers the right shaft speed (free PT at 3,000 or 3,600 rpm), fit a generator built for the target frequency and voltage.
- Why not keep the old one: a 60 Hz 13.8 kV machine at 50 Hz makes only about 11.5 kV at the same flux; grid codes and local switchgear in 50 Hz countries usually expect 11 kV class. — course research note H3 §2.2 [general-practice]
- **Ripple:** the change can reach the switchgear and GSU (TM2500 GSU 42 MVA/13.8 kV at 60 Hz vs 35 MVA/11.5 kV at 50 Hz). — GE eBOP 2014 [OEM-old]
- **Lead time:** no public figure for a 30–60 MVA turbine generator; generators sit in the same stressed supply chain as transformers (GSU ≈144 weeks, switchgear ≈44 weeks in Q2 2025). PROENERGY says it keeps a "continual 2 GW slot reservation for generators, generator step-up transformers, and switchgear". — WoodMac via EEPower/POWER [analyst]; PROENERGY Jan 2026 [vendor-claim]
- **Risk:** technically routine (low-medium); schedule risk medium-high.

### Option C: re-rate at reduced voltage

- Flux in the iron is set by volts per hertz. At 5/6 frequency, run at 5/6 voltage; same current gives about 5/6 of the kVA.
- Motor analogy: Nidec says 60 Hz motors can run on 50 Hz "if their voltage and horsepower ratings are appropriately reduced", at 5/6 voltage and 5/6 speed. — Nidec Motor Corp. ProFacts, undated [OEM]
- A self-ventilated generator turning at 5/6 speed also moves less cooling air.
- Forum views conflict: one Eng-Tips engineer says a 60 Hz 13.8 kV unit gives the same output at 50 Hz and 11.5 kV; another says capacity falls to 5/6. The answer depends on whether turbine shaft power or generator current binds, and on cooling. — Eng-Tips forum [unverified]
- Always needs the manufacturer's re-rating. Accepts lost output and a non-standard voltage. **Risk:** lost output; cost low.

### Option D: static frequency converter (SFC)

- Power electronics rectify generator output to DC and invert it to the other frequency; turbine and generator stay as they are.
- Projects: Hitachi Energy delivered four 20 MW PCS6000 SFCs so Yamama Cement's existing 60 Hz generators could feed a new 50 Hz production line (no date or cost given). ABB's PCS100 SFC links 60 and 50 Hz systems on the N'Kossa II offshore LPG vessel, Congo (two units, 1,650 kVA each per search excerpt). — Hitachi Energy page, accessed 11/2026 [OEM]; ABB article, undated [OEM]
- ABB SureWave: about 96% full-load efficiency, 250 kVA–10 MVA (marketing, small units), so about 4% loss at full load (derived). — ABB [OEM]
- Trade-offs: losses on every MWh, footprint and cooling, high capital cost per MW, harmonics. Suits islands, offshore and industrial sites; rarely economic for a grid-export plant. — [general-practice]
- The 2003 ASME paper on converting a GE 7FA (175 MW ISO at 60 Hz) to 50 Hz lists three options: run the generator at 3,000 rpm; run at 3,600 rpm and add an external inverter; or run the turbine at 3,600 rpm with a gearbox to a 3,000 rpm generator. Only the abstract was found; no cost conclusions. — Sutherland, Barnes, McCourtie, ASME IJPGC 2003 [independent]

### Option E: aero power-turbine speed change

- For aeros with a synchronous free PT (LM2500/TM2500, LMS100, SGT-A35 synchronous PT, SGT-A65), the PT is designed for either 3,000 or 3,600 rpm, so the change moves to: governor/speed reference and control software; a generator suited to the frequency and voltage (often a different generator, see Option B); auxiliary motors; protection and metering settings; OEM re-rating. OEM documents do not describe the work content, time or cost (gap). — course research note H3 §2.5 [course-synthesis]
- Baker Hughes lists the LM2500+ with a low-speed PT (power generation; 50 Hz version speed range 1,500–3,150 rpm in a datasheet table) or high-speed PT (PGT25+, 3,050–6,405 rpm mechanical drive). The 1,500–3,150 rpm figure is an operating range, not a synchronous speed: do not state "1,500 rpm" for an LM2500 generator drive. — Baker Hughes PGT25/LM2500 brochure, ©2025 [OEM]
- **Does not apply to LM6000 PC/PD**, whose LP spool is the generator drive.
- **"Gen 8" trap:** APR Energy markets a "TM2500 GEN8" as "the latest generation of the TM2500 line", "up to 35 MW", dual frequency 50/60 Hz, full capacity in under 10 minutes. No GE document defines "Gen 4", "Gen 6" or "Gen 8". Ask for engine model (LM2500, LM2500+ or +G4), generator model, combustor (SAC or DLE), trailer count and build year. — APR Energy brochure, 2025-09 upload (index only) [broker]; course research note H1 §3.4 [course-synthesis]
- A reseller listing (energy-xprt) reportedly says a TM2500+ "can be converted between 50 Hz and 60 Hz with no reduction gear". Page blocked; unconfirmed. Say "some sellers describe dual-frequency TM2500s; confirm with GE what the change involves". [unverified]

### Mechanical-drive units

Many used two-shaft units come from compressor drive and need a gearbox, generator and controls to become gensets; shaft MW is higher than generator MW (Titan 350 39 MW shaft vs 38 MWe genset; SGT-700 36.2 vs 35.2 MW). — core offer-screening checklist [course-synthesis]; Solar product pages (index only) [unverified]. See [models/solar-turbines](../models/solar-turbines.md), [models/siemens-industrial](../models/siemens-industrial.md).

## Figures

### Time, cost and risk (qualitative)

No public cost or schedule data; the relative columns are engineering judgment. Say "varies by unit and contract". — course research note H3 §2.6 [course-synthesis]

| Option | Applies to | Main work | Work / cost | Time | Main risk |
|---|---|---|---|---|---|
| A. Gearbox change | geared units (Titan, SGT-800, 6B/6F, small sets) | new gearbox, often generator, auxiliaries, controls | medium | medium | drive-train fit, OEM sign-off |
| B. Generator swap | units whose turbine already gives the new speed | new generator + switchgear/GSU voltage changes | medium-high | long (generator lead time) | schedule |
| C. Re-rate at reduced voltage | any synchronous generator | settings, auxiliaries; accept about 5/6 voltage and MVA | low | short | lost output; non-standard voltage |
| D. Static frequency converter | islands, offshore, industrial | converter between generator and load | high per MW plus ongoing losses | medium | losses, harmonics, footprint |
| E. Aero PT speed change | LM2500/TM2500, LMS100, SGT-A35/A65 | controls, generator, auxiliaries, re-rating | medium | medium | needs OEM from the start |
| Direct-drive heavy-duty frame | 7HA/9HA, SGT5/SGT6, etc. | not practical: buy the right frequency | — | — | — |

### Key numbers

| Item | Value | Basis | Date | Source | Label |
|---|---|---|---|---|---|
| Gearbox power cost | ≈2% of turbine power | — | c. 2006 | NETL Gas Turbine Handbook, p.4 | [gov] |
| Gearbox size limit | above ≈60 MW: "very bulky", cost "prohibitive" | — | pre-2020 | GE, US Patent 5,694,026 | [OEM-old] |
| 50 Hz vs 60 Hz frame output | ≈1.4–1.5× | scaled siblings | Sept 2016 | UKERC/ETI review p.10 | [independent] |
| 9HA.01 / 7HA.01 | 448 / 290 MW | 50 / 60 Hz, ISO, net | 10/2025 | GE Vernova catalog | [OEM] |
| 9HA.01 / 7HA.01 (older) | 446 / 289 MW | 2017 catalog | 12/2016 | GE 2017 catalog | [OEM-old] |
| Volts per hertz | 13.8 kV at 60 Hz → ≈11.5 kV at 50 Hz | same flux | — | course research note H3 §2.3 | [general-practice] |
| TM2500 GSU | 42 MVA (60 Hz) vs 35 MVA (50 Hz); 35/42 ≈ 5/6 | per unit | 2014 | GE eBOP GEA12798A | [OEM-old] |
| SFC efficiency | ≈96% full load | 250 kVA–10 MVA units | undated | ABB SureWave | [OEM] (marketing) |
| SFC project | 4 × 20 MW, 60 → 50 Hz | Yamama Cement | accessed 11/2026 | Hitachi Energy | [OEM] |
| GT 7FA conversion study | 175 MW ISO, 60 → 50 Hz options | abstract only | 2003 | ASME IJPGC paper | [independent] |
| New LM6000 lead time | "three to five years" | US | 20 Oct 2025 | IEEE Spectrum | [trade-press] |
| Aeroderivative lead time | ≈40 months | US | Sep 2026 | Enverus via PGJ | [analyst] |

## What it means for a deal

Routine when a 50 Hz unit is offered to a 60 Hz buyer (course synthesis):

1. **Identify the drive train:** direct, geared, free PT, or LM6000. That alone says whether conversion is possible.
2. **List what changes:** gearbox, generator, auxiliary motors, CTs/VTs, protection, AVR, governor, and possibly switchgear and GSU.
3. **Get the OEM to confirm the path in writing,** with a 60 Hz rating sheet. Treat any seller's "easy conversion" as a claim to verify.
4. **Price it:** the discount must cover conversion cost, extra time and risk versus a native 60 Hz unit (whose new lead time may be years). That is why buyers prefer 60 Hz.

**Worked example** [illustrative]: two overseas offers to a Texas (60 Hz) buyer.
- GE 9HA.01, 448 MW, 50 Hz, direct drive at 3,000 rpm: **no**. The 60 Hz market gets a separate, smaller model (7HA.01, 290 MW).
- Solar Titan 130, about 16.5 MW (16,530 kWe, ISO genset, natural gas — Solar Turbines product page via search index, viewed 11/2026 [unverified]), 50 Hz, epicyclic gearbox: **maybe**, with a gearbox change (1,500 → 1,800 rpm), a generator rated for 1,800 rpm and 60 Hz voltage, auxiliary changes and Solar's sign-off.

## Traps and red flags

- **"Dual frequency"** on a listing read as "same output at both". Always two ratings; the change may still need a different generator. Ask for both rating sheets. — GE LMS100 factsheet 09/2025 [OEM]
- **"Easy conversion"** promised by a seller on a direct-drive frame. Not practical. — [course-synthesis]
- **50 Hz LM6000 offered as convertible by PT change.** PC/PD have no free PT; the 50 Hz version uses a gearbox. — GE 2010 deck [OEM-old]
- **Generation names** ("TM2500 Gen 8") with no engine, generator or combustor model. — course research note H1 §3.4 [course-synthesis]
- **Reseller frequency ratings** that do not match GE's (19/22 MW TM2500 pair). [unverified]
- **Impossible frequency** on a data sheet ("42 Hz" on CE Delft powership sheets): a data error. — CE Delft, July 2022 [independent]
- **Forgetting the auxiliaries:** a converted turbine with 50 Hz lube-pump and fan motors, CTs/VTs and relay settings. — [general-practice]
- **Ignoring the GSU and switchgear:** a 50 Hz unit at 11 or 11.5 kV does not fit a 13.8 kV US GSU. — GE eBOP 2014 [OEM-old]

## Questions to ask

1. Drive train and speeds: turbine/PT rpm, gearbox type and ratio, generator poles and rpm?
2. Has the OEM confirmed in writing that this unit can be converted, what changes, and the 60 Hz rating?
3. Generator: rated for the new speed and voltage? If not, re-rating sheet or replacement generator lead time?
4. Auxiliary motors, CTs/VTs, protection settings, AVR and governor: list of items to change?
5. Switchgear and GSU voltage after conversion?
6. Who carries performance guarantees and warranty after conversion?
7. Conversion quote (cost and schedule) from the OEM or packager, compared with a native 60 Hz unit's price and lead time?

## Conflicts and gaps

- **9HA.01 / 7HA.01:** 446/289 MW (2017 catalog) vs 448/290 MW (2025 catalog); use 2025 (fact-check log c4).
- **LM6000 PG speed:** 3,930 rpm (GE 2010 deck) vs 3,850 rpm (GE Aerospace marine sheet, 2025); PF+ 3,930 rpm (Baker Hughes 2025). Either way a gearbox is needed.
- **Re-rating a generator at 50 Hz:** same output vs 5/6 (forum sources conflict). Use the volts-per-hertz principle qualitatively; OEM re-rating required.
- **TM2500 conversion without a gearbox:** reseller claim, not verified in any GE document.
- **TM2500 DLE ratings:** 34.5/34.4 MW (09/2025 factsheet) vs 34.2/34.3 MW (03/2025 brochure); use the newer.
- **LM2500 50 Hz PT speed:** 3,000 rpm is industry practice, not confirmed in a downloaded GE document; Baker Hughes' 1,500–3,150 rpm is an operating range.
- **Gaps:** no public cost or duration for any named conversion (LM6000, LM2500/TM2500, Titan, SGT-800); no generator lead time; the USP&E "conversion guide" was blocked; the 2003 7FA paper is abstract only; Frame 6 conversion story undated.

## Sources

- GE Vernova, "Gas Power Products and Services" catalog GEA35421, 10/2025 [OEM]; GE 2017 "Gas Power Systems" catalog, 12/2016 [OEM-old]
- GE Vernova, LMS100 factsheet GEA35742, 09/2025 [OEM]; GE LMS100 launch brochure GEA13640, 11/2003 [OEM-old]
- GE Vernova, TM2500 factsheet GEA35745, 09/2025, and TM2500 DLE brochure GEA31885B, 03/2025 [OEM]; GE Vernova TM2500 web page, accessed 11/2026 [OEM]; GE Energy TM2500+ press release, 2 Dec 2008 [OEM-old]
- GE Digital Energy, eBOP brochure GEA12798A, 2014 [OEM-old]
- GE, LM6000 Engine Session deck, 2010 [OEM-old]; GE Aerospace LM6000 marine datasheet, 2025 [OEM]; Baker Hughes LM6000PF+ overview, 2025 [OEM]
- GE, US Patent 5,694,026, "Turbine generator set without a step-down gear box" [OEM-old]
- Siemens gas turbine portfolio catalog, 2019 [OEM-old]; Siemens SGT-800 brochure, 2017 [OEM-old]; Omterra SGT-400/600/700 and SGT-A35 pages, ©2026 [OEM]
- Solar Turbines, Titan 130 generator set data sheet, ©2009 [OEM-old]
- Stewart & Stevenson, GTS-3200 spec sheet, ©2023 [OEM]
- Baker Hughes, PGT25/LM2500 brochure, ©2025 [OEM]
- Mitsubishi Power, FT8 and H-25 pages, downloaded 11/2026 [OEM]
- Wärtsilä 34SG page (11/2026) and 50SG leaflet (2022) [OEM]; Jenbacher Type 6 and Type 9 pages, 2026 [OEM]
- Hitachi Energy, "Grid intertie solutions with static frequency converters", accessed 11/2026 [OEM]; ABB, PCS100 SFC N'Kossa article, undated [OEM]; ABB SureWave brochure [OEM]
- Nidec Motor Corp., "50 Hz Operation of 60 Hz Motors", ProFacts, undated [OEM]
- Caterpillar, "The gearbox advantage in 50 Hz generator applications" (title only) [OEM]
- Sutherland, Barnes, McCourtie, "Conversion of a GE 7FA From 60 Cycle to 50 Cycle Generation", ASME IJPGC 2003 (abstract) [independent]
- UKERC/ETI, "A Review of Gas Turbines and their Ability to use Hydrogen-Containing Fuel Gas" (Davison), Sept 2016 [independent]
- NETL Gas Turbine Handbook ch. 1.1 (C. Soares), c. 2006 [gov]
- SEL / M. J. Thompson, IEEE CPRE 2012 [independent]
- IEEE Spectrum, "Data Centers Look to Old Airplane Engines for Power", 20 Oct 2025 [trade-press]; Enverus via Pipeline & Gas Journal, Sep 2026 [analyst]; Wood Mackenzie Q2 2025 via EEPower (27 Aug 2025) and POWER (2 Jan 2026) [analyst]
- PROENERGY, "Turnkey Projects" brochure, Jan 2026 [vendor-claim]
- APR Energy, "TM2500 GEN8 Mobile Gas Turbine" brochure, 2025-09 upload (index only) [broker]; energy-xprt reseller listing [unverified]
- Power Engineering trade story on a Frame 6 60→50 Hz conversion, date unconfirmed [unverified]; control.com and Eng-Tips forum posts [unverified]
- CE Delft, floating powerplants report, July 2022 [independent]
