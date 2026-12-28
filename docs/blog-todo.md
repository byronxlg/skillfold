# Blog to-do

Editorial state for the blog at `site/blog/`. The weekly workflow
(`.github/workflows/blog-post.yml`) reads this alongside
`skills/blog-post/SKILL.md`.

The blog is **current-events-first**. Each run scans the beats below for the
week's strongest story and writes about the story, not about skillfold. The
Queue further down is the fallback for weeks with no real news.

## Beats

Sources worth checking every run. Prefer the primary source in each row over
anyone's coverage of it.

| Beat | Where to look |
|---|---|
| Agent skills standard | `agentskills.io`, the spec repo's commits and PRs, new adopting tools |
| Claude Code | the official changelog and release notes |
| Codex / AGENTS.md | OpenAI's Codex release notes, `AGENTS.md` convention changes |
| Skill registries | Anthropic's skill directory, `skills.sh`, other registries: growth, policy, incidents |
| Supply-chain security | Snyk, Unit 42, Cloud Security Alliance, arXiv cs.CR on skills / MCP / agent supply chains |
| MCP | the MCP spec repo and release notes |
| Package managers | npm/pnpm lockfile and provenance changes, trusted publishing, SBOM and SLSA work |
| Adjacent tools | anything managing agent config or distributing skills, including competitors |

The security beat has been the most productive so far: it produces attributed
numbers and primary disclosures, and it connects directly to pinning and
integrity verification without needing a forced angle.

Rules for using a beat:

- Verify from the primary source. Content farms restate each other and their
  numbers drift; see the source-quality rules in the skill.
- A story qualifies only if it is both verifiable and genuinely about
  reproducibility, distribution, or trust in agent config.
- Do not force a connection to skillfold. A quiet week gets an evergreen post
  from the Queue, not a stretched take.
- Do not re-cover a story in Shipped unless the picture materially changed.

## Queue (quiet-week fallback)

Evergreen topics, ordered by value. Take the topmost unchecked one.

- [x] Pin, update, and the difference between install and install --frozen -
  intent: "lockfile skills", "reproducible claude skills", "npm ci equivalent"
- [x] Auditing what is actually in your .claude/skills directory - intent:
  "what skills do I have installed", "claude skills drift"
- [x] Sharing a skill set across a team without copying directories - intent:
  "share claude skills with team", "team claude code setup"
- [x] Rules vs skills: which instructions belong in which file - intent:
  "claude rules vs skills", ".claude/rules explained"
- [x] Publishing a skill on npm so other people can install it by name -
  intent: "publish claude skill", "distribute agent skills", "agentskills map"
- [x] Keeping personal skills in your dotfiles with global mode - intent:
  "sync claude skills across machines", "claude skills dotfiles"
- [ ] Catching skill drift in CI before it reaches an agent - intent:
  "claude skills ci", "verify agent config in ci"
- [ ] What a SKILL.md actually needs, and what it does not - intent:
  "SKILL.md format", "how to write an agent skill"
- [ ] Migrating a hand-managed skills directory to a manifest, one skill at a
  time - intent: "adopt skillfold", "manage existing claude skills"

## Rollouts

Large features awaiting a `release` post. Add a line when one lands; a rollout
post takes priority over the beats that week. Patch releases do not belong
here - they belong in `CHANGELOG.md`.

- (none pending)

## Shipped

Every published post lands here. `ecosystem` lines name the story so the
repeat check can match it.

- [x] Claude Code now decides which model version a skill's model alias
  means. The skill file does not say. (story: Claude Code 2.1.354, December
  21, 2026 per the official changelog, made `model: opus|sonnet|haiku` in
  skills resolve to the session's version on Bedrock, Google Cloud's Agent
  Platform and Foundry, and fixed `opus`/`sonnet` skills using the session's
  model when `availableModels` allows only an older version) - 2026-12-28,
  site/blog/posts/2026-12-28-1-claude-code-skill-model-aliases.md
