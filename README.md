# .github

Organization-wide defaults and profile for the [reeveops](https://github.com/reeveops) GitHub organization.

## What lives here

| Path | Purpose |
| ---- | ------- |
| `profile/README.md` | Landing page rendered on [github.com/reeveops](https://github.com/reeveops) |
| `CONTRIBUTING.md` | Org-wide contributor guide (repos without their own inherit this) |
| `SECURITY.md` | Org-wide security policy |
| `PULL_REQUEST_TEMPLATE.md` | Default PR template for repos without their own |
| `ISSUE_TEMPLATE/` | Default issue forms (bug report, feature request) + config |

## How GitHub uses this repo

GitHub reads `.github` as a special repository. Files here apply as fallbacks to every public repo in the org that doesn't define its own:

- **Issue templates** — any repo without `ISSUE_TEMPLATE/` gets these.
- **PR template** — any repo without `PULL_REQUEST_TEMPLATE.md` gets this.
- **`CONTRIBUTING.md` / `SECURITY.md`** — linked from issue/PR sidebars org-wide.

Individual repos can override by placing their own copies at the repo root (reeve does this — see [`reeve/CONTRIBUTING.md`](https://github.com/reeveops/reeve/blob/master/CONTRIBUTING.md)).

## License

MIT.