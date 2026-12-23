---
id: STD-REL-001
title: "The changelog is written before the release"
type: standard
status: active
tags: [release, changelog, ai-containers, shipwright]
sources:
  - "shipwright CLAUDE.md, Hard constraints"
  - "ai-containers docs/contributing.md, Cutting a release"
  - "ai-containers changelog-coverage.sh:5"
---
# STD-REL-001: The changelog is written before the release

**Rule:** Everything a user can notice stands in the changelog of the release that ships it, and the changelog is written before that release goes out.

## Rules

- **In Shipwright, before the merge.** What is on `main` is what users install, so a pull request with a change users can notice brings a dated changelog section with it (shipwright `CLAUDE.md`, Hard constraints, *Date every Unreleased section before it reaches main*), and the plugin's new version. Source of the second half: the product architect, 2026-12-24.
- **In AI-Containers, before the tag.** The section for a version is merged before the tag is pushed. A tag without one fails, and no release is published. Source: ai-containers `docs/contributing.md`, Cutting a release.
- **Written for the user.** It says what changes for them and what they have to do, not which files changed. Source: the product architect, 2026-12-24.

## Exceptions

- A change nobody outside the project can notice, such as one to a test or a plan. Source: the product architect, 2026-12-24. AI-Containers measured a rule without this exception, and it complained about roughly half of all merges (`changelog-coverage.sh:5`).

## Known gaps

- Shipwright's check for an undated section runs only on the push that publishes it, so it reports the mistake and does not prevent it (shipwright `CLAUDE.md`, Hard constraints).
