---
project: skillfold
reviewed: 2026-12-20
---

# Who to tell

Byron, over Telegram, and nobody else. Whether he is told nothing, told after, asked first or
handed the thing depends on how bad a mistake in the next action would be, not on how alarming
the symptom looks. The graded rows for this repo are in [loops.md](loops.md#calibration).

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | Steps 2 to 4 of the ladder below | Telegram, through the operator (`management/bin/tg`) | by step and severity, below |
| Nobody else | - | - | - |

## The ladder

Grade the next action, not the symptom: the worst of undo, reach and stakes decides (G0 to G3).

| Step | The action is | Here that means | What Byron gets |
| --- | --- | --- | --- |
| 1. Act | G0 or G1: nothing outside changes, or it is cheap to undo; or a grant that says unasked | Read run logs, run H1 to H9 ([health-check.md](health-check.md)), read an open `blog/` PR's diff, open a fix PR, `gh pr create --head <branch> --fill` for a pushed blog branch with no PR ([diagnose](diagnose.md#the-weekly-blog-post-did-not-ship-h8-h9)) | nothing; the PR and the Actions history |
| 2. Act, then tell | G2, or G3 with a grant in Calibration | Merge a fix PR once `ci.yml` is green (merge grant 2026-10-08); merge a package-change PR that carries its version bump and changelog, which publishes to npm (grant 2026-10-23); `gh workflow run publish.yml` ([npm](diagnose.md#npm-does-not-serve-the-version-on-main-h2-h5)); `gh workflow run docs.yml` ([site](diagnose.md#the-site-is-down-or-stale-h6-h7)); `gh workflow enable blog-post.yml`; revert a bad merge, site deploy or blog post, and release the patch ([rollback](deploy.md#rollback), [bad version](diagnose.md#a-bad-version-is-on-npm-h1-h3)) | one line after: what broke, what was done, how to undo it |
| 3. Ask first | G2 or G3 with no grant | Merging a blog PR whose diff touches files outside the post ([diagnose](diagnose.md#the-weekly-blog-post-did-not-ship-h8-h9)); a repo setting such as protecting `main`; any restore step not written in diagnose.md | one ask, shaped as below; work that does not hang on the answer carries on |
| 4. His alone | the floor | `npm deprecate` or unpublish (his npm login; [rollback](deploy.md#rollback)); a credential or repo secret (`CLAUDE_CODE_OAUTH_TOKEN`, `NPM_TOKEN`, the npm trusted publisher); pushing straight to `main` (go through a PR); spending; retiring; direction | evidence and the one decision; the operator never does it, reply or no reply |

## What moves an action up a step

- The cause is not known, or the runbook step was tried and did not work.
- The fix is not written in [diagnose.md](diagnose.md).
- The same failure for the third time in 30 days: step 2 at least, even when step 1 fixed it.
- Many small actions adding up: the fourth revert or republish in one incident is asked, not
  done.
- A merge to `main` runs `action.yml` at once in every repo using `byronxlg/skillfold@main`,
  and a package merge publishes to npm: the step 2 line says so.

## What an ask says

One decision per message, in this order:

1. The decision, answerable in a word.
2. What happens on yes and on no, and whether each can be undone.
3. How sure the operator is of the cause, and what it has not checked.
4. How it got here: what was seen and what was already tried.
5. One link to check it without trusting the operator (the run, the issue, the page).
6. What happens with no reply. That is always the safe side: nothing at step 3 or 4 is done
   because time ran out.

> NEED skillfold Deprecate 2.9.1 on npm? Yes: installs of 2.9.1 print a warning and point to
> 2.9.2; it can be undone. No: it stays unmarked and 2.9.2 is still the latest. Sure of the
> cause: 2.9.1 shipped a broken `install`; 2.9.2 reverts it and is live. Not checked: other
> users pinned to 2.9.1. Seen: H3 failed on 2.9.1, passes on 2.9.2. Check: the `publish.yml`
> run for 2.9.2. It needs your npm login; the CI login cannot deprecate. No reply: nothing is
> deprecated.

## How loud, and how often again

Tier 3: nothing here is louder than SEV3. Each row is a check or a diagnose.md entry; the
re-ask cadence is the fleet's (management `docs/authority.md` "Escalation").

| What happened | Severity | First line | Again |
| --- | --- | --- | --- |
| A bad version is on npm and a patch release does not fix it ([H1, H3](health-check.md), [diagnose](diagnose.md#a-bad-version-is-on-npm-h1-h3)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |
| `publish.yml` fails with a version on `main` that npm lacks, and a rerun does not publish it ([H2, H5](health-check.md), [diagnose](diagnose.md#npm-does-not-serve-the-version-on-main-h2-h5)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |
| https://skillfold.botsmith.dev/ is down and a `docs.yml` redeploy does not restore it ([H6, H7](health-check.md), [diagnose](diagnose.md#the-site-is-down-or-stale-h6-h7)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |
| `blog-post.yml` fails at auth (the OAuth token is his) ([H8](health-check.md), [diagnose](diagnose.md#the-weekly-blog-post-did-not-ship-h8-h9)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |

## What is not a reason to tell anyone

- Anything at step 1.
- A failed `publish.yml` or `docs.yml` run that a fix forward or a rerun clears
  ([deploy.md](deploy.md#how-a-change-reaches-production)).
- A bad merge, site deploy or blog post: revert it ([deploy.md](deploy.md#rollback)).
- A blog run that shipped nothing for another reason: it is retried the next Monday
  ([loops.md](loops.md)).
- Everything is fine. Healthy is silent.

## Is it working

Read at the weekly fleet review, from the Telegram outbox and the repo's issues:

| Count | Acts when |
| --- | --- |
| Asks sent, and how many got a yes | the same ask answered yes three times: propose the looser row |
| Step 2 actions that had to be undone | one: tighten the row to step 3 |
| Lines about a version, site or blog run that was not a real failure | any: fix the check |
| Time from a failed publish to the first line, against time to harm | longer than the next review allows: the failure needs its own signal |
