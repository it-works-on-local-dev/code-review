# Reviewing with Claude

Claude is the default engine: a review that names neither an engine nor a model runs on it, unless your stub sets another `default-reviewer`. Ask for it by name with `/review claude`, a model alias such as `opus`, or a `claude-` model; the request grammar, the `default-claude-*` inputs and the secrets are documented under [What the workflow does](HOW_IT_WORKS.md), [Inputs](CONFIGURATION.md#inputs) and [Secrets](CONFIGURATION.md#secrets).

## Claude models and efforts

Claude takes an alias (`opus`, `sonnet`, `haiku`, `fable` or `best`) or a full model ID. An alias resolves to the newest model of that name known to the Claude Code inside the pinned [`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action). Dependabot keeps that pin current in this repository, which is how an alias moves on to a newer model without you changing anything.

The efforts are listed with the other engines' under [Engine, model, effort and credential](HOW_IT_WORKS.md#engine-model-effort-and-credential).

## Claude credentials

Pass one or both of the Claude engine's two secrets, described under [Secrets](CONFIGURATION.md#secrets); with both, `/review claude sub` or `/review claude api` chooses. Store them with:

```sh
gh secret set CLAUDE_CODE_OAUTH_TOKEN   # a token from `claude setup-token`
# and/or
gh secret set ANTHROPIC_API_KEY
```

## What Claude can and can't do in a review

- **It reads the checkout and three directories outside it.** The checkout is the PR's head, and the three hold the base branch's review rules, the check results, and the diffs with the PR's conversation. Its file tools get no allow rule, which would let them read any path, so it searches with `grep` and `find`, which stay in those directories. Reads of `/proc`, where its own environment holds the tokens, are denied.
- **It works without git or `gh`.** The diffs and the PR's conversation are written to files for it instead. Both are denied outright: `gh` could send what Claude read to any server, and git's configuration holds the app token, so git's directory is moved out of the checkout too.
- **It runs only read-only commands.** The workflow sets Claude Code's default permission mode, and nobody is there to approve a prompt, so a command outside Claude Code's built-in read-only ones is denied.
- **Its review rules are the base branch's `AGENTS.md` files.** They're copied from the base branch to a directory outside the checkout. When a PR changes an `AGENTS.md`, Claude reviews that change like any other, and is told not to apply the PR's version as a rule.
- **It loads no instructions or settings from the checkout.** No `CLAUDE.md`, `AGENTS.md`, `.claude/` directory or `.mcp.json` there configures it, at the root or in a subdirectory, whether it's the PR's or the base branch's. Claude can still read those files, but at the root it sees the base branch's version: before Claude starts, the action [swaps them](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md#which-files-come-from-the-base-branch-on-pull-requests), or removes them when the base branch has none, and keeps the PR's copies under `.claude-pr/`. A PR's changes to them are in the diff as usual.
- **The workflow posts its findings.** The action's inline-comment tool is denied, so Claude posts nothing itself: it returns its findings as structured output, and the workflow posts them once the output has passed [the check](SECURITY_MODEL.md#checking-the-output-before-its-posted).
- **It gets one Claude credential**, the one the review runs on, and no other engine's.

For what the reply says when a Claude review fails, and what its log holds, see [When a review fails](HOW_IT_WORKS.md#when-a-review-fails) and [The review log](HOW_IT_WORKS.md#the-review-log).
