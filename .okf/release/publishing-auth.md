---
type: Design Decision
title: Publishing auth — npm trusted publishing (OIDC), no token
description: publish.yml stores no npm credential; each of the six packages has its own trusted publisher naming the repository, publish.yml and the npm environment.
resource: https://github.com/ImperialBower/pkcore.js/blob/main/.github/workflows/publish.yml
tags: [npm, oidc, security, decision]
timestamp: 2026-12-27T00:00:00Z
---

# Overview

`publish.yml` authenticates to npm with GitHub's OIDC token (`id-token: write`)
instead of a stored `NPM_TOKEN`. A leaked token could publish a malicious
release for as long as it lived; there is now nothing in the workflow to leak.

# What each package needs

All six packages (`@imperialbower/pkcore` and the five
`@imperialbower/pkcore-<triple>`) need their own trusted publisher: repository
`ImperialBower/pkcore.js`, workflow `publish.yml`, environment `npm`, with
`npm publish` allowed. npm's default allows only `npm stage publish`, and a new
trusted publisher expires unless it publishes successfully within 2 days.

# Consequences

- Renaming `publish.yml` or the `npm` environment breaks publishing.
- A new platform target needs its first version published interactively before
  a trusted publisher can be attached.
- `napi pre-publish` cannot pass `--tag`, so the workflow sets
  `NPM_CONFIG_TAG=next` for prerelease versions.
- Provenance is automatic, for the platform packages too. Through 0.11.0 only
  the root package had it.

# Citations

[1] [CLAUDE.md — Publishing auth](../../CLAUDE.md)
