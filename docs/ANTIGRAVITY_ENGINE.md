# Reviewing with Antigravity

**Experimental.** The Antigravity engine runs Google's Antigravity CLI, `agy`, headless. To you it reviews the way the other engines do: it runs after your checks, reads the diff, and the workflow posts its findings as inline comments and a summary, as your app. Ask for it with `/review antigravity`, a `gemini-` model, or `default-reviewer: antigravity`; the request grammar, the `default-antigravity-*` inputs and the secrets are documented under [What the workflow does](HOW_IT_WORKS.md), [Inputs](CONFIGURATION.md#inputs) and [Secrets](CONFIGURATION.md#secrets).

## Antigravity models and efforts

The workflow accepts any `gemini-` model; `agy models` lists the ones your account has. The default is `gemini-4-neon` at `xhigh`. Antigravity also offers Claude models, which this engine doesn't: a `claude-` word always means the Claude engine.

`agy models` lists each model with an effort on the end, such as `gemini-4-neon-high`. The workflow reads such a name as the model and that effort, so `/review gemini-4-neon-high` runs `gemini-4-neon` at `high`, and a name copied from `agy models` just works, in a request or in `default-antigravity-model`. A request that also names a different effort, such as `/review gemini-4-neon-high xhigh`, fails as taking two efforts.

The efforts are `low`, `medium`, `high`, `xhigh` and `max`, but each model has only some of them: at the time of writing, Neon goes up to `xhigh` and Carbon to `high`. The workflow keeps no table of them. A review at an effort its model lacks fails, and the reply quotes agy's own message saying which efforts the model has.

agy is pinned by version, downloaded from Google for the runner's architecture and checked against a pinned SHA-512, and the container image it runs in, a stock `ubuntu:24.04`, is pinned by digest. A pinned agy ages: a stale one is the likeliest way for the stored login to break, so bump it when Google releases a new one.

## Antigravity credentials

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

## What Google permits

- **Google documents the API key for CI.** The documented automation routes are a Gemini API key and Vertex AI; this workflow supports the first.
- **The stored login relies on undocumented files.** The two files are how agy stores a sign-in on Linux today, not an interface Google offers, so any agy release may change them and break `sub` reviews.
- **Your own login, in a private repository, never shared.** Antigravity's terms permit the unmodified CLI in headless mode, and prohibit using its OAuth tokens outside the official runtime and sharing one person's entitlement. The workflow runs Google's own `agy` binary, unmodified, with the login. Use `ANTIGRAVITY_AUTH_JSON` only in a private repository, with your own sign-in, and never let it serve other people's reviews.
- **The worst stated penalty is losing Antigravity access.** The terms name suspension of Antigravity access, not of your Google account. Whether a personal subscription login in your own CI is within the terms hasn't been confirmed by Google: an answer on Google's developer forum says it is, but it isn't confirmed as Google staff.

## What Antigravity can and can't do in a review

- **It reads files, one at a time, inside a container.** agy has no read boundary of its own: in its headless mode it reads any file its process can, unless a deny rule names it. So it runs in a throwaway Docker container that holds only the checkout, the diffs, the base branch's review rules and the check results, read-only, and agy's own home. The runner's environment and files, the GitHub token, the app key and the Docker socket don't exist for it. It runs as the runner's user with every capability dropped and a read-only root filesystem.
- **Its tools are refused everything but reading.** Its permission rules refuse shell commands, file writes, URL fetches and MCP tools, and refuse reads of its home (where the login is) and of `/proc` (its environment). It has no directory listing or search either, so the workflow tells it how many diff files there are, and it finds surrounding code by the paths the diff and imports name. It may miss a call site it would have searched for, and says so in its note. A read it needed that was refused makes the review partial, by its own account: the review log lists every read and whether it was refused.
- **It loads no instructions from the PR.** Its working directory is an empty one, never the checkout, so a PR's `AGENTS.md`, `GEMINI.md` and `.agents/hooks.json` neither steer it nor run. The base branch's review rules are the only rules it reads.
- **It can search the web.** agy has a web-search tool that no permission rule covers. A search sends only a query to Google, who already have the prompt; the prompt tells it not to search.
- **The workflow posts its findings**, as for the other engines.

## Runners for Antigravity

- **It needs Docker.** An Antigravity review runs agy with `docker run`, so its review job's runner needs a Docker daemon, as GitHub's Ubuntu runners have; without one the review fails with "An Antigravity review needs Docker on the review runner". The daemon must be able to bind-mount the runner's workspace and temp directory, so a daemon that sees a different filesystem, such as a remote one, won't do.
- **x64 and ARM64.** agy is downloaded for the Docker daemon's architecture, `amd64` or `arm64`.
- A self-hosted runner still needs the isolation described in [Self-hosted example](SELF_HOSTED_RUNNERS.md).

## What hasn't been tested with Antigravity

- **The `api` route** has had no run: it ships untested until a Gemini API key exists.
- **The stored login's lifetime.** A static copy of a sign-in was still working 17 hours later, and a run that refreshed its copy didn't invalidate the stored original. A login stored as the secret on 2026-12-08 and not reset since still ran a `sub` review on 2026-12-16, over 7 days later, in an org repo's normal use rather than a planned re-test. Longer lifetimes are untested: a re-test at one month (2027-01-07) will be recorded here.
- **Concurrent reviews on one login** look fine from the refresh test, but nothing documents them.