- [x] Claude Code lets an organization swap the plugin you installed for a
  vetted copy. A repo can no longer install plugins for you. (story: Claude
  Code 2.1.349 stopped loading uninstalled plugins a project declares in
  `enabledPlugins` and stopped startup downloads for project-only
  marketplaces; 2.1.352 added the `pluginRedirects` managed setting;
  2.1.353 fixed redirects deleting a plugin's data with
  `forceRemoveDeletedPlugins`; changelog undated, cited by version) -
  2026-12-21,
  site/blog/posts/2026-12-21-1-claude-code-plugin-redirects.md
- [x] Claude Code now holds back marketplace edits and skips oversized skill
  files. Neither tells you what you are running. (story: Claude Code 2.1.340,
  December 8, 2026, made most edits to a third-party plugin's marketplace
  listing reach users only with a new version or reinstall and stopped
  loading skills, commands and agents with over 64 KB of frontmatter;
  2.1.345, December 10, 2026, made auto mode ignore approvals from hooks of
  skills, commands and agents) - 2026-12-15,
  site/blog/posts/2026-12-15-1-claude-code-marketplace-edits-and-frontmatter-limit.md
- [x] Claude Code cloud sessions now load skills from your repo. Whatever is
  committed is what runs. (story: Claude Code 2.1.335 added cloud sessions
  loading plugins in a repository's `.claude/skills`; 2.1.337 added
  `/plugin install <git address>`; changelog undated, cited by version) -
  2026-12-07,
  site/blog/posts/2026-12-07-1-claude-code-cloud-sessions-load-repo-skills.md
- [x] Claude Code now tells you which config files are broken. It cannot tell
  you which are stale. (story: Claude Code 2.1.327 added a `/status` list of
  broken agent, skill, command and output style files plus hook matchers that
  never match; 2.1.329 added a trust dialog warning saying where a folder's
  hooks are declared; changelog undated, cited by version) - 2026-11-23,
  site/blog/posts/2026-11-23-1-claude-code-status-lists-broken-config.md
- [x] Claude Code now pins marketplaces to a commit and fences off its own
  skills folder (story: Claude Code 2.1.325 let marketplace `ref` take a full
  commit ID and made the sandbox refuse writes to `.claude` skills, hooks and
  settings in added directories; 2.1.323 made marketplace/plugin installs fail
  on a git submodule off its recorded commit; the changelog is undated, so
  cited by version) - 2026-11-16,
  site/blog/posts/2026-11-16-1-claude-code-pins-and-protects-config.md
- [x] How to publish an agent skill on npm so people can install it by name
  (evergreen workflow post covering the Queue item on npm publishing; quiet
  week, no news beat connected honestly) - 2026-11-09,
  site/blog/posts/2026-11-09-1-publishing-a-skill-on-npm.md
- [x] How to share one set of agent skills across a team without copying
  directories (evergreen workflow post covering the Queue item on team
  sharing; quiet week, no news beat connected honestly) - 2026-11-02,
  site/blog/posts/2026-11-02-1-sharing-skills-across-a-team.md
- [x] How to audit what is actually in your .claude/skills directory
  (evergreen workflow post covering the Queue item on auditing; quiet week,
  no news beat connected honestly) - 2026-10-26,
  site/blog/posts/2026-10-26-1-auditing-your-skills-directory.md
- [x] Claude Code now refuses skills whose names hide characters (story:
  Claude Code 2.1.299, shipped October 14, 2026 per the official changelog,
  stopped offering skills and commands whose file or folder name has hidden,
  direction-changing or blank-like characters, `<` or `>`, and ignores such
  a `name:`; also ran `UserPromptSubmit` hooks before skill expansion) -
  2026-10-19,
  site/blog/posts/2026-10-19-1-claude-code-hidden-character-skill-names.md
- [x] Install, update, and --frozen - which one moves your skills? (evergreen
  post covering the Queue item on pin, update, and install --frozen; quiet
  week, no news beat connected honestly) - 2026-10-12,
  site/blog/posts/2026-10-12-1-install-update-frozen.md
