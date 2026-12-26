# Briefing — Data Sources for Hamilton's Flood Risk Questions

> **Background document, August 2026.** CARE is no longer a case competition. For the current projects, start with the [README](./README.md).

**For:** Office of Climate Change Initiatives (OCCI), City of Hamilton — copied to CityLAB Hamilton
**From:** CARE (Community Actuarial Real-World Experience) — McMaster SCEC and Actuarial Notes
**Date:** 11 August 2026
**Follow-up to:** the 10 August 2026 meeting ([notes](./Meeting%202026-08-10%20-%20City%20of%20Hamilton%20(OCCI%20and%20CityLAB).md))
**Companion to:** Challenge Proposal V2 · [Data Sources](./Data%20Sources.md) (the full technical catalogue) · [Case Study Instructions](./Case%20Study%20Instructions.md)

---

## 0. The short version

The V2 proposal asks three questions — **fair pricing**, **coverage gaps**, and **the value of mitigation subsidies**. All three run on one chain of data:

> **hazard** (how deep, how often) × **exposure** (what is there, what it is worth) × **vulnerability** (how damage relates to depth) → **loss** → **premium**, **gap**, or **benefit-cost ratio**

Six things follow from that, and they are the substance of this briefing:

1. **You are not the bottleneck for the physics.** Federal LiDAR, ECCC rainfall and IDF curves, conservation authority floodplain mapping, StatCan footprints and census data, and the national Canadian flood vulnerability functions are all free and open. They carry roughly 80–90% of a neighbourhood-level loss model.

2. **V2 moved the binding constraint from hazard data to City data.** The earlier framing was physics-first, and its hardest input was flood depth. V2's centre of gravity is policy — two of its three questions (gaps, subsidies) turn on **program, claims and service-request data that only the City holds**, and for which no free substitute exists at any price.

3. **The single most valuable thing the City holds is not a flood map.** It is the combination of **drainage model outputs**, **3P and Rain Ready uptake records**, and **basement-flooding service requests**. Together those three let a modelled loss be *validated* rather than merely asserted, and let the 3P program be evaluated as a near-natural experiment.

4. **The most underrated thing the City holds is the impervious-area dataset** built for the stormwater fee. Property-level impervious area across the whole city is simultaneously a runoff driver, an exposure proxy, and the join key for any mitigation-credit analysis. Nothing free comes close, and it already exists.

5. **None of this requires personal information.** Everything in this briefing works at neighbourhood or dissemination-area aggregation. We are not asking for address-level claims, service requests, or assessment records.

6. **What is genuinely missing — for the City as much as for us —** is multi-return-period *pluvial* depth, insurance take-up by neighbourhood, and a reliable count of occupied below-grade dwelling units. Sections 5 and 7 set out what to do about each.

The asks at the end (§11) are three named contacts and two release decisions. Everything else can proceed in parallel.

---

## 1. What changed in V2, and why it changes the data conversation

| Earlier framing (three parts) | V2 framing (three questions) | What that does to the data |
|---|---|---|
| Part 1 — Topology and physics of flooding | *(now an input, not a deliverable)* | Hazard modelling is upstream plumbing. Free federal and conservation authority data suffices to get started. |
| Part 2 — Damage to buildings and infrastructure | *(now an input)* | Canadian national vulnerability functions are free and are the defensible default. |
| Part 3 — Financial impact and insurance | **Q1 — Flood insurance pricing** | Still the classic actuarial chain; still mostly derivable from open data. |
| — | **Q2 — Coverage needs and gaps** | **New.** Needs social vulnerability *and* insurance take-up. Take-up is the single weakest data area in the whole project. |
| — | **Q3 — Subsidies for flood risk mitigation (3P)** | **New.** Needs program uptake, install type, and observed outcomes. **The City holds essentially all of it.** |

Two of the three V2 questions are now questions about **City programs**, not about rivers. That is a better fit to the Climate Change Impact Adaptation Plan (§9), and it also means the City's data is no longer a nice-to-have upgrade — for Q2 and Q3 it is the subject matter.

The upside: Q3 in particular is answerable *now*, at high quality, from data the City already collects for administrative reasons. It does not wait on hydraulic modelling.

---

## 2. One chain, six modules — so nothing gets requested twice

Every number any of the three questions produces comes out of the same six-module chain. Requests are organised by module rather than by question so that a single dataset released once serves all three.

| Module | The question it answers | Where Hamilton stands |
|---|---|---|
| **Geography** | What polygons do we report against? | Solved. Neighbourhood boundaries + census DA/CT, both open. |
| **Hazard** | How deep does water get, how often? | **Riverine:** conservation authority mapping, workable. **Pluvial:** City drainage models or a documented proxy. *This is the gap.* |
| **Exposure** | What is there and what is it worth? | Footprints free; **basement presence and structure value** need City/MPAC. |
| **Vulnerability** | How does depth become damage? | Solved. Free Canadian national functions (2017). |
| **Frequency** | How do scenarios become a loss distribution? | Derivable in-house from return-period anchors. No purchase required. |
| **Financial** | How does loss become a premium, gap or benefit? | Loadings are assumptions; **take-up and coverage terms** are the missing piece. |

