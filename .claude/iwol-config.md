# iwol config for this repository

## Checks

The orchestrator runs these itself; sub-agents never do.

- **Full check:** `actionlint`
- **Database:** none.
- **Finding every failure:** n/a, a single command.
- **Format:** none.
- **Format check:** none.
- **Post-wave refresh:** none.
- **Acceptance check:** none.

## Generated files

None.

## Local services

None.

## Files to leave alone

Always untracked here. Never stage them: none.

## Review

- **Reviewer:** the shared review workflow, called from `.github/workflows/review.yml`, posting as `iwol-reviewer[bot]` (GraphQL login `iwol-reviewer`).
- **Default reviewer:** `claude`
- **Claude defaults:** `opus` at `xhigh` on `sub`
- **Codex defaults:** `gpt-6.2-sol` at `xhigh` on `api`
- **Antigravity defaults:** `gemini-4-neon` at `xhigh` on `api`
- **Secrets passed:** `CLAUDE_CODE_OAUTH_TOKEN`, `OPENAI_API_KEY` and `GEMINI_API_KEY`
- **Approve:** yes
- **Picker job:** no
- **Resolved findings count as clean:** yes
- **Review rules:** none

This is the review workflow's own repository: `review.yml` calls `./.github/workflows/code-review.yml` by its path, so a PR that changes the workflow is reviewed by its own version when it opens, while a `/review` comment runs `main`'s.

`OPENAI_API_KEY` and `GEMINI_API_KEY` are passed but not set, so a request for Codex or Antigravity gets a "Review request failed:" reply until they are. `CODEX_AUTH_JSON` and `ANTIGRAVITY_AUTH_JSON` are never passed, since the repository is public, and `ANTHROPIC_API_KEY` isn't passed, so a Claude request naming `api` fails too.

## CI

- **Workflow:** `ci.yml`, gating job `check`.
- **Runs on:** hosted. CI uses GitHub-hosted runners only, so a queued job is only waiting for GitHub.
- **Recovering a stuck run:** none documented.
- **Codex CLI bump:** `bump-codex.yml`, weekly (Mondays) and on dispatch. It opens a `fix(deps): bump the Codex CLI from X to Y` PR editing only the `codex-version` line of `code-review.yml` and the models table between the `codex-models` markers in `docs/CODEX_ENGINE.md`, through the release-manager app's token so CI runs on it (the bump edits a workflow file, so the app must be granted the "Workflows: Read and write" repository permission), and adds a PR-body line when Codex's model catalogue puts a model other than `default-codex-model` first. The table is regenerated from the catalogue at the pinned version's tag, best effort: if that fails, the PR leaves it alone and says so in its body. `default-codex-model` is still changed by hand, along with the table's "The default" note. A newer target version closes an open bump PR for an older one. Treat it as a normal PR: it has no review-rule exceptions.
- **Waiting for CI:** `/iwol:ship` waits for a pushed commit's run with its `scripts/wait-for-ci.sh` and the workflow file named above, for 20 minutes (the script's `--minutes`).

## Git and GitHub

- **Base branch:** `main`. The skills use it wherever they say `main`.
- **Worktrees:** `.claude/worktrees/`, which must be listed in the tracked `.gitignore` so fresh clones ignore it too.
- **Worktree setup:** none. A fresh worktree needs nothing: the checks use only tools installed on the machine.
- **Merge method:** squash. GitHub deletes the branch on merge, so the skills don't pass `--delete-branch`. Merge commits and rebase merges are disabled on GitHub.
- **PR title format:** conventional commit (`fix:` patch, `feat:` minor, `!` major), since release-please builds the changelog from PR titles. Keep `@word` out of PR titles: release-please links every `@word` in a title to that GitHub user's profile, which leaves a bogus link in the changelog.
- **Merge order:** none.
- **Auto-merge:** never.

## Unattended runs

Unattended runs: off

## Releases

- **Release PR branch:** `release-please--branches--main`
- **Release workflow:** `release.yml`
- **Deploy workflow:** `release.yml`, whose only deploy step keeps the `v<major>` tag on the latest release's commit on every run
- **Production version:** none
- **Migrations to check before a release:** none
- **Rollback:** mark the last good release as latest with `gh release edit <tag> --latest`, then dispatch `release.yml` (`gh workflow run release.yml`) so it moves `v<major>` there. Don't move `v<major>` by hand: the next push to `main` moves it back to the latest release. The next release-please release becomes latest again and moves the tag forward.

## Principles

- **Reader:** the maintainer, who knows GitHub Actions and the review workflow; explain nothing extra.
