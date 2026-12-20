---
name: code-review
description: Use for a requested change review, a whole-repo audit, or a risk-based review of completed work, including requirements, correctness, hidden failures, and unsupported completion claims.
---

# Code Review

This skill is guidance, not a script. Review the actual behavior and its evidence independently of the author's explanation. Report problems you can locate and explain; do not manufacture findings to fill a report.

## When not to use

- Diagnosing a specific failure with an unclear cause. Use [debug](../debug/SKILL.md).
- Authoring the change rather than reviewing it.
- Correct behavior that is slow or resource-heavy. Use [performance](../performance/SKILL.md).
- A pure style preference with no project rule behind it.

## Inputs and authorization

- **Required:** change scope or an explicit repository or folder scope for an audit, plus the base and target when reviewing a change. If the comparison or requirement is materially ambiguous, resolve it; do not invent a specification.
- **Authorization:** a review-only request produces findings, not edits or remote comments. Fix only when repair is already authorized.

## Method

Establish the base, target, requirements, and applicable project standards. Include committed, staged, unstaged, and new files as the requested scope requires. Distinguish unrelated existing changes. Read the project's owning standards and records by role before judging a diff; do not rely on memory. Read connected code and expected load: callers, callees, tests, and README or config. When a signature, return value, or behavior changes, grep every caller. Trace the real data flow and state the assumed load.

A requirement, check, or record introduced by the change is a design choice to assess, not evidence of its own necessity.

### Keep two judgments distinct

**Requirements:** missing or misread behavior, incomplete scenarios, violated constraints, unrequested scope, and whether a claimed requirement is justified.

**Engineering:** concrete failure paths, ownership, cancellation, resource release, concurrency, compatibility, and documented project rules. Design smells are hypotheses to investigate, not automatic violations.

### Challenge the evidence

Check real enforcement paths to the final operation and alternate callers that bypass schemas, prompts, wrappers, or listeners. Confirm bounds cover the final operation including wrappers and metadata. Prefer real entry points over hand-mounted fakes. Judge test strength with negative controls and assertions that check external state rather than restating implementation. Separate direct evidence from partial, fixture, or indirect evidence; a missing required surface is a gap, not a pass. Reuse valid evidence only while its revision, inputs, environment, and scope still apply, and never accept a fabricated baseline. Run the smallest missing check that matters, plus required checks; do not reflexively rerun the entire suite. When a change implements a proposed decision record, confirm it was moved to implemented under [adr](../adr/SKILL.md), updated to present-tense reality, and included in the same diff.

### Make findings actionable

A finding needs a concrete triggering case. Recheck that the caller exists, the value can be empty, and the code is unused before reporting. A shortcut with a declared ceiling and upgrade trigger is a decision unless the assumed load crosses it. Missing tests for risky new logic are a finding when a test would fail on the regression; ask for one good test rather than coverage and none for trivial changes. Prefer the smallest fix that deletes code. Omit issues already enforced by a green gate. Scale review depth by impact and regression risk. Worked cases are in [finding examples](references/finding-examples.md).

When a change touches public docs, examples, metadata, package contents, screenshots, recordings, or claims, apply the [prose-standard](../prose-standard/SKILL.md) public-claims method and report unresolved accuracy or disclosure risk.

For a whole-repository or folder audit, use [audit method](references/audit-method.md).

## Validate and report

- Finish with findings or no findings within the inspected scope, plus material evidence gaps.
- Report `Not checked:` for anything outside the inspected scope or not run.
- Do not add a sign-off checklist or approval ritual unless the user requested one.
- Apply [error-handling](../error-handling/SKILL.md) to changed failure paths and [test-reliability](../test-reliability/SKILL.md) to resource-owning or asynchronous tests.
- Use [prose-standard](../prose-standard/SKILL.md) for added or changed prose and [trim-reasoning-leakage](../trim-reasoning-leakage/SKILL.md) for authoring-session residue.
- Keep the result in the conversation unless another deliverable was requested. A clean review is not a guarantee beyond that scope or permission to publish.

## References

- [Finding examples](references/finding-examples.md)
- [Audit method](references/audit-method.md)
