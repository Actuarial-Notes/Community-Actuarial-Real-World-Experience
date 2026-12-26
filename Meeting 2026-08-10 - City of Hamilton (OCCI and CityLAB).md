# Meeting — City of Hamilton: OCCI and CityLAB Hamilton

> **Background document, August 2026.** CARE is no longer a case competition. For the current projects, start with the [README](./README.md).

**Date:** 10 August 2026
**Subject:** CARE 2027 project partnership and City data requirements
**From our side:** Actuarial Notes / McMaster SCEC (CARE organisers)

**Attending (confirm on the day):**

| Name | Organisation | Why they're here |
|---|---|---|
| *(confirm)* | Office of Climate Change Initiatives (OCCI), City of Hamilton | Topic direction, city endorsement, introductions to the divisions that actually hold the data |
| *(confirm)* | CityLAB Hamilton | The City's existing channel for student–municipal projects; owns the process we may want to run through |

---

## 1. What we want to walk out with

Four decisions. Everything else is context.

1. **Topic confirmed.** Flood risk stays, or the City points us at a different priority risk. Cheap to change now, expensive in October.
2. **Route decided.** Does CARE run *as* a CityLAB project, *alongside* one, or independently with OCCI as sponsor? This determines the data pathway more than any single dataset request does.
3. **Named contacts** in Hamilton Water, Corporate Asset Management, and the Open Data team — plus who makes the call on releasing model files.
4. **Timeline fit.** Our data needs to be in students' hands well before the competition; CityLAB's project intake runs on its own cycle. Find where those two calendars meet.

---

## 2. CARE in sixty seconds

**Community Actuarial Real-World Experience (CARE)** is a case study competition hosted by the McMaster Science Careers & Experience Centre and Actuarial Notes. Interdisciplinary student teams — actuaries, engineers, data scientists, GIS folks — take a real risk-management problem and work it end to end.

The CARE 2027 problem is **flood risk in Hamilton**, structured in three parts:

1. **Physics** — model flood extent and depth under different rainfall and lake-level scenarios.
2. **Damage** — convert depth into damage to buildings and infrastructure.
3. **Money** — expected annual loss, insurance pricing, affordability, and the role of government.

The topic was chosen to be useful to the City, not just tractable for students. It is deliberately still open: **if the City's actual need points elsewhere, we would rather follow the need.** See §7.

---

## 3. Why both of you are in the room

**OCCI** is our existing relationship and the natural sponsor — the Climate Action Strategy and the Climate Change Impact Adaptation Plan are the policy frame the whole case study sits inside. OCCI is also the door-opener to Hamilton Water, Public Health, Emergency Management, and Corporate Asset Management.

**CityLAB** matters because the City has already built the thing we are trying to build. Since 2017 CityLAB has run staff-identified challenges through faculty at McMaster, Mohawk, and Redeemer — thousands of students, a permanent hub at 58 Jackson St W, an established Program Committee and intake process. If CARE can plug into that, we inherit a sanctioned route for City staff time and City data instead of inventing one.

**The question to put on the table:** is CARE better as a CityLAB project, or as a parallel initiative that borrows CityLAB's process and data conventions? Honest tension worth naming — CityLAB projects are scoped by City staff to a City deliverable; a competition is scoped by organisers to be judgeable and comparable across teams. Those aren't identical, but they may be reconcilable if the City's deliverable is "a portfolio of independent analyses of the same problem."

---

## 4. The data conversation

### 4.1 Frame it right: we are not blocked

Worth saying early so the ask doesn't land as a dependency. Roughly **80–90% of the actuarial deliverable can be built from free and open data** — federal LiDAR elevation, ECCC rainfall and IDF curves, conservation authority floodplain mapping, StatCan building footprints and census data, the national Canadian flood vulnerability functions, and a return-period loss table derived from those. That produces expected annual loss, technical premiums, tail estimates, and relative pricing across neighbourhoods.

What City data does is **upgrade illustrative results to decision-grade** — and, in one specific case, fix a flaw that free data cannot fix.

### 4.2 The one that actually matters: pluvial flooding

Hamilton's damaging floods have been **urban and basement flooding, not riverine overflow**. The 26 July 2009 storm dropped well over 100 mm in three hours over the Red Hill Creek watershed; the 22 July 2012 storm produced widespread basement flooding.

Conservation authority floodplain mapping does not capture sewer backup or overland urban flow. **A model built only on that mapping will systematically understate Hamilton losses** — and will misrank neighbourhoods, because the places that flood are not the places on the floodplain map. The City's stormwater and drainage models are the only source that represents the peril actually driving Hamilton claims.

This is the single highest-value request in the whole project.

### 4.3 The register

Tiered by how much each item moves the answer. Fallbacks listed so the City can say no to any line without derailing us.

#### Tier 1 — decisive

