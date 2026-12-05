---
title: "3. Validation"
---

{{< include _banner.md >}}

How to label calibration and validation results, how much detail to publish, how to group it, and how the model's response to change is tested. This is the spec for both the official Validation Report and the public calibration site.

More detail always shows more misfit: any model looks good in aggregate and poor on single links. The goal is not less detail but **detail people read correctly**. Readers lose trust when:

- groupings change between releases,
- a bold percentage rests on a handful of observations,
- error on low-volume roads is shown without its scale, or
- calibration fit is presented as accuracy.

The rules below address each of these.

## 3.1 Label every comparison {#s3-1}

The same counts and surveys used to adjust the model (friction factors, speeds, truck factors, constants) are often the ones it is compared against. A good match then shows the model was **fitted**, not that it was **tested**.

| Label | Use when | Wording on the chart |
|---|---|---|
| **Calibration check** | Observed data were used to adjust the model | "Model was calibrated to these observations. Agreement shows fit, not independent accuracy." |
| **Independent validation** | Observed data were not used in any calibration step | "Observations were not used in calibration." |
| **Mixed** | Some observations were used, others not | Flag each with `used_in_calibration` and show the two groups separately. |
| **Reasonableness check** | No observed data; compared to other models, rates, or expectations | "Compared with [source]; not an accuracy test." |
| **Forecast** | Future year | "No observations exist. Depends on assumptions listed in [scenario table]." |

Rules:

