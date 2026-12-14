# Security Policy

## Supported Versions

The following versions of text2datauri are currently supported with security
updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.13.x  | :white_check_mark: |

## Reporting a Vulnerability

**For security vulnerabilities, please use private disclosure:**

1. **Preferred:** Report via [GitHub Security Advisories](https://github.com/mobilemind/text2datauri/security/advisories/new)
   - This allows for private, coordinated disclosure
   - You'll receive credit for the discovery
   - We can work together on a fix before public disclosure

2. **Alternative:** If you cannot use GitHub Security Advisories, create a
private issue or email the maintainer directly (see package.json for contact
info)

**Please do not report security vulnerabilities via public GitHub issues** as
this may put users at risk before a fix is available.

### What to Include

When reporting a vulnerability, please include:

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if you have one)

### Response Timeline

- **Initial Response:** Within 48 hours
- **Status Update:** Within 7 days
- **Fix Timeline:** Depends on severity, but typically within 30 days for
  high/critical issues

## Maintainer Security Practices

To ensure the integrity of published packages:

- **2FA Required:** All package maintainers must enable two-factor
  authentication on their npm accounts
- **Publishing:** Packages are published from GitHub Actions with npm
  provenance attestation for supply chain transparency
  - Automated publishing via GitHub Releases (on: release)
  - Uses OIDC-based trusted publishing (no long-lived tokens required)
  - Short-lived, workflow-specific credentials generated per-publish
  - Provenance attestation automatically generated via trusted publishing
  - Published packages can be verified with:
    `npm view text2datauri@<version> --json`
- **Signed Commits:** Commits to the main branch must be signed
- **Code Review:** Changes go through a pull request (see the branch rules)
- **Zero Production Dependencies:** This package has zero production
  dependencies, eliminating dependency-based vulnerabilities
- **Dependency Monitoring:** Dependabot enabled to monitor for any future
  dependencies or peerDependency issues
- **OIDC Authentication:** npm publishing uses OpenID Connect for
  authentication, eliminating token management overhead
- **Lockfile Integrity:** npm ci validates package-lock.json integrity (fails
  if corrupted or mismatched)
- **Script Protection:** npm lifecycle scripts (preinstall, postinstall,
  prepare) are disabled via `.npmrc` to prevent supply chain attacks from
  compromised dependencies

### Releases

Published releases are immutable, and version tags cannot be moved or deleted.
To correct a bad release, publish a new patch version.
See [RELEASING.md](RELEASING.md) for the release steps.

### Branch Protection Rules

The `main` branch has these rules:

- Changes go through a pull request with one approving review from a code owner.
- Commits must have verified signatures.
- These checks must pass on a branch that is up to date with `main`:
  - `Analyze (javascript)`: CodeQL security analysis
  - `Lint Code Base`: code quality and style checks
  - `CI Tests Complete`: build and test across Node.js versions
- Code quality errors block merging.

Force pushes to `main` and deleting `main` are blocked for everyone, including
administrators.

The project has a single maintainer, so administrators can bypass the other
rules, but only when merging a pull request, not by pushing directly to `main`.

### Repository Settings

- **Dependabot:** alerts and security update pull requests
- **Secret scanning:** with push protection
- **Private vulnerability reporting:** via GitHub Security Advisories
- **Immutable releases:** published release assets and tags cannot be changed
- **Tag rules:** version tags cannot be moved or deleted, with no bypass
- **Actions:** only selected actions, pinned to full commit SHAs
- **Actions token:** read-only by default, and cannot approve pull requests
