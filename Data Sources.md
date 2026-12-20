# Data Sources — CARE 2027 Flood Risk Assessment, Hamilton, Ontario

> **Background document, August 2026.** CARE is no longer a case competition. For the current projects, start with the [README](./README.md).

This document catalogues and evaluates data sources relevant to all three parts of the CARE 2027 Hamilton flood case study:

- **Part 1 — Topology and Physics of Flooding:** elevation, precipitation, hydrology, land/soil, and water-level data to model flood extent, depth, and flow.
- **Part 2 — Damage to Buildings and Infrastructure:** building inventories, vulnerability (depth-damage) functions, critical-infrastructure data, and claims history.
- **Part 3 — Financial Impact and Insurance Coverage:** loss/exposure data, solvency/regulatory data, affordability data, climate scenarios, and catastrophe-model platforms.

Each entry is evaluated on **access/cost**, **coverage**, **relevance**, **strengths**, and **limitations**. The catalogue goes beyond the sources named in the Case Study Instructions to reflect the broader landscape a real interdisciplinary team would use.

> **Guiding principle for a student competition:** Build on **free and open sources first** (government, regulator, academic, open-source). Treat **paid** commercial data (MPAC bulk data, CatIQ, MSA, vendor catastrophe models) as benchmarks that practitioners rely on but that students usually cannot license — and use their free public reports where available.

## Two views of the same catalogue

