---
id: PRI-001
title: "State each fact once, and point to it from everywhere else"
type: principle
status: active
tags: [documentation, maintenance]
sources:
  - "shipwright CLAUDE.md, Editing discipline"
  - "ai-containers bash-floor.sh:14"
---
# PRI-001: State each fact once, and point to it from everywhere else

**Rule:** A fact has one home; every other place points to it, or a check proves that the copy still agrees.

## Why

Copies drift apart, and nobody can tell which one is right. Shipwright has it as *Re-measure in one place and cite it everywhere else*: instructions that give a wrong answer are worse than none, because the next reader trusts them (`CLAUDE.md`, Editing discipline).

## In practice

- AI-Containers declares its lowest bash version in `bash-floor.sh` "and nowhere else", and a test fails when a second place declares one (`bash-floor.sh:14`).
- Where a copy cannot be avoided, a check compares it. Shipwright's five workflow plugins each ship their own copy of a few scripts, and CI fails when a copy differs (`.github/workflows/validate-catalog.yml:415`).
- A design cites the id of a rule from this repository instead of repeating its text (ADR-0001, Consequences).
