---
title: "4. Release"
---

{{< include _banner.md >}}

What a release contains, how changes are explained, and how versions coexist and retire.

## 4.1 Release package {#s4-1}

Official releases are tags on `main` in the development repository ([1.6](sharing.md#s1-6)); each has a GitHub release page carrying its notes and any packaged files. Each tagged release contains:

1. Model scripts and inputs for every official scenario, with control files.
2. The parameter register ([2.2](development.md#s2-2)) and calibration log ([2.3](development.md#s2-3)).
3. Software requirements: Cube/Voyager version, Python environment definition, hardware and run time.
4. A run guide and an input QA checklist.
5. Release notes: what changed, known issues, and compatibility with previous versions' inputs.
6. The terms of use and LICENSE/NOTICE. Restricted inputs are packaged separately ([1.2](sharing.md#s1-2)).

## 4.2 Documentation set {#s4-2}

Each release publishes, under one version table:

| Document | Contents |
|---|---|
| What's New | Changes since the previous version, in plain language |
| Process Report | Model structure and each step's method; coefficient and rate tables |
| Estimation reports | One per re-estimated component ([2.2](development.md#s2-2)) |
| Release calibration page | Per [3.4](validation.md#s3-4): how the model was adjusted; frozen on the calibration and validation site and linked from the version table |
| Validation Report | Per [3.5](validation.md#s3-5): a static copy rendered from the release's validation snapshot on the calibration and validation site |
| Change-impact report | Per [4.3](#s4-3) |
| Data Dictionary | Input and output fields |
| User guide | Running the model, coding projects, reading outputs |
| Errata | Corrections since release |

A release is not "official" until the What's New, release calibration page, Validation Report, change-impact report, and errata page are published.

## 4.3 Change-impact report {#s4-3}

Users mainly need to know how a new version changes their numbers. Each release compares the new version with the previous one on the same scenarios.

1. **Regional measures:** VMT, vehicle hours, delay, mode shares, transit boardings, by scenario year.
2. **County and corridor measures:** volumes on major corridors and screenlines.
3. **Attribution:** which changes (inputs, parameters, code) drive the main differences, separated where practical by running the changes one at a time.
4. **Parameter changes:** the register entries that changed, with their origin.
5. **Guidance for users:** when results from the previous version can still be used, and when a project should be rerun.

## 4.4 Version transitions {#s4-4}

Several model generations can be active at once (e.g. v9 trip-based, v10 trip-based, v11 activity-based).

- **Current version for new work:** the version table names the version to use for new projects, by date.
- **Work in progress:** a project that started on a previous version may finish on it, if the change-impact report shows no material difference for that project, or if the forecast memo ([5.2](application.md#s5-2)) states the version and reason.
- **Overlap period:** a stated period during which both versions are supported, after which the older version is retired.
- **Comparisons between generations** (e.g. trip-based vs. activity-based) are published as part of the change-impact report when a new generation is released.

## 4.5 Versioning and corrections {#s4-5}

- **Tag every release** (e.g. `v10.0.0`), using version numbers that signal the size of change: major (new generation or structure), minor (re-estimation, new inputs), patch (corrections).
- **Errata page** for each version.
- **Material errors** get a patch release or correction notice within a stated time, and known users are told.
- **Retire old versions** on a stated schedule; their pages carry the superseded disclaimer.
