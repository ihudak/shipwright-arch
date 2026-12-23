---
id: STD-TEST-001
title: "A fix comes with a test that failed without it"
type: standard
status: active
tags: [testing, ai-containers, shipwright]
sources:
  - "ai-containers docs/contributing.md, The rules, 1"
  - "ai-containers tests/test-lint-empty-corpus.sh:2"
  - "shipwright scripts/reference-parts.py, docstring"
---
# STD-TEST-001: A fix comes with a test that failed without it

**Rule:** Every fix of a script comes with a test that was seen to fail without the fix and to pass with it.

## Rules

- **Seen to fail.** Somebody ran the test without the fix and saw it fail, and the pull request says so. A test that nobody has seen fail proves nothing. Source: ai-containers `docs/contributing.md`, The rules, 1, taken over for Shipwright by the product architect, 2026-12-24. AI-Containers asks it of every change, not only of a fix.
- **A check that looked at nothing does not pass.** When a check finds no files to look at, it fails. Source: ai-containers `tests/test-lint-empty-corpus.sh:2`; shipwright `scripts/reference-parts.py`, "it fails closed".

## Exceptions

- In Shipwright, a change to text that no script checks. The pull request says how it was checked instead. Source: the product architect, 2026-12-24.

## Known gaps

- Shipwright has no such rule in its own `CLAUDE.md` yet. Its `scripts/selftests/mutants.py` shows, when somebody runs it, that tests can fail, for one group of scripts only: those behind `specs-git.py`.
