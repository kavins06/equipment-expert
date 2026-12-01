# H5: Powering data centers with on-site generation

Research sheet for the course. Compiled 29 Nov 2026 from public web sources. Downloads are in `video/sources/web3/` (files prefixed `h5_`, plus a few earlier files reused). Each fact carries a citation (publisher, title, URL, date). Tags used:

- **[OEM/VENDOR]**: the source sells the technology it praises. Treat comparisons as marketing.
- **[ANALYST]**: a paid research firm's estimate or channel check, not an audited figure.
- **[INDEX ONLY]**: seen in a search-result summary only; the page was blocked or rendered by script and could not be read in full. Verify before putting on screen.
- **[PRE-2020]**: source older than 2020.
- **[CALC]**: my own arithmetic from cited inputs. Label it "illustrative" on screen.

Cross-references: H1_models.md (unit specs: LM2500/TM2500, Solar, Wärtsilä, Jenbacher, Bergen), H2_market_value.md (prices, lead times, rental market, Crusoe/ProEnergy/APR fleet deals), H3_electrical.md (islanded frequency control, synchronization), A_fundamentals.md (ambient and altitude derate rules), C_permits_case_studies.md (US permitting process). This sheet avoids repeating them.

---

## 1. Prime, bridge, backup: the three jobs on-site generation can do

**Plain explanation.** A data center can use on-site generators in three ways:

1. **Backup (standby).** The grid feeds the site. Generators sit idle and start only when the grid fails. This is the traditional diesel-genset role.
2. **Bridge.** The site is built before the utility can connect it. Generators run full-time for a few years, then step down to backup, sell power to the grid, or move to another site when the grid arrives.
3. **Prime (primary) power.** Generators are the main or only supply, for the life of the site. An "off-grid" or "islanded" campus is the extreme case.

The same machine can move between roles over its life. That matters for a trader: today's bridge fleet becomes tomorrow's backup fleet or used-equipment supply (see H2 §6).

**Facts and definitions**

