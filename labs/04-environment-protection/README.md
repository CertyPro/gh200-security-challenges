# Lab 04 - Environment protection

**GH-200 domain 5.0** - Use environments, required reviewers and deployment protection rules.

## Background

An **environment** in GitHub Actions (for example `staging` or `production`) is a named deployment target that you can wrap in protection rules. When a job declares `environment: production`, GitHub enforces those rules before the job is allowed to run. This is how you stop an arbitrary push or pull request from deploying straight to production, and how you scope production secrets so only approved deployments can read them.

Environments are configured in the repository under **Settings > Environments**, not in the workflow file. The workflow simply references the environment by name.

## What to learn

The protection rules you should know for GH-200:

- **Required reviewers.** Up to six users or teams who must approve before the job runs. The job pauses in a "Waiting" state until someone approves. This gives you a human gate on production deployments.
- **Wait timer.** A configurable delay (in minutes) before the deployment proceeds, giving you a window to cancel a bad release.
- **Deployment branch and tag policies.** Restrict which branches or tags may deploy to the environment - for example, only `main` or only tags matching `v*` may deploy to `production`. This prevents a feature branch from reaching production at all.
- **Environment secrets and variables.** Secrets attached to an environment are only available to jobs that target that environment **and pass its protection rules**. This is far safer than putting production credentials in repository-wide secrets.

A workflow opts in like this:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://example.com
    permissions:
      contents: read
      id-token: write   # only if deploying to a cloud via OIDC
    steps:
      - run: echo "Deploying after required reviewers approved"
```

Combining environment protection with **OIDC** is a strong pattern: the production cloud credentials are never stored as static secrets, and the short-lived OIDC token is only issued to a deployment job that has passed required-reviewer approval and branch policy.

## The task

There is no insecure workflow to run for this lab, because protection rules live in repository settings. Instead, design the controls:

1. In a repository you control, create an environment named `production`.
2. Add **at least one required reviewer**.
3. Add a **deployment branch policy** that only allows `main` to deploy.
4. Optionally add a short wait timer.
5. Move any production credentials from repository secrets into **environment secrets** on `production`.
6. Add a job that declares `environment: production` and confirm it pauses for approval.

## How to verify

- Trigger the deploy job. It should enter a **Waiting** state and show "Review pending deployments". Only after an authorised reviewer approves does it continue.
- Attempt to deploy from a branch other than `main`. The deployment branch policy should block it.
- Confirm the environment secret is unavailable to jobs that do not target `production`.
- The full corrected design is in [`solutions/README.md`](../../solutions/README.md#lab-04).
