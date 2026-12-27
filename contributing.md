---
title: Contributing
description: How to report bugs, propose checks, run local verification, and submit pull requests to Example Toolkit.
summary: Report reproducible link-resolution bugs with minimal Markdown fixtures, keep changes small and offline-first, and run all checks before submitting a pull request.
sources:
  - title: Architecture overview
    url: /architecture/
  - title: Releases
    url: /releases/
  - title: Semantic Versioning 2.0.0
    url: https://semver.org/
---
# Contributing

Contributions of every kind are welcome: bug reports, documentation edits, test fixtures, and new resolver checks.

## Reporting a bug

When a link or image is reported incorrectly, include:

1. The Example Toolkit version (from `example-toolkit --version`).
2. The minimal Markdown snippet and relative file layout that reproduces the issue.
3. The actual output line (or `--json` entry) alongside what you expected.

## Making a change

1. Fork the repository and create a descriptive branch name.
2. Read the [Architecture overview](/architecture/) to confirm which stage owns the behavior you are changing.
3. Keep checks offline by default and preserve deterministic sorting of findings.
4. Add or update documentation pages alongside code changes so the site stays accurate.

## Design principles

- **Zero surprises**: never fetch external URLs unless explicitly opted in by the user.
- **Clear diagnostics**: every error points to a real file path, line number, and actionable reason.
- **Small footprint**: avoid adding runtime dependencies when Ruby's standard library suffices.

## Release cadence

Maintainers tag releases following [Semantic Versioning](/releases/) once tests and documentation checks pass. See [Contributors](/contributors/) to meet the maintainers.
