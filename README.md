# Adeptus Strategerium

**Adeptus Strategerium** is a distinct development branch within the broader Imperium project, responsible for defining success in AI-assisted work and independently verifying completion. It is **not** the Imperium umbrella or the old deliberative Council.

## Purpose

Adeptus Strategerium separates three authorities:

1. **Strategic Agent** — translates the original request into an execution contract with complete, bounded acceptance criteria and evidence requirements. It can consult isolated specialists.
2. **Work Process** — implements the Rules Lawyer-approved contract, with freedom to choose suitable implementation methods, without redefining success or declaring its own work complete.
3. **Rules Lawyer** — independently reviews the draft contract before execution and verifies the final output, requiring evidence of actual completion and directing targeted repairs.

On a request to perform work, implementation begins automatically after Rules Lawyer contract approval. No separate human plan review or sign-off is required. Explicit planning-only requests, requested pauses, and action-specific permission requirements still apply.

## Reference materials

- [MANIFESTO.md](MANIFESTO.md) — governing mission, principles, and validation approach
- [AGENTS.md](AGENTS.md) — the agent responsibilities, authority boundaries, and autonomous execution handoff
- [PROTOCOL.md](PROTOCOL.md) — the operating procedure and review/repair loop
- [Strategic Agent prompt](prompts/strategic_agent.md) — creates the execution contract
- [Rules Lawyer prompt](prompts/rules_lawyer.md) — reviews contracts and outcomes
- [Specialist prompt](prompts/specialist.md) — optional focused advisory research
- [Codex skill package](.agents/skills/strategerium/SKILL.md) — installable workflow with the current contract handoff and review policy

The skill is self-contained under `.agents/skills/strategerium`; its reference prompts mirror the canonical files under `prompts/` and should be kept aligned when those files change.

## Development status

This migration imports the existing Strategerium **design and operational instructions**. It does **not** import the inherited Imperium Council runtime, its legacy configuration, or its tests. It does not assert that a standalone orchestrator is already implemented.

## Origin and provenance

The six Strategerium-specific source files were originally extracted, unmodified, from [`denni1cd/imperium` branch `Strategerium`](https://github.com/denni1cd/imperium/tree/Strategerium), pinned to source [commit `31e1854995094008726a395999db0e36fa13d0ed`](https://github.com/denni1cd/imperium/commit/31e1854995094008726a395999db0e36fa13d0ed). The original branch remains intact for historical reference, including its original Git history. This repository starts with a clean project-specific import rather than a wholesale copy of that legacy repository.
