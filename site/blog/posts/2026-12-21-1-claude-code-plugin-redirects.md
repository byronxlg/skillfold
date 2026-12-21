---
title: Claude Code lets an organization swap the plugin you installed for a vetted copy. A repo can no longer install plugins for you.
description: Claude Code 2.1.349 stopped auto-loading plugins a project declares, and 2.1.352 added pluginRedirects so admins can swap a plugin for a vetted copy. What each does.
date: 2026-12-21
tags: [ecosystem]
---

Two entries in the [Claude Code changelog](https://code.claude.com/docs/en/changelog) answer the same question from opposite ends: who decides which copy of a plugin runs on a developer's machine? Version 2.1.349 takes some of that decision away from the repository you cloned. Version 2.1.352 hands some of it to the organization you work for. This post covers what each entry says, what it leaves out, and where a plugin's contents still need checking by someone.

The changelog is undated, so everything below is cited by version number, as the earlier posts on this blog do.

## A project can no longer pull plugins in by itself

A project can ship a `.claude/settings.json` that lists plugins in `enabledPlugins` and the marketplaces they come from in `extraKnownMarketplaces`. Version 2.1.349 changed what happens when a developer opens such a project. Two entries from that release:

> Changed interactive sessions to stop loading uninstalled plugins from a project's `enabledPlugins` when its `extraKnownMarketplaces` are set up. Install them, or run `/reload-plugins`

> Changed startup to stop downloading a plugin from your own `enabledPlugins` when only the project declares its marketplace or the project sets custom environment variables; run `claude plugin install`

Read plainly, the first entry says a plugin that the project enables but you have not installed no longer loads in an interactive session. You install it, or you run `/reload-plugins`. The second says that startup no longer downloads a plugin on your behalf in two cases: when the marketplace is declared only by the project, and when the project sets custom environment variables.

What the entries do not say is equally useful to know. They do not say the project's declaration is ignored: the plugin is still listed, and you can still install it. They do not say what `/reload-plugins` shows you before it loads anything. And they say nothing about plugins you already installed. The change moves a download from "happens at startup" to "happens when a person asks for it". It does not inspect what is downloaded.

## An organization can redirect a plugin to its own copy

Version 2.1.352 added a managed setting. The changelog entry reads:

> Added `pluginRedirects` managed setting: organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options

The entry names three things. The setting is managed, meaning it is set by an administrator and not by a project or a user. The target is "a vetted copy in a marketplace they manage". And what carries over is the plugin's enabled state and its non-secret options.

Version 2.1.353 followed with a fix that shows the mechanism has moving parts:

> Fixed a plugin's settings, secrets and data being deleted before managed `pluginRedirects` could move the plugin, when its old marketplace stopped listing it and `forceRemoveDeletedPlugins` was on

So a redirect can interact with another setting, `forceRemoveDeletedPlugins`, and in 2.1.352 that combination could delete a plugin's settings, secrets and data before the move happened. 2.1.353 fixed it. The changelog does not say how many installs, if any, were affected, and we have not tested it.

The entry also leaves some questions open that matter to anyone planning to use it:

- "Vetted" is the organization's word for its own process. The changelog does not describe what vetting consists of, and Claude Code does not check it.
- The entry does not say whether the redirected copy is compared to the original in any way. It moves the user; it does not diff the two.
- Secret options are not carried over, per the entry. A user is likely to be asked for them again, though the changelog does not describe that step.

## The two changes are two halves of one control

Taken together, the releases make the install decision more deliberate on both sides. A repository can suggest a plugin but a person has to install it. An organization can choose which copy a given plugin name resolves to. In both cases the question "which bytes ran" is answered by a marketplace, which is a place someone else controls, plus whatever process the organization runs on its own copy.

That is a reasonable design and it fits a pattern in the earlier entries we have covered: marketplace `ref` accepting a full commit ID in [2.1.325](/blog/claude-code-pins-and-protects-config/), and edits to marketplace listings waiting for a new version in [2.1.340](/blog/claude-code-marketplace-edits-and-frontmatter-limit/). Each narrows one way that plugin content can change without a person choosing it.

## What skillfold does not solve here

skillfold does not manage plugins. It installs skills, rules and composed skills from local paths, GitHub and npm into `.claude/skills` and `.claude/rules` (and the Codex and Cursor equivalents), and pins them in `skillfold.lock` with an exact revision and a sha256 content hash. Plugins, marketplaces, `enabledPlugins` and `pluginRedirects` are outside what it reads or writes. If your organization uses `pluginRedirects`, skillfold neither sees nor affects it.

Where the two overlap is a skill that arrives inside a plugin. That skill is whatever the plugin version contains, and skillfold's lockfile does not describe it. Anyone who needs a skill pinned and hash-checked has to install it as a skill, which is a different distribution path from a plugin and gives up whatever the plugin bundled alongside it.

Two further limits apply even to what skillfold does manage:

- A hash proves the content matches what was recorded at install time. It does not say the content was safe when it was recorded. Choosing to trust a source is still a human decision.
- `skillfold check` compares the manifest, the lockfile and the installed files offline, and `install --frozen` fails on any drift (see the [CLI reference](https://github.com/byronxlg/skillfold/blob/main/docs/cli.md)). Neither can tell you whether your organization's marketplace holds a plugin that a reviewer actually read.

## What to do with this

If you administer a Claude Code deployment, the entries give you a lever you did not have before. Reading the 2.1.352 entry again, the lever is only as good as the review behind the "vetted copy". Decide who reviews the copy, what they look at, and what triggers a re-review when upstream moves. Write that down where the next administrator will find it.

If you maintain a repository that declares plugins in `.claude/settings.json`, expect contributors on 2.1.349 or later to see the plugin listed but not loaded until they install it. A line in the README saying which plugins the project expects, and how to install them, saves a round of questions.

If you only consume plugins, note which marketplace each one comes from and whether the listing is pinned to a commit. The changelog now gives you a few more ways to make that explicit, and none of them replace reading what you install.
