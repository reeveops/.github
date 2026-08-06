<p align="center">
  <img src="https://raw.githubusercontent.com/reeveops/reeve/master/docs/logo.svg" alt="ReeveOps" width="120" height="120">
</p>

# ReeveOps

Self-hosted infrastructure tooling. No SaaS. No telemetry. No accounts.

## Projects

| Project | Description |
| ------- | ----------- |
| [**reeve**](https://github.com/reeveops/reeve) | PR-native, self-hosted GitOps orchestrator for Pulumi, Terraform, and OpenTofu. Drop a binary in CI — plans on PRs, gates applies behind approvals and locks, detects drift. You own every arrow. |
| [**tap**](https://github.com/reeveops/tap) | Homebrew tap. `brew install reeveops/tap/reeve` |

## Principles

- **You own everything.** No control plane. No vendor backend. No phone-home.
  Observability is yours too: reeve emits OpenTelemetry to *your* collector.
  Nothing ever reaches us.
- **MIT, forever.** Not a pivot-later license. Full stop.
- **Explicit over clever.** When a rule fires, you can ask "why?" and get a trace.
- **Local-first.** Every CI behavior reproducible on a laptop in seconds.

---

**New to reeve?** Read the [getting started guide](https://github.com/reeveops/reeve/blob/master/docs/getting-started.md) — zero to PR comment in 10 minutes.
