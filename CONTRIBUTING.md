## Contributing

This repository is a **skills library**. The goal is to keep skills:
- **discoverable** (good `description` trigger terms)
- **composable** (focused responsibilities; minimal overlap)
- **production-minded** (contracts, controls, evals, and “done criteria”)

## What makes a good change
- **Tightens behavior**: clearer procedures, better stop conditions, fewer ambiguous instructions.
- **Adds progressive disclosure**: move deep material into referenced files rather than bloating `SKILL.md`.
- **Improves portability**: keep runtime-specific fields minimal; mirror key content into `portable-skills/`.
- **Adds verification**: acceptance gates, eval definitions, logging requirements.

## Skill authoring guidelines
- **Keep `SKILL.md` under ~500 lines** when possible.
- **Write `description` in third person** and include trigger terms.
- Prefer **one skill per workflow**; avoid mega-skills.
- Include **anti-patterns** and **done criteria** for high-impact skills.

## Repository conventions
- Claude Code skills live in `.claude/skills/<skill-name>/SKILL.md`
- Portable mirrors live in `portable-skills/<skill-name>.md`
- If you change a skill’s behavior materially, update the corresponding portable mirror.

## Submitting changes
- Open a PR with:
  - what problem you’re solving
  - before/after behavior
  - how to validate (example prompts that should trigger the skill)

