## Agent Skills Pack for Claude Code (2026)

Production-grade skills for building **LLM-driven agentic products**: planning, product/vision, frontend, backend, and reliability (evals/ops/guardrails).

This repo is designed to be:
- **Drop-in for Claude Code** (`.claude/skills/`)
- **Portable** (mirrored playbooks in `portable-skills/`)
- **Composable** (small skills that work together)

## Quick start (Claude Code)

### Use in a single project (recommended)
Clone this repo and copy the skills into your project:
- Copy `.claude/skills/` into your project’s `.claude/skills/`
- Optionally copy `CLAUDE.md` into your project root to set the global behavior contract

### Use globally (personal skills)
Copy individual skill folders into:
- `~/.claude/skills/<skill-name>/SKILL.md`

## Skills included
- **`/agentic-core-orchestrator`**: architecture, control loops, topology, tool contracts, memory, approvals, evals, observability
- **`/visionary-product-operator`**: product vision, ruthless scope, differentiation, metrics
- **`/agentic-product-designer-2026`**: PRDs, UX state machines, trust/approvals, failure UX, provenance
- **`/agentic-planning-and-specs`**: assumptions/unknowns, contract-first specs, phased plans, done criteria
- **`/backend-agent-engineer`**: run lifecycle, APIs/events, tool router, jobs, memory services, reliability controls
- **`/frontend-agent-experience`**: plan/timeline/receipt surfaces, streaming event model, approvals UI, recovery UX
- **`/evals-ops-and-guardrails`**: golden/adversarial/regression evals, budgets, tracing, release gates
- **`/database-agent-engineer`**: schema design, migrations, query correctness, performance, transactions, tenancy/privacy boundaries, rollback plans

## Repository layout

```
.
├── CLAUDE.md                  # Global behavioral contract (Karpathy-style)
├── .claude/
│   └── skills/
│       ├── agentic-core-orchestrator/SKILL.md
│       ├── visionary-product-operator/SKILL.md
│       ├── agentic-product-designer-2026/SKILL.md
│       ├── agentic-planning-and-specs/SKILL.md
│       ├── backend-agent-engineer/SKILL.md
│       ├── frontend-agent-experience/SKILL.md
│       ├── evals-ops-and-guardrails/SKILL.md
│       └── database-agent-engineer/SKILL.md
└── portable-skills/            # Runtime-agnostic mirrors of the same playbooks
```

## Design goals (what “production-grade” means here)
- **Explicit artifacts** (plans, contracts, evals), not only prose
- **Plan/act separation** and **approval gates** for side effects
- **Typed boundaries** for tools and events (schema-driven thinking)
- **Replayable runs** with trace logs and receipts
- **Release discipline** via golden/adversarial/regression evals and measurable thresholds

## Contributing
See `CONTRIBUTING.md`.

## Author
- **Jack Pision**
- **LinkedIn**: `https://www.linkedin.com/in/jack-pision-201764377`
- **X**: `https://x.com/Jack_pision`

## License
MIT. See `LICENSE`.

