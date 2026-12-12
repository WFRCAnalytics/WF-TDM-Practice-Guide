---
title: "2. Development"
---

{{< include _banner.md >}}

How inputs are prepared, parameters are set, the model is calibrated, and runs are checked and recorded.

## 2.1 Input data {#s2-1}

Inputs drive forecasts as much as model code does. Each input has an owner, a version, and a record of where it came from.

**Input or parameter.** A file that changes by scenario or forecast year is an **input**, covered here. A file that is fixed for a model version and the same in every scenario is a **parameter**, covered by the parameter register ([2.2](#s2-2)), whether it holds coefficients or a lookup table, curve, or factor.

The table lists the types of input and the practice for each, not every file. The complete list is the input provenance record in the development repository ([1.6](sharing.md#s1-6)).

| Input | Source and owner | Practice |
|---|---|---|
| **Socioeconomic (SE) data** | WFRC and MAG land-use modeling (REMM and MAG equivalents), county control totals | Versioned and dated as a set; control totals documented; only the adopted version, approved by the land-use lead, is used in an official run; changes between versions summarized by county and city |
| **Highway networks** | Master network, coded from the adopted RTP, TIP, and amendments | One master network with project attributes (project ID, plan, phase, year); each scenario network built from it by script, not by hand; project list published with each scenario |
| **Transit networks** | UTA service plans and RTP transit projects | Base-year service matched to a stated UTA service period; future service tied to plan projects |
| **TAZ system and districts** | WFRC/MAG | Versioned; crosswalks to Census geography and to the previous TAZ system kept with each release |
| **External trips** | Count data at cordon stations, statewide model | Source, year, and growth method documented |
| **Technology and policy assumptions** (e.g. connected and automated vehicle capacity effects, e-commerce growth) | Research literature, peer models, staff judgment | Source and reasoning documented; named in each scenario definition (rule 4), because they change forecasts |
| **Observed data for estimation, calibration, and validation** | Survey sponsors, UDOT, UTA, commercial providers | Listed in the rights inventory ([6.3](governance.md#s6-3)) with year, owner, terms, and processing steps |

Rules:

1. **Every input file has a source note:** owner, date, version, and the script or workbook that produced it. Notes for all inputs are gathered in the development repository's input provenance record, which also names the supporting repository and commit that produced each file ([1.6](sharing.md#s1-6)). Source workbooks (`_source - ...`) stay next to the files they produce. Data read from a database at run or report time (e.g. survey tables in a data warehouse) has no file to version: record the table names and, each time it is read, a row count and checksum, so a change in the table shows.
2. **Scripts, not hand edits,** produce model-ready inputs from source data, so they can be rerun when the source changes.
3. **Input QA checks before an official run:** SE totals match control totals; network connectivity and attribute ranges pass; every plan project appears in the right scenario year; transit lines are connected to the network.
4. **Scenario definitions are fixed and named.** Each official scenario (e.g. Base 2023, Needs 2036/2046/2055) has a one-page definition: SE version, network version, project list, pricing, and transit assumptions. Folder names follow the definition, not the other way around.
5. **Draft inputs make draft runs.** A run that uses a draft input, such as an SE forecast still under review by the land-use program, is a Draft run ([1.4](sharing.md#s1-4)) and names the draft version.

## 2.2 Model estimation {#s2-2}

Estimation sets the model's parameters from data. Readers need to know which parameters came from data, which were borrowed or judged, and which were tuned in calibration.

### Parameter register

The register is a single table covering every parameter file and parameter block in the model. It is published with each release. Parameters include lookup tables, curves, and factors as well as coefficients and constants (for example household disaggregation curves, speed and capacity tables, volume-delay functions, time-of-day factors); for these, fields that do not apply, such as sample size, read "n/a".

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
- **Calibrated:** adjusted so model results match observed targets ([2.3](#s2-3)).

An estimated coefficient that is changed during calibration becomes **asserted**, and the register records both values.

### Estimation data

1. **Survey processing is versioned code:** weighting, expansion, trip linking, cleaning, and geocoding to zones.
2. **Each estimate names the exact dataset version** it used.
3. **Record-level estimation data stays out of repositories** and follows the owner's terms ([6.4](governance.md#s6-4)).

### Estimation report for each component

1. Specification, with the alternatives tried and the reasons for the one chosen.
2. Coefficients with standard errors or t-statistics, sample size, and goodness of fit.
3. Implied behavior: value of time, ratio of out-of-vehicle to in-vehicle time, elasticities, compared with accepted ranges and with peer models.
4. Comparison with the previous model version.
5. Constraints imposed on any coefficient, and why.

### Reasonableness rules

- Coefficient signs and ratios fall within stated bounds; values outside them are explained.
- Borrowed parameters name the source model, its region and year, and why they transfer.
- Asserted parameters state the judgment and who made it.

### Re-estimation cycle

- A new household travel survey triggers re-estimation of the components it informs; the register shows which parameters were re-estimated and which carried over.
- The register shows each parameter's age, so values from older surveys are visible.

### Reproducibility

- Estimation scripts live in a repository.
- Scripts write the parameter files the model reads, with no hand copying between estimation output and model input.
- Parameters set inside model scripts carry a register entry, not only a code comment.

### Activity-based model (v11)

The same register and report standard apply when estimating ActivitySim components, including its estimation mode.

## 2.3 Calibration practice {#s2-3}

Calibration adjusts a limited set of constants and factors so the base-year model matches observed targets. This section covers how calibration is done. Part 3 covers how its results are shown and judged:

- **Labels** for every comparison with observed data: [3.1](validation.md#s3-1)
- **The calibration and validation site, and the release calibration page:** [3.4](validation.md#s3-4)
- **What moves into the Validation Report:** [3.5](validation.md#s3-5)
- **Sensitivity tests,** which a run passes through before it is adopted: [3.6](validation.md#s3-6)

Rules:

1. **Write a calibration plan before calibrating.** It lists, for each model step: targets, their sources and years, tolerances, and which parameters may be adjusted.
2. **Set targets and tolerances in advance.** Changing a target or tolerance during calibration is logged with the reason. Targets are versioned in a **target register**: for each observed dataset, every version with its date, source commit, what changed (the data, or the code that computes a target from it, such as station matching or vehicle-class splits), and why. A target change is committed with its register entry. The calibration and validation site scores every run against the current targets, so runs stay comparable, and marks when each check's targets last changed; a released Validation Report keeps the versions in force on its release date ([3.5](validation.md#s3-5)).
3. **Adjust constants and factors, not estimated coefficients.** Mode-specific constants, friction factors, time-of-day factors, and similar factors are calibration parameters. Changing an estimated coefficient needs a logged reason and a register update ([2.2](#s2-2)).
4. **Disclose every adjustment factor.** District-to-district factors (k-factors), special-generator adjustments, and scaling factors are listed in the register and on the release calibration page ([3.4](validation.md#s3-4)) with their size and reason. Prefer fixing the cause over adding a factor.
5. **Use one calibration log** with a standard entry: round, date, commit, change, target, result. The log records which observed data (stations, screenlines, survey targets) entered each round, so [3.1](validation.md#s3-1) can separate calibration checks from independent validation.
6. **Stopping rule.** Calibration of a step ends when its targets are within tolerance, or when further change gives no clear improvement; the log says which.
7. **Hold out data for validation** where possible: a set of count stations, another count year, or route-level ridership not used as a target.
8. **Track conformity considerations during calibration.** List each travel model method air quality conformity requires (40 CFR 93.122(b)): validation against counts for a recent base year, forecast reasonableness, capacity-sensitive assignment, feedback between assignment and distribution, sensitivity to time and cost, and speed estimation. For each, record how the model meets it, its status, what is still missing, and the calibration checks that show the run's fit for it, and review the list with every calibration run. This keeps the adopted run ready for conformity, so gaps surface while they can still be fixed in calibration rather than at the conformity determination. It is not the conformity analysis itself, which uses the released model ([5.1](application.md#s5-1)). For sensitivity and forecast reasonableness, the list links to the validation results ([3.6](validation.md#s3-6)) instead of keeping its own.
9. **Run the sensitivity tests before adopting a run.** Run the standard set on the candidate run near the end of calibration, and fix or explain every result rated Off. Record any adjustment made because of a test ([3.6](validation.md#s3-6)).
10. **Freeze the release calibration page when the release is tagged,** together with the Validation Report's snapshot ([3.4](validation.md#s3-4), [3.5](validation.md#s3-5)). It is the official record of what was adjusted, so keep the log, targets, and reasons complete enough to generate it.

## 2.4 Quality assurance and testing {#s2-4}

1. **Changes go through pull requests** with a description of what changed and what was run to confirm it.
2. **Regression run for model changes.** A change to scripts or parameters is run against the current reference scenario, and the PR reports the change in key outputs: regional VMT, vehicle hours, mode shares, transit boardings, and screenline totals. Unexplained differences block the merge.
3. **Input QA** ([2.1](#s2-1), rule 3) runs before every official run.
4. **Output checks** after every official run: convergence reached (the feedback loop's own stopping test, at least 95% of trip-table cells and of daily links converged at the final iteration, and the final assignment's relative gap target in every period), no negative or missing values, totals balance across steps (productions to attractions, trips to assignment). Convergence is a gate on the run, not a validation check: it compares the model with itself, so it's reported ahead of validation results, and a run that misses it is flagged wherever its results are shown.
5. **Review before release:** a second staff member checks the calibration log, the register, the release calibration page, and the Validation Report against the adopted run.

## 2.5 Reproducibility and run records {#s2-5}

Every official run can be reproduced and traced.

| Recorded for every run | Example |
|---|---|
| Model version | Tag or commit, and whether the working copy had uncommitted changes |
| Inputs | SE version, network version, scenario definition, and checksums of input files |
| Software | Cube/Voyager version, Python environment, operating system |
| Settings | Control Center file, overrides applied |
| Convergence | Feedback loop convergence at the final iteration; final assignment gap and iterations for each period |
| Run time and machine | Start and end time, computer |
| Status | Official / Draft / Sensitivity test / Third-party |

Official runs are made through a run-management framework that records these fields automatically, or record them by hand. Third-party runs submitted for review provide the same record.

### What is kept, and where

Run records are small and kept for every run. Full model outputs are large, so they are kept only where a later step needs them:

| Run | Kept | Where |
|---|---|---|
| A release's official runs (the base year and each official scenario, run from the tag) | Run record and full outputs, for as long as the version is in use and through its retirement ([4.4](release.md#s4-4)) | The model team's Google Drive release archive, one folder per release version, linked from the version table ([4.2](release.md#s4-2)) |
| Official forecasts ([5.4](application.md#s5-4)) | Run record, forecast memo, and full outputs | The same Google Drive archive, one folder per forecast |
| Calibration and investigation runs | Run record for every attempt; the curated data the calibration and validation site reports from, for the latest attempt | The calibration repository; full outputs only while working |
| A release's adopted calibration run | As other calibration runs, plus its frozen snapshot, the source of the release calibration page and the Validation Report ([3.5](validation.md#s3-5)) | The calibration repository. Its full outputs are not needed: the tagged release reproduces them. |
| Draft, abandoned, and test runs | Run record | Where the run was made |

**The archive is public and read-only.** The model and its runs hold no personal information, so, following [1.1](sharing.md#s1-1) (open by default; disclaim, don't gate), the Google Drive archive is shared as "anyone with the link can view," with edit access limited to the project and product leads, so the record cannot be changed or deleted by its readers. Corrections go on the errata page ([4.5](release.md#s4-5)), never into the archived folder.

- **Redistribution rights still apply.** Before a folder is shared, check its files against the rights inventory ([6.3](governance.md#s6-3)). An input WFRC/MAG may not redistribute (licensed data, or partner data shared on its owner's terms) is left out of the public folder and replaced with a note pointing to its owner; anything Level 4 ([1.2](sharing.md#s1-2)) stays in the restricted data package.
- **Each folder explains itself.** It carries the run record and a README naming the release, tag, and status, with the disclaimer for that status ([1.5](sharing.md#s1-5)), so a folder can be matched to its tag, inputs, and settings without the run-management framework.
