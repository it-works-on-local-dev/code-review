# Set it up

## Create the GitHub App

1. Create a GitHub App, under your user or organisation's **Settings → Developer settings → GitHub Apps → New GitHub App**. Its name gives it a slug, its login without `[bot]`, and reviews will be posted as `<app slug>[bot]`. You can leave the webhook inactive.
2. Under **Repository permissions**, set **Contents** to **Read-only**, and **Pull requests** and **Issues** to **Read and write**. The review fetches your base branch with the app's token, which a private repository refuses without Contents, and needs the other two to post comments and reactions, and to submit and dismiss approvals.
3. Create the app, note its **Client ID**, and generate a **private key** (a `.pem` file).
4. Install the app on the repository you want reviewed.
5. Store the client ID and private key in that repository:

   ```sh
   gh variable set REVIEW_APP_CLIENT_ID --body "<the app's client ID>"
   gh secret set REVIEW_APP_PRIVATE_KEY < path/to/private-key.pem
   ```

6. Store one or both of an engine's two credentials (see [Secrets](CONFIGURATION.md#secrets)). With both, a `/review` line can choose which one a review runs on with `sub` or `api`.

   For Claude, set `CLAUDE_CODE_OAUTH_TOKEN` and/or `ANTHROPIC_API_KEY`; see [Claude credentials](CLAUDE_ENGINE.md#claude-credentials) for how to get and store each. For Codex, set `OPENAI_API_KEY` and/or `CODEX_AUTH_JSON`; see [Codex credentials](CODEX_ENGINE.md#codex-credentials). For Antigravity, set `GEMINI_API_KEY` and/or `ANTIGRAVITY_AUTH_JSON`; see [Antigravity credentials](ANTIGRAVITY_ENGINE.md#antigravity-credentials).

If you want a thank-you to the app to get a 🎉, pass the app's slug as `review-app-slug`. Reviews are requested with `/review` either way.

## Add the stub

Copy [the stub in the README](../README.md#add-the-stub) into your repository.

The job's name, `Reviewer`, is why GitHub lists the workflow's checks as `Code Review / Reviewer / request`, `Code Review / Reviewer / checks` and `Code Review / Reviewer / Claude`, `Code Review / Reviewer / Codex` or `Code Review / Reviewer / Antigravity`, the last named after the engine that reviews. When no review runs, that check shows as skipped under `Code Review / Reviewer / needs.request.outputs.engine`, because GitHub doesn't work out the name of a job it skips. A name that depends on the engine can't be a required status check, and nothing should require it. Open a pull request to see the first review.

Repositories using the earlier workflow stay on `claude-code-review.yml@v1`, which keeps working (see [Versioning](VERSIONING.md)).

## Let /iwol:setup write the stub

The `iwol` Claude Code plugin, from [it-works-on-local-dev/skills](https://github.com/it-works-on-local-dev/skills), has a setup skill, `/iwol:setup`. It asks which reviewer your repository uses and writes the stub as `code-review.yml` at `@v2` with your checks, secrets and inputs filled in. You can also write the stub by hand as above.
