---
id: PRI-003
title: "Give each part only the access its job needs"
type: principle
status: active
tags: [security]
sources:
  - "ai-containers docs/security.md, Security model (restricted mode), items 1, 2 and 6"
  - "shipwright .github/workflows/acli-drift.yml:27"
---
# PRI-003: Give each part only the access its job needs

**Rule:** Every part starts with no access and gets only what its job needs.

## Why

An agent makes mistakes and can be misled. What it cannot reach, it cannot damage or give away.

## In practice

- In restricted mode the container refuses every network address that is not on the list, DNS lookups aside, and the agent's shell loses the rights to change that (ai-containers `docs/security.md`, Security model, items 1 and 2).
- The files that start the container are read only inside it (the same section, item 6).
- Shipwright's check for a changed `acli` starts with no permissions, and each of its jobs names the ones it uses (`.github/workflows/acli-drift.yml:27`).
- Each agent in Shipwright lists the tools it may use, in the `tools:` line of its file.
- New with this page, from the product architect, 2026-12-24: a design that adds an agent, a folder or a token names the access it needs, and why less would not do.

## Known gaps

- A container starts with an open network unless its project sets `restricted` (ai-containers `docs/configuration.md`, `SANDBOX_MODE`).
- The other GitHub workflows of the projects give their jobs read access to the repository as a whole, or name no permissions at all (shipwright `.github/workflows/validate-catalog.yml`).
