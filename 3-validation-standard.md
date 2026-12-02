---
title: "Validation Sharing Standard"
subtitle: "WF-TDM sharing guidance, draft for review"
---

> **DRAFT for review**, 2026-12-02. Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Sharing-Policy/issues).

How to label calibration and validation results, how much detail to publish, and how to group it. This is the spec for both the official Validation Report and the public calibration site. Sections 1 and 2 can go in the model README; sections 3 and 4 are working guidance for staff.

More detail always shows more misfit: any model looks good in aggregate and poor on single links. The goal is not less detail but **detail people read correctly**. Readers lose trust when:

- groupings change between releases,
- a bold percentage rests on a handful of observations,
- error on low-volume roads is shown without its scale, or
- calibration fit is presented as accuracy.

The rules below address each of these.

---

## 1. Label every comparison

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

---

## 2. How much detail, and how to group it

### Rules

1. **Fix the groupings in advance and keep them across releases.** Choose them before results are known and publish the list. Stable groupings make misfit read as honest; changing them reads as selection. Any change needs a version note.
2. **Match openness to the scale the model claims.** The model claims reliability at regional, county, and major-corridor scales. Those are the headline results. Finer groupings are supporting evidence, not claims.
3. **Set a minimum size per group.** Report a group statistic (percent difference, %RMSE) only when the group has enough observations. Suggested minimums: 10 count stations, 5 screenline crossings, 50 unweighted survey records, 3 transit routes. Below that, show the individual points with no summary statistic, or merge the group into its parent. *These are suggestions, not FHWA thresholds; check against the FHWA manual before citing.*
4. **Show error against volume.** Percent error on low-volume roads is high by nature. Group by volume band (e.g. under 5k, 5k to 10k, 10k to 25k, 25k to 50k, over 50k) and show a scatter or %RMSE by band, so local misfit is seen at its scale.
5. **Single breakdowns are open; combined breakdowns are on request.** County alone or functional class alone: open. County × class × period × vehicle class: on request or internal, unless every cell meets rule 3.
6. **Explain outliers; don't hide them.** List any station, screenline, or route that misses widely, with a one-line reason: count problem, network coding, known model limit, or unexplained. "Unexplained" is acceptable.

### Tiers

**Tier 1** is the headline, open, in the Validation Report. **Tier 2** is open supporting detail, interactive or in an appendix. **Tier 3** is on request or internal.

| Topic | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Highway volumes (count stations) | Region and functional class: count, percent difference, %RMSE; %RMSE by volume band; scatter | County; area type; period; vehicle class (one at a time); station table (section 3) with calibration flag | Combined breakdowns; hourly profiles; parallel-corridor tuning |
| VMT | Region; county | County × roadway class; vehicle class | Super district × facility type targets |
| Screenlines | All screenlines, total and each one | By vehicle class | By period |
| Speeds and travel time | Region by period and facility class | Corridor travel-time comparisons | Google API origin-destination samples (check terms) |
| Household model and auto ownership | Region and county distributions | PUMA; large district | Small district, city, TAZ |
| Trip generation and distribution | Trips per household by purpose; average trip length by purpose; trip-length curves | County productions and attractions; intrazonal share; district flows | District-to-district matrices; home-based work by income × autos |
| Mode choice and transit | Region mode share by purpose; boardings by mode (commuter rail, light rail, BRT, bus) | Boardings by access mode and period; commuter-rail station boardings | Route and stop level; stop-to-stop flows |
| Commercial vehicles | Region by class | By purpose | LOCUS-based tables (licensed) |
| Calibration history | Final run, plus summary of rounds (target, change, result) | Calibration site as a labeled archive | Abandoned or hidden runs, run configs |
| Observed data | Aggregates only | Aggregated survey tables meeting rule 3 | Record-level survey data: never in git; shared only under the owner's terms |

---

## 3. Continuous count stations

Continuous count stations (CCS) are UDOT's permanent recorders of volume, classification, and speed. They are the strongest observed data in calibration and the most often asked about. This section applies the rules above to them.

### What to publish, link, or request

