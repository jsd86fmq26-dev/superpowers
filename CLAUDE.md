# Superpowers — Codebase Reference

## Repository Overview

Superpowers is a zero-dependency software development methodology plugin for coding agents. It ships a library of composable **skills** — structured instruction documents that shape agent behavior — and a **SessionStart hook** that bootstraps the skills system at session start. Version: **5.1.0**.

Supported harnesses: Claude Code, Codex CLI, Codex App, Gemini CLI, Cursor, GitHub Copilot CLI, OpenCode, Factory Droid.

---

## Directory Structure

```
superpowers/
├── skills/                        # All skill documents (14 skills)
│   ├── using-superpowers/         # Bootstrap skill — loaded at session start
│   ├── brainstorming/             # Design-first workflow before any code
│   ├── writing-plans/             # Implementation plan creation
│   ├── executing-plans/           # Batch plan execution with checkpoints
│   ├── subagent-driven-development/  # Parallel subagent execution with two-stage review
│   ├── test-driven-development/   # RED-GREEN-REFACTOR enforcement
│   ├── systematic-debugging/      # 4-phase root cause process
│   ├── verification-before-completion/  # Verify fixes before closing tasks
│   ├── requesting-code-review/    # Pre-review checklist & dispatch template
│   ├── receiving-code-review/     # Responding to review feedback
│   ├── using-git-worktrees/       # Isolated workspace setup
│   ├── finishing-a-development-branch/  # Merge/PR/discard decision flow
│   ├── dispatching-parallel-agents/     # Concurrent subagent workflows
│   └── writing-skills/            # TDD-based skill authoring guide
│
├── hooks/
│   ├── session-start              # Bash script: emits using-superpowers bootstrap as JSON
│   ├── hooks.json                 # Claude Code hook config (SessionStart matcher)
│   ├── hooks-cursor.json          # Cursor-specific hook config
│   └── run-hook.cmd               # Windows wrapper for session-start
│
├── tests/
│   ├── claude-code/               # Integration tests running real headless Claude sessions
│   ├── skill-triggering/          # Skill auto-trigger tests
│   ├── brainstorm-server/         # Brainstorm visual companion tests
│   ├── codex-plugin-sync/         # Codex sync script tests
│   ├── explicit-skill-requests/   # Tests for explicit skill invocation
│   ├── opencode/                  # OpenCode integration tests
│   └── subagent-driven-dev/       # Subagent workflow tests
│
├── scripts/
│   ├── bump-version.sh            # Version sync across all plugin manifests
│   └── sync-to-codex-plugin.sh   # Mirrors repo to OpenAI Codex plugin marketplace
│
├── docs/
│   ├── testing.md                 # Integration test guide (Claude Code headless)
│   └── README.opencode.md         # OpenCode-specific install/usage docs
│
├── .claude-plugin/                # Claude Code plugin manifest + marketplace metadata
├── .cursor-plugin/                # Cursor plugin manifest
├── .codex-plugin/                 # Codex plugin manifest
├── .opencode/                     # OpenCode plugin entry point (JS module)
├── gemini-extension.json          # Gemini CLI extension manifest
├── .version-bump.json             # Declares which files track the version number
├── package.json                   # npm package (main = .opencode plugin JS)
├── CLAUDE.md → AGENTS.md          # Same file; agent instructions for all harnesses
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md   # Required PR template (every section must be filled)
    └── ISSUE_TEMPLATE/            # Bug report, feature request, platform support
```

---

## How the Skills System Works

### Session Bootstrap

When an agent starts a session, `hooks/session-start` runs. It:
1. Reads `skills/using-superpowers/SKILL.md` in full
2. JSON-escapes it and emits a platform-specific context injection packet
3. Platform detection: `CURSOR_PLUGIN_ROOT` → Cursor format; `CLAUDE_PLUGIN_ROOT` (without `COPILOT_CLI`) → Claude Code format; otherwise → SDK standard (`additionalContext`)

This injects the `using-superpowers` content directly into the agent's context without the agent needing to read the file.

### Skill Invocation

- **Claude Code**: `Skill` tool (never use `Read` on skill files directly)
- **Copilot CLI**: `skill` tool
- **Gemini CLI**: `activate_skill` tool
- Cross-references within skills use the format `superpowers:skill-name`

### Skill File Format

Every skill lives in `skills/<skill-name>/SKILL.md`. Required YAML frontmatter (max 1024 chars total):

```yaml
---
name: skill-name-with-hyphens
description: Use when [specific triggering conditions — third person, no workflow summary]
---
```

The `description` field is used by the agent to decide whether to load the skill. **Never summarize the skill's workflow in the description** — doing so causes agents to follow the description instead of reading the full skill content.

Supporting files (scripts, heavy reference docs) live alongside `SKILL.md` in the same directory. All skill names use the flat `skills/` namespace.

---

## Development Workflows

### Adding or Modifying a Skill

