# Security policy

## Reporting a vulnerability

**Do not open a public GitHub issue for security reports.**

Use GitHub's private vulnerability reporting. Every repo in the org has a
"Report a vulnerability" button under **Security → Advisories**. Example for
reeve: <https://github.com/reeveops/reeve/security/advisories/new>.

Expect an acknowledgement within 72 hours. We aim to triage and respond
with a remediation plan within 7 days of acknowledgement.

## Scope

**In scope:**

- Source code, release binaries, and GitHub Actions published by this org.
- Anything involving credential exchange, token handling, or privilege
  escalation.
- Redaction / secret-handling pipelines — a bypass that leaks secrets is in
  scope.
- Supply-chain controls: release signing, checksums, provenance.

**Out of scope:**

- Vulnerabilities in third-party dependencies (report upstream; we track
  via Renovate / Dependabot).
- Social engineering, phishing, physical attacks.
- DoS against GitHub APIs via configured behavior.
- User-side misconfiguration that doesn't violate documented invariants.

## Posture

- **Zero-trust auth by default.** Federated credentials (OIDC, WIF,
  Azure federated) over long-lived secrets.
- **No telemetry.** We do not phone home. Ever. reeve can emit
  OpenTelemetry traces and metrics — but only to a collector *you*
  configure. Nothing reaches us.
- **Fork PR deny-by-default.** Untrusted PRs get dry-run-only credentials.
- **Release signing.** Binaries and checksums are cosign-signed.
- **Vulnerability scanning on every PR** (govulncheck, gosec,
  dependency-review).

## Supported versions

Only the latest release line receives security fixes. Fixes ship as a new
release, not as backports. Per-commit edge builds are signed but unversioned
— not for production.

## Coordinated disclosure

We prefer coordinated disclosure with a 90-day default embargo. If the issue
is actively exploited, we ship a fix as soon as practical and coordinate
timing with the reporter.

We do not currently offer a bug bounty. Acknowledgement in release notes and
the security advisory is offered with the reporter's consent.