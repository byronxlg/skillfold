---
title: Claude Code now decides which model version a skill's model alias means. The skill file does not say.
description: Claude Code 2.1.354 resolves model aliases in skills to the session's version on cloud providers. What changed, what a pinned skill file still leaves open, and what to check.
date: 2026-12-28
tags: [ecosystem]
---

A skill's frontmatter can carry a `model:` field. Version 2.1.354 of Claude Code, listed under December 21, 2026 in the [official changelog](https://code.claude.com/docs/en/changelog), changed what that field means on three cloud platforms, and fixed a related case where it picked the wrong model. This post covers what the entries say, why they matter to anyone who treats a skill as a pinned artifact, and what no lockfile can pin.

## What the changelog says

Two entries in the 2.1.354 section concern skills and the `model` field. The first is a change:

> Changed skills and commands with `model: opus`, `sonnet` or `haiku` on Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry to use the session's version of that family

The second is a bug fix:

> Fixed skills and commands with `model: opus` or `sonnet` using the session's model when `availableModels` or your organization allows only an older version

Read plainly, the first entry says that on those three platforms a skill that asks for `opus` gets whichever Opus version the current session is running. The second says a skill asking for `opus` or `sonnet` could end up on the session's model even when `availableModels` or the organization's policy allowed only an older version of that family. The changelog does not say which version a skill got before the change, so this post does not guess.

The same release carries a neighboring entry that shows why the distinction matters:

> Changed (breaking) `sonnet`: Sonnet 5.6 gives an error if `CLAUDE_CODE_EXTRA_BODY` sets thinking to `disabled` or `between_tools`; drop that setting, or pin Sonnet 5.5, which accepts `between_tools`

That entry is about a setting, not a skill. It is here because it shows that a model family name and a model version are different things with different behavior, and that the changelog treats the gap between them as worth a breaking-change label.

## Why a skill author should care

A family alias in a skill is a deliberate choice to follow the platform. `model: sonnet` says "a Sonnet", and the version is left to the session. That is a reasonable design, and the changelog entry makes it more consistent: a skill does not carry its own idea of which version "sonnet" is.

The consequence is that two people can run byte-identical skills and get different models. One has a session on Sonnet 5.5, another on 5.6. The skill file is the same, its hash is the same, and the behavior can differ. The model is an input to the run that sits outside the skill.

This is not a defect in the changelog entry. It is what an alias is. But it changes what a reproducibility claim about a skill can honestly cover.

## What a lockfile does and does not hold

skillfold records an exact commit SHA or npm version for each remote skill, plus a sha256 content hash, in `skillfold.lock`. `install --frozen` fails on drift between manifest and lock and verifies those hashes (see the [CLI reference](https://github.com/byronxlg/skillfold/blob/main/docs/cli.md)). So the text of a skill, including a `model: sonnet` line in its frontmatter, is the same on every machine that installs from the lockfile.

It stops there. The lockfile pins the alias, not what the alias resolves to. Which version "sonnet" means is decided by the session, the platform and the organization's `availableModels` policy, none of which live in a skill directory or a lockfile. Nothing in `skillfold.yaml` or `skillfold.lock` records or constrains it.

There is one more place the field can go missing. Composed skills are generated: the code in `src/compose.ts` writes a frontmatter with `name`, `description` and, when there are any, `allowed-tools`, and nothing else. A `model:` line in an input skill is not carried into the composed skill. If you compose a skill from inputs that each ask for a model family, the composed one asks for none and runs on whatever the session uses. That is current behavior, not a documented feature, so check it against your own composed output before relying on it either way.

You can see the composed frontmatter for yourself after an install:

```sh
npx skillfold install
head -n 6 .claude/skills/<composed-name>/SKILL.md
```

## What to do about it

Three practical points, none of them requiring a tool.

- **Decide whether the alias is the point.** If a skill needs one model version's specific behavior, a family alias will not guarantee it on platforms where the session sets the version. If it only needs a capability tier, the alias is correct and the new behavior is what you want.
- **Pin the model where the model is set.** The changelog's own advice for its breaking entry is to pin Sonnet 5.5. That pin lives in session or organization configuration, which is where a model version is chosen. Record it next to your project settings in version control so reviewers can see it.
- **Test a skill on the model it runs on.** A skill reviewed on one version and run on another has not been tested as it runs. If the skill matters, run it on each version your team uses.

## What skillfold does not solve here

skillfold does not pin, record, or check a model. It does not read the `model:` field, does not warn when two machines run different versions, and does not know what `availableModels` allows. The lockfile makes a skill's text reproducible and says nothing about the runtime that interprets it. If your concern is that the same skill behaves differently on different machines, the lockfile removes one cause, edited or drifted content, and leaves this one untouched.

It also does not preserve `model:` through composition, as described above. If that matters to you, keep that skill uncomposed.

## What to take from it

The changelog entry is small, and it is a good example of a wider point about agent configuration: a skill file is one input among several. The platform, the model version, the organization policy and the session settings all shape what happens, and each is controlled somewhere different. Pinning the file is worth doing because it removes a cause you can remove. It is not a claim about the whole run.