| # | What we're asking for | Likely holder | Why it matters | If we can't have it |
|---|---|---|---|---|
| 1 | **Urban drainage / stormwater model outputs** — sewershed or dual-drainage model results (e.g. PCSWMM), ideally flood depth or surcharge at multiple design storms, not just the 100-year | Hamilton Water; the Flooding & Drainage Master Servicing Study team | The only representation of Hamilton's real peril. Drives every downstream loss number. | Derive a pluvial proxy from federal 1 m LiDAR (depressions and flow accumulation) plus design storms, and state the approximation openly |
| 2 | **Basement flooding history, aggregated** — service requests, complaints, or claim counts by neighbourhood or dissemination area, with dates | Hamilton Water; Risk Management | Calibration. Turns a modelled loss into a validated one, and independently ranks the neighbourhoods. Aggregated counts avoid all privacy concerns. | Media reconstruction of 2009/2012 plus the Canadian Disaster Database — much coarser |
| 3 | **Protective Plumbing (3P) rebate program footprint and uptake** | Hamilton Water | Tells us where the City already believes the risk is, and lets us price a mitigation discount (backwater valve, downspout disconnection) against observed uptake | Assume uniform mitigation — weak, and it hides the most interesting policy result |
| 4 | **Building attributes, especially basement presence** — via the City's MPAC access, aggregated to neighbourhood if needed: occupancy class, dwelling age, storeys, assessed value | MPAC, through the City's existing licence | Basement presence is the difference between a soaked lawn and a $40k claim. Loss scales one-for-one with structure value. | Census dwelling data plus footprint area — loses basement presence entirely, which is the point |

#### Tier 2 — high value

