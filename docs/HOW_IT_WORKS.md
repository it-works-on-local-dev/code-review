# What the workflow does

The workflow is triggered only by `workflow_call`, so it does nothing until a stub in your repository calls it.

## When it reviews

- **By itself.** When a pull request opens, or each time it's marked ready for review, it reviews the PR if the PR is not a draft, its branch is in the same repository, and it was not opened by a bot. Such a review replaces a review still running for the PR.
- **On request.** It reviews when someone with write or admin access on the repository comments on the PR with a line starting `/review`. A request reaches any PR whose branch is in the repository, including the ones the automatic review skips: drafts, PRs opened by Dependabot or another bot, PRs into a branch other than the one your stub names, and closed or merged PRs. It's the usual way to get a Dependabot PR reviewed. The workflow accepts a comment from the repository's owner, a member of the organisation that owns it, or a collaborator on it (a comment whose `author_association` is `OWNER`, `MEMBER` or `COLLABORATOR`), then checks the commenter's repository permission itself. An owner, member or collaborator without write or admin access gets a reply starting `Review request failed:` from the workflow's first job, and nothing else runs. A `/review` from anyone else is ignored, with no reply. The line is `/review [claude|codex|antigravity] [model] [effort] [sub|api]`: an engine, a model, an effort and a credential, each optional and in any order. `/review`, `/review sonnet`, `/review high`, `/review opus max`, `/review max opus`, and `/review api opus` all work. The Codex forms are `/review codex` and `/review gpt-6.1-sol ultra` (see [Reviewing with Codex](CODEX_ENGINE.md)), and the Antigravity ones `/review antigravity`, `/review gemini-4-neon high` and `/review gemini-4-neon-high` (see [Reviewing with Antigravity](ANTIGRAVITY_ENGINE.md)). If it cannot parse the request it replies with a comment starting `Review request failed:` and does not review.
- **Not with a mention.** Only a `/review` line requests a review. If you set `review-app-slug`, a comment that mentions `@<slug>` from any owner, organisation member or collaborator, with or without write access, also reaches the workflow, so a thank-you to the bot gets a 🎉 reaction. A comment with a `/review` line is reviewed whether or not it also mentions or thanks the bot, so a thank-you with a `/review` line gets both. Without `review-app-slug`, nothing gets the 🎉.
- **Never for forks.** A pull request whose branch lives in a fork is never reviewed, automatically or on request.

## What a review does

