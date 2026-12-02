---
title: "WF-TDM Practice Guide"
subtitle: "Recommended practice for developing, validating, releasing, applying, and sharing the Wasatch Front Travel Demand Model"
date: 2026-12-02
---

> **DRAFT for review.** Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Practice-Guide/issues).

## 0. Scope and lifecycle

This guidance covers the Wasatch Front Travel Demand Model (WF-TDM) from input data to retirement of a version. Each stage produces material that someone will later need to read, check, or reuse. The rules in each part say how that material is made, labeled, and shared.

| Stage | What it produces | Part |
|---|---|---|
| Input data | SE forecasts, networks, TAZ system, externals, observed data | 2.1 |
| Estimation | Model specifications, coefficients, rates, lookup tables | 2.2 |
| Calibration | Adjusted constants and factors, calibration log | 2.3 |
| Quality assurance | Checks, tests, run records | 2.4, 2.5 |
| Validation | Validation Report, sensitivity tests, review findings | 3 |
| Release | Release package, documentation set, change-impact report | 4 |
| Application | Project and plan forecasts, forecast memos, forecast archive | 5 |
| Sharing | Information levels, document map, labels, disclaimers | 1 |
| Governance | Roles, approvals, rights, privacy, support | 6 |

Terms such as *calibration*, *validation*, *official*, and *adjustment factor* have one meaning throughout; see the [Glossary](#glossary).

## 1. Sharing

Which document holds which level of information, how the model is described, what every output carries, and how each document is disclaimed. Sections 1.1 to 1.4 can be reused in the model README and Model Users Group materials.

### 1.1 Principles

1. **Open by default.** Documentation, evidence, and official model releases are public. Material is restricted only when WFRC/MAG lack the right to redistribute it, or when it is a draft not yet labeled as working material.
2. **Share evidence with its limits.** Every published number carries its vintage, source, and status (observed, base-year modeled, forecast).
3. **Publish aggregates freely; never publish anything that could identify a person or breach a data license.** Record-level survey data is never committed to a repository.
4. **One front door.** One README section, one contact address, one version table.
5. **Disclaim, don't gate.** Labels and disclaimers, not access lists, tell readers what a result is and how far to trust it.
6. **The official model is distinguishable from everything else.** Only WFRC/MAG-approved tagged releases are "official."
7. **Show where numbers come from.** Every parameter, target, and forecast can be traced to its data, method, and version.

### 1.2 Information levels and where they live

Every piece of model information sits at one of four levels. Each document holds a set level, and its disclaimer (1.5) says what that level means for the reader.

| Level | What it contains | Reader takeaway |
|---|---|---|
| **1. Headline** | Region, county, and major-corridor results; plain-language summaries; Level 1 validation metrics (3.2) | What the model says at the scale it claims to be reliable |
| **2. Supporting** | Component-level detail: coefficients and rates, one-way breakdowns (county, facility class, period), station and screenline tables, change-impact detail | How the headline was produced and checked |
| **3. Working** | Intermediate and abandoned runs, combined breakdowns, tuning views, link- and TAZ-level outputs, draft scenarios, code in development | How the work is being done; not for citation |
| **4. Restricted** | Record-level survey data, licensed data, partner data WFRC/MAG may not redistribute | Not published; held only in a restricted package or at its owner |

#### Document map

| Document | Purpose | Level | Status | Disclaimer (1.5) |
|---|---|---|---|---|
| Model README | Front door: what the model is, how to get it, version table, terms of use | 1 | Official | Model README and release package |
| Official release (tag and package) | The released model: scripts, control files, redistributable inputs, parameter register, run guide | 2 and 3 | Official | Model README and release package |
| Development repository | Ongoing model development: branches, issues, pull requests | 3 | Working material | Development repository |
| What's New | Changes since the previous version | 1 | Official | Process Report and related |
| Process Report | Model structure and methods, coefficient and rate tables | 2 | Official | Process Report and related |
| Estimation reports and parameter register | Where each parameter came from (2.2) | 2 | Official | Process Report and related |
| Calibration plan and log | Targets, tolerances, changes, results (2.3) | 2 | Official at release; working before | Process Report and related, or Calibration site |
| Validation Report | Fit, independent validation, sensitivity tests, review (3.5) | 1 in the body, 2 in the appendix | Official; Draft before release | Validation Report (released or before release) |
| Change-impact report | How results moved from the previous version (4.3) | 1 and 2 | Official | Process Report and related |
| Calibration site | Per-run calibration reports | 2 and 3 | Working material | Calibration site |
| Run records site | Records and outputs of model runs | 3 | Working material | Model runs site |
| Scenario summaries and maps | Published results for official scenarios | 1 | Official | Published scenario summaries and maps |
| SE forecast review release | Draft TAZ-level household, population, and employment forecasts released for comment | 1 for county and city summaries, 3 for TAZ detail | Draft for review | SE forecast review release |
| Adopted SE forecast | The SE forecast used in official runs | 1 for county and city summaries, 3 for TAZ detail | Official | SE forecast (adopted) |
| Output downloads | Link-, segment-, and TAZ-level results from official runs | 3 | Official run, working detail | Downloads |
| Forecast memo | One forecast for one plan, project, or study (5.2) | 2 | Official, Draft, or Third-party | Project traffic forecasts, or Third-party runs |
| Forecast look-back summaries | Past forecasts compared with what happened (5.4) | 1 and 2 | Official | Process Report and related |
| Restricted data package | Data shared only on its owner's terms | 4 | Restricted | Restricted data package |

#### Rules

1. **A document never holds a lower level than its row allows.** Level 4 data appears only in the restricted package or at its owner; other documents carry aggregates of it that meet the minimum group sizes (3.2 rule 3).
2. **Information moves up a level only through a gate.** Working material (Level 3) enters an official document only from the adopted run, in the standard groupings, with comparison labels (3.5).
3. **Each level links down to the next,** so readers can trace a headline to its supporting detail and its working record: README to reports, reports to the calibration site and run records.
4. **The disclaimer matches the level and status,** not the audience: anyone may read any document except the restricted package.

#### Notes

- **Terms of use replace the release letter.** They keep its substance and are public: users are responsible for how they apply and interpret results; changes to the model are disclosed, and results from a modified model are labeled (1.4); results do not imply WFRC/MAG review or endorsement; the model is provided without warranty; users consult staff before the uses listed in 5.1 rule 6.
- **The Model Users Group is a community, not an access tier.** Anyone may join. Members get release and errata notices, onboarding, the annual meeting, and review of drafts (3.7). Registration is optional and encouraged, so users hear about corrections.
- **Rights first.** An input is published only after its owner's terms are confirmed in the rights inventory (6.3).
- **Draft SE forecasts are released for review at the TAZ level** (2.1, SE forecast review). The review release is labeled as a draft for review, and the adopted version replaces it.
- **Results are published even when they miss targets,** with an explanation.

### 1.3 About the model (model-use notes)

> ### About the Wasatch Front Travel Demand Model (WF-TDM)
>
> **What it estimates.** WF-TDM is a regional model of daily and time-of-day travel by people and commercial vehicles on the Wasatch Front. It estimates trips, mode choice, vehicle volumes, speeds, transit ridership, and related measures for a base year and for future years, given assumptions about land use, population, jobs, roads, and transit.
>
> **What it can support.** Regional and corridor-level planning, comparing alternatives under the same assumptions, long-range transportation plans, and corridor and project screening. It is most reliable at regional, county, and major-corridor scales, and for differences between scenarios.
>
> **What it is less suited for.** Intersection design, signal timing, parking or turning-movement analysis, small-area or single-segment forecasts, and short-term operations. Forecasts on a single link carry a wider margin of error than regional totals (WFRC's published traffic-forecast guidance cites 10 to 20 percent).
>
> **Observed vs. modeled vs. forecast.**
> - *Observed* data come from counts, surveys, and sensors. They contain measurement error and cover specific days and places.
> - *Base-year modeled* data are the model's estimate of the base year (2023 for v10). They are calibrated and compared to observations, and are still estimates.
> - *Future scenarios* are conditional "if" estimates. They depend on assumed growth and projects and are not predictions.
>
> **Uncertainty.** A forecast depends on growth, policy, technology, and behavior that cannot be known in advance. Where a decision depends on a forecast, show a range: alternative growth scenarios, sensitivity tests, or the accuracy of past forecasts (5.4). Compare alternatives under the same assumptions rather than reading one number as exact.
>
> **When more local analysis is needed.** For design-level work; when a project changes local access, circulation or land use in ways the model's zone and network detail cannot represent; when observed counts disagree with the model locally; and for environmental or legal documents. Use the model directly with local adjustments (5.1), or consult WFRC/MAG, rather than reading a map alone.
>
> **Responsibility.** Users are responsible for how they apply and interpret results. Do not imply WFRC or MAG review or endorsement unless it has been given in writing.

**Short form (chart footer):**

> Source: WF-TDM v[version], [scenario], [year]. Modeled estimate, not an observation. See [link] for limits.

**Plain language.** Public summaries use plain language, state the main assumptions in one or two sentences, and meet accessibility standards (alt text, readable contrast, tables that screen readers can follow).

### 1.4 Labels every chart, map, or download carries

Required on each item, or in a metadata block one click away:

| Item | Content |
|---|---|
| Model and version | e.g. "WF-TDM v10.0.0 (tag), release date" |
| Run ID | Scenario folder or run name, run date |
| Run status | **Official** / **Draft** / **Sensitivity test** / **Third-party** |
| Modified by user | No / Yes, with a pointer to the list of changes (5.1) |
| Data type | Observed / Base-year modeled / Forecast |
| Year | Observed year or model year |
| Geography and unit | Segment, link, TAZ, county, district; AADT vs. average weekday; units |
| Key assumptions | SE data version, network and project list, pricing and transit year |
| Comparison label | Calibration check / Independent validation / Reasonableness check / Forecast (3.1) |
| Convergence | Final assignment gap for the run (2.5) |
| Source of observed data | Owner, dataset, year, link |
| Limits | Link to the model-use notes |
| Contact and date | Who to ask, and when the item was made |

Additional rules:

- **Maps:** the legend says whether values are modeled. Suppress values on segments where the model has no basis for detail.
- **Downloads:** include a README, a data dictionary, and a `metadata.json` or header block with the table above. No bare CSVs.
- **Drafts:** watermark "DRAFT, not for decision use."
- **Third-party runs:** must say "Run by [organization] using WF-TDM; not reviewed by WFRC/MAG" unless reviewed.

### 1.5 Disclaimers by document

Anyone can land on any page from a search result or a forwarded link, without the context of the page before it. So each document states what it is, how official it is, and where the official version lives.

#### Placement rules

1. **On every page, at the top**, not only on the home page. For Quarto sites, put the banner in a shared include (`include-before-body`) so deep links get it too.
2. **In every export:** PDF, printed page, downloaded table (header rows or `metadata.json`), image of a chart (footer line).
3. **In the repository itself** for public repos: first lines of `README.md`, the GitHub "About" description (it shows in search results), and a `NOTICE` file.
4. **Not dismissible** on working and draft material.
5. **Dated.** Each disclaimer names the version or run and the date, so an old copy can be recognized as old.
6. Working sites may add `<meta name="robots" content="noindex">` to keep them out of search results. This lowers stumbling but does not replace the banner.

#### Text by document

| Document | Status | Disclaimer (banner text) |
|---|---|---|
| **Model README and release package** | Official, public | "WF-TDM v[X.Y.Z], released [date] by WFRC and MAG. Use is subject to the WF-TDM terms of use. Results are modeled estimates, not observations; results from a modified model must say so. Read 'About the model' before applying results. Contact: [address]." |
| **Development repository** | Working material, public | "WORKING MATERIAL. This repository holds ongoing development of WF-TDM. Branches other than `main` are unreleased and may change or be wrong. The latest official release is tag [vX.Y.Z]; use it for any applied work. Terms of use: [link]." |
| **Restricted data package** | Restricted | "Restricted data for use with WF-TDM v[X.Y.Z], shared under [owner]'s terms. Do not redistribute. Owner: [name and link]." |
| **Validation Report** (released) | Official, public | "Validation of WF-TDM v[X.Y.Z], base year [2023]. Most comparisons use observed data that were also used to calibrate the model; they show fit, not independent accuracy. Sections labeled 'Independent validation' use data held out from calibration. Model results are estimates with known limits; see 'Appropriate use.'" |
| **Validation Report** (before release) | Draft, public | "DRAFT. Preliminary results from calibration run [C##], [date]. Numbers will change before WF-TDM v[X.Y] is released. Not for citation or decision use." |
| **Process Report and related** (What's New, Data Dictionary, estimation reports, parameter register, calibration log, change-impact report, look-back summaries) | Official, public | "Documents WF-TDM v[X.Y.Z], released [date]. The current version is [link]." |
| **Any page for a superseded version** | Superseded, public | "SUPERSEDED. This page documents WF-TDM v[X.Y], replaced by v[A.B] on [date]. Kept for reference. Use [link] for current work." |
| **SE forecast review release** | Draft for review, public | "DRAFT FOR REVIEW. Draft [year] TAZ-level forecasts of households, population, and employment, released [date] for comment by [deadline]. Totals are controlled to [county control totals, version]; allocation to TAZs will change in response to comments and new information. Not adopted; not for use in official model runs or applied work. Adopted version: [link when available]. Comments: [address]." |
| **SE forecast** (adopted) | Official, public | "Adopted [year] SE forecast, version [X], approved [date]. TAZ values are model allocations of county control totals, reliable in aggregate (district, city, county) more than for a single TAZ. Replaces the review draft of [date]; changes from the draft are listed in [link]." |
| **Calibration site** | Working material, public | "WORKING MATERIAL. This site records the calibration of WF-TDM v[X] while it is being built. It shows intermediate model runs; results change from run to run and most runs are not adopted. Observed targets were used to adjust the model, so agreement shows fit, not independent accuracy. Not an official WFRC/MAG product and not for citation. Official results: [Validation Report link]. Questions: [address]." |
| **Model runs site** | Working material, public | "WORKING RECORD of model runs by WFRC/MAG staff. Listing a run here does not make it official or reviewed. Runs may use draft inputs or draft model versions. Official scenario results are published in [plan or documentation link]." |
| **Published scenario summaries and maps** | Official, public | Short form from 1.3, plus the run status from 1.4. |
| **Project traffic forecasts** | Official, public | Existing WFRC text, kept: margin of error of 10 to 20 percent on a single segment; for environmental studies or alternatives analysis, use the model directly. |
| **Downloads (tables, GIS layers)** | As labeled | Header or `metadata.json` with the 1.4 fields; first line: "Modeled estimate from WF-TDM v[X.Y.Z], [scenario], run [ID], status [Official/Draft]. See [link] for limits." |
| **Third-party runs** | Not reviewed | "Run by [organization] using WF-TDM v[X.Y.Z]. Not reviewed or endorsed by WFRC or MAG." |
| **This guidance (drafts)** | Draft for review, public | "DRAFT for review, [date]. Not adopted WFRC/MAG policy. Comments welcome." |

Keep the wording plain and short. A banner over three lines stops being read; link to the model-use notes for the rest.

## 2. Development

How inputs are prepared, parameters are set, the model is calibrated, and runs are checked and recorded.

### 2.1 Input data

Inputs drive forecasts as much as model code does. Each input has an owner, a version, and a record of where it came from.

| Input | Source and owner | Practice |
|---|---|---|
| **Socioeconomic (SE) data** | WFRC and MAG land-use modeling (REMM and MAG equivalents), county control totals | Versioned and dated as a set; control totals documented; released for review as a draft, then adopted (see below); approved by the land-use lead before use in an official run; changes between versions summarized by county and city |
| **Highway networks** | Master network, coded from the adopted RTP, TIP, and amendments | One master network with project attributes (project ID, plan, phase, year); each scenario network built from it by script, not by hand; project list published with each scenario |
| **Transit networks** | UTA service plans and RTP transit projects | Base-year service matched to a stated UTA service period; future service tied to plan projects |
| **TAZ system and districts** | WFRC/MAG | Versioned; crosswalks to Census geography and to the previous TAZ system kept with each release |
| **External trips** | Count data at cordon stations, statewide model | Source, year, and growth method documented |
| **Observed data for estimation, calibration, and validation** | Survey sponsors, UDOT, UTA, commercial providers | Listed in the rights inventory (6.3) with year, owner, terms, and processing steps |

Rules:

1. **Every input file has a source note:** owner, date, version, and the script or workbook that produced it. Source workbooks (`_source - ...`) stay next to the files they produce.
2. **Scripts, not hand edits,** produce model-ready inputs from source data, so they can be rerun when the source changes.
3. **Input QA checks before an official run:** SE totals match control totals; network connectivity and attribute ranges pass; every plan project appears in the right scenario year; transit lines are connected to the network.
4. **Scenario definitions are fixed and named.** Each official scenario (e.g. Base 2023, Needs 2036/2046/2055) has a one-page definition: SE version, network version, project list, pricing, and transit assumptions. Folder names follow the definition, not the other way around.

#### SE forecast review

Draft SE forecasts are released at the TAZ level so cities, counties, and partners can check the allocation before adoption.

1. **Review release.** Publish the draft with its version, date, comment deadline, control totals, and the method used to allocate them to TAZs. Include county and city summaries alongside the TAZ file, so reviewers see the scale the forecast is most reliable at.
2. **Draft disclaimer** on the release and every file in it (1.5, SE forecast review release).
3. **Comment log.** Record each comment, the response, and any change made.
4. **Adoption.** The adopted version gets a new version number and the adopted disclaimer, lists what changed from the draft, and replaces the draft everywhere it is linked. The draft stays available only as superseded material.
5. **Only adopted forecasts feed official runs.** Runs that use a review draft are Draft runs (1.4).

### 2.2 Model estimation

Estimation sets the model's parameters from data. Readers need to know which parameters came from data, which were borrowed or judged, and which were tuned in calibration.

#### Parameter register

The register is a single table covering every parameter file and parameter block in the model. It is published with each release.

| Field | Example |
|---|---|
| Component and file | Mode choice, `MC_Coefficients_HBW.txt` |
| Origin | **Estimated** / **Borrowed** / **Asserted** / **Calibrated** (see below) |
| Data source and year | 2023 Utah household travel survey; LOCUS 2023 |
| Sample size | Unweighted records behind the estimate |
| Method and tool | Multinomial logit (Larch); cross-classification; regression |
| Date, model version, author | When the value was set, and in which version |
| Changed in calibration | No / Yes, with original and calibrated values |
| Report | Link to the estimation report or source note |

**Origin categories**

- **Estimated:** fitted to data with a stated method.
- **Borrowed:** taken from another model or published source, which is named.
- **Asserted:** set by professional judgment, with the reason recorded.
- **Calibrated:** adjusted so model results match observed targets (2.3).

An estimated coefficient that is changed during calibration becomes **asserted**, and the register records both values.

#### Estimation data

1. **Survey processing is versioned code:** weighting, expansion, trip linking, cleaning, and geocoding to zones.
2. **Each estimate names the exact dataset version** it used.
3. **Record-level estimation data stays out of repositories** and follows the owner's terms (6.4).

#### Estimation report for each component

1. Specification, with the alternatives tried and the reasons for the one chosen.
2. Coefficients with standard errors or t-statistics, sample size, and goodness of fit.
3. Implied behavior: value of time, ratio of out-of-vehicle to in-vehicle time, elasticities, compared with accepted ranges and with peer models.
4. Comparison with the previous model version.
5. Constraints imposed on any coefficient, and why.

#### Reasonableness rules

- Coefficient signs and ratios fall within stated bounds; values outside them are explained.
- Borrowed parameters name the source model, its region and year, and why they transfer.
- Asserted parameters state the judgment and who made it.

#### Re-estimation cycle

- A new household travel survey triggers re-estimation of the components it informs; the register shows which parameters were re-estimated and which carried over.
- The register shows each parameter's age, so values from older surveys are visible.

#### Reproducibility

- Estimation scripts live in a repository.
- Scripts write the parameter files the model reads, with no hand copying between estimation output and model input.
- Parameters set inside model scripts carry a register entry, not only a code comment.

#### Activity-based model (v11)

The same register and report standard apply when estimating ActivitySim components, including its estimation mode.

### 2.3 Calibration practice

Calibration adjusts a limited set of constants and factors so the base-year model matches observed targets. Section 3.1 covers how calibration results are labeled; this section covers how calibration is done.

1. **Write a calibration plan before calibrating.** It lists, for each model step: targets, their sources and years, tolerances, and which parameters may be adjusted.
2. **Set targets and tolerances in advance.** Changing a target or tolerance during calibration is logged with the reason.
3. **Adjust constants and factors, not estimated coefficients.** Mode-specific constants, friction factors, time-of-day factors, and similar factors are calibration parameters. Changing an estimated coefficient needs a logged reason and a register update (2.2).
4. **Disclose every adjustment factor.** District-to-district factors (k-factors), special-generator adjustments, and scaling factors are listed in the register and in the Validation Report with their size and reason. Prefer fixing the cause over adding a factor.
5. **Use one calibration log** with a standard entry: round, date, commit, change, target, result. The log records which observed data (stations, screenlines, survey targets) entered each round, so 3.1 can separate calibration checks from independent validation.
6. **Stopping rule.** Calibration of a step ends when its targets are within tolerance, or when further change gives no clear improvement; the log says which.
7. **Hold out data for validation** where possible: a set of count stations, another count year, or route-level ridership not used as a target.

### 2.4 Quality assurance and testing

1. **Changes go through pull requests** with a description of what changed and what was run to confirm it.
2. **Regression run for model changes.** A change to scripts or parameters is run against the current reference scenario, and the PR reports the change in key outputs: regional VMT, vehicle hours, mode shares, transit boardings, and screenline totals. Unexplained differences block the merge.
3. **Input QA** (2.1, rule 3) runs before every official run.
4. **Output checks** after every official run: convergence reached, no negative or missing values, totals balance across steps (productions to attractions, trips to assignment).
5. **Review before release:** a second staff member checks the calibration log, the register, and the Validation Report against the adopted run.

### 2.5 Reproducibility and run records

Every official run can be reproduced and traced.

| Recorded for every run | Example |
|---|---|
| Model version | Tag or commit, and whether the working copy had uncommitted changes |
| Inputs | SE version, network version, scenario definition, and checksums of input files |
| Software | Cube/Voyager version, Python environment, operating system |
| Settings | Control Center file, overrides applied |
| Convergence | Final assignment gap and iterations for each period |
| Run time and machine | Start and end time, computer |
| Status | Official / Draft / Sensitivity test / Third-party |

Official runs are made through a run-management framework that records these fields automatically, or record them by hand. Third-party runs submitted for review provide the same record.

## 3. Validation

How to label calibration and validation results, how much detail to publish, how to group it, and how the model's response to change is tested. This is the spec for both the official Validation Report and the public calibration site.

More detail always shows more misfit: any model looks good in aggregate and poor on single links. The goal is not less detail but **detail people read correctly**. Readers lose trust when:

- groupings change between releases,
- a bold percentage rests on a handful of observations,
- error on low-volume roads is shown without its scale, or
- calibration fit is presented as accuracy.

The rules below address each of these.

### 3.1 Label every comparison

The same counts and surveys used to adjust the model (friction factors, speeds, truck factors, constants) are often the ones it is compared against. A good match then shows the model was **fitted**, not that it was **tested**.

| Label | Use when | Wording on the chart |
|---|---|---|
| **Calibration check** | Observed data were used to adjust the model | "Model was calibrated to these observations. Agreement shows fit, not independent accuracy." |
| **Independent validation** | Observed data were not used in any calibration step | "Observations were not used in calibration." |
| **Mixed** | Some observations were used, others not | Flag each with `used_in_calibration` and show the two groups separately. |
| **Reasonableness check** | No observed data; compared to other models, rates, or expectations | "Compared with [source]; not an accuracy test." |
| **Forecast** | Future year | "No observations exist. Depends on assumptions listed in [scenario table]." |

Rules:

1. Record which stations, screenlines, and survey targets entered each calibration round (2.3, rule 5).
2. If no independent data exists, say so. Possible sources: a different count year (e.g. 2022 or 2024 counts against the 2023 model), a held-out set of stations, UDOT speed or probe data, UTA ridership by route, or a backcast (running the model for an earlier year with that year's inputs).
3. Show calibration and validation results side by side, even if the validation group is small.
4. Never describe calibration fit as "validation."

### 3.2 How much detail, and how to group it

#### Rules

1. **Fix the groupings in advance and keep them across releases.** Choose them before results are known and publish the list. Stable groupings make misfit read as honest; changing them reads as selection. Any change needs a version note.
2. **Match openness to the scale the model claims.** The model claims reliability at regional, county, and major-corridor scales. Those are the headline results. Finer groupings are supporting evidence, not claims.
3. **Set a minimum size per group.** Report a group statistic (percent difference, %RMSE) only when the group has enough observations. Suggested minimums: 10 count stations, 5 screenline crossings, 50 unweighted survey records, 3 transit routes. Below that, show the individual points with no summary statistic, or merge the group into its parent. *These are suggestions, not FHWA thresholds; check against the FHWA manual before citing.*
4. **Show error against volume.** Percent error on low-volume roads is high by nature. Group by volume band (e.g. under 5k, 5k to 10k, 10k to 25k, 25k to 50k, over 50k) and show a scatter or %RMSE by band, so local misfit is seen at its scale.
5. **Single breakdowns are Level 2; combined breakdowns are Level 3.** County alone or functional class alone: Level 2. County × class × period × vehicle class: Level 3 working material, unless every cell meets rule 3.
6. **Explain outliers; don't hide them.** List any station, screenline, or route that misses widely, with a one-line reason: count problem, network coding, known model limit, or unexplained. "Unexplained" is acceptable.
7. **State a target for each Level 1 metric** before results are known (e.g. %RMSE by volume band, regional VMT within a stated percent), and report whether it was met.

#### Levels by topic

Levels as defined in 1.2: **Level 1** goes in the body of the Validation Report; **Level 2** in its appendix or interactive views; **Level 3** stays in working material.

| Topic | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Highway volumes (count stations) | Region and functional class: count, percent difference, %RMSE; %RMSE by volume band; scatter | County; area type; period; vehicle class (one at a time); station table (3.3) with calibration flag | Combined breakdowns; hourly profiles; parallel-corridor tuning |
| Time of day | Regional share of daily volume by period | Period by facility class | Hourly profiles |
| VMT | Region; county | County × roadway class; vehicle class | Super district × facility type targets |
| Screenlines | All screenlines, total and each one | By vehicle class | By period |
| Speeds and travel time | Region by period and facility class | Corridor travel-time comparisons | Google API origin-destination samples (check terms) |
| Household model and auto ownership | Region and county distributions | PUMA; large district | Small district, city, TAZ |
| Trip generation and distribution | Trips per household by purpose; average trip length by purpose; trip-length curves | County productions and attractions; intrazonal share; district flows | District-to-district matrices; home-based work by income × autos |
| Mode choice | Region mode share by purpose; trip length by mode | Mode share by county and period; by vehicle ownership | District-level mode share |
| Transit | Boardings by mode (commuter rail, light rail, BRT, bus); linked trips; access mode shares | Boardings by route group and period; commuter-rail and light-rail station boardings; park-and-ride lot use | Route and stop level; stop-to-stop flows |
| Commercial vehicles | Region by class | By purpose | LOCUS-based tables (licensed) |
| Calibration history | Final run, plus summary of rounds (target, change, result) | Calibration site as a labeled archive | Abandoned or hidden runs, run configs |
| Observed data | Aggregates only | Aggregated survey tables meeting 3.2 rule 3 | Aggregates below the minimum group size; record-level data is Level 4 and stays in the restricted package |

### 3.3 Continuous count stations

Continuous count stations (CCS) are UDOT's permanent recorders of volume, classification, and speed. They are the strongest observed data in calibration and the most often asked about. This section applies the rules above to them.

#### What to publish, link, or request

| Detail | Recommendation | Why |
|---|---|---|
| Station ID and location | **Link** to UDOT's station layer; **publish** our crosswalk (station ID to model segment/link) | UDOT owns the station records; the crosswalk is our work. |
| Source counts and period | **Publish** a table: source, years, days included, day type, seasonal adjustment, vehicle classes. **Link** to UDOT for raw hourly data. | Readers must know what "observed" means. |
| Exclusions | **Publish** the exclusion list with reasons (equipment gaps, construction, short count, off-network). | Hidden exclusions look like cherry-picking. |
| Station-to-segment matching | **Publish** the rule and the crosswalk. | Reproducible and checkable. |
| Observed vs. modeled by station | **Publish** for the base year, using the fields below. | Core evidence. |
| Station-level error | **Publish** percent and absolute difference by station, grouped per 3.2. Flag outliers with notes. | Aggregates alone hide local misfit. |
| Raw hourly or 5-minute data | **Link** to UDOT. Derived hourly profiles are Level 3. | Not ours to republish. |
| Counts from cities or consultants | **On request**, with the owner's permission. | Rights unknown. |

#### Station table fields

`station_id`, `route`, `direction`, `location_description`, `lat`, `lon`, `model_segment_id`, `match_method`, `match_distance_m`, `count_year`, `count_basis`, `observed_volume`, `modeled_volume`, `diff`, `pct_diff`, `volume_band`, `facility_group`, `area_type`, `county`, `used_in_calibration` (Y/N), `used_in_validation` (Y/N), `excluded` (Y/N), `exclusion_reason`, `notes`.

#### Keep in mind

- Stations are not random. They sit on state routes and major roads, mostly in urban areas. Say so wherever station results are summarized.
- State the count period, day type, and any conversion between AADT and average weekday, and note any station that uses a different year.
- Publish the station-matching rule and exclusion list used for the release.

### 3.4 The calibration site

A public calibration site, with its per-run reports, shows the process, and that openness supports trust. It holds Level 2 and Level 3 detail and meets these conditions:

1. **No record-level or licensed data.** Load survey records and licensed data from a secure share; commit only aggregates that meet the minimum group sizes, or extracts stripped to the fields the reports use (zone, district, county; never coordinates or addresses).
2. **No record-level views.** Anything sent to the browser is aggregated first (e.g. access distance in bins, not one row per respondent).
3. **Working-material disclaimer on every page** (1.5).
4. **Standard groupings available,** including volume bands (3.2 rule 4) and a `used_in_calibration` flag on stations and screenlines.
5. **Same groupings as the Validation Report.** The adopted run's Level 1 and Level 2 views become the Validation Report (3.5), so the working site and the official report match.

### 3.5 What moves from calibration into the Validation Report

The calibration site is the lab notebook; the Validation Report is the published result. Only results that describe the **released model** move across.

#### Gate

A result moves into the Validation Report only when all of these hold:

1. It comes from the **adopted run** for a tagged release (e.g. `v10.0.0`), not an intermediate calibration run. The report is labeled by release version; the calibration run ID appears once, as provenance.
2. Its grouping is on the Level 1 or Level 2 list (3.2) and every reported group meets the minimum size.
3. It carries a comparison label (3.1).
4. Its observed data source, year, and any exclusions are documented.

#### Contents of the Validation Report

| Report section | Content | Level |
|---|---|---|
| 1. Summary | One page: what was compared, headline fit at region and functional-class level, targets met or missed, main limitations | Level 1 |
| 2. Data and method | Observed sources and years, day type, exclusions, matching rules, which data were used in calibration vs. held out, metrics and targets used; link to the parameter register (2.2) | — |
| 3. Calibration summary | Table of calibration rounds grouped by stage: target, change made, result. Final constants and every adjustment factor (2.3, rule 4). Not one page per run. | Summary of calibration log |
| 4. Calibration checks by model stage | Household model, trip generation, distribution, mode choice, transit, assignment: Level 1 charts in the body, Level 2 tables in an appendix or interactive view | Levels 1 and 2 |
| 5. Independent validation | Results against data not used in calibration (other count years, held-out stations, speeds, route ridership, backcast). If none exist, say so. | Levels 1 and 2 |
| 6. Known misfits | Outlier list with one-line reasons (3.2 rule 6) | Level 2 |
| 7. Sensitivity tests | Results of the standard test set (3.6) | Level 1 |
| 8. Review | Peer and partner review findings and responses (3.7) | — |
| 9. Appropriate use | Model-use notes (1.3) | — |
| Appendix | Station table, screenline table, data dictionary for the tables | Level 2 |

#### What stays on the calibration site only

- Intermediate and abandoned runs, run-to-run comparisons, and the run selector.
- Tuning views (parallel-corridor calibration, single-station hourly profiles, county-by-class-by-period combinations).
- Level 3 detail generally, and anything that fails the minimum group size.
- Debug output and working notes.

#### Before release

Until a release is tagged, any public validation page is a **draft**: it names the calibration run it shows and carries the draft disclaimer.

### 3.6 Sensitivity and reasonableness testing

Matching the base year does not show that the model responds correctly to change, and forecasting depends on that response. Each release runs a standard test set and publishes the results.

| Test | Change | Expected response |
|---|---|---|
| Auto operating cost | +25% and −25% | VMT falls with higher cost; transit and walk share rise; elasticity within accepted range |
| Transit service | Headways halved on a major corridor | Ridership rises on that corridor; small regional mode shift |
| Transit fare | +25% | Ridership falls; elasticity within accepted range |
| Highway capacity | Added lanes on a major corridor | Volume rises on the corridor; parallel routes lose volume; some new trips |
| Growth | +10% households and jobs in one district | Trips and VMT rise in and around that district, roughly in proportion |
| Pricing | Toll or managed-lane price change | Managed-lane volume moves opposite to price |
| Telework | Higher work-at-home share | Fewer home-based work trips; peak VMT falls more than off-peak |

Rules:

1. **State the expected direction and range before running.** Ranges come from literature, peer models, or past versions; cite the source.
2. **Report the result against the expectation,** including tests that fall outside the range, with an explanation.
3. **Keep the test set stable across releases** so responses can be compared between versions.
4. **Reasonableness checks** without observed data (e.g. trip rates per person, average speeds, vehicle occupancy) are compared with peer regions and national sources and labeled as reasonableness checks (3.1).

### 3.7 Peer and partner review

1. **Major releases** (a new model generation, or re-estimation of a major component) are reviewed before release by outside experts, such as through the FHWA TMIP peer review program or an equivalent panel. The panel's findings and the responses are published.
2. **Model Users Group review:** a draft Validation Report and change-impact report (4.3) go to Model Users Group members for comment before release.
3. **Partner consistency:** regional totals and shared corridors are compared with UDOT's statewide model and neighboring regional models; differences are explained.

## 4. Release

What a release contains, how changes are explained, and how versions coexist and retire.

### 4.1 Release package

Each tagged release contains:

1. Model scripts and inputs for every official scenario, with control files.
2. The parameter register (2.2) and calibration log (2.3).
3. Software requirements: Cube/Voyager version, Python environment definition, hardware and run time.
4. A run guide and an input QA checklist.
5. Release notes: what changed, known issues, and compatibility with previous versions' inputs.
6. The terms of use and LICENSE/NOTICE. Restricted inputs are packaged separately (1.2).

### 4.2 Documentation set

Each release publishes, under one version table:

| Document | Contents |
|---|---|
| What's New | Changes since the previous version, in plain language |
| Process Report | Model structure and each step's method; coefficient and rate tables |
| Estimation reports | One per re-estimated component (2.2) |
| Validation Report | Per 3.5 |
| Change-impact report | Per 4.3 |
| Data Dictionary | Input and output fields |
| User guide | Running the model, coding projects, reading outputs |
| Errata | Corrections since release |

A release is not "official" until the What's New, Validation Report, change-impact report, and errata page are published.

### 4.3 Change-impact report

Users mainly need to know how a new version changes their numbers. Each release compares the new version with the previous one on the same scenarios.

1. **Regional measures:** VMT, vehicle hours, delay, mode shares, transit boardings, by scenario year.
2. **County and corridor measures:** volumes on major corridors and screenlines.
3. **Attribution:** which changes (inputs, parameters, code) drive the main differences, separated where practical by running the changes one at a time.
4. **Parameter changes:** the register entries that changed, with their origin.
5. **Guidance for users:** when results from the previous version can still be used, and when a project should be rerun.

### 4.4 Version transitions

Several model generations can be active at once (e.g. v9 trip-based, v10 trip-based, v11 activity-based).

- **Current version for new work:** the version table names the version to use for new projects, by date.
- **Work in progress:** a project that started on a previous version may finish on it, if the change-impact report shows no material difference for that project, or if the forecast memo (5.2) states the version and reason.
- **Overlap period:** a stated period during which both versions are supported, after which the older version is retired.
- **Comparisons between generations** (e.g. trip-based vs. activity-based) are published as part of the change-impact report when a new generation is released.

### 4.5 Versioning and corrections

- **Tag every release** (e.g. `v10.0.0`), using version numbers that signal the size of change: major (new generation or structure), minor (re-estimation, new inputs), patch (corrections).
- **Errata page** for each version.
- **Material errors** get a patch release or correction notice within a stated time, and known users are told.
- **Retire old versions** on a stated schedule; their pages carry the superseded disclaimer.

## 5. Application

How the model is used for plans, projects, and studies, by staff and by others.

### 5.1 Application standards

1. **Start from the official release and an official scenario.** Record the version and scenario in the forecast memo.
2. **Coding projects:** add or change network links using the master network conventions (2.1). List every network change.
3. **Model changes by users** (scripts, parameters, inputs beyond project coding) are disclosed in a list of changes that travels with every result (1.4 "Modified by user").
4. **Subarea refinement:** zone splits and added network detail are documented, and base-year results in the subarea are checked against local counts.
5. **Post-processing:** project-level volumes are adjusted with observed counts using a documented method (e.g. the difference or ratio methods in NCHRP Report 765). Report both raw model volumes and adjusted volumes.
6. **Consult staff before** environmental documents, FTA Capital Investment Grant forecasts, and projects under dispute.

### 5.2 Forecast documentation

Every forecast used in a plan, project, or study has a forecast memo:

| Section | Content |
|---|---|
| Purpose | Decision the forecast supports |
| Model | Version, scenario, run record (2.5), status |
| Changes | Project coding, subarea refinement, other modifications |
| Base-year check | Model vs. counts in the study area |
| Post-processing | Method and adjustments |
| Results | Raw and adjusted, with units and day type |
| Uncertainty | Sensitivity tests or alternative scenarios; known limits |
| Reviewer | Who checked it |

### 5.3 Run status and third-party runs

- **Every run has a status:** Official, Draft, Sensitivity test, or Third-party (1.4).
- **Only approved runs from tagged releases are "official."**
- **Third-party runs** may not be called official or use WFRC/MAG branding without approval, and carry the third-party disclaimer.
- **Registry.** Keep a list of known derivative and third-party runs.

### 5.4 Forecast archive and look-back

The only direct evidence of forecast accuracy is comparing past forecasts with what happened.

1. **Archive each official forecast** (plan scenarios and project forecasts) with its forecast memo, run record, and key outputs.
2. **Look back** when the forecast year passes, or when a project has been open for a stated period: compare forecast with observed volumes and ridership, and with the inputs that actually occurred (growth, projects built, prices).
3. **Separate input error from model error** where possible: rerun the old model with actual inputs.
4. **Publish look-back summaries** and use them to set the uncertainty ranges in 1.3. NCHRP Report 934 describes a method and archive format.

## 6. Governance

Roles, approvals, rights, privacy, openness, support, and repository controls.

### 6.1 Roles

| Role | Responsible for |
|---|---|
| **Release owner** | README, terms of use, version table, contact line, release package |
| **Modeling lead** | Model structure, estimation, calibration plan and log, Validation Report |
| **Data steward** | Rights inventory, observed data handling, privacy rules |
| **Land-use lead** | SE data versions and approval |
| **Network lead** | Master network and project coding |
| **Reviewer** | Second check before release (2.4, rule 5) |

Each role has a named person and a back-up, at WFRC and at MAG where both maintain the material.

### 6.2 Ownership and approvals

- **One owner per release** (6.1).
- **Joint sign-off.** WFRC and MAG both sign off on an official release.
- **One front door.** One contact address (`analytics@wfrc.utah.gov`) and one version table, linked from every page that mentions the model.
- **Approval levels.**

  | What is published | Approved by |
  |---|---|
  | Model release | Technical committee or equivalent, plus WFRC and MAG directors |
  | Validation Report and change-impact report | Modeling lead, plus release owner |
  | SE data version | Land-use lead |
  | Scenario summary | Modeling lead, plus program manager |
  | Working material (calibration site, run records) | Modeling lead; carries the working-material disclaimer |

- **Exceptions in writing.** Access to restricted data outside its owner's standard terms is granted in writing by a named director, with the owner's agreement, and logged.

### 6.3 Data rights

- **Rights inventory.** Keep a file-by-file list of every input and observed dataset with its owner and redistribution terms. Check it before anything goes into a public repository or site.
- **Owners first.** Survey data, commercial data (e.g. LOCUS), partner networks, and count data are shared on their owners' terms. When terms are unclear, link to the owner or share on request.
- **Coordinate with data owners** before publishing detailed comparisons against their data, e.g. station-level comparisons against UDOT counts, route-level comparisons against UTA ridership.
- **Licensing.** Each repository carries a LICENSE or NOTICE file. Documentation and evidence follow WFRC's CC BY 4.0 terms. Model code and redistributable inputs carry an open license and the terms of use, both reviewed by counsel before the first public release, including no-warranty and limitation-of-liability language.
- **Funding terms.** Check grant and funding agreements (including federal planning funds) for access or data-sharing requirements.

### 6.4 Privacy

- **Aggregates only** from person-level sources such as household and on-board surveys.
- **Record-level data stays out of repositories.** Load it from a secure share or database. Commit only aggregates, or extracts stripped to zone, district, or county with no coordinates or addresses.
- **Minimum group sizes** apply to every published table and chart (3.2 rule 3).
- **Nothing record-level reaches the browser.** Interactive pages receive aggregated data only.
- **Public records.** Model inputs and outputs held by WFRC and MAG may be requested under GRAMA (Utah Code 63G-2). Classify them with counsel, and keep the sharing policy consistent with what would be released on request. Presuming openness matches GRAMA's default.

### 6.5 Openness by default

- **Set by policy, not by repository.** What a repository or site may hold follows the levels and document map in 1.2.
- **Open:** every document in 1.2 except the restricted data package, each with its disclaimer.
- **Restricted:** only data WFRC/MAG may not redistribute, shared on the owner's terms.
- **Outside contributions** come by fork and pull request, are reviewed like staff changes (2.4), and are credited in release notes.

#### Before a repository is made public

1. **History is clean.** The full git history, not only the current files, holds no Level 4 data, credentials, or personal information. Anything found is purged from history before the switch; once public, a repository can be copied and cached.
2. **Restricted data loads from outside the repository,** from a secure share or the owner's site.
3. **The disclaimer is in place:** README banner, GitHub "About" text, and a NOTICE file (1.5).
4. **Official is easy to find.** `main` holds the latest official release, releases are tags, and the README names the current version.
5. **Branch protection** is on for `main` and release tags (GitHub provides it for public repositories).
6. **Contribution guide and issue templates** say how outside reports and changes are handled, and what support to expect (6.6).

### 6.6 Support

- **Three tiers:** self-serve documentation (everyone); onboarding and community support through the Model Users Group (anyone who joins); scheduled technical help (limited, by arrangement).
- **No obligation beyond the tiers.** Public access does not create a duty to support every user.
- **Published response time** for restricted-data requests and support questions (e.g. 10 business days).
- **Annual Model Users Group meeting** to review releases, errata, look-back results, and requests.
- **Training** for new users with each major release.

### 6.7 Use, branding, and repository controls

- **Branding.** Only official runs may use WFRC/MAG branding or be called official. Runs that break the terms of use are not reviewed or endorsed, and WFRC/MAG may say so publicly.
- **Restricted data** access ends when its owner's terms are breached.
- **Branch protection** on `main` and release tags (6.5).
- **Official releases are tags.** Development branches are working material and are labeled as such wherever they are visible.

### 6.8 Rollout sequence

A sequence that fits current staffing:

1. **Roles named** (6.1).
2. **One version table** for each release's documentation, linked from every page.
3. **Model README (1 to 2 pages):** what the model is, how to get it, terms-of-use summary, version table, contact, model-use notes, and labels.
4. **Terms of use, LICENSE, and NOTICE,** reviewed by counsel, in each repository.
5. **Status disclaimers** on every public site and document.
6. **Parameter register** for the current version.
7. **Calibration plan and single calibration log** for the current calibration.
8. **Run records** for official runs through the run-management framework.
9. **Validation Report** built to part 3, with the sensitivity test set, Process Report (including coefficient tables), and errata page.
10. **Change-impact report** for the next release.
11. **Count-station package.**
12. **Forecast archive** started with the current plan scenarios.
13. **Public release repository** for official releases, with restricted inputs packaged separately.
14. **Hold until confirmed:** any input without confirmed rights.
15. **Review after six months:** requests, support hours, errors found; adjust the guidance.

## Glossary

| Term | Meaning here |
|---|---|
| **Adjustment factor** | Any factor added to make results match observed data that is not part of the estimated model, e.g. k-factors, special-generator adjustments, scaling factors |
| **Asserted** | A parameter set by professional judgment, with the reason recorded |
| **Borrowed** | A parameter taken from another model or published source |
| **Calibration** | Adjusting constants and factors so the base-year model matches observed targets |
| **Calibration check** | A comparison against data that were used in calibration; it shows fit, not independent accuracy |
| **Draft for review** | Material released for comment before adoption, such as a TAZ-level SE forecast; labeled as a draft and replaced by the adopted version |
| **Estimation** | Setting parameters by fitting them to data with a stated method |
| **Forecast** | A model result for a future year under stated assumptions |
| **Independent validation** | A comparison against data not used in estimation or calibration |
| **Model Users Group** | The community of model users: open to anyone, with release notices, onboarding, and an annual meeting |
| **Official** | A run or result from a tagged release, approved per 6.2 |
| **Reasonableness check** | A comparison with other models, rates, or expectations, where no observed data exists |
| **Restricted data** | Data WFRC/MAG may not redistribute; shared only on its owner's terms |
| **Run** | One execution of the model for one scenario, with its run record |
| **Scenario** | A defined set of inputs: SE data, networks, projects, and policy assumptions for one year |
| **Terms of use** | The public conditions for using the model; they replace the release letter |
| **Sensitivity test** | A run that changes one input to check the direction and size of the model's response |
| **Validation** | Checking how well the model reproduces observed travel and responds to change; includes independent validation, sensitivity tests, and reasonableness checks |
| **Working material** | Published draft and development material, such as calibration sites and run records, carrying the working-material disclaimer |

## Sources

### WFRC and UDOT

- WFRC, [WF-TDM documentation](https://wfrc.utah.gov/wftdm-docs) and [v10.0 documentation](https://wfrc.utah.gov/wftdm-docs/v10x/v1000/index.html)
- WFRC, [Models and Forecasting](https://wfrc.utah.gov/?p=21753)
- WFRC Analytics, [Get the model](https://wfrcanalytics.github.io/models/get-the-model.html), [Terms](https://wfrcanalytics.github.io/terms/), [Contact](https://wfrcanalytics.github.io/contact/)
- WF-TDM repositories and the WF-TDM release letter (basis for the terms of use)
- UDOT, [Traffic Statistics](https://connect.udot.utah.gov/business/traffic-data/traffic-statistics/) and the [AADT_Unrounded service](https://maps.udot.utah.gov/central/rest/services/AADT/AADT_Unrounded/)

### Guidance

- FHWA TMIP, [Travel Model Validation and Reasonableness Checking Manual, 2nd ed.](https://rosap.ntl.bts.gov/view/dot/55924) (FHWA-HEP-10-042). *Not read in full; the PDF could not be extracted. Verify any tolerance or practice against the manual before citing it.* A peer-review page cites the 1997 manual for daily volume tolerances of about 7 percent (freeways) and 10 percent (major arterials): [Iowa DOT peer review calibration tips](https://www.fhwa.dot.gov/planning/tmip/resources/peer_review_program/iadot/calibration_tips.cfm). Treat as secondary.
- FHWA TMIP peer review program (see the Iowa DOT example above for the format).
- NCHRP Report 765, *Analytical Travel Forecasting Approaches for Project-Level Planning and Design* (2014): post-processing methods for project forecasts. *Cited from general knowledge; confirm before quoting specific methods.*
- NCHRP Report 934, *Traffic Forecasting Accuracy Assessment Research* (2020): forecast archiving and look-back methods. *Cited from general knowledge; confirm before quoting.*
- ActivitySim estimation mode documentation (activitysim.github.io), for v11 estimation.
- Utah Code Title 63G, Chapter 2 (GRAMA): [le.utah.gov](https://le.utah.gov/xcode/title63g/chapter2/C63G-2_1800010118000101.pdf). A 2024 bill amended sections; confirm current text.

### Agency examples (as read, not as endorsements)

- MTC, [Travel Model One](https://github.com/BayAreaMetro/travel-model-one): public code with a user-responsibility disclaimer, and [guidelines for variants](https://github.com/BayAreaMetro/modeling-website/wiki/Guidelines-for-Developing-Variants-of-the-MTC-Travel-Models). No license shown on the page.
- PSRC, [Soundcast](https://github.com/psrc/soundcast): public code, inputs on a file share, release notes pointing to a README on proper use of land-use data. No license shown.
- SANDAG, [ABM](https://github.com/SANDAG/ABM) and [docs](https://sandag.github.io/ABM): public code and documentation; data request form; a separate VMT data disclaimer with redistribution limits.
- Oregon Metro, [trip-based model methodology report](https://www.oregonmetro.gov/sites/default/files/2020/05/13/trip-based-travel-demand-model-methodology-report-May-2020.pdf): public methodology.

Limits: license terms and request processes for the other agencies' repos were not found on the pages read; check their repos directly before quoting them as policy.
