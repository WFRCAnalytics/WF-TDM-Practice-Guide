---
title: "Decisions for Leadership"
subtitle: "WF-TDM sharing guidance, draft for review"
---

> **DRAFT for review**, 2026-12-02. Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Sharing-Policy/issues).

To: WFRC/MAG leadership. Not for the model README.

The sharing guidance needs twelve decisions from leadership before it can be adopted. The policy itself is in [Sharing Policy](2-sharing-policy.md) and [Validation Sharing Standard](3-validation-standard.md).

---

## 1. Decisions needed

| # | Decision | Recommendation | Risk if left open |
|---|---|---|---|
| 1 | **Release ownership.** Who owns the "official" release (WFRC, MAG, or both) and who is accountable for the README, release letter, and contact line? | Name one accountable role, with a back-up. Joint WFRC/MAG sign-off for the release; one front-door address (`analytics@wfrc.utah.gov`). | Contacts and version labels drift apart across pages. |
| 2 | **Approvals.** Who approves a release, a publication of results, and a new scenario summary? | Release: Technical Committee or equivalent plus directors' sign-off. Scenario summaries: modeling lead plus program manager. | Unreviewed numbers become "the official number." |
| 3 | **Exceptions.** Who can grant access outside the standard path (e.g. a news outlet, a lawsuit-adjacent request, a project under dispute)? | Written exceptions by a named director; log them. | Inconsistent treatment of requesters. |
| 4 | **Data and software rights.** What may we redistribute: licensed software (Cube/Voyager), survey data, commercial data, MAG-created inputs, partner-supplied networks? | Keep a rights inventory, file by file, and check it before any data goes into a public repository or site. Add a LICENSE/NOTICE. Counsel to confirm the code license (open license vs. release-letter terms). | Accidental redistribution of data we do not own. The Terms page excludes models from CC BY 4.0, so the code needs its own terms. |
| 5 | **Privacy.** Which inputs allow tracing individuals (survey records, location data, small-group counts)? | Share only aggregates from person-level sources. Keep record-level data out of repositories. Adopt the minimum group sizes in the validation standard. Refer to counsel on GRAMA classification where records are not clearly public. | Privacy breach and GRAMA exposure. |
| 6 | **Public-records exposure.** The model and results may be requested under GRAMA (Utah Code 63G-2). | Decide what we would release on request and align the policy with it. Presuming openness is consistent with GRAMA's default. | A GRAMA request could force release without context. |
| 7 | **What is public by default.** Which repositories and sites are public, and who decides? | Set it by policy, not by whoever creates a repository: documentation, calibration and validation evidence open; runnable model on request. Apply the same rule to calibration and run-record sites. | Inconsistent openness across repositories. |
| 8 | **Official vs. draft vs. third-party runs.** | Define the statuses (policy, section 4). Third-party runs may not be called "official" or use WFRC/MAG branding without approval. Keep a registry of known derivative runs. | Competing numbers in public hearings. |
| 9 | **Versioning and corrections.** | Tag all releases. Keep an errata page. If a material error is found, issue a patch release or correction notice within a stated time and tell known users. Retire old versions on a stated schedule. | Users keep running superseded or flawed versions. |
| 10 | **Support capacity.** How many requests can staff handle? | Three tiers: self-serve docs (all), request-based access with one-time onboarding (Model Users Group), and scheduled technical help (limited). Publish a response time (e.g. 10 business days). Hold an annual Model Users Group meeting. | Wider access drives more questions than a small team can answer. |
| 11 | **Revocation and repository controls.** The release letter says access can be revoked; branch rules are enforced only on paid GitHub plans. | Define revocation triggers (passing the model on, mislabeled runs) and who decides. Decide whether to move to a plan that enforces branch rules before widening access. | Unclear enforcement; accidental changes by a wider group. |
| 12 | **Funding and federal expectations.** Model work is partly funded with federal planning funds. | Ask counsel and UDOT/FHWA contacts whether funding terms or agreements require access or data sharing. | Unknown obligations. |

---

## 2. Rollout

Scope that fits current staffing and carries low risk, in order:

1. **One version table.** Publish each release's documentation under a single version table, linked from every page.
2. **Model README (1 to 2 pages):** what the model is, how to get it, release-letter summary, version table, contact, and the model-use notes and labels from the policy.
3. **LICENSE/NOTICE and a Terms link** once counsel confirms (decision 4).
4. **Status disclaimers** on every public site and document (policy, section 5).
5. **Publish openly:** Validation Report built to the validation standard, Process Report with coefficient tables, calibration log, assumptions table, sensitivity summary, errata page.
6. **Count-station package** (validation standard, section 3).
7. **Calibration site** run as a labeled working archive (validation standard, section 4).
8. **Keep on request:** the runnable package and raw inputs, via the release letter and private repository.
9. **Do not yet publish:** link- and TAZ-level future-scenario outputs, parcel-level data, anything with unconfirmed rights.
10. **Review after six months:** requests received, support hours, errors found; then decide on wider access.

---

## 3. Open questions

| Question | Who can answer |
|---|---|
| GRAMA classification of model inputs and outputs | Counsel |
| Whether the code can carry an open license, or must stay under the release letter | Counsel |
| Rights for each input: survey data, REMM and parcel data, commercial data (e.g. LOCUS), partner networks | Counsel, data owners |
| UDOT's preferred way to cite count-station data, and whether UDOT wants notice before station-level comparisons are published | UDOT |
| Whether the release letter text can be summarized or published in full | Leadership, counsel |
| Support commitments: response time and who is on the hook | Leadership |
| Which count stations and years enter calibration, and which independent data exist | Modeling staff |
| Station-matching rule, exclusion lists, and the AADT-to-weekday conversion to publish | Modeling staff |
