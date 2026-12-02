---
title: "Sharing Policy"
subtitle: "WF-TDM sharing guidance, draft for review"
---

> **DRAFT for review**, 2026-12-02. Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Sharing-Policy/issues).

Who gets what, how the model is described, and what every output carries. Sections 1 to 4 are written to be reused in the model README and Model Users Group materials; section 5 is guidance for staff. Roles, rights, and versioning practices are in [Governance](3-governance.md).

---

## 1. Principles

1. **Open documentation and evidence; request-based model and licensed data.** Reading how the model works and how well it fits needs no permission. Running it needs a conversation.
2. **Share evidence with its limits.** Every published number carries its vintage, source, and status (observed, base-year modeled, forecast).
3. **Publish aggregates freely; never publish anything that could identify a person or breach a data license.** Record-level survey data is never committed to a repository.
4. **One front door.** One README section, one contact address, one version table.
5. **The official model is distinguishable from everything else.** Only WFRC/MAG-approved tagged releases are "official."

---

## 2. Who gets what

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
| Count-station comparisons | Full | O/L per [validation standard](2-validation-standard.md) | O/L per validation standard | S: summary statistics |
| Model outputs: base year | Full | R: link-, segment-, and TAZ-level outputs | S: region, county, corridor, screenline summaries | S: published maps and summaries |
| Model outputs: future scenarios | Full | R: with labels (section 4) | S: published scenario summaries | S: official, labeled summaries only |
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

---

## 3. About the model (model-use notes)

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

---

## 4. Labels every chart, map, or download carries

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
| Comparison label | Calibration check / Independent validation / Reasonableness check / Forecast ([validation standard](2-validation-standard.md)) |
| Source of observed data | Owner, dataset, year, link |
| Limits | Link to the model-use notes |
| Contact and date | Who to ask, and when the item was made |

Additional rules:

- **Maps:** the legend says whether values are modeled. Suppress values on segments where the model has no basis for detail.
- **Downloads:** include a README, a data dictionary, and a `metadata.json` or header block with the table above. No bare CSVs.
- **Drafts:** watermark "DRAFT, not for decision use."
- **Third-party runs:** must say "Run by [organization] using WF-TDM; not reviewed by WFRC/MAG" unless reviewed.

---

## 5. Disclaimers by document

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
| **Model README and release package** (private repo, MUG) | Official, restricted | "WF-TDM v[X.Y.Z], released [date] by WFRC and MAG. Shared under the WF-TDM release letter; do not redistribute. Results are modeled estimates, not observations. Read 'About the model' before applying results. Contact: [address]." |
| **Validation Report** (released) | Official, public | "Validation of WF-TDM v[X.Y.Z], base year [2023]. Most comparisons use observed data that were also used to calibrate the model; they show fit, not independent accuracy. Sections labeled 'Independent validation' use data held out from calibration. Model results are estimates with known limits; see 'Appropriate use.'" |
| **Validation Report** (before release) | Draft, public | "DRAFT. Preliminary results from calibration run [C##], [date]. Numbers will change before WF-TDM v[X.Y] is released. Not for citation or decision use." |
| **Process Report, What's New, Data Dictionary** | Official, public | "Documents WF-TDM v[X.Y.Z], released [date]. The current version is [link]." |
| **Any page for a superseded version** | Superseded, public | "SUPERSEDED. This page documents WF-TDM v[X.Y], replaced by v[A.B] on [date]. Kept for reference. Use [link] for current work." |
| **Calibration site** (`WF-TDM-Calibration`) | Working material, public | "WORKING MATERIAL. This site records the calibration of WF-TDM v[X] while it is being built. It shows intermediate model runs; results change from run to run and most runs are not adopted. Observed targets were used to adjust the model, so agreement shows fit, not independent accuracy. Not an official WFRC/MAG product and not for citation. Official results: [Validation Report link]. Questions: [address]." |
| **Model runs site** (`WF-TDM-Runs`) | Working material, public | "WORKING RECORD of model runs by WFRC/MAG staff. Listing a run here does not make it official or reviewed. Runs may use draft inputs or draft model versions. Official scenario results are published in [plan or documentation link]." |
| **Published scenario summaries and maps** | Official, public | Short form from section 3, plus the run status from section 4. |
| **Project traffic forecasts** | Official, public | Existing WFRC text, kept: margin of error of 10 to 20 percent on a single segment; for environmental studies or alternatives analysis, use the model directly. |
| **Downloads (tables, GIS layers)** | As labeled | Header or `metadata.json` with the section 4 fields; first line: "Modeled estimate from WF-TDM v[X.Y.Z], [scenario], run [ID], status [Official/Draft]. See [link] for limits." |
| **Third-party runs** | Not reviewed | "Run by [organization] using WF-TDM v[X.Y.Z]. Not reviewed or endorsed by WFRC or MAG." |
| **This guidance (drafts)** | Draft for review, public | "DRAFT for review, [date]. Not adopted WFRC/MAG policy. Comments welcome." |

Keep the wording plain and short. A banner over three lines stops being read; link to the model-use notes for the rest.