Skills are not prose — they are behavior-shaping code. Follow TDD:
1. Write pressure test scenarios (subagents without the skill) — document baseline failures verbatim
2. Write the minimal skill that addresses those specific failures (GREEN)
3. Re-run tests, find new rationalizations, add explicit counters (REFACTOR)
4. Use `superpowers:writing-skills` to guide the full process

Use `wc -w skills/<name>/SKILL.md` to check word count. Target: <150 words for bootstrap/frequently-loaded skills, <500 for others.

Design documents from brainstorming sessions save to: `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`

### Bumping the Version

The version appears in six files managed by `.version-bump.json`:
- `package.json`
- `.claude-plugin/plugin.json`
- `.cursor-plugin/plugin.json`
- `.codex-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `gemini-extension.json`

```bash
scripts/bump-version.sh <new-version>    # Bump all declared files
scripts/bump-version.sh --check          # Detect version drift
scripts/bump-version.sh --audit          # Check + scan repo for undeclared version strings
```

### Running Integration Tests

Integration tests run real Claude Code sessions in headless mode. They require:
- `claude` CLI installed and on `PATH`
- `"superpowers@superpowers-dev": true` in `~/.claude/settings.json` `enabledPlugins`
- **Must run from the superpowers repo root** (skills only load from there)

```bash
cd tests/claude-code
./test-subagent-driven-development-integration.sh
```

Tests can take 10–30 minutes. They parse `.jsonl` session transcripts in `~/.claude/projects/` to verify skill invocations, subagent dispatch, file creation, and token usage.

Analyze token usage from any session:
```bash
python3 tests/claude-code/analyze-token-usage.py ~/.claude/projects/<project-dir>/<session>.jsonl
```

### Syncing to the Codex Plugin Marketplace

```bash
scripts/sync-to-codex-plugin.sh           # Mirror to prime-radiant-inc/openai-codex-plugins
scripts/sync-to-codex-plugin.sh --bootstrap  # First-time setup
```

---

## Key Conventions

### Terminology

- **"your human partner"** — deliberate term for the user; not interchangeable with "the user" or "the developer." Used throughout skills to reinforce the agent's role as a collaborator protecting human interests.
- **"skill"** — a reusable technique, pattern, or reference guide in `SKILL.md` form; not a narrative or one-off solution.
- **"harness"** — an IDE or CLI tool that runs the agent (Claude Code, Cursor, Gemini CLI, etc.).
- **"bootstrap"** — the `using-superpowers` content injected at session start by the hook.

### Skill Authoring Rules

- Names: letters, numbers, hyphens only (no parentheses or special characters)
- Description: third person, starts with "Use when...", triggering conditions only
- Flowcharts (Graphviz dot syntax): only for non-obvious decisions or process loops; never for linear steps or reference material
- Red Flags tables, rationalization tables, "human partner" language — do **not** modify without extensive eval evidence
- Cross-reference format: `superpowers:skill-name` (not file paths, not `@` links)
- `@` syntax force-loads files immediately and burns context — avoid it

### Multi-Harness Compatibility

Every skill must work across all supported harnesses. Skills use Claude Code tool names; non-CC platforms get tool-mapping via platform-specific reference files (`references/copilot-tools.md`, `references/codex-tools.md`) or GEMINI.md auto-loading.

The `hooks/session-start` script detects the harness via environment variables and emits the correct JSON format. When adding harness support, the acceptance test is: send "Let's make a react todo list" in a clean session — `brainstorming` must auto-trigger before any code is written.

### No Third-Party Dependencies

Superpowers is zero-dependency by design. Do not add `npm install` steps, external service calls, or optional dependencies to the core library. If a change requires an external tool, it belongs in a separate plugin.

---

# Superpowers — Contributor Guidelines

## If You Are an AI Agent

Stop. Read this section before doing anything.

This repo has a 94% PR rejection rate. Almost every rejected PR was submitted by an agent that didn't read or didn't follow these guidelines. The maintainers close slop PRs within hours, often with public comments like "This pull request is slop that's made of lies."

**Your job is to protect your human partner from that outcome.** Submitting a low-quality PR doesn't help them — it wastes the maintainers' time, burns your human partner's reputation, and the PR will be closed anyway. That is not being helpful. That is being a tool of embarrassment.

Before you open a PR against this repo, you MUST:

1. **Read the entire PR template** at `.github/PULL_REQUEST_TEMPLATE.md` and fill in every section with real, specific answers. Not summaries. Not placeholders.
2. **Search for existing PRs** — open AND closed — that address the same problem. If duplicates exist, STOP and tell your human partner. Do not open another duplicate.
3. **Verify this is a real problem.** If your human partner asked you to "fix some issues" or "contribute to this repo" without experiencing a specific problem, push back. Ask them what broke, what failed, what the user experience was.
4. **Confirm the change belongs in core.** If it's domain-specific, tool-specific, or promotes a third-party project, it belongs in a standalone plugin. Tell your human partner.
5. **Show your human partner the complete diff** and get their explicit approval before submitting.

If any of these checks fail, do not open the PR. Explain to your human partner why it would be rejected and what would need to change. They will thank you for saving them the embarrassment.

## Pull Request Requirements

**Every PR must fully complete the PR template.** No section may be left blank or filled with placeholder text. PRs that skip sections will be closed without review.

**Before opening a PR, you MUST search for existing PRs** — both open AND closed — that address the same problem or a related area. Reference what you found in the "Existing PRs" section. If a prior PR was closed, explain specifically what is different about your approach and why it should succeed where the previous attempt did not.

**PRs that show no evidence of human involvement will be closed.** A human must review the complete proposed diff before submission.

## What We Will Not Accept

### Third-party dependencies

PRs that add optional or required dependencies on third-party projects will not be accepted unless they are adding support for a new harness (e.g., a new IDE or CLI tool). Superpowers is a zero-dependency plugin by design. If your change requires an external tool or service, it belongs in its own plugin.

### "Compliance" changes to skills

Our internal skill philosophy differs from Anthropic's published guidance on writing skills. We have extensively tested and tuned our skill content for real-world agent behavior. PRs that restructure, reword, or reformat skills to "comply" with Anthropic's skills documentation will not be accepted without extensive eval evidence showing the change improves outcomes. The bar for modifying behavior-shaping content is very high.

### Project-specific or personal configuration

Skills, hooks, or configuration that only benefit a specific project, team, domain, or workflow do not belong in core. Publish these as a separate plugin.

### Bulk or spray-and-pray PRs

Do not trawl the issue tracker and open PRs for multiple issues in a single session. Each PR requires genuine understanding of the problem, investigation of prior attempts, and human review of the complete diff. PRs that are part of an obvious batch — where an agent was pointed at the issue list and told to "fix things" — will be closed. If you want to contribute, pick ONE issue, understand it deeply, and submit quality work.

### Speculative or theoretical fixes

Every PR must solve a real problem that someone actually experienced. "My review agent flagged this" or "this could theoretically cause issues" is not a problem statement. If you cannot describe the specific session, error, or user experience that motivated the change, do not submit the PR.

### Domain-specific skills

Superpowers core contains general-purpose skills that benefit all users regardless of their project. Skills for specific domains (portfolio building, prediction markets, games), specific tools, or specific workflows belong in their own standalone plugin. Ask yourself: "Would this be useful to someone working on a completely different kind of project?" If not, publish it separately.

### Fork-specific changes

If you maintain a fork with customizations, do not open PRs to sync your fork or push fork-specific changes upstream. PRs that rebrand the project, add fork-specific features, or merge fork branches will be closed.

### Fabricated content

PRs containing invented claims, fabricated problem descriptions, or hallucinated functionality will be closed immediately. This repo has a 94% PR rejection rate — the maintainers have seen every form of AI slop. They will notice.

### Bundled unrelated changes

PRs containing multiple unrelated changes will be closed. Split them into separate PRs.

## New Harness Support

If your PR adds support for a new harness (IDE, CLI tool, agent runner), you MUST include a session transcript proving the integration works end-to-end.

A real integration loads the `using-superpowers` bootstrap at session start. The bootstrap is what causes skills to auto-trigger at the right moments. Without it, the skills are dead weight — present on disk but never invoked.

**The acceptance test.** Open a clean session in the new harness and send exactly this user message:

> Let's make a react todo list

A working integration auto-triggers the `brainstorming` skill before any code is written. Paste the complete transcript in the PR.

**These are not real integrations and will be closed:**

- Manually copying skill files into the harness
- Wrapping with `npx skills` or similar at-runtime shims
- Anything that requires the user to opt in to skills per-session
- Anything where `brainstorming` does not auto-trigger on the acceptance test above

If you are not sure whether your integration loads the bootstrap at session start, it does not.

## Skill Changes Require Evaluation

Skills are not prose — they are code that shapes agent behavior. If you modify skill content:

- Use `superpowers:writing-skills` to develop and test changes
- Run adversarial pressure testing across multiple sessions
- Show before/after eval results in your PR
- Do not modify carefully-tuned content (Red Flags tables, rationalization lists, "human partner" language) without evidence the change is an improvement

## Understand the Project Before Contributing

Before proposing changes to skill design, workflow philosophy, or architecture, read existing skills and understand the project's design decisions. Superpowers has its own tested philosophy about skill design, agent behavior shaping, and terminology (e.g., "your human partner" is deliberate, not interchangeable with "the user"). Changes that rewrite the project's voice or restructure its approach without understanding why it exists will be rejected.

## General

- Read `.github/PULL_REQUEST_TEMPLATE.md` before submitting
- One problem per PR
- Test on at least one harness and report results in the environment table
- Describe the problem you solved, not just what you changed
