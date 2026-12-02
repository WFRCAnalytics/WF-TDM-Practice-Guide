---
title: "WF-TDM Sharing Guidance"
subtitle: "Recommended practice for sharing the Wasatch Front Travel Demand Model, its validation results, and its outputs"
date: 2026-12-02
---

> **DRAFT for review.** Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Sharing-Policy/issues).

This document has three parts:

1. **Sharing:** principles, who gets what, how the model is described, and the labels and disclaimers that travel with every output.
2. **Validation:** how to label calibration and validation results, how much detail to publish and how to group it, and what moves from calibration into the Validation Report.
3. **Governance:** ownership, data rights, privacy, run status, versioning, support, and rollout.

## 1. Sharing

Who gets what, how the model is described, and what every output carries. Sections 1.1 to 1.4 can be reused in the model README and Model Users Group materials.


### 1.1 Principles

1. **Open documentation and evidence; request-based model and licensed data.** Reading how the model works and how well it fits needs no permission. Running it needs a conversation.
2. **Share evidence with its limits.** Every published number carries its vintage, source, and status (observed, base-year modeled, forecast).
3. **Publish aggregates freely; never publish anything that could identify a person or breach a data license.** Record-level survey data is never committed to a repository.
4. **One front door.** One README section, one contact address, one version table.
5. **The official model is distinguishable from everything else.** Only WFRC/MAG-approved tagged releases are "official."


### 1.2 Who gets what

**Key.** **O** = openly published, no request. **S** = summary or aggregate openly published; detail on request. **R** = on request, under the release letter. **L** = link to the owning source instead of republishing. **Full** = full access.

**Audiences.** **Staff** = WFRC/MAG. **MUG** = Model Users Group members (consultants, UDOT, UTA, cities, counties, researchers who have signed the release letter). **Community** = other transportation professionals and academics without a release letter. **Public** = general public.

| Material | Staff | MUG | Community | Public |
|---|---|---|---|---|
| Repository and release access | Full (write, branches, issues) | R: read access to tagged official releases | S: release notes, version table, how to request | S: what the model is, how to request access |
| Model process and run instructions | Full | R: run guide, control-center scripts, required software | O: process report and flow diagram | O: plain-language overview |
| Inputs and scenario assumptions | Full | R: input files, subject to rights | S: assumption tables (SE control totals, network year, project lists, key parameters) | S: one-page summary per published scenario |
| Estimation methods and coefficients | Full | R: coefficient files and estimation notes | O: methods and coefficient tables in the Process Report | S: description only |
| Calibration targets and adjustments | Full | O: targets, calibration log, calibration site; R: final constants | O: targets, calibration log, calibration site | S: "calibrated to survey and counts," with link |
| Calibration working site (per-run reports) | Full | O: labeled working archive | O: labeled working archive | O: labeled working archive |
| Validation and sensitivity testing | Full | R: validation workbooks, test scripts | O: Validation Report, sensitivity summary | S: key results and limitations |
| Count-station comparisons | Full | O/L per 2.3 | O/L per 2.3 | S: summary statistics |
| Model outputs: base year | Full | R: link-, segment-, and TAZ-level outputs | S: region, county, corridor, screenline summaries | S: published maps and summaries |
| Model outputs: future scenarios | Full | R: with labels (1.4) | S: published scenario summaries | S: official, labeled summaries only |
| Survey data (household travel, UTA on-board) | Full, from a secure share, not git | L/R: per survey owner's terms | S: published survey reports and aggregates | S: published reports only |
| Land use and SE data (REMM, parcel-based) | Full | R | S: TAZ control totals | S: county summaries |
| Traffic forecasts for projects | Full | R | S: with disclaimer | S: with disclaimer |
| Release letter, license, disclaimer text | Full | O | O | O |
| Version history, errata, corrections | Full | O | O | O |
| Data dictionary and field definitions | Full | O | O | S |
| Registry of third-party and draft runs | Full | O | S | S |
| Staff support and training | Full | Defined support tier | Docs only | Contact form |

**Notes**

