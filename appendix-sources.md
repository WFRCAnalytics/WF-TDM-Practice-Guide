---
title: "Appendix: Sources"
subtitle: "WF-TDM sharing guidance, draft for review"
---

> **DRAFT for review**, 2026-12-02. Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Sharing-Policy/issues).

Sources consulted for [Decisions for Leadership](1-leadership-memo.md), [Sharing Policy](2-sharing-policy.md), and [Validation Sharing Standard](3-validation-standard.md).

WFRC and UDOT:

- WFRC, [WF-TDM documentation](https://wfrc.utah.gov/wftdm-docs) and [v10.0 documentation](https://wfrc.utah.gov/wftdm-docs/v10x/v1000/index.html)
- WFRC, [Models and Forecasting](https://wfrc.utah.gov/?p=21753)
- WFRC Analytics, [Get the model](https://wfrcanalytics.github.io/models/get-the-model.html), [Terms](https://wfrcanalytics.github.io/terms/), [Contact](https://wfrcanalytics.github.io/contact/)
- WF-TDM repositories: development, calibration (`report/*.qmd`), documentation
- UDOT, [Traffic Statistics](https://connect.udot.utah.gov/business/traffic-data/traffic-statistics/) and the [AADT_Unrounded service](https://maps.udot.utah.gov/central/rest/services/AADT/AADT_Unrounded/)

Guidance:

- FHWA TMIP, [Travel Model Validation and Reasonableness Checking Manual, 2nd ed.](https://rosap.ntl.bts.gov/view/dot/55924) (FHWA-HEP-10-042). *Not read in full; the PDF could not be extracted. Verify any tolerance or practice against the manual before citing it.* A peer-review page cites the 1997 manual for daily volume tolerances of about 7 percent (freeways) and 10 percent (major arterials): [Iowa DOT peer review calibration tips](https://www.fhwa.dot.gov/planning/tmip/resources/peer_review_program/iadot/calibration_tips.cfm). Treat as secondary.
- Utah Code Title 63G, Chapter 2 (GRAMA): [le.utah.gov](https://le.utah.gov/xcode/title63g/chapter2/C63G-2_1800010118000101.pdf). A 2024 bill amended sections; confirm current text.

Agency examples (as read, not as endorsements):

- MTC, [Travel Model One](https://github.com/BayAreaMetro/travel-model-one): public code with a user-responsibility disclaimer, and [guidelines for variants](https://github.com/BayAreaMetro/modeling-website/wiki/Guidelines-for-Developing-Variants-of-the-MTC-Travel-Models). No license shown on the page.
- PSRC, [Soundcast](https://github.com/psrc/soundcast): public code, inputs on a file share, release notes pointing to a README on proper use of land-use data. No license shown.
- SANDAG, [ABM](https://github.com/SANDAG/ABM) and [docs](https://sandag.github.io/ABM): public code and documentation; data request form; a separate VMT data disclaimer with redistribution limits.
- Oregon Metro, [trip-based model methodology report](https://www.oregonmetro.gov/sites/default/files/2020/05/13/trip-based-travel-demand-model-methodology-report-May-2020.pdf): public methodology.

Limits: license terms and request processes for the other agencies' repos were not found on the pages read; check their repos directly before quoting them as policy.
