---
id: REF-001
title: "Shipwright inside an AI-Containers container"
type: reference-architecture
status: active
tags: [ai-containers, shipwright, containers, environment]
sources:
  - "ai-containers docs/configuration.md, variables table"
  - "ai-containers docs/security.md, Security model (restricted mode)"
  - "shipwright README.md, Prerequisites"
  - "SHIP-1-AD4"
  - "SHIP-1 ARD § Stack & invariants"
---
# REF-001: Shipwright inside an AI-Containers container

AI-Containers is the environment Shipwright recommends, and neither needs the other to work: Shipwright also runs directly on a person's machine, and AI-Containers runs other agents too (shipwright `README.md`, Prerequisites, Platform; ai-containers `README.md:3`). This page describes where the two meet. A design that changes one side of it names what the other side has to do.

## The picture

```mermaid
flowchart LR
    subgraph host ["The person's machine"]
        code["Code repositories"]
        specs["Specs repository"]
        arch["Architecture repository"]
        docs["Documentation repository"]
    end
    subgraph box ["AI-Containers container"]
        claude["Claude Code with the Shipwright plugins"]
        ws["/workspace"]
        wspecs["/workspace/specs"]
        warch["/workspace/architecture"]
        wdocs["/workspace/docs"]
    end
    code --> ws
    specs -- "read and write" --> wspecs
    arch -- "read only" --> warch
    docs -- "read only" --> wdocs
    ws --- claude
    wspecs --- claude
    warch --- claude
    wdocs --- claude
```

## What the container gives Shipwright

| Variable | Folder in the container | Access by default | What Shipwright does with it |
|---|---|---|---|
| `SPECS_PATH` | `/workspace/specs` | read and write | Keeps the requirements, specifications and designs, with their costs and feedback |
| `ARCHITECTURE_REPO_PATH` | `/workspace/architecture` | read only | Reads this repository to check designs against it |
| `DOCS_PATH` | `/workspace/docs` | read only | Reads the product's documentation; the `docs-workflows` commands also write it |
| `REPOS_PATH` | `/workspace` | as each repository is attached | Finds the code repositories |

Source: ai-containers `docs/configuration.md`, variables table; shipwright `README.md`, the environment variables.

- **Commands that write a read-only repository need it writable.** `/product-workflows:init-architecture`, `/product-workflows:promote-decisions` and `/product-workflows:apply-decisions` write this one, and the `docs-workflows` commands a documentation repository. In a container, attach it with the `:rw` suffix, or start in it (ai-containers `docs/configuration.md`, variables table).
- **A repository's git hooks and configuration are read only** in a container, because the git on the person's own machine runs what they hold (ai-containers `docs/security.md`, Security model, item 8). A feature that has to change either one says so, and says how to do it on the host.
- **In restricted mode, which is not the default, the network is closed** except for DNS lookups and the addresses on the list (ai-containers `docs/security.md`, Security model, items 1 and 5). GitHub is on it in every image. A feature that reaches a new address needs that address on the project's own list, or on a component's list in AI-Containers where every project needs it (the same page, Allowlist structure).

## The main tools Shipwright needs, and where they come from

| Tool | Shipwright needs | The image has |
|---|---|---|
| git | 2.23; 2.31 with a git filter such as Git LFS; 2.43 for session-branch mode; a newer one than 2.23, which `README.md` does not name yet, to make a *What's new* page from the default branch of the specs with the run's own commit merged into it; where git cannot compute that merge, or it has a conflict, the run saves what it changed in the specs, changes no page and says why (SHIP-1-AD4) | Ubuntu 24.04's, 2.43 |
| bash | 5 | Ubuntu 24.04's, 5.2 |
| Python | 3.11 | installed through pyenv |
| jq | for the status line and `/workflows-core:diagnose-session` | yes |
| gh | recommended, to open pull requests | with the `github-cli` component |
| vale and mkdocs | for `/docs-init` | each with its own component |
| glab | optional, for GitLab | no |

Source: shipwright `README.md`, Prerequisites, Tools on your `PATH`; ai-containers `Dockerfile:1`, `Dockerfile:30` and `Dockerfile:387`, `bash-floor.sh:11`, `docs/components/README.md:110`.

## What a change has to keep

The first two are new with this page, from the product architect, 2026-12-24, and so are the two sentences above that ask a design or a feature to say something. The third is in shipwright `README.md`, Prerequisites, Platform.

- **A variable or a folder in the first table changes in both projects**, AI-Containers first: Shipwright's `/workspace` default for `REPOS_PATH` rests on it.
- **A higher minimum version in Shipwright** is checked against the image first. Where the image is older, AI-Containers changes before Shipwright does.
- **Shipwright keeps working outside a container.** Nothing in it may take `/workspace` for granted where a variable says otherwise.

## Known gaps

- A path exported in the person's shell profile wins over the one a project's container sets (ai-containers `README.md`, First, three decisions). Nothing warns when a container so gets the specs repository of another project.
- glab is not in the image. The `gitlab` component only opens the network for GitLab.com (ai-containers `docs/components/bitbucket-gitlab.md:8`).
- Shipwright does not make a *What's new* page from the default branch of the specs with the run's own commit merged into it yet (SHIP-1-AD4). The *Prerequisites* of its `README.md` have to name the git version this needs, and say that without it a run saves the note and changes no page, and do neither yet (SHIP-1 ARD § Stack & invariants). Looked for in shipwright `plugins/docs-workflows/` and `README.md:48` at f9ac20e58.