- **Releases.** MUG members get tagged releases (e.g. `v10.0.0`). Development branches (`v10x`, `calib/*`, `feature/*`) stay with staff. A LICENSE or NOTICE file states that model code and inputs are shared under the release letter.
- **Why the runnable model stays on request.** It needs Cube/Voyager and other licensed software, and support cost grows with each user.
- **Rights first.** Any input moves to a more open column only after its owner's terms are confirmed.
- **Coefficients.** Publishing them is low risk and helps reviewers. They go in the Process Report as tables, with the data source and sample.
- **Calibration log.** Each published round lists target, observed source, change made, and result.
- **Validation and sensitivity.** Results are published even when they miss targets, with an explanation. A sensitivity summary (e.g. fuel cost, transit frequency, growth) is published with each release.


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
> **When more local analysis is needed.** For design-level work; when a project changes local access, circulation or land use in ways the model's zone and network detail cannot represent; when observed counts disagree with the model locally; and for environmental or legal documents. Use the model directly with local adjustments, or consult WFRC/MAG, rather than reading a map alone.
>
> **Responsibility.** Users are responsible for how they apply and interpret results. Do not imply WFRC or MAG review or endorsement unless it has been given in writing.

**Short form (chart footer):**

> Source: WF-TDM v[version], [scenario], [year]. Modeled estimate, not an observation. See [link] for limits.


### 1.4 Labels every chart, map, or download carries

Required on each item, or in a metadata block one click away:

| Item | Content |
|---|---|
| Model and version | e.g. "WF-TDM v10.0.0 (tag), release date" |
| Run ID | Scenario folder or run name, run date |
| Run status | **Official** / **Draft** / **Third-party** / **Sensitivity test** |
| Data type | Observed / Base-year modeled / Forecast |
| Year | Observed year or model year |
| Geography and unit | Segment, link, TAZ, county, district; AADT vs. average weekday; units |
| Key assumptions | SE data version, network and project list, pricing and transit year |
| Comparison label | Calibration check / Independent validation / Reasonableness check / Forecast (2.1) |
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
| **Model README and release package** (private repo, MUG) | Official, restricted | "WF-TDM v[X.Y.Z], released [date] by WFRC and MAG. Shared under the WF-TDM release letter; do not redistribute. Results are modeled estimates, not observations. Read 'About the model' before applying results. Contact: [address]." |
| **Validation Report** (released) | Official, public | "Validation of WF-TDM v[X.Y.Z], base year [2023]. Most comparisons use observed data that were also used to calibrate the model; they show fit, not independent accuracy. Sections labeled 'Independent validation' use data held out from calibration. Model results are estimates with known limits; see 'Appropriate use.'" |
| **Validation Report** (before release) | Draft, public | "DRAFT. Preliminary results from calibration run [C##], [date]. Numbers will change before WF-TDM v[X.Y] is released. Not for citation or decision use." |
| **Process Report, What's New, Data Dictionary** | Official, public | "Documents WF-TDM v[X.Y.Z], released [date]. The current version is [link]." |
| **Any page for a superseded version** | Superseded, public | "SUPERSEDED. This page documents WF-TDM v[X.Y], replaced by v[A.B] on [date]. Kept for reference. Use [link] for current work." |
| **Calibration site** (`WF-TDM-Calibration`) | Working material, public | "WORKING MATERIAL. This site records the calibration of WF-TDM v[X] while it is being built. It shows intermediate model runs; results change from run to run and most runs are not adopted. Observed targets were used to adjust the model, so agreement shows fit, not independent accuracy. Not an official WFRC/MAG product and not for citation. Official results: [Validation Report link]. Questions: [address]." |
| **Model runs site** (`WF-TDM-Runs`) | Working material, public | "WORKING RECORD of model runs by WFRC/MAG staff. Listing a run here does not make it official or reviewed. Runs may use draft inputs or draft model versions. Official scenario results are published in [plan or documentation link]." |
| **Published scenario summaries and maps** | Official, public | Short form from 1.3, plus the run status from 1.4. |
| **Project traffic forecasts** | Official, public | Existing WFRC text, kept: margin of error of 10 to 20 percent on a single segment; for environmental studies or alternatives analysis, use the model directly. |
| **Downloads (tables, GIS layers)** | As labeled | Header or `metadata.json` with the 1.4 fields; first line: "Modeled estimate from WF-TDM v[X.Y.Z], [scenario], run [ID], status [Official/Draft]. See [link] for limits." |
| **Third-party runs** | Not reviewed | "Run by [organization] using WF-TDM v[X.Y.Z]. Not reviewed or endorsed by WFRC or MAG." |
| **This guidance (drafts)** | Draft for review, public | "DRAFT for review, [date]. Not adopted WFRC/MAG policy. Comments welcome." |

Keep the wording plain and short. A banner over three lines stops being read; link to the model-use notes for the rest.

