<div align="center">

# Skillfold

**Declarative skill manager for Claude Code, Codex, and Cursor**

[![npm](https://img.shields.io/npm/v/skillfold?style=flat-square)](https://www.npmjs.com/package/skillfold)
[![CI](https://img.shields.io/github/actions/workflow/status/byronxlg/skillfold/ci.yml?style=flat-square&label=CI)](https://github.com/byronxlg/skillfold/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[Website](https://skillfold.botsmith.dev/) &middot; [Blog](https://skillfold.botsmith.dev/blog/) &middot; [Getting Started](docs/getting-started.md) &middot; [Manifest](docs/manifest.md) &middot; [CLI](docs/cli.md)

[![Skillfold in 20 seconds (video)](https://skillfold.botsmith.dev/assets/brag.jpg)](https://skillfold.botsmith.dev/assets/brag.mp4)

</div>

A skill is a directory with a `SKILL.md` that Claude Code, Codex, or Cursor loads. With skillfold you declare them in one YAML file; it pins exact revisions in a lockfile and installs them reproducibly.

```yaml
# skillfold.yaml
skills:
  commit-helper: ./skills/commit-helper
  frontend-design: github:anthropics/skills/skills/frontend-design
  planning: npm:skillfold/planning
```

```console
$ skillfold install
  + commit-helper            ./skills/commit-helper
  + frontend-design          github:anthropics/skills/skills/frontend-design -> 8f3a9c1
  + planning                 npm:skillfold/planning -> 2.9.0

3 installed, 0 unchanged -> .claude/skills
lockfile: skillfold.lock
```

Commit `skillfold.yaml` and `skillfold.lock`. Anyone who clones the repo runs `skillfold install` and gets the same skills.

## Get started

```sh
npm install -g skillfold       # requires Node 20+

skillfold init                 # scaffold a manifest and an example skill
skillfold add github:anthropics/skills/skills/frontend-design   # add, install, write the lockfile
```

Private GitHub repos use your `gh` or git sign-in, or `GITHUB_TOKEN`.

## How it works

- **Pinned.** The lockfile records the commit SHA or version each remote skill resolved to, plus a sha256 of its contents. `install` never moves a pin; `update` does. `install --frozen` is `npm ci` for skills: it fails on drift and verifies every hash.
- **Safe.** Skillfold never overwrites or deletes a skill directory it did not install, unless you pass `--force`.
- **Multi-agent.** `targets: [claude, codex, cursor]` (default: `claude`) installs to:

  | Target | Skills | Rules |
  | --- | --- | --- |
  | `claude` | `.claude/skills` | `.claude/rules` |
  | `codex` | `.agents/skills` | managed block in `AGENTS.md` |
  | `cursor` | `.cursor/skills` | `.cursor/rules` (`.mdc`) |

- **Checked in CI.** `skillfold check` verifies offline that the manifest, lockfile, and installed files agree, and exits nonzero if not:

  ```yaml
  - uses: byronxlg/skillfold@main   # runs: npx skillfold check
  ```

## Compose and rules

Composed skills combine other skills into one generated SKILL.md, with their supporting files and `allowed-tools`:

```yaml
compose:
  reviewer:
    description: Review code changes together with their tests.
    use: [code-review, testing]
```

Rules are single markdown files, locked and installed like skills:

```yaml
rules:
  code-style: ./rules/code-style.md
  security: github:acme/standards/rules/security.md@v3
```

See [compose](docs/manifest.md#compose) and [rules](docs/manifest.md#rules), including per-target and per-host rule selection.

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

Add `-g` to manage your user-level skills, with the manifest in `~/.config/skillfold/`. See the [CLI reference](docs/cli.md). Everything is also exported as a library: `import { loadManifest, resolveManifest, syncSkillsDir } from "skillfold"`.

## Share your skills

Publish an npm package with an `agentskills` map and the `skillfold-skill` keyword (which makes it show up in `skillfold search`). Anyone can then run `skillfold add npm:my-skills/tdd`:

```json
{
  "name": "my-skills",
  "keywords": ["skillfold-skill"],
  "agentskills": { "tdd": "./skills/tdd" }
}
```

See [Publishing](docs/publishing.md). Skillfold ships its own library, installable with `skillfold add npm:skillfold/<name>`:

`planning` &middot; `research` &middot; `decision-making` &middot; `code-writing` &middot; `code-review` &middot; `testing` &middot; `writing` &middot; `summarization` &middot; `github-workflow` &middot; `file-management` &middot; `skillfold-cli`
