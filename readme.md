# Minimal reproduction for renovatebot/renovate#7295

Reproduction repository for [renovatebot/renovate#7295](https://github.com/renovatebot/renovate/issues/7295) and [renovatebot/renovate#49032](https://github.com/renovatebot/renovate/pull/49032).

## Steps

1. Initial `main` pins `ms` to `2.1.2` in `package-lock.json` while `package.json` allows `^2.1.0` (latest `2.1.3`).
2. Renovate runs and opens `chore(deps): lock file maintenance` on `renovate/lock-file-maintenance` updating `ms` to `2.1.3`.
3. `main` moves `ms` to `devDependencies` and refreshes `package-lock.json` to `2.1.3`. `renovate/lock-file-maintenance` is now conflicted on `package-lock.json`, while `main`'s lock file is already up to date.
4. Renovate runs again on the conflicted `renovate/lock-file-maintenance` branch.

## Current behavior (`main`)

Renovate regenerates `package-lock.json` against `main` (`reuseExistingBranch=false`), sees no changes to commit (`No updated lock files in branch`, `No files to commit`), and falls through to `ensurePr`, leaving the conflicted lock file maintenance PR open indefinitely.

## Expected behavior (`#49032`)

Renovate detects that the regenerated unmodified `lockFileMaintenance` branch has nothing to commit and no artifact errors, closes the PR with ` - autoclosed`, and deletes `renovate/lock-file-maintenance`.
