# .github

Special repository of the `lumina-w` GitHub organization.

## Contents

<!-- toc -->
- [Current state](#current-state)
- [What GitHub uses this repository for](#what-github-uses-this-repository-for)
- [What does not belong here](#what-does-not-belong-here)
- [Next steps](#next-steps)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
<!-- tocstop -->

## Current state

What exists today:

| Path | What it is |
|---|---|
| `profile/README.md`, `profile/assets/` | The organization profile, shown on github.com/lumina-w |
| `SECURITY.md` | Security policy of this repository and default of every repository without its own |
| `CONTRIBUTING.md` | Contributing guide of this repository and default of every repository without its own |
| `AGENTS.md`, `CLAUDE.md`, `.agents/agent-standard.md` | Instructions for AI agents, per the agent standard |
| `LICENSE` | Proprietary, all rights reserved |
| `CHANGELOG.md` | Changes to this repository |
| `.github/workflows/` | This repository's own checks and auto-merge |

The workflows run only here, all from
`lumina-w/engineering-standards@v1.6.0`:

| Workflow | What it does |
|---|---|
| `commitlint.yml` | Checks every pushed commit against `.commitlintrc.json` |
| `pr-title.yml` | Checks the pull request title |
| `gitleaks.yml` | Scans the changes for secrets |
| `docs-check.yml` | Checks the tables of contents of every Markdown file |
| `automerge.yml` | Arms merge-commit auto-merge on every ready pull request into `main`, through the `lumina-w-automerge` GitHub App |

This is a main-only repository: `main` is protected, changes arrive by pull
request with merge commits only (see `rules/main-only.json` in
`lumina-w/engineering-standards`) and merge themselves once the required
checks pass. How to contribute is in [CONTRIBUTING.md](/CONTRIBUTING.md);
the commands are in [AGENTS.md](/AGENTS.md#commands).

## What GitHub uses this repository for

By GitHub convention, a public repository named `.github` in an organization
provides organization-wide defaults. `profile/README.md`, `SECURITY.md` and
`CONTRIBUTING.md` exist today:

| Path | What GitHub does with it |
|---|---|
| `profile/README.md` | Shown on the organization's public profile page (github.com/lumina-w). |
| `.github/ISSUE_TEMPLATE/`, with an optional `config.yml` | Default issue forms and templates for every repository of the organization that has none of its own. |
| `.github/pull_request_template.md` | Default pull request body for repositories without their own template. |
| `CONTRIBUTING.md` | Default contributing guidelines, linked when someone opens an issue or pull request. |
| `CODE_OF_CONDUCT.md` | Default code of conduct. |
| `SECURITY.md` | Default security policy: how to report a vulnerability. |
| `SUPPORT.md` | Default pointers to where to get help. |
| `GOVERNANCE.md` | Default description of how the projects are governed. |
| `FUNDING.yml` (in `.github/`) | Default sponsor button. |
| `workflow-templates/` | Starter workflows offered in the Actions tab of the organization's repositories. |

How the defaults behave:

- The community health files (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `SECURITY.md`, `SUPPORT.md`, `GOVERNANCE.md`) can live at the root of this
  repository, in `docs/` or in `.github/`.
- A repository's own file always wins. A default only applies to a repository
  that does not have that file in its root, `docs/` or `.github/` folder.
- Defaults are not copied into the other repositories and do not show up in
  their file trees or clones.
- For the defaults to apply, this repository must stay public. Anything added
  here is visible to everyone.

## What does not belong here

- Reusable CI/CD workflows called with `uses:`. They are kept in a separate
  repository of the organization.
- Anything private: internal product information, secrets, internal hostnames
  or member-only documentation.

## Next steps

Nothing is planned yet. When the organization decides to add issue or pull
request templates or other community health files, they go in the paths listed above and this README is
updated to list what exists. The profile is public: it only carries what the
public sites already say.

## Contributing

See [CONTRIBUTING.md](/CONTRIBUTING.md).

## Security

See [SECURITY.md](/SECURITY.md).

## License

Proprietary, all rights reserved. See [LICENSE](/LICENSE).