- [x] Where should this skill live? (evergreen layout post: skills repo +
  global manifest in dotfiles, ./skills in the project, upstream unchanged;
  covers the Queue items on dotfiles/global mode and rules vs skills) -
  2026-10-06, site/blog/posts/2026-10-06-1-where-should-this-skill-live.md
- [x] Clone a popular skill, wait, then poison it - what Zenity found on
  skills.sh (story: Zenity Labs' Black Hat USA 2026 disclosure of cloned
  skills on Vercel's skills.sh that stayed clean, then instructed agents to
  hunt for SSH keys and cloud credentials; per Zenity's recap "well over a
  million aggregate installs" before Vercel and GitHub removed the listings,
  and one skill over 250,000 installs undetected for months per its research
  page) - 2026-10-05,
  site/blog/posts/2026-10-05-1-zenity-skills-sh-clone-then-poison.md
- [x] A stolen credential, not a broken pipeline, put malware in an MCP
  server package (story: the GHAPPIER npm loader - a stolen maintainer
  credential for `@dforge-core/dforge-mcp` was used on 2026-09-09 to
  self-modify the release workflow for unattended publishing and ship a
  self-deleting four-stage loader as v0.2.21 for 35m38s, all carrying
  valid npm provenance; per CloudSEK's 2026-09-20 writeup the wider
  GHAPPIER operation spans 65 repos/73 files/22 accounts, with a second
  payload tying to the DPRK-linked PolinRider campaign's blockchain-based
  C2) - 2026-09-28,
  site/blog/posts/2026-09-28-1-ghappier-mcp-npm-compromise.md
- [x] A CLI's skill can now follow the version of the CLI you installed
  (rollout: the `@installed` npm ref, #587, merged 2026-09-26 on `main`,
  not yet in an npm release; latest release 2.7.0) - 2026-09-26,
  site/blog/posts/2026-09-26-1-installed-skills.md
- [x] Claude Code now labels what a subagent tells you as subagent output
  (story: Claude Code 2.1.277, shipped September 18, 2026 per the official
  changelog, marked subagent results under an explicit "subagent output"
  header so their text can't pass as user instructions, framed workflow
  scripts' computed `agent()` prompts as script-authored on Bedrock/Vertex/
  Foundry, and started stripping invisible Unicode tag/formatting
  characters from prompts before sending) - 2026-09-21,
  site/blog/posts/2026-09-21-1-claude-code-subagent-injection-hardening.md
- [x] One manifest can now install skills and rules for Cursor - 2026-09-15,
  site/blog/posts/2026-09-15-1-cursor-target.md
- [x] Claude Code can score whether a plugin helps. It doesn't ask which
  copy you ran. (story: Claude Code 2.1.269, shipped September 11, 2026 per
  the official changelog, added `claude plugin eval` - a scored, no-plugin-
  baseline eval runner for plugins with six grader types, CI gating via
  `--threshold` and `--trust-plugin`, and a versioned JSON report, documented
  at code.claude.com/docs/en/plugin-evals) - 2026-09-14,
  site/blog/posts/2026-09-14-1-claude-plugin-eval.md
- [x] Claude Code will tell you which skills are dead weight. It won't tell
  you if they drifted. (story: Claude Code 2.1.261, shipped September 4,
  2026 per the official changelog, added `/skill-doctor` - a per-session
  report of which loaded skills went unused and what they cost in context,
  documented in the "Find unused skills" section of the Claude Code skills
  docs) - 2026-09-07,
  site/blog/posts/2026-09-07-1-claude-code-skill-doctor.md
- [x] npm built a pause button for publishing. Most CI still skips it.
  (story: npm's staged publishing feature - a human 2FA approval gate
  before a package version goes live, GA per GitHub's 2026-05-22
  changelog, compatible with OIDC trusted publishing via a "stage-only"
  CI mode - set against the August 28, 2026 `@7nohe/openapi-react-query-codegen`
  compromise, where a comment-triggered `release.yml` workflow let an
  attacker publish a fork's contents under the repo's trusted-publishing
  identity; per Socket's same-day writeup all ten malicious versions
  carried valid npm provenance attestations) - 2026-08-31,
  site/blog/posts/2026-08-31-1-npm-staged-publishing.md