The document is organised **by case-study part** (Parts 1–3 below), which follows the competition brief. [Part 4](#part-4-modelling-view--data-requirements-register) re-cuts the *same* sources **by catastrophe-model module** — geography, hazard, exposure, vulnerability, frequency/event, and financial parameters — and adds an **access tier** and an **actuarial leverage** grade to each, so a team can see which acquisitions actually move the financial answer and which are optional. Use Parts 1–3 to find and evaluate a source; use Part 4 to decide what to chase first and what a neighbourhood-level model can deliver without restricted data.

> **Terminology:** the Case Study Instructions say **EAL** (expected annual loss); the catastrophe-modelling literature and Part 4 below say **AAL** (average annual loss). They are the same quantity — the probability-weighted mean annual loss, i.e. the integral under the exceedance-probability curve.

---

# Part 1: Topology and Physics of Flooding

## Summary

| # | Source | Sub-category | Cost | Priority |
|---|--------|--------------|------|----------|
| 1.1 | NRCan CanElevation (HRDEM / MRDEM) | Elevation / terrain | Free / open | **High** |
| 1.2 | OpenTopography | Elevation / terrain | Free | Medium |
| 1.3 | USGS Earth Explorer | Elevation / imagery | Free | Medium |
| 1.4 | Copernicus (Sentinel) / ERA5 | Imagery / reanalysis | Free | Medium |
| 1.5 | ECCC Historical Climate Data | Precipitation / weather | Free | **High** |
| 1.6 | ECCC Engineering Climate Datasets (IDF) | Rainfall extremes | Free | **High** |
| 1.7 | ClimateData.ca + IDF_CC Tool | Climate-adjusted rainfall | Free | **High** |
| 1.8 | Hamilton Conservation Authority Open Data Hub | Watershed / floodplain | Free / open | **High** |
| 1.9 | Lake Ontario water levels (IJC / DFO-CHS / NOAA) | Lake levels | Free | **High** |
| 1.10 | City of Hamilton Open Data | Stormwater / zoning | Free / open | **High** |
| 1.11 | Ontario GeoHub (LIO / GEO) | Provincial GIS | Free / open | **High** |
| 1.12 | CanSIS — Soil Landscapes of Canada | Soil / permeability | Free | Medium |
| 1.13 | Conservation Halton + Grand River CA | Watershed / floodplain | Free / request | **High** |
| 1.14 | City of Hamilton — Flooding & Drainage Master Servicing Study + stormwater models | Pluvial / urban drainage | Free (reports); request (models) | **High** |
| 1.15 | Neighbourhood & census boundary files | Aggregation geography | Free / open | **High** |

### 1.1 NRCan CanElevation Series — HRDEM & MRDEM — *(CDEM named in instructions)*
- **Access / Cost:** **Free / open data** (Open Government Licence). Via the Open Government Portal and FTP (GeoTIFF).
- **Coverage:** The **High-Resolution DEM (HRDEM)**, ~1 m, LiDAR-derived, includes Digital Terrain Model (DTM) and Digital Surface Model (DSM); ~500,000 km² across eight provinces incl. southern Ontario (Hamilton area covered). The **Medium-Resolution DEM (MRDEM)**, 30 m nationwide, has **replaced the older CDEM** named in the instructions.
- **Relevance:** The foundational terrain input for flood simulation — drainage, watershed delineation, flow paths, and the Niagara Escarpment's effect on flow.
- **Strengths:** Free, high resolution where LiDAR exists, authoritative, DTM+DSM split.
- **Limitations:** LiDAR coverage/vintage varies; large files need GIS skill.
- **Link:** https://open.canada.ca/data/en/dataset/957782bf-847c-4644-a757-e383c0057995

### 1.2 OpenTopography
- **Access / Cost:** **Free** (academic, NSF-funded).
- **Coverage:** Hosts the 1 m HRDEM mosaic of southern Canada (DTM/DSM) plus global topography, with on-the-fly processing and derived products (slope, hillshade).
- **Relevance:** Convenient access/clipping of Canadian LiDAR DEMs and easy derivative generation for hydraulic modeling.
- **Strengths:** Free, easy subsetting, web-processing tools, good for teaching.
- **Limitations:** Mirrors NRCan data; no Hamilton-specific value beyond convenience.
- **Link:** https://portal.opentopography.org

### 1.3 USGS Earth Explorer — *named in instructions*
- **Access / Cost:** **Free** (requires free EROS account).
- **Coverage:** Landsat, Sentinel-2, MODIS, ASTER, **SRTM 1-arcsec DEM**, NAIP aerial photos, radar.
- **Relevance:** Satellite imagery for land-use/impervious-surface mapping and SRTM as a fallback DEM; imagery for historical flood-extent validation.
- **Strengths:** Free, deep archive, multi-sensor.
- **Limitations:** SRTM (~30 m) is coarse vs. Canadian LiDAR; US-centric portal.
- **Link:** https://earthexplorer.usgs.gov

### 1.4 Copernicus (Sentinel) / ERA5 Reanalysis
- **Access / Cost:** **Free** (Copernicus Data Space Ecosystem; Climate Data Store for ERA5).
- **Coverage:** Sentinel-1 radar (flood-extent mapping through cloud), Sentinel-2 optical; **ERA5** global reanalysis (precipitation, wind, pressure) hourly back to 1940.
- **Relevance:** Sentinel-1 is excellent for observed flood-extent calibration; ERA5 fills gaps in station precipitation and supports event reconstruction.
- **Strengths:** Free, frequent revisits, all-weather radar, long reanalysis record.
- **Limitations:** ERA5 coarse (~31 km) for urban flooding; processing pipeline required.
- **Link:** https://dataspace.copernicus.eu · https://cds.climate.copernicus.eu

### 1.5 Environment and Climate Change Canada — Historical Climate Data — *named in instructions*
- **Access / Cost:** **Free.**
- **Coverage:** Station-level historical precipitation, temperature, and hourly/daily/monthly records across Canada (climate.weather.gc.ca).
- **Relevance:** Observed precipitation records to define design storms and drive/validate runoff and flood models.
- **Strengths:** Free, authoritative, long records, Hamilton-area stations.
- **Limitations:** Station gaps/discontinuities; point data needs spatial interpolation.
- **Link:** https://climate.weather.gc.ca

### 1.6 ECCC Engineering Climate Datasets — IDF Curves
- **Access / Cost:** **Free.**
- **Coverage:** Short-duration rainfall **Intensity-Duration-Frequency (IDF)** statistics for 549 locations nationwide; downloadable tables/graphs with documentation.
- **Relevance:** IDF curves are the standard input for design-storm return periods feeding stormwater (SWMM) and rational-method runoff calculations.
- **Strengths:** Free, engineering-grade, station-specific.
- **Limitations:** Based on historical stationarity (no climate trend) — pair with 1.7.
- **Link:** https://climate.weather.gc.ca/prods_servs/engineering_e.html

### 1.7 ClimateData.ca + Western University IDF_CC Tool
- **Access / Cost:** **Free.**
- **Coverage:** Downscaled Canadian climate projections; **climate-change-scaled IDF data** on ClimateData.ca; the **IDF_CC** web tool updates local extreme-rainfall stats for climate change (pre-loaded with 898 ECCC stations).
- **Relevance:** Produces **forward-looking design storms** to test future flood scenarios — directly supports the "climate change projections" requirement.
- **Strengths:** Free, Canada-localized, bridges to Part 3 climate scenarios.
- **Limitations:** Scenario/methodology choices require judgement.
- **Links:** https://climatedata.ca · https://www.idf-cc-uwo.ca

### 1.8 Hamilton Conservation Authority — Open Data Hub
- **Access / Cost:** **Free / open** (CSV, KML, GeoJSON, GeoTIFF; WMS/WFS APIs).
- **Coverage:** Watershed boundaries, stream networks, elevation, and land cover for **Spencer Creek, Red Hill Creek**, Chedoke, Borer's Creek, etc. — the exact local watersheds the case study highlights.
- **Relevance:** The single most Hamilton-specific hydrology source — regulatory floodplains, subwatershed studies, and stream data for calibrating the physical model.
- **Strengths:** Free, hyper-local, multi-format, API access, authoritative for Hamilton watersheds.
- **Limitations:** Floodplain mapping is not on the open hub and must be requested; the Regulated Areas layer is not a substitute for a floodplain. Resolution/recency varies by watershed; some studies are PDF-only.
- **Links:** https://conservationhamilton.ca · https://hca-open-data-camaps.hub.arcgis.com

### 1.9 Lake Ontario Water Levels — IJC / DFO-CHS / NOAA
- **Access / Cost:** **Free.**
- **Coverage:** **IJC** daily mean Lake Ontario levels (six gauges incl. Toronto/Port Weller); **DFO Canadian Hydrographic Service** (33 Canadian-shore stations); **NOAA GLERL/CO-OPS** records back to 1860 and the Lake Ontario Operational Forecast System (LOOFS).
- **Relevance:** Lake-level boundary conditions are critical given Hamilton's position at the west end of Lake Ontario — needed for coastal/lakeshore flood and backwater scenarios.
- **Strengths:** Free, long high-quality records, real-time + forecast.
- **Limitations:** Multiple agencies/datums to reconcile (CGVD2013 vs. IGLD).
- **Links:** https://ijc.org/en/loslrb/watershed/water-levels · https://www.glerl.noaa.gov/data/wlevels/

### 1.10 City of Hamilton — Open Data — *named in instructions*
- **Access / Cost:** **Free / open** (ArcGIS Open Data / open.hamilton.ca).
- **Coverage:** Stormwater infrastructure ("3 Waters"), zoning, land use, infrastructure, and municipal boundaries.
- **Relevance:** Urban drainage network (storm sewers, culverts, retention ponds) and land use / impervious surfaces for the urban hydrology model.
- **Strengths:** Free, local, downloadable, regularly updated.
- **Limitations:** Some asset detail restricted; completeness varies by layer.
- **Link:** https://open.hamilton.ca

### 1.11 Ontario GeoHub — Land Information Ontario (now Geospatial Ontario / GEO)
- **Access / Cost:** **Free / open** (Open Government Licence – Ontario).
- **Coverage:** Road networks, wetlands, rivers/streams, soils, bedrock, orthophotography, satellite imagery, land cover, municipal boundaries.
- **Relevance:** Provincial-scale watershed, hydrography, and land-cover layers to extend beyond city limits and fill gaps in municipal data.
- **Strengths:** Free, broad provincial coverage, web services.
- **Limitations:** Provincial scale can be coarser than municipal/HCA data.
- **Link:** https://geohub.lio.gov.on.ca

### 1.12 CanSIS — Soil Landscapes of Canada (SLC)
- **Access / Cost:** **Free** (FGDB, GeoJSON, CSV).
- **Coverage:** National soil/landscape attributes (drainage, texture) at ~1:1M scale via the National Soil Database.
- **Relevance:** Soil permeability/infiltration parameters for runoff and the rational method.
- **Strengths:** Free, national, authoritative.
- **Limitations:** Coarse 1:1M scale — supplement with local/urban soil surveys.
- **Link:** https://sis.agr.gc.ca/cansis/

### 1.13 Conservation Halton & Grand River Conservation Authority
- **Access / Cost:** **Free / open** for regulatory extents and general watershed layers; underlying hydraulic model outputs (multi-return-period water-surface elevations, cross-sections) generally by **request**, sometimes under a data-sharing agreement.
- **Coverage:** The amalgamated City of Hamilton is **not** wholly within Hamilton Conservation Authority. Conservation Halton covers the eastern/Waterdown–Grindstone side; the Grand River Conservation Authority covers the western upper-watershed portion around Sheffield/Rockton. Each authority holds its own floodplain mapping and hydraulic models.
- **Relevance:** Determines **which authority to approach for which neighbourhood**. A model built only on HCA data (1.8) will have holes in Hamilton's east and west edges.
- **Strengths:** Free regulatory extents; authoritative and locally calibrated within each jurisdiction.
- **Limitations:** Three authorities means three mapping vintages, datums, and modelling conventions to reconcile before the depth grids are comparable across the city.
- **Links:** https://www.conservationhalton.ca · https://www.grandriver.ca · https://geohub.lio.gov.on.ca (CA jurisdiction boundaries)

### 1.14 City of Hamilton — Flooding & Drainage Master Servicing Study and Stormwater Models
- **Access / Cost:** **Free** study reports and public summaries; the underlying calibrated **stormwater/drainage models** (e.g. PCSWMM/dual-drainage networks) require a **request or data-sharing agreement** with the City.
- **Coverage:** City-wide flooding and drainage master servicing work, sewer-shed capacity assessments, basement-flooding remediation areas, and the Protective Plumbing (3P) rebate program footprint.
- **Relevance:** **Hamilton's most damaging floods have been urban/pluvial, not riverine** — the 26 July 2009 storm dropped well over 100 mm in three hours over the Red Hill Creek watershed (one gauge recorded 91 mm in a single hour) and the 22 July 2012 storm produced widespread basement flooding. Conservation-authority riverine floodplain mapping does **not** capture sewer-backup or overland urban flooding, so a model built on CA maps alone will systematically understate Hamilton loss. This is the single most important local nuance in the whole catalogue.
- **Strengths:** The only source that represents the peril actually driving Hamilton claims; ties directly to the sewer-backup/overland-water endorsements priced in Part 3.
- **Limitations:** Model files are not open data; some sewer-asset detail is withheld. Absent a City agreement, proxy pluvial hazard from HRDEM-derived depressions/flow accumulation (1.1) plus IDF design storms (1.6–1.7), and state the approximation.
- **Links:** https://www.hamilton.ca/city-council/plans-strategies/master-plans-studies/flooding-and-drainage-master-servicing-study · https://www.hamilton.ca/home-neighbourhood/home-property/basement-flooding

### 1.15 Neighbourhood & Census Boundary Files — the aggregation frame
- **Access / Cost:** **Free / open.**
- **Coverage:** City of Hamilton neighbourhood boundaries (100+ planning units) via open.hamilton.ca; Statistics Canada cartographic boundary files for dissemination areas (DA), census tracts (CT), and census subdivisions.
- **Relevance:** Defines the polygons every EP curve, AAL figure, and premium is reported against, and provides the join key between the loss model and census income/tenure data used for affordability and subsidy analysis. Deciding this frame early avoids re-aggregating results later.
- **Strengths:** Free, stable, authoritative, and directly joinable to StatCan demographics (2.8, 3.11).
- **Limitations:** 100+ neighbourhoods is more granularity than the hazard data can support — cluster to a manageable set of flood-exposed zones. Neighbourhood boundaries do not nest cleanly inside census geography, so plan an area-weighted or footprint-weighted crosswalk.
- **Links:** https://open.hamilton.ca · https://www.statcan.gc.ca/en/geography

---

# Part 2: Damage to Buildings and Infrastructure

## Summary

| # | Source | Sub-category | Cost | Priority |
|---|--------|--------------|------|----------|
| 2.1 | MPAC | Building inventory / valuation | Free (own/limited); paid (bulk) | **High** |
| 2.2 | StatCan Open Database of Buildings (ODB) | Building footprints | Free / open | **High** |
| 2.3 | Microsoft / OpenStreetMap footprints | Building footprints | Free / open | Medium |
| 2.4 | HAZUS (FEMA) + NRCan Hazus-Canada | Damage / vulnerability functions | Free | **High** |
| 2.5 | FEMA FAST tool | Open-source loss tool | Free / open | Medium |
| 2.6 | Insurance Bureau of Canada — claims | Historical flood claims | Free (aggregate) | **High** |
| 2.7 | Institute for Catastrophic Loss Reduction (ICLR) | Research / vulnerability | Free | **High** |
| 2.8 | Statistics Canada | Building age/type by census | Free | **High** |
| 2.9 | City of Hamilton + Ontario GeoHub | Critical infrastructure | Free / open | **High** |
| 2.10 | Public Safety Canada | Critical infrastructure / hazards | Free | Medium |
| 2.11 | NRCan/PSC Canadian flood vulnerability functions (2017) | Depth-damage curves (Canadian) | Free | **High** |
| 2.12 | Ontario residential depth-damage curves + probabilistic curve literature | Depth-damage curves (regional/uncertainty) | Free | Medium |
| 2.13 | Contents-value ratios (derived convention) | Contents exposure | Free (derived) | Medium |

### 2.1 MPAC (Municipal Property Assessment Corporation) — *named in instructions*
- **Access / Cost:** **Tiered.** Property owners view their own (and limited other) data **free** via *AboutMyProperty*; municipalities/appellants get reports free in specific contexts; **bulk/third-party assessment data is paid** under MPAC's data-release guidelines.
- **Coverage:** ~5.6 million Ontario properties — assessed values, construction type, age, square footage, occupancy.
- **Relevance:** The authoritative building inventory for classifying Hamilton's stock and estimating replacement/repair costs in depth-damage calculations.
- **Strengths:** Comprehensive, Ontario-authoritative, rich attributes.
- **Limitations:** Bulk data is **paid** and access-restricted (privacy); students likely limited to aggregate/sample use. Combine with free footprints (2.2) and StatCan (2.8).
- **Link:** https://www.mpac.ca

### 2.2 Statistics Canada — Open Database of Buildings (ODB)
- **Access / Cost:** **Free / open** (Open Government Licence; zipped shapefiles).
- **Coverage:** ~4.4 million building footprints aggregated from 107 government open-data sources (incl. Ontario/Hamilton).
- **Relevance:** Free building footprints to define the exposed building set, count structures by flood zone, and join to attributes.
- **Strengths:** Free, national, OSM-compatible licence.
- **Limitations:** Footprints only (limited attributes); coverage/recency varies by municipality.
- **Link:** https://www.statcan.gc.ca/en/lode/databases/odb

### 2.3 Microsoft Building Footprints / OpenStreetMap
- **Access / Cost:** **Free / open** (ODbL for OSM).
- **Coverage:** ML-derived Canadian building footprints (Microsoft) and crowd-sourced OSM buildings, roads, and POIs.
- **Relevance:** Gap-filling/cross-validation of building footprints and quick infrastructure context (roads, bridges, facilities).
- **Strengths:** Free, global, frequently updated.
- **Limitations:** Variable completeness/attribution; OSM quality is uneven locally.
- **Link:** https://www.openstreetmap.org · https://github.com/microsoft/CanadianBuildingFootprints

### 2.4 HAZUS (FEMA) + NRCan Hazus-Canada — *(HAZUS named in instructions)*
- **Access / Cost:** **Free** (HAZUS software + technical manuals; NRCan co-developing a Canadian version under a FEMA agreement).
- **Coverage:** Standardized **depth-damage and fragility functions**, building/infrastructure inventory schema, and multi-hazard loss methodology. Canadian flood applications documented (e.g., Fredericton case studies).
- **Relevance:** The standard, defensible source of depth-damage curves and a full loss-estimation framework for Part 2 — and feeds Part 3's loss modeling.
- **Strengths:** Free, peer-reviewed, North American adaptation underway, transparent methodology.
- **Limitations:** Default curves are US-derived (FIA data through 2001) and need Canadian calibration; software is data-hungry.
- **Links:** https://www.fema.gov/flood-maps/products-tools/hazus · NRCan Hazus-Canada methodology (Tandfonline / NRCan)

### 2.5 FEMA FAST (Flood Assessment Structure Tool)
- **Access / Cost:** **Free / open source.**
- **Coverage:** Lightweight tool combining structure data + flood depths + damage functions — an open alternative to full HAZUS flood modeling.
- **Relevance:** Faster, scriptable damage estimation for a defined Hamilton structure inventory.
- **Strengths:** Free, transparent, easier than full HAZUS.
- **Limitations:** Less comprehensive than HAZUS; requires curated inputs.
- **Link:** https://www.fema.gov/sites/default/files/documents/fema_flood-assessment-structure-tool.pdf

### 2.6 Insurance Bureau of Canada — Historical Flood Claims — *named in instructions*
- **Access / Cost:** **Free** aggregate reports; granular claims data is **members-only**.
- **Coverage:** Industry water-damage/flood claims trends and catastrophic-event loss commentary.
- **Relevance:** Empirical anchor for calibrating/validating depth-damage outputs against real claim severities.
- **Strengths:** Authoritative, Canada-specific, free headline data.
- **Limitations:** Micro-level claims not public; aggregate not Hamilton-specific.
- **Link:** https://www.ibc.ca

### 2.7 Institute for Catastrophic Loss Reduction (ICLR)
- **Access / Cost:** **Free** publications and tools.
- **Coverage:** P&C-industry-founded research institute (Western University). Basement-flooding and urban-flood vulnerability research, mitigation guidance, the **CatView** natural-hazard GIS portal, and the **IDF_CC** tool. Reports such as *Making Flood Insurable for Canadian Homeowners* and *An Assessment of Flood Risk Management in Canada*.
- **Relevance:** Canadian-specific flood vulnerability/mitigation evidence to refine damage functions and connect Part 2 damages to Part 3 insurability/mitigation.
- **Strengths:** Free, Canadian, practitioner-oriented, bridges damage and insurance.
- **Limitations:** Research/guidance rather than raw structured datasets.
- **Link:** https://www.iclr.org/flooding/

### 2.8 Statistics Canada — Building Age & Construction Type — *named in instructions*
- **Access / Cost:** **Free** (Census of Population; most tables).
- **Coverage:** Dwelling age, structural type, and tenure by census tract / dissemination area.
- **Relevance:** Building-stock characterization by neighbourhood to assign vulnerability classes where MPAC bulk data is unavailable.
- **Strengths:** Free, neighbourhood granularity, authoritative.
- **Limitations:** Census categories are coarse vs. engineering classes; periodic updates.
- **Link:** https://www.statcan.gc.ca

### 2.9 City of Hamilton + Ontario GeoHub — Critical Infrastructure — *(City of Hamilton named in instructions)*
- **Access / Cost:** **Free / open.**
- **Coverage:** Municipal infrastructure asset inventories, critical-facility locations (water/wastewater, roads, bridges), plus provincial layers (hospitals, utilities) via GeoHub.
- **Relevance:** Maps critical infrastructure and interdependencies (e.g., power → hospitals) for cascading-failure and network analysis.
- **Strengths:** Free, local + provincial, downloadable.
- **Limitations:** Security-sensitive asset detail may be withheld; completeness varies.
- **Links:** https://open.hamilton.ca · https://geohub.lio.gov.on.ca

### 2.10 Public Safety Canada — Critical Infrastructure & Hazard Data
- **Access / Cost:** **Free.**
- **Coverage:** National critical-infrastructure framework, the National Risk Profile flood backgrounders, and (cross-cutting) the Canadian Disaster Database.
- **Relevance:** Context for critical-infrastructure interdependencies and national flood risk framing.
- **Strengths:** Free, authoritative national perspective.
- **Limitations:** High-level; not asset-level for Hamilton.
- **Link:** https://www.publicsafety.gc.ca

### 2.11 NRCan / Public Safety Canada — *Canadian Guidelines and Database of Flood Vulnerability Functions* (2017)
- **Access / Cost:** **Free** (published via the Hazus-Canada program).
- **Coverage:** The Canadian standard library of flood **depth-damage functions** — separate structure and contents curves by occupancy class, with documented derivation and guidance on selection and application.
- **Relevance:** This is the **default vulnerability module** for a Canadian flood loss model and should be preferred over raw US HAZUS curves (2.4). Using it removes the "your damage functions are American" objection that otherwise undermines every downstream AAL and premium figure.
- **Strengths:** Free, Canadian, purpose-built to pair with Hazus-Canada inventory schemas, methodologically documented.
- **Limitations:** National in scope — not Hamilton-calibrated; basement-specific and sewer-backup damage remains weakly represented relative to how much of Hamilton's loss it drives (see 1.14).
- **Links:** https://www.publicsafety.gc.ca · NRCan flood mapping guidelines series (https://natural-resources.canada.ca/science-data/science-research/natural-hazards/federal-flood-mapping-guidelines)

### 2.12 Ontario Residential Depth-Damage Curves & Probabilistic Curve Literature
- **Access / Cost:** **Free.**
- **Coverage:** *Development of Flood Depth-Damage Curves for Residential Homes in Ontario* (Environment Canada / Ontario Ministry of Natural Resources, **1985**) — the classic Ontario-specific residential curve set; plus peer-reviewed **probabilistic depth-damage curves** (e.g. Nature Hazards / southern-Ontario studies) that express damage as a distribution rather than a point estimate.
- **Relevance:** The Ontario curves give a regional cross-check on the national functions (2.11); the probabilistic curves let a team carry **vulnerability uncertainty through to the EP tail** instead of treating the damage ratio as known — which materially widens the 1-in-100/1-in-250 loss estimates that drive capital and coverage-limit discussion.
- **Strengths:** Free; regionally and methodologically closer to Hamilton than US defaults; supports honest uncertainty bands.
- **Limitations:** The Ontario curve set is **1985-vintage** — building stock, finishes, and contents values have changed substantially; re-base to current costs rather than using its dollar values directly.
- **Link:** https://link.springer.com/article/10.1007/s11069-019-03622-3

### 2.13 Contents Value — Derived Ratio Convention
- **Access / Cost:** **Free (derived assumption, not a dataset).**
- **Coverage:** Contents value expressed as a percentage of structure replacement cost by occupancy — the Hazus convention is roughly **50% residential, 100% commercial, 150% industrial**.
- **Relevance:** Contents are a large share of flood loss (and in basement flooding often the *dominant* share), but no Canadian contents-value dataset exists at building level. The ratio convention is the standard workaround and requires only the occupancy classification already needed for vulnerability curve selection.
- **Strengths:** No acquisition needed; transparent and easily sensitivity-tested.
- **Limitations:** A blunt assumption — document it explicitly and run it as a sensitivity, since AAL scales linearly with it.

---

# Part 3: Financial Impact and Insurance Coverage

Part 3 asks teams to estimate expected annual losses (EAL), price flood insurance premiums, assess affordability and uptake, model insurer solvency/reinsurance, and evaluate the role of government in catastrophic scenarios.

## Summary

| # | Source | Category | Cost | Priority |
|---|--------|----------|------|----------|
| 3.1 | Insurance Bureau of Canada (IBC) | Industry loss/exposure | Free reports; members-only detail | **High** |
| 3.2 | CatIQ | Industry loss/exposure | Paid subscription | Medium (benchmark) |
| 3.3 | MSA Research | Insurer financials | Paid subscription | Medium (solvency) |
| 3.4 | Swiss Re sigma / Munich Re NatCatSERVICE | Global cat-loss benchmarks | Free reports; paid DB | Medium |
| 3.5 | Public Safety Canada — Canadian Disaster Database | Disaster cost history | Free / open | **High** |
| 3.6 | Parliamentary Budget Officer (PBO) | Fiscal/disaster projections | Free | **High** |
| 3.7 | DFAA / National Flood Insurance Program | Govt. cost-sharing & policy | Free | **High** |
| 3.8 | OSFI (MCT, B-15, SCSE, returns) | Solvency / regulation | Free | **High** |
| 3.9 | Bank of Canada / OSFI climate scenarios | Climate stress testing | Free | Medium-High |
| 3.10 | FSRA (Ontario) | Provincial regulation | Free | Medium |
| 3.11 | Statistics Canada | Affordability / socioeconomic | Free | **High** |
| 3.12 | CMHC — Housing Market Information Portal | Property values / mortgages | Free | **High** |
| 3.13 | IPCC + ClimateData.ca | Climate scenarios | Free | **High** |
| 3.14 | Commercial cat models (RMS, Verisk, JBA, Fathom, KatRisk) | Loss engine | Paid (enterprise) | Low (reference) |
| 3.15 | Oasis Loss Modelling Framework | Open-source cat-model platform | Free / open | **High** |
| 3.16 | NRCan flood mapping / Flood Risk Finder | Hazard exposure | Free / open | **High** |
| 3.17 | CIA / SOA / CAS actuarial research | Methodology | Free | **High** |
| 3.18 | Actuaries Climate Index / ACRI | Climate-loss index | Free | Medium |
| 3.19 | Task Force *Adapting to Rising Flood Risk* (2022) + Bank of Canada SDP 2023-33 | National AAL benchmarks | Free | **High** |

## 3A. Insurance Industry Loss & Exposure Data

### 3.1 Insurance Bureau of Canada (IBC) — *named in instructions*
- **Access / Cost:** **Free** public reports/news; granular industry loss/exposure data is **members-only**.
- **Coverage:** Annual catastrophe insured-loss totals, flood commentary, and exposure estimates (~1.5M high-risk homes; 80% of cities partly on floodplains). IBC was a participant in the federal Task Force whose 2022 *Adapting to Rising Flood Risk* report is catalogued at **3.19** (the report itself is a Public Safety Canada publication, not an IBC one).
- **Relevance:** Anchors industry loss magnitudes and frames the national flood-program and affordability/uptake debate.
- **Strengths:** Authoritative, Canada-specific, free headlines, flood-policy focus.
- **Limitations:** No public micro-data; aggregate, not Hamilton-specific.
- **Link:** https://www.ibc.ca

### 3.2 CatIQ (Catastrophe Indices and Quantification Inc.)
- **Access / Cost:** **Paid subscription** (PERILS AG subsidiary). Public blog/press releases free.
- **Coverage:** Per-event insured-loss indices; annual Industry Exposure Database (2026: ~CAD 23T property sums insured); insured-vs-societal loss splits (CAD 2.4B / 3.4B in 2025).
- **Relevance:** Gold-standard benchmark for event losses and the insured-vs-economic "protection gap."
- **Strengths:** Granular, per-event, Canada-specific.
- **Limitations:** Subscription cost; full data out of reach for students (use free press releases).
- **Link:** https://public.catiq.com

### 3.3 MSA Research
- **Access / Cost:** **Paid** (*MSA Researcher* platform; ~90% of industry).
- **Coverage:** Insurer-level financials, capital, premiums, loss ratios, benchmarking.
- **Relevance:** Supports insurer **solvency/reinsurance** modeling (capital adequacy, PML coverage).
- **Strengths:** Most comprehensive Canadian insurer financial database.
- **Limitations:** Paid; OSFI public returns (3.8) are the free substitute.
- **Link:** https://www.msaresearch.com

### 3.4 Swiss Re *sigma* / Munich Re *NatCatSERVICE*
- **Access / Cost:** **Free** report PDFs; underlying databases paid/restricted.
- **Coverage:** Global/regional natural-catastrophe insured and economic losses, long series, peril breakdowns.
- **Relevance:** Benchmarks for loss trends, the global protection gap, and reinsurance context.
- **Strengths:** Long consistent series; respected methodology; free reports.
- **Limitations:** Global focus; little Hamilton/Canada granularity.
- **Links:** https://www.swissre.com/institute · https://www.munichre.com/en/solutions/reinsurance-property-casualty/natcatservice.html

## 3B. Government Disaster Cost & Policy Data

### 3.5 Public Safety Canada — Canadian Disaster Database (CDD)
- **Access / Cost:** **Free / open** (full spreadsheet via Open Government Portal; geospatial viewer).
- **Coverage:** 1,000+ disasters since 1900 — fatalities, evacuations, and **estimated total costs**, with a built-in CPI normalization tool.
- **Relevance:** Historical Canadian flood frequency/severity for fitting loss distributions and exceedance-probability curves.
- **Strengths:** Free, long history, normalizable, machine-readable.
- **Limitations:** Coarse cost estimates; finalized only post-event; not building-level.
- **Link:** https://www.publicsafety.gc.ca/cnt/rsrcs/cndn-dsstr-dtbs/index-en.aspx

### 3.6 Parliamentary Budget Officer (PBO)
- **Access / Cost:** **Free** independent fiscal analysis.
- **Coverage:** **DFAA** cost projections — floods the costliest disaster type (~$1.2B/yr DFAA support); total disaster costs rising from ~$881M/yr (2010–24) to ~$1.8B/yr (2025–34).
- **Relevance:** Quantifies government fiscal exposure — central to the "role of government" question.
- **Strengths:** Independent, transparent, forward-looking.
- **Limitations:** National aggregates, not Hamilton-specific.
- **Link:** https://www.pbo-dpb.ca

### 3.7 DFAA & the National Flood Insurance Program (program design)
- **Access / Cost:** **Free** federal policy documents.
- **Coverage:** DFAA cost-sharing formula; design of Canada's forthcoming low-cost **National Flood Insurance Program** (Crown reinsurance + high-risk subsidy, premium caps, ~$31.7M + $15M seed funding, targeted launch ~2026).
- **Relevance:** Reference design for the policy options teams must evaluate (mandatory coverage, subsidies, reinsurance backstops).
- **Strengths:** Directly on-topic; defines real Canadian policy framework.
- **Limitations:** Still evolving; final parameters not fully public.
- **Link:** https://www.ibc.ca/issues-and-advocacy/climate/canadians-need-flood-protection

## 3C. Regulatory & Solvency Data

### 3.8 OSFI — *named in instructions*
- **Access / Cost:** **Free.**
- **Coverage:** **MCT (Minimum Capital Test)** for P&C insurers; **Guideline B-15** (Climate Risk Management, updated March 2025); **Standardized Climate Scenario Exercise (SCSE)** incl. flood-exposed regions; public insurer financial returns.
- **Relevance:** Backbone for solvency, capital modeling (TVaR/PML), and reinsurance need — and a free substitute for MSA at the regulatory-return level.
- **Strengths:** Authoritative, free, defines capital requirements.
- **Limitations:** Dense documents; returns require parsing.
- **Link:** https://www.osfi-bsif.gc.ca

### 3.9 Bank of Canada / OSFI Climate Scenario Analysis
- **Access / Cost:** **Free** reports.
- **Coverage:** 2022 BoC-OSFI Climate Scenario Analysis Pilot and a follow-on flood project on residential real-estate lending exposure (basis for SCSE region selection).
- **Relevance:** Methodology for flood-driven financial stress testing.
- **Strengths:** Canadian, flood-specific, rigorous.
- **Limitations:** Focused on lender/insurer exposure, not premium pricing.
- **Link:** https://www.bankofcanada.ca/2022/01/bank-canada-osfi-pilot-helps-canadian-financial-sector-assess-climate-change-risks/

### 3.10 FSRA (Financial Services Regulatory Authority of Ontario)
- **Access / Cost:** **Free.**
- **Coverage:** Ontario market conduct, property/auto insurance regulation, consumer protection.
- **Relevance:** Provincial regulatory backdrop for a Hamilton-focused product.
- **Strengths:** Ontario-specific, free.
- **Limitations:** Less tied to flood capital/pricing than OSFI.
- **Link:** https://www.fsrao.ca

## 3D. Socioeconomic & Affordability Data

### 3.11 Statistics Canada — *named in instructions*
- **Access / Cost:** **Free** (most tables; some custom tabulations paid).
- **Coverage:** Household income (Census, Canadian Income Survey), the **Canadian Index of Multiple Deprivation (CIMD)**, and research on flooding–deprivation intersections.
- **Relevance:** Core inputs for affordability (premium-to-income ratios by Hamilton neighbourhood) and equity/uptake.
- **Strengths:** Authoritative, neighbourhood-level, free, existing flood-deprivation research.
- **Limitations:** Income data lags; not flood-specific alone.
- **Link:** https://www.statcan.gc.ca

### 3.12 CMHC — Housing Market Information Portal (HMIP) — *named in instructions*
- **Access / Cost:** **Free** portal.
- **Coverage:** Property/housing values, income ranges, mortgage and debt indicators to census-tract level.
- **Relevance:** Property values feed ground-up loss and insured-value (TIV) estimates; mortgage data inform affordability and lender exposure.
- **Strengths:** Free, fine geography, authoritative.
- **Limitations:** Market-level values, not individual replacement costs (pair with MPAC).
- **Link:** https://www03.cmhc-schl.gc.ca/hmip-pimh

## 3E. Climate Scenario Data

### 3.13 IPCC + Canadian Climate Projections — *named in instructions*
- **Access / Cost:** **Free** (IPCC AR6; ClimateData.ca; ECCC).
- **Coverage:** Precipitation-intensity projections, RCP/SSP scenarios, climate-adjusted IDF curves.
- **Relevance:** Drives forward-looking loss adjustment — shifting EAL and EP curves under climate change.
- **Strengths:** Free, authoritative, Canadian-localized options.
- **Limitations:** Translating projections into loss multipliers needs hydrological modeling (links to Part 1).
- **Links:** https://www.ipcc.ch · https://climatedata.ca

## 3F. Catastrophe Modeling Platforms

### 3.14 Commercial Cat Model Vendors — Moody's RMS, Verisk, JBA, Fathom, KatRisk
- **Access / Cost:** **Paid / enterprise.** Increasingly accessible via open platforms (Moody's IRP, Verisk Model Exchange, Oasis). Verisk/KatRisk/RMS underpin the US NFIP "Risk Rating 2.0."
- **Coverage:** Probabilistic flood event sets, depth grids, vulnerability functions, financial loss modules.
- **Relevance:** Industry-standard engines for stochastic event sets, EP curves, and PML/TVaR.
- **Strengths:** Validated, granular, production-grade.
- **Limitations:** Prohibitively expensive for students; pricing not public. Use methodology papers as reference.
- **Links:** https://www.moodys.com/web/en/us/capabilities/catastrophe-modeling.html · https://www.jbarisk.com · https://www.fathom.global

### 3.15 Oasis Loss Modelling Framework (LMF)
- **Access / Cost:** **Free / open source** (BSD-3, GitHub).
- **Coverage:** Full simulation engine, standardized hazard/vulnerability formats, financial module, web UI + API (e.g., the open Future Danube flood model).
- **Relevance:** Lets a team **actually build and run** a catastrophe model end-to-end without licensing — event sets, depth-damage curves (Part 2), insured losses with deductibles/limits.
- **Strengths:** Free, industry-grade, transparent, extensible.
- **Limitations:** Technical setup; team supplies Hamilton hazard/vulnerability data.
- **Links:** https://oasislmf.org · https://github.com/oasislmf

### 3.16 NRCan Flood Mapping — FHIMP, Flood Risk Finder, Canada Flood Map Inventory
- **Access / Cost:** **Free / open data** (National Adaptation Strategy; $164.2M FHIMP, 2024–2028).
- **Coverage:** Canada's **Flood Risk Finder** (first national public flood hazard/risk portal, provincial opt-in), the **Canada Flood Map Inventory** (address-searchable), regional maps via GEO.CA.
- **Relevance:** Defines the exposed asset footprint — which Hamilton properties fall in which flood zones — the spatial basis for assigning losses and risk-based premiums.
- **Strengths:** Free, official, improving coverage.
- **Limitations:** Coverage still being completed; Hamilton availability depends on Ontario opt-in (HCA mapping in 1.8 is the local complement).
- **Link:** https://natural-resources.canada.ca/science-data/science-research/natural-hazards/flood-mapping

## 3G. Actuarial Methodology & Climate-Loss Indices

### 3.17 CIA / SOA / CAS Flood & Climate Research
- **Access / Cost:** **Free** publications.
- **Coverage:** The joint 2018 report *Incorporation of Flood and Other Catastrophe Model Results into Pricing and Underwriting*, plus CIA climate practice-area resources and CAS climate research.
- **Relevance:** Direct methodological guidance on premium calculation, loading, and embedding cat-model output into pricing — tailored to Canadian actuaries.
- **Strengths:** Free, actuary-focused, Canada-relevant, peer-reviewed.
- **Limitations:** Guidance, not data; pair with loss/exposure sources.
- **Link:** https://www.cia-ica.ca/actuaries/practice-areas/climate/

### 3.18 Actuaries Climate Index (ACI) & Actuaries Climate Risk Index (ACRI)
- **Access / Cost:** **Free** data downloads.
- **Coverage:** ACI tracks climate-extreme frequency and sea-level change; ACRI links extremes to economic/human losses. Hamilton falls in the **Northeast Forest (NEF)** region.
- **Relevance:** Free index for climate-loss trend signals and as a modeling covariate.
- **Strengths:** Free, profession-sponsored (incl. CIA), regional.
- **Limitations:** Coarse regional resolution — a trend indicator, not Hamilton-specific pricing.
- **Link:** https://actuariesclimateindex.org/data/

### 3.19 National AAL Benchmarks — Task Force on Flood Insurance and Relocation (2022) & Bank of Canada SDP 2023-33
- **Access / Cost:** **Free** (both full reports public).
- **Coverage:**
  - *Adapting to Rising Flood Risk: An Analysis of Insurance Solutions for Canada* (Canada's Task Force on Flood Insurance and Relocation, published through Public Safety Canada, August 2022) — the analytical basis for Canada's national flood insurance program: residual-risk sizing, subsidy and premium-cap design, high-risk household counts, relocation options.
  - Bank of Canada **Staff Discussion Paper 2023-33**, *Climate-Related Flood Risk to Residential Lending Portfolios in Canada* (December 2023) — an address-level national flood loss study finding roughly **$3 billion per year** in expected structural and contents damages, with about **90% of damage concentrated in ~10% of residential properties**.
- **Relevance:** Two things at once. First, a **methodological precedent** — SDP 2023-33 builds AAL from hazard × exposure × vulnerability at address level, the exact chain Part 4 describes, and documents its choices. Second, a **sanity check**: Hamilton is ~2% of Canada's dwellings, so a Hamilton AAL wildly out of line with a ~$3B national figure scaled for local exposure and hazard is a signal to re-check the model. The 90/10 concentration finding is also the empirical backbone of the affordability and cross-subsidy argument — it predicts that Hamilton risk-based premiums will be extremely skewed across neighbourhoods, and a model that produces a flat premium surface has probably lost the hazard signal.
- **Strengths:** Free, Canadian, recent, peer-reviewed/official, and directly comparable in method to what teams are being asked to build.
- **Limitations:** National in scope — no Hamilton breakdown; the underlying hazard data (a commercial national flood model) is not itself released, so the figures are benchmarks to compare against, not inputs to reuse.
- **Links:** https://www.publicsafety.gc.ca/cnt/rsrcs/pblctns/dptng-rsng-fld-rsk-2022/index-en.aspx · https://www.bankofcanada.ca/2023/12/staff-discussion-paper-2023-33/

---

# Part 4: Modelling View — Data Requirements Register

Parts 1–3 catalogue sources by case-study section. This part re-cuts the same landscape **by catastrophe-model module**, which is how the data actually enters a loss calculation:

> **hazard** (how deep, how often) × **exposure** (what is at risk and what it is worth) × **vulnerability** (how damage relates to depth), aggregated over a **geography** frame, converted to a loss distribution by a **frequency/event** layer, and turned into premiums by **financial parameters**.

Every actuarial output — AAL, technical premium, PML/TVaR, affordability — falls out of that chain. Two extra columns are added here that Parts 1–3 do not carry:

**Access tier**
- **Free** — publicly downloadable at no cost.
- **Request** — a public body holds it and releases it on request, sometimes under a licence, often at no cost.
- **Agreement** — requires a formal data-sharing agreement (institutional or municipal).
- **Licence** — commercial product, paid.

**Actuarial leverage** — how directly the layer moves the financial answer: **A** = high, **B** = medium, **C** = low. Use it to triage effort. A team with limited time should secure every A before refining any B.

Cross-references (§) point back to the full evaluation in Parts 1–3.

## 4.1 Geography — the aggregation frame

| Data type | Source | Access | Leverage | Note |
|---|---|---|---|---|
| Neighbourhood boundaries | Open Hamilton (§1.15) | Free | B | The polygons each EP curve and premium is reported against. 100+ units — cluster the flood-exposed ones. |
| Census geography (DA / CT) | StatCan boundary files (§1.15) | Free | B | The join key for the income and tenure data behind affordability and subsidy work. |
| Conservation authority jurisdictions | HCA, Conservation Halton, GRCA; Ontario GeoHub (§1.13, §1.11) | Free / Request | C | Low leverage on the number, high leverage on *logistics* — it tells you which of three authorities to ask for each area's mapping. |

## 4.2 Hazard — flood depth by return period

**This is the binding dependency.** The model needs **depth at multiple return periods** (10/25/50/100/250/500-year), not a single regulatory flood line. A regulatory extent alone cannot produce an EP curve — it is one point on it, and usually without depths.

| Data type | Source | Access | Leverage | Note |
|---|---|---|---|---|
| Regulatory floodplain extents | HCA, Conservation Halton, GRCA (§1.8, §1.13) | Free / Request | B | Extents are commonly public; the multi-return-period model *outputs* behind them usually need a request. |
| Multi-return-period fluvial depth grids | NRCan FHIMP releases; PSC national flood hazard layer (§3.16) | Free / Agreement | **A** | FHIMP is refreshing Canadian mapping through 2028 — check what Hamilton-area layers have actually been released before assuming a gap. |
| Multi-return-period fluvial **and pluvial** depth grids | JBA, Fathom, Moody's RMS, Verisk (§3.14) | Licence | **A** | The practical single source for consistent depths across return periods *and* perils; JBA publishes 5 m fluvial/pluvial/surge coverage for Canada. Pluvial coverage is the decisive advantage. |
| Pluvial / overland-flow modelling | City of Hamilton stormwater and drainage models (§1.14) | Request / Agreement | **A** | Hamilton's damaging floods are urban and basement flooding (2009, 2012). Riverine CA mapping does not capture this. **Do not omit this row.** |
| DTM / LiDAR / contours | NRCan HRDEM; Open Hamilton; Ontario GeoHub (§1.1, §1.10, §1.11) | Free | **A** | Required to turn an extent into a depth (water-surface elevation − ground elevation) and to derive overland flow paths where no pluvial model is available. |
| Historical events for calibration | City of Hamilton records; Canadian Disaster Database; CatIQ; IBC (§3.5, §3.2, §3.1) | Free / Request / Licence | B | Sanity-checks modelled losses against what actually happened in 2009 and 2012. |

## 4.3 Exposure — assets at risk and their value

| Data type | Source | Access | Leverage | Note |
|---|---|---|---|---|
| Building footprints | Open Hamilton; StatCan ODB; Microsoft footprints (§2.2, §2.3) | Free | B | Count and location of structures per neighbourhood. |
| Structure value (replacement cost) | MPAC; construction-cost benchmarks; CMHC HMIP (§2.1, §3.12) | Agreement / Licence / Free | **A** | **The most actuarially load-bearing layer — AAL scales one-for-one with it.** Assessed value is a proxy for market value, not rebuild cost; adjust upward and state the factor. |
| Occupancy / land-use class | Open Hamilton land use; MPAC property codes (§1.10, §2.1) | Free / Agreement | **A** | Selects the vulnerability curve *and* the contents ratio, so it multiplies through the whole chain. |
| Building attributes (storeys, basement, age, construction) | MPAC; census dwelling data; field/streetview sampling (§2.1, §2.8) | Agreement / Free | **A** | **Basement presence is decisive for the pluvial peril** — it is the difference between a soaked lawn and a $40k claim. |
| Contents value | Derived ratio by occupancy (§2.13) | Free (derived) | B | An assumption tied to occupancy, not a dataset to acquire. |
| Demographics (income, tenure, age) | Statistics Canada census; CIMD (§3.11) | Free | A *(subsidy track)* | Drives affordability, take-up and subsidy targeting. Not an input to the loss model itself — it acts on the output. |

## 4.4 Vulnerability — depth-damage functions

| Data type | Source | Access | Leverage | Note |
|---|---|---|---|---|
| Canadian flood vulnerability functions | NRCan/PSC 2017 guidelines and database (§2.11) | Free | **A** | The Canadian standard; structure and contents curves by occupancy. Default choice. |
| Ontario residential curves | Environment Canada / OMNR, 1985 (§2.12) | Free | B | Regional cross-check; re-base the 1985 dollar values. |
| Hazus-Canada / FEMA library | Hazus-Canada; HAZUS; FAST (§2.4, §2.5) | Free | B | Complementary curve set and a full loss-estimation framework. |
| Probabilistic curves (uncertainty bands) | Academic literature, southern Ontario (§2.12) | Free | B | Carries vulnerability uncertainty into the EP tail instead of hiding it in a point estimate. |

## 4.5 Frequency / event layer — from scenario losses to a loss distribution

| Data type | Source | Access | Leverage | Note |
|---|---|---|---|---|
| Return-period loss table (10/25/50/100/250/500-yr) | **Derived** from §4.2 × §4.3 × §4.4 | Free (derived) | **A** | The workhorse. Sufficient on its own for AAL, technical premium, and tail points. |
| Stochastic event catalogue | JBA / Fathom / Moody's RMS / Verisk; PSC national model (§3.14) | Licence / Agreement | **A** | Gives a smooth loss distribution and spatially-correlated portfolio aggregation. **Not required** for neighbourhood-level expected loss. |
| Synthetic / "dummy" event set | Built in-house from the return-period anchors; Oasis LMF (§3.15) | Free (derived) | **A** | Poisson frequency plus a severity fit to the return-period points, with a latent correlation factor. Demonstrates the full portfolio machinery; illustrative, not decision-grade. |
| AAL benchmark / reference | Task Force 2022; Bank of Canada SDP 2023-33 (§3.19) | Free | B | A citable methodological precedent and an order-of-magnitude check on Hamilton figures. |

## 4.6 Financial / actuarial parameters

| Data type | Source | Access | Leverage | Note |
|---|---|---|---|---|
| Take-up, premiums, coverage limits | IBC; public insurer filings; OSFI returns (§3.1, §3.8) | Agreement / Free | A *(pricing & gaps)* | Needed to size the protection gap and compare technical against market premiums. Note that sewer-backup and overland-water are **optional endorsements** in Ontario, so take-up is well below 100% by construction. |
| Household income / affordability | Statistics Canada; CIMD; CMHC HMIP (§3.11, §3.12) | Free | A *(subsidy track)* | Premium-to-income ratios for subsidy targeting and cross-subsidy analysis. |
| Expense, risk load, capital cost | Actuarial judgement; CIA/SOA/CAS guidance (§3.17) | Free (assumed) | A *(pricing)* | Turns AAL into a technical premium. Documented assumptions, not a dataset — state them and sensitivity-test them. |
| Solvency and capital standards | OSFI MCT, B-15, SCSE (§3.8) | Free | A *(capital)* | Converts the EP tail into a capital requirement and a reinsurance need. |

---

## 4.7 What can proceed without the restricted data

The stochastic event catalogue is the most access-restricted item in the register, and it is worth being precise about what it actually gates: a **smooth full loss distribution** and **spatially-correlated portfolio aggregation**. It contributes **nothing** to per-location expected loss. A phased approach therefore delivers most of the actuarial deliverable on free and derivable data alone.

### Phase 1 — Return-period loss table *(free / derivable)*

Combine hazard depth grids × exposure value × vulnerability curves to get loss at each return period, then integrate over exceedance probability. This alone yields:

- **AAL / pure premium** per neighbourhood
- **Technical premium** = AAL + expenses + risk load + cost of capital
- **PML and tail points** (1-in-100, 1-in-250) for coverage limits and capital discussion
- **Mitigation-discount analysis** — re-run with a shifted vulnerability curve or freeboard to price a backwater-valve or downspout-disconnection discount
- **Relative pricing** across neighbourhoods, which is what the subsidy and affordability questions actually turn on

That covers all three case-study parts at neighbourhood level.

**City-level aggregation without a catalogue.** Treat each return-period footprint as a single **city-wide scenario**, so one event floods multiple neighbourhoods together. This produces a coherent aggregate EP curve at those return periods. It assumes perfect spatial correlation, which is **conservative** — an upper bound on the aggregate tail — and entirely defensible provided the assumption is stated rather than buried.

### Phase 2 — Synthetic event set *(free, optional)*

Build a dummy catalogue: Poisson occurrence plus a severity distribution calibrated so that implied return-period losses reproduce the Phase 1 anchors, with a latent intensity factor to introduce partial rather than perfect correlation. Oasis LMF (§3.15) will run this end-to-end. It demonstrates the full portfolio machinery — smooth loss distribution, VaR/TVaR capital, reinsurance-layer pricing, and a diversification narrative. The **numbers are illustrative**; the method and the *shape* of the conclusions (neighbourhood risk ranking, diversification benefit, where the protection gap sits) are genuine.

### Phase 3 — Real stochastic data *(licence / agreement)*

A licensed vendor catalogue or a Public Safety Canada event set drops into the same slot the synthetic catalogue occupied, upgrading illustrative figures to decision-grade **without re-architecting the model**. Building Phases 1–2 with this substitution in mind is the whole point of the phasing.

---

## 4.8 Summary of binding dependencies

- **Free / derivable (~80–90% of the neighbourhood-level actuarial deliverable):** geography and boundaries, building footprints, DTM/LiDAR, land use, census demographics, Canadian vulnerability functions, the return-period loss table, and a synthetic event set.
- **Requires request:** conservation authority hydraulic model outputs (three authorities, §1.13); City of Hamilton stormwater and pluvial models (§1.14).
- **Requires agreement:** MPAC valuation and building attributes (§2.1); Public Safety Canada national hazard and loss datasets; IBC industry data (§3.1).
- **Requires licence:** consistent multi-return-period depth grids — **especially pluvial** — and full stochastic event catalogues from commercial vendors (§3.14).

**The single most valuable acquisition to pursue is consistent multi-return-period depth grids including pluvial.** It is simultaneously the model's binding physical input and the layer least substitutable with free data. Everything else on the restricted list has a workable free proxy; this one does not. The realistic route for a student team is the City of Hamilton stormwater models (§1.14) via a request, with an HRDEM-derived pluvial proxy as the documented fallback.

**A cheaper second priority is exposure value.** AAL scales one-for-one with it, so an unexamined assessed-value-as-replacement-cost assumption can be the largest single error in the model — larger than most hazard refinements — and it costs nothing but care to address.

---

# Recommended Data Stack (free-first, by part)

**Part 1 — Physical model:** NRCan HRDEM + ECCC IDF/historical precipitation + ClimateData.ca/IDF_CC (future storms) + floodplain mapping from **all three** conservation authorities (HCA, Conservation Halton, GRCA) + Lake Ontario levels (IJC/DFO) + City of Hamilton stormwater and drainage master servicing work (pluvial) + CanSIS soils → flood extent/depth/flow **at multiple return periods**, not a single regulatory line.

**Part 2 — Damage model:** StatCan Open Database of Buildings + MPAC/StatCan attributes (**basement presence and occupancy above all**) + **NRCan/PSC Canadian flood vulnerability functions (2017)** as the primary curve set, with HAZUS-Canada / FAST and the Ontario 1985 curves as cross-checks + contents-value ratios by occupancy + ICLR vulnerability research + City of Hamilton/Ontario GeoHub critical infrastructure, validated against IBC claims trends → repair/replacement losses and high-risk assets.

**Part 3 — Financial/insurance model:**
1. *Loss history:* Canadian Disaster Database + IBC + Swiss Re sigma (benchmark).
2. *Exposure/values:* NRCan/HCA flood maps + CMHC HMIP + MPAC.
3. *Loss engine:* **return-period loss table first** (Part 1 hazard × exposure × Part 2 curves → AAL/EAL and tail points, per §4.7 Phase 1); Oasis LMF with a synthetic event set second (Phase 2) → smooth EP curve, PML/TVaR.
4. *Climate adjustment:* IPCC/ClimateData.ca + Actuaries Climate Index.
5. *Pricing:* CIA/SOA/CAS 2018 report → pure premium + loadings.
6. *Affordability/uptake:* StatCan income/CIMD + CMHC mortgage data.
7. *Solvency/capital:* OSFI MCT + B-15 + public returns (MSA as paid benchmark).
8. *Government role:* PBO DFAA projections + Task Force *Adapting to Rising Flood Risk* (2022) + National Flood Insurance Program design + IBC advocacy.
9. *Benchmarking:* Bank of Canada SDP 2023-33 and the Task Force report as order-of-magnitude checks on Hamilton AAL and on how skewed the premium surface should look.

**Paid sources to know but not rely on:** MPAC bulk data, CatIQ, MSA Research, and commercial cat models (RMS, Verisk, JBA, Fathom, KatRisk) are the practitioner standard; reference their existence and published outputs even where full licensing is out of reach.

## Sequencing note

The register in Part 4 argues that a team should not treat data acquisition as a prerequisite to modelling. Build the **Phase 1 return-period loss table** from free data immediately — it produces AAL, technical premium, tail points, mitigation discounts, and relative neighbourhood pricing, which is the bulk of the actuarial deliverable — and pursue the two restricted acquisitions (City pluvial models, MPAC attributes) **in parallel**, dropping them in as they arrive. Teams that wait on a data agreement before starting tend to produce a data-request letter instead of a model.

---

*Compiled for CARE 2027 — Flood Risk Assessment in Hamilton, Ontario. Cost/access details reflect publicly available information as of June 2026 and should be reconfirmed directly with each provider.*
