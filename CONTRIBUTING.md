# Contributing to ReeveOps

Thanks for your interest in contributing. This is the org-wide contributor
guide — individual repos may override it with their own `CONTRIBUTING.md`
at the repo root (reeve does).

## License

MIT. By contributing you agree your changes ship under MIT. We will never
relicense. See `LICENSE` in the relevant repo.

## Before you open a PR

1. **Search existing issues and PRs** first. Duplicate work wastes everyone's time.
2. **Open an issue for non-trivial changes.** A quick design discussion up
   front saves a long review later.
3. **Keep PRs small and focused.** One concern per PR. Mixed refactors and
   features are hard to review and slow to land.

## What we look for

- **Tests.** New behavior ships with tests. Bug fixes ship with a
  regression test that fails before the fix.
- **Docs.** If you change behavior, update the docs in the same PR.
- **No telemetry.** Do not add analytics, phone-home, or usage tracking.
  Ever. PRs that do will be rejected. (User-facing observability is
  different: OpenTelemetry export to a *user-configured* collector is a
  feature, not telemetry.)
- **No new dependencies without justification.** Each dependency is an
  attack surface. Explain why an existing option won't work.

## Security

Found a vulnerability? **Do not open a public issue.** See
[`SECURITY.md`](SECURITY.md) for private reporting.

## Code style

- Terse and direct. Say more with less.
- Bullets over prose. No qualifier language — state the facts.
- Match existing conventions in the repo you're touching.

## AI-generated code

Welcome. Note the agent and model in the PR description so reviewers know
the context.