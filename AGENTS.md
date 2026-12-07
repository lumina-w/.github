# AGENTS.md: .github

Instructions for any AI coding agent working in this repository. What goes in
each section is in the Documentation Standard of `lumina-w/engineering-standards`
(`docs/engineering-standard/documentation-standard.md`, "AGENTS.md").

## Contents

<!-- toc -->
- [Mandatory standard](#mandatory-standard)
- [Project](#project)
- [Commands](#commands)
- [Architecture map](#architecture-map)
- [Conventions](#conventions)
- [Testing](#testing)
- [Constraints](#constraints)
- [Related repositories](#related-repositories)
<!-- tocstop -->

## Mandatory standard

Before any change, read `.agents/agent-standard.md` and follow it. It is the
Lúmina W agent standard, a byte-for-byte copy of `docs/agent-standard.md` in
`lumina-w/engineering-standards`: branches, commits, verification, collision
checks, pull requests, merging limits and documentation. Never edit the copy
here; change the canonical file and recopy it. This file adds only what is
specific to this repository and wins over the standard where they overlap.

This is a main-only repository: branches start from `main` and pull requests
go into `main`, where `automerge.yml` arms auto-merge once they are ready.

## Project

The special `.github` repository of the `lumina-w` GitHub organization, kind
tooling, product Lúmina W. GitHub reads it for the organization's public
profile (`profile/README.md`) and for the default community health files
(`SECURITY.md`, `CONTRIBUTING.md`) of every repository that has none of its
own. It holds no application code.

## Commands

There is nothing to install, build or test. This table is the only place the
commands are written; the README links here.

| Task | Command |
|---|---|
| Tables of contents | `python3 <engineering-standards>/scripts/docs_toc.py --fix` |
| Check tables of contents | `python3 <engineering-standards>/scripts/docs_toc.py` |

`<engineering-standards>` is a local clone of `lumina-w/engineering-standards`.

## Architecture map

| Path | What lives there |
|---|---|
| `profile/README.md` | The organization profile shown on github.com/lumina-w |
| `profile/assets/` | Images of the profile, WebP where possible |
| `SECURITY.md`, `CONTRIBUTING.md` | This repository's policies, and the organization defaults for repositories without their own |
| `.github/workflows/` | This repository's own CI and auto-merge; they never run in other repositories |
| `.agents/agent-standard.md` | Verbatim copy of the agent standard |

## Conventions

- The profile only says what the public sites already say (`luminaw.co`, the
  product landings and their `llms.txt`). Product descriptions come from
  `rules/repo-metadata.json` in `lumina-w/engineering-standards` and from
  those sites.
- Brand colour of badges and accents: `#407bff`.
- Images are the English Open Graph images of `wavival/wavival.dev`
  (`public/images/og-*-en.webp`), copied into `profile/assets/` rather than
  hotlinked, so the profile does not break when a site changes a path.

## Testing

No test suite: the repository holds Markdown, images and workflow callers.
The pull request checks are the tests: `commitlint`, `pr-title`, `gitleaks`
and the docs table of contents check.

## Constraints

- Language of end-user-facing text: English.
- Everything here is public and becomes visible to everyone on merge. Never
  add pricing, internal URLs, internal tooling, roadmaps or secrets.
- A file added at the root, in `docs/` or in `.github/` with a community
  health file name (`SUPPORT.md`, `CODE_OF_CONDUCT.md`, issue templates)
  becomes the default of every repository without its own. Write it for the
  whole organization, not just this repository.
- Reusable workflows called with `uses:` belong in
  `lumina-w/engineering-standards`, not here.

## Related repositories

| Repository | What crosses between them |
|---|---|
| `engineering-standards` | Shared workflows (pinned tag), templates, `repo-metadata.json`, the agent standard copy |
| `luminaw-page` | The public company description |
| `wavival/wavival.dev` | English images of the profile |
| `terracore-page`, `okroot-page`, `mikairo-page`, `blog-w` | Public product descriptions and links shown in the profile |
