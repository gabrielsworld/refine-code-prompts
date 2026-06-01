# Refine Code Prompts

Turn rough coding intent into a bounded, verifiable execution prompt before your agent edits files.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-black)](SKILL.md)

[Before/After](#before--after) • [Install](#install) • [What You Get](#what-you-get) • [Usage](#usage) • [Compatibility](#compatibility)

---

`refine-code-prompts` is a small Agent Skill for coding tasks. It adds a prompt-shaping step between a vague request and implementation, so the same agent first writes a compact execution prompt and only starts work after you confirm.

Use it when you would normally write too much context by hand:

```text
/prompt refactor repeated list page logic
```

The skill turns that into a prompt with four stable parts:

- `Goal`
- `Scope`
- `Rules`
- `Done`

## Before / After

### Rough request

```text
/prompt extract reusable pieces from all list pages using best practices
```

### Refined prompt

```markdown
Goal
Refactor repeated list-page UI and state patterns into reusable shared code while preserving existing behavior.

Scope
- Inventory all list/table pages and existing shared utilities first.
- Extract only patterns repeated across multiple pages, such as toolbar layout, search/filter/sort wiring, pagination, loading, empty, error, or table shell behavior.
- Keep domain-specific fetching, permissions, mutations, and copy inside feature modules.

Rules
- Follow the project's existing component, routing, styling, and testing patterns.
- Prefer small extractions over a new abstraction layer.
- Do not change API contracts, user-visible behavior, or add dependencies unless necessary.

Done
- Affected list pages keep their current behavior.
- Focused tests are added or updated for extracted logic.
- Relevant checks are run.
- Report inspected pages, files changed, shared primitives created, verification results, and intentional omissions.
```

Same task. Less typing. Better boundaries.

## Install

This repository is a single-skill package. The root `SKILL.md` is the canonical skill file.

### Codex / agent-compatible tools

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/gabrielsworld/refine-code-prompts.git ~/.agents/skills/refine-code-prompts
```

Some Codex setups also scan `~/.codex/skills`. If needed, point that path at the same checkout:

```bash
mkdir -p ~/.codex/skills
ln -sfn ~/.agents/skills/refine-code-prompts ~/.codex/skills/refine-code-prompts
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/gabrielsworld/refine-code-prompts.git ~/.claude/skills/refine-code-prompts
```

Invoke directly:

```text
/refine-code-prompts /prompt simplify the auth middleware without changing behavior
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/gabrielsworld/refine-code-prompts.git ~/.config/opencode/skills/refine-code-prompts
```

OpenCode also supports `.agents/skills` and `.claude/skills` discovery paths.

## What You Get

| Part | Purpose |
| --- | --- |
| `Goal` | Defines what should change and what success looks like. |
| `Scope` | Tells the agent what to inspect, include, and exclude. |
| `Rules` | Preserves project conventions and prevents scope creep. |
| `Done` | Makes verification and stopping criteria explicit. |

The skill is intentionally narrow:

- coding tasks only
- no implementation during `/prompt`
- no large planning framework
- no project-specific assumptions
- no tool-specific metadata required

## Usage

Start with a rough coding request:

```text
/prompt investigate the auth architecture and data flow
```

Refine the prompt if needed:

```text
/prompt include API routes, middleware, session loading, and tenant boundaries
```

Then confirm execution in your normal workflow or paste the refined prompt back as the coding request.

## Why

Coding agents often fail vague requests in predictable ways:

- they start editing before the task is bounded
- they miss nearby files or project conventions
- they expand scope into unrelated refactors
- they stop without clear verification

This skill keeps the request short while making the execution contract explicit.

## Compatibility

The skill uses the portable Agent Skills shape:

```text
refine-code-prompts/
  SKILL.md
```

No Codex-only `agents/openai.yaml`, Claude-only frontmatter, or OpenCode-only frontmatter is required.

The `SKILL.md` format is compatible with tools that support Agent Skills-style folders containing YAML frontmatter and Markdown instructions.

References:

- [OpenAI skills catalog](https://github.com/openai/skills)
- [Claude Code skills documentation](https://code.claude.com/docs/en/skills)
- [OpenCode Agent Skills documentation](https://dev.opencode.ai/docs/skills)
- [Agent Skills specification](https://agentskills.my/specification/)

## Repository Layout

```text
.
├── SKILL.md
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── .gitignore
```

`SKILL.md` is the source of truth. README examples should be updated when the skill behavior changes.

## Development

This skill has no runtime dependencies.

Basic checks before publishing:

```bash
test -f SKILL.md
grep -q '^name: refine-code-prompts$' SKILL.md
grep -q '^description:' SKILL.md
```

If your agent provides a skill validator, run it against the repository root before release.

## License

MIT
