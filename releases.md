---
title: Releases
description: What changed in each release of Example Toolkit, newest first, with additions, changes and fixes listed for every version.
layout: changelog
feed: /releases.xml
releases:
  - version: 1.2.0
    date: 2026-11-28
    added:
      - "A `--json` flag for machine-readable output"
      - "Fragment anchor checks for same-page and cross-page Markdown headings"
    fixed:
      - "Links with a trailing slash no longer count as missing"
      - "Relative image paths inside nested folders resolve against the owning file"
  - version: 1.1.0
    date: 2026-09-14
    added:
      - "Image existence checks for inline Markdown and reference-style definitions"
      - "Ignore rules via `.example-toolkit.yml` for generated build directories"
    changed:
      - "Checks run in parallel on large documentation folders"
  - version: 1.0.0
    date: 2026-06-01
    added:
      - "The first stable release with exit code 1 on broken links"
      - "Plain line-oriented reporting for local terminals and CI logs"
---
Releases follow semantic versioning. Major versions cover breaking CLI flag or exit-code changes; minor versions add opt-in checks and output formats; patch versions fix resolution edge cases.

Subscribe using the [releases Atom feed](/releases.xml), the [changelog feed](/changelog.xml), or the [JSON feed](/feed.json). For older v1.0 documentation, visit the [archived v1.0 page](/v1/).
