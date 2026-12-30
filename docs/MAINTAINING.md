# Maintaining the workflow

## Adding and removing a secret

This page is for changing the workflow itself. Stubs pass secrets by name, which has two consequences: a secret added to the workflow reaches no caller until that caller's stub passes it, and GitHub will not start the workflow for a stub that passes a secret the workflow does not declare.

**Adding a secret.** Declare it as optional (`required: false`), so stubs that do not pass it yet keep working. Then add it to the stub in every place one is written down, in step with the workflow:

- the stub in the workflow's header comment,
- this repository's [`.github/workflows/review.yml`](../.github/workflows/review.yml),
- the stub file the setup skill writes as `code-review.yml`,
- [the stub in the README](../README.md#add-the-stub), the one in [Self-hosted example](SELF_HOSTED_RUNNERS.md) and the tables in [Configuration](CONFIGURATION.md), and
- the stub template in the setup skill of [it-works-on-local-dev/skills](https://github.com/it-works-on-local-dev/skills), which must change in step with this repository.

**Removing or renaming a secret** is the reverse, and riskier. A stub that still passes the old name stops working the moment `v2` moves to the release that dropped it. Either keep the old name declared as optional until every stub has stopped passing it, or make the removal a major release. A rename is an addition followed, later, by a removal.