## 2. Validation

How to label calibration and validation results, how much detail to publish, and how to group it. This is the spec for both the official Validation Report and the public calibration site.

More detail always shows more misfit: any model looks good in aggregate and poor on single links. The goal is not less detail but **detail people read correctly**. Readers lose trust when:

- groupings change between releases,
- a bold percentage rests on a handful of observations,
- error on low-volume roads is shown without its scale, or
- calibration fit is presented as accuracy.

The rules below address each of these.


### 2.1 Label every comparison

The same counts and surveys used to adjust the model (friction factors, speeds, truck factors, constants) are often the ones it is compared against. A good match then shows the model was **fitted**, not that it was **tested**.

| Label | Use when | Wording on the chart |
|---|---|---|
| **Calibration check** | Observed data were used to adjust the model | "Model was calibrated to these observations. Agreement shows fit, not independent accuracy." |
| **Independent validation** | Observed data were not used in any calibration step | "Observations were not used in calibration." |
| **Mixed** | Some observations were used, others not | Flag each with `used_in_calibration` and show the two groups separately. |
| **Reasonableness check** | No observed data; compared to other models, rates, or expectations | "Compared with [source]; not an accuracy test." |
| **Forecast** | Future year | "No observations exist. Depends on assumptions listed in [scenario table]." |

Rules:

1. Record which stations, screenlines, and survey targets entered each calibration round (in the calibration log).
2. If no independent data exists, say so. Possible sources: a different count year (e.g. 2022 or 2024 counts against the 2023 model), a held-out set of stations, UDOT speed or probe data, UTA ridership by route.
3. Show calibration and validation results side by side, even if the validation group is small.
4. Never describe calibration fit as "validation."


### 2.2 How much detail, and how to group it

#### Rules

1. **Fix the groupings in advance and keep them across releases.** Choose them before results are known and publish the list. Stable groupings make misfit read as honest; changing them reads as selection. Any change needs a version note.
2. **Match openness to the scale the model claims.** The model claims reliability at regional, county, and major-corridor scales. Those are the headline results. Finer groupings are supporting evidence, not claims.
3. **Set a minimum size per group.** Report a group statistic (percent difference, %RMSE) only when the group has enough observations. Suggested minimums: 10 count stations, 5 screenline crossings, 50 unweighted survey records, 3 transit routes. Below that, show the individual points with no summary statistic, or merge the group into its parent. *These are suggestions, not FHWA thresholds; check against the FHWA manual before citing.*
4. **Show error against volume.** Percent error on low-volume roads is high by nature. Group by volume band (e.g. under 5k, 5k to 10k, 10k to 25k, 25k to 50k, over 50k) and show a scatter or %RMSE by band, so local misfit is seen at its scale.
5. **Single breakdowns are open; combined breakdowns are on request.** County alone or functional class alone: open. County × class × period × vehicle class: on request or internal, unless every cell meets rule 3.
6. **Explain outliers; don't hide them.** List any station, screenline, or route that misses widely, with a one-line reason: count problem, network coding, known model limit, or unexplained. "Unexplained" is acceptable.

#### Tiers

**Tier 1** is the headline, open, in the Validation Report. **Tier 2** is open supporting detail, interactive or in an appendix. **Tier 3** is on request or internal.

| Topic | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Highway volumes (count stations) | Region and functional class: count, percent difference, %RMSE; %RMSE by volume band; scatter | County; area type; period; vehicle class (one at a time); station table (2.3) with calibration flag | Combined breakdowns; hourly profiles; parallel-corridor tuning |
| VMT | Region; county | County × roadway class; vehicle class | Super district × facility type targets |
| Screenlines | All screenlines, total and each one | By vehicle class | By period |
| Speeds and travel time | Region by period and facility class | Corridor travel-time comparisons | Google API origin-destination samples (check terms) |
| Household model and auto ownership | Region and county distributions | PUMA; large district | Small district, city, TAZ |
| Trip generation and distribution | Trips per household by purpose; average trip length by purpose; trip-length curves | County productions and attractions; intrazonal share; district flows | District-to-district matrices; home-based work by income × autos |
| Mode choice and transit | Region mode share by purpose; boardings by mode (commuter rail, light rail, BRT, bus) | Boardings by access mode and period; commuter-rail station boardings | Route and stop level; stop-to-stop flows |
| Commercial vehicles | Region by class | By purpose | LOCUS-based tables (licensed) |
| Calibration history | Final run, plus summary of rounds (target, change, result) | Calibration site as a labeled archive | Abandoned or hidden runs, run configs |
| Observed data | Aggregates only | Aggregated survey tables meeting 2.2 rule 3 | Record-level survey data: never in git; shared only under the owner's terms |