1. It reacts 👀 to whatever started the review: the PR description for the automatic review, or the request comment. The 👀 stays after the review finishes.
2. It runs your repository's own checks (the `checks` input) and gives the reviewer their results, so it reads real lint, type and test failures instead of guessing at them.
3. The reviewer reads the diff and returns its findings as structured output. The workflow checks every comment body (see [Checking the output before it's posted](SECURITY_MODEL.md#checking-the-output-before-its-posted)) and, only when they're clean, posts one inline comment per finding, on the line it concerns, on the reviewed head. A finding on a line GitHub won't accept for an inline comment isn't lost: it stays in the summary.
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

## When a review fails

An automatic review that fails leaves a red `Code Review / Reviewer / Claude`, `Code Review / Reviewer / Codex` or `Code Review / Reviewer / Antigravity` check (named after the engine), with no comment (unless its summary is withheld, below), and one that fails before the review starts, such as a missing credential, leaves a red `Code Review / Reviewer / request` check, with the review check skipped, so a successful re-run leaves nothing stale behind. A requested review that fails, times out or is cancelled gets a reply starting `Review didn't finish`. When a Claude review's own run ended in an error, such as `Credit balance is too low` or a usage limit, which a retry won't fix, the run shows that error as a `Claude review failed` annotation and in its summary, and the reply quotes it: `Claude stopped with an error: <error>`. The error is cut to one line of at most 200 characters, with any long token-like word redacted. A Codex review's reply doesn't quote Codex's error, because the Codex action reports none; it says `Codex's run failed; its error is in the run log`, and on a review that ran on `sub` it adds a hint to run `codex login` and reset `CODEX_AUTH_JSON` (see [What OpenAI permits](CODEX_ENGINE.md#what-openai-permits)). An Antigravity review's reply quotes agy's own error when agy stopped before the model ran, such as `gemini-4-carbon has no "xhigh" effort (available: low, medium, high)` or `authentication failed or timed out`, cut and redacted the same way, and otherwise says `Antigravity's run failed; its error is in the run log`; on `sub` it adds a hint to sign in again and reset `ANTIGRAVITY_AUTH_JSON`. Without one, the reply says the review may have hit the 60-minute limit or been replaced by a newer one. When the review summary or any inline comment body contains a credential-shaped string, nothing from the review is posted, the review log isn't uploaded, and the workflow posts one notice starting `Review output withheld:` with a link to the run; a requested review gets that instead of `Review didn't finish`, and an automatic one gets it along with the red check named after the engine (such as `Code Review / Reviewer / Claude`), and the notice stays on the PR after a successful re-run.

## The review log

Each review run uploads its review log, unless the summary is withheld or a credential-shaped string turns up in the log itself (the summary still posts in that case if it is clean), as an artifact named `code-review-pr<PR>-<sha>-attempt<n>`: the PR number, the reviewed head (the sha on the summary's `Reviewed head:` line) and the run attempt. For a Claude review the artifact holds the execution log (every tool call, then a result block listing the permission denials and the total cost); for a Codex review it holds `codex-final-message.json`, Codex's structured final message, instead, and for an Antigravity review `antigravity-steps.jsonl`, agy's step log: one line per step, each file it read with whether the read succeeded or was refused, then the result. Either way it also holds the check output, and the diffs and PR conversation the reviewer read, so a suspected reviewer miss can be investigated. It is kept for 14 days.

## Engine, model, effort and credential

A request may name any of the four, in any order, each optional.

- **Engine.** `claude`, `codex` or `antigravity`. With no engine word, a model word implies its engine: `gpt-` models mean Codex, `gemini-` models mean Antigravity, and `opus`, `sonnet`, `haiku`, `fable`, `best` and `claude-` models mean Claude. With neither, the review uses the `default-reviewer` input, `claude` unless you set another. An engine word that contradicts the model, two engine words, or two models fail the request.
- **Model.** For Claude, an alias or a full model ID; see [Claude models and efforts](CLAUDE_ENGINE.md#claude-models-and-efforts). For Codex, a `gpt-` model; see [Codex models and efforts](CODEX_ENGINE.md#codex-models-and-efforts). For Antigravity, a `gemini-` model, which may carry its effort on the end; see [Antigravity models and efforts](ANTIGRAVITY_ENGINE.md#antigravity-models-and-efforts).
- **Effort.** Claude and Antigravity take `low`, `medium`, `high`, `xhigh` or `max`. Codex takes those and `ultra`; `ultra` on a Claude or Antigravity review fails the request.
- **Credential.** `sub` or `api`, resolved per engine: `sub` is `CLAUDE_CODE_OAUTH_TOKEN`, `CODEX_AUTH_JSON` or `ANTIGRAVITY_AUTH_JSON`, and `api` is `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GEMINI_API_KEY`. Your stub must pass that secret. The old words `oauth` and `api-key` fail the request with a hint to `sub` and `api`.

Anything a request leaves out uses the engine's own defaults: `default-claude-model`, `default-claude-effort` and `default-claude-credential` for Claude, the three `default-codex-*` inputs for Codex, and the three `default-antigravity-*` inputs for Antigravity. Each engine reads only its own. A credential of `auto` takes whichever of the engine's two secrets your stub passes, and the API key when it passes both. To offer the choice, set both and pass both in your stub.

The `default-reviewer` must have a credential in your stub, or the run fails early. A request that names an engine whose credential your stub doesn't pass gets a reply naming that engine's two secrets, and a comment naming a credential your stub doesn't pass is refused the same way. The review is handed only the credential it runs on, so the other is never used, not even by the action's inline-comment classifier, which calls the API with the key whenever it has one.

For the automatic review, the request is the PR description's last line starting `/review`, read the same way as a comment's (`/review haiku low`, `/review codex max`; if your stub passes no secret for the named engine, that line is ignored with a warning and the defaults apply). A comment's failed request gets a `Review request failed:` reply; the description's line is lenient: a line the workflow can't parse is ignored, with only a warning in the run log, and the review uses the defaults. A credential in the description that your stub doesn't pass is ignored with a warning too, and the line's engine, model and effort still apply (the review then uses that engine's default credential, and fails if your stub doesn't pass its secret).
