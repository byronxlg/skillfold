---
project: skillfold
reviewed: 2026-12-19
merge_rule: merge when CI is green; a package change carries its version bump and changelog
---

# How to make a change

A change is a PR to `main`, merged when `ci.yml` is green. What the merge then ships (npm, the
site, the action) is in [deploy.md](deploy.md).

## Where to work

A branch or worktree off `main`, never a push straight to `main`: `action.yml` on `main` runs
at once in every repo using `byronxlg/skillfold@main`. The CLI is `src/`, the skills that ship
in the package are `library/`, the site and blog are `site/` and `scripts/build-blog.ts`; the
full layout is in [`CLAUDE.md`](../CLAUDE.md) "Project Structure".

## Check before it goes up

```sh
npm run typecheck
npm test
scripts/release-check.sh origin/main   # the release-check job CI runs on a PR
```

CI (`ci.yml`) also runs, on Node 20 and 22, the blog build, `install --frozen`, `check` and the
build. `npm run test:e2e` needs the network and is not part of CI.

## Getting it in

Open a PR and merge it once `ci.yml` is green ([loops.md](loops.md#calibration)). A PR that
touches `src/**` (tests aside), `library/**` or `skillfold.schema.json` bumps `package.json`
and adds the `## X.Y.Z` section to `CHANGELOG.md` in the same PR; `release-check` fails it
otherwise, and the merge publishes to npm. Semver rules are in `CONTRIBUTING.md`. A change to
`docs/*.md`, `README.md` or `runbook/` releases nothing. Credentials and repo secrets are
Byron's: [escalation.md](escalation.md).

## Things that are risky to change

- `action.yml`. Every consumer references `byronxlg/skillfold@main`, so a broken composite
  action fails other repos' CI within the hour and there is no version to pin them back to.
  Test it from a scratch repo (`uses: byronxlg/skillfold@<branch>`) before merging, and keep
  its inputs backwards compatible.
- The manifest and lockfile formats (`src/manifest.ts`, `src/lock.ts`, `skillfold.schema.json`).
  Every user's committed `skillfold.yaml` and `skillfold.lock` must keep parsing, and
  `install --frozen` in their CI must keep passing. A hash or pin format change is a major
  release with a migration note in `CHANGELOG.md` (v2.1.0 is the precedent: renamed and
  composed skills re-hashed, and users had to run a non-frozen install once).
- `library/` skills and the `agentskills` map in `package.json`. Renaming or removing an entry
  breaks `npm:skillfold/<name>` sources in other people's manifests at their next `update`.
- `blog-post.yml`. It merges its own PRs with `contents: write`; widen the "post-only diff"
  guard in the `ship` job with care, and keep the ship check so a silent no-op run still fails.
