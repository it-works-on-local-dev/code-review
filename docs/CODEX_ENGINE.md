# Reviewing with Codex

The Codex engine reviews the same way Claude does, as far as you can see: it runs after your checks, reads the diff, and the workflow posts its findings as inline comments and a summary, as your app. Ask for it with `/review codex`, a `gpt-` model, or `default-reviewer: codex`; the request grammar, the `default-codex-*` inputs and the secrets are documented under [What the workflow does](HOW_IT_WORKS.md), [Inputs](CONFIGURATION.md#inputs) and [Secrets](CONFIGURATION.md#secrets), and aren't repeated here.

## Codex models and efforts

The pinned Codex CLI's catalogue lists these models, in its own order, with the efforts each one takes of those the workflow accepts. The workflow accepts any `gpt-` slug:

<!-- .github/workflows/bump-codex.yml rewrites everything between the two markers below. If you change default-codex-model by hand, move the "The default" note to its row. -->
<!-- codex-models:start -->

| Model | Efforts | Note |
| --- | --- | --- |
| `gpt-6.3-astra` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-6.2-sol` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | The default |
| `gpt-6.2-astra` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-6.1-terra` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-6.1-sol` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-6-astra` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-6-sol` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-6-luna` | `low`, `medium`, `high`, `xhigh`, `max` | |
| `gpt-5.6-sol` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-5.6-terra` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | |
| `gpt-5.6-luna` | `low`, `medium`, `high`, `xhigh`, `max` | |
| `gpt-5.5` | `low`, `medium`, `high`, `xhigh` | |

<!-- codex-models:end -->

Codex has no alias layer like Claude's `opus`, so `default-codex-model` is a concrete slug, and moving to a newer model is a change you make by hand. The Codex CLI itself is pinned by version inside the workflow. A weekly workflow in this repository, [`.github/workflows/bump-codex.yml`](../.github/workflows/bump-codex.yml), opens a PR titled `fix(deps): bump the Codex CLI from X to Y` when npm has a newer release, so a merged bump cuts a patch release, and adds a line to the PR body when the catalogue's top-priority model differs from the default. The same PR regenerates the table above from the catalogue of the version it pins; if it can't, it leaves the table alone and says so in the PR body.

The workflow accepts the efforts `low`, `medium`, `high`, `xhigh`, `max` and `ultra` for Codex, but not every model takes `max` or `ultra`: the table shows which do. The workflow doesn't check the pair before the review starts. `ultra` is Codex-only: on a Claude review it fails the request.

## Codex credentials

Pass one or both of the Codex engine's two secrets; with both, `/review codex sub` or `/review codex api` (or a `gpt-` model with `sub` or `api`) chooses. A bare `sub` or `api` picks the credential of the default reviewer's engine, so with `default-reviewer: claude` it doesn't choose a Codex credential.

- **`OPENAI_API_KEY` (`api`) is the recommended route.** Store an OpenAI API key with `gh secret set OPENAI_API_KEY`. The Codex action runs a local proxy that holds the key, and the Codex process never sees it.
- **`CODEX_AUTH_JSON` (`sub`) is the stored-login route**, for a ChatGPT subscription. Log in with the Codex CLI's credentials store set to a file, so the login lands in a file rather than your system keychain: set `cli_auth_credentials_store = "file"` in `~/.codex/config.toml`, then run `codex login`. Then store the `auth.json` from the Codex home directory (`~/.codex` unless you changed it), compacted:

  ```sh
  jq -c . ~/.codex/auth.json | gh secret set CODEX_AUTH_JSON
  ```

  Store it compacted, because GitHub masks the secret's every line in the log, and a pretty-printed file makes it mask every `{` and `}` in the run's output.

For a `sub` review the workflow writes the secret into a directory under the runner's temp directory for that run only, masks its tokens in the log, and removes the directory afterwards, whether the review finished or not. Codex may refresh the login while it runs, but nothing writes a refreshed login back to the secret.

## What OpenAI permits

As OpenAI documents it:

- API keys are the route for automation.
- The stored-login file is an advanced route for trusted private automation, and never for public or open-source repositories. Use `CODEX_AUTH_JSON` in a private repository only.
- One `auth.json` serves one serialised job stream: don't share it between concurrent jobs or machines.
- Codex refreshes the token bundle after about 8 days. This workflow keeps no refreshed file, so expect the stored login to go stale: when it does, run `codex login` again and reset the secret. A `Review didn't finish` reply for a review that ran on `sub` says so.
- The sanctioned subscription route for automation is an Enterprise access token, which this workflow doesn't support.

## What Codex can and can't do in a review

- **It reads, through shell commands, in a read-only sandbox.** It reads the checkout, the diffs, the base branch's review rules and the check results with commands such as `cat`, `sed` and `grep`. It can't change a file or reach the network. On `sub`, its commands run under a profile, `read-only-without-login`, that also denies them the Codex home.
- **It gets no GitHub token.** It can't comment, react or read anything on GitHub itself; the diffs and the PR's conversation are written to files for it.
- **It loads no instructions from the checkout.** A PR's `AGENTS.md`, `AGENTS.override.md`, skills and `.codex/` directory can't steer it. The base branch's review rules are the only rules it reads.
- **The workflow posts its findings.** Codex returns its findings as structured output; the workflow posts one inline comment per finding, on the reviewed head, once the output has passed [the check](SECURITY_MODEL.md#checking-the-output-before-its-posted). A finding on a line GitHub won't accept for an inline comment stays in the summary. Claude's findings are posted the same way.
- **If its run fails**, the reply says `Codex's run failed; its error is in the run log`; Codex's own error isn't quoted.

## Runners for Codex

- The Codex action's default `drop-sudo` takes `sudo` away for the rest of the review job, so nothing after the Codex step can use it.
- A Codex review on the default `runs-on` of `"ubuntu-latest"` runs its review job on `ubuntu-24.04`, because the Codex action can't yet drop `sudo` on the Ubuntu 26.04 that `ubuntu-latest` now means ([openai/codex-action#188](https://github.com/openai/codex-action/issues/188)). Checks still run on `ubuntu-latest`.
- A self-hosted runner for a Codex review needs `setfacl` and unprivileged user namespaces, in addition to the isolation described in [Self-hosted example](SELF_HOSTED_RUNNERS.md).

## What hasn't been tested

At the time of writing, the `api` route has had no real run yet, while the `sub` route has. The first review with `OPENAI_API_KEY` may turn something up.
