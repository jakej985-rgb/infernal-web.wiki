# Contributing

1. Branch from `nightly`, open a PR into `nightly`. Fill in the PR template.
2. For multi-phase work, create `docs/plans/<name>.md` with `Status: in-progress` and a checklist. Do not promote to `rc` until every phase is done and the plan is `Status: complete` (then archive it).
3. All CI checks must pass.
4. Resolve every review conversation before `rc` or `main`. Reply with what fixed it or why no change was needed.
5. Bump `app/pubspec.yaml` before promoting to `main`.

Agent and dependency rules: [docs/agents](https://github.com/jakej985-rgb/infernal-web/blob/nightly/docs/agents) (stays in the repo)
