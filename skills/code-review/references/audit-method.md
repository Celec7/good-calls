# Whole-repository or folder audit

Method for the whole-repo audit case in [SKILL.md](../SKILL.md). An audit changes no code.

## Select and state the scope

Use the named folder or package. For an unqualified whole-repo audit, use the repository root. State the scope before inspecting so findings and gaps have a boundary.

## Map the repository

Inspect README, deployment and build configuration, dependencies, entry points, and tests. Infer the expected load and state the assumption. Note generated or vendored areas that the audit will not treat as hand-authored source.

## Trace the main data flows

Follow the primary flows end to end through input, storage, and output. In a large repository, go deep where mistakes cost most: trust boundaries, persistence, destructive operations, authentication and authorization, background work, and shared state. Report areas not read or not run.

## Prioritize and link

Judge in this priority order:

1. Correct: behavior matches the requirement and handles edge cases.
2. Safe: failures, bounds, resource release, cancellation, and security hold.
3. Load: the design handles the inferred expected load.
4. Tested: risk-bearing behavior has tests that can fail on the regression.
5. Fast: performance meets the measured or declared target.
6. Lean: complexity earns its place.

Use the owning skill instead of restating its method:

- Failures and recovery: [error-handling](../../error-handling/SKILL.md)
- Tests, timing, and resource isolation: [test-reliability](../../test-reliability/SKILL.md)
- Latency, throughput, and resource use: [performance](../../performance/SKILL.md)
- Layout, interaction, and rendered surfaces: [frontend-ui](../../frontend-ui/SKILL.md)
- Removal and redundant complexity: [simplify](../../simplify/SKILL.md)

## Report

Rank findings by impact and likelihood. Each finding states its location, concrete triggering case, consequence, smallest fix, and the consequence of skipping the fix. Finish with a verdict for the inspected scope and a `Not checked:` list for unread, unrun, or excluded areas.
