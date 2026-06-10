# Lab 01 - Token permissions (least privilege)

**GH-200 domain 5.0** - Configure `GITHUB_TOKEN` permissions for least privilege.

## Background

Every workflow run is given an automatically generated secret called `GITHUB_TOKEN`. GitHub creates it at the start of each run and revokes it when the run finishes. Your jobs use it to interact with the repository: checking out code, pushing commits, commenting on pull requests, creating releases, and so on.

The problem is the **default scope**. Depending on your repository or organisation settings, the default `GITHUB_TOKEN` can be granted broad read and write access across many scopes (contents, packages, pull requests, issues, deployments and more). If a workflow runs a malicious or compromised step - for example a tampered third-party action or an injected script - that step inherits the token's full permissions and can push code, publish packages, or alter pull requests.

The principle of least privilege says: grant only the scopes a job actually needs, and nothing more.

## What is wrong

Look at [`.github/workflows/insecure-token.yml`](../../.github/workflows/insecure-token.yml).

- The workflow declares **no `permissions:` block**, so it relies on the repository default. On many repositories that default is read and write across all scopes.
- A typical CI job that only builds and tests code needs nothing more than `contents: read`. Granting write scopes it never uses widens the blast radius if any step is compromised.

## What to learn

- `permissions:` can be set at the **workflow level** (applies to every job) or the **job level** (overrides the workflow level for that job).
- Setting `permissions: {}` grants **no** scopes at all. Setting `permissions: read-all` grants read across all scopes. You can also set individual scopes.
- The safest baseline for most CI is to start from nothing and add only what you need:

  ```yaml
  permissions:
    contents: read
  ```

- Common scopes you will meet: `contents`, `pull-requests`, `issues`, `packages`, `id-token`, `deployments`, `checks`, `actions`.
- The `id-token: write` scope is special: it is required to request an **OIDC** token for keyless authentication to a cloud provider. Only add it to the specific job that needs it.
- Organisation and repository administrators can set the default token permission to "read-only" under **Settings > Actions > General > Workflow permissions**. This is a strong organisation-wide hardening control, but individual workflows should still declare explicit permissions so they are self-documenting and portable.

## The task

1. Add an explicit least-privilege `permissions:` block to the workflow.
2. Decide whether it belongs at the workflow level or the job level. For a single-job CI workflow that only reads code, the workflow level is fine.
3. Confirm the build still works with the reduced scope.

A correct minimal CI permission set looks like:

```yaml
permissions:
  contents: read
```

If a later job needs to comment on a pull request, give **only that job** the extra scope:

```yaml
jobs:
  comment:
    permissions:
      contents: read
      pull-requests: write
```

## How to verify

- Open a workflow run and expand the **Set up job** step. GitHub logs the exact token permissions granted for that run. Confirm only the scopes you declared appear, and the rest show as `none`.
- Compare against [`.github/workflows/secure-example.yml`](../../.github/workflows/secure-example.yml), which sets `permissions: contents: read` at the top.
- The corrected approach and rationale are in [`solutions/README.md`](../../solutions/README.md#lab-01).
