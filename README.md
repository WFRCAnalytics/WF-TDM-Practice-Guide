# WF-TDM Practice Guide

> **DRAFT for review.** Not adopted WFRC/MAG policy. Comments are welcome as [GitHub issues](https://github.com/WFRCAnalytics/WF-TDM-Practice-Guide/issues).

Recommended practice for developing, validating, releasing, applying, and sharing the Wasatch Front Travel Demand Model.

- **Read it:** <https://wfrcanalytics.github.io/WF-TDM-Practice-Guide/>
- **Source:** [index.md](index.md) (About the Guide) and one page per part: [sharing.md](sharing.md), [development.md](development.md), [validation.md](validation.md), [release.md](release.md), [application.md](application.md), [governance.md](governance.md), plus [glossary.md](glossary.md) and [sources.md](sources.md). The draft banner on every page comes from [_banner.md](_banner.md). The site is rendered with Quarto and published by `.github/workflows/publish.yml` on every push to `main`.

## Use the draft banner in another site

This repository is the reference copy of the orange draft banner. To add it to another Quarto site, or update a site that already has it:

1. Copy [_banner.md](_banner.md) to the root of the other repository. Change the wording if needed, and point the issues link at that repository. Keep the `::: {.draft-banner}` wrapper, which the style depends on.
2. Copy the "Draft banner" block at the end of [styles.css](styles.css) into that site's `styles.css`. It covers light and dark mode.
3. Check that the site's `_quarto.yml` loads the file, under `format: html:`, with `css: styles.css`.
4. On each page that needs the banner, add this line below the front matter: `{{< include /_banner.md >}}`. The leading `/` makes it work from subfolders too.

When the draft is adopted, remove the include line from each page.
