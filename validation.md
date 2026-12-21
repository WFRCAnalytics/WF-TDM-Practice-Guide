---
title: "3. Validation"
---

{{< include _banner.md >}}

How to label calibration and validation results, how much detail to publish, how to group it, and how the model's response to change is tested. This is the spec for the public calibration and validation site, the calibration page frozen for each release, and the official Validation Report.

This part covers publishing calibration results as well as validation. How to calibrate (the plan, targets, adjustments, and log) is in [2.3](development.md#s2-3).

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
4. Never describe calibration fit as *independent* validation. Comparisons with data used in calibration belong in the Validation Report, labeled as calibration checks: FHWA (2010, 1.4) accepts them where no other data exist, but calls them less sound than a comparison with independent data.
5. **Say whether the observed data were counted or estimated.** Counts from permanent recorders (CCS) are measured; many HPMS segment volumes, and most HPMS truck volumes, are estimated or factored from short counts. Where the two disagree, give more weight to the counts, and say which a target rests on. Note what a source does not cover: HPMS truck volumes cover state roads only, so truck comparisons leave local-agency roads out on the model side too.
6. **Check the model against at least one year other than the base year,** with that year's inputs and counts or boardings (a backcast, or a more recent year). FHWA (2010, 1.5.1) calls this good validation practice, because matching one year does not show that the model holds over time. It is expected for each major release; if it is not done, the Validation Report says why.

## 3.2 How much detail, and how to group it {#s3-2}

### Rules

1. **Fix the groupings in advance and keep them across releases.** Choose them before results are known and publish the list. Stable groupings make misfit read as honest; changing them reads as selection. Any change needs a version note. How the observed data are classified is part of the grouping: when a target's classes come from another source (e.g. HPMS functional class), map them to the model's classes explicitly and publish the map. **Freeway** means the Interstates plus the other limited-access highways the model codes as freeways (in v10: SR-201 west of I-15, Legacy Parkway, and US-89 from Farmington to I-84), on both sides of the comparison.
2. **Match openness to the scale the model claims.** The model claims reliability at regional, county, and major-corridor scales. Those are the primary results. Finer groupings are supporting evidence, not claims.
3. **Set a minimum size per group.** Report a group statistic (percent difference, %RMSE) only when the group has enough observations. Suggested minimums: 10 count stations, 5 screenline crossings, 50 unweighted survey records, 3 transit routes. Below that, show the individual points with no summary statistic, or merge the group into its parent. *These are suggestions, not FHWA thresholds; check against the FHWA manual before citing.*
4. **Show error against volume.** Percent error on low-volume roads is high by nature. Group by volume band (e.g. under 5k, 5k to 10k, 10k to 25k, 25k to 50k, over 50k) and show a scatter or %RMSE by band, so local misfit is seen at its scale.
5. **Single breakdowns are Level 2; combined breakdowns are Level 3.** County alone or functional class alone: Level 2. County × class × period × vehicle class: Level 3 working material, unless every cell meets rule 3.
6. **Explain outliers; don't hide them.** List any station, screenline, or route that misses widely, with a one-line reason: count problem, network coding, known model limit, or unexplained. "Unexplained" is acceptable.
7. **State a target for each Level 1 metric** before results are known (e.g. %RMSE by volume band, regional VMT within a stated percent), and report whether it was met.
8. **Allow for the observed data's sampling error.** A model value can't be judged more finely than the survey value it's compared with. Where a target comes from a sample survey, add the survey's 90% sampling interval (1.645 standard errors) for that group to the tolerance, rounded up to 5 points, and set Watch a fixed step past it. Small groups then get wider limits by rule rather than by exception: in the 2024 on-board survey, express bus has 92 weekday records and a ±21% interval, against ±3% for local bus and light rail. Publish each group's standard error and how it was estimated with the tolerances. A survey target counts only trips the model can make: trips with an end outside the model area (e.g. express riders from Tooele County) are left out of the target and its interval.

### Levels by topic

Levels are the information levels of [1.2](sharing.md#s1-2): **Level 1**, primary, the main calibration targets; **Level 2**, supporting checks; **Level 3**, working detail. Record-level data (Level 4) is never a check; checks use its aggregates.

| Topic | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Highway volumes (count stations) | Region and functional class: count, percent difference, %RMSE; %RMSE by volume band; scatter | County; area type; period; vehicle class (one at a time); station table ([3.3](#s3-3)) with calibration flag | Combined breakdowns; hourly profiles; parallel-corridor tuning |
| Time of day | Regional share of daily volume by period | Period by facility class | Hourly profiles |
| VMT | Region; county | County × roadway class; vehicle class | Super district × facility type targets |
| Screenlines | None: screenlines are compared with HPMS volumes, many of them estimates, and VMT and count stations already test volumes at Level 1 | Major TDM screenlines (over 200,000 vehicles a day observed), total and each one; smaller screenlines; special-purpose cordons (e.g. university); by vehicle class | By period |
| Speeds and travel time | Region by period and facility class | County by period (county errors can cancel in the regional average); corridor travel-time comparisons | Google API origin-destination samples (check terms) |
| Household model and auto ownership | Region and county distributions | PUMA; large district | Small district, city, TAZ |
| Trip generation and distribution | Trips per household by purpose (region); trips per household, all purposes (county); average trip length by purpose; trip-length curves | County productions and attractions; intrazonal share; district flows | District-to-district matrices; home-based work by income × autos |
| Mode choice | Region mode share by purpose; trip length by mode | Mode share by county and period; by vehicle ownership | District-level mode share |
| Transit | Linked trips, all transit and by the trip's highest mode used; total boardings | Boardings by mode of the route boarded (commuter rail, light rail, BRT, bus); transfer ratio (boardings per linked trip) by highest mode used; access mode shares; boardings by route group and period; light-rail station boardings; park-and-ride lot use | Boardings by the trip's highest mode used (linked trips times the transfer ratio, which Levels 1 and 2 cover); commuter-rail station boardings (a breakdown of commuter-rail boardings, which Levels 1 and 2 cover); route and stop level; stop-to-stop flows |
| Commercial vehicles | Region by class | By purpose | LOCUS-based tables (licensed) |
| Calibration history | One-paragraph summary, linked to the release calibration page | Release calibration page ([3.4](#s3-4)): summary of rounds, final constants, adjustment factors | All other runs on the calibration and validation site, abandoned or hidden runs, run configs |
| Observed data | Aggregates only | Aggregated survey tables meeting [3.2](#s3-2) rule 3 | Aggregates below the minimum group size; record-level data is Level 4 and stays in the restricted package |

A Level 1 topic with no observed data yet stays Level 1 and is reported as not available, with what it would take to fill, rather than moved down.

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

## 3.4 The calibration and validation site {#s3-4}

A public calibration and validation site, with its run pages, shows the process, and that openness supports trust. Its title names both parts of its work, calibration and validation, and its menus keep them separate. The site is working material; the Validation Report is the official result. It holds Level 2 and Level 3 detail and meets these conditions:

1. **No record-level or licensed data.** Load survey records and licensed data from a secure share; commit only aggregates that meet the minimum group sizes, or extracts stripped to the fields the reports use (zone, district, county; never coordinates or addresses).
2. **No record-level views.** Anything sent to the browser is aggregated first (e.g. access distance in bins, not one row per respondent).
3. **Working-material disclaimer on every page** ([1.5](sharing.md#s1-5)), except the pages frozen for a release, which carry their own.
4. **Standard groupings available,** including volume bands ([3.2](#s3-2) rule 4) and a `used_in_calibration` flag on stations and screenlines.
5. **Same groupings as the Validation Report.** The adopted run's Level 1 and Level 2 views become the Validation Report ([3.5](#s3-5)), so the working site and the official report match.

### The release calibration page

The site keeps changing as runs are added, so it cannot answer "what was adjusted in v10.0?" later on. Each release therefore has one calibration page on the site, frozen when the release is tagged. It is official, and it replaces a separate calibration report.

| Part | Content |
|---|---|
| Identity | Release version, adopted run, base year, date frozen |
| Plan and targets | The calibration plan; each target and tolerance in force at release, with its source and version ([2.3](development.md#s2-3), rules 1 and 2) |
| Data used | Which stations, screenlines, and survey targets were used in calibration, and which were held out |
| Rounds | Table of calibration rounds grouped by stage: target, change made, result. Not one page per run. |
| Final values | Final constants, and every adjustment factor with its size and reason ([2.3](development.md#s2-3), rule 4); any estimated coefficient that was changed, and why |
| Sensitivity tests | Which test set was run on the adopted run, and any adjustment made because of a test: the test, the change, and the results before and after. The results themselves are in the Validation Report ([3.6](#s3-6)). |
| Links | The Validation Report, the parameter register ([2.2](development.md#s2-2)), and the full calibration log |

: {tbl-colwidths="[20,80]"}

Generate the page from the calibration log, target register, and parameter register, so it cannot disagree with them.

## 3.5 What moves from calibration into the Validation Report {#s3-5}

The calibration and validation site is the lab notebook; the Validation Report is the published result. Only results that describe the **released model** move across.

### How the release calibration page and the Validation Report fit together {#s3-5-fit}

They describe the same model and the same run, but answer different questions.

| | Release calibration page | Validation Report |
|---|---|---|
| **Question** | What was adjusted, and why? | How well does the released model perform, and what are its limits? |
| **Main readers** | Modelers, reviewers, staff starting the next calibration | Anyone using or relying on the model's results |
| **Holds** | Targets, data used, rounds, final constants, adjustment factors | Comparisons with observed data, misfits, sensitivity tests, forecast checks, review, appropriate use |
| **Does not hold** | Fit charts, or claims about accuracy | Rounds, constants, or lists of factors |
| **Where** | Calibration and validation site | Documentation set ([4.2](release.md#s4-2)), rendered from the snapshot on the calibration and validation site |

: {tbl-colwidths="[16,42,42]"}

1. **One snapshot, two documents.** Both come from the adopted run's frozen snapshot, with the same targets, tolerances, and versions. Freeze them together.
2. **Each fact has one home, and the other document links to it.** Adjustments are on the calibration page; results are in the Validation Report. FHWA (2010, chapter 11) recommends a standalone validation document, with adjustments covered in calibration documentation, because copies in two places are hard to keep consistent.
3. **The calibration page decides the labels.** Its list of data used determines which comparisons in the Validation Report are calibration checks and which are independent validation ([3.1](#s3-1)). Settle that list before the report is rendered.
4. **The Validation Report stands on its own for a general reader.** It summarizes calibration in one paragraph, names any adjustment large enough to affect how results should be used, and links to the calibration page for the rest.
5. **They are reviewed, approved, and published together** ([6.2](governance.md#s6-2)). A release does not go out with one and not the other.
6. **A correction to one is checked against the other.** If a constant, factor, or target was recorded wrongly, check whether any result or label in the report changes, and list the correction in the errata ([4.5](release.md#s4-5)).

### Gate

A result moves into the Validation Report only when all of these hold:

1. It comes from the **adopted run** for a tagged release (e.g. `v10.0.0`), not an intermediate calibration run. The report is labeled by release version; the calibration run ID appears once, as provenance.
2. Its grouping is on the Level 1 or Level 2 list ([3.2](#s3-2)) and every reported group meets the minimum size.
3. It carries a comparison label ([3.1](#s3-1)).
4. Its observed data source, year, and any exclusions are documented.
5. **The tagged release reproduces it.** The adopted run's calibrated values (parameters, constants, adjustment factors, network edits) are in the tagged release, and a run of the release itself, with no calibration overrides, gives the same results. Checking that the release carries the values is necessary but not enough: the test is the run. Score the release run with the same checks as the adopted run; every result should match to rounding, and any difference is explained or fixed before release. Until that is shown, the report describes a calibration run, not the released model.

### Producing the report

1. **Generate it; don't assemble it by hand.** Build the report from the same data and comparison code as the calibration and validation site, so the site and the report cannot disagree ([3.4](#s3-4) rule 5). Copying charts or code into a separate document lets them drift apart.
2. **Set targets and tolerances first.** Each check's target, tolerance, and the source of that tolerance (a published guideline, or local judgment where none exists) are recorded and committed before results are judged against them ([2.3](development.md#s2-3), rules 1 and 2). The version history of that record is the log of any later change.
3. **Record misfits where they are found.** An explanation for a check outside tolerance is recorded with the check during calibration, not written afterward. The Known misfits section ([3.2](#s3-2) rule 6) is drawn from that record. A gap still under investigation is reported as such.
4. **Publish a fixed snapshot per version.** At release, freeze the adopted run's results scored against the targets and tolerances in force on the release date, with the target versions, the tolerance file, and the source commits recorded beside them. The report is generated from that snapshot: the calibration and validation site shows it as the release's validation page, and the official Validation Report is a static copy rendered from it (HTML and PDF), labeled with the release version and stored with the documentation set ([4.2](release.md#s4-2)). Written parts (summary, misfit reasons, review responses) are kept with the snapshot, not typed into the copy. The calibration and validation site keeps changing as runs are added and targets change; the snapshot and the report do not. Corrections are published as errata or in a new version, never by editing the released copy ([4.5](release.md#s4-5)).
5. **Releases made before this practice** get a retroactive snapshot, labeled as such, that states what it could not meet: tolerances set after results were known, targets reconstructed from history, or a report kept only as it was published. Reconstructing from records is fine; presenting it as if set in advance is not.

### Contents of the Validation Report

| Report section | Content | Level |
|---|---|---|
| 1. Summary | One page: what was compared, overall fit at region and functional-class level, targets met or missed, sensitivity tests rated Good, Watch, and Off, main limitations | Level 1 |
| 2. Data and method | Observed sources and years, day type, exclusions, matching rules, which data were used in calibration vs. held out, metrics and targets used; link to the parameter register ([2.2](development.md#s2-2)) | — |
| 3. Calibration in brief | One paragraph: what was calibrated, to what data, and any adjustment large enough to affect how results should be used. Link to the release calibration page ([3.4](#s3-4)) for rounds, constants, and factors. | Level 1 |
| 4. Calibration checks by model stage | Household model, trip generation, distribution, mode choice, transit, assignment: Level 1 charts first, then Level 2 tables. Every stage is listed; one with no comparison is reported as "not validated." | Levels 1 and 2 |
| 5. Independent validation | Results against data not used in calibration (held-out stations, speeds, route ridership), and the check against another year ([3.1](#s3-1) rule 6). If none exist, say so. | Levels 1 and 2 |
| 6. Reviewed without scoring | What was reviewed but not scored, each with what it shows: diagnostics with no observed counterpart (convergence, toll stability), outputs with none (e.g. commercial vehicle trips, emissions model inputs), reasonableness checks ([3.1](#s3-1)), and comparisons shown against observed data without a check of their own. These show the model is consistent and behaves sensibly, not that it matches observed travel. Adjustments and tuning views stay on the calibration and validation site (below). | — |
| 7. Known misfits | Outlier list with one-line reasons ([3.2](#s3-2) rule 6) | Level 2 |
| 8. Sensitivity tests and forecast reasonableness | Results of the standard test set and the forecast-year checks, each against its stated range ([3.6](#s3-6)); tests that the model was adjusted to pass are flagged | Level 1 |
| 9. Review | Peer and partner review findings and responses ([3.7](#s3-7)) | — |
| 10. Appropriate use and limits | Model-use notes ([1.3](sharing.md#s1-3)); the range of key input values the model was developed on (e.g. parking cost, fares, operating cost, density), so users can tell when a scenario goes beyond it | — |
| 11. Next steps | Components to improve next, data needed, and planned work | — |
| Supporting tables | Station table, screenline table, data dictionary for the tables | Level 2 |

### What stays on the calibration and validation site only

- Rounds, final constants, and adjustment factors, on the release calibration page.
- Intermediate and abandoned runs, run-to-run comparisons, and the run selector.
- Tuning views (parallel-corridor calibration, single-station hourly profiles, county-by-class-by-period combinations).
- Level 3 detail generally, and anything that fails the minimum group size.
- Debug output and working notes.

### Before release

Until a release is tagged, any public validation page or release calibration page is a **draft**: it names the calibration run it shows and carries the draft disclaimer.

## 3.6 Sensitivity and reasonableness testing {#s3-6}

Matching the base year does not show that the model responds correctly to change, and forecasting depends on that response. Each release runs a standard set of sensitivity tests on its adopted run, checks a forecast year for reasonableness, and publishes both. Together they answer two conformity requirements in 40 CFR 93.122(b): that the model is reasonably sensitive to time, cost, and other factors affecting travel choices ((b)(1)(vi)), and that forecasts are analyzed for reasonableness against historical trends and documented ((b)(1)(i)).

### Sensitivity tests

Each test changes one input from the adopted run and compares the result with that run. An elasticity is the percent change in the response divided by the percent change in the input.

| Test | Change | Expected response | Expected range | Source |
|---|---|---|---|---|
| Auto operating cost | +25% and −25% | Regional VMT falls with higher cost and rises with lower; transit and walk shares rise with higher cost | VMT elasticity −0.1 to −0.3 | Fuel price elasticities of vehicle travel are about −0.1 to −0.3 short run and about −0.3 or more long run (Litman 2012; Circella, Handy, and Boarnet 2014). A trip-based model holds auto ownership and land use fixed, so it should fall near the short-run end. **Range under review:** gas price ranges cited by RSG (2026) are lower, −0.03 to −0.10 short run and −0.13 to −0.30 long run, but gas is only part of operating cost, so the two are not directly comparable. |
| Transit service | Headways halved on a major corridor | Ridership on that corridor rises; regional mode shift is small | Corridor ridership elasticity to service frequency +0.3 to +0.6 | TCRP Report 95, chapter 9 (frequency elasticities average about +0.5) |
| Transit fare | +25% | Ridership falls; bus falls more than rail on the same fare (bus vs light rail, without trips on free passes such as Ed Pass); off-peak falls more than peak. Report commuter rail beside them, not rated: its fare rises with distance, so the same percent is more dollars | Ridership elasticity −0.2 to −0.5 | TCRP Report 95, chapter 12; the Simpson-Curtin rule of about −0.3. Bus riders are more fare-sensitive, which shows only when the fares compared rise by the same dollars. Bus and light rail were made the comparison after v10's first test (C99), where commuter rail, with fares up to 4 times the flat fare, fell the most |
| Highway capacity | Added lanes on a major corridor | Corridor volume rises; parallel routes lose volume; regional VMT rises a little | Regional VMT elasticity to lane-miles positive, at or below 0.3 | Observed short-run elasticities are 0.28 to 0.76, and long-run close to 1.0 (Volker 2025). A model with fixed land use and fixed trip generation captures only route, destination, and mode responses, so it should fall at or below the low end; report it beside the observed range. |
| Growth | +10% households and jobs in one district | Trips produced and attracted in the district, and VMT in and around it, rise roughly in proportion | Trips in the district +8% to +12% | WFRC judgment |
| Pricing | Managed-lane price +25% | Trips paying the toll fall; drive-alone trips fall and shared-ride trips rise; managed-lane volume falls and the parallel general-purpose lanes gain. Where toll-free carpools are most of the managed-lane volume, that volume can barely move, so paying trips carry the price response | Paying-trip elasticity 0 to −0.5; managed-lane volume elasticity 0 to −0.5; drive-alone and shared-ride trips by direction only | WFRC judgment. Observed elasticities on dynamically priced lanes are small, and can be positive where price signals congestion (Janson and Levinson 2014). The paying-trip range is the managed-lane volume range applied to the trips the price acts on. Paying, drive-alone, and shared-ride trips were added after v10's first test (C99), where managed-lane VMT moved −0.03% while paying trips fell 9.4%. |
| Telework | Work-at-home share up 5 percentage points | Home-based work trips fall; peak VMT falls more than off-peak; regional VMT falls less than work trips | Home-based work trips fall 4% to 6%; regional VMT falls less | WFRC judgment |
| Parking cost | +50% and −50% in a targeted area, such as downtown, in zones that already charge for parking | With higher cost, auto trips to the area fall, and transit, walk, and shared-ride shares to it rise; the reverse with lower cost; little change elsewhere | Elasticity of vehicle trips to the priced zones: −0.1 to −0.3 for all trips, −0.1 to −0.5 for work trips | Test from RSG 2026. All trips: literature review range (Litman 2022, as cited in FHWA 2023). Work trips: −0.13 to −0.26 for driving alone, from California survey data (Khordagui 2019), and −0.45 downtown, from a San Francisco model (SFCTA 2016), both as cited in FHWA 2023. Elasticities of parked cars are higher, −0.52 for commute trips and −0.32 for other trips (Lehner and Peer 2019, as cited in Volker 2025b), but some drivers park elsewhere, so vehicle trips should respond less. The evidence is mostly from places that already charged for parking, so zones with free parking are left out. |
| Densification | +25% households and jobs in one city, with the same number removed evenly across the rest of the region | Transit and walk shares in the city rise; VMT per person there falls; regional totals of households and jobs do not change | Elasticity of VMT per resident of the city to density −0.04 to −0.22 (a fall of about 1% to 5.5%); transit and walk shares by direction only | Test from RSG 2026. Low end: Ewing and Cervero 2010, as cited in Boarnet and Handy 2014. High end: Stevens 2017, as cited in Nelson. Both are for residential density; this test also adds jobs. |
| Critical link removal | One or more critical links removed, such as a freeway segment or bridge, where parallel routes exist | Traffic moves to parallel routes; delay rises near the removed link; effects fade with distance | Total volume across the screenline containing the link falls 0% to 10% | Test from RSG 2026; range WFRC judgment. Trips across the Mississippi River fell 6.3% after the 2007 I-35W bridge collapse in Minneapolis (Zhu et al. 2009, as cited in Zhu and Levinson 2010). This is one event, so the range is less certain than the others. |

Rules:

1. **State the expected direction and range before running.** Ranges come from literature, peer models, or past versions; cite the source. "WFRC judgment" is a source, and says the range is ours.
2. **Rate each result on the scorecard's scale:** **Good** inside the expected range, **Watch** right direction but outside the range, **Off** wrong direction.
3. **Report the result against the expectation,** including tests that fall outside the range, with an explanation.
4. **Keep the test set stable across releases** so responses can be compared between versions.
5. **Reasonableness checks** without observed data (e.g. trip rates per person, average speeds, vehicle occupancy) are compared with peer regions and national sources and labeled as reasonableness checks ([3.1](#s3-1)).
6. **Change one input at a time,** against the same baseline run, so the response can be traced to its cause. Densification is one change: households and jobs move together.
7. **Report at the geography the change affects,** such as the corridor, district, or city, as well as region-wide. A real local response can disappear in a regional total.
8. **Check small or erratic results before explaining them.** If changes appear far from the input that changed, check convergence first, and run more feedback or assignment iterations if needed. If the response is too small to read, repeat the test with a larger change (e.g. 50% instead of 25%), and report both.
9. **Expect a weaker response near the model's edges,** where external trips, which respond less, are a larger share of travel. Place corridor and district tests away from the boundary.
10. **Do not trade sensitivity for a closer calibration fit.** A slightly looser match to base-year targets is acceptable when the closer match would come from weakening the model's response to time, cost, or land use ([2.3](development.md#s2-3)).

11. **Flag a test the model was adjusted to pass.** Once a parameter is changed because of a test result, passing that test shows fit, not an independent check, just as with observed data ([3.1](#s3-1)). Record the adjustment on the release calibration page ([3.4](#s3-4)) and flag the test in the Validation Report.

The parking cost, densification, and link removal tests, and rules 6 to 10, draw on RSG's advice to WFRC (RSG 2026).

### One set of results, three uses

Sensitivity tests are part of validation (FHWA 2010, 1.4). Calibration and conformity use the same results; they do not keep their own.

| Use | Question | What it shows |
|---|---|---|
| **Validation** (holds the results) | Does the model respond sensibly to change? | Every test with its range, rating, and explanation |
| **Calibration** | Is this run ready to adopt, or does calibration need to go back? | Whether the set has been run on the candidate run, and any adjustment made because of a test |
| **Conformity** | Is there evidence that the model is sensitive to time, cost, and other factors (40 CFR 93.122(b)(1)(vi))? | One line and a link to the results |

: {tbl-colwidths="[22,42,36]"}

- **In calibration, the tests are a gate, not a target.** Run the set on a candidate run near the end of calibration, not every round. Before the run is adopted, fix or explain every result rated Off. If the model changes after the tests, rerun the ones the change could affect. The released model's results come from the adopted run.
- **Keep these ratings apart from the scorecard's.** On the scorecard, Good means close to observed data. Here it means inside an expected range. Show the two separately, and do not combine them into one count.
- **Forecast reasonableness checks work the same way:** validation holds the results, and conformity links to them ((b)(1)(i)).

### Forecast reasonableness

Each release runs its adopted run for at least one forecast year and compares it with the base year. The goal is not a close match, but differences and trends that are reasonable and explained (FHWA 2010, 9.1.7). Forecast years use the plan's networks and the adopted socioeconomic forecast; until the plan scenarios are set up, the Needs networks stand in.

| Check | Compared with | Reasonable range | Source |
|---|---|---|---|
| Regional VMT growth per year | HPMS VMT trend for the region, about 2000 to the base year | Within 1 percentage point a year of the historical rate, unless plan policies explain the difference | WFRC judgment |
| VMT per person | Base-year model | Within ±10% of the base year; a small rise is plausible in a congested region (longer, more circuitous travel) | FHWA 2010, 9.1.7; range WFRC judgment |
| VMT per person and per household, level | National ranges for large urban areas | 17 to 24 miles a day per person; 40 to 60 miles a day per household | FHWA 2010, 9.1.5 |
| VMT growth against household and job growth | Base-year model | VMT grows roughly with households and jobs; a gap over 10 percentage points needs an explanation | WFRC judgment |
| Trips per person | Base-year model | Within ±5%; a small rise is plausible | FHWA 2010, 5.1.7 (trips per person have risen over time, at a decreasing rate); range WFRC judgment |
| Trip purpose shares | Base-year model | Each within ±3 percentage points; non-home-based share stable or rising | FHWA 2010, 5.1.7; range WFRC judgment |
| Average trip length by purpose | Base-year model | Within ±10%, with changes explained by where growth occurs | WFRC judgment |
| Congested speeds by facility class | Base-year model | Fall with growth unless capacity is added; vehicle hours of delay grow faster than VMT | FHWA 2010, 9.1.7 |
| Mode shares | Base-year model | Shifts explained by network, service, or pricing changes in the plan | WFRC judgment |
| Transit boardings per linked trip, and passenger miles per linked trip | Base-year model | About constant, unless the transit network changes in ways that affect them (e.g. new rail lines) | FHWA 2010, 9.2.7 |
| Screenline and corridor volumes | Base-year model | Rise with growth, except where base-year congestion or new capacity elsewhere limits them | FHWA 2010, 9.1.7 |

Rules:

1. **Compare with the base-year model, not with observed data.** These are reasonableness checks, labeled "Forecast" or "Reasonableness check" ([3.1](#s3-1)), never validation.
2. **Explain every result outside its range** in one line: an input forecast, a plan project or policy, or a model limit. "Unexplained" is acceptable, but must be stated.
3. **Show the historical comparison alongside the forecast:** regional VMT, population, households, and jobs over the HPMS trend years and the forecast years, on one chart.

### Sources

Sources marked "as cited in" were read in the citing report, not the original.

- Boarnet, M. G., and S. Handy (2014). *Impacts of Residential Density on Passenger Vehicle Use and Greenhouse Gas Emissions: Technical Background Document.* California Air Resources Board.
- Circella, G., S. Handy, and M. G. Boarnet (2014). *Impacts of Gas Price on Passenger Vehicle Use and Greenhouse Gas Emissions: Technical Background Document.* California Air Resources Board.
- FHWA (2010). *Travel Model Validation and Reasonableness Checking Manual,* second edition. Travel Model Improvement Program.
- FHWA (2023). *An Assessment of the Expected Impacts of City-Level Parking Cash-Out and Commuter Benefits Ordinances,* chapter 2. [FHWA-HOP-23-023](https://ops.fhwa.dot.gov/publications/fhwahop23023/ch2.htm).
- Janson, M., and D. Levinson (2014). "HOT or not: Driver elasticity to price on the MnPASS HOT lanes." *Research in Transportation Economics* 44: 21–32.
- Litman, T. (2012). *Changing Vehicle Travel Price Sensitivities: The Rebounding Rebound Effect.* Victoria Transport Policy Institute.
- Nelson, A. C. (undated). [*Compact Development Reduces VMT: Evidence and Application for Planners.*](https://ppms.trec.pdx.edu/media/project_files/Nelson_-_Compact_Development_Reduces_VMT.pdf)
- RSG (2026). *Model Sensitivity Testing.* Memorandum to the WFRC modeling team, March 20, 2026. Unpublished.
- TCRP Report 95 (2004). *Traveler Response to Transportation System Changes,* chapter 9 (Transit Scheduling and Frequency) and chapter 12 (Transit Pricing and Fares). Transportation Research Board.
- Volker, J. M. B. (2025). *Roadway Capacity and Induced Travel: Policy Brief.* California Air Resources Board.
- Volker, J. (2025b). [*Parking Pricing: Policy Brief.*](https://ww2.arb.ca.gov/sites/default/files/2025-09/Parking%20Pricing%20-%202025%20Policy%20Brief.pdf) California Air Resources Board.
- Zhu, S., and D. Levinson (2010). [*Travels Impacts of Bridge Closures 1: Lafayette Bridge.*](https://conservancy.umn.edu/server/api/core/bitstreams/5df79741-dc7e-4ad6-83c8-eb5e02d04421/content) University of Minnesota.

## 3.7 Peer and partner review {#s3-7}

1. **Major releases** (a new model generation, or re-estimation of a major component) are reviewed before release by outside experts, such as through the FHWA TMIP peer review program or an equivalent panel. The panel's findings and the responses are published.
2. **Model Users Group review:** a draft Validation Report and change-impact report ([4.3](release.md#s4-3)) go to Model Users Group members for comment before release.
3. **Partner consistency:** regional totals and shared corridors are compared with UDOT's statewide model and neighboring regional models; differences are explained.