| # | What we're asking for | Likely holder | Why it matters |
|---|---|---|---|
| 5 | **Stormwater asset detail beyond the open portal** — pipe capacity, combined vs. separated designation, culverts, retention ponds, CSO outfalls and overflow frequency | Hamilton Water | Capacity is what determines where the system fails; the open "3 Waters" layers give geometry but limited capacity attributes |
| 6 | **Municipal asset inventory with replacement values** — critical facilities, roads, bridges, water and wastewater plants | Corporate Asset Management | Part 2's infrastructure damage, and the City's own fiscal exposure |
| 7 | **The City's own climate risk assessment inputs** — the vulnerability scoring behind the Climate Change Impact Adaptation Plan | OCCI | Aligns our neighbourhood risk ranking with the City's, and shows where we disagree — which is itself a finding |
| 8 | **Municipal insurance and claims profile** — property and liability programme, self-insurance reserve, flood-attributable claims history | Risk Management / Corporate Services | The most directly actuarial dataset the City holds. Also the seed of an alternative topic (§7) |
| 9 | **Whether the City has licensed a commercial flood model** (JBA, Fathom, Moody's RMS, Verisk) | OCCI / Hamilton Water | If yes, even derived summary outputs would be transformative and may already be permitted under the City's licence |

#### Tier 3 — confirm, don't request

Already open at `open.hamilton.ca`; we just want to confirm we're on current versions and that nothing better exists internally: land use and zoning, neighbourhood boundaries, the "3 Waters" stormwater layers, critical facility locations.

### 4.4 What the City would get back

City staff time is the real cost here, so be concrete about the return:

- A **neighbourhood-level flood loss and premium surface** for Hamilton — expected annual loss, tail estimates, and relative risk ranking — which the City does not currently have in actuarial form.
- **Affordability and equity analysis**: premium-to-income ratios by neighbourhood, and where a subsidy or cross-subsidy would have to land. National research finds ~90% of flood damage concentrated in ~10% of properties; if that holds in Hamilton it is directly relevant to adaptation targeting.
- **Priced mitigation options** — what a backwater valve programme or downspout disconnection is worth in avoided expected loss, per dollar spent.
- A **pipeline of students** who now understand municipal climate risk, several of whom will end up as actuaries pricing exactly this peril.
- Everything is **public and citable** — reports, methods, and code in an open repository.

### 4.5 Constraints we should raise ourselves

Better we name these than have the City discover them:

- **This repository is public.** Anything the City shares that isn't publishable needs to be held separately, and we need to agree up front what students may reproduce in their deliverables versus use and not republish.
- **Privacy.** We are not asking for address-level claims or service requests. Aggregation to neighbourhood or dissemination area is sufficient for everything in Tier 1.
- **Security-sensitive infrastructure detail** can be withheld or generalised without materially hurting the model — say so, so the City doesn't reject a whole request over one attribute.
- **Licensing.** MPAC-derived data has its own terms; we need to know what the City's licence permits before students touch it, not after.
- **We'll propose a written data handling protocol** covering storage, retention, aggregation floor, attribution, and deletion at project end.

---

## 5. Questions to ask

**For OCCI**

1. Is flood risk where you'd actually point us, or is another adaptation-plan priority (extreme heat, escarpment and shoreline erosion, stormwater and CSOs, severe storms) more useful right now?
2. Who owns the stormwater and drainage models, and who signs off on releasing them?
3. Has the City already procured commercial flood mapping or a catastrophe model?
4. Would OCCI convene an introductory session with Hamilton Water and Corporate Asset Management?
5. Is there an internal decision or council report this analysis could feed into — and by when? That deadline is more useful to us than any of ours.

**For CityLAB**

6. Does a competition fit your project model, or does it need reshaping into a staff-sponsored deliverable?
7. What's the intake cycle and the next deadline?
8. How do CityLAB projects normally handle City data — is there an existing agreement template we can reuse rather than negotiate from scratch?
9. Do you have precedent for a project drawing on Hamilton Water asset or model data? What worked?
10. Could the Innovation Hub host a kickoff, a mid-point clinic, or the final presentations?

**For both**

11. Who from the City would judge or speak, and would the City want a briefing on the results?
12. Are there Hamilton-specific sensitivities we should steer teams away from — active litigation, ongoing procurement, live policy decisions?

---

## 6. Timeline to sketch together

| When | What |
|---|---|
| Aug–Sep 2026 | Topic locked; route decided (CityLAB or parallel); data requests submitted |
| Fall 2026 | Data agreements executed; McMaster faculty champion confirmed; case study package built around what actually arrived |
| Winter 2027 | Competition launch, teams form, mentor and judge recruitment |
| Spring 2027 | Team work period, mid-point clinic |
| *(TBC)* 2027 | Final presentations, City briefing |

Working backwards: Tier 1 data needs to be settled by **late 2026**, because the case study package can't be written until we know what students will actually have.

---

## 7. If flood isn't the right topic

We would rather be useful than tidy. Hamilton's adaptation plan names several priority risks, and each can carry the same three-part structure (physical model → damage model → financial model):

- **Extreme heat and health** — urban heat island exposure by neighbourhood → health and productivity costs → parametric cover and cooling-centre investment.
- **Stormwater and combined sewer overflows** — overflow frequency under climate-adjusted rainfall → environmental and property damage → stormwater fee design. *Lowest-cost pivot; overlaps heavily with the flood work.*
- **Shoreline and escarpment erosion** — erosion under changing lake levels and freeze-thaw → infrastructure damage → municipal asset insurance and capital planning.
- **Municipal insurance and fiscal resilience** — the City's own risk financing: rising premiums, self-insurance reserves, climate-driven liability. *The most purely actuarial option, and possibly the closest to what City finance and risk staff actually need.*

---

## 8. Notes and actions *(fill in during the meeting)*

**Topic decision:**

**Route decision (CityLAB / parallel / independent):**

**Data — approved, refused, or needs escalation:**

| Item | Outcome | Owner | By when |
|---|---|---|---|
| | | | |

**Contacts obtained:**

**Actions on us:**

**Actions on the City:**

**Next meeting:**

---

## Appendix — reference links

**Project documents**
- [Case Study Instructions](./Case%20Study%20Instructions.md) — the three-part structure
- [OCCI Briefing — Data Sources for Flood Risk](./OCCI%20Briefing%20-%20Data%20Sources%20for%20Flood%20Risk.md) — the follow-up briefing sent to the City, mapping data holdings to the V2 challenge questions and the Adaptation Plan
- [Data Sources](./Data%20Sources.md) — full catalogue; §1.14 and §4.2 cover the City-held pluvial models, §4.7–4.8 the free-data fallback path
- [Stakeholders](./Stakeholders%20and%20Contacts.md) — wider partner map

**City of Hamilton**
- [Office of Climate Change Initiatives](https://www.hamilton.ca/home-neighbourhood/environmental-stewardship/environmental-plans-strategies/hamiltons-climate-8)
- [Climate Change Impact Adaptation Plan](https://www.hamilton.ca/home-neighbourhood/environmental-stewardship/environmental-plans-strategies/hamiltons-climate-1)
- [Flooding and Drainage Master Servicing Study](https://www.hamilton.ca/city-council/plans-strategies/master-plans-studies/flooding-and-drainage-master-servicing-study)
- [Basement flooding and the Protective Plumbing Program](https://www.hamilton.ca/home-neighbourhood/home-property/basement-flooding)
- [Open Hamilton](https://open.hamilton.ca) · [Open Data Licence terms](https://www.hamilton.ca/city-council/data-maps/open-data/open-data-licence-terms-and-conditions)

**CityLAB Hamilton**
- [CityLAB Hamilton](https://www.citylabhamilton.com/) · [Projects](https://www.citylabhamilton.com/projects-1)
- [Semester in Residence (McMaster)](https://community.mcmaster.ca/our-programs-and-initiatives/citylab-sir/)
- [City of Hamilton — CityLAB five-year milestone](https://www.hamilton.ca/city-council/news-notices/news-releases/citylab-program-celebrates-five-years-hamiltons-hub)

---

*Prepared for the 10 August 2026 meeting. Attendee names and titles should be confirmed on the day — municipal roles change frequently.*
