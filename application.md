---
title: "5. Application"
---

{{< include _banner.md >}}

How the model is used for plans, projects, and studies, by staff and by others.

## 5.1 Application standards {#s5-1}

1. **Start from the official release and an official scenario.** Record the version and scenario in the forecast memo.
2. **Coding projects:** add or change network links using the master network conventions ([2.1](development.md#s2-1)). List every network change.
3. **Model changes by users** (scripts, parameters, inputs beyond project coding) are disclosed in a list of changes that travels with every result ([1.4](sharing.md#s1-4) "Modified by user").
4. **Subarea refinement:** zone splits and added network detail are documented, and base-year results in the subarea are checked against local counts.
5. **Post-processing:** project-level volumes are adjusted with observed counts using a documented method (e.g. the difference or ratio methods in NCHRP Report 765). Report both raw model volumes and adjusted volumes.
6. **Consult staff before** environmental documents, FTA Capital Investment Grant forecasts, and projects under dispute.

## 5.2 Forecast documentation {#s5-2}

Every forecast used in a plan, project, or study has a forecast memo:

| Section | Content |
|---|---|
| Purpose | Decision the forecast supports |
| Model | Version, scenario, run record ([2.5](development.md#s2-5)), status |
| Changes | Project coding, subarea refinement, other modifications |
| Base-year check | Model vs. counts in the study area |
| Post-processing | Method and adjustments |
| Results | Raw and adjusted, with units and day type |
| Uncertainty | Sensitivity tests or alternative scenarios; known limits |
| Reviewer | Who checked it |

## 5.3 Run status and third-party runs {#s5-3}

- **Every run has a status:** Official, Draft, Sensitivity test, or Third-party ([1.4](sharing.md#s1-4)).
- **Only approved runs from tagged releases are "official."**
- **Third-party runs** may not be called official or use WFRC/MAG branding without approval, and carry the third-party disclaimer.
- **Registry.** Keep a list of known derivative and third-party runs.

## 5.4 Forecast archive and look-back {#s5-4}

The only direct evidence of forecast accuracy is comparing past forecasts with what happened.

1. **Archive each official forecast** (plan scenarios and project forecasts) with its forecast memo, run record, and key outputs.
2. **Look back** when the forecast year passes, or when a project has been open for a stated period: compare forecast with observed volumes and ridership, and with the inputs that actually occurred (growth, projects built, prices).
3. **Separate input error from model error** where possible: rerun the old model with actual inputs.
4. **Publish look-back summaries** and use them to set the uncertainty ranges in [1.3](sharing.md#s1-3). NCHRP Report 934 describes a method and archive format.
