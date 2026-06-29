# Treackerdesk Releases — Enterprise Monitoring System

This repository contains release documentation, guidelines, and changelog conventions for Treackerdesk — an enterprise-grade monitoring and incident management system. This README outlines the release process, versioning, upgrade and rollback procedures, security practices, and how teams should publish and consume releases.

## Overview

Treackerdesk releases follow a predictable, auditable, and secure process suitable for enterprise deployments. Releases include binaries, Docker images, Helm charts, migration scripts, and release notes. Each release should be traceable to a git tag and CI artifacts.

## Versioning

We use Semantic Versioning (SemVer): MAJOR.MINOR.PATCH

- MAJOR: incompatible API changes or fundamental architectural shifts.
- MINOR: backward-compatible feature additions.
- PATCH: backward-compatible bug fixes and security patches.

Tag format: `vMAJOR.MINOR.PATCH` (e.g., `v2.4.1`).

## Release Types

- Stable Release: Official release suitable for production.
- Hotfix Release: Urgent security or critical bug patch; follows PATCH or accelerated MAJOR/MINOR as required.
- Long-Term Support (LTS): Selected stable release with extended support window.
- Pre-release (alpha/beta/rc): For testing new features; not recommended for production.

Pre-release tag examples: `v2.5.0-rc.1`, `v2.6.0-beta.2`.

## Release Artifacts

Each release must include:

- Git tag (e.g., `v2.4.1`).
- Release notes (human-readable and machine-parsable). Prefer both a Markdown `CHANGELOG.md` and a release description on GitHub releases.
- Docker images (tagged with the release version and digest).
- Helm chart and values files (if applicable), with chart version matching minor/patch.
- Migration scripts and DB schema diffs with checksums.
- Checksums and signatures for binary artifacts (SHA256 and optional GPG signature).

## Release Process

1. Branching:
   - Development occurs on feature branches merged into `develop` (if used).
   - Release branches (e.g., `release/2.4`) may be cut for stabilization.
2. CI/CD:
   - All artifacts must pass automated tests, security scans, and integration tests.
   - CI should produce images, charts, and binary artifacts with reproducible build metadata.
3. Tagging:
   - Create a signed git tag `vMAJOR.MINOR.PATCH` pointing to the release commit.
4. Publishing:
   - Push Docker images to the enterprise registry with immutable tags and digests.
   - Publish Helm charts to the chart repository.
   - Create a GitHub release with release notes and attach artifacts.
5. Announce:
   - Notify stakeholders via release channels (email, Slack, release notes portal).

## Release Notes Format

Each release note entry should contain:

- Title: Short summary
- Type: `Added`, `Changed`, `Fixed`, `Security`, `Deprecated`, `Removed`
- Description: One or two sentences explaining the change
- Migration: If applicable, list required migration steps or DB changes
- Upgrade impact: Downtime, config changes, or rolling-upgrade compatibility

Example entry:

- Fixed: Resolve memory leak in watcher service — reduces OOM crashes in large clusters. Migration: none. Impact: rolling update, no downtime.

## Changelog (Recommended)

Maintain a top-level `CHANGELOG.md` using Keep a Changelog style. Include sections for unreleased and per-version notes.

## Compatibility Matrix

Document compatibility across components and dependencies (Agents, Server, DB):

| Component | Supported Versions |
|---|---|
| Treackerdesk Server | 2.4.x, 2.5.x (LTS: 2.4.x) |
| Agent | 1.8.x - 2.5.x |
| PostgreSQL | 12 - 15 |
| Helm | 3.7+ |

(Adjust matrix per release.)

## Upgrade Policy & Procedure

- Read release notes and migration steps before upgrading.
- Test upgrades in staging that mirrors production (same scale/settings).
- Backup databases and configuration before applying migrations.
- Use rolling upgrades where possible: drain agents, update server components, then restore load.
- Monitor metrics and logs during and after upgrade for regressions.

Upgrade example:

1. Backup DB: `pg_dump --format=custom ...`
2. Apply DB migrations on a single node and verify.
3. Upgrade server components and start in maintenance mode if necessary.
4. Gradually restart agents and verify connectivity.

## Rollback Strategy

- Keep backups and prior-version artifacts available.
- Rollback DB changes only if reversible; prefer forward-compatible migrations.
- If rollback requires DB schema downgrade, evaluate data incompatibilities and restore from pre-upgrade backups.

## Security & Patch Policy

- Critical security patches should be published within 48 hours of verification.
- Each security release must include a CVE reference if applicable and a clear remediation path.
- All releases must pass SCA (Software Composition Analysis) and vulnerability scans.

## Release Cadence

- Patch releases: as-needed (bugs, security).
- Minor releases: every 4–8 weeks depending on features and backlog.
- Major releases: every 6–12 months or as required by breaking changes.

## Automation & CI Recommendations

- Use reproducible builds with deterministic timestamps and version metadata.
- Embed build metadata into artifacts: git commit, tag, build date, CI run ID.
- Automate signing, uploading, and publishing steps to reduce human error.

## How to Report Issues and Request Features

- Open issues in the repository with labels: `bug`, `security`, `feature`.
- For security-sensitive issues, follow responsible disclosure: do not open a public issue; contact security@yourcompany.example or use the private security reporting channel.

## Contributing Release Notes

- Contributors should add clear, concise notes for their changes in pull request descriptions using the release note template.
- The release manager compiles PR-level notes into a consolidated release notes document.

## Example Release Checklist

- [ ] All tests passed in CI
- [ ] Security scans: no critical vulnerabilities
- [ ] Tag created and signed
- [ ] Artifacts published (images, charts)
- [ ] Release notes drafted and approved
- [ ] Stakeholders notified

## Contact & Support

For enterprise support, contact: support@yourcompany.example

For release management questions: releases@yourcompany.example

## License

Include license information for release artifacts if different from repository license. If not, reference the repository LICENSE file.

---

This README is meant to be a canonical guide for publishing and consuming Treackerdesk releases in enterprise environments. Update this document with organization-specific processes, registry URLs, and support contacts.
