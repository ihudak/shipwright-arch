---
id: PRI-001
title: "State each fact once, and point to it from everywhere else"
type: principle
status: active
tags: [documentation, maintenance]
sources:
  - "shipwright CLAUDE.md, Editing discipline"
  - "ai-containers bash-floor.sh:14"
  - "SHIP-1-AD1"
  - "SHIP-1-AD13"
  - "SHIP-1-AD14"
---
# PRI-001: State each fact once, and point to it from everywhere else

**Rule:** A fact has one home; every other place points to it, or a check proves that the copy still agrees.

## Why

Copies drift apart, and nobody can tell which one is right. Shipwright has it as *Re-measure in one place and cite it everywhere else*: instructions that give a wrong answer are worse than none, because the next reader trusts them (`CLAUDE.md`, Editing discipline).

## In practice

- AI-Containers declares its lowest bash version in `bash-floor.sh` "and nowhere else", and a test fails when a second place declares one (`bash-floor.sh:14`).
- Where a copy cannot be avoided, a check compares it. Shipwright's five workflow plugins each ship their own copy of a few scripts, and CI fails when a copy differs (`.github/workflows/validate-catalog.yml:415`).
- A design cites the id of a rule from this repository instead of repeating its text (ADR-0001, Consequences).
- Whether a version is released is saved only in `releases/<version>.md` at the top of the specs repository, beside `specifications/`, where the file name is the version in lower case without a leading `v`. The file says either "not released yet", and then holds nothing that differs between two runs that write it, or "released" with the date (SHIP-1-AD1).
- One program in the plugin `docs-workflows` is the only writer of the files in `releases/`, of the heads and markers in `release-notes.md`, and of the pages, lists and feature files of *What's new*; an agent writes the text of a note and nothing else of these. It is also the only reader of a release, an announce choice and the state of a note, and every command that needs to know what is released or held back asks it. The lines of a note's head that others read today, such as the stage for `/dev-workflows:ready`, keep their form (SHIP-1-AD14).
- Everything Shipwright knows about a release note stands in the note's own hidden head, with the time of its last change (SHIP-1-AD13).

## Known gaps

- Shipwright does not save yet which versions are released or whether a note is announced, and has no program that answers either. An agent still writes the head of a note and its *superseded* marker (SHIP-1-AD1, SHIP-1-AD14; looked for in shipwright `plugins/` at f9ac20e58).
