---
title: "1. Sharing"
---

{{< include _banner.md >}}

Which document holds which level of information, how the model is described, what every output carries, how each document is disclaimed, and which repositories are public. Sections [1.1](#s1-1) to [1.4](#s1-4) can be reused on the model home page and in Model Users Group materials.

## 1.1 Principles {#s1-1}

1. **Open by default.** Documentation, evidence, and official model releases are public. Material is restricted only when WFRC/MAG lack the right to redistribute it, or when it is a draft not yet labeled as working material.
2. **Share evidence with its limits.** Every published number carries its vintage, source, and status (observed, base-year modeled, forecast).
3. **Publish aggregates freely; never publish anything that could identify a person or breach a data license.** Record-level survey data is never committed to a repository.
4. **One front door.** One shared model home page and one version table, with an official contact at each agency (WFRC and MAG) for its own area. Every other page that mentions the model links to these rather than repeating them.
5. **Disclaim, don't gate.** Labels and disclaimers, not access lists, tell readers what a result is and how far to trust it.
6. **The official model is distinguishable from everything else.** Only WFRC/MAG-approved tagged releases are "official."
7. **Show where numbers come from.** Every parameter, target, and forecast can be traced to its data, method, and version.

## 1.2 Information levels and where they live {#s1-2}

Every piece of model information sits at one of four levels. Each document holds a set level, and its disclaimer ([1.5](#s1-5)) says what that level means for the reader.

| Level | What it contains | Reader takeaway |
|---|---|---|
| **1. Primary** | Region, county, and major-corridor results; plain-language summaries; the main calibration targets, the checks the Validation Report leads with ([3.2](validation.md#s3-2)) | What the model says at the scale it claims to be reliable |
| **2. Supporting** | Component-level detail: coefficients and rates, one-way breakdowns (county, facility class, period), station and screenline tables, change-impact detail; supporting checks, which follow Level 1 in the Validation Report | How the primary results were produced and checked |
| **3. Working** | Intermediate and abandoned runs, combined breakdowns, tuning views, link- and TAZ-level outputs, draft scenarios, code in development; detail checks, on the calibration and validation site's step pages | How the work is being done; not for citation |
| **4. Restricted** | Record-level survey data, licensed data, partner data WFRC/MAG may not redistribute | Not published; held only in a restricted package or at its owner |

: {tbl-colwidths="[20,50,30]"}

### Document map

| Document | Purpose | Level | Status | Disclaimer ([1.5](#s1-5)) |
|---|---|---|---|---|
| Model home page (on GitHub, the README on `main` in the development repository) | Shared front door: what the model is, how to get it, version table, terms of use, each agency's contact | 1 | Official | Model home page and release package |
| Official release (a tag on `main` in the development repository, and its package) | The released model: scripts, control files, redistributable inputs, parameter register, run guide | 2 and 3 | Official | Model home page and release package |
| Development repository | Ongoing model development: branches other than `main`, issues, pull requests | 3 | Working material | Development repository |
| What's New | Changes since the previous version | 1 | Official | Process Report and related |
| Process Report | Model structure and methods, coefficient and rate tables | 2 | Official | Process Report and related |
| Estimation reports and parameter register | Where each parameter came from ([2.2](development.md#s2-2)) | 2 | Official | Process Report and related |
| Release calibration page | How the released model was adjusted: targets, data used, rounds, final constants, every factor ([3.4](validation.md#s3-4)); frozen per version on the calibration and validation site | 2 | Official; Draft before release | Release calibration page |
| Calibration plan and log | Targets, tolerances, changes, results ([2.3](development.md#s2-3)) | 2 | Official at release; working before | Process Report and related, or Calibration and validation site |
| Validation Report | Fit, independent validation, sensitivity tests, review ([3.5](validation.md#s3-5)); generated from the calibration and validation site's data and published as a fixed snapshot per version | 1 first, then 2 | Official; Draft before release | Validation Report (released or before release) |
| Change-impact report | How results moved from the previous version ([4.3](release.md#s4-3)) | 1 and 2 | Official | Process Report and related |
| Calibration and validation site | Run pages and checks against targets; the source of the release calibration page and the Validation Report | 2 and 3 | Working material | Calibration and validation site |
| Run records site | Records and outputs of model runs | 3 | Working material | Model runs site |
| Scenario summaries and maps | Published results for official scenarios | 1 | Official | Published scenario summaries and maps |
| Output downloads | Link-, segment-, and TAZ-level results from official runs | 3 | Official run, working detail | Downloads |
| Forecast memo | One forecast for one plan, project, or study ([5.2](application.md#s5-2)) | 2 | Official, Draft, or Third-party | Project traffic forecasts, or Third-party runs |
| Forecast look-back summaries | Past forecasts compared with what happened ([5.4](application.md#s5-4)) | 1 and 2 | Official | Process Report and related |
| Restricted data package | Data shared only on its owner's terms | 4 | Restricted | Restricted data package |

### Rules

1. **A document never holds a lower level than its row allows.** Level 4 data appears only in the restricted package or at its owner; other documents carry aggregates of it that meet the minimum group sizes ([3.2](validation.md#s3-2) rule 3).
2. **Information moves up a level only through a gate.** Working material (Level 3) enters an official document only from the adopted run, in the standard groupings, with comparison labels ([3.5](validation.md#s3-5)).
3. **Each level links down to the next,** so readers can trace a primary result to its supporting detail and its working record: model home page to reports, reports to the calibration and validation site and run records.
4. **The disclaimer matches the level and status,** not the audience: anyone may read any document except the restricted package.

### Notes

- **Terms of use replace the release letter.** They keep its substance and are public: users are responsible for how they apply and interpret results; changes to the model are disclosed, and results from a modified model are labeled ([1.4](#s1-4)); results do not imply WFRC/MAG review or endorsement; the model is provided without warranty; users consult staff before the uses listed in [5.1](application.md#s5-1) rule 6.
- **The Model Users Group is a community, not an access tier.** Anyone may join. Members get release and errata notices, onboarding, the annual meeting, and review of drafts ([3.7](validation.md#s3-7)). Registration is optional and encouraged, so users hear about corrections.
- **Rights first.** An input is published only after its owner's terms are confirmed in the rights inventory ([6.3](governance.md#s6-3)).
- **SE forecasts are published and disclaimed by the land-use program.** This guide covers them only as model inputs ([2.1](development.md#s2-1)).
- **Results are published even when they miss targets,** with an explanation.

## 1.3 About the model (model-use notes) {#s1-3}

The notes below are the standard text that goes with the model's results. Publish them once, on the model home page ([6.8](governance.md#s6-8)), and link to that page instead of retyping them: from the release notes ([4.1](release.md#s4-1)), the Validation Report's "Appropriate use" section ([3.5](validation.md#s3-5)), every disclaimer ([1.5](#s1-5)), and the "Limits" field of every label ([1.4](#s1-4)). Charts and maps with no room for the full text carry the short form below. When results go to a partner, a consultant, or the public, send the link with them. Review the text with each release, since a new base year or model change can change what the model supports.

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
> **Uncertainty.** A forecast depends on growth, policy, technology, and behavior that cannot be known in advance. Where a decision depends on a forecast, show a range: alternative growth scenarios, sensitivity tests, or the accuracy of past forecasts ([5.4](application.md#s5-4)). Compare alternatives under the same assumptions rather than reading one number as exact.
>
> **When more local analysis is needed.** For design-level work; when a project changes local access, circulation or land use in ways the model's zone and network detail cannot represent; when observed counts disagree with the model locally; and for environmental or legal documents. Use the model directly with local adjustments ([5.1](application.md#s5-1)), or consult WFRC/MAG, rather than reading a map alone.
>
> **Responsibility.** Users are responsible for how they apply and interpret results. Do not imply WFRC or MAG review or endorsement unless it has been given in writing.

**Short form (chart footer):**

> Source: WF-TDM v[version], [scenario], [year]. Modeled estimate, not an observation. See [link] for limits.

**Plain language.** Public summaries use plain language, state the main assumptions in one or two sentences, and meet accessibility standards (alt text, readable contrast, tables that screen readers can follow).

## 1.4 Labels every chart, map, or download carries {#s1-4}

Charts, maps, and tables get copied into slides, reports, and emails, away from the page that explained them. A label lets a reader who sees only that one item know what it shows, which model version and run it came from, whether it is official, and who to ask. It also lets staff trace a number back to its run later.

Labels describe a single item; disclaimers ([1.5](#s1-5)) describe the whole document or site it sits in. An item needs its label even on a page that carries a disclaimer. Whoever makes the item adds the label, from the run record ([2.5](development.md#s2-5)) where possible instead of by hand.

Each item carries the fields below. Where space is short, show the model version, run status, data type, and year on the item itself, and put the rest in a metadata block one click away.

| Item | Content |
|---|---|
| Model and version | e.g. "WF-TDM v10.0.0 (tag), release date" |
| Run ID | Scenario folder or run name, run date |
| Run status | **Official** / **Draft** / **Sensitivity test** / **Third-party** |
| Modified by user | No / Yes, with a pointer to the list of changes ([5.1](application.md#s5-1)) |
| Data type | Observed / Base-year modeled / Forecast |
| Year | Observed year or model year |
| Geography and unit | Segment, link, TAZ, county, district; AADT vs. average weekday; units |
| Key assumptions | SE data version, network and project list, pricing and transit year |
| Comparison label | Calibration check / Independent validation / Reasonableness check / Forecast ([3.1](validation.md#s3-1)) |
| Convergence | Feedback loop convergence and final assignment gap for the run ([2.5](development.md#s2-5)) |
| Source of observed data | Owner, dataset, year, link |
| Limits | Link to the model-use notes |
| Contact and date | Who to ask, and when the item was made |

Additional rules:

- **Maps:** the legend says whether values are modeled. Suppress values on segments where the model has no basis for detail.
- **Downloads:** include a short read-me note describing the files, a data dictionary, and a `metadata.json` or header block with the table above. No bare CSVs.
- **Drafts:** watermark "DRAFT, not for decision use."
- **Third-party runs:** must say "Run by [organization] using WF-TDM; not reviewed by WFRC/MAG" unless reviewed.

## 1.5 Disclaimers by document {#s1-5}

Anyone can land on any page from a search result or a forwarded link, without the context of the page before it. So each document states what it is, how official it is, and where the official version lives.

### Placement rules

1. **On every page, at the top**, not only on the home page. For Quarto sites, put the banner in a shared include (`include-before-body`) so deep links get it too.
2. **In every export:** PDF, printed page, downloaded table (header rows or `metadata.json`), image of a chart (footer line).
3. **In the repository itself** for public repos: first lines of `README.md`, the GitHub "About" description (it shows in search results), and a `NOTICE` file.
4. **Not dismissible** on working and draft material.
5. **Dated.** Each disclaimer names the version or run and the date, so an old copy can be recognized as old.
6. Working sites may add `<meta name="robots" content="noindex">` to keep them out of search results. This lowers stumbling but does not replace the banner.

### Text by document

| Document | Status | Disclaimer (banner text) |
|---|---|---|
| **Model home page and release package** | Official, public | "WF-TDM v[X.Y.Z], released [date] by WFRC and MAG. Use is subject to the WF-TDM terms of use. Results are modeled estimates, not observations; results from a modified model must say so. Read 'About the model' before applying results. Contacts: WFRC [address]; MAG [address]." |
| **Development repository** | Working material, public | "WORKING MATERIAL. This repository holds ongoing development of WF-TDM. Branches other than `main` are unreleased and may change or be wrong. The latest official release is tag [vX.Y.Z]; use it for any applied work. Terms of use: [link]." |
| **Restricted data package** | Restricted | "Restricted data for use with WF-TDM v[X.Y.Z], shared under [owner]'s terms. Do not redistribute. Owner: [name and link]." |
| **Validation Report** (released) | Official, public | "Validation of WF-TDM v[X.Y.Z], base year [2023]. Most comparisons use observed data that were also used to calibrate the model; they show fit, not independent accuracy. Sections labeled 'Independent validation' use data held out from calibration. Model results are estimates with known limits; see 'Appropriate use.'" |
| **Validation Report** (before release) | Draft, public | "DRAFT. Preliminary results from calibration run [C##], [date]. Numbers will change before WF-TDM v[X.Y] is released. Not for citation or decision use." |
| **Release calibration page** | Official, public | "Calibration of WF-TDM v[X.Y.Z], released [date], frozen at release. Shows how the model was adjusted to match [2023] observed data. For how well the model performs and its limits, see the Validation Report: [link]." Before release: the Validation Report's draft text. |
| **Process Report and related** (What's New, Data Dictionary, estimation reports, parameter register, calibration log, change-impact report, look-back summaries) | Official, public | "Documents WF-TDM v[X.Y.Z], released [date]. The current version is [link]." |
| **Any page for a superseded version** | Superseded, public | "SUPERSEDED. This page documents WF-TDM v[X.Y], replaced by v[A.B] on [date]. Kept for reference. Use [link] for current work." |
| **Calibration and validation site** | Working material, public | "WORKING MATERIAL ([date]; latest run [C##]). Intermediate WF-TDM v[X] calibration runs; most aren't adopted, and agreement with targets shows fit, not independent accuracy. Not official; not for citation. Official results: each release's Validation Report ([link]). [Questions]." |
| **Model runs site** | Working material, public | "WORKING RECORD of model runs by WFRC/MAG staff. Listing a run here does not make it official or reviewed. Runs may use draft inputs or draft model versions. Official scenario results are published in [plan or documentation link]." |
| **Published scenario summaries and maps** | Official, public | Short form from [1.3](#s1-3), plus the run status from [1.4](#s1-4). |
| **Project traffic forecasts** | Official, public | Existing WFRC text, kept: margin of error of 10 to 20 percent on a single segment; for environmental studies or alternatives analysis, use the model directly. |
| **Downloads (tables, GIS layers)** | As labeled | Header or `metadata.json` with the [1.4](#s1-4) fields; first line: "Modeled estimate from WF-TDM v[X.Y.Z], [scenario], run [ID], status [Official/Draft]. See [link] for limits." |
| **Third-party runs** | Not reviewed | "Run by [organization] using WF-TDM v[X.Y.Z]. Not reviewed or endorsed by WFRC or MAG." |
| **This guidance (drafts)** | Draft for review, public | "DRAFT for review, [date]. Not adopted WFRC/MAG policy. Comments welcome." |

Keep the wording plain and short. A banner over three lines stops being read; link to the model-use notes for the rest.

## 1.6 Repositories {#s1-6}

The model's own GitHub repositories are named `WF-TDM-…`. Each one is the source of a document in the map ([1.2](#s1-2)) and is shared at that document's level. The development repository is the hub: its input provenance record ties every model input to the supporting repository that produced it.

| Repository | What it holds | Level | Visibility and disclaimer ([1.5](#s1-5)) |
|---|---|---|---|
| `WF-TDM-Development` | The model: official releases as tags on `main` ([4.1](release.md#s4-1)), development on other branches, and the input provenance record | 2 and 3 | Public; model home page and release package on `main` and tags, development repository on other branches |
| `WF-TDM-Documentation` | Sources of What's New, the inputs documentation and the Validation Report ([4.2](release.md#s4-2)) | 1 and 2 | Public; Process Report and related, or Validation Report |
| `WF-TDM-Calibration` | The calibration and validation site, its curated run data ([2.3](development.md#s2-3)), and the calibration page for each release ([3.4](validation.md#s3-4)) | 2 and 3 | Public; calibration and validation site, or release calibration page |
| `WF-TDM-Runs` | Run records and outputs ([2.5](development.md#s2-5)) | 3 | Public; model runs site |
| `WF-TDM-Practice-Guide` | This guide | — | Public; this guidance |

: {tbl-colwidths="[24,35,11,30]"}

A repository is made public only after the checklist in [6.5](governance.md#s6-5) is met and the switch is approved ([6.2](governance.md#s6-2)).

### Supporting repositories

Inputs are prepared, parameters estimated, components calibrated and results checked in many smaller repositories (`TDM-INP-`, `TDM-GEO-`, `TDM-EST-`, `TDM-CAL-`, `TDM-VAL-`, `DATA-` and others). They are not listed here. They are reached through the development repository:

1. **The input provenance record is the list.** For each model input it names the supporting repository and the commit or tag that produced it, with the source note fields of [2.1](development.md#s2-1) rule 1. A supporting repository that feeds no input in the record is not part of the model.
2. **An official release depends only on public repositories and the restricted data package.** Every repository named in the record for a release is public by the time the release is tagged ([6.5](governance.md#s6-5) checklist).
3. **Code public, restricted data outside.** A repository whose scripts read record-level or licensed data keeps the scripts public and loads the data from a secure share or database ([6.4](governance.md#s6-4)). Where the restricted step cannot be separated, it stays in a private repository that passes only aggregates on, and the record names that step as restricted.
4. **Each supporting repository points back.** The first lines of its README say what it produces and link to the development repository's provenance record; while it is working material it carries the development repository disclaimer.
5. **Retired repositories are archived, not deleted,** with a README line naming what replaced them, so provenance links from past releases still resolve.