1. Record which stations, screenlines, and survey targets entered each calibration round ([2.3](development.md#s2-3), rule 5).
2. If no independent data exists, say so. Possible sources: a different count year (e.g. 2022 or 2024 counts against the 2023 model), a held-out set of stations, UDOT speed or probe data, UTA ridership by route, or a backcast (running the model for an earlier year with that year's inputs).
3. Show calibration and validation results side by side, even if the validation group is small.
4. Never describe calibration fit as "validation."

## 3.2 How much detail, and how to group it {#s3-2}

### Rules

1. **Fix the groupings in advance and keep them across releases.** Choose them before results are known and publish the list. Stable groupings make misfit read as honest; changing them reads as selection. Any change needs a version note.
2. **Match openness to the scale the model claims.** The model claims reliability at regional, county, and major-corridor scales. Those are the headline results. Finer groupings are supporting evidence, not claims.
3. **Set a minimum size per group.** Report a group statistic (percent difference, %RMSE) only when the group has enough observations. Suggested minimums: 10 count stations (15 for %RMSE, which one station can swing on a small group), 5 screenline crossings, 50 unweighted survey records, 3 transit routes. Below that, show the individual points with no summary statistic, or merge the group into its parent. *These are suggestions, not FHWA thresholds; check against the FHWA manual before citing.*
4. **Show error against volume.** Percent error on low-volume roads is high by nature. Group by volume band (e.g. under 5k, 5k to 10k, 10k to 25k, 25k to 50k, over 50k) and show a scatter or %RMSE by band, so local misfit is seen at its scale.
5. **Single breakdowns are Level 2; combined breakdowns are Level 3.** County alone or functional class alone: Level 2. County × class × period × vehicle class: Level 3 working material, unless every cell meets rule 3.
6. **Explain outliers; don't hide them.** List any station, screenline, or route that misses widely, with a one-line reason: count problem, network coding, known model limit, or unexplained. "Unexplained" is acceptable.
7. **State a target for each Level 1 metric** before results are known (e.g. %RMSE by volume band, regional VMT within a stated percent), and report whether it was met.

### Levels by topic

Levels as defined in [1.2](sharing.md#s1-2): **Level 1** goes in the body of the Validation Report; **Level 2** in its appendix or interactive views; **Level 3** stays in working material.

| Topic | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Highway volumes (count stations) | Region and functional class: count, percent difference, %RMSE; %RMSE by volume band; peak and off-peak volume; scatter | County; area type; period; vehicle class (one at a time); station table ([3.3](#s3-3)) with calibration flag | Combined breakdowns; hourly profiles; parallel-corridor tuning |
| Time of day | Regional share of daily volume by period | Period by facility class | Hourly profiles |
| VMT | Region; county; region freeway and non-freeway, with HPMS reconciliation factors. Local roads are excluded where HPMS has no local target. | County × roadway class; vehicle class | Super district × facility type targets |
| Screenlines | All screenlines, total and each one | By vehicle class | By period |
| Speeds and travel time | Region by period and facility class | Corridor travel-time comparisons | Google API origin-destination samples (check terms) |
| Household model and auto ownership | Region and county distributions | PUMA; large district | Small district, city, TAZ |
| Trip generation and distribution | Trips per household by purpose (region); trips per household, all purposes (county); average trip length by purpose; trip-length curves | County productions and attractions; intrazonal share; district flows | District-to-district matrices; home-based work by income × autos |
| Mode choice | Region mode share by purpose; trip length by mode | Mode share by county and period; by vehicle ownership | District-level mode share |
| Transit | Boardings by mode (commuter rail, light rail, BRT, bus); linked trips; access mode shares | Boardings by route group and period; commuter-rail and light-rail station boardings; park-and-ride lot use | Route and stop level; stop-to-stop flows |
| Commercial vehicles | Region by class | By purpose | LOCUS-based tables (licensed) |
| Model convergence | Feedback loop, final iteration: share of trip-table cells and of links converged (daily); final assignment relative gap by period, and whether it stopped short of its target (emissions use period volumes and speeds) | Feedback links converged by period; per-iteration detail | Per-link convergence |
| Calibration history | Final run, plus summary of rounds (target, change, result) | Calibration site as a labeled archive | Abandoned or hidden runs, run configs |
| Observed data | Aggregates only | Aggregated survey tables meeting [3.2](#s3-2) rule 3 | Aggregates below the minimum group size; record-level data is Level 4 and stays in the restricted package |

## 3.3 Continuous count stations {#s3-3}

Continuous count stations (CCS) are UDOT's permanent recorders of volume, classification, and speed. They are the strongest observed data in calibration and the most often asked about. This section applies the rules above to them.

### What to publish, link, or request

| Detail | Recommendation | Why |
|---|---|---|
| Station ID and location | **Link** to UDOT's station layer; **publish** our crosswalk (station ID to model segment/link) | UDOT owns the station records; the crosswalk is our work. |
| Source counts and period | **Publish** a table: source, years, days included, day type, seasonal adjustment, vehicle classes. **Link** to UDOT for raw hourly data. | Readers must know what "observed" means. |
| Exclusions | **Publish** the exclusion list with reasons (equipment gaps, construction, short count, off-network). | Hidden exclusions look like cherry-picking. |
| Station-to-segment matching | **Publish** the rule and the crosswalk. | Reproducible and checkable. |
| Observed vs. modeled by station | **Publish** for the base year, using the fields below. | Core evidence. |
| Station-level error | **Publish** percent and absolute difference by station, grouped per [3.2](#s3-2). Flag outliers with notes. | Aggregates alone hide local misfit. |
| Raw hourly or 5-minute data | **Link** to UDOT. Derived hourly profiles are Level 3. | Not ours to republish. |
| Counts from cities or consultants | **On request**, with the owner's permission. | Rights unknown. |

### Station table fields

`station_id`, `route`, `direction`, `location_description`, `lat`, `lon`, `model_segment_id`, `match_method`, `match_distance_m`, `count_year`, `count_basis`, `observed_volume`, `modeled_volume`, `diff`, `pct_diff`, `volume_band`, `facility_group`, `area_type`, `county`, `used_in_calibration` (Y/N), `used_in_validation` (Y/N), `excluded` (Y/N), `exclusion_reason`, `notes`.

### Keep in mind

- Stations are not random. They sit on state routes and major roads, mostly in urban areas. Say so wherever station results are summarized.
- State the count period, day type, and any conversion between AADT and average weekday, and note any station that uses a different year.
- Publish the station-matching rule and exclusion list used for the release.

## 3.4 The calibration site {#s3-4}

A public calibration site, with its per-run reports, shows the process, and that openness supports trust. It holds Level 2 and Level 3 detail and meets these conditions:

1. **No record-level or licensed data.** Load survey records and licensed data from a secure share; commit only aggregates that meet the minimum group sizes, or extracts stripped to the fields the reports use (zone, district, county; never coordinates or addresses).
2. **No record-level views.** Anything sent to the browser is aggregated first (e.g. access distance in bins, not one row per respondent).
3. **Working-material disclaimer on every page** ([1.5](sharing.md#s1-5)).
4. **Standard groupings available,** including volume bands ([3.2](#s3-2) rule 4) and a `used_in_calibration` flag on stations and screenlines.
5. **Same groupings as the Validation Report.** The adopted run's Level 1 and Level 2 views become the Validation Report ([3.5](#s3-5)), so the working site and the official report match.

## 3.5 What moves from calibration into the Validation Report {#s3-5}

The calibration site is the lab notebook; the Validation Report is the published result. Only results that describe the **released model** move across.

### Gate

A result moves into the Validation Report only when all of these hold:

1. It comes from the **adopted run** for a tagged release (e.g. `v10.0.0`), not an intermediate calibration run. The report is labeled by release version; the calibration run ID appears once, as provenance.
2. Its grouping is on the Level 1 or Level 2 list ([3.2](#s3-2)) and every reported group meets the minimum size.
3. It carries a comparison label ([3.1](#s3-1)).
4. Its observed data source, year, and any exclusions are documented.
5. **The tagged release reproduces it.** The adopted run's calibrated values (parameters, constants, adjustment factors, network edits) are in the tagged release, and a run of the release itself, with no calibration overrides, gives the same results. Until that is shown, the report describes a calibration run, not the released model.

### Producing the report

1. **Generate it; don't assemble it by hand.** Build the report from the same data and comparison code as the calibration site, so the site and the report cannot disagree ([3.4](#s3-4) rule 5). Copying charts or code into a separate document lets them drift apart.
2. **Set targets and tolerances first.** Each check's target, tolerance, and the source of that tolerance (a published guideline, or local judgment where none exists) are recorded and committed before results are judged against them ([2.3](development.md#s2-3), rules 1 and 2). The version history of that record is the log of any later change.
3. **Record misfits where they are found.** An explanation for a check outside tolerance is recorded with the check during calibration, not written afterward. The Known misfits section ([3.2](#s3-2) rule 6) is drawn from that record. A gap still under investigation is reported as such.
4. **Publish a fixed snapshot per version.** The released report is a static copy, labeled with the release version, stored with the documentation set ([4.2](release.md#s4-2)). The calibration site keeps changing as runs are added; the released report does not. Corrections are published as errata or in a new version, never by editing the released copy ([4.5](release.md#s4-5)).

### Contents of the Validation Report

| Report section | Content | Level |
|---|---|---|
| 1. Summary | One page: what was compared, headline fit at region and functional-class level, targets met or missed, main limitations | Level 1 |
| 2. Data and method | Observed sources and years, day type, exclusions, matching rules, which data were used in calibration vs. held out, metrics and targets used; link to the parameter register ([2.2](development.md#s2-2)) | — |
| 3. Calibration summary | Table of calibration rounds grouped by stage: target, change made, result. Final constants and every adjustment factor ([2.3](development.md#s2-3), rule 4). Not one page per run. | Summary of calibration log |
| 4. Calibration checks by model stage | Household model, trip generation, distribution, mode choice, transit, assignment: Level 1 charts in the body, Level 2 tables in an appendix or interactive view | Levels 1 and 2 |
| 5. Independent validation | Results against data not used in calibration (other count years, held-out stations, speeds, route ridership, backcast). If none exist, say so. | Levels 1 and 2 |
| 6. Known misfits | Outlier list with one-line reasons ([3.2](#s3-2) rule 6) | Level 2 |
| 7. Sensitivity tests | Results of the standard test set ([3.6](#s3-6)) | Level 1 |
| 8. Air quality conformity | Each 40 CFR 93.122(b) travel model requirement, where the report shows it is met, and forecast reasonableness ([3.8](#s3-8)) | Level 1 |
| 9. Review | Peer and partner review findings and responses ([3.7](#s3-7)) | — |
| 10. Appropriate use | Model-use notes ([1.3](sharing.md#s1-3)) | — |
| Appendix | Station table, screenline table, data dictionary for the tables | Level 2 |

### What stays on the calibration site only

- Intermediate and abandoned runs, run-to-run comparisons, and the run selector.
- Tuning views (parallel-corridor calibration, single-station hourly profiles, county-by-class-by-period combinations).
- Level 3 detail generally, and anything that fails the minimum group size.
- Debug output and working notes.

### Before release

Until a release is tagged, any public validation page is a **draft**: it names the calibration run it shows and carries the draft disclaimer.

## 3.6 Sensitivity and reasonableness testing {#s3-6}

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
4. **Reasonableness checks** without observed data (e.g. trip rates per person, average speeds, vehicle occupancy) are compared with peer regions and national sources and labeled as reasonableness checks ([3.1](#s3-1)).

## 3.7 Peer and partner review {#s3-7}

1. **Major releases** (a new model generation, or re-estimation of a major component) are reviewed before release by outside experts, such as through the FHWA TMIP peer review program or an equivalent panel. The panel's findings and the responses are published.
2. **Model Users Group review:** a draft Validation Report and change-impact report ([4.3](release.md#s4-3)) go to Model Users Group members for comment before release.
3. **Partner consistency:** regional totals and shared corridors are compared with UDOT's statewide model and neighboring regional models; differences are explained.

## 3.8 Air quality conformity {#s3-8}

Regional emissions analysis for transportation conformity uses the model's VMT and speeds, and 40 CFR 93.122(b) sets requirements for the travel model behind it. They bind serious-or-worse ozone and serious carbon monoxide areas; 93.122(d) also holds an area to them when its MPO has used network models before, as WFRC has. The Validation Report shows that each one is met, so the interagency consultation on conformity can rely on it.

| Requirement (40 CFR 93.122) | Shown by |
|---|---|
| (b)(1)(i) Validated against counts, peak and off-peak, for a base year no more than 10 years before the conformity determination | Count-station checks daily and by period, peak and off-peak ([3.2](#s3-2)); the base year, stated with the latest determination it supports |
| (b)(1)(i) Forecasts reasonable against historical trends, and documented | Forecast reasonableness, below |
| (b)(1)(ii)–(iii) Land use, population, and employment assumptions | The land use model's documentation, referenced, not repeated |
| (b)(1)(iv) Capacity-sensitive assignment; peak and off-peak volumes and speeds from the final assignment | Model design ([3.5](#s3-5) section 2); final assignment relative gap by period ([3.2](#s3-2)); speed checks by period |
| (b)(1)(v) Distribution times agree with final assignment times | Feedback loop convergence at the final iteration ([3.2](#s3-2)) |
| (b)(1)(vi) Sensitive to time, cost, and other factors | Sensitivity tests ([3.6](#s3-6)) |
| (b)(2) Speeds sensitive to segment volume | Model design; speed checks |
| (b)(3) HPMS VMT is the primary measure; base-year reconciliation | VMT against HPMS by county and freeway / non-freeway, and the reconciliation factors (HPMS ÷ model) for conformity analysts to apply to forecasts |

Rules:

1. **Track the requirements during calibration.** The calibration site lists each requirement with its status (met, partly, not yet, or outside the model) and the checks that show it, so gaps are found before the report is built.
2. **Run a forecast with the release.** The release's tagged model is run for the plan's forecast year with that scenario's land use and network. Compare base and forecast growth in VMT, VHT, trips, population, and employment; place forecast VMT on the historical HPMS VMT series; and compare speeds, congestion, mode shares, and trip lengths between years, explaining the direction of change. Label these results as forecasts ([3.1](#s3-1)).
3. **Publish the reconciliation factors** for the adopted run, with the roadway groups and the AADT basis they use, so the conformity analysis applies the same factors the report shows.
4. **Confirm the area's status.** State the region's current nonattainment and maintenance classifications, as confirmed with the state air agency, and which requirements bind as a result.