### 2.3 Continuous count stations

Continuous count stations (CCS) are UDOT's permanent recorders of volume, classification, and speed. They are the strongest observed data in calibration and the most often asked about. This section applies the rules above to them.

#### What to publish, link, or request

| Detail | Recommendation | Why |
|---|---|---|
| Station ID and location | **Link** to UDOT's station layer; **publish** our crosswalk (station ID to model segment/link) | UDOT owns the station records; the crosswalk is our work. |
| Source counts and period | **Publish** a table: source, years, days included, day type, seasonal adjustment, vehicle classes. **Link** to UDOT for raw hourly data. | Readers must know what "observed" means. |
| Exclusions | **Publish** the exclusion list with reasons (equipment gaps, construction, short count, off-network). | Hidden exclusions look like cherry-picking. |
| Station-to-segment matching | **Publish** the rule and the crosswalk. | Reproducible and checkable. |
| Observed vs. modeled by station | **Publish** for the base year, using the fields below. | Core evidence. |
| Station-level error | **Publish** percent and absolute difference by station, grouped per 2.2. Flag outliers with notes. | Aggregates alone hide local misfit. |
| Raw hourly or 5-minute data | **Link** to UDOT. Derived hourly profiles on request. | Not ours to republish. |
| Counts from cities or consultants | **On request**, with the owner's permission. | Rights unknown. |

#### Station table fields

`station_id`, `route`, `direction`, `location_description`, `lat`, `lon`, `model_segment_id`, `match_method`, `match_distance_m`, `count_year`, `count_basis`, `observed_volume`, `modeled_volume`, `diff`, `pct_diff`, `volume_band`, `facility_group`, `area_type`, `county`, `used_in_calibration` (Y/N), `used_in_validation` (Y/N), `excluded` (Y/N), `exclusion_reason`, `notes`.

#### Keep in mind

- Stations are not random. They sit on state routes and major roads, mostly in urban areas. Say so wherever station results are summarized.
- Calibration targets use a weekday window (2023, September 1 to November 15, Tuesday to Thursday; 10 stations use 2024). State the day type and any conversion between AADT and average weekday.
- Confirm the matching rule (nearest feature within 3 m, with manual overrides) and exclusion lists are current before publishing.


### 2.4 The calibration site

A public calibration site, with its per-run reports, shows the process, and that openness supports trust. It can include Tier 2 and some Tier 3 detail if it meets these conditions:

1. **No record-level or licensed data.** Load survey records and licensed data from a secure share; commit only aggregates that meet the minimum group sizes, or extracts stripped to the fields the reports use (zone, district, county; never coordinates or addresses).
2. **No record-level views.** Anything sent to the browser is aggregated first (e.g. access distance in bins, not one row per respondent).
3. **Working-material disclaimer on every page** (1.5).
4. **Standard groupings available,** including volume bands (2.2 rule 4) and a `used_in_calibration` flag on stations and screenlines.
5. **Same groupings as the Validation Report.** The adopted run's Tier 1 and Tier 2 views become the Validation Report (2.5), so the working site and the official report match.


### 2.5 What moves from calibration into the Validation Report

The calibration site is the lab notebook; the Validation Report is the published result. Only results that describe the **released model** move across.

#### Gate

A result moves into the Validation Report only when all of these hold:

1. It comes from the **adopted run** for a tagged release (e.g. `v10.0.0`), not an intermediate calibration run. The report is labeled by release version; the calibration run ID appears once, as provenance.
2. Its grouping is on the Tier 1 or Tier 2 list (2.2) and every reported group meets the minimum size.
3. It carries a comparison label (2.1).
4. Its observed data source, year, and any exclusions are documented.

#### Contents of the Validation Report

