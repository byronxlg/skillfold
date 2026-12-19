---
project: skillfold
reviewed: 2026-12-19
---

# Who to tell

Byron, over Telegram, through the management operator. Nobody else.

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | A credential or repo secret (`CLAUDE_CODE_OAUTH_TOKEN`, `NPM_TOKEN`, the npm trusted publisher); `npm deprecate`, which needs his npm login; a repo setting such as protecting `main`; a direction that is his | Telegram, through the operator (`management/bin/tg`) | by severity, below |
| Nobody else | - | - | - |

## How loud

Tier 3: nothing here is louder than SEV3 (management `docs/standard.md`).

| What happened | Severity | Who is told |
| --- | --- | --- |
| A bad version is on npm and a patch release does not fix it | SEV3 | Byron once, then on the daily board |
| `publish.yml` fails with a version on `main` that npm lacks, and a rerun does not publish it | SEV3 | Byron once, then on the daily board |
| https://skillfold.botsmith.dev/ is down and a `docs.yml` redeploy does not restore it | SEV3 | Byron once, then on the daily board |
| `blog-post.yml` fails at auth (the OAuth token is his) | SEV3 | Byron once, then on the daily board |

## What is not a reason to tell anyone

- A failed `publish.yml` or `docs.yml` run that a fix forward or a rerun clears
  ([deploy.md](deploy.md#how-a-change-reaches-production)).
- A bad merge, site deploy or blog post: revert it ([deploy.md](deploy.md#rollback)).
- A blog run that shipped nothing for another reason: it is retried the next Monday
  ([loops.md](loops.md)).
- Everything is fine. Healthy is silent.
