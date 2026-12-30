# code-review

A reusable GitHub Actions workflow, [`.github/workflows/code-review.yml`](.github/workflows/code-review.yml), that has Anthropic Claude, OpenAI Codex or Google Antigravity review your repository's pull requests. It runs your repository's own checks, reads the diff, posts each finding as an inline comment and a summary comment, and does it all as your own GitHub App. You call it from a short workflow file, a stub, in your repository.

The comments in the workflow file are the authority on how each step works. This README and the pages under [`docs/`](docs/) cover what you need to use it.

## Set it up

You need [a GitHub App](docs/SETUP.md#create-the-github-app) for the review to post as, a stub workflow that calls this workflow, a Node version file in your repository (`.nvmrc` unless you set `node-version-file`, plus a `packageManager` field in `package.json` if you use pnpm), and three values stored in your repository: the app's client ID, its private key, and [a credential](docs/CONFIGURATION.md#secrets) for the engine you review with.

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

## Documentation

| Document | Covers |
| --- | --- |
| [How it works](docs/HOW_IT_WORKS.md) | When a review starts and what `/review` accepts, what a review does and posts, what happens when one fails, the review log, and how the engine, model, effort and credential are chosen |
| [Security model](docs/SECURITY_MODEL.md) | How secrets stay away from a pull request's code, and the check every review's output passes before it's posted |
| [Set it up](docs/SETUP.md) | Creating the GitHub App, storing its values and an engine's credential, the names of the checks, and letting `/iwol:setup` write the stub |
| [Self-hosted runners](docs/SELF_HOSTED_RUNNERS.md) | What a self-hosted runner must guarantee, and an example stub that uses one |
| [Configuration](docs/CONFIGURATION.md) | Every input and secret the stub can pass, and approving clean reviews |
| [Reviewing with Claude](docs/CLAUDE_ENGINE.md) | Claude's models and credentials, and what it can and can't do in a review |
| [Reviewing with Codex](docs/CODEX_ENGINE.md) | Codex's models, efforts, credentials and runners, what OpenAI permits, and what it can and can't do in a review |
| [Reviewing with Antigravity](docs/ANTIGRAVITY_ENGINE.md) | Antigravity's models, efforts, credentials and runners, what Google permits, and what it can and can't do in a review |
| [Versioning](docs/VERSIONING.md) | The `v1` and `v2` tags, pinning a release, and migrating from `@v1` to `@v2` |
| [Maintaining the workflow](docs/MAINTAINING.md) | Adding, renaming and removing a secret when changing the workflow itself |
