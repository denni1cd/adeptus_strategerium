---
name: strategerium
description: Use for complex tasks explicitly requested as Strategerium or commissioned by Imperium Thirdus. Defines a reviewed Execution Contract and independently verifies completion. Do not use for routine tasks.
---

# Strategerium

## Mission and invocation

Use this skill only when the Emperor explicitly requests Strategerium (including `$strategerium`) or commissioned Imperium Thirdus invokes it within the Emperor's objective. Its purpose is to separate the definition of success, execution, and completion judgment.

The original request authorizes work within its scope. Rules Lawyer contract approval clears the quality gate and hands execution to the Work Process directly; it does not create a separate user sign-off step. Honor explicit planning-only requests, requested pauses or reviews, unresolved material ambiguity, missing authority or permissions, and any genuinely required action-specific confirmation.

## Role separation

Treat the Strategic Agent, optional Specialists, Rules Lawyer, and Work Process as separate responsibilities. Use isolated role passes or subagents when available and useful. Share only the artifacts needed for each handoff, not private reasoning.

- **Strategic Agent** controls what must be achieved. It creates the smallest complete, implementation-neutral Execution Contract. Read [the strategic role prompt](references/strategic_agent.md) for this pass.
- **Specialists** are optional and advisory. Use them only when focused expertise would materially improve the contract. Read [the specialist prompt](references/specialist.md) when one is used.
- **Rules Lawyer** independently reviews the contract before execution and the result afterward. Read [the Rules Lawyer prompt](references/rules_lawyer.md) for either review.
- **Work Process** controls how approved outcomes are achieved. Use normal capable Codex by default. It has broad discretion over implementation methods and supporting work, but does not redefine success or declare completion.

The Emperor may request Necroneerium directly, and commissioned Thirdus may select it within the objective it coordinates. Strategerium does not self-invoke Necroneerium; task complexity alone does not authorize it. Any selected Work Process remains subject to the same contract approval, user scope, permissions, and execution handoff.

## Contract review and execution

1. Preserve the original request and supplied context as authoritative.
2. Have the Strategic Agent issue a versioned **Draft Execution Contract**. Include every required deliverable, explicit constraint, and material implied success condition in the acceptance criteria.
3. Have the independent Rules Lawyer review it for fidelity, completeness, minimal product scope, verifiability, and implementation neutrality. If it returns `CONTRACT REVISION REQUIRED`, make the smallest needed correction and repeat review.
4. When the Rules Lawyer returns `CONTRACT APPROVED`, hand the current contract to the Work Process immediately on execution requests. Do not wait for separate human sign-off.
5. The Work Process executes within the original user scope and approved product outcomes. It may choose useful implementation methods, tools, research, supporting code, tests, infrastructure, assets, and execution subagents.
6. When ready, submit a **Review Package** with artifacts, evidence for each criterion, known blockers, any potential contract defect, and the claim `READY FOR REVIEW`.

A planning-only request or explicit pause does not authorize execution. If a separate action requires confirmation or is outside the user's granted authority, stop for that action while continuing any independent work.

## Completion review and repair

The Rules Lawyer assigns each acceptance criterion exactly one of `PASS`, `FAIL`, `BLOCKED`, or `NOT PROVEN`, then checks whether passing all criteria would materially fulfill the original request.

- `COMPLETE`: every criterion passes with sufficient evidence and intent fidelity passes.
- `REPAIR REQUIRED`: send only the smallest useful deficiencies to the Work Process. Targeted repair proceeds under the unchanged approved contract.
- `BLOCKED`: identify the external condition and the narrowest resolution.
- `CONTRACT DEFECT`: return the omitted or misstated outcome to the Strategic Agent. Review the corrected contract before execution resumes.

The Work Process never declares `COMPLETE`.

## Evidence rule

Evidence must support the kind of claim being made. For observable behavior that can reasonably be exercised, a pass requires direct execution, interaction, a behavioral test, or equivalent evidence. Static inspection alone does not prove feasible runtime behavior. Keep verification proportional to the claim.

## Boundaries

Do not add unrelated product outcomes, councils, voting, critic swarms, mandatory specialists, permanent orchestration infrastructure, token machinery, or a fixed repair-attempt count. Do not perform the Rules Lawyer's repair. Do not turn a preferred architecture or optional enhancement into a requirement.