- SemiAnalysis defines the relationships by connection: "Grid-supplied: the grid supplies the datacenter; on-site generation is backup only." It describes ERCOT configurations by generation vs import limit, for example "Plant-led, limited import connection: 1,200 MW of local generation and a 250 MW import limit", where losing local generation would require at least 750 MW of load reduction. It says "islanded" is an operating state (the breaker opens and the site runs on its own plant), and that "behind-the-meter", "off-grid", "islanded", "co-located" and "micro-grid" are used loosely and often interchangeably. **[ANALYST]**
  (SemiAnalysis, "What Is So Hard About Behind-the-Meter?", https://newsletter.semianalysis.com/p/what-is-so-hard-about-behind-the, 10 Sep 2026 [h5_semianalysis_btm.txt].)
- The same report says many projects use on-site power as a bridge and then shift generators to backup once the utility connects. It calls this "the most popular approach" and names **xAI's Colossus 1** as an example. Other projects plan the reverse: on-site plant as prime, with a later grid tie as backup to add "an additional nine" of uptime. It has seen designs planning "2 or 3 nines" of uptime in full island mode. **[ANALYST]** (Same source.)
- The meter is the boundary: everything on the utility side is "front of the meter"; the switchgear, batteries and generators on the project side are "behind the meter". (Same source.)
- ProEnergy says some data centers run its PE6000 units through construction and the first years of operation. When grid power arrives, the units become backup, supplement the grid, or are "sold to the local utility". (Already in H2 §6, citing ProEnergy.)

**Generator rating classes (ISO 8528-1).** These matter when a buyer says "prime" or "continuous".

- **Standby:** for variable loads during outages, with 100% of rating available for the outage. "Typical standby operating time is 200 hours per year or less, with certain models capable of up to 500 hours."
- **Prime:** variable loads, unlimited hours per year.
- **Continuous:** constant load, unlimited hours, no overload capability. "Use above the continuous rating is prohibited."
  (Kohler Energy, Power Systems Topics 143, "ISO 8528-5 and Generator Transient Performance", B. Wudtke, https://techcomm.kohler.com/techcomm/pdf/ISO%208528-5%20and%20Generator%20Transient%20Performance_WP.pdf, undated, cites ISO 8528-5:2022 [h5_kohler_iso8528_5.txt]. **[OEM/VENDOR]**)
- **Uptime Institute Tier III/IV** does not set an availability number. It specifies topology: Tier III is "concurrently maintainable" (any single component can be taken offline for maintenance); Tier IV is "fault tolerant" (no single fault interrupts power). Cummins reports an Uptime study that found Tier III sites at 99.98% and Tier IV at 99.99% availability; neither reached 99.999%. Uptime certification is not a code requirement; owners choose it.
  (Cummins PowerHour FAQ, "Generator Set Ratings for Data Centers and Other Applications", https://www.cummins.com/sites/default/files/2020-02/FAQ_Generator%20Set%20Ratings%20for%20Data%20Centers.pdf, session Oct 2019 [h5_cummins_ratings_dc.txt]. **[PRE-2020] [OEM/VENDOR]**)
- Search summaries of Cummins and Uptime material say Tier III/IV generator capacity must be based on the manufacturer's **unlimited-runtime** capacity at site conditions, so only a Continuous rating (or a derated Prime, or a vendor "data center" rating with no runtime limit) qualifies at 100% of nameplate. **[INDEX ONLY]** Teach as: "backup gensets for certified data centers are rated for unlimited runtime, not just emergency hours." Do not quote a specific derate percentage.

**Teaching point.** When a seller lists a genset "standby rating", that number is not what it can deliver running 24/7 as prime power. Ask for the prime or continuous rating at site conditions.

---

## 2. Why data centers are building their own power

- **Grid delay.** POWER reports ERCOT interconnection delays "estimated at five to seven years" for one West Texas Oracle/Vantage campus.
  (POWER, "Oracle Taps VoltaGrid for 2.3-GW Modular Gas Fleet to Power AI Data Centers Across Texas", https://www.powermag.com/oracle-taps-voltagrid-for-2-3-gw-modular-gas-fleet-to-power-ai-data-centers-across-texas/, 15 Oct 2025 [h5_powermag_voltagrid.txt].)
- **Value of time.** Wärtsilä says on-site primary power "may account for only 5-10% of the capital cost of a fully fitted data centre". With colocation leases above EUR 180/kW/month, it estimates a 12-month delay to a 500 MW data center at about **EUR 1.1 billion** of lost revenue. **[OEM/VENDOR]**
  (Wärtsilä, "Power solutions for AI" study, https://www.wartsila.com/energy/unlock-power-unleash-growth/power-solutions-for-ai, "Wärtsilä analysis 2026", page dated about Nov 2026 [h5_wartsila_ai.txt].)
- SemiAnalysis puts a power plant for an islanded 1 GW IT data center at "~$5B" and argues inference revenue can reach "$100B per GW per year", so paying more or accepting 30% lower efficiency for speed is rational. **[ANALYST]**; the revenue figure is an aggressive estimate. Prefer H2's Modo figure of $10–25M per MW-year of contracted revenue for the course. (SemiAnalysis, 10 Sep 2026.)
- **Scale of the trend (figures conflict, and they count different things):**
  - SemiAnalysis tracks **75 GW of firm, binding equipment orders** for behind-the-meter AI compute, ~20 GW of it ordered in Q2 2026, and expects ~3 GW of operating US data-center IT capacity powered behind the meter by end-2026. **[ANALYST]**
  - Wärtsilä says "nearly 10 GW" of data-center capacity using on-site generation is operating or under construction. **[OEM/VENDOR]** (Wärtsilä study, 2026.)
  - Enverus expects 29.6 GW of US behind-the-meter gas additions through 2030, about 88% for data centers (H2 §1, Sep 2026).
  - S&P Global (451 Research) counted 100+ BTM projects but only "six operational data centers" drawing about 1 GW from on-site gas; CERA tracked 130 North American projects planning on-site generation through Q1 2026. **[INDEX ONLY]** (S&P Global, "Pipeline operators strike deals as data centers turn to colocated generation", https://www.spglobal.com/energy/en/news-research/latest-news/natural-gas/052726-pipeline-operators-strike-deals-as-data-centers-turn-to-colocated-generation, 27 May 2026.)
  - **Teaching point:** orders, announcements and operating plants are very different numbers. Many announced projects will not be built.

---

## 3. AI load profile: why AI is harder to power than an ordinary data center

**Plain explanation.** In large AI training jobs, thousands of GPUs alternate in lockstep between heavy computing and short pauses to exchange results. The whole site's power can drop and jump back within fractions of a second, again and again. A big grid barely notices. An island plant feels every swing.

- NVIDIA and partners: GPUs exceed 50% of server provisioned power. Synchronous compute/communication phases cause swings that "at scale ... can amount to tens or hundreds of megawatts", at frequencies that can align with resonant modes of grid equipment. They flag swings around **2–3 Hz**, "close to known resonant modes of turbine-generator shafts and long transmission lines", and describe utility specifications that limit ramp rates (MW/s) and cap oscillation energy in the 0.1–20 Hz band. Mitigations: software that injects dummy work, GPU firmware ramp limits and power floors, and rack-level energy storage.
  (Choukse et al., "Power Stabilization for AI Training Datacenters", arXiv 2508.14318, https://arxiv.org/html/2508.14318v1, Aug 2025 [h5_nvidia_power_stab.txt]. Authors from NVIDIA, Microsoft, OpenAI.)
- NERC's Large Loads Task Force (formed Aug 2024) published the white paper *Characteristics and Risks of Emerging Large Loads* in July 2025, highlighting "rapid fluctuations in demand and cyclical ramping". NERC's Level 2 alert (9 Sep 2025) cites "multiple events during which 1,000+ MW of unexpected Large Loads output reduction occurred, with most events occurring in 2024 or 2025". It asks utilities to report load ramp limits in MW/min and ride-through requirements for loads of 20 MW or more.
  (NERC, "Level 2 Alert: Large Load Interconnection, Study, Commissioning, and Operations", https://www.nerc.com/pa/rrm/bpsa/Alerts%20DL/NERC%20Alert%20Level%202%20%20Large%20Loads.pdf, 9 Sep 2025 [h5_nerc_alert_l2_largeloads.txt].)
- **Load-loss events (grid side):** July 2024, 1,500 MW of data-center load in Loudoun County, Virginia, dropped off across 60 load points and 25 substations during a normal 230 kV fault clearing; February 2025, 1,800 MW in Loudoun and Fairfax counties. The data centers switched to their backup generators instead of riding through the fault.
  (NERC, M. Lauby, "NERC Activities and Plans to Address Reliability Impacts from Large Load Integration", FERC Open Meeting, https://www.ferc.gov/sites/default/files/2025-04/Presentation%20NERC%20Seeks%20to%20Address%20Reliability%20Impacts%20from%C2%A0Large%20Load%20Integration_1.pdf, 17 Apr 2025 [h5_ferc_nerc_largeload.txt].)
- Texas RE reports a 22 July 2026 event: after a 230 kV fault in Northern Virginia, numerous data centers transferred to backup, a sudden drop of "roughly 3,000 MW", causing a frequency spike across the Eastern Interconnection. **Conflict:** a search summary of an NRC-hosted deck gives ~3,800 MW for a July 2026 event. Use "about 3,000 MW (Texas RE)". ERCOT's NOGRR282 ride-through rules for large computational loads are proposed as the NERC-wide baseline.
  (Texas Reliability Entity newsletter, "Large Load Risk", https://texasre.org/pages/newsletters/august2026/largeloadrisk, Aug 2026 [h5_texasre_largeload.txt].)
- PNNL (with Dominion Energy) published a method to assess grid oscillations induced by large loads; a search summary cites a Dominion case with sustained oscillations near 14.7–14.8 Hz **[INDEX ONLY for that figure]**.
  (PNNL-39459, "A Methodology to Evaluate the Grid Reliability Impact of Oscillations Induced by Large Loads", https://www.pnnl.gov/main/publications/external/technical_reports/PNNL-39459.pdf, Jun 2026 [h5_pnnl_39459.txt].)
- **Real-world consequence for turbines.** SemiAnalysis says that at xAI's Colossus 1, "matching gas turbines to GPU load proved harder than expected, with jitters of 10 to 20MW several times a second", exciting torsional modes and "eating up turbine-generator shaft life". This led xAI to add a first phase of 150 MW of Tesla Megapacks. **[ANALYST]** The 150 MW Megapack figure matches the Memphis Chamber statement reported by The Register (§8).
- **Emissions floor.** SemiAnalysis: DLE combustors hold their emissions only above "roughly half of rated load, or about 35% with turndown upgrades". Fast AI swings can push turbines below that, where NOx, CO and unburned hydrocarbons jump. **[ANALYST]** Consistent with GE data in D_products (LM2500 family and LM6000 DLE turndown 50%).
- GE Vernova says rapid AI load changes can interact with "electromechanical and torsional modes" and recommends electromagnetic transient (EMT) studies, damping, torsional protection and monitoring, plus battery storage. **[OEM/VENDOR]**
  (GE Vernova, "Scaling power for AI: Choosing the right generation architecture", https://www.gevernova.com/gas-power/products/gas-turbines/gas-turbines-vs-reciprocating-engines-data-centers, ©2026, undated [h5_gev_gt_vs_recip.txt].)

**Teaching point.** A buyer's engineer will ask how a unit handles fast load swings and torsional stress, not just its MW rating. Expect batteries, flywheels or synchronous condensers in the package.

---

## 4. Island mode, block loading and fault current

**Plain explanation.** On the grid, thousands of generators share every load change. In island mode the site's own machines must: (a) hold frequency and voltage when a big block of load switches on or off, (b) supply enough fault current for protective relays to trip, and (c) restart the site after a blackout (black start). H3 covers frequency control and synchronization.

- **ISO 8528-5 transient classes.** G1 to G3 get progressively stricter; G4 is user-defined. "Most industrial generator sets meet G3." For G3, the transient frequency limit is ±7%/+10% for diesel and **−15%/+10% for gas** engines; voltage −15%/+20%; frequency recovery ≤3 s and voltage recovery ≤4 s. Load acceptance is tested in steps sized by the engine's brake mean effective pressure (BMEP): "higher BMEP engines take smaller steps". Rejection is tested as 100% of load in one step. (Kohler PST 143, undated, cites ISO 8528-5:2022. **[OEM/VENDOR]**)
  - Caterpillar's example for a 2,500 kVA diesel genset: steps of 0–37%, 37–63%, 63–84%, 84–100%; typically 3–6 steps to full load. If a spec defines non-ISO steps, the G1–G3 classes no longer apply and G4 is used. **[INDEX ONLY]** (Caterpillar, "Transient Performance Specifications for Diesel Generator Sets", https://www.cat.com/en_US/by-industry/electric-power/Articles/White-papers/transient-performance-specifications-for-diesel-generator-sets.html, undated.)
  - **Teaching point:** a lean-burn gas engine with high BMEP takes load in more, smaller steps than a diesel. That is one reason gas-engine island plants add batteries.
- A turbine example already in H3: the S&S GTS-3200 package holds frequency within ±4.5% transient for a 100% block load (ISO 8528-5). **[OEM packager]**
- **Engines vs turbines on load steps (vendor-leaning view):** AOGR (author from a recip-based power provider) says reciprocating engines handle load transients "better than any gas generation technology compared here", because a turbine must manage rotor thermal stress and compressor surge margin during rapid output changes; "some engine configurations start from a full stop to full load in single-digit seconds". **[OEM/VENDOR-adjacent]**
  (The American Oil & Gas Reporter, P. Gregg (HiVolt Energy), "Project Specifics Determine Best Way to Generate Electricity", https://www.aogr.com/magazine/markets-analytics/project-specifics-determine-best-way-to-generate-electricity, about Oct–Nov 2026 [h5_aogr.txt].)
- **Fault current.** "Engines and turbines deliver five to ten times rated current into a fault; batteries, solar and fuel cells are clamped by their electronics to roughly 1.2–2x." An all-inverter island "can fail to clear its own short circuits". Hence solar/battery islands need grid-forming inverters plus synchronous condensers. **[ANALYST]** (SemiAnalysis, 10 Sep 2026.)
- **Batteries in gas projects.** Liberty Energy's CFO said battery power capacity "averages 50% of gas capacity" across its data-center clients (23 Jul 2026, quoted by SemiAnalysis). **[ANALYST quoting company]**
- **Fuel cells** (Bloom) rely on supercapacitors for step loads; SemiAnalysis channel checks suggest a ratio near 3:2 on a power basis. **[ANALYST]**
- Wärtsilä's modelling assumes "sub-second disturbances are ... managed by the uninterruptible power supply (UPS)", with batteries sized for contingency reserve and short-term fluctuations. **[OEM/VENDOR]**
- VoltaGrid markets its Jenbacher-based platform as "zero reliance on battery storage". **[OEM/VENDOR]** This contrasts with Joule (1.1 GWh BESS) and Monarch (BESS paired with G3516s); treat it as a marketing claim. (POWER, 15 Oct 2025.)

---

## 5. Redundancy: N+1, N+2 and why unit size matters

**Plain explanation.** "N" is the number of units needed to carry the load. N+1 adds one spare; N+2 adds two, so one unit can be in maintenance while another fails. In island mode there is no grid to fall back on, so the spares must exist on site. Big units mean each spare is a big, expensive block. Small units let the spare margin be spread thin.

- WSP: some operators need "up to 99.999 percent reliability of power supply", while "typical power plants provide 88-90% percent availability", so islanded plants need standby units and Monte Carlo sizing of planned and forced outages. Outages can trigger liquidated damages owed by the plant owner.
  (WSP, "Engineering near-perfect uptime for the next generation of data centers" (Q&A with Adam Benson), https://www.wsp.com/en-us/insights/engineering-near-perfect-uptime-for-the-next-generation-of-data-centers, undated, about 2025 [h5_wsp_uptime.txt].)
- AOGR: turbine availability is realistically "in the low-to-mid 90% range" (major inspections take units offline for "multiple weeks" every few years). A plant built on one or two big turbines must duplicate a large block for N+1. An engine fleet can carry reserve "spread across the whole fleet" and run only the units needed at full load. **[vendor-adjacent]** (AOGR, 2026.)
- Wärtsilä modelling (Texas, Southern England, Victoria; 20-year PLEXOS runs, 38 °C design ambient): engine plants need thermal redundancy of about **20–30% of peak demand**; combined-cycle needs **85–95%** oversizing. For a 400 MW Texas case, medium-speed engines need ~EUR 450 million less capital than CCGT (EUR 590 million including extra storage). **[OEM/VENDOR]** Wärtsilä argues EUR per kW of *data-center* capacity is the right metric, not EUR per kW installed. (Wärtsilä study, 2026.)
- GE Vernova counter-argument: a 500 MW plant of 1–2 MW high-speed engines "could require hundreds of individual generating units"; every unit adds controls, interfaces, spares and maintenance events. **[OEM/VENDOR]** (GE Vernova, ©2026.)
- Microsoft's Fairwater Atlanta site is "capable of achieving 4x9 availability at 3x9 cost", letting it skip on-site generation, UPS and dual-corded distribution for the GPU fleet (S. Guthrie, 12 Nov 2025, quoted by SemiAnalysis). SemiAnalysis sees "a clear trend towards lower redundancy" in AI designs. **[ANALYST]**
- SemiAnalysis measures average US grid availability at about **99.93%** (~three nines) and says on-site supply must be overbuilt to match it. **[ANALYST]**
- **Gap:** no public source gave a standard "N+2" rule for turbine-based islanded plants. Teach as "N+1 at minimum, often more; buyers size by reliability modelling". Do not invent a typical spare percentage beyond the Wärtsilä vendor figures.

---

## 6. Why aeroderivatives, mobile turbines and recip engines

### 6.1 Aeroderivatives (LM2500XPRESS, LM6000, SGT-A35, FT8, PE6000)

- GE Vernova's product headline for the LM2500XPRESS: about 37 MW, ~40% simple-cycle efficiency, 5-minute start, under 30 days installation (H1 §3).
- GE: "A typical single LM2500XPRESS aero unit with around 35 megawatts produces roughly the same power as 11 or 12 diesel generator sets." Aeros can run on gas or liquid fuel and "turn on and off so rapidly they function almost like a battery". **[OEM/VENDOR]**
  (GE Vernova, "Going Big: To Support Data Center Growth and Rising Renewables, Crusoe Is Ordering Flexible Gas Turbines", https://www.gevernova.com/news/articles/going-big-support-data-center-growth-rising-renewables-crusoe-ordering-flexible-gas, 24 Jul 2025 [h5_gev_crusoe.txt].)
- GE also cites aviation-style modular maintenance: components are exchanged and repaired off-site. D_products records the LM-family pattern: hot section at 25,000 h, overhaul at 50,000 h, lease-engine change-out in 24–48 h. Some configurations offer online fuel transfer between gas and diesel without shutdown. **[OEM/VENDOR]** (GE Vernova, ©2026; D_products §LM6000.)
- AOGR: aeros are lighter, more power-dense and more efficient than industrial turbines in simple cycle, and reach full load in minutes. The trade-offs: tighter tolerances, more sensitive to fuel quality (they need better fuel-gas conditioning) and shorter major-overhaul intervals than industrial turbines. Mobile trailer packages are common for bridge and emergency use, but larger aeros are widely used as permanent prime power. (AOGR, 2026.)
- Industrial small turbines (e.g. Solar Titan family) are described as rugged and fuel-tolerant, with heavier construction; 5–10 minutes from cold start to full power; 32–38% simple-cycle efficiency for industrial frames. (AOGR, 2026.) Specific Solar data are in H1 §2.

### 6.2 Mobile turbines (TM2500 and peers)

- **Why mobile:** trailer-mounted, factory-built, can be moved to the next site when the grid arrives. ProEnergy advertises TM2500 starts "less than 10 minutes" and deployment for urgent needs in "30 days or less". **[OEM/VENDOR] [INDEX ONLY]** APR's TM2500 GEN8 brochure claims up to 35 MW and full capacity in under 10 minutes (H1 §3.4).
- **Fermi America** signed a long-term capital lease with Mobile Power Solutions for **seven GE TM2500s, 157.5 MW nameplate** (22.5 MW each), delivery Q4 2025, operation early 2026, part of its initial 500 MW at "Project Matador" in Texas.
  (Modern Power Systems, "Fermi America leases GE turbines for Texas HyperGrid project", https://www.modernpowersystems.com/news/fermi-america-leases-ge-turbines-for-texas-hypergrid-project/, 3 Nov 2025 [powertech_fermi.txt].)
- **Oracle Project Jupiter (New Mexico)** first filed (17 Nov 2025) for **34 GE TM2500 and 20 Mitsubishi FT8 units** (54 turbines, about 1,677 MW) for its West microgrid, sized as a "synthetic minor" just under the 250 t/yr major-source line. After 7,155 public comments it withdrew on 27 Apr 2026 and switched to Bloom fuel cells. See §9. **[ANALYST]** (SemiAnalysis, 10 Sep 2026.)
- Rental fleets (20 TM2500 + 10 FT8 MobilePacs, ~850 MW) and rental terms of 2–5 years are covered in H2 §4 and §6.
- **Water note:** some mobile aeros use water or steam injection for NOx (SemiAnalysis names the FT8 MobilePac), which creates a continuing water demand; DLE avoids it. **[ANALYST]**

### 6.3 Reciprocating engines

- **Efficiency:** high-speed engines 40–48% simple cycle (AOGR, 2026); H1 gives 45–50% for large medium-speed gas engines (Wärtsilä 34SG/50SG, Jenbacher J920).
- **Start:** Caterpillar G3516 Fast Response "can ramp from zero to full load in approximately seven seconds" (POWER, 2 Mar 2026; TechRepublic, 3 Mar 2026). mtu 20V4000 L64 (60 Hz) "full output of 2.8 MW in 45 seconds". Jenbacher J920 FleXtra full load "within two minutes". Wärtsilä 31SG full output in 2.5 minutes. **[OEM claims reported by trade press]**
  (POWER, "Engine Power Plants Surge as Data Centers Drive Unprecedented Demand", https://www.powermag.com/engine-power-plants-surge-as-data-centers-drive-unprecedented-demand/, 2 Mar 2026 [powermag_engines_surge.txt]; TechRepublic, D. Robb, "Inside the Gas Engine Strategy Powering AI's Next Wave", https://www.techrepublic.com/article/news-inside-the-race-to-power-ai-data-centers/, 3 Mar 2026 [techrepublic_engines.txt].)
- **Heat tolerance:** INNIO claims its VoltaGrid packs keep "full power and efficiency even at ambient temperatures up to 122F (50C)". **[OEM/VENDOR]** (POWER, 2 Mar 2026.) Engines can be specified with upgraded turbochargers and aftercoolers for high-ambient, high-altitude sites, but this must be ordered and paid for. (AOGR, 2026.)
- **Lead time:** AOGR says high-speed engines typically take "two to three years, or longer for medium-speed", still well inside turbine queues. TechRepublic says many developers order engines with lead times from "a month to a year or more". **Conflict:** these are different products and dates. SemiAnalysis says turbine first slots are "now past 2030" and orders have shifted "drastically" toward recips. **[ANALYST]**
- **Supply build-out:** Caterpillar lifting large recip output to nearly 3x 2024 levels; INNIO from ~3.5 GW/yr (2025) to ~10 GW/yr by 2030 (SemiAnalysis, 10 Sep 2026). Wärtsilä investing EUR 140 million for +35% Vaasa capacity, online Q1 2028 (POWER, 2 Mar 2026; Wärtsilä investor call, 12 Feb 2026).
- **Unit sizes in use:** from 0.5 MW (ERock gensets on a 21.9-litre V12) to about 20 MW (Wärtsilä 18V50SG, "more than 18 MW"). SemiAnalysis counted **22 manufacturers** with multi-hundred-MW off-grid data-center orders, up from 12 a year earlier. **[ANALYST]**

### 6.4 Fuel cells (for context)

- Bloom solid-oxide fuel cells take most fuel-cell orders (3.8 GW tracked vs 0.03 GW for FuelCell Energy). They are mainly chosen to ease air permitting (far less NOx). Examples: Nebius replaced combustion plans with 328 MW of Bloom; AEP Ohio's 72.9 MW Bloom at an AWS site; Oracle Jupiter's redesign. **[ANALYST]** (SemiAnalysis.) AOGR: fuel cells commonly cost "roughly double the installed capital cost per kilowatt" of engine capacity. (AOGR, 2026.) Not a product on the sourcing list, but a competitor for the same buyer.

---

## 7. Recip engines vs gas turbines: comparison table

Values are typical ranges from the cited sources. Most comparative sources are vendors; flagged in the right column.

| Factor | Reciprocating gas engines | Aeroderivative / small industrial turbines | Sources and flags |
|---|---|---|---|
| Unit size | 0.5–20 MW (high-speed 1–4.5 MW; medium-speed 10–20 MW) | Aero 22–60 MW; small industrial 5–40 MW | §6; H1 |
| Simple-cycle efficiency | 40–48% (high-speed); ~45–50% (medium-speed) | Industrial 32–38%; aero ~37–41% | AOGR 2026; H1; GE |
| Part load | Holds efficiency well; plant can shut units and run the rest near full load | Output and heat rate fall more steeply below ~50–70% load; DLE emissions compliance only above ~50% (35% with upgrades) | AOGR (vendor-adjacent); SemiAnalysis [ANALYST]; D_products |
| Start to full load | 7 s (Cat G3516 Fast Response) to 2–5 min (large medium-speed) | LM2500XPRESS 5 min; TM2500 <10 min; industrial 5–10 min | POWER 2026; GE; AOGR; H1 |
| Load steps (island) | Fast response, but high-BMEP lean-burn engines take smaller ISO 8528-5 steps; often paired with BESS | Must manage rotor thermal stress and surge margin; torsional interaction with AI swings; usually paired with BESS | Kohler; AOGR; GE; SemiAnalysis |
| Heat / altitude derate | Small up to a design limit; can be avoided with high-ambient turbo/aftercooler options | Roughly −7% power per +10 °C and −1.1% per +100 m; up to −40% at 2,700 ft on a 115 °F day | A_fundamentals; AOGR |
| Maintenance | Many units, frequent service; e.g. Cat top-end at 20,000 h and major at 80,000 h; Jenbacher majors at 60,000–80,000 h; Bergen B36:45 up to 60,000 h | Fewer units; LM-family hot section 25,000 h, overhaul 50,000 h; lease-engine swap in 24–48 h; major inspections take weeks | SemiAnalysis; H1; D_products; AOGR |
| Availability approach | Spread reserve over many units; Wärtsilä claims 20–30% thermal redundancy | Spare must be a whole big unit; CCGT needs 85–95% oversizing (Wärtsilä) | Wärtsilä [OEM]; AOGR |
| Footprint | Wärtsilä claims ~72,700 m² for a 400 MW engine plant vs ~187,700 m² for CCGT | GE claims aeros give much higher power density per unit and fewer foundations | Both [OEM/VENDOR]; direct conflict |
| Capex / O&M | Lowest installed capex, higher O&M per MWh | Higher capex per kW for small units; lower O&M per MW | AOGR (vendor-adjacent) |
| Emissions | Higher methane slip (unburned methane) from spark-ignited engines; NOx needs SCR | Lower methane slip; NOx needs DLE + SCR for permits (2 ppm at xAI Memphis) | GE [OEM]; Memphis Chamber |
| Water | Closed-loop radiators, very low process water | DLE: low; water-injected units and inlet chilling use water; CCGT high | Wärtsilä; SemiAnalysis |
| Lifecycle cost | Wärtsilä claims medium-speed LCOE 15–30% below turbines (EUR 110,000–340,000 per MW per year) | GE claims ~42% lower GHG (GWP20) for aeros vs high-speed engines at a 500 MW, 90% capacity-factor site | Both [OEM/VENDOR]. GE's "42%" figure was in search summaries; the % was in page graphics not captured [INDEX ONLY] |

**Notes on conflicts.**
- Footprint and land use: Wärtsilä says some turbine configurations need "two and a half times more land" once redundancy and storage are counted; GE says turbines save land. Both are OEMs. Teach the logic (unit density vs redundancy overhead), not a winner.
- Emissions: GE's methane-slip case is real physics but uses a 20-year warming potential (GWP20), which magnifies methane. Wärtsilä reports carbon usage effectiveness of 0.42–0.67 kg CO₂/kWh across all technologies, lowest for medium-speed engines and CCGT. (Wärtsilä study.)
- Thunder Said Energy concluded no single gas technology is best **[INDEX ONLY]**; the existing download was blocked by a security page.

---

## 8. Example projects 2024–2026 (equipment named)

Status is as last reported. Figures in different reports often disagree; flagged.

### xAI Colossus 1 (Memphis, Tennessee)
- Early 2025: SELC aerial footage showed **35 gas turbines**, not the 15 first reported; thermal imagery showed heat plumes from 33. SELC estimated 1,200–2,000 t/yr of NOx. xAI's consultant argued the units needed no permit if used "temporarily" for under 365 days. In May 2025 the Memphis Chamber said half would be removed because an MLGW substation now supplied **150 MW of grid power**, plus **150 MW of Tesla batteries**; the rest would stay until a second substation was done.
  (The Register, "Elon Musk's xAI to pull about half of its smog-belching turbines powering Colossus", https://www.theregister.com/2025/05/08/xai_turbines_colossus/, 8 May 2025 [h5_register_xai_pull.txt].)
- July 2025: Shelby County Health Department approved **15 permanent turbines** as "secondary emergency backup" behind the battery system, with SCR limiting NOx to **2 ppm**. **[advocacy: chamber of commerce press release]**
  (Greater Memphis Chamber, press release, https://memphischamber.com/blog/press-release/greater-memphis-chamber-commends-shelby-county-health-departments-approval-of-xais-environmentally-advanced-backup-power-system/, 2 Jul 2025 [h5_memphischamber_xai.txt].)
- Model: Solar **SMT-130** (about 16 MW each). One report says the 15-unit permit covers up to 247 MW **[INDEX ONLY]**. Tom's Hardware (citing SemiAnalysis and legal disclosures) lists **12 SMT-130** at Colossus 1. **Conflict:** 12 vs 15 vs 35 depending on date and on permanent vs temporary units.
  (Tom's Hardware, L. James, "xAI's new gas turbine facility gets halfway to Elon Musk's 1-gigawatt 'AI factory' goal", https://tomshardware.com/tech-industry/xai-pushes-power-strategy-towards-1gw-ai-factory, 18 Sep 2025 [h5_tomshw_xai_1gw.txt].)
- The SELC appeal of the Shelby permit was heard 15 Dec 2025 **[INDEX ONLY]**; outcome not found.

### xAI Colossus 2 (Memphis, with plant in Southaven, Mississippi)
- Sep 2025: **7 Solar Titan 350** units (each "more than 35 MW") at Southaven; xAI total ~460 MW installed or under construction across both sites. (Tom's Hardware, 18 Sep 2025.)
- The plant sits just across the state line on a former Duke Energy site bought July 2025, moving the air permit to Mississippi. Mississippi let trailer-mounted turbines run up to 12 months as "temporary-mobile" with no air permit. (SemiAnalysis, 10 Sep 2026.)
- 10 Mar 2026: the Mississippi Environmental Quality Permit Board unanimously approved **41 permanent turbines** for xAI affiliate MZX Tech, to replace **27 unpermitted** temporary units, with emission controls and modelling required. SemiAnalysis calls it a "1.2 GW plant".
  (Mississippi Free Press, I. Ireland, "Mississippi Permit Board Grants xAI's Request for 41 Southaven Gas Turbines...", https://www.mississippifreepress.org/mississippi-permit-board-grants-xais-request-for-41-southaven-gas-turbines-to-power-memphis-data-center/, 10 Mar 2026 [h5_mfp_xai41.txt].)
- Appeal filed 9 Apr 2026 by NAACP, Young Gifted & Green and Safe and Sound Coalition (SELC press release) **[INDEX ONLY]**. Mississippi Today (31 Jul 2026) reported **69 turbines** at the site with no air permit **[INDEX ONLY]**; page blocked.
- Battery: Canary Media counted **720 Tesla Megapacks** (≈2.8 GWh; 720–1,400 MW depending on model) in July 2026 imagery. A company executive cited 3.3 GWh; the MLGW CEO said "2,000 MW of batteries". **Conflicting figures.**
  (Canary Media, "xAI has quietly built a massive battery at its Memphis data center hub", https://www.canarymedia.com/articles/batteries/xai-massive-battery-memphis-data-center, 11 Sep 2026 [h5_canary_xai_battery.txt].)

### OpenAI / Oracle / Crusoe Stargate, Abilene, Texas
- Crusoe ordered 10 **LM2500XPRESS** in Dec 2024 and 19 more in 2025: **29 units, "nearly 1 gigawatt"**. (GE Vernova, 24 Jul 2025.) Per-unit figures conflict: 34 MW (Tom's Hardware) vs ~35 MW (GE); total 986 MW vs 1.015 GW (DCD, index only).
- In July 2025 the site had permits for only 10 turbines. The units have SCR. (Tom's Hardware, J. Morales, "OpenAI follows Elon Musk's lead — gas turbines to be deployed at its first Stargate site", https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-follows-elon-musks-lead-gas-turbines-to-be-deployed-at-its-first-stargate-site-for-additional-power, 25 Jul 2025 [h5_tomshw_stargate.txt].)
- Permit documents mention an initial 360 MW from five LM2500XPRESS plus Solar Titan 350s; reports describe the site as grid-powered with on-site gas mainly as backup **[INDEX ONLY]** (Cleanview, "Stargate Abilene", https://cleanview.co/reports/behind-the-meter-data-centers/full-report/stargate-abilene, accessed Nov 2026).
- Crusoe filed for its own 16-inch gas line to the Duroc power plant at Abilene. (SemiAnalysis.) Crusoe also ordered 13 ProEnergy PE6000 (650 MW), Apr 2026 (H2 §6).

### OpenAI / Oracle, Shackelford County, Texas
- Off-grid 1.4 GW (IT) campus using "over five hundred **4.25 MW Jenbacher J624** engines". **[ANALYST]** (SemiAnalysis, 10 Sep 2026.)

### Oracle / VoltaGrid, Texas (multiple sites)
- 2,300 MW of modular gas generation, announced 15 Oct 2025, with **INNIO Jenbacher** engines and ABB automation; firm gas from Energy Transfer. INNIO: **92 power packs of 25 MW** each, its largest-ever order. Behind-the-meter vs grid-export not disclosed. VoltaGrid also has a deal for 1 GW+ BTM across Vantage campuses (Feb 2025). (POWER, 15 Oct 2025; POWER, 2 Mar 2026.) Search summaries do not confirm which Jenbacher model; do not say "J620" on screen.

### Oracle Project Jupiter, Doña Ana County, New Mexico
- Turbines (34 TM2500 + 20 FT8 for one microgrid) replaced by Bloom fuel cells after permitting trouble; pipeline ("Green Chile", Transwestern) missed its 15 Aug 2026 in-service date and refiled for 1 Feb 2027; the NM Supreme Court stayed the air-permit proceeding on 23 Aug 2026. **[ANALYST]** (SemiAnalysis, 10 Sep 2026.)

### Meta, New Albany, Ohio (Williams "Socrates")
- Two 200 MW plants (Socrates North and South, ~20 acres each), **400 MW committed**, built and operated by Williams subsidiary Will-Power for Meta; target in service Q3–Q4 2026. Williams describes "high efficiency natural gas turbine and engine technology".
  (Williams, "Socrates North and South Power Solution" fact sheet, https://www.williams.com/wp-content/uploads/sites/8/2025/08/1355-Socrates-North-Fact-Sheet_v6.pdf, Aug 2025 [h5_williams_socrates_north.txt]; Williams project page, https://www.williams.com/expansion-project/socrates-power-solution-facilities/ [h5_williams_socrates.txt].)
- Cleanview lists per plant **3 Solar Titan 250 (67 MW) + 9 PGM 130 (140 MW)** and says neither plant connects to the grid **[INDEX ONLY]**. Ohio Power Siting Board approved Socrates South 9 Jun 2025 **[INDEX ONLY]**. **Conflict:** Williams says "turbine and engine"; Cleanview lists only Solar turbines.

### American Intelligence & Power "Monarch", West Virginia
- Caterpillar to supply **2 GW of G3516 Fast Response** gas gensets with BESS and SCR; deliveries from 2026, 2 GW by 2027, up to 6 GW more over time on a 2,380-acre site. Announced late Jan 2026. (TechRepublic, 3 Mar 2026; POWER, 2 Mar 2026.)

### Joule Capital, Millard County, Utah
- Caterpillar and dealer Wheeler to supply **4 GW** based on **G3520K** gensets with combined cooling, heat and power, plus **1.1 GWh grid-forming BESS**; 4,000-acre campus; first capacity targeted 2026. No unit count or contract value disclosed.
  (Microgrid Knowledge, "Caterpillar Providing 4 GW of CHP Power for Utah AI Data Center", https://www.microgridknowledge.com/data-center-microgrids/news/55308489/cat-commits-to-providing-4-gw-of-chp-power-for-utah-ai-data-center, 7 Aug 2025 [h5_mgk_cat_joule.txt]; Data Center Frontier, 2 Sep 2025 [h5_dcf_cat_joule.txt].)

### Other named orders
- **Liberty Energy:** 45 Bergen B36:45V20 AG1 gensets, 11.2 MWe each, >500 MW (H1 §Bergen, May 2026). Liberty/PowerBridge 2 GW West Texas campus, >300 MW first phase Q4 2027. (SemiAnalysis.)
- **Wärtsilä:** 24 × 50SG (429 MW) for a US investor-owned utility plant serving a data center; ~800 MW of data-center orders in 2025. 18V50SG plant of almost 300 MW planned for an Ohio data center. (POWER, 2 Mar 2026; Wärtsilä, "Highlights from the data centre theme call", https://www.wartsila.com/investors/blog/post/highlights-from-the-data-centre-theme-call, 12 Feb 2026 [wartsila_dc_call.txt]; TechRepublic, 3 Mar 2026.)
- **Google:** 930 MW of off-grid aeroderivatives at an Armstrong County campus; 900 MW of Bloom fuel cells in Wyoming paired with >1 GW of Mitsubishi J-class turbines. **[ANALYST]** (SemiAnalysis.)
- **Anthropic and Meta:** 300–500 MW deals each with ERock (0.5 MW gensets). **[ANALYST]** (SemiAnalysis.)
- **Microsoft:** over 5 GW of BTM nameplate signed in 2026 to date, including 2.7 GW with "Joulent & Chevron". **[ANALYST]** (SemiAnalysis.)
- **Stella Power:** Solar PGM130 fleet, "over 16 MW" each, ~90 s to full load claim (H1 §2, Aug 2026).

**Teaching point.** The same few models recur: Solar SMT-130/PGM130/Titan 250/350, GE LM2500XPRESS/TM2500, Mitsubishi FT8, ProEnergy PE6000, Cat G3516/G3520, Jenbacher J624/J920, Wärtsilä 50SG, Bergen B36:45. Several are on the learner's sourcing list.

---

## 9. Permitting issues

**Plain explanation.** In the US, any plant that burns gas needs an air permit from the state or county. The size of the plant's *potential* emissions decides how hard that permit is. Speed-driven projects try to stay under the thresholds, use "temporary" or "mobile" exemptions, or switch to lower-emission technology.

- **Federal thresholds (summary by SemiAnalysis, citing 40 CFR 52.21, 51.165, 70.2 and the Clean Air Act):**
  - Potential to emit (PTE) above **250 t/yr** of any pollutant: full major-source review (PSD) for simple-cycle plants. Combined-cycle plants count as "steam electric" and face **100 t/yr**. PSD requires best available control technology (BACT), modelling, usually a year of monitoring data, and ≥30 days public comment; the Act requires a decision within a year of a complete application.
  - PTE above **100 t/yr**: also a Title V operating permit (5-year term).
  - In ozone non-attainment areas the line drops to 100, 50, 25 or 10 t/yr of NOx/VOC, with offsets at 1.1–1.5 to 1. Dallas and Houston are at 25 t; Chicago, Salt Lake City and Las Vegas 50 t; Northern Virginia and Phoenix 100 t.
  - **Synthetic minor:** a plant accepts enforceable hour or fuel caps to stay below the line. Changing the cap later triggers full review "as if the plant were new".
  - Illustrative: at 0.10 g/kWh controlled NOx, 250 MW running 8,760 h emits ~241 short tons/yr; the 250 t line is reached at ~259 MW. **[ANALYST]**
  (SemiAnalysis, 10 Sep 2026.) C_permits_case_studies.md covers the California and New Mexico processes and NSPS KKKK.
- **Federal turbine rule:** SemiAnalysis says EPA's January 2026 turbine rule sets a **5 ppm NOx floor** for new large base-load turbines, so SCR "from day one", and confirms any turbine ≥10 MMBtu/h falls under a federal emission standard. **[ANALYST]** Law-firm summaries say the rule removes turbines from the "stationary" definition only if they qualify as nonroad engines *and* are certified to future EPA nonroad standards, which do not yet exist; SELC says EPA confirmed large turbines require permits. **[INDEX ONLY]** **Conflict in interpretation:** some outlets call it a loophole closed, others permitting relief. Check the Federal Register before teaching specifics.
  (Clark Hill, "EPA turbine rules, air permitting and data centers", https://clarkhill.com/news-events/news/epa-turbine-rules-air-permitting-data-centers/, 2026; SELC, press release, https://selc.org/press-release/epa-confirms-that-large-methane-gas-turbines-require-permits/, 15 Jan 2026. Both blocked; summaries only.)
- **Acid Rain Program:** EPA guidance (July 2026) says the Acid Rain Program does not apply to "islanded" plants that neither sell electricity nor report to DOE; connecting later may bring a plant under it.
  (US EPA, "EPA Issues Permitting Guidance to Further President Trump's Agenda Promoting Data Centers...", https://www.epa.gov/newsreleases/epa-issues-permitting-guidance-further-president-trumps-agenda-promoting-data-centers, 27 Jul 2026 [h5_epa_dc_permit_pr.txt].)
- EPA guidance also allows non-emergency use of reciprocating engines for data-center power, subject to the existing 100-hour annual limit for non-emergency operation. **[INDEX ONLY]** (Columbia Sabin Center summary, 2026.)
- **Case lessons:**
  - xAI Memphis: unpermitted "temporary" turbines brought legal action and a permit appeal (§8).
  - xAI Southaven: Mississippi treated trailer-mounted turbines as "temporary-mobile"; that decision is challenged in federal court. (MFP; SemiAnalysis.)
  - Oracle Jupiter: New Mexico ruled caps set 1.1 t below the 250 t line were not "practically enforceable"; the developer moved to 245 t, then withdrew after 7,155 comments and switched to fuel cells (~37 t/yr NOx, ~92% lower). (SemiAnalysis.)
  - A 560 MW Bloom plant in Texas went from application (19 Dec 2025) to authorization (14 Jan 2026) on a $900 standard-permit fee. SemiAnalysis warns "permitted" does not prove tenant, finance, equipment or gas. **[ANALYST]**
- **Community issues:** noise (Wärtsilä cites 45–60 dBA limits at nearby homes; its 214 MW Texas engine plant models 40–45 dBA beyond the boundary **[OEM]**); water; local air quality (Southaven residents' complaints of droning noise, MFP).
- SemiAnalysis: an air permit "can take a year or more even in the fastest states". **[ANALYST]**

**Teaching point for a trader.** A unit without SCR or DLE may be hard to permit for long-term data-center use. Ask what emissions the buyer's permit assumes (ppm NOx, start-up limits) before quoting a package.

---

## 10. Typical plant sizes

- Wärtsilä sees "high demand for new, off-grid data centre power in the 50-400 MW size range", with larger projects built in phases. **[OEM/VENDOR]** (Wärtsilä, "Highlights from the data centre theme call", https://www.wartsila.com/investors/blog/post/highlights-from-the-data-centre-theme-call, 12 Feb 2026.)
- Named examples cluster at **100–500 MW per phase** (Socrates 2×200 MW; xAI ~460 MW in 2025; Wärtsilä 429 MW; Liberty >500 MW) and **1–4+ GW per campus** (Stargate ~1 GW of aeros; VoltaGrid 2.3 GW; Monarch 2 GW; Joule 4 GW; xAI Southaven ~1.2 GW).
- Tom's Hardware (Sep 2025) said Microsoft and Amazon were then "experimenting with 100-200MW on-site projects". (Tom's Hardware, 18 Sep 2025.)
- Wärtsilä's modelled AI data centers: 400 MW in Texas, with other sizes for the UK and Australia. (Wärtsilä study, 2026.)
- Smaller on-site deals also exist: 32 × 420 kW gensets for a Kentucky data center (TechRepublic, 3 Mar 2026).

---

## 11. Fuel supply: pipeline gas, CNG and LNG

**Plain explanation.** Gas must arrive at the plant fence in the right amount, at the right pressure, every hour. Large plants need a pipeline with a *firm* transport contract. Trucked compressed gas (CNG) or liquefied gas (LNG), known as a "virtual pipeline", can start a small plant or cover a gap, but trucks cannot feed a gigawatt.

- **Firm vs interruptible:** a firm contract has a maximum daily quantity, defined receipt and delivery points and, where agreed, minimum delivery pressure; interruptible service can be curtailed when the pipe is tight. "A line on the map is therefore weak." Fuel systems need redundancy too: independent feeds, redundant internal piping, stored LNG or dual fuel, and redundant boost compression. Gas quality changes (methane number, heating value, Wobbe index) can force derating. **[ANALYST]** (SemiAnalysis, 10 Sep 2026.)
- **Sizing rule from a real contract:** Energy Transfer contracted **150 MMcf/d** to the Nexus Hubbard campus, "enough to run about 750 MW" of the engines ordered, i.e. about **0.2 MMcf/d per MW**. The campus's air permit covers 5,230 MW, about seven times the contracted gas. **[ANALYST]** (SemiAnalysis.)
- **Pipeline timelines:** Texas private laterals need only Railroad Commission approval (plus water-crossing permits), but have no condemnation power. One developer budgets $120 million for a 31-mile extension. In Louisiana, ETC Tiger's 13.2-mile, 36-inch Franklin Farms lateral (1 Bcf/d) for Entergy's plants serving Meta Hyperion takes 19 months from federal filing (Jul 2026) to service (Feb 2028). Oracle Jupiter's pipeline slipped about six months. **[ANALYST]** (SemiAnalysis.)
- Williams is building a pipeline to supply Meta's on-site plant at Eagle Mountain, Utah; Energy Transfer agreed firm intrastate transport to a central Texas BTM campus. **[INDEX ONLY]** (S&P Global, 27 May 2026.) Oracle/VoltaGrid is "backed by firm fuel from Energy Transfer's 140,000-mile pipeline and storage network". (POWER, 15 Oct 2025.)
- **Virtual pipelines:** SemiAnalysis notes energy-as-a-service firms "trucking compressed natural gas to site as 'virtual pipelines' while permanent power plants and actual pipelines are permitted, built, and commissioned". **[ANALYST]** Kinder Morgan says each of its Midwest LNG plants makes up to 125,000 gallons a day and can load 48 trucks a day. **[OEM/VENDOR]**
  (Kinder Morgan, "Reliability, Cost Stability, and Flexibility: LNG at Scale", https://www.kindermorgan.com/ETV/KM-RNG/Resources/Insights/Reliability-Cost-Stability-and-Flexibility-LNG-at-Scale, 2026 [h5_km_lng_scale.txt].)
- One CNG trailer (Quantum VPLite 45/40') holds about **471,000 scf**. (Fleet Maintenance, product listing, https://www.fleetmaintenance.com/equipment/trailers-towing-and-specialty/product/21096544/quantum-fuel-systems-technologies-worldwide-vplite-45-40-trailer, 12 Sep 2019 [h5_quantum_vplite.txt]. **[PRE-2020]**)
- **[CALC] Why trucks only suit small or short-term plants:** using the 0.2 MMcf/d per MW rule above, a 100 MW plant needs about 20 MMcf (20 million scf) per day. That is about **42 CNG trailer loads a day** (20,000,000 ÷ 471,000), around the clock. A 1 GW campus would need over 400 a day. Label as illustrative.
- On-site LNG storage can act as a buffer ("hydraulic decoupler") so the pipeline takes a steady flow while generators ramp. **[INDEX ONLY]** (DCD product news on CPC "Energy Air Gap", 2026.)
- GE notes some aero configurations can switch online between gas and diesel; aero fuel systems need tighter gas conditioning than industrial turbines (AOGR). Diesel backup storage is the usual fallback.

---

## 12. Battery hybrids

- **Roles:** absorb fast AI load swings, provide spinning-reserve-like cover when a unit trips, ride-through, and black-start support. (SemiAnalysis; Wärtsilä; GE.)
- **Sizes seen:**
  - xAI Colossus 1: 150 MW of Megapacks with 150 MW of grid supply (The Register, May 2025).
  - xAI Colossus 2: 720 Megapacks counted (≈2.8 GWh), company claims 3.3 GWh (Canary Media, Sep 2026).
  - Joule Utah: 1.1 GWh grid-forming BESS for a 4 GW campus (Microgrid Knowledge, Aug 2025).
  - Monarch WV: BESS paired with 2 GW of G3516s (TechRepublic, Mar 2026).
  - Liberty Energy: battery power averages 50% of gas capacity across its data-center clients (SemiAnalysis quoting the CFO, Jul 2026).
- **Engine vendors argue engines need less storage:** Wärtsilä says fast start and ramp "reduces energy storage requirements"; VoltaGrid claims "zero reliance on battery storage". **[OEM/VENDOR]**
- **Alternatives:** flywheels and synchronous condensers compete with batteries for stability duty ("BESS vs Flywheels / SynCons"). **[ANALYST]** (SemiAnalysis.)
- **Solar + battery island example:** Crusoe and Redwood Materials' microgrid in Sparks, Nevada, 12 MW of solar and 63 MWh of second-life EV batteries, grid as backup; Crusoe reported 99.2% availability over seven months (24 Mar 2026 release, quoted by SemiAnalysis). Small scale; shows why gas still dominates for large loads.

---

## 13. Key takeaways for a trader

1. **Ask which job the unit will do: backup, bridge or prime.** Bridge buyers want speed and mobility (TM2500, trailer-mounted SMT-130/Titan, PE6000). Prime buyers want efficiency, reliability and permits that last decades.
2. **Speed sells.** Turbine first slots are past 2030 per SemiAnalysis; a unit that can deliver and be permitted this year is worth a premium (H2). Engines took share because of shorter lead times.
3. **Emissions kit is part of the product.** Data-center permits have demanded SCR and DLE (2 ppm NOx at xAI Memphis; 5 ppm floor for new large turbines per SemiAnalysis's reading of the 2026 EPA rule). A unit without SCR/DLE has a smaller market for long-term use.
4. **Island duty is harder than grid duty.** Buyers will ask about block-load response, torsional behaviour under AI swings, DLE turndown (~50%), black start and fault current. Expect a battery or flywheel in the package.
5. **Redundancy changes the count.** An islanded site needs spares on site. Large units mean large spares; small units mean many units to maintain. Both camps' numbers come from OEMs, so check claims.
6. **Site conditions change the rating.** Turbines lose about 7% output per +10 °C and about 1.1% per +100 m; Texas summer and Utah/New Mexico altitude matter. Quote site-rated output, not ISO.
7. **Gas supply is a deal-breaker.** Check for a firm transport contract, delivery pressure and a backup fuel plan. About 0.2 MMcf/d per MW is a usable rule; trucks only bridge small plants.
8. **Read announcements critically.** Orders, permits and operating plants differ. Project Jupiter's turbines were dropped; a permit can be obtained before tenants or gas exist.
9. **Watch the secondary market.** Failed projects release turbines and slots; SemiAnalysis cites one slot assignment at 16% above fixed price (46% all-in). Bridge fleets will return to the market when grid connections arrive.
10. **Mind the model names.** Repeated data-center models include several on the priority list (TM2500, LM2500XPRESS, Solar Titan 250/350, Wärtsilä 50SG/34SG, Bergen). Know where each fits.

---

## 14. Gaps and uncertainties

- **Primary NERC white paper** (*Characteristics and Risks of Emerging Large Loads*, Jul 2025) not downloaded; facts come from NERC's Level 2 alert and FERC presentation.
- **EPA January 2026 turbine rule** text not read; law-firm and SELC pages were blocked. Interpretations conflict.
- **No neutral, quantified engine-vs-turbine study.** All comparative numbers (land, LCOE, GHG, redundancy) come from Wärtsilä, GE or vendor-adjacent authors.
- **No public "N+2" rule** for islanded turbine plants.
- **Cleanview project pages** (equipment lists for Socrates, Colossus, Stargate) render by script; only search summaries were seen.
- **Turbine counts at xAI sites** vary by date and source (12, 15, 27, 35, 41, 69). Use only with date and source.
- **Rental rates, PPA prices and $/kW for BTM plants** remain unpublished apart from analyst estimates (~$5B per GW of IT capacity, SemiAnalysis).
- **Start-time and load-step data for Solar SMT-130/PGM130 and Titan 350** in data-center service: only Stella's "~90 s" marketing claim (H1).
- SemiAnalysis is a paid-research teaser; its numbers are analyst estimates. It is the main source for several sections (permitting thresholds, fuel sizing, Jupiter, Shackelford). Cross-check where possible.
- Pre-2020 sources used: Cummins ratings FAQ (Oct 2019), Quantum CNG trailer listing (Sep 2019).
