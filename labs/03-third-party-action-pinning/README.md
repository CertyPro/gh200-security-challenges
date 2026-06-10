# Lab 03 - Third-party action pinning

**GH-200 domain 5.0** - Reference third-party actions securely by pinning to a full commit SHA.

## Background

When you write `uses: some-org/some-action@v3`, you are running someone else's code inside your workflow, with access to your workflow's token and secrets. A version tag like `v3` or `v3.1.0` is just a label that points at a Git commit. **Tags are mutable.** The owner of the action (or an attacker who compromises their account) can move that tag to point at different, malicious code. Your next workflow run would then execute the new code without any change on your side.

Even branch references (`@main`) are worse: they change every time the branch is updated.

Pinning to a **full 40-character commit SHA** removes this risk. A SHA is immutable - it always refers to exactly one snapshot of the code. If the upstream is compromised after you pin, your workflow keeps running the audited commit you chose.

## What is wrong

Look at [`.github/workflows/unpinned-action.yml`](../../.github/workflows/unpinned-action.yml).

- It references `actions/checkout@v4`. The `v4` tag is mutable. While GitHub's own first-party actions are relatively trustworthy, the same pattern applied to a third-party action is a genuine supply-chain risk.
- Production workflows should pin **every** action (first-party and third-party) to a full commit SHA.

## What to learn

- Pin to a full SHA, and add the human-readable version as a trailing comment so you and Dependabot can still see what it maps to:

  ```yaml
  - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11 # v4.1.1
  ```

- A **short** SHA (7 characters) is not sufficient - use the full 40 characters. Short SHAs can collide and are not treated as a pin by all tooling.
- **Tags are not immutable; SHAs are.** This is the single most important fact for the exam.
- Pinning does mean you must update deliberately. That is a feature, not a bug: you upgrade after reviewing the diff. **Dependabot** can raise these upgrade pull requests for you (see Lab 05), reading the version from the trailing comment.
- For actions you fully control, you can also reduce risk by forking the action into your own organisation and pinning to your fork.
- GitHub's own guidance and the "Security hardening for GitHub Actions" documentation both recommend pinning third-party actions to a full-length commit SHA.

## The task

1. Find the commit SHA that the tag currently points to. On the action's repository, you can resolve a tag to its commit with the GitHub UI, the API, or:

   ```bash
   git ls-remote https://github.com/actions/checkout v4.1.1
   ```

2. Replace the tag reference with the full SHA and add a `# v4.1.1` comment.
3. Repeat for every action your workflow uses.

## How to verify

- Every `uses:` line that points to an external action ends in a 40-character hexadecimal SHA, optionally followed by a `# version` comment.
- No `uses:` line ends in `@main`, `@master`, or a bare `@vX` tag for a third-party action.
- The secure reference, [`.github/workflows/secure-example.yml`](../../.github/workflows/secure-example.yml), shows a SHA-pinned `checkout`.
- The corrected approach is in [`solutions/README.md`](../../solutions/README.md#lab-03).
