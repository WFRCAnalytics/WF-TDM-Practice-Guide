---
title: "4. Release"
---

{{< include _banner.md >}}

What a release contains, how changes are explained, how versions coexist and retire, and how users are trained.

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

## 4.6 Training {#s4-6}

A major release (about every four years, with the regional transportation plans) changes enough that users need training, not just release notes. Minor and patch releases are covered by the What's New and errata pages ([4.2](#s4-2)), and by a short update at the Model Users Group ([6.6](governance.md#s6-6)) when needed.

### Training needs survey

About a year before the release, survey model users and partners to plan the training. The survey describes what is changing (base year, new data, model components, software, run process) and asks:

1. **Who they are:** type of organization (city or county, MPO or transit agency, state agency, consultant, university).
2. **How they work with the model:** develop or maintain it, run it, use its results without running it, review or manage model work, or not using it now; and how often.
3. **Which versions they use now,** including any beta of the new version.
4. **When they expect to start using the new version:** already on the beta, before release, 1 to 3 months after, 3 to 12 months after, or not within a year.
5. **How comfortable they are** with the skills the new version needs: the modeling software, GitHub, network editing, running scenarios, Python and scripting, visualizing outputs, interpreting results, and socioeconomic and land use inputs.
6. **How interested they are in each proposed session** (see the curriculum below).
7. **What concerns them about switching:** forecasts changing, time to migrate projects and scenarios, new software and setup, and explaining the differences.
8. **One task or question they need help with now,** and any other suggestions.
9. **Optional name and email** for follow-up. Contact details are kept with the survey responses and not published ([6.4](governance.md#s6-4)).

Publish a summary of the results (counts by question, not individual responses) with the training plan, and use it to choose which sessions to offer, how often, and when.

### Curriculum

Sessions are built around what each audience does with the model. A typical set, adjusted to the survey results:

| Session | Length | Audience | Content |
|---|---|---|---|
| Kickoff | 1.5 hours | Everyone | What's new in the model, data, and run process; how results will change ([4.3](#s4-3)) |
| Model user basics | 2 × 45 minutes | New users, results users | How the model works, key inputs and outputs, reading results |
| Land use inputs | 1.5 hours | Modelers, land use planners | Socioeconomic forecasts and control totals, zone data and zone splits, editing land use for developments and scenarios ([2.1](development.md#s2-1)) |
| Network inputs | 2 × 1.5 hours | Modelers | Master network, coding highway and transit projects, centroid connectors, checking edits; between sessions, coding a project of their own in the new network software ([2.1](development.md#s2-1)) |
| Migrating to the new version | 2 hours | Model runners, forecasters | Carrying projects, networks, and land use edits from the previous version into the new one; checking that they came across correctly |
| Hands-on model runner | 2 × 2 hours | Model runners | Setting up the new version and running a small scenario; between sessions, running one of their own; then troubleshooting the problems they hit |
| Advanced model runner | 2 hours | Experienced runners | Managing scenarios and runs with GitHub and the command line ([1.6](sharing.md#s1-6), [2.5](development.md#s2-5)) |
| Project forecasting | 2 × 2 hours | Forecasters, consultants | Subarea and corridor calibration, subarea extraction, adjusting volumes, forecast memos; between sessions, applying them to a project of their own and comparing its results in the previous and new versions; then explaining the differences ([4.3](#s4-3), [5.1](application.md#s5-1), [5.2](application.md#s5-2)) |
| Results for planners and managers | 1.5 hours | Planners, managers | Visualizing and interpreting outputs, explaining uncertainty ([5.4](application.md#s5-4)) |
| Advanced and developer | As needed | Model developers | Model scripts, Python, calibration, the move to the next model generation |

The kickoff, network inputs, migration, hands-on runner, and project forecasting sessions always run live, since they cover what changes most between versions. The others run live when the survey shows enough interest, and otherwise on request or as office hours.

### Timing

- **Two-part sessions:** the hands-on sessions meet twice, 1 to 2 weeks apart, so attendees try the work on their own between sessions and bring back what went wrong. Both parts are recorded, and an office hour or GitHub Discussions thread stays open between them.
- **Before release:** kickoff and runner sessions on the beta for early users, so their questions shape the final user guide.
- **Setup before class:** a written setup guide (software, licenses, Python environment) and a drop-in setup clinic about a week before the runner sessions, so class time is not spent installing software.
- **At release:** kickoff, then the basics, inputs, migration, and runner sessions within the first three months, when most users switch.
- **During the overlap period** ([4.4](#s4-4)): project forecasting and results sessions, and repeats of sessions with high demand, before the older version is retired.
- **Between major releases:** a yearly refresher for new users, held with the annual Model Users Group meeting ([6.6](governance.md#s6-6)), since staff change over four years.

### Materials

- **Recorded and published** with the release's documentation set ([4.2](#s4-2)), labeled with the model version they cover, so later users can train themselves.
- **Hands-on sessions use a training scenario** packaged with the release, so attendees practice on the same inputs.
- **Professional development hours (PDHs) for engineers:** each live session has 2 or 3 written learning objectives and an attendance record, and attendees receive a certificate of attendance (course title, date, hours, instructor), at one PDH per hour of class. Recordings do not earn PDHs. The hours are not pre-approved by any state licensing board, so engineers licensed in states that require approved providers check their own state's rules. Attendance records are kept for five years in case of a licensing audit.
- **Questions from sessions** feed the user guide, the errata page, and GitHub Discussions.
- **After the series,** a short evaluation of what worked, reported at the next Model Users Group meeting and used to plan training for the next major release.
