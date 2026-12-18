---
title: "6. Governance"
---

{{< include _banner.md >}}

Roles, approvals, rights, privacy, openness, support, and repository controls.

## 6.1 Roles {#s6-1}

Roles describe responsibilities, not positions: one person may hold several, which is usual on a small team. No one reviews their own work: every pull request and release document is checked by someone other than its author ([2.4](development.md#s2-4), [6.7](#s6-7)). Each role has a named person and a back-up; the current holders are listed on the model home page, not in this guide.

### Sponsorship and oversight

The model is directed at three levels: interagency policy, the model improvement program, and day-to-day development.

| Group or role | Who | Responsible for |
|---|---|---|
| **Interagency Modeling Policy Committee** | Lead planners from UDOT, UTA, MAG, and WFRC | Policy direction and priorities for the model across the agencies that use it; hears the road map, progress, and risks from the project sponsor |
| **Project sponsor** | One at WFRC and one at MAG | Owns the model improvement program, above the product and project leads; approves the road map and the resources to deliver it; makes or takes forward the high-level decisions the leads bring; represents the program to the policy committee and to management at each agency |
| **Model improvement team** | Project sponsor, supervisor, product lead, project lead | Defines the road map, reviews progress, assesses risks, and settles high-level issues, opportunities, and decisions |

: {tbl-colwidths="[28,24,48]"}

The road map sets what each version is for. The model development team below turns it into scope and tasks, and brings back anything that changes the road map, its schedule, or its risks.

### Model development team

Two leads share direction. The product lead guides the model's **design** (what the model should be and do, and how it works): the team develops it together, each focus-area lead states it for their own area, and the product lead keeps the pieces consistent. The project lead guides the team's **delivery** (how and when the work gets done). Together they agree each version's scope and priorities. The team meets at least every two weeks; the project lead runs the meetings. MAG's input to design and delivery comes through the project sponsor, the supervisor, and the roles held at both agencies (marked \*).

![Model development team](images/org-chart.svg){fig-alt="The model development team. The product lead guides the model's design and the project lead guides the team's delivery; they agree scope and priorities together, and a supervisor supports the team. Ten focus-area leads work under both, in three groups: data/inputs; building the model; use/sharing. Roles marked with an asterisk have one person at each agency." width=100%}

| Role | Responsible for |
|---|---|
| **Product lead** | Guiding the model's design and high-level architecture across versions, including the activity-based model (v11); proposing the acceptance requirements each version must meet, agreed with the project lead; review of estimation reports, reasonableness rules, and sensitivity tests ([2.2](development.md#s2-2), [3.6](validation.md#s3-6)); solving problems with the model's methods; technical guidance to staff and users on methods and appropriate use; research and peer exchange with other agencies and the research community, bringing proven methods into the model; model components with no focus area of their own (e.g. externals, commercial vehicles, transit ridership, technology and policy assumptions) until a lead is named |
| **Project lead** | Planning and tracking tasks and resources across WFRC and MAG; assigning focus-area leads; running the team's meetings; checking each focus area's work against the acceptance requirements; carrying each release through sign-off ([6.2](#s6-2)) to its tag, with the model home page, terms of use, and version table; gathering user needs from planners, partners, and the Model Users Group, so each version delivers what users need; user support and the Model Users Group ([6.6](#s6-6)); training for staff and model users with each major release; staffing the Interagency Modeling Policy Committee: the road map, progress, and risks |
| **Supervisor**\* | Supervises and supports the team: staff time, priorities set with management, and decisions the leads escalate; the contact with counsel on licensing, terms of use, and public records requests ([6.3](#s6-3), [6.4](#s6-4)) |
| **Focus-area leads** | One per area below, ongoing. A lead may also hold a focus area. Each sets out the plan for the area, proposes scope, leads implementation, finds and solves issues, and performs acceptance testing against the agreed requirements |

: {tbl-colwidths="[28,72]"}

\* One person at each agency, WFRC and MAG.

| Focus area | Covers |
|---|---|
| ***Data/Inputs*** | |
| **Data Steward** | Model input and observed data from source to model: the rights inventory and privacy rules, confirming an owner's terms before data is used or published ([6.3](#s6-3), [6.4](#s6-4)); receiving each SE data version from the land-use program and checking it before use; the scripts that turn source data into model-ready inputs and the input provenance record ([2.1](development.md#s2-1), [1.6](sharing.md#s1-6)); and the check before a repository is made public ([6.5](#s6-5)) |
| **Model Zones**\* | Zone system (TAZ and MAZ), districts, and crosswalks to Census geography and the previous zone system ([2.1](development.md#s2-1)) |
| **Model Network**\* | Master highway network, project coding, and transit lines, kept in step with the adopted plan and TIP ([2.1](development.md#s2-1)) |
| ***Building the model*** | |
| **Code/Repository** | Model scripts, the development repository, and branch protection ([6.7](#s6-7)); the computing environment (Cube, the Python environment, run machines) ([4.1](release.md#s4-1)); regression testing of changes ([2.4](development.md#s2-4)) |
| **Estimation** | Estimation of model parameters, the estimation reports, and the parameter register ([2.2](development.md#s2-2)) |
| **Calibration/Validation** | Calibration plan and log, the target register, adoption of the calibration run ([2.3](development.md#s2-3)); the release calibration page and the Validation Report ([part 3](validation.md)); the change-impact report ([4.3](release.md#s4-3)) |
| ***Use/Sharing*** | |
| **Model Application**\* | Scenario definitions and official runs ([2.1](development.md#s2-1) rule 4); run records and the release archive ([2.5](development.md#s2-5)); the hand-off of plan and program runs for air-quality conformity; forecast support, review of third-party runs, and forecast look-backs ([part 5](application.md)) |
| **Model User Experience** | How people set up, run, and understand the model: installation, the run interface and settings, error messages, and testing with users before each release |
| **Outputs/Visualization** | Output summaries, the calibration and validation site, dashboards, charts, and maps, each carrying the labels in [1.4](sharing.md#s1-4) |
| **Standards/Documentation** | This guide, the documentation set ([4.2](release.md#s4-2)), labels and disclaimers ([1.4](sharing.md#s1-4), [1.5](sharing.md#s1-5)) |

: {tbl-colwidths="[28,72]"}

\* One person at each agency, WFRC and MAG.

### Roles outside the team

| Role | Responsible for |
|---|---|
| **Land-use lead**\* | SE data versions: approves the version each official scenario uses, hands it to the data steward, and explains changes between versions by county and city ([2.1](development.md#s2-1)) |

: {tbl-colwidths="[28,72]"}

\* One person at each agency, WFRC and MAG.

## 6.2 Ownership and approvals {#s6-2}

- **One owner per release:** the project lead ([6.1](#s6-1)).
- **Joint sign-off.** WFRC and MAG both sign off on an official release.
- **One front door.** One shared model home page and one version table, with an official contact at each agency for its own area, linked from every page that mentions the model ([1.1](sharing.md#s1-1) principle 4). WFRC: `analytics@wfrc.utah.gov`. MAG: [MAG address].
- **Approval levels.**

  | What is published | Approved by |
  |---|---|
  | Model release | Product lead and project lead, plus WFRC and MAG directors |
  | Release calibration page, Validation Report, and change-impact report | Project lead, plus product lead |
  | SE data version | Land-use lead |
  | Scenario summary | Project lead, plus program manager |
  | Working material (calibration and validation site, run records) | Project lead; carries the working-material disclaimer |
  | Making a repository public | Project lead, plus data steward, after the checklist in [6.5](#s6-5) |

- **Exceptions in writing.** Access to restricted data outside its owner's standard terms is granted in writing by a named director, with the owner's agreement, and logged.

## 6.3 Data rights {#s6-3}

- **Rights inventory.** Keep a file-by-file list of every input and observed dataset with its owner and redistribution terms. Check it before anything goes into a public repository or site.
- **Owners first.** Survey data, commercial data (e.g. LOCUS), partner networks, and count data are shared on their owners' terms. When terms are unclear, link to the owner or share on request.
- **Coordinate with data owners** before publishing detailed comparisons against their data, e.g. station-level comparisons against UDOT counts, route-level comparisons against UTA ridership.
- **Licensing.** Each repository carries a LICENSE or NOTICE file. Documentation and evidence follow WFRC's CC BY 4.0 terms. Model code and redistributable inputs carry an open license and the terms of use, both reviewed by counsel before the first public release, including no-warranty and limitation-of-liability language.
- **Funding terms.** Check grant and funding agreements (including federal planning funds) for access or data-sharing requirements.

## 6.4 Privacy {#s6-4}

- **Aggregates only** from person-level sources such as household and on-board surveys.
- **Record-level data stays out of repositories.** Load it from a secure share or database. Commit only aggregates, or extracts stripped to zone, district, or county with no coordinates or addresses.
- **Minimum group sizes** apply to every published table and chart ([3.2](validation.md#s3-2) rule 3).
- **Nothing record-level reaches the browser.** Interactive pages receive aggregated data only.
- **Public records.** Model inputs and outputs held by WFRC and MAG may be requested under GRAMA (Utah Code 63G-2). Classify them with counsel, and keep the sharing policy consistent with what would be released on request. Presuming openness matches GRAMA's default.

## 6.5 Openness by default {#s6-5}

- **Set by policy, not by repository.** What a repository or site may hold follows the levels and document map in [1.2](sharing.md#s1-2).
- **Open:** every document in [1.2](sharing.md#s1-2) except the restricted data package, each with its disclaimer.
- **Restricted:** only data WFRC/MAG may not redistribute, shared on the owner's terms.
- **Outside contributions** come by fork and pull request, are reviewed like staff changes ([2.4](development.md#s2-4)), and are credited in release notes.

### Before a repository is made public

A public repository can be copied and cached within minutes, and the switch cannot be taken back. Every item below is met first.

1. **History is clean.** The full git history, not only the current files, holds no Level 4 data, credentials, or personal information.
   - List every file ever committed, on every branch, and check each data file against the rights inventory ([6.3](#s6-3)).
   - Scan the history for credentials (passwords, keys, tokens, connection strings) with a tool such as `gitleaks`.
   - Purge anything found by rewriting history (e.g. `git filter-repo`), then have everyone re-clone; an old clone still holds the purged files.
   - Replace (rotate) any credential that was ever committed. Purging does not help once a copy exists.
2. **Restricted data loads from outside the repository,** from a secure share, database, or the owner's site ([6.4](#s6-4)). Its location is a setting, not a path written into scripts, and `.gitignore` keeps local copies out of commits.
3. **The disclaimer is in place:** a banner at the top of the model home page (the README), the GitHub "About" text, and a NOTICE file ([1.5](sharing.md#s1-5)). The NOTICE file gives the copyright holders (WFRC and MAG), the license, attribution for third-party data, and a link to the terms of use.
4. **License and terms of use** are in the repository, reviewed by counsel ([6.3](#s6-3)).
5. **Official is easy to find.** `main` holds the latest official release, releases are tags, and the model home page names the current version.
6. **Branch protection** is on for `main` and release tags ([6.7](#s6-7)).
7. **Contribution guide and issue templates** say how outside reports and changes are handled, and what support to expect.
   - `CONTRIBUTING.md`: how to report a problem, the fork-and-pull-request route, the review every change goes through ([2.4](development.md#s2-4)), and the support tiers, with no promised response beyond them ([6.6](#s6-6)).
   - A bug-report template asks for the model version, run ID, and scenario, so the problem can be reproduced.
   - Questions go to GitHub Discussions or the Model Users Group, not to issues.
8. **The switch is approved** ([6.2](#s6-2)), with this checklist attached as the record.

## 6.6 Support {#s6-6}

- **Three tiers:** self-serve documentation (everyone); onboarding and community support through the Model Users Group (anyone who joins); scheduled technical help (limited, by arrangement).
- **No obligation beyond the tiers.** Public access does not create a duty to support every user.
- **Published response time** for restricted-data requests and support questions (e.g. 10 business days).
- **Annual Model Users Group meeting** to review releases, errata, look-back results, and requests.
- **Training** for model users with each major release, planned from a training needs survey ([4.6](release.md#s4-6)).

## 6.7 Use, branding, and repository controls {#s6-7}

- **Branding.** Only official runs may use WFRC/MAG branding or be called official. Runs that break the terms of use are not reviewed or endorsed, and WFRC/MAG may say so publicly.
- **Restricted data** access ends when its owner's terms are breached.
- **Branch protection** on `main` and release tags. These GitHub rules apply to everyone with write access, staff included:
  - Changes reach `main` only by pull request, with one approving review from someone other than the author ([2.4](development.md#s2-4)).
  - `main` cannot be force-pushed (its history rewritten) or deleted.
  - Release tags cannot be moved or deleted, so each version stays tied to its exact code.
  - Set in the repository's Settings, under Rules. On GitHub's free plan they are available only for public repositories.
- **Official releases are tags.** Development branches are working material and are labeled as such wherever they are visible.

## 6.8 Rollout sequence {#s6-8}

A sequence that fits current staffing:

1. **Roles named** ([6.1](#s6-1)).
2. **One version table** for each release's documentation, linked from every page.
3. **Model home page (1 to 2 pages):** what the model is, how to get it, terms-of-use summary, version table, each agency's contact, model-use notes, and labels.
4. **Terms of use, LICENSE, and NOTICE,** reviewed by counsel, in each repository.
5. **Status disclaimers** on every public site and document.
6. **Parameter register** for the current version.
7. **Calibration plan and single calibration log** for the current calibration.
8. **Run records** for official runs through the run-management framework.
9. **Release calibration page and Validation Report** built to [part 3](validation.md), with the sensitivity test set, Process Report (including coefficient tables), and errata page.
10. **Change-impact report** for the next release.
11. **Count-station package.**
12. **Forecast archive** started with the current plan scenarios.
13. **Development repository made public** ([6.5](#s6-5) checklist), with official releases as tags on `main` and restricted inputs packaged separately.
14. **Hold until confirmed:** any input without confirmed rights.
15. **Review after six months:** requests, support hours, errors found; adjust the guidance.
