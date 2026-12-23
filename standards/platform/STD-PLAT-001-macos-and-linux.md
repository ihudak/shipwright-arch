---
id: STD-PLAT-001
title: "Works on macOS and Linux, with the tools of Ubuntu 24.04"
type: standard
status: active
tags: [portability, git, ai-containers, shipwright]
sources:
  - "shipwright README.md, Prerequisites"
  - "ai-containers docs/contributing.md, The rules, 3"
  - "ai-containers docs/contributing.md, Linux green does not mean macOS green"
  - "ai-containers Dockerfile:1"
---
# STD-PLAT-001: Works on macOS and Linux, with the tools of Ubuntu 24.04

**Rule:** What runs on a person's machine works on macOS and on Linux, and never needs a newer git or bash than Ubuntu 24.04 has.

## Rules

- **Both systems.** Windows counts as Linux, through WSL2. Source: shipwright `README.md`, Prerequisites, Platform; ai-containers `docs/contributing.md`, The rules, 3.
- **A pass on Linux says nothing about macOS.** A change that reads the machine, its files, times, names or tools, is also run on a Mac. Source: ai-containers `docs/contributing.md`, Linux green does not mean macOS green; shipwright `.github/workflows/macos.yml:3`.
- **A test does not depend on the machine it runs on.** It brings its own stand-in for what it asks the machine, a user's own git settings among them. Source: ai-containers `docs/contributing.md`, Linux green does not mean macOS green, and `docs/testing.md`, Your git configuration.
- **Never newer than Ubuntu 24.04.** AI-Containers is the environment Shipwright recommends, and its image is Ubuntu 24.04 (shipwright `README.md`, Prerequisites, Platform; ai-containers `Dockerfile:1`). Where a project states a lower minimum, that one holds. Source: the product architect, 2026-12-24.
- **The lowest version of a tool is stated in one place** (PRI-001). For AI-Containers' bash that is `bash-floor.sh`, for Shipwright its `README.md`, Prerequisites.

## Known gaps

- With Ubuntu 24.04's git, 2.43, three of Shipwright's self-test cases fail, all about partial clones (shipwright `docs/superpowers/to-fix.md`, OLD-GIT-PARTIAL).
- Shipwright's pull requests are tested on GitHub's Linux image, and on macOS where they touch a script. Both have a newer git than Ubuntu 24.04, so such a failure is not seen there.
- AI-Containers has no Mac in its CI. The run on a Mac is made by hand (ai-containers `docs/contributing.md:61`).
