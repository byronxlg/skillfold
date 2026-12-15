---
title: Claude Code now holds back marketplace edits and skips oversized skill files. Neither tells you what you are running.
description: Claude Code 2.1.340 holds most marketplace listing edits until a new version or reinstall and skips 64 KB frontmatter; 2.1.345 limits skill hooks.
date: 2026-12-15
tags: [ecosystem]
---

Between December 7 and December 14, 2026, Claude Code shipped several releases. Three entries in the [official changelog](https://code.claude.com/docs/en/changelog) bear on how skills and plugins reach an agent, and they all point the same way: the tool is trusting less of what arrives by default. This post covers what each entry says, what it does not say, and where a team still has to do its own checking.

The changelog entries are dated by release, and the version numbers below are the ones the changelog uses.

## Marketplace listings stop changing under you

Version 2.1.340, released December 8, 2026, lists this under Changed:

> Changed plugins from third-party marketplaces: most edits to a plugin's marketplace listing now reach you only with a new version or a reinstall

A marketplace listing is the entry that says where a plugin comes from and what it is. The changelog says that most edits to it now wait for a version bump or a reinstall.

The changelog does not say which edits count as "most", and it does not say which edits still arrive immediately. It also covers only third-party marketplaces. So the entry narrows one route by which a listing can change under an installed plugin. It does not tell you what the listing pointed at when you installed it, and it does not give you a way to compare that to today.

This follows earlier work. Version 2.1.325 let a marketplace `ref` be a full commit ID, which we covered in [Claude Code now pins marketplaces to a commit](/blog/claude-code-pins-and-protects-config/). The two changes are complementary: pinning fixes what a listing resolves to, and the new behavior slows edits to the listing itself.

## Oversized frontmatter is skipped

The same release has a line about size:

> Changed skills, commands, and agents from a project or plugin to not load if the frontmatter at the top of their file is over 64 KB; `/status` names the file

Frontmatter is the YAML block at the top of a `SKILL.md`. Past 64 KB, the skill does not load, and `/status` reports which file was skipped. The changelog gives no reason for the limit, so we will not guess at one.

The practical point is that a skill can be present on disk and absent from the session. That is the same gap we described when `/status` started listing broken config in [Claude Code now tells you which config files are broken](/blog/claude-code-status-lists-broken-config/): a directory listing is not a list of what is loaded.

## Auto mode ignores approvals from skill hooks

Version 2.1.345, released December 10, 2026, changed auto mode:

> Changed auto mode to ignore approvals from hooks of skills, commands and agents; hooks in your settings and plugins can still approve

A skill can declare hooks. Under this change, if one of those hooks approves a tool call, auto mode no longer counts the approval. Hooks in your own settings and in plugins still can. The line separates hooks the user configured or installed as a plugin from hooks that arrived inside a skill, command or agent file.

Read narrowly, this says a skill file you copied from somewhere cannot approve its own actions in auto mode. It does not say such a hook cannot run, and it does not say what happens in other permission modes. The changelog is silent on both.

## What a team can check

Each change is a client-side guard. None of them is a statement about the content you installed. Three questions remain with you:

- **What bytes did you install?** The marketplace change slows listing edits but does not record what was installed.
- **Does it load?** A file over the frontmatter limit is skipped with only a `/status` entry to show for it.
- **Does a skill carry hooks?** Auto mode now discounts their approvals, but the hooks are still in the file and you still have to read it.

skillfold covers the first of these for the skills it manages. `skillfold.lock` records an exact commit SHA or version and a sha256 content hash per remote skill, and the hash is computed over every file in the skill directory (`src/skill.ts`, `src/lock.ts`). `skillfold install --frozen` fails if the installed files do not match, and `skillfold check` does the same offline. You can run it yourself:

```sh
npx tsx src/cli.ts check
```

## What skillfold does not solve here

skillfold does not install through Claude Code marketplaces, so it has no view of a marketplace listing and nothing in it responds to the 2.1.340 change. A plugin installed with `/plugin install` is outside the lockfile.

It does not enforce the 64 KB frontmatter limit either. A skill with oversized frontmatter hashes cleanly, installs cleanly, passes `check`, and is then skipped by Claude Code. Only `/status` tells you. The same goes for hooks inside a skill: the hash tells you the file did not change, not whether the hook in it is safe.

A pinned, hashed skill is a reproducible skill. It is not a verified one, and it is not necessarily one that loads.

## Sources

- Claude Code [changelog](https://code.claude.com/docs/en/changelog), entries for 2.1.340 (December 8, 2026) and 2.1.345 (December 10, 2026). Quotations are copied from those entries.
- skillfold behavior: `src/skill.ts`, `src/lock.ts`, and the [CLI reference](https://github.com/byronxlg/skillfold/blob/main/docs/cli.md).