| Report section | Content | Source tier |
|---|---|---|
| 1. Summary | One page: what was compared, headline fit at region and functional-class level, main limitations | Tier 1 |
| 2. Data and method | Observed sources and years, day type, exclusions, matching rules, which data were used in calibration vs. held out, metrics used | — |
| 3. Calibration summary | Table of calibration rounds grouped by stage: target, change made, result. Final constants and adjustment factors. Not one page per run. | Summary of calibration log |
| 4. Calibration checks by model stage | Household model, trip generation, distribution, mode choice, assignment: Tier 1 charts in the body, Tier 2 tables in an appendix or interactive view | Tier 1, Tier 2 |
| 5. Independent validation | Results against data not used in calibration (other count years, held-out stations, speeds, route ridership). If none exist, say so. | Tier 1, Tier 2 |
| 6. Known misfits | Outlier list with one-line reasons (2.2 rule 6) | Tier 2 |
| 7. Sensitivity tests | Response to fuel cost, transit service, growth, and similar tests, with expected direction and size | Tier 1 |
| 8. Appropriate use | Model-use notes (1.3) | — |
| Appendix | Station table, screenline table, data dictionary for the tables | Tier 2 |

#### What stays on the calibration site only

- Intermediate and abandoned runs, run-to-run comparisons, and the run selector.
- Tuning views (parallel-corridor calibration, single-station hourly profiles, county-by-class-by-period combinations).
- Tier 3 detail generally, and anything that fails the minimum group size.
- Debug output and working notes.

#### Before release

Until a release is tagged, any public validation page is a **draft**: it names the calibration run it shows and carries the draft disclaimer.

## 3. Governance

The practices that keep parts 1 and 2 working: who owns a release, how data rights and privacy are handled, how runs and versions are labeled, and how users are supported.


### 3.1 Ownership and approvals

- **One owner per release.** Each release has one accountable role, with a back-up, responsible for the README, release letter, version table, and contact line.
- **Joint sign-off.** WFRC and MAG both sign off on an official release.
- **One front door.** One contact address (`analytics@wfrc.utah.gov`) and one version table, linked from every page that mentions the model.
- **Approval levels.**

  | What is published | Approved by |
  |---|---|
  | Model release | Technical committee or equivalent, plus WFRC and MAG directors |
  | Validation Report | Modeling lead, plus release owner |
  | Scenario summary | Modeling lead, plus program manager |
  | Working material (calibration site, run records) | Modeling lead; carries the working-material disclaimer |

- **Exceptions in writing.** Access outside the standard path (news outlets, disputes, legal matters) is granted in writing by a named director and logged.


### 3.2 Data rights

- **Rights inventory.** Keep a file-by-file list of every input and observed dataset with its owner and redistribution terms. Check it before anything goes into a public repository or site.
- **Owners first.** Survey data, commercial data (e.g. LOCUS), partner networks, and count data are shared on their owners' terms. When terms are unclear, link to the owner or share on request.
- **Coordinate with data owners** before publishing detailed comparisons against their data, e.g. station-level comparisons against UDOT counts, route-level comparisons against UTA ridership.
- **Licensing.** Each repository carries a LICENSE or NOTICE file. Documentation and evidence follow WFRC's CC BY 4.0 terms; model code and inputs are shared under the release letter unless counsel approves an open license.
- **Funding terms.** Check grant and funding agreements (including federal planning funds) for access or data-sharing requirements.


### 3.3 Privacy

- **Aggregates only** from person-level sources such as household and on-board surveys.
- **Record-level data stays out of repositories.** Load it from a secure share or database. Commit only aggregates, or extracts stripped to zone, district, or county with no coordinates or addresses.
- **Minimum group sizes** apply to every published table and chart (2.2 rule 3).
- **Nothing record-level reaches the browser.** Interactive pages receive aggregated data only.
- **Public records.** Model inputs and outputs held by WFRC and MAG may be requested under GRAMA (Utah Code 63G-2). Classify them with counsel, and keep the sharing policy consistent with what would be released on request. Presuming openness matches GRAMA's default.


### 3.4 Openness by default

- **Set by policy, not by repository.** Whether material is public follows the matrix in 1.2, whoever creates the repository or site.
- **Open:** documentation, calibration and validation evidence, working calibration sites and run records (with disclaimers).
- **On request:** the runnable model and raw inputs, under the release letter.
- **Check before creating** any public repository or site: rights inventory, privacy rules, disclaimer.


### 3.5 Run status and third-party runs

- **Every run has a status:** Official, Draft, Sensitivity test, or Third-party (1.4).
- **Only approved runs from tagged releases are "official."**
- **Third-party runs** may not be called official or use WFRC/MAG branding without approval, and carry the third-party disclaimer.
- **Registry.** Keep a list of known derivative and third-party runs.


### 3.6 Versioning and corrections

