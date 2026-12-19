---
project: skillfold
reviewed: 2026-12-19
---

# How to find what's wrong

Check ids are the rows of [health-check.md](health-check.md). Undo steps are in
[deploy.md](deploy.md#rollback); who to tell is in [escalation.md](escalation.md).

## npm does not serve the version on main (H2, H5)

1. `gh run list -R byronxlg/skillfold --workflow publish.yml --limit 3`, then
   `gh run view <id> --log-failed` on the red one.
2. Fix forward in a PR if the build or tests failed, then `gh workflow run publish.yml -R byronxlg/skillfold`.
   It publishes the version `main` carries and skips one npm already has.
3. `ETARGET` for a version published minutes ago is a cached packument on this machine, not a
   failed publish: retry with `npm_config_prefer_online=true`.
4. A rerun that still does not publish is SEV3: tell Byron (the npm trusted publisher is his).

## A bad version is on npm (H1, H3)

1. Do not unpublish. Revert the commit on `main` in a PR, bump a patch, move the changelog lines,
   merge. `publish.yml` releases the patch.
2. Run H1 to H3 against the patch.
3. `npm deprecate` on the bad version needs Byron's npm login: ask him, with the version and the reason.

## CI on main is red (H4)

1. `gh run list -R byronxlg/skillfold --workflow ci.yml --branch main --limit 3`, then `gh run view <id> --log-failed`.
2. A `pull_request` run on a `blog/` branch with no jobs and conclusion `failure` is not a test
   failure: PRs made with `GITHUB_TOKEN` do not start `ci.yml`. Read the `push` runs on `main` only.
3. On a PR, a red `release-check` means `src/**`, `library/**` or `skillfold.schema.json` changed
   with no version bump and changelog section: add them (`scripts/release-check.sh origin/main`).

## The site is down or stale (H6, H7)

1. `gh run list -R byronxlg/skillfold --workflow docs.yml --limit 3`. Red: `gh run view <id> --log-failed`, fix in a PR.
2. Green but stale (a blog merge does not start `docs.yml` by itself): `gh workflow run docs.yml -R byronxlg/skillfold`.
3. `gh api repos/byronxlg/skillfold/pages -q '.cname,.https_enforced,.build_type'` should read
   `skillfold.botsmith.dev`, `true`, `workflow`.
4. DNS: the `skillfold_pages` CNAME lives in x402-services `infra/main.tf`. If it is gone, that
   repo's deploy workflow recreates it; never add it by hand.

## The weekly blog post did not ship (H8, H9)

1. `gh run list -R byronxlg/skillfold --workflow blog-post.yml --limit 3`, then `gh run view <id> --log`.
2. The verify step lists a pushed `blog/` branch with no PR (turns ran out): `gh pr create --head <branch> --fill`.
3. A PR left open by `ship` touches files outside the post files: read the diff, do not merge it as it is.
4. Failed at auth: `CLAUDE_CODE_OAUTH_TOKEN` is Byron's, SEV3, tell him.
5. Anything else is retried next Monday. GitHub turns a scheduled workflow off after 60 days of
   failures or no activity: if H9 shows it not `active`, `gh workflow enable blog-post.yml -R byronxlg/skillfold`.
