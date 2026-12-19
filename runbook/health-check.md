---
project: skillfold
reviewed: 2026-12-19
---

# How to tell it's working

Nothing here runs on a host of ours: the package is on npm, the site on GitHub Pages, the jobs
on GitHub Actions. Every check needs `gh` and nothing else.

| id | check | healthy | where |
| --- | --- | --- | --- |
| H1 | `npm_config_prefer_online=true npx --yes skillfold@latest --version` | prints the latest version (2.9.0 on 2026-12-19), exit 0 | anywhere |
| H2 | `test "v$(npm view skillfold version)" = "$(gh release view -R byronxlg/skillfold --json tagName -q .tagName)" && echo match` | `match`: npm serves the version of the latest `v*` release | anywhere |
| H3 | `cd "$(mktemp -d)" && npx --yes skillfold@latest init && npx --yes skillfold@latest install && npx --yes skillfold@latest check` | ends `ok: 2 skills in sync`, exit 0 | anywhere |
| H4 | `gh run list -R byronxlg/skillfold --workflow ci.yml --branch main --limit 1 --json conclusion -q '.[0].conclusion'` | `success` | GitHub |
| H5 | `gh run list -R byronxlg/skillfold --workflow publish.yml --limit 1 --json conclusion -q '.[0].conclusion'` | `success` | GitHub |
| H6 | `curl -s -o /dev/null -w '%{http_code}\n' https://skillfold.botsmith.dev/` | `200` | anywhere |
| H7 | `gh run list -R byronxlg/skillfold --workflow docs.yml --limit 1 --json conclusion -q '.[0].conclusion'` | `success` | GitHub |
| H8 | `gh run list -R byronxlg/skillfold --workflow blog-post.yml --limit 1 --json conclusion,createdAt -q '.[0] \| "\(.conclusion) \(.createdAt)"'` | `success` and a date under 14 days old | GitHub |
| H9 | `gh workflow list -R byronxlg/skillfold --all --json name,state -q '.[] \| "\(.name) \(.state)"'` | all four workflows `active` | GitHub |

H1, H2 and H6 are the short answer: the published version installs, it is the one tagged, and
the site answers. Healthy is silent. A red row goes to [diagnose.md](diagnose.md).
