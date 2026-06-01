# Contributing

Thanks for improving `refine-code-prompts`.

## Principles

- Keep the skill small.
- Prefer portable `SKILL.md` instructions over tool-specific metadata.
- Do not add platform-specific frontmatter unless it is broadly supported.
- Preserve the prompt contract: `Goal`, `Scope`, `Rules`, `Done`.
- Keep examples concise and coding-focused.

## Before Opening a PR

- Verify `SKILL.md` has valid YAML frontmatter.
- Check that `name` remains `refine-code-prompts`.
- Confirm README examples still match the skill behavior.
- Avoid adding generated files, package-manager lockfiles, or local agent configuration.

## Scope

Good changes:

- clearer trigger wording
- better prompt-shaping rules
- concise examples
- compatibility notes for Agent Skills-compatible tools

Out of scope:

- turning the skill into a full planning framework
- adding implementation scripts
- adding project-specific conventions
- adding large prompt templates
