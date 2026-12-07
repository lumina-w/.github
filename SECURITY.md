# Security policy: lumina-w

This is the security policy of the `.github` repository and the default policy
of every `lumina-w` repository that has no `SECURITY.md` of its own. A
repository's own policy always wins over this one.

## Contents

<!-- toc -->
- [Reporting a vulnerability](#reporting-a-vulnerability)
- [Scope](#scope)
- [Supported versions](#supported-versions)
- [What to expect](#what-to-expect)
- [Safe harbor](#safe-harbor)
<!-- tocstop -->

## Reporting a vulnerability

Report it privately through GitHub private vulnerability reporting, in the
**Security** tab of the affected repository:
`https://github.com/lumina-w/<repository>/security/advisories/new`. For this
repository, use
[this form](https://github.com/lumina-w/.github/security/advisories/new).
Do not open a public issue, pull request or discussion about it.

Include what is affected, how to reproduce it and what an attacker could do
with it. A working proof of concept helps; keep it to what is needed to show
the problem.

## Scope

In scope:

- The code on the default branch of the affected `lumina-w` repository.
- The public sites and apps that repository serves, such as
  https://luminaw.co, https://terracoreapp.co, https://okroot.co and
  https://mikairo.co with their `app.` subdomains.

Out of scope:

- Third-party services and libraries (report those to their maintainers).
- Social engineering, physical attacks and denial of service.
- Output of automated scanners without a working proof.

## Supported versions

For deployed repositories, only what is deployed from the latest release is
supported. For libraries and tooling, the latest minor version of each
supported major version receives security fixes. This repository has no
versions: its default branch is what GitHub serves.

## What to expect

- Acknowledgement within 3 business days.
- A first assessment, with severity and next steps, within 10 business days.
- Fixes within the vulnerability targets of the Lúmina W Engineering
  Standard, and a note in the advisory once released.

Days and times are in Colombia time (`America/Bogota`, UTC-5).

## Safe harbor

Good-faith research that stays within the scope above, avoids privacy
violations and service disruption, and is reported privately will not be
pursued.
