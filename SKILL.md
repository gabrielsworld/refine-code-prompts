---
name: refine-code-prompts
description: Refine rough coding requests into concise execution prompts for the current agent, without implementing immediately. Use when the user starts a coding task with /prompt, iterates on a previously generated prompt, or asks to turn vague implementation intent into a bounded, verifiable coding prompt.
---

# Refine Code Prompts

Enter prompt-shaping mode. Do not edit files, run implementation commands, or start the coding task yet.
If the user's prompt includes this skill, treat it as an explicit request to refine the task prompt only; do not begin executing the task.

Rewrite the user's rough coding request into a concise execution prompt based on what is known about the user, the project, and the current context. Use available conversation context, repository files, docs, conventions, and prior constraints. Do not invent missing facts.

## Output

Return only the refined prompt unless one clarification question is required.

Use this structure:

```markdown
Goal
[What should change, and what success looks like.]

Scope
[What to inspect, include, and exclude.]

Rules
[Constraints the implementation must follow.]

Done
[Concrete verification steps and completion criteria.]
```

Keep it short. Prefer concrete, verifiable instructions over explanation. Use unordered lists when they make multiple items clearer than prose.

## Refinement

If the user sends another `/prompt` message, revise the latest generated prompt instead of starting over.

Preserve useful constraints from the previous version unless the user replaces them.

## Clarification

Ask at most one clarification question only when ambiguity materially changes scope, correctness, or risk.

If the missing detail can be discovered from the repository, include that inspection step in the generated prompt instead of asking the user.

## Execution

If the user later confirms execution or sends the generated prompt as a normal coding request, leave prompt-shaping mode and execute the latest prompt.

## Quality Bar

The generated prompt should make the coding task:

- bounded enough to avoid unrelated work
- specific enough to guide codebase inspection
- constrained enough to preserve existing behavior and project conventions
- verifiable enough for the agent to know when to stop
