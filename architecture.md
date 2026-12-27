---
title: Architecture
description: How Example Toolkit scans a Markdown folder through four deterministic stages—Input, Parser, Resolver, and Reporter—without making network requests.
summary: Example Toolkit uses a four-stage offline pipeline (Input, Parser, Resolver, Reporter) that skips fenced code blocks, resolves relative and trailing-slash links in parallel, and emits deterministic text or JSON output.
sources:
  - title: CommonMark specification
    url: https://spec.commonmark.org/
  - title: Install Example Toolkit
    url: /install/
  - title: Contributing guide
    url: /contributing/
---
# Architecture

Example Toolkit is intentionally small. Every check runs locally against the files on disk using four sequential stages so results stay reproducible across developer machines and CI runners.

![Example Toolkit link and image checking pipeline: Markdown files feed Parser, Resolver, and Reporter](/assets/images/architecture.svg){: width="800" height="320" }

## Stage 1: Input

The walker enumerates `*.md` and `*.markdown` files under the target directory while respecting ignore globs in `.example-toolkit.yml`. Hidden directories such as `.git/` and build output directories such as `_site/` are skipped automatically.

## Stage 2: Parser

Each file is read as UTF-8 and scanned line by line:

- Fenced code blocks (` ``` ` and `~~~`) and inline code spans are ignored so documentation examples do not trigger false positives.
- Inline links (`[label](target)`), images (`![alt](src)`), and reference definitions (`[id]: target`) are extracted together with their source line numbers.
- Heading lines (`# ...`) are converted to anchor slugs for fragment validation.

## Stage 3: Resolver

Extracted targets are normalized and checked against the local filesystem in parallel:

| Target kind | Resolution rule |
|---|---|
| Relative path (`guide.md`, `../img.png`) | Resolved against the directory containing the source file |
| Root-relative path (`/install/`, `/assets/images/og.webp`) | Resolved against the configured root directory |
| Directory URL with trailing slash (`/releases/`) | Matches `releases/index.md` or `releases.md` |
| Fragment (`#configuration-file`, `page.md#stage-2`) | Matched against heading slugs parsed in Stage 2 |
| External URL (`https://...`, `mailto:...`) | Recorded and skipped by default to keep checks offline and deterministic |

## Stage 4: Reporter

Findings are sorted by file path, line number, and target so diffs remain stable regardless of thread scheduling.

- **Text mode (default)**: prints `path:line: reason` for each finding.
- **JSON mode (`--json`)**: emits an array of objects containing `file`, `line`, `target`, and `reason`.
- **Exit code**: `0` for zero findings, `1` when any check fails, and `2` for invalid CLI flags or unreadable paths.

Next: follow the [Install guide](/install/) to run the pipeline locally, or read [Releases](/releases/) for recent parser and resolver changes.
