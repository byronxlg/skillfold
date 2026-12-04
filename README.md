<div align="center">

# Skillfold

**Declarative skill manager for Claude Code, Codex, and Cursor**

[![npm](https://img.shields.io/npm/v/skillfold?style=flat-square)](https://www.npmjs.com/package/skillfold)
[![CI](https://img.shields.io/github/actions/workflow/status/byronxlg/skillfold/ci.yml?style=flat-square&label=CI)](https://github.com/byronxlg/skillfold/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[Website](https://skillfold.botsmith.dev/) &middot; [Blog](https://skillfold.botsmith.dev/blog/) &middot; [Getting Started](docs/getting-started.md) &middot; [Manifest](docs/manifest.md) &middot; [CLI](docs/cli.md)

[![Skillfold in 20 seconds (video)](https://skillfold.botsmith.dev/assets/brag.jpg)](https://skillfold.botsmith.dev/assets/brag.mp4)

</div>

A skill is a directory with a `SKILL.md` that your coding agent loads. You declare skills in one YAML file; skillfold pins exact revisions in a lockfile and installs them reproducibly.

To set it up with your agent, give it this:

```text
Set up skillfold in this project (docs: https://skillfold.botsmith.dev/llms.txt): run `npx skillfold init && npx skillfold install`, read `.claude/skills/skillfold-cli/SKILL.md`, add the skills this project needs (the header of `skillfold.yaml` lists starters), then commit `skillfold.yaml` and `skillfold.lock`.
```

```yaml
# skillfold.yaml
skills:
  commit-helper: ./skills/commit-helper
  frontend-design: github:anthropics/skills/skills/frontend-design
  code-review: npm:skillfold/code-review
  testing: npm:skillfold/testing
```

```console
$ skillfold install
  + commit-helper            ./skills/commit-helper
  + frontend-design          github:anthropics/skills/skills/frontend-design -> 8f3a9c1
  + code-review              npm:skillfold/code-review -> 2.9.0
  + testing                  npm:skillfold/testing -> 2.9.0

4 installed, 0 unchanged -> .claude/skills
lockfile: skillfold.lock
```

Commit `skillfold.yaml` and `skillfold.lock`; the installed directories can be gitignored. Anyone who clones the repo runs `skillfold install` and gets the same skills, and `skillfold update` pulls upstream changes.

## Get started

```sh
npm install -g skillfold       # requires Node 20+

skillfold init                 # scaffold a manifest and an example skill
skillfold add github:anthropics/skills/skills/frontend-design   # add, install, write the lockfile
```

Private GitHub repos use your `gh` or git sign-in, or `GITHUB_TOKEN`.

## How it works

- **Pinned.** The lockfile records the commit SHA or version each remote skill resolved to, plus a sha256 of its contents. `install` keeps existing pins (`@installed` sources follow your installed npm package); `update` moves them.
- **Safe.** Hand-written skills can sit next to managed ones. Skillfold never overwrites or deletes a directory it did not install, unless you pass `--force`.
- **Multi-agent.** `targets: [claude, codex, cursor]` (default: `claude`) installs to:

  | Target | Skills | Rules |
  | --- | --- | --- |
  | `claude` | `.claude/skills` | `.claude/rules` |
  | `codex` | `.agents/skills` | managed block in `AGENTS.md` |
  | `cursor` | `.cursor/skills` | `.cursor/rules` (`.mdc`) |

- **CI.** `skillfold install --frozen` is `npm ci` for skills: it installs exactly what the lockfile pins and fails on any drift or hash mismatch. If you commit the installed directories instead, `skillfold check` verifies them offline, also available as an action:

  ```yaml
  - uses: byronxlg/skillfold@main   # runs: npx skillfold check
  ```

## Compose and rules

Composed skills combine declared skills into one generated SKILL.md, with their supporting files:

```yaml
compose:
  reviewer:
    description: Review code changes together with their tests.
    use: [code-review, testing]
```

Rules are single markdown instruction files, locked and installed like skills:

```yaml
rules:
  code-style: ./rules/code-style.md
  security: github:acme/standards/rules/security.md@v3
```

See [compose](docs/manifest.md#compose) and [rules](docs/manifest.md#rules); rules can also be limited to specific targets or hostnames.

## Commands

| Command | What it does |
| --- | --- |
| `skillfold init` | Scaffold a starter manifest and example skill |
| `skillfold add <source>` | Add a skill to the manifest and install it |
| `skillfold remove <name>` | Remove a skill or rule and uninstall it |
| `skillfold install` | Install everything declared, write the lockfile |
| `skillfold update [name...]` | Re-resolve refs, move pins, and reinstall |
| `skillfold check` | Verify manifest, lockfile, and installed files agree |
| `skillfold list` | Show the status of every skill and rule |
| `skillfold info <name>` | Show source, pin, hash, and install path |
| `skillfold search [query]` | Search npm for published skills |

Add `-g` to manage your user-level skills, with the manifest in `~/.config/skillfold/`. See the [CLI reference](docs/cli.md). The core is also a library: `import { loadManifest, resolveManifest, syncSkillsDir } from "skillfold"`.

## Share your skills

Publish an npm package with an `agentskills` map and the `skillfold-skill` keyword (which makes it show up in `skillfold search`). Anyone can then run `skillfold add npm:my-skills/tdd`:

```json
{
  "name": "my-skills",
  "keywords": ["skillfold-skill"],
  "agentskills": { "tdd": "./skills/tdd" }
}
```

See [Publishing](docs/publishing.md). The skillfold package itself ships 11 skills, each installable with `skillfold add npm:skillfold/<name>`:

`planning` &middot; `research` &middot; `decision-making` &middot; `code-writing` &middot; `code-review` &middot; `testing` &middot; `writing` &middot; `summarization` &middot; `github-workflow` &middot; `file-management` &middot; `skillfold-cli`
