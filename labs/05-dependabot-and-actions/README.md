# Lab 05 - Dependabot and actions

**GH-200 domain 5.0** - Keep actions up to date with Dependabot version updates.

## Background

Lab 03 told you to pin every action to a full commit SHA. That makes your workflows immutable and safe, but it also means they will never update on their own. Pinned actions go stale, and stale actions miss security fixes.

**Dependabot version updates** solve this. When you add a `package-ecosystem: "github-actions"` entry to `.github/dependabot.yml`, Dependabot scans your workflow files on a schedule, notices when a newer version of an action exists, and opens a pull request that bumps the pinned SHA (and the trailing version comment) for you. You review the diff and the release notes, then merge. You get the safety of SHA pinning **and** a maintained, up-to-date supply chain.

Dependabot also raises **security update** pull requests automatically when a known vulnerability is published for an action you use, independently of the scheduled version updates.

## What to learn

- Dependabot reads `.github/dependabot.yml` from the default branch.
- For Actions you use `package-ecosystem: "github-actions"` and `directory: "/"` (Dependabot looks in `.github/workflows`).
- Dependabot understands SHA pins that carry a trailing version comment, which is exactly why Lab 03 asks you to add `# v4.1.1` after the SHA. It updates both the SHA and the comment together.
- A `schedule.interval` of `weekly` is a sensible default for most teams.
- You can group related updates, set reviewers, and cap open pull requests with `open-pull-requests-limit`.

## Sample `.github/dependabot.yml`

Place this file at the repository root under `.github/dependabot.yml`:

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

The `groups` block bundles minor and patch action updates into a single pull request, which keeps review noise down while still letting major updates arrive separately for closer scrutiny.

## The task

1. Add the `dependabot.yml` above to your own repository.
2. Ensure your workflows pin actions to SHAs with trailing version comments (Lab 03), so Dependabot can update them cleanly.
3. Wait for the scheduled run, or trigger Dependabot manually from **Insights > Dependency graph > Dependabot**.

## How to verify

- After Dependabot runs, check the **Pull requests** tab for branches named like `dependabot/github_actions/...`.
- Open a Dependabot pull request: it should change both the pinned SHA and the `# vX.Y.Z` comment, and include the upstream release notes.
- Confirm Dependabot alerts are enabled under **Settings > Code security**.
- The corrected approach is in [`solutions/README.md`](../../solutions/README.md#lab-05).