A fuller version of this register, with access tiers and a leverage grade on each row, is in [Data Sources §4](./Data%20Sources.md#part-4-modelling-view--data-requirements-register).

---

## 3. Question by question — what each one actually needs

### 3.1 Q1 — "What is a fair price for flood insurance in different Hamilton neighbourhoods, and how does it change under 2050 climate scenarios?"

**Deliverable in V2:** an exceedance-probability curve per neighbourhood under climate and climate-action scenarios, plus a pricing methodology report.

| What it needs | Best available source | Held by | Status |
|---|---|---|---|
| Depth at 10/25/50/100/250/500-yr | Conservation authority hydraulic model outputs (riverine); City drainage models (pluvial) | HCA / Conservation Halton / GRCA; Hamilton Water | **Request** — extents are often public, the multi-return-period *depths* usually are not |
| Ground elevation | NRCan HRDEM, ~1 m LiDAR | Federal | Free, in hand |
| Design storms, present and future | ECCC IDF curves; ClimateData.ca; Western's IDF_CC tool | Federal / academic | Free, in hand |
| Building count and location | StatCan Open Database of Buildings; Open Hamilton | Federal / City | Free, in hand |
| Structure value | MPAC assessed value, adjusted to replacement cost | MPAC via the City's licence | **Licence question** |
| Occupancy class, basement presence | MPAC property codes; City building records | MPAC / City | **Request** |
| Damage functions | NRCan/PSC Canadian flood vulnerability functions (2017) | Federal | Free, in hand |
| Climate scenario scaling | IPCC SSP pathways via ClimateData.ca | International / federal | Free, in hand |

**On "climate action scenarios."** The phrase in V2 is doing real work and is worth reading precisely. Two different levers move the answer, and they should not be conflated:

- **Global mitigation scenarios** (SSP1-2.6 vs SSP2-4.5 vs SSP5-8.5) change the *rainfall* through climate-adjusted IDF curves. Free, standard, and the same lever the City's 2021 IDF technical analysis already pulled.
- **Local adaptation actions** (sewer separation, CSO storage, LID uptake, 3P penetration, development standards) change the *system response* to the same rainfall. This lever needs City data — infrastructure capacity and program uptake — and it is the one the City can actually pull. It is also where the analysis becomes decision-useful rather than merely descriptive.

**On the National Flood Insurance Program.** V2 correctly notes the delay. As of mid-2026 the federal program remains in design; the April 2025 commitment of roughly $450M over five years targeted an April 2026 launch that has passed without a confirmed timeline. For the case study this is a feature: teams must price against an uncertain public backstop, which is exactly the position real insurers and real municipalities are in. It also means the City's own exposure to residual uninsured loss is not going to be resolved by federal action within the project's horizon.

---

### 3.2 Q2 — "Are Hamilton businesses and communities adequately insured given their exposure?"

**Deliverable in V2:** a protection-gap index by neighbourhood combining flood hazard and social vulnerability, plus a whitepaper.

A protection gap has three legs. Hamilton's data position on each is very different:

| Leg | What it means | Data position |
|---|---|---|
| **Hazard exposure** | Expected loss per household by neighbourhood | Good — falls out of Q1 |
| **Social vulnerability and adaptive capacity** | Who absorbs a loss badly | Good — census, CIMD, tenure, income, age, language (§8) |
| **Insurance take-up and coverage adequacy** | Who is actually covered, and for what | **Weak — the real gap in the whole project** |

**Why take-up is hard.** Sewer backup and overland water are *optional endorsements* in Ontario, not base coverage. Take-up is therefore well below 100% by construction, and it varies by neighbourhood in ways that correlate with income and tenure — precisely the correlation the protection-gap index exists to measure. But no public dataset reports endorsement take-up at sub-provincial geography. Options, best first:

1. **IBC engagement.** IBC holds aggregate exposure and take-up information and has an existing relationship with Hamilton (see the MRAT note at §4.3). An aggregate, neighbourhood-banded take-up estimate would be the single highest-value external contribution to Q2.
2. **A survey instrument** run through CityLAB or a City channel. Small samples, but it also captures the *awareness* dimension V2 explicitly asks about ("are they aware of the flooding risks?"), which no administrative dataset holds.
3. **Modelled take-up** from income, tenure and dwelling type using published provincial averages as the anchor. Weakest, but transparent and sensitivity-testable.

**The renter question.** V2 asks specifically about residents in basement units in the lower city's combined-sewer area. This is where the protection gap is likely widest, and for a structural reason worth stating plainly: in a below-grade rental unit, the **structure** is the landlord's insurable interest and the **contents** are the tenant's, tenant contents insurance is not mandatory in Ontario, and a sewer-backup endorsement on a tenant policy is a further opt-in on top of an opt-in. Concentrated hazard plus low expected coverage plus low capacity to absorb loss — that is the definition of a protection gap, and it is a finding the City could act on.

**But the denominator is missing.** Nobody has a reliable count of *occupied* below-grade dwelling units by neighbourhood. Census structural-type categories do not identify below-grade occupancy. Candidate partial sources — all needing confirmation with the relevant City division:

- Second dwelling unit / secondary suite registrations and building permits
- Rental housing licensing records, where the program applies
- Property standards and by-law enforcement records
- Fire services inspection records for below-grade occupancies

None will be complete. A defensible lower bound with a stated method beats a silent omission, and this is itself a finding: *the City cannot currently count the residents most exposed to its most damaging flood peril.* That is directly responsive to Action 3.4's "determine how to collect data on health for particular climatic events... and leverage existing data where possible."

---

### 3.3 Q3 — "What can individuals do to lower the likelihood and severity of water damage?"

**Deliverable in V2:** a cost-benefit model quantifying prevented loss per household against program cost, plus recommendations on subsidy level, eligible measures, and targeting.

**This is the question the City is best positioned to answer, and it needs almost nothing from outside.** It is also the one with a live policy decision attached — whether to raise the $2,000 Protective Plumbing Program subsidy, extend eligibility, or retarget it.

| What it needs | Source | Held by |
|---|---|---|
| 3P uptake — count, install type, date, cost, geography | Protective Plumbing Program administration (~9,500 households to date) | Hamilton Water |
| Rain Ready uptake — LID installs, tier, geography | Rain Ready rebate program, administered by Green Venture under City funding | Hamilton Water / Green Venture |
| Basement flooding service requests, dated and geocoded | 311 / Hamilton Water service records | Hamilton Water |
| Which properties are in combined vs separated sewer areas | Sewer system designation | Hamilton Water |
| Damage avoided per install | Modelled — shifted vulnerability curve × exposure | Derived |
| Program cost | Published subsidy caps and administrative cost | Hamilton Water / Finance |

**The analysis this unlocks, which is not otherwise available.** With uptake records and service requests *both* dated and aggregated to the same geography, the 3P program becomes a **quasi-natural experiment**: compare basement-flooding service request rates before and after install, within the same neighbourhood, across the same storms, between adopting and non-adopting properties. That converts a modelled avoided-loss estimate into an *observed* effectiveness estimate — which is the difference between a plausible benefit-cost ratio and a defensible one.

Two design cautions that the analysis has to handle explicitly, and which are worth naming up front so the result is not oversold:

- **Self-selection.** Households that install a backwater valve are disproportionately households that have already flooded. Naive before-and-after comparison will *understate* effectiveness. Standard corrections apply (matching on prior-flood status, difference-in-differences against non-adopters in the same sewershed) and should be stated.
- **Reporting bias.** Service requests measure reported flooding, not flooding. Uptake in reporting can move independently of the peril — after a publicised storm, for example.

**Aggregation is sufficient.** Counts by neighbourhood or dissemination area, by month or by storm event, with a suppression floor for small cells, answer this question completely. No address, no name, no property identifier needs to leave the City.

**A note on scope.** Q3's framing is what *individuals* can do. The same machinery prices what the *City* can do — sewer separation, CSO storage, LID retrofit, and the stormwater credit structure — against avoided expected loss per dollar. That comparison is the more consequential one for capital planning, and it is nearly free once the household-level model exists. We would flag it as an optional extension rather than build it into the competition scope.

---

## 4. What the City already holds

Grouped by likely holder. "Aggregation sufficient" is what we would need at minimum — it is deliberately coarser than what the City holds, so that release decisions are easy.

### 4.1 Hamilton Water — the decisive division

| # | Dataset | What it unlocks | Aggregation sufficient | Notes |
|---|---|---|---|---|
| 1 | **Urban drainage / dual-drainage model outputs** (Flooding & Drainage Master Servicing Study; Lower East End Drainage Study) — surcharge or flood depth at multiple design storms, not just the 100-year | The only representation of Hamilton's actual peril. Drives every downstream number in all three questions. | Depth or surcharge grids/summaries at neighbourhood or sewershed level | Highest-value single item. Fallback: LiDAR-derived depression and flow-accumulation proxy, stated as an approximation |
| 2 | **Basement flooding service requests / complaints**, dated | Calibration and independent neighbourhood ranking; the Q3 natural experiment | Counts by DA or neighbourhood by month, with a suppression floor | No addresses needed |
| 3 | **3P uptake** — installs by type, date, area | Q3 in full; mitigation-discount pricing in Q1 | Counts by neighbourhood by year, split by measure | ~9,500 households is already a large enough sample to be statistically useful |
| 4 | **Rain Ready uptake** — LID installs by tier and area | Extends Q3 beyond protective plumbing to source control | Same | Administered via Green Venture; note the third-party data-sharing step |
| 5 | **Combined vs separated sewer designation** | Splits the city into two different perils. Most of the lower city and part of the Mountain north of Mohawk are combined. | Polygon layer | Fundamental to Q2's basement-unit question |
| 6 | **CSO tank locations, capacities, and overflow/bypass frequency** | System-capacity threshold behaviour; links flood risk to the harbour water quality file | Facility-level, event counts by year | Some operational detail can be generalised without loss (§7) |
| 7 | **Stormwater asset capacity attributes** beyond the open portal — pipe capacity, culverts, retention ponds | Where the system fails, as opposed to where the pipes are | Sewershed-level capacity summaries acceptable | Open "3 Waters" layers give geometry, limited capacity |
| 8 | **Impervious area by property** — built for the stormwater fee | See §4.2 | Aggregate to neighbourhood, or property-level with identifiers stripped | Probably the easiest high-value release in this table |

### 4.2 The impervious-area dataset — the underrated asset

To administer the stormwater fee, the City built something no other data source in this project can match: **a measured impervious-area figure for every property in Hamilton**, with a residential billing unit calibrated to the average single-family detached property (roughly 291 m²) and non-residential area expressed in multiples of it.

That dataset does three jobs at once:

1. **Hazard.** Impervious fraction by catchment is a first-order driver of runoff volume and peak. It is the input urban hydrology most often has to estimate from land-use classes; here it is measured.
2. **Exposure.** Impervious area per property is a strong proxy for building footprint and improvement size — useful wherever MPAC attributes are unavailable or cannot be republished.
3. **Policy evaluation.** It is the join key between the stormwater credit structure, Rain Ready LID installs, and any avoided-loss estimate. Without it, "what is a square metre of disconnected impervious surface worth in avoided flood loss?" is unanswerable. With it, it is arithmetic.

**On the fee itself.** We understand from the meeting that stormwater fee implementation has been deferred and that the fee is a live and politically sensitive matter for this Council. To be explicit: **the case study does not need to take a position on the fee, and we would prefer it did not.** The request is for the impervious-area layer as an analytic input. If it is cleaner to release it aggregated to neighbourhood rather than property-level, that costs the analysis very little.

### 4.3 The MRAT precedent — worth checking before anything else

Hamilton was one of three national pilot municipalities (with Coquitlam, BC and Fredericton, NB) for the Insurance Bureau of Canada's **Municipal Risk Assessment Tool**, which combined **real insurance claims data**, municipal sewer infrastructure parameters, and climate modelling to produce sewer-backup risk zones.

This matters for three reasons:

- **It is the same analysis.** MRAT is a prior attempt at exactly the hazard-to-claims linkage Q1 and Q2 require. Its method is a citable precedent and its results, if retained, are a benchmark.
- **The City may already hold outputs.** Risk zone layers, or the infrastructure extract prepared for the pilot, may still exist internally. Worth a search before commissioning anything new.
- **It is a warm introduction.** The relationship it implies is the most credible route to the aggregate take-up and claims data that Q2 is missing (§3.2). The meeting note on IBC interviews points the same way.

**Suggested first action:** ask internally whether MRAT outputs, the pilot agreement, or the data extract are retained, and whether the agreement's terms would permit re-use or an update.

### 4.4 Corporate Asset Management

| Dataset | What it unlocks | Aggregation sufficient |
|---|---|---|
| Asset inventory with replacement values — facilities, roads, bridges, water and wastewater plants | Infrastructure damage estimates; the City's own fiscal exposure to flooding | Asset class totals by neighbourhood; individual values for major facilities |
| Asset condition and remaining service life | Whether exposure coincides with fragility — a sharper risk picture than either alone | Class-level |
| Capital plan for stormwater and wastewater (of the order of $252M planned in 2026) | The denominator for any "what does adaptation cost" comparison | Program-level, published where already public |

### 4.5 Legal, Risk Management and Corporate Services

The most directly actuarial data the City holds, and the least likely to have been looked at through a flood lens.

| Dataset | What it unlocks |
|---|---|
| Municipal property and liability insurance programme — premiums, limits, deductibles, retention over time | How the City's own cost of risk is moving, and whether it tracks the modelled hazard |
| Self-insurance reserve level and history | The City's actual risk appetite, revealed rather than stated |
| Flood-attributable claims against the City — sewer backup, road washout, and the vehicle-damage/pothole class raised in the meeting | Frequency and severity of the municipality's own exposure; the link between infrastructure condition and claims cost |

This cluster also supports the alternative topic flagged in the meeting notes — municipal fiscal resilience — should the City ever prefer it. Aggregate annual counts and totals by cause are sufficient; no individual claim files are needed.

### 4.6 OCCI

| Dataset | What it unlocks |
|---|---|
| The 2020–21 Vulnerability and Risk Assessment scoring behind the Adaptation Plan (ICLEI BARC framework, 23 priority impacts) | Lets the analysis align its neighbourhood risk ranking with the City's own — and shows where they diverge, which is itself a result |
| The 2021 global climate modelling and IDF technical analysis | Ensures the case study's climate scenarios match the City's, rather than introducing a second set of numbers into the same policy conversation |
| Any PIEVC-protocol assessments completed or planned | Action 1.3's supporting action names PIEVC explicitly; alignment here makes the output directly usable |
| Whether the City has licensed a commercial flood model (JBA, Fathom, Moody's RMS, Verisk) | If yes, derived summary outputs may already be permitted under the existing licence — transformative if so |

### 4.7 Planning, Building and By-law

| Dataset | What it unlocks |
|---|---|
| Second dwelling unit registrations, secondary suite permits, rental licensing records | The best available handle on the below-grade occupancy denominator (§3.2) |
| Building permits for basement finishing and underpinning | Contents and finish value at depth — a major driver of basement claim severity |
| Zoning, land use, development applications in flood-exposed areas | Objective 1: incorporating climate change into land use and development |

### 4.8 Transportation

Raised in the meeting under enterprise risk management. Road network exposure to overland flow, historical washout and closure records, and the vehicle-damage claim class. Modest analytic weight for the three V2 questions, but it connects the flood work to an ERM conversation already underway.

### 4.9 Open Data team — confirm, don't request

Already public at `open.hamilton.ca`: neighbourhood boundaries, zoning and land use, the "3 Waters" stormwater layers, stormwater management facilities, critical facility locations. What we need from the Open Data team is not a release but a **conversation**: are we on current versions, does anything better exist internally, and is there an internal layer that could reasonably be *published* rather than shared privately? Publishing beats sharing wherever it is an option — it removes the agreement, the retention question, and the republication restriction in one step, and it leaves a durable asset behind after the competition ends.

---

## 5. Free and open data — what it covers, and where it stops

The full evaluation of roughly fifty external sources, with access and cost detail, is in [Data Sources.md](./Data%20Sources.md). Condensed here to the question OCCI actually cares about: *what do we not have to ask anyone for?*

| Module | Free source that covers it | Good enough? |
|---|---|---|
| Terrain | NRCan HRDEM (~1 m LiDAR), MRDEM | **Yes** — genuinely high quality |
| Rainfall, historical | ECCC station records | **Yes** |
| Rainfall, design storms | ECCC IDF curves | **Yes** |
| Rainfall, future | ClimateData.ca, IDF_CC tool, IPCC SSPs | **Yes** |
| Riverine floodplain extent | HCA, Conservation Halton, GRCA | **Partly** — extents public, multi-return-period depths usually not |
| Lake Ontario levels | IJC, DFO-CHS, NOAA | **Yes** |
| Soils and permeability | CanSIS | Coarse but adequate |
| Building footprints | StatCan Open Database of Buildings; Microsoft; OSM | **Yes** |
| Damage functions | NRCan/PSC Canadian flood vulnerability functions (2017) | **Yes** — and Canadian, which matters for defensibility |
| Demographics, income, deprivation | StatCan census; Canadian Index of Multiple Deprivation | **Yes** |
| Housing values | CMHC Housing Market Information Portal | **Yes**, at market rather than replacement value |
| Loss modelling engine | Oasis Loss Modelling Framework (open source) | **Yes** |
| National loss benchmarks | Task Force on Flood Insurance and Relocation (2022, ~$2.97B residential AAL); Bank of Canada SDP 2023-33 | **Yes**, as a sanity check |
| Solvency and capital standards | OSFI (MCT, B-15, climate scenario exercise) | **Yes** |

**Where free data stops, in order of how much it hurts:**

1. **Multi-return-period *pluvial* depth.** Free data can produce a plausible proxy from LiDAR depressions and flow accumulation, but it cannot represent sewer capacity, and sewer capacity is what determines where Hamilton actually floods. A model built on conservation authority riverine mapping alone will both understate total loss *and misrank neighbourhoods* — the places that flood are not the places on the floodplain map.
2. **Basement presence and below-grade occupancy.** The difference between a soaked lawn and a $40,000 claim, and the difference between a property at risk and a *household* at risk.
3. **Insurance take-up by neighbourhood.** The missing leg of the protection gap (§3.2).
4. **Structure replacement cost.** Assessed value is a market proxy, not a rebuild cost. Expected annual loss scales one-for-one with whatever number goes here, so an unexamined assumption at this line can be the largest single error in the model — larger than most hazard refinements, and it costs nothing but care to fix.
5. **Contents value.** No Canadian building-level dataset exists. The standard workaround is a ratio of structure value by occupancy class, stated openly and sensitivity-tested.

Items 1 and 2 are City-held. Item 3 is IBC's. Items 4 and 5 are methodological choices to be documented rather than data to be acquired.

---

## 6. What proceeds without any of it

Stated plainly so the ask does not land as a dependency, and so no one waits.

**Phase 1 — free data only.** Combine free terrain, free design storms, free floodplain extents, free footprints, and the free Canadian damage functions into a return-period loss table per neighbourhood. That alone produces expected annual loss, a technical premium, tail estimates for capital and coverage-limit discussion, and — most importantly for the City — the *relative* risk ranking across neighbourhoods that Q2's protection-gap index and Q3's targeting both need.

**Phase 2 — City data drops into the same slots.** Drainage model outputs replace the pluvial proxy. 3P records replace an assumed mitigation rate. Service requests calibrate what was previously uncalibrated. The model does not get rebuilt; specific inputs get upgraded, and the results move from illustrative to decision-grade.

The practical consequence: **releasing data late is much better than not releasing it, and releasing it in stages is fine.** Any single line in §4 can be declined without derailing the project. Teams that wait for a data agreement before starting tend to produce a data-request letter instead of a model, so we intend to start regardless.

---

## 7. Governance — privacy, confidentiality, licensing, security

Raised at the meeting under MFIPPA, confidentiality agreements and cyber security. Our positions, offered up front rather than negotiated later.

**Privacy and MFIPPA.** We are not requesting personal information. Every Tier 1 item in §4 works at neighbourhood or dissemination-area aggregation, which takes the request outside the personal-information definition entirely and removes the need for a s.14 analysis. We would propose a **minimum cell size** (we suggest 10, consistent with common StatCan practice) with suppression below it, applied by the City before release rather than by us after.

**Third-party information.** Some holdings — Rain Ready records administered by Green Venture, any MRAT-derived material, MPAC-sourced attributes — carry third-party interests under s.10. These need their own consent step, and we would rather identify them now than discover them at release.

**The public repository.** This project's working repository is public. Anything the City shares that is not publishable must be held separately, and we need agreement in advance on what students may **reproduce** in deliverables versus **use but not republish**. Our recommendation is a two-tier environment:

- **Open tier** — publishable inputs, all code, all methods, all aggregated outputs. Lives in the public repository.
- **Restricted tier** — City-supplied data used in analysis but not reproduced. Access-controlled, held for the project period only, deleted at close, with a written attestation.

**Cyber security and sensitive infrastructure.** Some attributes can be withheld or generalised without materially hurting the model, and we would rather say which than have a whole request refused over one field. Specifically: precise asset coordinates can be generalised to sewershed; SCADA, control-system and access details are not needed at all; CSO tank operational parameters can be reduced to capacity and annual overflow counts. What the model genuinely needs is **capacity and connectivity**, not location precision.

**Licensing.** MPAC-derived data carries its own terms and we need to know what the City's licence permits before students touch it, not after. Open Hamilton data carries attribution requirements we will meet. Anything derived from a commercial flood model licence would need that licence checked for derived-output permissions.

**Data handling protocol.** We will draft one covering storage, access control, retention, the aggregation floor, attribution, publication review, and deletion at project end, and provide it for the City's review rather than asking the City to produce it. If CityLAB has an existing template from prior projects, we would much rather reuse it than negotiate from scratch.

---

## 8. Equity, climate justice and adaptive capacity

Flagged at the meeting. It is not a separate analysis — it is a lens applied to the same loss surface, and it is well served by free data.

| Dimension | Indicator | Source |
|---|---|---|
| Income and affordability | Household income by DA; premium-to-income ratio | StatCan census, Canadian Income Survey |
| Material and social deprivation | Four-dimension deprivation score by DA | Canadian Index of Multiple Deprivation |
| Tenure | Renter share; the structure/contents insurable-interest split (§3.2) | StatCan census |
| Dwelling type and vintage | Age, structural type, storeys | StatCan census; MPAC |
| Below-grade occupancy | *No adequate source — see §3.2* | **Gap** |
| Age and health vulnerability | Seniors, children, living alone | StatCan census |
| Language and newcomer status | Barriers to warning, claims processes, program awareness | StatCan census |
| Adaptive capacity | Owner vs renter (can you install a valve?), income (can you self-fund?), awareness (do you know?), program reach (has the City reached you?) | Census + 3P/Rain Ready uptake |

**The finding to expect, and to test rather than assume.** National research finds roughly 90% of flood damage concentrated in about 10% of residential properties. If that concentration holds in Hamilton, three consequences follow directly, and each is a testable claim rather than a rhetorical one:

1. Risk-based premiums will be **extremely skewed** across neighbourhoods. A model that produces a flat premium surface has probably lost the hazard signal and should be re-checked before it is believed.
2. A small, geographically identifiable population carries most of the exposure — which makes **targeted** adaptation investment far more efficient than uniform investment, and makes the targeting question empirical.
3. The same concentration makes **affordability** acute precisely where risk-based pricing is highest, which is the argument for a subsidy or cross-subsidy and the reason the design of one has to be evidence-based rather than uniform.

**Adaptive capacity has a data signature the City can act on.** Comparing where 3P and Rain Ready uptake has *actually* occurred against where the hazard and deprivation data say it is *most needed* produces a program-reach map. Divergence between the two is directly actionable — it says where outreach, a higher subsidy, or a different delivery model is warranted. This is one of the most useful outputs available from data the City already has, and it needs nothing external.

**One caution to carry into any published output.** Deprivation and census indices are *ecological* — they describe areas, not households. They support statements about where to direct programs. They do not support inferences about individual residents, and any neighbourhood-level equity finding should be worded to make that distinction visible.

---

## 9. Mapping to the Climate Change Impact Adaptation Plan

The V2 proposal identifies Objectives 1, 3 and 10 as most relevant. Here is what each would receive, and what data it requires.

| CCIAP element | What this work produces | Data required | Held by |
|---|---|---|---|
| **Objective 1** — incorporate climate change into future land use, development and construction | Neighbourhood flood loss surface usable as a development-review input; loss under 2050 scenarios by land-use class | Hazard + exposure + zoning/land use | City (zoning, land use) + free |
| **Action 1.3** — more studies to determine flooding risks and identify hotspots; supporting action names PIEVC and flooding "hotspots" | A quantified hotspot ranking with a documented, repeatable method — expressed in dollars of expected annual loss rather than a qualitative score, which makes it directly comparable against capital cost | Drainage models, service requests, exposure | **Hamilton Water** + free |
| **Objective 3** — help vulnerable populations avoid or reduce health-related impacts of extreme weather including flooding | Protection-gap index; premium-to-income by neighbourhood; program-reach map showing where 3P has and has not landed | Census, CIMD, 3P uptake, hazard | Free + **Hamilton Water** |
| **Action 3.4** — expand affordable housing to protect vulnerable populations; *"determine how to collect data... and leverage existing data where possible"* | An explicit assessment of what the City can and cannot currently see — including the below-grade occupancy gap (§3.2) — with a recommendation on what to start collecting | Second-unit registrations, permits, licensing | **Planning / By-law** |
| **Objective 10** — enable local businesses and organizations to plan for climate-related risks | Commercial exposure and coverage-gap analysis; a business-facing view of neighbourhood flood risk | Non-residential impervious area, business/employment geography, land use | City + free |
| **Action 10.1** — guidance to local businesses on business continuity during extreme weather | Sector- and area-specific continuity guidance grounded in modelled exposure rather than generic advice | Same, plus critical facility and road network exposure | City + free |
| **Current practice: 2021 climate modelling and IDF technical analysis** | Case study scenarios aligned to the City's, so results speak into the same policy conversation | The 2021 analysis parameters | **OCCI** |
| **Current practice: Hamilton Water urban flooding study; HCA mapping updates; McMaster monitoring and modelling** | Builds on rather than duplicates work in flight | Study scope and status | **Hamilton Water / HCA / McMaster** |

---

## 10. If the City wants this for its own risk models

The meeting raised identifying data for the City's own risk models. Separating that from the competition:

**What a City-run internal flood risk model needs, in acquisition order:**

1. **Consistent multi-return-period depth, fluvial *and* pluvial, city-wide.** The binding input. The City is closer to this than anyone — the drainage models exist; what is usually missing is coverage at multiple design storms across all sewersheds in a consistent form, rather than study-by-study.
2. **A maintained exposure register** — footprint, occupancy, structure value, basement presence, first-floor elevation where available. Assembled once, maintained thereafter. This is the layer most likely to decay if it is built as a one-off.
3. **Vulnerability functions**, adopted from the free national set rather than commissioned.
4. **An outcome feed for calibration** — dated, geocoded service requests and claims. The City already generates this; the requirement is that it be retained in analysable form rather than closed and archived.
5. **A financial layer** — replacement costs, the City's own claims and premiums, and program costs.

Items 3 through 5 are cheap. Item 1 is a modelling programme the City is already partway through. **Item 2 is the one most often skipped and most often regretted**, because every subsequent question — capital prioritisation, program targeting, insurance procurement, development review — re-uses it, and a register maintained from the start costs a fraction of one rebuilt from scratch each time.

**What CARE can leave behind.** Methods, code, and a neighbourhood loss surface, published openly and re-runnable by City staff — provided it is built on inputs the City can re-license or that are open to begin with. That last condition is worth designing for deliberately: a model built on data the City cannot re-use is a report, not an asset. It is another argument for publishing City layers where possible (§4.9) rather than sharing them privately.

**A realistic caveat.** Student outputs are a demonstration and a starting point, not a procurement substitute. The value is a working method, a defensible baseline, and a clear map of what data the City would need to take it further — not a decision-grade model the City can adopt unchanged.

---

## 11. What we are asking OCCI to decide

**Three named contacts:**

1. **Hamilton Water** — for the drainage models, service requests, 3P and Rain Ready records, and sewer designation (§4.1). This is the one that matters most.
2. **Corporate Asset Management** — for the asset inventory and replacement values (§4.4).
3. **Legal / Risk Management** — for the municipal insurance and claims profile (§4.5), and to advise on the MFIPPA and confidentiality path (§7).

**Two release decisions:**

1. **Who signs off on releasing drainage model outputs**, and in what form. If full model files are not releasable, derived depth or surcharge summaries by sewershed would serve almost as well.
2. **What the City's MPAC licence permits**, specifically whether attributes can be used in analysis and whether aggregated derivatives can be published.

**Three questions we would like answered internally, in rough order of how much they would change our plan:**

1. Are **MRAT** outputs, agreements, or data extracts retained from the IBC pilot (§4.3)?
2. Has the City **licensed a commercial flood model**, and if so what do its terms permit (§4.6)?
3. Is there an **internal decision or council report** this analysis could feed, and by when? That date is more useful to us than any of ours.

**What we will do in parallel, without waiting:** build the Phase 1 free-data loss surface (§6), draft the data handling protocol (§7), and confirm current versions of the open layers with the Open Data team (§4.9).

---

## Appendix A — Master crosswalk

Q1 = pricing · Q2 = coverage gaps · Q3 = mitigation subsidies. Access: **Open** (already public) · **Request** (City holds, releasable on request) · **Agreement** (needs a formal arrangement) · **Free** (external, open) · **Ask** (external, needs a partner).

| Dataset | Holder | Q1 | Q2 | Q3 | Module | Access | Aggregation sufficient | Fallback if declined |
|---|---|:--:|:--:|:--:|---|---|---|---|
| Drainage / dual-drainage model outputs | Hamilton Water | ● | ● | ● | Hazard | Request | Sewershed depth summaries | LiDAR depression + flow-accumulation proxy, documented |
| Basement flooding service requests | Hamilton Water | ● | ● | ● | Calibration | Request | DA counts by month, floor of 10 | Media reconstruction of 2009/2012 + Canadian Disaster Database |
| 3P uptake records | Hamilton Water | ● | | ● | Financial | Request | Neighbourhood counts by year and measure | Assume uniform mitigation — hides the most interesting result |
| Rain Ready / LID uptake | Hamilton Water / Green Venture | | | ● | Financial | Request | Neighbourhood counts by tier | Omit source control from the benefit-cost analysis |
| Impervious area by property | Hamilton Water / Finance | ● | | ● | Hazard + Exposure | Request | Neighbourhood aggregate acceptable | Land-use class × assumed impervious fraction |
| Combined vs separated sewer areas | Hamilton Water | ● | ● | ● | Hazard | Request | Polygon layer | Infer from building era — unreliable |
| CSO tanks: capacity, overflow frequency | Hamilton Water | ● | | | Hazard | Request | Facility-level, annual counts | Omit; understates system-threshold behaviour |
| Stormwater capacity attributes | Hamilton Water | ● | | ● | Hazard | Request | Sewershed capacity summaries | Open "3 Waters" geometry only |
| Asset inventory + replacement values | Corporate Asset Mgmt | ● | | | Exposure | Request | Class totals by neighbourhood | Unit-cost benchmarks × asset counts |
| Municipal insurance and claims profile | Legal / Risk Mgmt | ● | ● | | Financial | Request | Annual totals by cause | Published municipal benchmarks |
| CCIAP vulnerability and risk scoring | OCCI | | ● | | Cross-check | Request | As published | Published plan summary only |
| 2021 climate modelling / IDF analysis | OCCI | ● | | | Hazard | Request | Parameters | ClimateData.ca + IDF_CC (free) |
| Commercial flood model, if licensed | OCCI / Hamilton Water | ● | ● | | Hazard | Agreement | Derived summaries | Free proxy chain |
| Second-unit / rental licensing records | Planning, By-law | | ● | | Exposure | Request | Neighbourhood counts | Documented lower bound, stated as incomplete |
| MPAC attributes and values | MPAC via City | ● | ● | ● | Exposure | Agreement | Neighbourhood aggregates | Census dwelling data + footprint area — loses basement presence |
| Zoning, land use, boundaries, 3 Waters, critical facilities | Open Hamilton | ● | ● | ● | Geography, Exposure | Open | As published | — |
| HRDEM LiDAR terrain | NRCan | ● | | | Hazard | Free | — | — |
| IDF curves; historical precipitation | ECCC | ● | | | Hazard | Free | — | — |
| Climate-adjusted IDF; SSP scenarios | ClimateData.ca, IDF_CC, IPCC | ● | | | Hazard | Free | — | — |
| Floodplain mapping and hydraulic outputs | HCA, Conservation Halton, GRCA | ● | ● | | Hazard | Free / Request | Extents public; depths on request | Extent-only, stated as a limitation |
| Lake Ontario levels | IJC, DFO-CHS, NOAA | ● | | | Hazard | Free | — | — |
| Building footprints | StatCan ODB, Microsoft, OSM | ● | ● | ● | Exposure | Free | — | — |
| Canadian flood vulnerability functions (2017) | NRCan / PSC | ● | ● | ● | Vulnerability | Free | — | — |
| Census income, tenure, dwelling, age, language | StatCan | | ● | ● | Equity | Free | — | — |
| Canadian Index of Multiple Deprivation | StatCan | | ● | | Equity | Free | — | — |
| Housing values, mortgage indicators | CMHC HMIP | ● | ● | | Exposure | Free | — | — |
| Industry take-up, exposure, claims aggregates | IBC | | ● | | Financial | **Ask** | Neighbourhood bands | Survey, or modelled take-up from income and tenure |
| National AAL benchmarks | Task Force 2022; Bank of Canada SDP 2023-33 | ● | ● | | Benchmark | Free | — | — |
| Solvency and capital standards | OSFI | ● | | | Financial | Free | — | — |
| Loss modelling engine | Oasis LMF (open source) | ● | | ● | Engine | Free | — | — |

---

## Appendix B — Facts to confirm with the City

Assembled from public sources and the meeting; each should be confirmed before it appears in a student-facing package or any published output.

| Item | As understood | Confirm with |
|---|---|---|
| Stormwater fee status | Implementation deferred from April 2026; incentive program and fee estimator launched 2025 | Finance / Hamilton Water |
| Residential billing unit | ~291 m² average impervious area per single-family detached property | Finance / Hamilton Water |
| 3P uptake | ~9,500 households to date; subsidy up to $2,000 | Hamilton Water |
| Rain Ready | Two tiers (~$1,500 and ~$5,000); administered by Green Venture under City funding | Hamilton Water |
| Water and wastewater capital | ~$252M planned for 2026 | Corporate Asset Mgmt / Finance |
| CSO storage | Multiple tanks in the lower city; total capacity and current count both need confirming — public sources disagree | Hamilton Water |
| Combined sewer extent | Most of the lower city plus part of the Mountain north of Mohawk Road | Hamilton Water |
| MRAT pilot | Hamilton one of three national IBC pilots, with Coquitlam and Fredericton | OCCI / Hamilton Water |
| Studies in flight | Flooding & Drainage Master Servicing Study; Lower East End Drainage Study | Hamilton Water |
| CCIAP VRA | 2020–21 assessment via ICLEI BARC; 23 priority impacts | OCCI |
| National flood insurance program | ~$450M over five years pledged April 2025; April 2026 launch target passed without a confirmed timeline | *(external — monitor)* |

---

## Appendix C — Links

**City of Hamilton**
- [Climate Change Impact Adaptation Plan](https://www.hamilton.ca/home-neighbourhood/environmental-stewardship/environmental-plans-strategies/hamiltons-climate-1)
- [Flooding and Drainage Master Servicing Study](https://www.hamilton.ca/city-council/plans-strategies/master-plans-studies/flooding-and-drainage-master-servicing-study)
- [Basement Flooding and the Protective Plumbing Program](https://www.hamilton.ca/home-neighbourhood/home-property/basement-flooding)
- [Stormwater Fee](https://www.hamilton.ca/home-neighbourhood/home-property/home-water-services/water-rates/stormwater-fee) · [Stormwater Funding Review](https://www.hamilton.ca/home-neighbourhood/home-property/home-water-services/water-rates/stormwater-funding-review)
- [Sewer Systems and combined sewers](https://www.hamilton.ca/home-neighbourhood/water-wastewater-stormwater/wastewater-collection-treatment/sewer-systems)
- [Open Hamilton](https://open.hamilton.ca) · [Open Data Licence terms](https://www.hamilton.ca/city-council/data-maps/open-data/open-data-licence-terms-and-conditions)
- [Rain Ready Hamilton (Green Venture)](https://www.greenventure.ca/rainready)

**External**
- [NRCan CanElevation / HRDEM](https://open.canada.ca/data/en/dataset/957782bf-847c-4644-a757-e383c0057995)
- [ECCC Engineering Climate Datasets — IDF curves](https://climate.weather.gc.ca/prods_servs/engineering_e.html) · [ClimateData.ca](https://climatedata.ca) · [IDF_CC tool](https://www.idf-cc-uwo.ca)
- [Hamilton Conservation Authority Open Data](https://hca-open-data-camaps.hub.arcgis.com) · [Conservation Halton](https://www.conservationhalton.ca) · [Grand River CA](https://www.grandriver.ca)
- [StatCan Open Database of Buildings](https://www.statcan.gc.ca/en/lode/databases/odb) · [StatCan geography](https://www.statcan.gc.ca/en/geography)
- [Task Force on Flood Insurance and Relocation](https://www.publicsafety.gc.ca/cnt/mrgnc-mngmnt/dsstr-prvntn-mtgtn/tsk-frc-fld-en.aspx) · [*Adapting to Rising Flood Risk* (2022)](https://www.publicsafety.gc.ca/cnt/rsrcs/pblctns/dptng-rsng-fld-rsk-2022/index-en.aspx)
- [Bank of Canada SDP 2023-33 — flood risk to residential lending](https://www.bankofcanada.ca/2023/12/staff-discussion-paper-2023-33/)
- [IBC Municipal Risk Assessment Tool (Dillon Consulting)](https://www.dillon.ca/projects/municipal-risk-assessment-tool-mrat/)
- [Oasis Loss Modelling Framework](https://oasislmf.org)
- [PIEVC Program](https://pievc.ca/)

**Project documents**
- [Data Sources](./Data%20Sources.md) — the full technical catalogue, with §4 as the modelling-view register
- [Case Study Instructions](./Case%20Study%20Instructions.md)
- [Meeting notes, 10 August 2026](./Meeting%202026-08-10%20-%20City%20of%20Hamilton%20(OCCI%20and%20CityLAB).md)
- [Stakeholders](./Stakeholders%20and%20Contacts.md)

---

*Prepared for the Office of Climate Change Initiatives, City of Hamilton. Figures drawn from public sources as of August 2026; items in Appendix B should be confirmed with the relevant City division before publication.*
