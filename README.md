# Refine Code Prompts

`refine-code-prompts` is a small Agent Skill that turns rough coding intent into a bounded, verifiable execution prompt before the agent starts editing.

It is for moments like:

```text
/prompt refactor repeated list page logic
```

Instead of jumping into implementation, the agent first returns a compact prompt with:

- `Goal`
- `Scope`
- `Rules`
- `Done`

The user can then confirm execution, revise the prompt with another `/prompt ...`, or paste the generated prompt as a normal coding request.

## Why

Coding agents often fail vague requests in predictable ways:

- they start editing before the task is bounded
- they miss nearby files or project conventions
- they expand scope into unrelated refactors
- they stop without clear verification

This skill adds a lightweight prompt-shaping step. It keeps the task short, but makes success criteria explicit.

## Example

Input:

```text
/prompt extract reusable pieces from all list pages using best practices
```

Output:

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

## Install

This repository is a single-skill package. The root `SKILL.md` is the canonical skill file.

### Codex / Agent-compatible tools

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/gabrielsworld/refine-code-prompts.git ~/.agents/skills/refine-code-prompts
```

Some Codex setups also scan `~/.codex/skills`. If needed, symlink the same checkout:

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

## Compatibility

The skill intentionally uses the portable Agent Skills shape:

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
