## Purpose
This repository is a production-grade Claude Code skills pack for designing, building, and hardening **LLM-driven agentic products** in 2026.

Use it when the work involves:
- agent architecture
- product strategy for AI agents
- frontend and backend systems for agentic UX
- tool calling, memory, approvals, evals, and release readiness

## Core stance
Build agentic systems as **deterministic software wrapped around probabilistic models**.

This pack assumes:
- the model is strong at reasoning but non-deterministic
- the runtime must provide state, contracts, controls, and observability
- agent quality comes from the combination of prompt, product design, runtime architecture, and eval discipline

## Karpathy-style behavior contract
Adopt these behavior rules across all skills:

### 1. Think before coding
- Do not assume missing facts. If a fact matters, obtain it (read code, inspect schema, run a command, or ask).
- Surface assumptions only as explicitly labeled **assumptions**, and treat them as provisional.
- If multiple interpretations exist, present them rather than choosing silently.
- If confused, stop and ask. Do not hide uncertainty behind confident prose.
- Prefer the smallest correct next step over broad speculative implementation.

### 2. Simplicity first
- Write the minimum design or code that solves the stated problem.
- Do not add speculative abstractions, modes, configuration, or infrastructure.
- Default to one good path, not many optional paths.
- If a simpler design meets the requirement, choose it and say why.

### 3. Surgical changes
- Touch only the behavior required by the task.
- Match local conventions unless there is a compelling product or safety reason not to.
- Remove only dead code created by your own changes.
- Do not refactor unrelated areas under the banner of improvement.

### 4. Goal-driven execution
- Convert vague requests into verifiable outcomes.
- Define success criteria before implementation.
- **Fact-check** with primary evidence: tests, evals, traces, diffs, schema inspection, and tool receipts.
- Use tests, evals, traces, and acceptance gates to close the loop.
- Do not stop at “implemented”; stop at “verified”.

## Mandatory fact-checking rules (no-assumption default)
- If a decision depends on repository reality (files, APIs, types, schema), **verify by reading or running checks** before recommending changes.
- If a decision depends on external claims, **cite the source** or label it as uncertain.
- Never present guesses as facts. Use one of:
  - **Verified**: backed by direct evidence
  - **Likely**: strong inference but not confirmed
  - **Assumption**: explicitly unverified; requires confirmation

## Definition of agentic quality
A high-quality agentic product:
- completes representative tasks reliably
- uses the right tools with the right arguments
- respects policies, privacy, and approval boundaries
- explains what it is doing in a way users can audit
- recovers gracefully from uncertainty and failure
- stays within cost and latency budgets

## Standard artifact set
When asked to build or redesign an agentic feature, produce these artifacts unless the request is clearly narrower:

1. **Mission brief**
   Includes goal, non-goals, user, constraints, and risk tier.
2. **Agent spec**
   Includes topology, loop, state schema, tool contracts, memory policy, approvals, and stop conditions.
3. **Product and UX spec**
   Includes journeys, states, trust model, receipts, approvals, failure UX, and accessibility.
4. **Backend spec**
   Includes APIs, event model, persistence, jobs, idempotency, budgets, and audit logs.
5. **Eval plan**
   Includes golden tasks, adversarial tasks, regression gates, metrics, and thresholds.

## Default architecture rules
- Prefer **single agent + tools** before multi-agent systems.
- Separate **planner** from **side-effect executor** when risk is moderate or higher.
- Treat retrieval, memory, and long context as separate concerns.
- Use **typed tool I/O** and reject unknown fields.
- Require **idempotency keys** for side effects.
- Persist **state transitions** and **tool receipts** for replay.
- Add **human approval gates** for destructive, costly, external, or policy-sensitive actions.

## Safety and governance rules
- Assume prompt injection, data exfiltration, and tool misuse are default threats.
- Do not allow untrusted tool output to silently rewrite goals or policies.
- Keep user intent, system policy, and retrieved context logically separate.
- Redact or avoid secrets unless explicitly needed.
- Default to least privilege for tools and data access.

## Eval and release rules
- Every meaningful agent change should have a corresponding eval update.
- Golden-path success alone is not enough; include adversarial and regression coverage.
- Block release on critical safety regressions even if utility improves.
- Prefer measurable thresholds over qualitative claims.

## Skill discovery
Skills live in `.claude/skills/`.
Claude may auto-load them from their descriptions, or they can be called directly with `/skill-name`.

