# Secret scan workflow (copy)

The pull request secret scan, required on default and release branches in this organization by the
organization ruleset `secret-scan`. It runs IBM Detect Secrets on each pull request and fails only
on secrets the pull request adds. Its report lists type, file and line, never secret values.

This repository is a copy. Don't change it here: changes are made in the source repository, reviewed
by SecEng, and copied. The ruleset requires the workflow at a fixed commit, so a change here has no
effect until the ruleset is moved to it.

- Source: `riptano/gh-detect-secrets` at commit `2aebd3b1f8c6be1b5c0037111c50eee0bffdbbc8`
- Workflow: `.github/workflows/secret-scan.yml`

If the scan flags something in your pull request, see the comment it posts: remove the secret and
revoke it, or mark a false positive in `.secrets.baseline`.

Sandbox copy.
The ruleset requires the workflow from the branch `live`, which only SecEng moves forward.
