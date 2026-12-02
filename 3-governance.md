---
title: "Governance"
subtitle: "WF-TDM sharing guidance, draft for review"
---

> **DRAFT for review**, 2026-12-02. Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Sharing-Policy/issues).

The practices that keep the [Sharing Policy](1-sharing-policy.md) and the [Validation Sharing Standard](2-validation-standard.md) working: who owns a release, how data rights and privacy are handled, how runs and versions are labeled, and how users are supported.

---

## 1. Ownership and approvals

- **One owner per release.** Each release has one accountable role, with a back-up, responsible for the README, release letter, version table, and contact line.
- **Joint sign-off.** WFRC and MAG both sign off on an official release.
- **One front door.** One contact address (`analytics@wfrc.utah.gov`) and one version table, linked from every page that mentions the model.
- **Approval levels.**

  | What is published | Approved by |
  |---|---|
  | Model release | Technical committee or equivalent, plus WFRC and MAG directors |
  | Validation Report | Modeling lead, plus release owner |
  | Scenario summary | Modeling lead, plus program manager |
  | Working material (calibration site, run records) | Modeling lead; carries the working-material disclaimer |

- **Exceptions in writing.** Access outside the standard path (news outlets, disputes, legal matters) is granted in writing by a named director and logged.

---

## 2. Data rights

- **Rights inventory.** Keep a file-by-file list of every input and observed dataset with its owner and redistribution terms. Check it before anything goes into a public repository or site.
- **Owners first.** Survey data, commercial data (e.g. LOCUS), partner networks, and count data are shared on their owners' terms. When terms are unclear, link to the owner or share on request.
- **Coordinate with data owners** before publishing detailed comparisons against their data, e.g. station-level comparisons against UDOT counts, route-level comparisons against UTA ridership.
- **Licensing.** Each repository carries a LICENSE or NOTICE file. Documentation and evidence follow WFRC's CC BY 4.0 terms; model code and inputs are shared under the release letter unless counsel approves an open license.
- **Funding terms.** Check grant and funding agreements (including federal planning funds) for access or data-sharing requirements.

---

## 3. Privacy

- **Aggregates only** from person-level sources such as household and on-board surveys.
- **Record-level data stays out of repositories.** Load it from a secure share or database. Commit only aggregates, or extracts stripped to zone, district, or county with no coordinates or addresses.
- **Minimum group sizes** apply to every published table and chart ([Validation Sharing Standard](2-validation-standard.md), rule 3).
- **Nothing record-level reaches the browser.** Interactive pages receive aggregated data only.
- **Public records.** Model inputs and outputs held by WFRC and MAG may be requested under GRAMA (Utah Code 63G-2). Classify them with counsel, and keep the sharing policy consistent with what would be released on request. Presuming openness matches GRAMA's default.

---

## 4. Openness by default

- **Set by policy, not by repository.** Whether material is public follows the [Sharing Policy](1-sharing-policy.md) matrix, whoever creates the repository or site.
- **Open:** documentation, calibration and validation evidence, working calibration sites and run records (with disclaimers).
- **On request:** the runnable model and raw inputs, under the release letter.
- **Check before creating** any public repository or site: rights inventory, privacy rules, disclaimer.

---

## 5. Run status and third-party runs

- **Every run has a status:** Official, Draft, Sensitivity test, or Third-party ([Sharing Policy](1-sharing-policy.md), section 4).
- **Only approved runs from tagged releases are "official."**
- **Third-party runs** may not be called official or use WFRC/MAG branding without approval, and carry the third-party disclaimer.
- **Registry.** Keep a list of known derivative and third-party runs.

---

## 6. Versioning and corrections

- **Tag every release** (e.g. `v10.0.0`).
- **Errata page** for each version.
- **Material errors** get a patch release or correction notice within a stated time, and known users are told.
- **Retire old versions** on a stated schedule; their pages carry the superseded disclaimer.

---

## 7. Support

- **Three tiers:** self-serve documentation (everyone); request-based access with one-time onboarding (Model Users Group); scheduled technical help (limited).
- **Published response time** for access requests (e.g. 10 business days).
- **Annual Model Users Group meeting** to review releases, errata, and requests.

---

## 8. Access control

- **Revocation triggers** are stated in the release letter: passing the model on, presenting third-party runs as official, misusing branding. A named role decides.
- **Branch protection** on release branches before access widens beyond staff (requires a GitHub plan that enforces it).
- **Development branches** (`v10x`, `calib/*`, `feature/*`) stay with staff; users get tagged releases.

---

## 9. Rollout sequence

A sequence that fits current staffing:

1. **One version table** for each release's documentation, linked from every page.
2. **Model README (1 to 2 pages):** what the model is, how to get it, release-letter summary, version table, contact, model-use notes, and labels.
3. **LICENSE/NOTICE and a Terms link** in each repository.
4. **Status disclaimers** on every public site and document.
5. **Validation Report** built to the validation standard, with the Process Report (including coefficient tables), calibration log, assumptions table, sensitivity summary, and errata page.
6. **Count-station package.**
7. **Calibration site** run as a labeled working archive.
8. **Keep on request:** the runnable package and raw inputs.
9. **Hold for now:** link- and TAZ-level future-scenario outputs, parcel-level data, anything without confirmed rights.
10. **Review after six months:** requests, support hours, errors found; adjust the policy.
