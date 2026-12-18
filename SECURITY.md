# Security policy

## Reporting a vulnerability

Please don't open a public issue for a security problem. Report it privately through
GitHub's **Security → Report a vulnerability** form on this repository, with the steps to
reproduce it, the ref your stub calls the workflow at (`@v2`, a release tag such as `@v2.2.1`,
or a commit), the engine and credential the review ran on (Claude, Codex or Antigravity, on
`sub` or `api`), and whether its jobs ran on GitHub-hosted or self-hosted runners. For a stub
at `@v2`, give the date of the run too: the tag moves to each new release.

You can expect a first reply within a week. Fixes ship in a new release, and the release
workflow moves the `v2` tag to it, so a stub at `@v2` gets the fix on its next run without
changing. A stub pinned to a release tag or a commit keeps the old code until you move its ref.
Fixes land on the current major, `v2`: `@v1` is frozen at 1.2.1, its last release.

## Scope

The workflow runs in each calling repository with the secrets its stub passes: the review app's
private key and one or more engine credentials, which are API keys, a Claude Code OAuth token
or a stored ChatGPT or Google login. Its checks job runs the pull request's own code, with no
secrets and a read-only token. Its review job holds the app token and the one credential the
review runs on, runs no PR code, and gives the AI reviewer the PR's files, diff and
conversation to read. The workflow checks the reviewer's output for credential-shaped strings
before posting it as comments, and with `approve: true` it approves a clean review. The README
lists the boundaries it keeps under
[How it keeps secrets away from PR code](README.md#how-it-keeps-secrets-away-from-pr-code).

In scope:

- a way for PR content, a comment or a `/review` line to make the workflow expose a secret,
  the app token or a stored login, or run PR code in a job that holds one or on a runner the
  stub didn't choose;
- a way to make it act outside the PR it reviews, such as commenting on or approving another
  PR, or writing to the repository;
- a review started where [What the workflow does](README.md#what-the-workflow-does) says none
  should be, such as by a commenter without write access, or for a PR from a fork;
- this repository's own workflows, the release workflow that moves `v2` among them.

Out of scope:

- a stub or runner that ignores the README's requirements, such as `secrets: inherit`, or a
  self-hosted runner that is reused between jobs or can reach its host (see
  [Self-hosted example](README.md#self-hosted-example));
- what a review says, or whether it approves: a PR's own content can steer both, which is why
  the approval is only a signal (see
  [Approving clean reviews](README.md#approving-clean-reviews)), and a missed bug or a wrong
  finding isn't a vulnerability;
- bugs in the engines themselves (Claude Code, the Codex CLI, agy) or in Anthropic's, OpenAI's
  and Google's services. How this workflow sets them up and confines them is in scope.
