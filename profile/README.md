<p align="center">
  <img src="https://raw.githubusercontent.com/reeveops/reeve/master/docs/logo.svg" alt="ReeveOps" width="120" height="120">
</p>

<h1 align="center">ReeveOps</h1>

<p align="center">
  Infrastructure tooling that runs in your CI and stores data in your bucket.<br>
  No control plane. No accounts. Nothing phones home.
</p>

<p align="center">
  <a href="https://reeveops.net">Website</a> ·
  <a href="https://github.com/reeveops/reeve/blob/master/docs/getting-started.md">Get started</a> ·
  <a href="https://github.com/reeveops/reeve/tree/master/docs">Docs</a> ·
  <a href="https://reeveops.net/#roadmap">Road to v1.0</a>
</p>

## Reeve

[**Reeve**](https://github.com/reeveops/reeve) previews Pulumi, Terraform, and OpenTofu changes in a pull request comment. Your team reviews the plan. Reeve applies it after approvals and checks pass.

- **Plan on the PR.** Each push updates one comment with the changes per stack.
- **Apply behind a gate.** `/reeve apply` runs only when approvals, checks, and locks allow it.
- **Ask why.** `/reeve explain` shows every gate and the reason it passed or failed.
- **Keep the record.** Locks, saved plans, and audit records live in a bucket you own.

Reeve is one binary in your CI. It works on GitHub today.

```bash
brew install reeveops/tap/reeve
```

Reeve is in beta and moving to release candidates. See the [road to v1.0](https://reeveops.net/#roadmap) for what is shipped, in progress, and planned.

## Repositories

| Repository | Contents |
| --- | --- |
| [reeve](https://github.com/reeveops/reeve) | The Reeve CLI, GitHub Action, and docs |
| [reeve-test](https://github.com/reeveops/reeve-test) | Playground with sample stacks for each engine |
| [tap](https://github.com/reeveops/tap) | Homebrew tap |
| [reeveops.github.io](https://github.com/reeveops/reeveops.github.io) | Source for [reeveops.net](https://reeveops.net) |

## Principles

- **You own the data.** Reeve writes to your bucket and sends telemetry only to your OpenTelemetry collector. Nothing reaches us.
- **MIT licensed.** The license will not change.
- **Explicit rules.** Every gate decision has a reason you can read.
- **Local first.** You can run what CI runs on your own machine.
