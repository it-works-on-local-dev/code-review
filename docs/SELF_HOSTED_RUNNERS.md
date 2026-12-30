# Self-hosted example

[The stub in the README](../README.md#add-the-stub) runs the checks and review jobs on GitHub-hosted `ubuntu-latest`. To run them on self-hosted runners, pass `runs-on` from a repository variable that holds the runner as JSON and that whatever hosts your runners keeps up to date. This is how this repository's own organisation does it: the routing in its `it-works-on-local-dev/runners` repository keeps a `RUNS_ON_LINUX` variable in each of its private repositories pointing at its self-hosted runners while they're online, and at GitHub-hosted ones otherwise.

Self-hosted runners must give each job a freshly provisioned VM or container that is thrown away after the job and cannot reach its host or the machines other jobs run on. That means no mounted host Docker socket, no privileged mode, and no host namespaces or mounts, which rules out Actions Runner Controller runner pods in dind mode; otherwise, use a new VM for each job, for example from an autoscaler that creates a new VM for each just-in-time runner. Registering runners with `--ephemeral` or just-in-time on reused hardware is not enough. The checks job runs the PR's code, and the review job, sent to the same runners, holds the engine's credential and the app token, so on a reused machine, or from a container that can reach its host, code started by the checks job could outlive it and reach the review job's tokens. An Antigravity review also needs Docker on the review job's runner (see [Runners for Antigravity](ANTIGRAVITY_ENGINE.md#runners-for-antigravity)).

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

The request job and the failure reply don't follow `runs-on`: they run on GitHub-hosted `ubuntu-slim` unless your stub passes [`request-runs-on`](CONFIGURATION.md#inputs) too.
