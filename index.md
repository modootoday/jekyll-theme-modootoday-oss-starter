---
title: Example Toolkit
description: Example Toolkit is a small open source command line tool that checks a folder of Markdown files for broken links and missing images.
layout: home
schema: {type: SoftwareApplication}
app_category: DeveloperApplication
os: "Linux, macOS, Windows"
version: "1.2.0"
price: 0
currency: USD
hero:
  title: Check every link before you publish
  text: Example Toolkit reads a folder of Markdown files and lists the links and images that would break, in a second.
  actions:
    - {label: Install, url: /install/}
    - {label: Architecture, url: /architecture/}
  image:
    path: /assets/images/hero.svg
    alt: "Example Toolkit terminal output checking 1,024 Markdown files with zero broken links"
    width: 960
    height: 540
---
## Why Example Toolkit

- **Fast**: checks a thousand Markdown pages in about a second using parallel file workers.
- **Plain output**: prints one line per issue with the file path, line number, and broken target, or structured JSON with `--json`.
- **Offline by default**: inspects only the local folder you pass, with zero external network calls during CI checks.
- **CI ready**: exits with status `0` when all references resolve and status `1` when any link, image, or anchor is missing.

## Explore the documentation

- Follow the [Install guide](/install/) to install the gem and wire up a GitHub Actions workflow.
- Read the [Architecture overview](/architecture/) to see how files flow through the Parser, Resolver, and Reporter stages.
- Review [Releases](/releases/) for version history, or subscribe via the [changelog feed](/changelog.xml).
- Meet the [Contributors](/contributors/) and read [Contributing](/contributing/) before opening a pull request.

## Support the project

Example Toolkit is free under the MIT license and kept up by volunteers. [Our sponsors](/sponsors/) fund ongoing maintenance, testing, and release automation.
