---
title: "WF-TDM Practice Guide"
subtitle: "Recommended practice for developing, validating, releasing, applying, and sharing the Wasatch Front Travel Demand Model"
date: 2026-12-02
---

{{< include _banner.md >}}

## About the Guide

### What the model is

The **Wasatch Front Travel Demand Model (WF-TDM)** is the regional travel model kept by the Wasatch Front Regional Council (WFRC) and the Mountainland Association of Governments (MAG). It estimates how many trips people and commercial vehicles make on the Wasatch Front, where they go, which mode they use, and which roads and transit lines they use. It does this for a base year and for future years.

Its results feed regional transportation plans, corridor studies, and project traffic forecasts. These help decide which roads and transit lines get built.

### What this guide is for

This guide is WFRC/MAG's recommended practice for the model through its whole life: preparing its inputs, setting its parameters, checking it, releasing it, using it, and sharing what it produces.

The guide has one aim. Anyone who sees a number from the model should be able to answer three questions:

1. **Where did it come from?** Which model version, which inputs, which run.
2. **How was it checked?** Against what observed data, and whether that data was also used to tune the model.
3. **How official is it?** An approved result, a draft, a test, or a run made by someone outside WFRC/MAG.

If every result can answer these questions, partners and the public can trust the model's results and use them correctly. The rest of the guide says how to make that happen.

### Who should read it

- **New staff and interns:** read this page and the [Glossary](glossary.md), then [About the model](sharing.md#s1-3) to learn what the model can and cannot support.
- **Analysts:** if you make charts, maps, reports, or forecasts from model results, read the parts on your tasks (see the table below).
- **Modelers:** if you build, calibrate, or release the model, follow parts 2 to 4.
- **Managers and partners:** read [Governance](governance.md) for who approves what and how data is protected.

### Key ideas

- **Open by default.** Documentation, evidence, and official releases are public. Only data that WFRC/MAG are not allowed to share is restricted ([1.1](sharing.md#s1-1)).
- **Label everything.** Every chart, map, and download says which model version and run it came from, whether it is official, and whether it shows observed, modeled, or forecast data ([1.4](sharing.md#s1-4)).
- **"Official" has one meaning:** an approved run from a tagged release. Drafts, tests, and outside runs are labeled as such ([5.3](application.md#s5-3)).
- **A good fit is not the same as accuracy.** If the model was tuned to match some counts, matching those counts shows fit, not accuracy. The guide keeps these results separate from tests against data the model was not tuned to ([3.1](validation.md#s3-1)).
- **Write it down.** Each parameter, calibration change, and run is recorded so it can be traced and repeated ([2.2](development.md#s2-2) to [2.5](development.md#s2-5)).
- **Show uncertainty.** Forecasts depend on assumptions about the future. Show a range, and compare past forecasts with what happened ([5.4](application.md#s5-4)).
- **Protect people and data owners.** Publish only aggregates. Never publish survey records or data that WFRC/MAG may not redistribute ([6.3](governance.md#s6-3), [6.4](governance.md#s6-4)).

### Three terms to know first

- **Estimation** sets the model's parameters by fitting them to data, mostly from household travel surveys.
- **Calibration** adjusts a few constants and factors so the base-year model matches observed counts and survey totals.
- **Validation** checks how well the model matches data it was *not* tuned to, and whether it responds sensibly when inputs change.

The [Glossary](glossary.md) defines these and other terms. Each term has one meaning throughout the guide.

## How the guide is organized

The parts follow the model from input data to use. Each stage produces material that someone will later need to read, check, or reuse.

| Stage | What it produces | Where |
|---|---|---|
| Input data | Socioeconomic (SE) forecasts, networks, zone system, external trips, observed data | [2.1](development.md#s2-1) |
| Estimation | Model specifications, coefficients, rates, lookup tables | [2.2](development.md#s2-2) |
| Calibration | Adjusted constants and factors, calibration log, release calibration page | [2.3](development.md#s2-3), [3.4](validation.md#s3-4) |
| Quality assurance | Checks, tests, run records | [2.4](development.md#s2-4), [2.5](development.md#s2-5) |
| Validation | Validation Report, sensitivity tests, review findings | [3](validation.md) |
| Release | Release package, documentation set, change-impact report, training | [4](release.md) |
| Application | Project and plan forecasts, forecast memos, forecast archive | [5](application.md) |
| Sharing | Information levels, document map, labels, disclaimers | [1](sharing.md) |
| Governance | Roles, approvals, rights, privacy, support | [6](governance.md) |

### Pages

1. **[Sharing](sharing.md):** which document holds which level of detail, how to describe the model, the labels every output carries, and disclaimer text.
2. **[Development](development.md):** input data, estimation, calibration, quality assurance, and run records.
3. **[Validation](validation.md):** how to label and group comparisons with observed data, count stations, the release calibration page, the Validation Report, and sensitivity tests.
4. **[Release](release.md):** release contents, documentation, change-impact report, versions, and training.
5. **[Application](application.md):** using the model for plans and projects, forecast memos, third-party runs, and checking past forecasts.
6. **[Governance](governance.md):** roles, approvals, data rights, privacy, support, and a rollout sequence.

Also: [Glossary](glossary.md) and [Sources](sources.md).

### Where to start by task

| If you are… | Start with |
|---|---|
| Making a chart, map, or table from model output | [1.4 Labels](sharing.md#s1-4), [1.5 Disclaimers](sharing.md#s1-5) |
| Explaining the model to a partner or the public | [1.3 About the model](sharing.md#s1-3) |
| Preparing networks or SE inputs | [2.1 Input data](development.md#s2-1) |
| Creating or sharing a model repository | [1.6 Repositories](sharing.md#s1-6) |
| Changing model scripts or parameters | [2.4 Quality assurance](development.md#s2-4), [2.2 Parameter register](development.md#s2-2) |
| Calibrating, or reporting calibration results | [2.3](development.md#s2-3), then [part 3](validation.md) |
| Running the model for a project forecast | [5.1](application.md#s5-1), [5.2 Forecast memo](application.md#s5-2) |
| Preparing a release | [Release](release.md), [6.2 Approvals](governance.md#s6-2) |
| Deciding whether data can be published | [1.2](sharing.md#s1-2), [6.3 Data rights](governance.md#s6-3), [6.4 Privacy](governance.md#s6-4) |

Numbers such as "2.1" or "3.2 rule 3" refer to a section of the guide (and a numbered rule within it). They are links.

## Status

This is a draft for review. It is not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Practice-Guide/issues) or at `analytics@wfrc.utah.gov`.
