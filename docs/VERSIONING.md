# Versioning

Releases are tagged `vX.Y.Z` by [release-please](https://github.com/googleapis/release-please) from conventional-commit PR titles, and each release's changes are listed in [CHANGELOG.md](../CHANGELOG.md).

- **`@v1` is frozen at 1.2.1, the last 1.x release.** The workflow was `claude-code-review.yml` there, with Claude as its only engine. Public `@v1` stubs keep working, without Codex.
- **`@v2` moves.** From 2.0.0, the `v2` tag moves to each compatible release, so a stub at `@v2` receives fixes and features without changing.
- **Breaking changes get a new major tag.** Moving from `v1` to `v2` is a change to your stub, as is any later major. Migrating from `@v1` to `@v2` means:
  - the new path, `.github/workflows/code-review.yml@v2`, in place of `claude-code-review.yml@v1`;
  - the renamed inputs: `default-model`, `default-effort` and `default-credential` become `default-claude-model`, `default-claude-effort` and `default-claude-credential`;
  - the new words: `sub` and `api` in place of `oauth` and `api-key`, in the inputs and in `/review` lines, plus the optional engine word;
  - the job name `Reviewer`, so the checks read `Code Review / Reviewer / <job>`.
- **You can pin.** A stub may call a full tag such as `@v1.2.3` instead, and move it when you choose.

This organisation's other repositories call the workflow at `@v2`, so they get a change only once it's released. This repository's own [`review.yml`](../.github/workflows/review.yml) calls it by its local path instead: a pull request that changes the workflow is reviewed by its own version when it opens, and a `/review` comment runs `main`'s.
