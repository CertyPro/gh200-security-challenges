# Solutions

The corrected, secure approach for each of the six labs, with the reasoning behind it. Try each lab yourself before reading the matching answer.

These solutions map directly to **GH-200 domain 5.0 - Secure and optimise automation (13%)**.

---

## Lab 01

**Problem.** The workflow declared no `permissions:` block, so it inherited the repository default `GITHUB_TOKEN` scope, which can be read and write across all scopes.

**Secure version.** Declare an explicit least-privilege block. For a read-only CI workflow, set it at the workflow level:

```yaml
permissions:
  contents: read
```

If one job needs more (for example, commenting on a pull request), grant the extra scope to **that job only**, leaving the rest at the least-privilege baseline:

```yaml
permissions:
  contents: read          # workflow-level default for every job

jobs:
  comment:
    permissions:
      contents: read
      pull-requests: write   # job-level override, only where needed
```

**Why.** Least privilege limits the blast radius. If any step is compromised, the token it inherits can do far less. Declaring permissions explicitly also makes the workflow self-documenting and portable across repositories, regardless of the organisation default. Administrators should additionally set the organisation default token permission to read-only as defence in depth.

**Verify.** The **Set up job** step logs the exact permissions granted; only your declared scopes should be present, all others `none`.

---

## Lab 02

**Problem.** Secrets were echoed, transformed before logging, or interpolated directly into command lines - each of which can defeat GitHub's automatic masking or leak the value into the process list.

**Secure version.** Inject the secret through `env:` and let the tool read it from the environment. Never print it.

```yaml
- name: Deploy
  run: ./deploy.sh
  env:
    MY_SECRET: ${{ secrets.MY_SECRET }}
```

Rewrites of the three anti-patterns:

- Anti-pattern 1 (`echo "... ${{ secrets.MY_SECRET }}"`): remove the echo entirely; pass via `env:` as above.
- Anti-pattern 2 (`echo "${{ secrets.MY_SECRET }}" | base64`): never encode a secret in a logged command. Encode inside a tool that does not print the result.
- Anti-pattern 3 (`./deploy.sh ${{ secrets.MY_SECRET }}`): move the value into `env:` so it is not on the command line and cannot be subject to shell injection.

**Why.** Masking only replaces the **exact** stored value. Any transformation (base64, casing, splitting) produces an unmasked string. Passing secrets via `env:` keeps them out of the command string the shell parses, removing both the logging leak and the injection risk. The strongest mitigation is to remove static secrets altogether: use **OIDC** so a short-lived token is issued at run time and there is no stored credential to leak.

**Verify.** No step prints `secrets.*`. In real runs, secret values appear as `***`.

---

## Lab 03

**Problem.** The action was pinned to the mutable tag `actions/checkout@v4`. Tags can be moved to point at different code, so the workflow could silently start running tampered code.

**Secure version.** Pin to the full 40-character commit SHA, with the version as a trailing comment:

```yaml
- uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11 # v4.1.1
```

Resolve a tag to its commit with, for example:

```bash
git ls-remote https://github.com/actions/checkout v4.1.1
```

**Why.** A commit SHA is immutable; a tag is not. Pinning to a full SHA guarantees you keep running the exact code you reviewed, even if the upstream is later compromised. Use the full 40 characters - a 7-character short SHA is not a reliable pin. The trailing version comment lets Dependabot upgrade the pin safely (Lab 05).

**Verify.** Every external `uses:` ends in a 40-character SHA; none ends in `@main`, `@master`, or a bare tag.

---

## Lab 04

**Problem.** Production deployments had no human gate or branch restriction, and production credentials lived in repository-wide secrets.

**Secure version.** Configure an environment in **Settings > Environments**:

1. Create a `production` environment.
2. Add **required reviewers** so a person must approve before the job runs.
3. Add a **deployment branch policy** allowing only `main` (or only `v*` tags).
4. Optionally add a **wait timer** as a cancellation window.
5. Move production credentials into **environment secrets** on `production`, so they are only available to jobs that target it and pass its rules.

Reference it from the job:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://example.com
    permissions:
      contents: read
      id-token: write   # only if authenticating to a cloud via OIDC
    steps:
      - run: echo "Deploying after approval and branch checks passed"
```

**Why.** Protection rules move the trust decision out of the workflow file (which any contributor could edit) and into repository settings controlled by administrators. Required reviewers add a human gate; branch policies stop unauthorised branches reaching production; environment secrets scope credentials tightly. Combined with OIDC, production needs no stored static cloud secret at all.

**Verify.** The deploy job enters a **Waiting** state pending approval; deployments from non-`main` branches are blocked.

---

## Lab 05

**Problem.** SHA-pinned actions (Lab 03) are safe but go stale and miss security fixes if nothing updates them.

**Secure version.** Add `.github/dependabot.yml` so Dependabot raises upgrade pull requests for your actions:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"            # scans .github/workflows
    schedule:
      interval: "weekly"
      day: "monday"
      time: "09:00"
      timezone: "Europe/London"
    open-pull-requests-limit: 5
    commit-message:
      prefix: "ci"
    labels:
      - "dependencies"
      - "github-actions"
    groups:
      actions-minor-and-patch:
        update-types:
          - "minor"
          - "patch"
```

**Why.** This gives you both halves of supply-chain safety: immutable SHA pins plus a maintained, reviewed update flow. Dependabot updates the pinned SHA and the trailing `# vX.Y.Z` comment together, and also opens security-update pull requests automatically when a vulnerability is disclosed for an action you use. Grouping minor and patch updates keeps review noise low while major updates still arrive separately for closer scrutiny.

**Verify.** Dependabot opens `dependabot/github_actions/...` pull requests that change both the SHA and the version comment.

---

## Lab 06

**Problem.** The dangerous pattern combined `pull_request_target` (privileged context with write token and secrets) with a checkout and execution of the **fork's** untrusted code, allowing an attacker to exfiltrate secrets simply by opening a pull request.

**Secure versions.**

- **Scenario (a) - build and test forked code:** use `pull_request`. Forked pull requests run with a read-only token and **no secrets**, so even hostile code cannot steal anything. This is exactly why secrets must be unavailable here.

  ```yaml
  on:
    pull_request: {}
  permissions:
    contents: read
  ```

- **Scenario (b) - label a fork pull request:** `pull_request_target` is acceptable because the task is metadata-only and does **not** check out or run the fork's code:

  ```yaml
  on:
    pull_request_target:
      types: [opened]
  permissions:
    pull-requests: write
  jobs:
    label:
      runs-on: ubuntu-latest
      steps:
        - name: Add community label
          env:
            GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
            PR_NUMBER: ${{ github.event.pull_request.number }}
          run: gh pr edit "$PR_NUMBER" --add-label community
        # No checkout of the fork. No execution of contributor code.
  ```

- **Scenario (c) - welcome comment:** same approach as (b); use the token on metadata only, never check out the fork.

**Why.** `pull_request` deliberately withholds secrets and write access so untrusted code is safe to build. `pull_request_target` runs in the privileged base context, so it must only ever do trusted, metadata-only work. If you must build forked code and then do privileged work, split it across workflows (a `pull_request` build that uploads an artefact, consumed by a separate gated workflow) and gate the privileged half behind an environment with required reviewers. Always pass untrusted pull request fields through `env:` and quote them to avoid script injection.

**Verify.** Scenario (a) uses `pull_request` and references no secrets; scenarios (b) and (c) never check out or run the fork's code.

---

For the full course and more practice, see [certy-gh200-course-content](https://github.com/CertyPro/certy-gh200-course-content) and [certy.pro](https://certy.pro).
