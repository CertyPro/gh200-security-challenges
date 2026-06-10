# Lab 06 - pull_request_target risk

**GH-200 domain 5.0** - Understand the security implications of workflow triggers.

## Background

Two events look similar but behave very differently when a workflow handles pull requests from **forks**:

- **`pull_request`** - the workflow runs in the context of the **fork** (the pull request's head). The `GITHUB_TOKEN` is **read-only** for pull requests from forks, and **no secrets are passed** to the run. This is the safe default for validating untrusted contributions.
- **`pull_request_target`** - the workflow runs in the context of the **base** repository (your repo's default branch). The `GITHUB_TOKEN` has its normal **write** permissions and **secrets are available**. Crucially, it runs the workflow file from the base branch, but if you then check out the pull request head, you are pulling in **untrusted code from the fork** into a privileged context.

That combination is the footgun. If a workflow uses `pull_request_target` **and** checks out and executes the pull request's code (running its build scripts, installing its dependencies, running its tests), an attacker can open a pull request whose code steals your secrets or misuses the write-scoped token. They never need merge access - just the ability to open a pull request.

## Why `pull_request_target` exists at all

It is legitimately useful when you need a small amount of privileged work on a fork pull request **without running the fork's code** - for example, labelling a pull request, posting a welcome comment, or assigning a reviewer. In those cases you read pull request metadata and use the token, but you do **not** check out or execute the contributor's code.

## What is wrong (the dangerous pattern)

Study this; do **not** add it to a repository:

```yaml
# DANGEROUS - do not use
on:
  pull_request_target:        # privileged context: write token + secrets
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}   # checks out UNTRUSTED fork code
      - run: npm ci && npm test                            # runs UNTRUSTED code with secrets present
```

Because secrets and a write token are present, the attacker's `npm` lifecycle scripts (or test code) run with access to them. This is a classic secret-exfiltration vector.

> This repository contains **no** workflow using `pull_request_target`, by design. The pattern is shown here only as text so nothing risky can run.

## What to learn

- For validating untrusted contributions (build, lint, test forked code), use **`pull_request`**. It deliberately withholds secrets and write access.
- Reserve **`pull_request_target`** for trusted, metadata-only tasks that must **not** check out the fork's code.
- If you genuinely need to build forked code *and* later run a privileged step, split it into two workflows: one `pull_request` workflow does the untrusted build and uploads results as an artefact; a separate `workflow_run` (or manually gated) workflow consumes the artefact in a privileged context. Add an environment with required reviewers (Lab 04) before anything privileged runs.
- Never interpolate untrusted pull request fields (title, body, branch name) directly into a `run:` script - that enables script injection. Pass them through `env:` and quote them.

## The task

1. Decide which trigger each scenario needs:
   - a) Build and test code from a forked pull request.
   - b) Automatically label a fork pull request as `community`.
   - c) Comment "thanks for contributing" on every new fork pull request.
2. For (a), explain why secrets must not be available.
3. Rewrite the dangerous pattern above safely for scenario (b).

## How to verify

- Scenario (a) uses `pull_request` and never references secrets.
- Scenarios (b) and (c) may use `pull_request_target` but must **not** check out or run the fork's code; they only use the API/token on metadata.
- Check your answers against [`solutions/README.md`](../../solutions/README.md#lab-06).
