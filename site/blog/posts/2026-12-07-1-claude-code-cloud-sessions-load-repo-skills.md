---
title: Claude Code cloud sessions now load skills from your repo. Whatever is committed is what runs.
description: Claude Code 2.1.335 lets cloud sessions load plugins from a repo's .claude/skills, and 2.1.337 installs plugins from a pasted git address. What that changes.
date: 2026-12-07
tags: [ecosystem]
---

Two lines in the Claude Code changelog, a few releases apart, say something about where agent configuration now lives. Neither is a headline feature. Together they describe two different ways a skill ends up in front of an agent: it is committed to the repository, or someone pastes an address into a prompt.

This post covers what the changelog says, what it leaves unsaid, and what a team can check on its own side.

## What the changelog says

The [official Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) does not date its entries, so these are cited by version.

Version 2.1.335 added "support for cloud sessions loading the plugins and mods in a repository's `.claude/skills`". The same entry adds a caveat: a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands.

Version 2.1.337 added `/plugin install <git address>` in the terminal. The entry describes it as typing or pasting a `git@`, `https://` or `owner/repo` address "to install a plugin and use it right away".

Version 2.1.336, in between, made `claude plugin update` fall back to HTTPS for GitHub plugins where SSH is not set up.

## Why it matters for reproducibility

Local sessions have long picked up a repository's `.claude/skills`. The changelog entry adds cloud sessions to that list; I did not check what they loaded before. That makes the contents of `.claude/skills` in the committed tree the configuration of an unattended run, not just of a developer's terminal.

Two consequences follow, and both are properties of the setup rather than anything the changelog claims.

- **The committed directory is the pin.** If a skill was copied in by hand six months ago and the upstream has moved on, the cloud session runs the old copy. Nothing records which upstream revision it came from.
- **Local edits that never reached the commit do not exist there.** A skill you tuned in your working tree, uncommitted, runs differently on your machine than in the cloud.

The 2.1.337 line is the opposite path. A pasted `owner/repo` address is convenient, and the changelog entry says nothing about pinning it to a revision. I did not test what ref the install records, so treat that as an open question to check in the Claude Code plugin docs before relying on it.

## What you can check on your side

The skills in a repository are only as reproducible as the process that put them there. If they are declared in a manifest and pinned in a lockfile, the committed directory has a provenance you can verify. [skillfold](https://github.com/byronxlg/skillfold) is one tool for that: `skillfold.yaml` declares skills, `skillfold.lock` pins remote ones to an exact commit SHA or version plus a sha256 content hash, and `install` materializes them into `.claude/skills`. The [getting started guide](https://github.com/byronxlg/skillfold/blob/main/docs/getting-started.md) tells you to commit both the installed directory and the lockfile.

The part that matters here is `check`, which runs offline and exits nonzero when the directory on disk does not match the lockfile. From this repository's own manifest:

```console
$ npx tsx src/cli.ts check
ok: 1 skill, 1 rule in sync
```

Per [the CLI reference](https://github.com/byronxlg/skillfold/blob/main/docs/cli.md), `check` verifies that the lockfile covers exactly the manifest, that every skill and rule is installed, and that remote skills on disk match the lockfile's content hash. Run in CI on every pull request, it means a hand-edited or stale skill cannot reach the branch a cloud session reads without someone seeing a red check.

## What skillfold does not solve

Quite a lot of this story sits outside it.

- **Plugins are not in the manifest.** skillfold manages skills and rules. A plugin installed with `/plugin install` from a pasted address is not declared, locked or checked by it. If your agents rely on plugins, that surface is unmanaged.
- **It does not know what a cloud session loads.** I verified `check` against the files in the repository. I did not verify how Claude Code assembles a cloud session beyond what the changelog line says, so a clean `check` is evidence about the committed files, not about the session.
- **A pin is not a review.** The lockfile proves the content is the content you installed. It does not say the content is safe. A skill pinned at a bad commit stays bad, reproducibly.
- **Local sources are unpinned.** Skills from a local path are recorded without a pin, and `check` compares them to the source directory on disk, so they are only as stable as that directory.
- **It cannot enforce the hook caveat.** The 2.1.335 note about `../` paths in hooks is a runtime behavior of Claude Code. Nothing in a skill manifest tests for it.

## A short checklist

1. Treat `.claude/skills` in the committed tree as production configuration for cloud runs.
2. Know where each skill in it came from. If the answer is "someone copied it", write the source down, in a manifest or anywhere else you will keep it current.
3. Fail the build when the directory and its record disagree.
4. If you install plugins from a pasted address, find out what revision you got and write that down too.
5. Test any plugin hook that uses `../` paths in a cloud session before depending on it.

None of this is new advice. What changed in 2.1.335 is that the repository copy of your skills stopped being a convenience for local sessions and became an input to remote ones.
