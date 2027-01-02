# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) settings for my repos. It's public because Renovate can't read a
private preset from a public repo.

## Use it

In the repo's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "mode": "full",
  "extends": ["github>NindroidA/renovate-config"]
}
```

`"mode": "full"` is what switches Renovate on, so a repo without it gets no PRs. It must stay out of `default.json`:
Renovate looks for a repo named `renovate-config` and applies its `default.json` to every repo in the account that has no
config of its own.

A change to `default.json` on `main` applies to every repo that extends it, from Renovate's next run.

## What it does

| Update | What happens |
| --- | --- |
| Patch, pin, digest | Merges itself once CI is green |
| Dev-only minor, and GitHub Actions minor, patch or digest | Merges itself once CI is green |
| Runtime minor | One grouped PR that waits for a person |
| Bun itself | One PR for every place that names its version. A patch merges itself, a minor waits for a person |
| Minor updates of packages before 1.0 | Waits for a person |
| Major | Listed on the repo's Dependency Dashboard issue. Ticking its box opens the PR, which waits for a person |
| A version limit (`constraints`) in a repo's own `renovate.json` | Never raised, except Bun's, which moves with Bun |
| Lock file refresh, on the first day of each month | Waits for a person |
| React 19.3 | Held back on repos below it, because of [a bug that keeps old data on screen](https://github.com/react/react/issues/38474) |
| Security fix | Opens any day and follows the same merge rules. On Bun repos, only for packages with an exact version |

Updates open on Mondays and Thursdays, for releases that are at least 3 days old. The schedule covers the whole day on
purpose, because Mend decides when Renovate runs.

**A new repo can stay silent for days.** Mend starts Renovate less often on a repo where none of its PRs has been merged
yet. Three repos here got no run for more than a day. To start one, tick the last box on the repo's Dependency Dashboard
issue. Once the first Renovate PR is merged, runs come every few hours.

## What it misses on Bun repos

Renovate doesn't know which version `bun.lock` holds. So when `package.json` has a range such as `^8.0.0`:

- it opens no PR for an update inside that range, a security fix included;
- those updates arrive only with the lock file refresh.

A repo that can't wait up to a month needs exact versions in `package.json` or a more frequent refresh. `bun audit` shows
what's open in the meantime.

A Bun security PR changes `package.json` and the CI workflow, but not a Docker image such as `oven/bun:1.4.5-alpine`. If
the repo has one, change the Dockerfile in the same PR, or the app keeps running on the old Bun.

## Before you add a repo

- **Set up CI first.** Renovate counts a skipped check as a passing one, so a repo without real checks can get untested
  updates merged.
- **Bun repos also need a `bunfig.toml` beside every `bun.lock`.** Renovate can't apply the 3-day rule when Bun rebuilds
  the lock file. It needs Bun 1.3 or newer:

  ```toml
  [install]
  minimumReleaseAge = 259200
  ```

- **If a merge deploys something a person should watch,** turn self-merging off in that repo. A package rule doesn't
  cover lock file refreshes, so keep both parts:

  ```json
  "lockFileMaintenance": { "automerge": false },
  "packageRules": [{ "matchPackageNames": ["*"], "automerge": false }]
  ```
