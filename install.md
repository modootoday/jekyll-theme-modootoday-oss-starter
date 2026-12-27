---
title: Install
description: Install Example Toolkit with one command on macOS, Linux or Windows, configure ignores, and run it in CI on any folder of Markdown files.
summary: Install Example Toolkit on Ruby 3.1+, run a local check with `example-toolkit check docs/`, and exit non-zero in CI whenever a link, anchor, or image target is missing.
sources:
  - title: RubyGems installation guide
    url: https://guides.rubygems.org/command-reference/#gem-install
  - title: Example Toolkit releases
    url: /releases/
  - title: Architecture overview
    url: /architecture/
---
# Install

Example Toolkit requires Ruby 3.1 or later on macOS, Linux, or Windows. It has no native extensions and works offline once installed.

## Install the gem

```sh
gem install example-toolkit
```

To pin a specific release in a project `Gemfile`:

```ruby
gem "example-toolkit", "~> 1.2"
```

## Run your first check

Pass any directory containing Markdown files:

```sh
example-toolkit check docs/
```

Each problem prints on a single line with the file path, line number, and reason. For scripts and CI annotations, request structured JSON output:

```sh
example-toolkit check docs/ --json
```

The command exits with status `0` when every local link, heading anchor, and image path resolves, and status `1` when at least one problem is found.

## How a check runs

![Example Toolkit link and image checking pipeline: Markdown files feed Parser, Resolver, and Reporter](/assets/images/architecture.svg){: width="800" height="320" }

See the [Architecture overview](/architecture/) for details on each stage and how ignore rules behave.

## Configuration file

Add an optional `.example-toolkit.yml` file at the root of your repository to skip generated output or legacy folders:

```yaml
ignore:
  - _site/
  - vendor/
  - node_modules/
trailing_slash: allow
check_anchors: true
```

## Run in GitHub Actions

```yaml
name: Markdown links
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.3"
      - run: gem install example-toolkit -v "~> 1.2" --no-document
      - run: example-toolkit check docs/
```

If you run into trouble or want to propose a new check, review the [Contributing guide](/contributing/).
