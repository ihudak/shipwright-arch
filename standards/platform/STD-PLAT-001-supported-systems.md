---
id: STD-PLAT-001
title: "Works on every system we support, with the tools it comes with"
type: standard
status: active
tags: [portability, git, ci, ai-containers, shipwright]
sources:
  - "shipwright README.md, Prerequisites"
  - "ai-containers docs/contributing.md, The rules, 3"
  - "ai-containers docs/contributing.md, Linux green does not mean macOS green"
  - "ai-containers AGENTS.md, on the pinned runner image"
---
# STD-PLAT-001: Works on every system we support, with the tools it comes with

**Rule:** What runs on a person's machine works on macOS, Ubuntu and openSUSE, and on Windows through WSL2, and needs no newer tool than the oldest of them comes with.

## Rules

- **The systems.** macOS, Ubuntu 24.04 and 26.04, and openSUSE Tumbleweed; Windows through WSL2, where one of these Linux systems runs. Shipwright runs on each directly, and in an AI-Containers container, whose image is Ubuntu 24.04. Source: shipwright `README.md`, Prerequisites, Platform; ai-containers `Dockerfile:1`; the list, the product architect, 2026-12-24.
- **No newer tool than the oldest system has.** Today that is Ubuntu 24.04, with git 2.43, bash 5.2 and Python 3.12. Where a project states a lower minimum, that one holds. When a system is added or dropped, this line changes with it. Source: the product architect, 2026-12-24. Measured that day:

  | System | git | bash | Python |
  |---|---|---|---|
  | Ubuntu 24.04 | 2.43.0 | 5.2.21 | 3.12.3 |
  | Ubuntu 26.04 | 2.53.0 | 5.3.9 | 3.14.4 |
  | openSUSE Tumbleweed | 2.56.1 | 5.3.20 | 3.13.18 |

  macOS brings bash 3.2 and an old Python, so a person installs newer ones there (shipwright `README.md`, Prerequisites, Tools on your `PATH`).
- **A pass on one system says nothing about another.** A change that reads the machine, its files, times, names or tools, is also run on a Mac. Source: ai-containers `docs/contributing.md`, Linux green does not mean macOS green; shipwright `.github/workflows/macos.yml:3`.
- **Pull requests are tested on one fixed Linux machine**, `ubuntu-24.04` and never `ubuntu-latest`, so that a result means the same today and next month. Source: ai-containers `AGENTS.md`, on the pinned runner image; for Shipwright and this repository, the product architect, 2026-12-24.
- **Shipwright's scripts are tested every night on each Linux system of the list, and on a Mac.** Source: the product architect, 2026-12-24.
- **A test does not depend on the machine it runs on.** It brings its own stand-in for what it asks the machine, a user's own git settings among them. Source: ai-containers `docs/contributing.md`, Linux green does not mean macOS green, and `docs/testing.md`, Your git configuration.
- **The lowest version of a tool is stated in one place** (PRI-001). For AI-Containers' bash that is `bash-floor.sh`, for Shipwright its `README.md`, Prerequisites.

## Known gaps

- With Ubuntu 24.04's git, three of Shipwright's self-test cases fail, all about partial clones (shipwright `docs/superpowers/to-fix.md`, OLD-GIT-PARTIAL).
- Shipwright's nightly runs on the Linux systems, and its fixed machine for pull requests, are being added.
- AI-Containers has no Mac in its CI. The run on a Mac is made by hand (ai-containers `docs/contributing.md:61`).
