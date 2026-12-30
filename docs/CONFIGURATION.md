# Configuration

## Inputs

| Input | Required | Default | Meaning |
| --- | --- | --- | --- |
| `package-manager` | no | `npm` | `npm` or `pnpm`. pnpm is set up before Node, at the version named by `package.json`'s `packageManager` field, which must be set; without it the checks job stops before any check runs. |
| `node-version-file` | no | `.nvmrc` | The file Node's version is read from. It must exist in your repository: the checks job always sets Node up from it, and stops before any check runs without it. |
| `exclude-paths` | no | none | Newline-separated paths left out of every diff and never read by the reviewer, for generated output such as `dist/` or `src/generated/`. |
| `checks` | yes | | Shell run in the checks job after Node is set up, one step per line, written `run_step <setup\|check> <name> <command...>`. A `setup` step adds a summary line only when it fails; a `check` step always adds a pass or FAIL line. A name may use only letters, digits, `.`, `_` and `-`. |
| `review-app-client-id` | yes | | The review app's client ID, normally the `REVIEW_APP_CLIENT_ID` repository variable. |
| `review-app-slug` | no | empty | The app's login without `[bot]`. With it set, a comment mentioning `@<slug>` also reaches the workflow, so a thank-you to the bot gets a 🎉. Only a `/review` line starts a review, with or without it. |
| `runs-on` | no | `"ubuntu-latest"` | A JSON label string or JSON array of labels for the machine the checks and review jobs run on. In YAML, quote the JSON: `runs-on: '"ubuntu-24.04"'` or `runs-on: '["self-hosted", "linux"]'`. An expression whose output is already JSON, such as the self-hosted example's `RUNS_ON_LINUX` variable, is passed as it is. |
| `request-runs-on` | no | `"ubuntu-slim"` | The machine the request job and the failure reply run on, as JSON like `runs-on`. Each takes seconds, holds the app key and runs no PR code. GitHub bills a hosted job as a whole minute however short it is, so the default is the 1-core `ubuntu-slim`, whose minute costs a third of `ubuntu-latest`'s. A self-hosted runner here must meet the conditions in the [self-hosted example](SELF_HOSTED_RUNNERS.md), and a review request then gets its 👀 only once one of them is free. The request job checks `runs-on`'s JSON but can't check its own runner: a value that isn't a JSON label string or array stops both jobs before they start. An empty value, which is what an unset repository variable passes, means the default. |
| `default-reviewer` | no | `claude` | The engine, `claude`, `codex` or `antigravity`, used when a request names neither an engine nor a model. The default engine's credentials must be passed in your stub, or every run fails before the checks start. |
| `default-claude-model` | no | `opus` | The model a Claude review uses when its request names none: an alias or a full model ID. |
| `default-claude-effort` | no | `xhigh` | The effort a Claude review uses when its request names none: `low`, `medium`, `high`, `xhigh` or `max`. |
| `default-claude-credential` | no | `auto` | The credential a Claude review uses when its request names none: `sub` (`CLAUDE_CODE_OAUTH_TOKEN`), `api` (`ANTHROPIC_API_KEY`), or `auto`, which takes whichever of the two your stub passes, and the API key when it passes both. With `sub` or `api`, your stub must pass that secret, or every Claude review that names no credential fails. |
| `default-codex-model` | no | `gpt-6.2-sol` | The model a Codex review uses when its request names none: a `gpt-` model, bumped by hand (see [Codex models and efforts](CODEX_ENGINE.md#codex-models-and-efforts)). The value is checked on every run, even for Claude reviews, so anything that isn't a valid `gpt-` model fails every run. |
| `default-codex-effort` | no | `xhigh` | The effort a Codex review uses when its request names none: `low`, `medium`, `high`, `xhigh`, `max` or `ultra`. Checked on every run, so it must be valid even for Claude reviews. |
| `default-codex-credential` | no | `auto` | The credential a Codex review uses when its request names none: `sub` (`CODEX_AUTH_JSON`), `api` (`OPENAI_API_KEY`), or `auto`, which takes whichever of the two your stub passes, and the API key when it passes both. With `sub` or `api`, your stub must pass that secret, or every Codex review that names no credential fails. Checked on every run, so it must be valid even for Claude reviews. |
| `default-antigravity-model` | no | `gemini-4-neon` | The model an Antigravity review uses when its request names none: a `gemini-` model. A name with an effort on the end, such as `gemini-4-neon-high`, sets the model and that effort, in place of `default-antigravity-effort` (see [Antigravity models and efforts](ANTIGRAVITY_ENGINE.md#antigravity-models-and-efforts)). Checked on every run, so it must be valid even for other engines' reviews. |
| `default-antigravity-effort` | no | `xhigh` | The effort an Antigravity review uses when its request names none: `low`, `medium`, `high`, `xhigh` or `max`, one the model has. Checked on every run. |
| `default-antigravity-credential` | no | `auto` | The credential an Antigravity review uses when its request names none: `sub` (`ANTIGRAVITY_AUTH_JSON`), `api` (`GEMINI_API_KEY`), or `auto`, which takes whichever of the two your stub passes, and the API key when it passes both. With `sub` or `api`, your stub must pass that secret, or every Antigravity review that names no credential fails. Checked on every run. |
| `approve` | no | `false` | Approve the reviewed head when a review is clean, and dismiss the bot's earlier approvals when one is not. See [Approving clean reviews](#approving-clean-reviews). |

## Secrets

Pass each secret by name in the stub's `secrets:` block.

| Secret | Required | Meaning |
| --- | --- | --- |
| `CLAUDE_CODE_OAUTH_TOKEN` | one of the engine's two | A Claude Code OAuth token, for example from `claude setup-token`: the Claude engine's `sub` credential. |
| `ANTHROPIC_API_KEY` | one of the engine's two | An Anthropic API key: the Claude engine's `api` credential. |
| `OPENAI_API_KEY` | one of the engine's two | One of the Codex engine's two credentials, its `api` credential and the recommended one. |
| `CODEX_AUTH_JSON` | one of the engine's two | One of the Codex engine's two credentials, its `sub` credential: the `auth.json` of a stored ChatGPT login. For private repositories only. See [Codex credentials](CODEX_ENGINE.md#codex-credentials). |
| `GEMINI_API_KEY` | one of the engine's two | A Gemini API key: the Antigravity engine's `api` credential. |
| `ANTIGRAVITY_AUTH_JSON` | one of the engine's two | The Antigravity engine's `sub` credential: a JSON object holding the two files of a stored Google sign-in to agy, as `oauth_token` and `user_scope`. Experimental, and for private repositories only. See [Antigravity credentials](ANTIGRAVITY_ENGINE.md#antigravity-credentials). |
| `REVIEW_APP_PRIVATE_KEY` | yes | The review app's private key. |

The six engine credentials are each optional to GitHub, but the `default-reviewer` engine needs at least one of its two: without one, the run fails early. Another engine needs one only when a request names it, and a request naming an engine with no credential passed gets a reply naming that engine's two secrets. Pass both of an engine's secrets to let each review request choose between them with `sub` or `api`, as described under [What the workflow does](HOW_IT_WORKS.md#engine-model-effort-and-credential).

## Approving clean reviews

With `approve: true`, a clean review also submits a GitHub approval on the head it reviewed, and a later review that is not clean dismisses the bot's earlier approvals. A review is clean when:

- it has no findings,
- it covered every changed file,
- no check failed or is missing,
- every review thread the bot started is resolved, and
- the PR is still open and not a draft at the reviewed head.

**Never let this approval count toward required reviews, on any plan.** Whoever writes a pull request can obtain it: the reviewer reads the PR's own diff, and the checks are the PR's own scripts, so the author controls everything the verdict rests on. The author can even pick the automatic review's model, effort and credential, with a `/review` line in the PR description. Treat the approval as a visible signal only. Where your branch protection or rulesets require approvals, also require one from a person or team, through Code Owners or a ruleset's required reviewers. Do not remove the app's permissions instead: it needs them to post the review.
