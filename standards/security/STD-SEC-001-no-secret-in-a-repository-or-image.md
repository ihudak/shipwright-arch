---
id: STD-SEC-001
title: "No secret in a repository, an image or a log"
type: standard
status: active
tags: [security, secrets, ai-containers, shipwright]
sources:
  - "ai-containers Dockerfile:94"
  - "ai-containers AGENTS.md, Commands"
  - "ai-containers docs/security.md, GitHub tokens at runtime"
  - "shipwright plugins/dev-workflows/references/code-handoff.md, the secret scan"
---
# STD-SEC-001: No secret in a repository, an image or a log

**Rule:** A password, a token or a key is never written into a repository, a container image, an address or a log.

## Rules

- **Building an image.** A token reaches the build as a build secret, which leaves nothing in the image. Source: ai-containers `Dockerfile:94`.
- **Never in a git address.** git prints addresses in some of its error messages, so a token in one ends up in a log. It is handed over by a credential helper, and an address that is shown has every credential removed first. Source: ai-containers `AGENTS.md`, Commands, on `GITHUB_TOKEN`; shipwright `plugins/workflows-core/skills/origin-url/SKILL.md`.
- **The general GitHub tokens stay outside a container.** `GITHUB_TOKEN` and `GH_TOKEN` are not passed in even when the person has them set. `GITHUB_PERSONAL_ACCESS_TOKEN` and the container group's own `gh` login are. Source: ai-containers `docs/security.md`, GitHub tokens at runtime.
- **A commit Shipwright makes in a code repository is scanned first.** A scan that could not run is reported, and does not stop the commit. Source: shipwright `plugins/dev-workflows/references/code-handoff.md`, the secret scan.
- **What a security scan finds stays in the specs repository, which is private.** Both code repositories and this one are public. Source: the product architect, 2026-12-24.

## Known gaps

- What Shipwright's commands commit in a specs, a documentation or an architecture repository is not scanned.
- Shipwright's own pull requests are checked by GitGuardian, which is not a required check.