| Detail | Recommendation | Why |
|---|---|---|
| Station ID and location | **Link** to UDOT's station layer; **publish** our crosswalk (station ID to model segment/link) | UDOT owns the station records; the crosswalk is our work. |
| Source counts and period | **Publish** a table: source, years, days included, day type, seasonal adjustment, vehicle classes. **Link** to UDOT for raw hourly data. | Readers must know what "observed" means. |
| Exclusions | **Publish** the exclusion list with reasons (equipment gaps, construction, short count, off-network). | Hidden exclusions look like cherry-picking. |
| Station-to-segment matching | **Publish** the rule and the crosswalk. | Reproducible and checkable. |
| Observed vs. modeled by station | **Publish** for the base year, using the fields below. | Core evidence. |
| Station-level error | **Publish** percent and absolute difference by station, grouped per section 2. Flag outliers with notes. | Aggregates alone hide local misfit. |
| Raw hourly or 5-minute data | **Link** to UDOT. Derived hourly profiles on request. | Not ours to republish. |
| Counts from cities or consultants | **On request**, with the owner's permission. | Rights unknown. |

### Station table fields

`station_id`, `route`, `direction`, `location_description`, `lat`, `lon`, `model_segment_id`, `match_method`, `match_distance_m`, `count_year`, `count_basis`, `observed_volume`, `modeled_volume`, `diff`, `pct_diff`, `volume_band`, `facility_group`, `area_type`, `county`, `used_in_calibration` (Y/N), `used_in_validation` (Y/N), `excluded` (Y/N), `exclusion_reason`, `notes`.

### Keep in mind

- Stations are not random. They sit on state routes and major roads, mostly in urban areas. Say so wherever station results are summarized.
- Calibration targets use a weekday window (2023, September 1 to November 15, Tuesday to Thursday; 10 stations use 2024). State the day type and any conversion between AADT and average weekday.
- Confirm the matching rule (nearest feature within 3 m, with manual overrides) and exclusion lists are current before publishing.

---

## 4. The calibration site

A public calibration site, with its per-run reports, shows the process, and that openness supports trust. It can include Tier 2 and some Tier 3 detail if it meets these conditions:

1. **No record-level or licensed data.** Load survey records and licensed data from a secure share; commit only aggregates that meet the minimum group sizes, or extracts stripped to the fields the reports use (zone, district, county; never coordinates or addresses).
2. **No record-level views.** Anything sent to the browser is aggregated first (e.g. access distance in bins, not one row per respondent).
3. **Working-material disclaimer on every page** ([policy, section 5](2-sharing-policy.md)).
4. **Standard groupings available,** including volume bands (rule 4) and a `used_in_calibration` flag on stations and screenlines.
5. **Same groupings as the Validation Report.** The adopted run's Tier 1 and Tier 2 views become the Validation Report (section 5), so the working site and the official report match.

---

## 5. What moves from calibration into the Validation Report

The calibration site is the lab notebook; the Validation Report is the published result. Only results that describe the **released model** move across.

### Gate

A result moves into the Validation Report only when all of these hold:

1. It comes from the **adopted run** for a tagged release (e.g. `v10.0.0`), not an intermediate calibration run. The report is labeled by release version; the calibration run ID appears once, as provenance.
2. Its grouping is on the Tier 1 or Tier 2 list (section 2) and every reported group meets the minimum size.
3. It carries a comparison label (section 1).
4. Its observed data source, year, and any exclusions are documented.

### Contents of the Validation Report

| Report section | Content | Source tier |
|---|---|---|
| 1. Summary | One page: what was compared, headline fit at region and functional-class level, main limitations | Tier 1 |
| 2. Data and method | Observed sources and years, day type, exclusions, matching rules, which data were used in calibration vs. held out, metrics used | — |
| 3. Calibration summary | Table of calibration rounds grouped by stage: target, change made, result. Final constants and adjustment factors. Not one page per run. | Summary of calibration log |
| 4. Calibration checks by model stage | Household model, trip generation, distribution, mode choice, assignment: Tier 1 charts in the body, Tier 2 tables in an appendix or interactive view | Tier 1, Tier 2 |
| 5. Independent validation | Results against data not used in calibration (other count years, held-out stations, speeds, route ridership). If none exist, say so. | Tier 1, Tier 2 |
| 6. Known misfits | Outlier list with one-line reasons (rule 6) | Tier 2 |
| 7. Sensitivity tests | Response to fuel cost, transit service, growth, and similar tests, with expected direction and size | Tier 1 |
| 8. Appropriate use | Model-use notes ([policy, section 3](2-sharing-policy.md)) | — |
| Appendix | Station table, screenline table, data dictionary for the tables | Tier 2 |

### What stays on the calibration site only

- Intermediate and abandoned runs, run-to-run comparisons, and the run selector.
- Tuning views (parallel-corridor calibration, single-station hourly profiles, county-by-class-by-period combinations).
- Tier 3 detail generally, and anything that fails the minimum group size.
- Debug output and working notes.

### Before release

Until a release is tagged, any public validation page is a **draft**: it names the calibration run it shows and carries the draft disclaimer.