- **Tag every release** (e.g. `v10.0.0`).
- **Errata page** for each version.
- **Material errors** get a patch release or correction notice within a stated time, and known users are told.
- **Retire old versions** on a stated schedule; their pages carry the superseded disclaimer.


### 3.7 Support

- **Three tiers:** self-serve documentation (everyone); request-based access with one-time onboarding (Model Users Group); scheduled technical help (limited).
- **Published response time** for access requests (e.g. 10 business days).
- **Annual Model Users Group meeting** to review releases, errata, and requests.


### 3.8 Access control

- **Revocation triggers** are stated in the release letter: passing the model on, presenting third-party runs as official, misusing branding. A named role decides.
- **Branch protection** on release branches before access widens beyond staff (requires a GitHub plan that enforces it).
- **Development branches** (`v10x`, `calib/*`, `feature/*`) stay with staff; users get tagged releases.


### 3.9 Rollout sequence

A sequence that fits current staffing:

1. **One version table** for each release's documentation, linked from every page.
2. **Model README (1 to 2 pages):** what the model is, how to get it, release-letter summary, version table, contact, model-use notes, and labels.
3. **LICENSE/NOTICE and a Terms link** in each repository.
4. **Status disclaimers** on every public site and document.
5. **Validation Report** built to part 2, with the Process Report (including coefficient tables), calibration log, assumptions table, sensitivity summary, and errata page.
6. **Count-station package.**
7. **Calibration site** run as a labeled working archive.
8. **Keep on request:** the runnable package and raw inputs.
9. **Hold for now:** link- and TAZ-level future-scenario outputs, parcel-level data, anything without confirmed rights.
10. **Review after six months:** requests, support hours, errors found; adjust the policy.

## Sources

### WFRC and UDOT

- WFRC, [WF-TDM documentation](https://wfrc.utah.gov/wftdm-docs) and [v10.0 documentation](https://wfrc.utah.gov/wftdm-docs/v10x/v1000/index.html)
- WFRC, [Models and Forecasting](https://wfrc.utah.gov/?p=21753)
- WFRC Analytics, [Get the model](https://wfrcanalytics.github.io/models/get-the-model.html), [Terms](https://wfrcanalytics.github.io/terms/), [Contact](https://wfrcanalytics.github.io/contact/)
- WF-TDM repositories: development, calibration (`report/*.qmd`), documentation
- UDOT, [Traffic Statistics](https://connect.udot.utah.gov/business/traffic-data/traffic-statistics/) and the [AADT_Unrounded service](https://maps.udot.utah.gov/central/rest/services/AADT/AADT_Unrounded/)

### Guidance

- FHWA TMIP, [Travel Model Validation and Reasonableness Checking Manual, 2nd ed.](https://rosap.ntl.bts.gov/view/dot/55924) (FHWA-HEP-10-042). *Not read in full; the PDF could not be extracted. Verify any tolerance or practice against the manual before citing it.* A peer-review page cites the 1997 manual for daily volume tolerances of about 7 percent (freeways) and 10 percent (major arterials): [Iowa DOT peer review calibration tips](https://www.fhwa.dot.gov/planning/tmip/resources/peer_review_program/iadot/calibration_tips.cfm). Treat as secondary.
- Utah Code Title 63G, Chapter 2 (GRAMA): [le.utah.gov](https://le.utah.gov/xcode/title63g/chapter2/C63G-2_1800010118000101.pdf). A 2024 bill amended sections; confirm current text.

### Agency examples (as read, not as endorsements)

- MTC, [Travel Model One](https://github.com/BayAreaMetro/travel-model-one): public code with a user-responsibility disclaimer, and [guidelines for variants](https://github.com/BayAreaMetro/modeling-website/wiki/Guidelines-for-Developing-Variants-of-the-MTC-Travel-Models). No license shown on the page.
- PSRC, [Soundcast](https://github.com/psrc/soundcast): public code, inputs on a file share, release notes pointing to a README on proper use of land-use data. No license shown.
- SANDAG, [ABM](https://github.com/SANDAG/ABM) and [docs](https://sandag.github.io/ABM): public code and documentation; data request form; a separate VMT data disclaimer with redistribution limits.
- Oregon Metro, [trip-based model methodology report](https://www.oregonmetro.gov/sites/default/files/2020/05/13/trip-based-travel-demand-model-methodology-report-May-2020.pdf): public methodology.

Limits: license terms and request processes for the other agencies' repos were not found on the pages read; check their repos directly before quoting them as policy.