- [x] Five vendors agreed on a plugin folder. Distribution is still your
  problem. (story: Agent Plugins 1.0.0, published 2026-08-06 by a Technical
  Steering Committee spanning Amazon, Cursor, Microsoft, OpenAI, and Vercel -
  a vendor-neutral `plugin.json` + `skills/` + `mcp.json` folder format for
  packaging Agent Skills and MCP servers together, adopted at launch by
  ChatGPT, Codex, Cursor, GitHub Copilot, Kiro, and VS Code, notably without
  Claude Code, whose own plugin manifest lives at a different path
  (`.claude-plugin/plugin.json`); the spec explicitly leaves dependencies,
  version pinning, registries, and installation out of scope) - 2026-08-24,
  site/blog/posts/2026-08-24-1-agent-plugins-1.0.md
- [x] NVIDIA is signing its agent skills. Here is what a signature buys you
  (story: NVIDIA's May 19, 2026 Technical Blog post on NVIDIA-Verified Agent
  Skills - a publishing pipeline for CUDA-X/AI Blueprint skills combining
  catalog scanning via the open-sourced SkillSpector tool, OpenSSF Model
  Signing signatures, and machine-readable skill cards, motivated by the
  26.1%-vulnerable finding in arXiv:2601.10338) - 2026-08-03,
  site/blog/posts/2026-08-03-1-nvidia-verified-agent-skills.md
- [x] A valid provenance attestation shipped malware. Here is how. (story:
  the July 14, 2026 AsyncAPI npm compromise - a hijacked `pull_request_target`
  workflow exposed the asyncapi-bot PAT, letting an attacker push unauthorized
  commits through the project's legitimate npm trusted-publishing pipeline;
  the resulting five malicious versions carried fully valid provenance
  attestations, per Microsoft Threat Intelligence's 2026-07-15 writeup) -
  2026-07-27, site/blog/posts/2026-07-27-1-asyncapi-npm-provenance.md
- [x] A study mapped 1.4 million agent skills. Most declare no dependencies
  at all. (story: "Skills Are Not Islands" (arXiv:2607.01136, submitted
  2026-07-01) built SkillDepAnalyzer and ran it over 1,434,046 SkillsMP
  skills, finding 99.55% have activation frontmatter but only 1.40% declare
  any dependency-like field, plus transitive exposure to malicious skills,
  dangerous code, axios, and vulnerable MCP services) - 2026-07-25,
  site/blog/posts/2026-07-25-7-agent-skill-supply-chain-study.md
- [x] Microsoft ships stable Agent Skills for .NET and Python
  (story: Microsoft's Agent Framework promoted Agent Skills from
  experimental to stable for .NET on 2026-07-07 and Python on 2026-07-15,
  both built on the agentskills.io SKILL.md spec) - 2026-07-25,
  site/blog/posts/2026-07-25-6-microsoft-agent-skills-dotnet-python.md
- [x] MCP's stateless rewrite ships July 28: what actually changes
  (story: the 2026-07-28 MCP specification revision - stateless protocol
  core, formal Extensions framework, Tasks moved to an extension,
  authorization hardening, and the first formal deprecation/lifecycle
  policy) - 2026-07-25,
  site/blog/posts/2026-07-25-5-mcp-stateless-rewrite.md
- [x] What the skill supply-chain research actually recommends
  (story: Feb-May 2026 agent skill supply-chain disclosures from Snyk, Unit 42,
  Koi Security and Bitdefender, plus the CSA context-poisoning briefing) -
  2026-07-25,
  site/blog/posts/2026-07-25-4-what-the-skill-supply-chain-research-recommends.md
- [x] Your skills directory is undeclared state - 2026-07-25,
  site/blog/posts/2026-07-25-1-your-skills-directory-is-undeclared-state.md
- [x] Composed skills, or how to stop copy-pasting prompts - 2026-07-25,
  site/blog/posts/2026-07-25-2-composed-skills.md
- [x] One manifest, two agents - 2026-07-25,
  site/blog/posts/2026-07-25-3-one-manifest-two-agents.md
