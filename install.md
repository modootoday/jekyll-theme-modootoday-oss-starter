---
title: Install
description: Install Example Toolkit with one command on macOS, Linux or Windows, then run it on a folder of Markdown files to see what would break.
---
# Install

Example Toolkit needs Ruby 3.1 or later.

```sh
gem install example-toolkit
```

Run it on a folder:

```sh
example-toolkit check docs/
```

Each problem is one line: the file, the line number and what is wrong. The command exits with status 1 when it finds a problem, so it fits a CI job.
