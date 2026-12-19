---
project: skillfold
tier: 3
owner: byron
lifecycle: production
reviewed: 2026-12-14
---

# skillfold runbook

Skillfold is a declarative skill manager for Claude Code, Codex, and Cursor: `skillfold.yaml` declares
skills and rules, `skillfold.lock` pins them, `skillfold install` puts them in place. It ships
as the npm package `skillfold`, a docs site with a weekly blog, and a composite GitHub Action
(`byronxlg/skillfold@main`) that other repos run in CI. Tier 3: there is nothing to keep alive.
"Live" means `npm view skillfold version` matches the latest `v*` tag and
https://skillfold.botsmith.dev/ answers 200. If both hold, the project is healthy.

## Where it runs

Nowhere of ours. The package is served by the npm registry, the site by GitHub Pages (built
from `site/` by `docs.yml`, `build_type: workflow`), and every job runs on GitHub Actions in
`byronxlg/skillfold`. No host on this Mac, no containers, no Doppler secrets. The one secret in use is
`CLAUDE_CODE_OAUTH_TOKEN`, a GitHub Actions secret in the repo used by `blog-post.yml`; npm
publishing uses OIDC trusted publishing and reads no token. An `NPM_TOKEN` Actions secret
(set 2026-03-19) is still in the repo but no workflow reads it; removing it is a credential
change and needs Byron's go.

The site's hostname is `skillfold.botsmith.dev` (since 2026-10-09, management D57): the Pages
custom domain is set in the repo's Pages settings and pinned by `site/CNAME`; the DNS record
(`skillfold_pages`, a DNS-only CNAME to `byronxlg.github.io`) lives in x402-services
`infra/main.tf`, which owns the botsmith.dev zone, not here. The old
`https://byronxlg.com/skillfold/` 301s to it, a redirect GitHub Pages does on its own.

## Objectives

| Indicator | Target | Window | Measured by |
| --- | --- | --- | --- |
| A `package.json` version merged to `main` is on npm, tagged and released within 1 h | every release | per release | `npm view skillfold version` equals `git describe --tags --abbrev=0`; `publish.yml` run green |
| https://skillfold.botsmith.dev/ returns 200 | 99% of checks | 30 days | `curl -s -o /dev/null -w '%{http_code}' https://skillfold.botsmith.dev/` |
| The weekly blog post ran within 2x its cadence (14 days) | every fortnight | rolling | newest `blog-post.yml` run under 14 days old and not `failure` |

Recovery targets: RTO 14 days (the `restore` SLA in `projects.yaml`). RPO not applicable: the
repo is the source of truth and every published version stays on npm.

## Who is watching

| Watcher | Where it runs | Cadence | Checks | Alerts to | Run history |
| --- | --- | --- | --- | --- | --- |
| CI only (`ci.yml`, `publish.yml`, `docs.yml`, `blog-post.yml`) | GitHub Actions | on push, release, or the blog cron | the run itself | GitHub's scheduled-workflow failure email for `blog-post.yml`; nothing else pages | [actions](https://github.com/byronxlg/skillfold/actions) |

No off-host monitor and none is required at tier 3. Two things CI cannot tell you:

- GitHub disables a scheduled workflow after 60 days without repository activity. The blog
  cron commits to `main` weekly, so it keeps itself alive, but if it fails for 60 days in a
  row it is silently switched off. `gh workflow view blog-post.yml` shows the state; re-enable
  with `gh workflow enable blog-post.yml`.
- Commits and PRs created with `GITHUB_TOKEN` (the blog run's merges) do not trigger `ci.yml`
  or `docs.yml`. The blog run tests before merging and dispatches `docs.yml` itself, so a green
  `docs.yml` run shortly after each blog run is the evidence the site was rebuilt. GitHub
  still lists a `ci.yml` `pull_request` run for each blog PR, with no jobs and conclusion
  `failure` (every blog PR from 2026-11-02 to 2026-12-07); it is not a test failure.

The weekly fleet review (`bin/fleet check` in the management repo) runs the objective checks
above by hand.

## Files

| File | |
| --- | --- |
| [change.md](change.md) | How to make a change |
| [deploy.md](deploy.md) | How to release it |
| [escalation.md](escalation.md) | Who to tell |

Reference: [loops.md](loops.md) (what agents may do here).

Tier 3 does not carry `health-check.md`, `diagnose.md`, `dependencies.md` or `incidents/`; the
objectives table above is the whole health check, and rollback lives in `deploy.md`.

## Schedules

| What | Where it runs | When | Notes |
| --- | --- | --- | --- |
| Weekly blog post (`blog-post.yml`) | github-actions | `17 7 * * 1` (Mon 07:17 UTC) | the model's job writes a post and opens a PR; the `ship` job (shell, no model) merges it if the diff is post-only and dispatches `docs.yml`; fails on purpose if nothing shipped |
| CI (`ci.yml`) | github-actions | push to `main`, PRs to `main` | Node 20 and 22 matrix: typecheck, tests, blog build, `install --frozen`, `check`, build; on PRs also `release-check` (`scripts/release-check.sh`) |
| Publish to npm (`publish.yml`) | github-actions | every push to `main`, GitHub release published, or manual dispatch | publishes only when npm lacks the `package.json` version, then tags and creates the release; OIDC trusted publishing with provenance |
| Deploy Docs (`docs.yml`) | github-actions | push to `main` touching `site/**`, `scripts/build-blog.ts`, `package*.json`, or the workflow; manual dispatch | builds `site/blog/` then deploys the `site/` artifact to Pages |

## Dashboards and logs

- Actions runs: https://github.com/byronxlg/skillfold/actions ; per workflow,
  `gh run list --workflow blog-post.yml --limit 5`.
- npm: https://www.npmjs.com/package/skillfold ; `npm view skillfold version time`.
- Pages: `gh api repos/byronxlg/skillfold/pages -q .status` and the environment page at
  https://github.com/byronxlg/skillfold/deployments/github-pages .
- Blog editorial state: `docs/blog-todo.md` (what shipped, what is queued).
