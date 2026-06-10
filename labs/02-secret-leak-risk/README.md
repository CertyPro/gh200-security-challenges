# Lab 02 - Secret leak risk

**GH-200 domain 5.0** - Handle secrets safely and avoid exposing them in logs.

## Background

Secrets in GitHub Actions (repository, environment, and organisation secrets, plus the run's `GITHUB_TOKEN`) are encrypted at rest and only made available to workflows that reference them. GitHub also **masks** known secret values in logs: if a secret's exact value appears in log output, it is replaced with `***`.

Masking is a safety net, not a strategy. It is easy to defeat without realising:

- If you transform a secret (base64-encode it, split it, uppercase it) the transformed value is no longer masked.
- If a secret is passed into a command that prints structured output, parts of it can slip through.
- Secrets written to files, build artefacts, or caches are not masked when those files are later read.
- Secrets passed to untrusted third-party actions can be exfiltrated entirely.

## What is wrong

There is no secret-leaking workflow in this repository, because we will not run one. Instead, study these anti-patterns and understand why each one is dangerous:

```yaml
# ANTI-PATTERN 1 - echoing a secret directly
- run: echo "The token is ${{ secrets.MY_SECRET }}"
# Even though GitHub masks the exact value, this is a habit that leaks
# the moment the value is transformed, and it writes the secret into
# the run's command line where other tooling may capture it.

# ANTI-PATTERN 2 - defeating the mask by transforming the value
- run: echo "${{ secrets.MY_SECRET }}" | base64
# The base64-encoded output is NOT masked, so the secret is printed in clear.

# ANTI-PATTERN 3 - interpolating a secret into an inline script
- run: ./deploy.sh ${{ secrets.MY_SECRET }}
# The secret appears in the process list and any error trace. Script
# injection is also possible if the value contains shell metacharacters.
```

## What to learn

- **Never `echo`, `print`, or log a secret**, even "just to debug". Use `env:` to inject it into the environment instead, and let the tool read it from there:

  ```yaml
  - run: ./deploy.sh
    env:
      MY_SECRET: ${{ secrets.MY_SECRET }}
  ```

  Passing secrets through `env:` (rather than interpolating directly into the `run` command line) also avoids shell-injection risks, because the value never becomes part of the command string that the shell parses.

- **Do not transform secrets in logged commands.** If you must encode a secret, do it inside a tool that does not print the result.
- **Treat any file containing a secret as sensitive.** Do not upload it as an artefact, commit it, or store it in a cache.
- **Minimise blast radius.** Use environment secrets gated behind protection rules (see Lab 04) so production credentials are only available to approved deployments.
- **Prefer OIDC over long-lived secrets where possible.** With OpenID Connect, a job requests a short-lived token (using `id-token: write`) that the cloud provider trusts, so you do not store cloud credentials as secrets at all. This is the strongest mitigation: there is no static secret to leak. OIDC is covered at a high level here and in more depth in the course content.
- Remember that **`GITHUB_TOKEN` is itself a secret.** Restrict it with least-privilege permissions (Lab 01) so a leak is less damaging.

## The task

1. Take the three anti-patterns above and rewrite each to handle the secret safely.
2. For the deploy example, move the secret out of the command line and into `env:`.
3. Note one scenario where masking would silently fail, and explain how OIDC removes the underlying risk.

## How to verify

- A safe step never contains `secrets.*` directly inside the text printed by `echo`/`run`.
- In a real run, the **Set up job** and step logs should show `***` wherever a secret value would otherwise appear. If you ever see a real value, you have a leak.
- Check your reasoning against [`solutions/README.md`](../../solutions/README.md#lab-02).
