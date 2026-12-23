---
id: PRI-004
title: "Measure before deciding, and keep the measurement with the decision"
type: principle
status: active
tags: [decisions]
sources:
  - "shipwright CLAUDE.md, Editing discipline"
  - "ai-containers changelog-coverage.sh:5"
---
# PRI-004: Measure before deciding, and keep the measurement with the decision

**Rule:** Before building a fix or a rule, count whom it concerns, and write the number and how it was found next to the decision.

## Why

A problem that sounds serious can concern nobody, and a sensible-sounding rule can be wrong half the time. Shipwright asks for the count first: which trees, which users, which states (`CLAUDE.md`, Editing discipline, *Measure the population a fix serves*).

## In practice

- AI-Containers wanted to ask for a changelog entry in every pull request. Measured on 43 merges, that rule would have complained about roughly twenty, most of them tests that the project sums up at release time, so it became a report before each release instead (`changelog-coverage.sh:5`).
- "Nobody" is a valid result. What then gets corrected is the claim that made the problem look real, not everything that relies on it (shipwright `CLAUDE.md`, the same place).
- Something new also concerns nobody yet. That is no reason to leave out its error handling.
