# Branches and Releases

| Branch | Deploys as | Purpose |
| --- | --- | --- |
| `nightly` (default) | Vercel preview | New work and experiments |
| `rc` | Vercel preview | Release candidate testing |
| `main` | Vercel production | Live app |

## Promotion flow
1. Feature or fix branch from `nightly`, PR into `nightly`.
2. `nightly` → `rc` (merge commit). Only `nightly` may open PRs into `rc`.
3. `rc` → `main` (merge commit). Only `rc` may open PRs into `main`.
4. Sync back down (`rc` → `nightly`, `main` → `nightly` → `rc`) so the "up to date" rule does not block the next promotion.

Never merge feature branches directly into `rc` or `main`. Do not squash or rebase between long-lived branches.

## Versioning
`release.yml` runs after CI passes on a push and publishes a GitHub release. The base version is `version:` in `app/pubspec.yaml`.

| Branch | Tag | Type |
| --- | --- | --- |
| `nightly` | `v1.0.2-nightly.N` | prerelease |
| `rc` | `v1.0.2-rc.N` | prerelease |
| `main` | `v1.0.2` | stable |

Bump `app/pubspec.yaml` on `nightly` before promoting to `main`. The version guard fails the PR if the version is already released or lower than the latest release.

## Guard rules
- All four checks must pass on every branch: Flutter analyze and tests, Deno alert tests, Supabase security checks, Promotion flow.
- Phase gate: a `nightly` → `rc` PR fails while any plan in `docs/plans/` is not `Status: complete` or has unchecked items.
- `rc` and `main` require every review conversation to be resolved. Reply with the fix or the reason no change is needed before resolving.
- Branch protection applies to admins. Force pushes and deletion are blocked.

Full details and Vercel/Supabase setup: [branch-environments.md](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/branch-environments.md)
