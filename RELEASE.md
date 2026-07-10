# Release Process

This document describes how **oldwest-github-actions** is released.

## Versioning

We use [Semantic Versioning](https://semver.org/):

- **MAJOR** — incompatible API changes
- **MINOR** — backward-compatible features
- **PATCH** — backward-compatible bug fixes

## Release Cadence

| Track | Cadence | Audience |
|-------|---------|----------|
| Nightly | Daily | Developers |
| Preview | Bi-weekly | Early adopters |
| Stable | Monthly (post-1.0) | Production |

## Release Steps

1. Ensure `main` is green (CI, security scans)
2. Update `CHANGELOG.md` with release notes
3. Create release PR: `release/vX.Y.Z`
4. Maintainer approval and merge
5. Tag `vX.Y.Z` — triggers [release workflow](.github/workflows/release.yml)
6. GitHub Release published with auto-generated notes
7. Announce in [oldwest-community](https://github.com/oldwest/oldwest-community)

## Branch Strategy

```
main          ─── stable development
release/X.Y   ─── release stabilization
hotfix/*      ─── critical patches
```

## Artifacts

Release artifacts (binaries, containers, npm packages) are published per repository configuration. See CI workflows for publish targets.

## Rollback

Document rollback steps in each release notes. Critical regressions trigger a patch release within 24 hours.

## Sign-off

Release manager must be listed in [MAINTAINERS.md](MAINTAINERS.md).
