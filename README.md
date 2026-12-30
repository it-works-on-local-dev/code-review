# code-review

A reusable GitHub Actions workflow, [`.github/workflows/code-review.yml`](.github/workflows/code-review.yml), that has Anthropic Claude, OpenAI Codex or Google Antigravity review your repository's pull requests. It runs your repository's own checks, reads the diff, posts each finding as an inline comment and a summary comment, and does it all as your own GitHub App. You call it from a short workflow file, a stub, in your repository.

- [What the workflow does](#what-the-workflow-does)
- [How it keeps secrets away from PR code](#how-it-keeps-secrets-away-from-pr-code)
- [Checking the output before it's posted](#checking-the-output-before-its-posted)
- [Reviewing with Codex](#reviewing-with-codex)
  - [Codex models and efforts](#codex-models-and-efforts)
  - [Codex credentials](#codex-credentials)
  - [What OpenAI permits](#what-openai-permits)
  - [What Codex can and can't do in a review](#what-codex-can-and-cant-do-in-a-review)
  - [Runners for Codex](#runners-for-codex)
  - [What hasn't been tested](#what-hasnt-been-tested)
- [Reviewing with Antigravity](#reviewing-with-antigravity)
  - [Antigravity models and efforts](#antigravity-models-and-efforts)
  - [Antigravity credentials](#antigravity-credentials)
  - [What Google permits](#what-google-permits)
  - [What Antigravity can and can't do in a review](#what-antigravity-can-and-cant-do-in-a-review)
  - [Runners for Antigravity](#runners-for-antigravity)
  - [What hasn't been tested with Antigravity](#what-hasnt-been-tested-with-antigravity)
- [Set it up](#set-it-up)
  - [Create the GitHub App](#create-the-github-app)
  - [Add the stub](#add-the-stub)
  - [Self-hosted example](#self-hosted-example)
  - [Let /iwol:setup write the stub](#let-iwolsetup-write-the-stub)
- [Inputs](#inputs)
- [Secrets](#secrets)
- [Approving clean reviews](#approving-clean-reviews)
- [Versioning](#versioning)
- [Adding and removing a secret](#adding-and-removing-a-secret)

The comments in the workflow file are the authority on how each step works. This README covers what you need to use it.

## What the workflow does

The workflow is triggered only by `workflow_call`, so it does nothing until a stub in your repository calls it.

**When it reviews.**

- **By itself.** When a pull request opens, or each time it's marked ready for review, it reviews the PR if the PR is not a draft, its branch is in the same repository, and it was not opened by a bot. Such a review replaces a review still running for the PR.
- **On request.** It reviews when someone with write or admin access on the repository comments on the PR with a line starting `/review`. A request reaches any PR whose branch is in the repository, including the ones the automatic review skips: drafts, PRs opened by Dependabot or another bot, PRs into a branch other than the one your stub names, and closed or merged PRs. It's the usual way to get a Dependabot PR reviewed. The workflow accepts a comment from the repository's owner, a member of the organisation that owns it, or a collaborator on it (a comment whose `author_association` is `OWNER`, `MEMBER` or `COLLABORATOR`), then checks the commenter's repository permission itself. An owner, member or collaborator without write or admin access gets a reply starting `Review request failed:` from the workflow's first job, and nothing else runs. A `/review` from anyone else is ignored, with no reply. The line is `/review [claude|codex|antigravity] [model] [effort] [sub|api]`: an engine, a model, an effort and a credential, each optional and in any order. `/review`, `/review sonnet`, `/review high`, `/review opus max`, `/review max opus`, and `/review api opus` all work. The Codex forms are `/review codex` and `/review gpt-6.1-sol ultra` (see [Reviewing with Codex](#reviewing-with-codex)), and the Antigravity ones `/review antigravity`, `/review gemini-4-neon high` and `/review gemini-4-neon-high` (see [Reviewing with Antigravity](#reviewing-with-antigravity)). If it cannot parse the request it replies with a comment starting `Review request failed:` and does not review.
- **Not with a mention.** Only a `/review` line requests a review. If you set `review-app-slug`, a comment that mentions `@<slug>` from any owner, organisation member or collaborator, with or without write access, also reaches the workflow, so a thank-you to the bot gets a 🎉 reaction. A comment with a `/review` line is reviewed whether or not it also mentions or thanks the bot, so a thank-you with a `/review` line gets both. Without `review-app-slug`, nothing gets the 🎉.
- **Never for forks.** A pull request whose branch lives in a fork is never reviewed, automatically or on request.

**What a review does.**

1. It reacts 👀 to whatever started the review: the PR description for the automatic review, or the request comment. The 👀 stays after the review finishes.
2. It runs your repository's own checks (the `checks` input) and gives the reviewer their results, so it reads real lint, type and test failures instead of guessing at them.
3. The reviewer reads the diff and returns its findings as structured output. The workflow checks every comment body (see [Checking the output before it's posted](#checking-the-output-before-its-posted)) and, only when they're clean, posts one inline comment per finding, on the line it concerns, on the reviewed head. A finding on a line GitHub won't accept for an inline comment isn't lost: it stays in the summary.
4. The workflow posts a summary comment, assembled from the reviewer's structured output rather than written freehand:

   ```text
   ### 2 issues found

   - <one line per finding>
   - <one line per finding>

   Partial review: <only when the reviewer did not cover every changed file>

   <the reviewer's short note>

   <one line per check result>

   Reviewed by Claude with <model> at <effort> effort
   Reviewed head: <sha>
   ```

   A review with no findings has the heading `### No issues found! 🚀` instead. A Codex review's footer reads `Reviewed by Codex with ...`, and an Antigravity review's `Reviewed by Antigravity with ...`.

**When a review fails.** An automatic review that fails leaves a red `Code Review / Reviewer / Claude`, `Code Review / Reviewer / Codex` or `Code Review / Reviewer / Antigravity` check (named after the engine), with no comment (unless its summary is withheld, below), and one that fails before the review starts, such as a missing credential, leaves a red `Code Review / Reviewer / request` check, with the review check skipped, so a successful re-run leaves nothing stale behind. A requested review that fails, times out or is cancelled gets a reply starting `Review didn't finish`. When a Claude review's own run ended in an error, such as `Credit balance is too low` or a usage limit, which a retry won't fix, the run shows that error as a `Claude review failed` annotation and in its summary, and the reply quotes it: `Claude stopped with an error: <error>`. The error is cut to one line of at most 200 characters, with any long token-like word redacted. A Codex review's reply doesn't quote Codex's error, because the Codex action reports none; it says `Codex's run failed; its error is in the run log`, and on a review that ran on `sub` it adds a hint to run `codex login` and reset `CODEX_AUTH_JSON` (see [What OpenAI permits](#what-openai-permits)). An Antigravity review's reply quotes agy's own error when agy stopped before the model ran, such as `gemini-4-carbon has no "xhigh" effort (available: low, medium, high)` or `authentication failed or timed out`, cut and redacted the same way, and otherwise says `Antigravity's run failed; its error is in the run log`; on `sub` it adds a hint to sign in again and reset `ANTIGRAVITY_AUTH_JSON`. Without one, the reply says the review may have hit the 60-minute limit or been replaced by a newer one. When the review summary or any inline comment body contains a credential-shaped string, nothing from the review is posted, the review log isn't uploaded, and the workflow posts one notice starting `Review output withheld:` with a link to the run; a requested review gets that instead of `Review didn't finish`, and an automatic one gets it along with the red check named after the engine (such as `Code Review / Reviewer / Claude`), and the notice stays on the PR after a successful re-run.

**The review log.** Each review run uploads its review log, unless the summary is withheld or a credential-shaped string turns up in the log itself (the summary still posts in that case if it is clean), as an artifact named `code-review-pr<PR>-<sha>-attempt<n>`: the PR number, the reviewed head (the sha on the summary's `Reviewed head:` line) and the run attempt. For a Claude review the artifact holds the execution log (every tool call, then a result block listing the permission denials and the total cost); for a Codex review it holds `codex-final-message.json`, Codex's structured final message, instead, and for an Antigravity review `antigravity-steps.jsonl`, agy's step log: one line per step, each file it read with whether the read succeeded or was refused, then the result. Either way it also holds the check output, and the diffs and PR conversation the reviewer read, so a suspected reviewer miss can be investigated. It is kept for 14 days.

**Engine, model, effort and credential.** A request may name any of the four, in any order, each optional.

- **Engine.** `claude`, `codex` or `antigravity`. With no engine word, a model word implies its engine: `gpt-` models mean Codex, `gemini-` models mean Antigravity, and `opus`, `sonnet`, `haiku`, `fable`, `best` and `claude-` models mean Claude. With neither, the review uses the `default-reviewer` input, `claude` unless you set another. An engine word that contradicts the model, two engine words, or two models fail the request.
- **Model.** For Claude, an alias (`opus`, `sonnet`, `haiku`, `fable` or `best`) or a full model ID. An alias resolves to the newest model of that name known to the Claude Code inside the pinned [`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action). Dependabot keeps that pin current in this repository, which is how an alias moves on to a newer model without you changing anything. For Codex, a `gpt-` model; see [Codex models and efforts](#codex-models-and-efforts). For Antigravity, a `gemini-` model, which may carry its effort on the end; see [Antigravity models and efforts](#antigravity-models-and-efforts).
- **Effort.** Claude and Antigravity take `low`, `medium`, `high`, `xhigh` or `max`. Codex takes those and `ultra`; `ultra` on a Claude or Antigravity review fails the request.
- **Credential.** `sub` or `api`, resolved per engine: `sub` is `CLAUDE_CODE_OAUTH_TOKEN`, `CODEX_AUTH_JSON` or `ANTIGRAVITY_AUTH_JSON`, and `api` is `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GEMINI_API_KEY`. Your stub must pass that secret. The old words `oauth` and `api-key` fail the request with a hint to `sub` and `api`.

Anything a request leaves out uses the engine's own defaults: `default-claude-model`, `default-claude-effort` and `default-claude-credential` for Claude, the three `default-codex-*` inputs for Codex, and the three `default-antigravity-*` inputs for Antigravity. Each engine reads only its own. A credential of `auto` takes whichever of the engine's two secrets your stub passes, and the API key when it passes both. To offer the choice, set both and pass both in your stub.

The `default-reviewer` must have a credential in your stub, or the run fails early. A request that names an engine whose credential your stub doesn't pass gets a reply naming that engine's two secrets, and a comment naming a credential your stub doesn't pass is refused the same way. The review is handed only the credential it runs on, so the other is never used, not even by the action's inline-comment classifier, which calls the API with the key whenever it has one.

For the automatic review, the request is the PR description's last line starting `/review`, read the same way as a comment's (`/review haiku low`, `/review codex max`; if your stub passes no secret for the named engine, that line is ignored with a warning and the defaults apply). A comment's failed request gets a `Review request failed:` reply; the description's line is lenient: a line the workflow can't parse is ignored, with only a warning in the run log, and the review uses the defaults. A credential in the description that your stub doesn't pass is ignored with a warning too, and the line's engine, model and effort still apply (the review then uses that engine's default credential, and fails if your stub doesn't pass its secret).

## How it keeps secrets away from PR code

A pull request's code is whatever its author wrote, so the workflow never runs it anywhere a secret can be reached.

- **The checks job runs the PR's code with nothing to steal.** Your `checks` steps (install scripts, linters, compilers, tests) run in a job that has no secrets and only a read-only `GITHUB_TOKEN`, which it does not persist into the checkout. It saves the check results as an artifact.
- **The review job runs no PR code.** It starts on a fresh machine (on a GitHub-hosted runner, or on a self-hosted one only when each job gets a new VM or container that is thrown away after the job and cannot reach its host or the machines other jobs run on; see [Self-hosted example](#self-hosted-example)), downloads only the check results, and moves git's directory out of the checkout, which keeps the app token the action writes into `.git/config` out of the reviewer's reach, since the reviewer can read anything in the checkout. It reads the PR as text and never executes it. Only the jobs that run no PR code (the request, review and report-failure jobs) hold secrets, and the engine's credential reaches only the review job, and only the one the review runs on.
- **Codex never holds a credential it can print, or a GitHub token.** The Codex process gets no GitHub token, and no Claude secret reaches its step. On `api` the key is held by a local proxy the Codex action starts, so the Codex process never sees it. On `sub` the stored login is written to a directory of its own under the runner's temp directory, its tokens are masked in the log, and the directory is removed when the Codex step is over, finished or not. Codex's commands run in a read-only sandbox with no network, and on `sub` that sandbox also denies them the Codex home, so a PR that steers Codex into printing `auth.json` gets nothing. See [Codex credentials](#codex-credentials) and [What Codex can and can't do in a review](#what-codex-can-and-cant-do-in-a-review).
- **Antigravity runs in a throwaway container.** agy has no read boundary of its own, so the workflow runs it in a Docker container that holds only the checkout, the diffs, the check results and the base branch's review rules, all read-only, plus agy's own home. The runner's environment and files, the GitHub token, the app key and the Docker socket aren't in it. Its permission rules refuse shell commands, file writes, URL fetches and reads of its home (where the `sub` login is) and of `/proc`. See [What Antigravity can and can't do in a review](#what-antigravity-can-and-cant-do-in-a-review).
- **Nothing is posted before it's checked.** The summary and every inline comment body are scanned for credential-shaped strings first, for every engine; see [Checking the output before it's posted](#checking-the-output-before-its-posted).
- **Your stub passes secrets by name.** The stub lists each secret the workflow needs, never `secrets: inherit`, so the workflow never sees your other repository or organisation secrets.
- **It posts as your app.** The review comments, reactions and approvals come from your own GitHub App, `<app slug>[bot]`, not from `claude[bot]`, and the app has only the permissions you gave it.

## Checking the output before it's posted

For every engine, before anything from a review is posted, the workflow checks the summary and every inline comment body for token-shaped strings (a JWT, a key with a known prefix such as `sk-`, `sk-ant-`, `sk-proj-`, `ghp_` or `github_pat_`, or one of Google's: an `AIza` API key, a `ya29.` access token or a `1//` refresh token). On a match nothing is posted, no inline comment and no summary, and no artifact is kept. One notice on the PR says the output was withheld and links to the run; its text never includes the matched string. See [When a review fails](#what-the-workflow-does) for what that does to the red check and the reply. The review log is checked the same way, but a match there only stops the upload and leaves a clean summary alone.

## Reviewing with Codex

The Codex engine reviews the same way Claude does, as far as you can see: it runs after your checks, reads the diff, and the workflow posts its findings as inline comments and a summary, as your app. Ask for it with `/review codex`, a `gpt-` model, or `default-reviewer: codex`; the request grammar, the `default-codex-*` inputs and the secrets are documented under [What the workflow does](#what-the-workflow-does), [Inputs](#inputs) and [Secrets](#secrets), and aren't repeated here.

### Codex models and efforts

Codex takes these models, and the workflow accepts any `gpt-` slug:

| Model | Note |
| --- | --- |
| `gpt-6.2-sol` | The default, and the newest Sol model in Codex's catalogue at the time of writing. |
| `gpt-6.1-sol` | |
| `gpt-6-astra` | |
| `gpt-6-sol` | |
| `gpt-6-luna` | |
| `gpt-5.6-sol` | |
| `gpt-5.6-terra` | |
| `gpt-5.6-luna` | |
| `gpt-5.5` | |

Codex has no alias layer like Claude's `opus`, so `default-codex-model` is a concrete slug, and moving to a newer model is a change you make by hand. The Codex CLI itself is pinned by version inside the workflow. A weekly workflow in this repository, [`.github/workflows/bump-codex.yml`](.github/workflows/bump-codex.yml), opens a PR titled `fix(deps): bump the Codex CLI from X to Y` when npm has a newer release, so a merged bump cuts a patch release, and adds a line to the PR body when the catalogue's top-priority model differs from the default.

Codex's efforts are `low`, `medium`, `high`, `xhigh`, `max` and `ultra`. `ultra` is Codex-only: on a Claude review it fails the request.

### Codex credentials

Pass one or both of the Codex engine's two secrets; with both, `/review codex sub` or `/review codex api` (or a `gpt-` model with `sub` or `api`) chooses. A bare `sub` or `api` picks the credential of the default reviewer's engine, so with `default-reviewer: claude` it doesn't choose a Codex credential.

- **`OPENAI_API_KEY` (`api`) is the recommended route.** Store an OpenAI API key with `gh secret set OPENAI_API_KEY`. The Codex action runs a local proxy that holds the key, and the Codex process never sees it.
- **`CODEX_AUTH_JSON` (`sub`) is the stored-login route**, for a ChatGPT subscription. Log in with the Codex CLI's credentials store set to a file, so the login lands in a file rather than your system keychain: set `cli_auth_credentials_store = "file"` in `~/.codex/config.toml`, then run `codex login`. Then store the `auth.json` from the Codex home directory (`~/.codex` unless you changed it), compacted:

  ```sh
  jq -c . ~/.codex/auth.json | gh secret set CODEX_AUTH_JSON
  ```

  Store it compacted, because GitHub masks the secret's every line in the log, and a pretty-printed file makes it mask every `{` and `}` in the run's output.

For a `sub` review the workflow writes the secret into a directory under the runner's temp directory for that run only, masks its tokens in the log, and removes the directory afterwards, whether the review finished or not. Codex may refresh the login while it runs, but nothing writes a refreshed login back to the secret.

### What OpenAI permits

As OpenAI documents it:

- API keys are the route for automation.
- The stored-login file is an advanced route for trusted private automation, and never for public or open-source repositories. Use `CODEX_AUTH_JSON` in a private repository only.
- One `auth.json` serves one serialised job stream: don't share it between concurrent jobs or machines.
- Codex refreshes the token bundle after about 8 days. This workflow keeps no refreshed file, so expect the stored login to go stale: when it does, run `codex login` again and reset the secret. A `Review didn't finish` reply for a review that ran on `sub` says so.
- The sanctioned subscription route for automation is an Enterprise access token, which this workflow doesn't support.

### What Codex can and can't do in a review

- **It reads, through shell commands, in a read-only sandbox.** It reads the checkout, the diffs, the base branch's review rules and the check results with commands such as `cat`, `sed` and `grep`. It can't change a file or reach the network. On `sub`, its commands run under a profile, `read-only-without-login`, that also denies them the Codex home.
- **It gets no GitHub token.** It can't comment, react or read anything on GitHub itself; the diffs and the PR's conversation are written to files for it.
- **It loads no instructions from the checkout.** A PR's `AGENTS.md`, `AGENTS.override.md`, skills and `.codex/` directory can't steer it. The base branch's review rules are the only rules it reads.
- **The workflow posts its findings.** Codex returns its findings as structured output; the workflow posts one inline comment per finding, on the reviewed head, once the output has passed the check above. A finding on a line GitHub won't accept for an inline comment stays in the summary. Claude's findings are posted the same way.
- **If its run fails**, the reply says `Codex's run failed; its error is in the run log`; Codex's own error isn't quoted.

### Runners for Codex

- The Codex action's default `drop-sudo` takes `sudo` away for the rest of the review job, so nothing after the Codex step can use it.
- A Codex review on the default `runs-on` of `"ubuntu-latest"` runs its review job on `ubuntu-24.04`, because the Codex action can't yet drop `sudo` on the Ubuntu 26.04 that `ubuntu-latest` now means ([openai/codex-action#188](https://github.com/openai/codex-action/issues/188)). Checks still run on `ubuntu-latest`.
- A self-hosted runner for a Codex review needs `setfacl` and unprivileged user namespaces, in addition to the isolation described in [Self-hosted example](#self-hosted-example).

### What hasn't been tested

At the time of writing, the `api` route has had no real run yet, while the `sub` route has. The first review with `OPENAI_API_KEY` may turn something up.

## Reviewing with Antigravity

**Experimental.** The Antigravity engine runs Google's Antigravity CLI, `agy`, headless. To you it reviews the way the other engines do: it runs after your checks, reads the diff, and the workflow posts its findings as inline comments and a summary, as your app. Ask for it with `/review antigravity`, a `gemini-` model, or `default-reviewer: antigravity`; the request grammar, the `default-antigravity-*` inputs and the secrets are documented under [What the workflow does](#what-the-workflow-does), [Inputs](#inputs) and [Secrets](#secrets).

### Antigravity models and efforts

The workflow accepts any `gemini-` model; `agy models` lists the ones your account has. The default is `gemini-4-neon` at `xhigh`. Antigravity also offers Claude models, which this engine doesn't: a `claude-` word always means the Claude engine.

`agy models` lists each model with an effort on the end, such as `gemini-4-neon-high`. The workflow reads such a name as the model and that effort, so `/review gemini-4-neon-high` runs `gemini-4-neon` at `high`, and a name copied from `agy models` just works, in a request or in `default-antigravity-model`. A request that also names a different effort, such as `/review gemini-4-neon-high xhigh`, fails as taking two efforts.

The efforts are `low`, `medium`, `high`, `xhigh` and `max`, but each model has only some of them: at the time of writing, Neon goes up to `xhigh` and Carbon to `high`. The workflow keeps no table of them. A review at an effort its model lacks fails, and the reply quotes agy's own message saying which efforts the model has.

agy is pinned by version, downloaded from Google for the runner's architecture and checked against a pinned SHA-512, and the container image it runs in, a stock `ubuntu:24.04`, is pinned by digest. A pinned agy ages: a stale one is the likeliest way for the stored login to break, so bump it when Google releases a new one.

### Antigravity credentials

Pass one or both of the Antigravity engine's two secrets; with both, `/review antigravity sub` or `/review antigravity api` chooses.

- **`GEMINI_API_KEY` (`api`)** is the route Google documents for automation. Store a Gemini API key with `gh secret set GEMINI_API_KEY`. It reaches only agy's container, and only for an `api` review.
- **`ANTIGRAVITY_AUTH_JSON` (`sub`)** is a stored Google sign-in, for a Google subscription, in a private repository only (see [What Google permits](#what-google-permits)). On a Mac, agy keeps a sign-in in the Keychain, and on Linux with no keyring in two files, so sign in inside a Linux container to get the files. In a Docker volume:

  ```sh
  docker volume create agy-login
  docker run -it --rm -v agy-login:/root ubuntu:24.04 bash -c \
    'apt-get update && apt-get install -y curl ca-certificates && curl -fsSL https://antigravity.google/cli/install.sh | bash -s -- --dir /usr/local/bin && agy'
  ```

  Follow agy's sign-in prompt, then quit agy. Copy the two files out and store them as one compact JSON object, then delete the copies:

  ```sh
  dir=$(mktemp -d)
  docker run --rm -v agy-login:/root:ro -v "$dir:/out" -e OWNER="$(id -u):$(id -g)" ubuntu:24.04 sh -c \
    'cp /root/.gemini/antigravity-cli/antigravity-oauth-token /root/.config/antigravity/credential-user-scope /out/ && chown "$OWNER" /out/*'
  jq -cn --rawfile oauth_token "$dir/antigravity-oauth-token" --rawfile user_scope "$dir/credential-user-scope" \
    '{oauth_token: $oauth_token, user_scope: $user_scope}' | gh secret set ANTIGRAVITY_AUTH_JSON
  rm -rf "$dir"
  ```

  Keep the volume to sign in again later, or remove it with `docker volume rm agy-login`.

For a `sub` review the workflow writes the two files into agy's home under the runner's temp directory for that run only, masks the tokens in the log, and removes the home afterwards, whether the review finished or not. agy may refresh the login while it runs, but nothing writes it back to the secret. When the stored login stops working, a `Review didn't finish` reply for a `sub` review says to sign in again and reset `ANTIGRAVITY_AUTH_JSON`.

### What Google permits

- **Google documents the API key for CI.** The documented automation routes are a Gemini API key and Vertex AI; this workflow supports the first.
- **The stored login relies on undocumented files.** The two files are how agy stores a sign-in on Linux today, not an interface Google offers, so any agy release may change them and break `sub` reviews.
- **Your own login, in a private repository, never shared.** Antigravity's terms permit the unmodified CLI in headless mode, and prohibit using its OAuth tokens outside the official runtime and sharing one person's entitlement. The workflow runs Google's own `agy` binary, unmodified, with the login. Use `ANTIGRAVITY_AUTH_JSON` only in a private repository, with your own sign-in, and never let it serve other people's reviews.
- **The worst stated penalty is losing Antigravity access.** The terms name suspension of Antigravity access, not of your Google account. Whether a personal subscription login in your own CI is within the terms hasn't been confirmed by Google: an answer on Google's developer forum says it is, but it isn't confirmed as Google staff.

### What Antigravity can and can't do in a review

- **It reads files, one at a time, inside a container.** agy has no read boundary of its own: in its headless mode it reads any file its process can, unless a deny rule names it. So it runs in a throwaway Docker container that holds only the checkout, the diffs, the base branch's review rules and the check results, read-only, and agy's own home. The runner's environment and files, the GitHub token, the app key and the Docker socket don't exist for it. It runs as the runner's user with every capability dropped and a read-only root filesystem.
- **Its tools are refused everything but reading.** Its permission rules refuse shell commands, file writes, URL fetches and MCP tools, and refuse reads of its home (where the login is) and of `/proc` (its environment). It has no directory listing or search either, so the workflow tells it how many diff files there are, and it finds surrounding code by the paths the diff and imports name. It may miss a call site it would have searched for, and says so in its note. A read it needed that was refused makes the review partial, by its own account: the review log lists every read and whether it was refused.
- **It loads no instructions from the PR.** Its working directory is an empty one, never the checkout, so a PR's `AGENTS.md`, `GEMINI.md` and `.agents/hooks.json` neither steer it nor run. The base branch's review rules are the only rules it reads.
- **It can search the web.** agy has a web-search tool that no permission rule covers. A search sends only a query to Google, who already have the prompt; the prompt tells it not to search.
- **The workflow posts its findings**, as for the other engines.

### Runners for Antigravity

- **It needs Docker.** An Antigravity review runs agy with `docker run`, so its review job's runner needs a Docker daemon, as GitHub's Ubuntu runners have; without one the review fails with "An Antigravity review needs Docker on the review runner". The daemon must be able to bind-mount the runner's workspace and temp directory, so a daemon that sees a different filesystem, such as a remote one, won't do.
- **x64 and ARM64.** agy is downloaded for the Docker daemon's architecture, `amd64` or `arm64`.
- A self-hosted runner still needs the isolation described in [Self-hosted example](#self-hosted-example).

### What hasn't been tested with Antigravity

- **The `api` route** has had no run: it ships untested until a Gemini API key exists.
- **The stored login's lifetime.** A static copy of a sign-in was still working 17 hours later, and a run that refreshed its copy didn't invalidate the stored original. A login stored as the secret on 2026-12-08 and not reset since still ran a `sub` review on 2026-12-16, over 7 days later, in an org repo's normal use rather than a planned re-test. Longer lifetimes are untested: a re-test at one month (2027-01-07) will be recorded here.
- **Concurrent reviews on one login** look fine from the refresh test, but nothing documents them.

## Set it up

You need a GitHub App for the review to post as, a stub workflow that calls this workflow, a Node version file in your repository (`.nvmrc` unless you set `node-version-file`, plus a `packageManager` field in `package.json` if you use pnpm), and three values stored in your repository: the app's client ID, its private key, and a credential for the engine you review with.

### Create the GitHub App

1. Create a GitHub App, under your user or organisation's **Settings → Developer settings → GitHub Apps → New GitHub App**. Its name gives it a slug, its login without `[bot]`, and reviews will be posted as `<app slug>[bot]`. You can leave the webhook inactive.
2. Under **Repository permissions**, set **Contents** to **Read-only**, and **Pull requests** and **Issues** to **Read and write**. The review fetches your base branch with the app's token, which a private repository refuses without Contents, and needs the other two to post comments and reactions, and to submit and dismiss approvals.
3. Create the app, note its **Client ID**, and generate a **private key** (a `.pem` file).
4. Install the app on the repository you want reviewed.
5. Store the client ID and private key in that repository:

   ```sh
   gh variable set REVIEW_APP_CLIENT_ID --body "<the app's client ID>"
   gh secret set REVIEW_APP_PRIVATE_KEY < path/to/private-key.pem
   ```

6. Store one or both of an engine's two credentials (see [Secrets](#secrets)). With both, a `/review` line can choose which one a review runs on with `sub` or `api`. For Claude:

   ```sh
   gh secret set CLAUDE_CODE_OAUTH_TOKEN   # a token from `claude setup-token`
   # and/or
   gh secret set ANTHROPIC_API_KEY
   ```

   For Codex, set `OPENAI_API_KEY` and/or `CODEX_AUTH_JSON` instead; see [Codex credentials](#codex-credentials) for how to get and store each. For Antigravity, set `GEMINI_API_KEY` and/or `ANTIGRAVITY_AUTH_JSON`; see [Antigravity credentials](#antigravity-credentials).

If you want a thank-you to the app to get a 🎉, pass the app's slug as `review-app-slug`. Reviews are requested with `/review` either way.

### Add the stub

Save this as `.github/workflows/code-review.yml` in your repository and replace the `checks` lines with your own:

```yaml
name: Code Review

on:
  pull_request:
    types: [opened, ready_for_review]
    branches: [main]
  # A comment line starting "/review [claude|codex|antigravity] [model] [effort] [sub|api]" asks for a review
  issue_comment:
    types: [created]

jobs:
  review:
    # GitHub shows the called workflow's checks as "Code Review / Reviewer / <job>"
    name: Reviewer
    # The workflow posts through the review app's own token
    permissions:
      contents: read
    uses: it-works-on-local-dev/code-review/.github/workflows/code-review.yml@v2
    # Only the secrets the workflow declares, never secrets: inherit
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      # and/or an API key; with both, /review sub or /review api picks one:
      # ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      # For Codex reviews, OPENAI_API_KEY (api) and/or, in a private repository only, CODEX_AUTH_JSON (sub):
      # OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      # For Antigravity reviews, GEMINI_API_KEY (api) and/or, in a private repository only, ANTIGRAVITY_AUTH_JSON (sub):
      # GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
      REVIEW_APP_PRIVATE_KEY: ${{ secrets.REVIEW_APP_PRIVATE_KEY }}
    with:
      review-app-client-id: ${{ vars.REVIEW_APP_CLIENT_ID }}
      checks: |
        run_step setup install npm ci
        run_step check lint npm run lint
        run_step check typecheck npx tsc --noEmit
        run_step check test npm test
```

The job's name, `Reviewer`, is why GitHub lists the workflow's checks as `Code Review / Reviewer / request`, `Code Review / Reviewer / checks` and `Code Review / Reviewer / Claude`, `Code Review / Reviewer / Codex` or `Code Review / Reviewer / Antigravity`, the last named after the engine that reviews. When no review runs, that check shows as skipped under `Code Review / Reviewer / needs.request.outputs.engine`, because GitHub doesn't work out the name of a job it skips. A name that depends on the engine can't be a required status check, and nothing should require it. Open a pull request to see the first review.

Repositories using the earlier workflow stay on `claude-code-review.yml@v1`, which keeps working (see [Versioning](#versioning)).

### Self-hosted example

The stub above runs the checks and review jobs on GitHub-hosted `ubuntu-latest`. To run them on self-hosted runners, pass `runs-on` from a repository variable that holds the runner as JSON and that whatever hosts your runners keeps up to date. This is how this repository's own organisation does it: the routing in its `it-works-on-local-dev/runners` repository keeps a `RUNS_ON_LINUX` variable in each of its private repositories pointing at its self-hosted runners while they're online, and at GitHub-hosted ones otherwise.

Self-hosted runners must give each job a freshly provisioned VM or container that is thrown away after the job and cannot reach its host or the machines other jobs run on. That means no mounted host Docker socket, no privileged mode, and no host namespaces or mounts, which rules out Actions Runner Controller runner pods in dind mode; otherwise, use a new VM for each job, for example from an autoscaler that creates a new VM for each just-in-time runner. Registering runners with `--ephemeral` or just-in-time on reused hardware is not enough. The checks job runs the PR's code, and the review job, sent to the same runners, holds the engine's credential and the app token, so on a reused machine, or from a container that can reach its host, code started by the checks job could outlive it and reach the review job's tokens. An Antigravity review also needs Docker on the review job's runner (see [Runners for Antigravity](#runners-for-antigravity)).

```yaml
jobs:
  review:
    name: Reviewer
    permissions:
      contents: read
    uses: it-works-on-local-dev/code-review/.github/workflows/code-review.yml@v2
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      # OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      REVIEW_APP_PRIVATE_KEY: ${{ secrets.REVIEW_APP_PRIVATE_KEY }}
    with:
      review-app-client-id: ${{ vars.REVIEW_APP_CLIENT_ID }}
      review-app-slug: my-review-app
      # The repository's own runners while they're online, GitHub-hosted otherwise: the runner
      # hosts keep the RUNS_ON_LINUX variable up to date. A /review on a PR from Dependabot runs
      # its install and checks on GitHub-hosted runners, so a bumped package never reaches ours
      runs-on: ${{ github.event.issue.user.login == 'dependabot[bot]' && '"ubuntu-latest"' || vars.RUNS_ON_LINUX || '"ubuntu-latest"' }}
      checks: |
        run_step setup install npm ci
        run_step check lint npm run lint
```

The `name`, `on` and the rest of the file are as in the hosted stub. The variable holds a JSON label string or array, the form `runs-on` takes, and the value after the last `||` is what the review runs on while the variable isn't set. The Dependabot check in front of it is there because the workflow reviews a Dependabot PR on a `/review`, and its checks job then installs and runs the PR's head, the bumped package included, on whatever `runs-on` your stub passes (on an `issue_comment` event, `github.event.issue.user` is the PR's author). The check covers Dependabot alone: if another bot opens dependency PRs in your repository, such as Renovate (`renovate[bot]`), add its login to the check, or test `github.event.issue.user.type == 'Bot'` instead to send every bot's PR to GitHub-hosted runners. A stub written earlier may still pick its runner with a job of its own before the review, such as a `Runner` job calling the `pick-runner.yml` picker in `it-works-on-local-dev/runners`, and pass `runs-on: ${{ needs.<job>.outputs.linux }}`. That still works, since any job that outputs a JSON label string or array does, but such a job starts on every event its `if:` lets through, so it copies the filter of the workflow's `request` job; its checks show as `Code Review / Runner / …`; when it's skipped or fails, the review is skipped too, with no reply to a `/review`; and the `RUNNER_STATUS_TOKEN` the picker takes belongs to the picker, not to this workflow.

The request job and the failure reply don't follow `runs-on`: they run on GitHub-hosted `ubuntu-slim` unless your stub passes [`request-runs-on`](#inputs) too.

### Let /iwol:setup write the stub

The `iwol` Claude Code plugin, from [it-works-on-local-dev/skills](https://github.com/it-works-on-local-dev/skills), has a setup skill, `/iwol:setup`. It asks which reviewer your repository uses and writes this stub as `code-review.yml` at `@v2` with your checks, secrets and inputs filled in. You can also write the stub by hand as above.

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
| `request-runs-on` | no | `"ubuntu-slim"` | The machine the request job and the failure reply run on, as JSON like `runs-on`. Each takes seconds, holds the app key and runs no PR code. GitHub bills a hosted job as a whole minute however short it is, so the default is the 1-core `ubuntu-slim`, whose minute costs a third of `ubuntu-latest`'s. A self-hosted runner here must meet the conditions in the [self-hosted example](#self-hosted-example), and a review request then gets its 👀 only once one of them is free. The request job checks `runs-on`'s JSON but can't check its own runner: a value that isn't a JSON label string or array stops both jobs before they start. An empty value, which is what an unset repository variable passes, means the default. |
| `default-reviewer` | no | `claude` | The engine, `claude`, `codex` or `antigravity`, used when a request names neither an engine nor a model. The default engine's credentials must be passed in your stub, or every run fails before the checks start. |
| `default-claude-model` | no | `opus` | The model a Claude review uses when its request names none: an alias or a full model ID. |
| `default-claude-effort` | no | `xhigh` | The effort a Claude review uses when its request names none: `low`, `medium`, `high`, `xhigh` or `max`. |
| `default-claude-credential` | no | `auto` | The credential a Claude review uses when its request names none: `sub` (`CLAUDE_CODE_OAUTH_TOKEN`), `api` (`ANTHROPIC_API_KEY`), or `auto`, which takes whichever of the two your stub passes, and the API key when it passes both. With `sub` or `api`, your stub must pass that secret, or every Claude review that names no credential fails. |
| `default-codex-model` | no | `gpt-6.2-sol` | The model a Codex review uses when its request names none: a `gpt-` model, bumped by hand (see [Codex models and efforts](#codex-models-and-efforts)). The value is checked on every run, even for Claude reviews, so anything that isn't a valid `gpt-` model fails every run. |
| `default-codex-effort` | no | `xhigh` | The effort a Codex review uses when its request names none: `low`, `medium`, `high`, `xhigh`, `max` or `ultra`. Checked on every run, so it must be valid even for Claude reviews. |
| `default-codex-credential` | no | `auto` | The credential a Codex review uses when its request names none: `sub` (`CODEX_AUTH_JSON`), `api` (`OPENAI_API_KEY`), or `auto`, which takes whichever of the two your stub passes, and the API key when it passes both. With `sub` or `api`, your stub must pass that secret, or every Codex review that names no credential fails. Checked on every run, so it must be valid even for Claude reviews. |
| `default-antigravity-model` | no | `gemini-4-neon` | The model an Antigravity review uses when its request names none: a `gemini-` model. A name with an effort on the end, such as `gemini-4-neon-high`, sets the model and that effort, in place of `default-antigravity-effort` (see [Antigravity models and efforts](#antigravity-models-and-efforts)). Checked on every run, so it must be valid even for other engines' reviews. |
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
| `CODEX_AUTH_JSON` | one of the engine's two | One of the Codex engine's two credentials, its `sub` credential: the `auth.json` of a stored ChatGPT login. For private repositories only. See [Codex credentials](#codex-credentials). |
| `GEMINI_API_KEY` | one of the engine's two | A Gemini API key: the Antigravity engine's `api` credential. |
| `ANTIGRAVITY_AUTH_JSON` | one of the engine's two | The Antigravity engine's `sub` credential: a JSON object holding the two files of a stored Google sign-in to agy, as `oauth_token` and `user_scope`. Experimental, and for private repositories only. See [Antigravity credentials](#antigravity-credentials). |
| `REVIEW_APP_PRIVATE_KEY` | yes | The review app's private key. |

The six engine credentials are each optional to GitHub, but the `default-reviewer` engine needs at least one of its two: without one, the run fails early. Another engine needs one only when a request names it, and a request naming an engine with no credential passed gets a reply naming that engine's two secrets. Pass both of an engine's secrets to let each review request choose between them with `sub` or `api`, as described under [What the workflow does](#what-the-workflow-does).

## Approving clean reviews

With `approve: true`, a clean review also submits a GitHub approval on the head it reviewed, and a later review that is not clean dismisses the bot's earlier approvals. A review is clean when:

- it has no findings,
- it covered every changed file,
- no check failed or is missing,
- every review thread the bot started is resolved, and
- the PR is still open and not a draft at the reviewed head.

**Never let this approval count toward required reviews, on any plan.** Whoever writes a pull request can obtain it: the reviewer reads the PR's own diff, and the checks are the PR's own scripts, so the author controls everything the verdict rests on. The author can even pick the automatic review's model, effort and credential, with a `/review` line in the PR description. Treat the approval as a visible signal only. Where your branch protection or rulesets require approvals, also require one from a person or team, through Code Owners or a ruleset's required reviewers. Do not remove the app's permissions instead: it needs them to post the review.

## Versioning

Releases are tagged `vX.Y.Z` by [release-please](https://github.com/googleapis/release-please) from conventional-commit PR titles, and each release's changes are listed in [CHANGELOG.md](CHANGELOG.md).

- **`@v1` is frozen at 1.2.1, the last 1.x release.** The workflow was `claude-code-review.yml` there, with Claude as its only engine. Public `@v1` stubs keep working, without Codex.
- **`@v2` moves.** From 2.0.0, the `v2` tag moves to each compatible release, so a stub at `@v2` receives fixes and features without changing.
- **Breaking changes get a new major tag.** Moving from `v1` to `v2` is a change to your stub, as is any later major. Migrating from `@v1` to `@v2` means:
  - the new path, `.github/workflows/code-review.yml@v2`, in place of `claude-code-review.yml@v1`;
  - the renamed inputs: `default-model`, `default-effort` and `default-credential` become `default-claude-model`, `default-claude-effort` and `default-claude-credential`;
  - the new words: `sub` and `api` in place of `oauth` and `api-key`, in the inputs and in `/review` lines, plus the optional engine word;
  - the job name `Reviewer`, so the checks read `Code Review / Reviewer / <job>`.
- **You can pin.** A stub may call a full tag such as `@v1.2.3` instead, and move it when you choose.

This organisation's other repositories call the workflow at `@v2`, so they get a change only once it's released. This repository's own [`review.yml`](.github/workflows/review.yml) calls it by its local path instead: a pull request that changes the workflow is reviewed by its own version when it opens, and a `/review` comment runs `main`'s.

## Adding and removing a secret

This section is for changing the workflow itself. Stubs pass secrets by name, which has two consequences: a secret added to the workflow reaches no caller until that caller's stub passes it, and GitHub will not start the workflow for a stub that passes a secret the workflow does not declare.

**Adding a secret.** Declare it as optional (`required: false`), so stubs that do not pass it yet keep working. Then add it to the stub in every place one is written down, in step with the workflow:

- the stub in the workflow's header comment,
- this repository's [`.github/workflows/review.yml`](.github/workflows/review.yml),
- the stub file the setup skill writes as `code-review.yml`,
- the tables and stubs in this README, and
- the stub template in the setup skill of [it-works-on-local-dev/skills](https://github.com/it-works-on-local-dev/skills), which must change in step with this repository.

**Removing or renaming a secret** is the reverse, and riskier. A stub that still passes the old name stops working the moment `v2` moves to the release that dropped it. Either keep the old name declared as optional until every stub has stopped passing it, or make the removal a major release. A rename is an addition followed, later, by a removal.
